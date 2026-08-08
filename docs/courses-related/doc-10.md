# Apollo studio_connector 模块分析

本文档基于对 `application-pnc` 工作区及其依赖的 Apollo 包(安装在 `/opt/apollo/neo/` 和 `.aem/envroot/`)中的 `studio_connector` 模块源码(头文件、proto、配置、编译产物)分析而成。

该模块占据两个进程： cyber_launch 启动的 `studio_connector` 进程(核心组件 `StudioConnectorComponent`)和 mainboard 进程中的 Dreamview Plus 插件 `studio_connector`(动态插件 `DvPlugin`).


## 一、模块是什么

`studio_connector`(Studio 连接器)是 Apollo 中一个**连接 Apollo 云端 Studio 服务的插件/伴随模块**。它作为 Dreamview Plus 的一个动态插件(`dv_plugin`)存在,负责在"本地车端环境"与"Apollo 云端 Studio(账号、云资源、订阅/授权)"之间建立**安全、可下载/可上传**的通道。

简单来说:本地需要的地图、场景集(Scenario)、动态模型、录制数据包(Record)、车辆配置、V2X 配置等"资源",通常由云端 Studio 托管;`studio_connector` 负责**从云端拉取(下载/同步)这些资源到本地**,同时也**把本地车辆/V2X 配置上传到云端**,并处理**认证(证书)、订阅者(Subscriber)、授权状态**等云端账户管理逻辑。

## 二、模块在体系中的位置

- **运行方式**:通过 `cyber_launch` 以 DAG 方式启动,是该模块的核心 Cyber 组件 `StudioConnectorComponent`。
- **与 Dreamview 的关系**:它是 Dreamview Plus 动态插件体系(`DvPlugin`)的一员,插件配置见 `testdata/dreamview/plugins/studio_connector/studio_connector_plugin_config.pb.txt`。
- **通信方式**:
  - 读取云端/本地消息:`channels: /apollo/dreamview/plugins/studio_connector/dv_request`
  - 写入(响应/进度)消息:`channels: /apollo/dreamview/plugins/studio_connector/plugin_response`

## 三、目录与文件结构

```
modules/studio_connector
├── studio_connector.conf       # gflags 启动配置(证书名等)
├── studio_connector.dag       # DAG 图,定义组件与订阅通道
├── studio_connector.launch    # cyber_launch 启动脚本
├── include/modules/studio_connector
│   ├── studio_connector_component.h   # 核心 Cyber 组件
│   ├── service.h                      # 云端 gRPC/HTTP 客户端(singleton)
│   ├── utils.h                        # 资源加载/保存、工具函数
│   ├── common/studio_connector_gflags.h   # 命令行参数(gflags)
│   └── proto/*.pb.h / *.pb.cc         # 各类 protobuf 消息定义
└── testdata
    ├── dreamview/plugins/studio_connector/  # Dreamview 插件接入配置
    ├── resources/scenario_sets/            # 场景集测试资源
    └── test/                               # 证书与密钥测试文件
```

编译产物(安装在 `/opt/apollo/neo/lib/modules/studio_connector/`):
- `libstudio_connector_component.so` — 核心组件
- `libstudio_connector_lib.so` — 主逻辑库(service/utils 等)
- `libDO_NOT_IMPORT_studio_connector_component.so` — 内部拆分库
- `proto/` 下多个 `*_proto_msp_bin.so` — 各 proto 的消息库

## 四、核心类与职责

### 1. `StudioConnectorComponent`(studio_connector_component.h)

继承 `apollo::cyber::Component<DvPluginMsg>`,是模块的入口组件:

- `Init()` / `Proc()`:Cyber 生命周期;收到 `DvPluginMsg` 后按消息名分发处理。
- **消息处理器注册表**:`dv_plugin_msg_handlers_` 是一个 `map<消息名, 处理函数>`,通过 `RegisterDvPluginMsgHandler()` 注册所有支持的操作,收到对应消息即调用对应 Handler。
- 处理的消息(Handler)覆盖:
  - **地图(Map)**:`GetMapListHandler`、`DownloadMapHandler`
  - **场景集(Scenario)**:`GetScenarioSetListHandler`、`DownloadScenarioSetHandler`
  - **动态模型(Dynamic Model)**:`GetDynamicModelListHandler`、`DownloadDynamicModelHandler`
  - **录制数据(Record)**:`GetRecordsListHandler`、`DownloadRecordHandler`
  - **车辆(Vehicle)**:`GetVehicleInfoHandler`、`RefreshVehicleConfigHandler`、`ResetVehicleConfigHandler`、`UploadVehicleConfigHandler`
  - **V2X**:`GetV2xInfoHandler`、`RefreshV2xConfHandler`、`ResetV2xConfHandler`、`UploadV2xConfHandler`
  - **证书/认证**:`CheckCertStatusHandler`、`CheckCertificateStatusHandler`、`FetchAuthorizationInfoHandler`、`AuthServerControlHandler`
  - **账户/订阅**:`GetAccountInfoHandler`、`GetSubscriberInfoHandler`、`GetSubscriberListHandler`、`GetSubscriberTokenHandler`、`GetSubscriberDevicesListHandler`、`RefreshProductInfoHandler`
  - **设备**:`CheckInHwDeviceHandler`(硬件设备检验)
- `EmitMessage(...)`:向 `plugin_response` 通道发送响应/进度消息。
- `OnProgress(...)` + `CompareXxxStatus(...)`:资源状态比对(用于判断本地资源是否需下载、是否已是最新)。

### 2. `StudioProfileClient`(service.h,单例)

封装的**云端 gRPC/HTTP 客户端**,通过 gRPC `Stub` 与云端交互:

- 各资源服务的 `Stub`:
  - `api::Stub` — 通用 API(账户/订阅/认证等)
  - `dynamicModelApi::Stub` — 动态模型
  - `RecordService::Stub` — 录制数据
  - `VehicleService::Stub` — 车辆信息/配置
  - `v2xConfService::Stub` — V2X 配置
  - `mapApi::Stub` — 地图
- 关键方法:
  - 资源查询:`GetScenarioByScenarioSetId`、`GetScenarioSetList`、`GetMapList`、`GetDynamicModelList`、`GetRecordList`、`GetVehicleInfo`
  - 资源下载:`GetMapByName`、`GetRecordByRecordId`、`GetDynamicModelByName`、`CheckScenarioMapValid`
  - 车辆/V2X 上传与刷新:`RefreshVehicleConfig`、`ResetVehicleConfig`、`UploadVehicleProfile`,`UploadV2xConf` 等
  - 订阅/授权:`GetSubscriberProductInfo`、`UpdateSubscriberProductInfo`、`RefreshSubscriberCache`、`InitSubscriberInfo`
- **下载进度回调**:下载大资源时采用分片/断点(`breakpoint_index_`)并用 `ProgressTracker` 回调上报进度。

### 3. `AucaAgentClient`(service.h,单例)

对接 **AucaAgent(云授权代理)服务**(`::AUCAAgent::AucaAgentService`),负责本地设备的**硬件检验、证书状态、授权信息拉取、授权服务器控制**:
- `CheckInHwDevice`、`CheckCertificateStatus`、`FetchAuthorizationInfo`、`AuthServerControl`

### 4. `Authenticator` / `HttpAuthenticator`(service.h)

基于 **RSA 密钥 + X.509 客户端证书** 的认证插件:
- `Authenticator` 是 gRPC `MetadataCredentialsPlugin`,把签名后的认证 ID 注入 gRPC metadata,实现 mTLS/签名认证。
- `HttpAuthenticator` 处理 HTTP 客户端的认证信息(auth_id / auth_secret)。
- token 过期时间设置为 24h(`kMaxExpiredTimeS = 24*60*60`),用于离线也能继续使用。

### 5. utils.h

提供通用工具:
- `LoadMessageByPath` / `SaveMessageByPath`:JSON ↔ protobuf 消息的读写。
- `LoadScenario` / `SaveScenario` / `LoadScenarioSet`:场景本地存取(`~/.apollo/resources/...`)。
- `LoadDynamicModel` / `LoadRecord` / `LoadMap`:本地资源载入。
- 车辆/V2X 配置管理:`GetVehicleResourceDir`、`UnpackVehicleTarball`、`CompressConfig`、`CompressV2xConf`、`GetV2xConfPath` 等。
- `HttpGet` / `HttpPost`:HTTP 调用工具(可带 token)。
- `CreateSharedMemory` / `DeleteSharedMemory`:共享内存(产品信息跨进程共享,`shm_key_ = "subscriber_product_info"`)。
- 静态缓存区:`vehicle_infos`、`profile_infos`、`v2x_infos`、`VTYPE_NAME_MAPPING`。

## 五、数据流(以"下载场景集"为例)

1. Dreamview 前端发起插件请求 → 写入通道 `/apollo/dreamview/plugins/studio_connector/dv_request`(`DvPluginMsg`)。
2. `StudioConnectorComponent::Proc()` 收到消息,根据消息名路由到对应 Handler。
3. Handler 调用 `StudioProfileClient`(gRPC 到云端,携带签名认证)→ 从云端查询/下载资源。
4. 下载过程中通过 `OnProgress`/`EmitMessage` 回调实时把进度发到 `plugin_response` 通道。
5. 下载完成 → 本地资源落盘(`~/.apollo/resources/...`),随后即可被 Dreamview 使用。

## 六、配置与启动

`studio_connector.conf`(gflags):
```
--dv_plugin_studio_connector_home_dir=
--dv_plugin_studio_connector_studio_cert_name_override=studioapi.apollo.auto
```

`testdata` 中的测试配置还包含云端地址:
```
--dv_plugin_studio_connector_studio_entrypoint=10.27.136.14:8006
--dv_plugin_http_client_url_prefix=https://ci-studio.apollo.auto
```
→ 即 gRPC 指向云端 Studio 入口,gRPC/HTTP 均走 TLS(证书名覆盖为 `studioapi.apollo.auto`)。

`studio_connector.dag` 定义组件订阅 `/apollo/dreamview/plugins/studio_connector/dv_request` 通道；`studio_connector.launch` 以 `--disable_plugin_autoload` 由 cyber_launch 拉起。

## 七、总结

- **本质**:本地(车端)与 Apollo 云端 Studio 之间的"连接器",负责**云资源同步(地图/场景/动态模型/录制数据)与车辆、V2X 配置的上下行**,以及**订阅者/授权/证书管理**。
- **技术栈**:Cyber RT(组件/通道) + gRPC(mTLS/签名认证) + HTTP(Token 认证) + OpenSSL(RSA/X509) + protobuf/nlohmann-json + 共享内存。
- **价值**:让车端既能"随时随地"获取云端最新资源,又能将本地配置回传云端,实现**云边协同**的账户与数据一体化管理。


## 其他资源

- [apollo介绍之cyber启动(十九)](https://zhuanlan.zhihu.com/p/350355878)