# dreamview 技术架构

## 一、总体架构概览

Dreamview Plus 是 Apollo 的 **HMI(人机交互)模块**,提供一个基于 Web 的可视化平台,用于展示自动驾驶各模块的输出(规划轨迹、车辆定位、底盘状态、感知障碍物等)。它采用 **前后端分离 + 插件化** 的架构:

```
┌─────────────────────────────────────────────────────────────┐
│                     浏览器(前端 SPA)                          │
│   React 18 + TypeScript + Three.js + Lerna Monorepo          │
└───────────────▲───────────────────────────▲──────────────────┘
                │ HTTP(静态资源)            │ WebSocket(实时数据)
┌───────────────┴───────────────────────────┴──────────────────┐
│              CivetServer(嵌入式 HTTP/WS 服务器)                 │
├───────────────────────────────────────────────────────────────┤
│  WebSocketHandlers 层(/simworld /camera /pointcloud /map ...) │
├───────────────┬───────────────┬───────────────┬──────────────┤
│ SocketManager │ UpdaterManager │ DvPluginMgr   │ HMI / Plugin │
│ (订阅/退订路由) │ (数据流管理)    │ (动态插件加载) │ (命令处理)    │
├───────────────┴───────────────┴───────────────┴──────────────┤
│              Cyber RT(消息总线 / 通信层)                        │
│   Readers: Localization, Chassis, Planning, Perception, ...  │
│   Writers: Routing, ActionCommand, AudioEvent, DriveEvent...  │
└───────────────────────────────────────────────────────────────┘
```

## 二、目录结构

源码位于 `/opt/apollo/neo/src/modules/dreamview_plus/`(本工作区通过 AEM 安装该包):

```
modules/dreamview_plus
├── main.cc              # 程序入口
├── BUILD                # Bazel 构建定义(顶层)
├── cyberfile.xml        # 包清单(声明依赖)
├── backend/             # C++ 后端实现
│   ├── dreamview.h/cc   # 核心 Dreamview 类(组装一切)
│   ├── socket_manager/  # WebSocket 总管理(订阅/退订/通道刷新)
│   ├── updater/         # 数据更新框架(UpdaterBase / Manager)
│   ├── simulation_world/ # 仿真世界(核心数据模型)
│   ├── hmi/             # 人机交互逻辑(HMI + HMIWorker)
│   ├── map/             # 地图数据更新
│   ├── obstacle_updater/# 障碍物更新
│   ├── point_cloud/     # 点云更新
│   ├── perception_camera_updater/ # 相机图像更新
│   ├── channels_updater/# 通用 cyber 通道数据转发
│   ├── record_player/  # 录像回放工厂
│   ├── dv_plugin/       # 插件系统(DvPluginBase / DvPluginManager)
│   └── third_party_lib/
├── frontend/            # 前端(Lerna monorepo)
│   ├── packages/        # 14+ 个子包
│   └── dist/           # 构建产物(部署到服务器)
├── conf/               # 配置
│   ├── dreamview.conf  # gflags 启动配置
│   ├── data_handler.conf # WebSocket 数据通道映射
│   └── hmi_modes/      # HMI 模式(模块编排)
├── proto/              # Protobuf 定义
│   ├── data_handler.proto
│   └── obstacle.proto
└── launch/             # cyber_launch 启动文件
```

## 三、后端架构(C++)

### 3.1 启动流程

**入口 `main.cc`**:

- 解析 gflags 命令行参数
- 注册 SIGTERM/SIGINT 信号处理(优雅关闭)
- 可选开启 CPU/堆性能分析(gperftools，通过apt安装的)
- 初始化 Cyber RT,设置进程组 `dreamview_sched`
- 实例化 `Dreamview` 对象,调用 `Init()` → `Start()`
- `WaitForShutdown()` 阻塞等待

**启动方式**(launch 文件):

```xml
<module>
    <name>dreamview_plus</name>
    <type>binary</type>
    <process_name>dreamview_plus --flagfile=/apollo/modules/dreamview_plus/conf/dreamview.conf</process_name>
    <exception_handler>respawn</exception_handler>  <!-- 崩溃自动重启 -->
</module>
```

### 3.2 核心类 `Dreamview`(组装中心)

`Dreamview::Init()` 完成所有组件的创建与注册:

1. **创建 CivetServer**(嵌入式 HTTP/WebSocket 服务器,基于 civetweb)

   - 配置:document_root(前端静态文件, --static_file_dir=/apollo/modules/dreamview_plus/frontend/dist)、listening_ports(默认 8888)、websocket_timeout、keep_alive、SSL 证书(可选)
   - 使用apt安装的，其他apt安装的都在`/opt/apollo/neo/packages/`下，可以看到ffmpeg, mkl等也在这里，都是预编译的二进制包。
   - document_root 是前端构建产物的目录，里面有index.html和main.*.js等文件。
2. **创建 WebSocketHandler 实例**(每个对应一个数据通道):


   | 处理器               | URI 路径         | 用途     |
   | ---------------------- | ------------------ | ---------- |
   | `websocket_`         | `/websocket`     | 通用通道 |
   | `map_ws_`            | `/map`           | 地图     |
   | `point_cloud_ws_`    | `/pointcloud`    | 点云     |
   | `camera_ws_`         | `/camera`        | 相机图像 |
   | `plugin_ws_`         | `/plugin`        | 插件     |
   | `sim_world_ws_`      | `/simworld`      | 仿真世界 |
   | `obstacle_ws_`       | `/obstacle`      | 障碍物   |
   | `hmi_ws_`            | `/hmi`           | HMI 状态 |
   | `socket_manager_ws_` | `/socketmanager` | 订阅管理 |
   | `channels_info_ws_`  | `/channelsinfo`  | 通道信息 |
3. **创建 HTTP Handler**:`ImageHandler`(`/image`)、`ProtoHandler`(`/proto`)
4. **创建业务组件**:

   - `MapService`(复用自旧版 dreamview)
   - `HMI`(继承 UpdaterBase)+ `HMIWorker`(实际执行 HMI 动作)
   - `PluginManager`(复用自 dreamview,管理规划控制插件)
   - `SimulationWorldUpdater`(核心数据采集与推送)
   - 各种数据 Updater(PointCloud、Map、Obstacle、PerceptionCamera、Channels)
   - `UpdaterManager`(统一管理所有 Updater)
   - `SocketManager`(管理订阅/退订与通道拓扑变化)
   - `DvPluginManager`(动态加载 Dreamview Plus 插件)
5. **注册 Updater**(`RegisterUpdaters()`):
   将 7 个核心 updater 注册到 UpdaterManager,用 data_name 作为 key:`simworld`、`hmistatus`、`camera`、`pointcloud`、`map`、`obstacle`、`channelsinfo`

**关键设计:`Dreamview Plus` 复用了旧版 `dreamview` 库**(cyberfile.xml 中声明 `depend dreamview`),包括 `WebSocketHandler`、`MapService`、`ImageHandler`、`ProtoHandler`、`PluginManager`、`SimControlManager` 等。Dreamview Plus 在此基础上增加了 **Updater 框架**、**SocketManager**、**DvPlugin 动态插件** 等新机制。

### 3.3 数据更新框架(Updater 体系)

这是 Dreamview Plus 相比旧版的核心创新——**统一的数据流抽象**:

```
UpdaterBase (纯虚基类)
├── StartStream(time_interval_ms, channel_name, subscribe_param)  // 启动数据流
├── StopStream(channel_name)                                      // 停止数据流
└── PublishMessage(channel_name)                                  // 推送一帧

UpdaterWithChannelsBase : UpdaterBase  (支持多通道)
├── GetChannelMsg(channels)              // 获取可用通道列表
├── GetChannelMsgWithFilter(...)         // 按消息类型/通道名过滤
└── channels_                            // 当前订阅的通道
```

**具体实现类**:


| Updater                   | 基类                    | 数据源                  | 特点                           |
| --------------------------- | ------------------------- | ------------------------- | -------------------------------- |
| `SimulationWorldUpdater`  | UpdaterBase             | 聚合多个 cyber reader   | 核心世界视图,定时推送          |
| `HMI`(也注册为 updater)   | UpdaterBase             | HMIWorker 状态          | HMI 状态广播                   |
| `MapUpdater`              | UpdaterBase             | Localization            | 按车辆位置检索地图元素         |
| `PointCloudUpdater`       | UpdaterWithChannelsBase | drivers::PointCloud     | PCL 处理 + 坐标变换,支持多通道 |
| `ObstacleUpdater`         | UpdaterWithChannelsBase | PerceptionObstacles     | 多通道障碍物,带传感器测量      |
| `PerceptionCameraUpdater` | UpdaterWithChannelsBase | drivers::Image + 障碍物 | 相机标定变换,投影 HDMap 到图像 |
| `ChannelsUpdater`         | UpdaterBase             | RawMessage(任意通道)    | 通用 cyber 通道转发,带节流     |

**`UpdaterManager`**:以 `path_name` 为 key 注册 updater,提供 `Start(path, interval, channel, param)` / `Stop(path, channel)` / `GetUpdater(path)` 统一接口。

### 3.4 SocketManager(订阅路由中心)

`SocketManager` 是前后端通信的**路由中枢**,核心职责:

- **加载 DataHandlerConf**:从 `data_handler.conf` 读取数据通道映射(见下方配置分析)
- **处理前端订阅/退订**:`Subscribe(json)` / `UnSubscribe(json)`,前端通过 WebSocket 发送 JSON 命令选择要订阅的数据
- **动态通道管理**:`ModifyUpdaterChannels()` 根据订阅请求为 Updater 增减 cyber 通道
- **拓扑变化响应**:`RefreshChannels()` 监听 cyber 拓扑变化(通道上线/下线),增量推送通道列表给前端
- **数据处理器配置广播**:`BrocastDataHandlerConf()` 在播放录像等场景后广播当前可用数据源

### 3.5 SimulationWorldService(核心数据模型)

这是整个可视化的**数据聚合中心**,维护一个 `SimulationWorld` 对象,代表仿真世界的最新状态:

**输入(Cyber Readers)**:

- Chassis(底盘)、Localization(定位)、GPS
- PerceptionObstacles(感知障碍物)、TrafficLight(交通灯)
- PredictionObstacles(预测障碍物)
- ADCTrajectory(规划轨迹)、PlanningCommand、PlanningInternal
- ControlCommand(控制命令)
- NavigationInfo、RelativeMap(相对地图)
- AudioEvent、DriveEvent、MonitorMessage
- Stories(故事场景)、AudioDetection、Task(任务管理)

**输出**:

- `GetUpdateAsJson(radius)` → JSON 格式世界
- `GetWireFormatString(radius)` → Protobuf wire 格式(高效二进制)
- `GetMapElements(radius)` → 地图元素 ID 和哈希
- 各种命令发布:LaneFollowCommand、ValetParkingCommand、ActionCommand、Task、NavigationInfo

**更新机制**:`Update()` 周期性调用,通过模板 `UpdateSimulationWorld<DataType>` 把各路 cyber 消息写入 SimulationWorld 对象。

### 3.6 HMI 系统(HMI + HMIWorker)

**HMI 类**(继承 UpdaterBase):作为 WebSocket 接口层,处理前端 HMI 命令,转发给 HMIWorker 执行。

**HMIWorker 类**(单例):实际执行 HMI 动作的核心,功能包括:

- **模块编排**:根据 HMI Mode 启动/停止各模块(`StartModule`/`StopModule`)
- **状态维护**:维护 `HMIStatus`(当前模式、车辆、地图、动态模型、模块运行状态)
- **资源管理**:管理车辆配置切换、地图切换、录像加载、动态模型切换
- **监控**:定期检查 monitor 是否超时(`monitor_timeout_threshold=86400`)
- **动作触发**:`Trigger(HMIAction)` 处理用户操作(如启动自动驾驶、发送路由请求)
- **事件提交**:SubmitAudioEvent、SubmitDriveEvent
- **Cyber 通信**:Reader(Chassis、Localization、SystemStatus)+ Writer(HMIStatus、AudioEvent、DriveEvent)+ Client(ActionCommand)

### 3.7 插件系统(DvPlugin)

Dreamview Plus 的**动态扩展机制**,允许不修改核心代码就增加功能:

**`DvPluginBase`**(插件基类):

- `Init()` / `Run()` / `Stop()` 生命周期
- `GetWebSocketHandlers()` — 提供自定义 WebSocket 端点
- `GetHandlers()` — 提供自定义 HTTP 端点
- `GetUpdaterHandlers()` — 提供自定义数据 Updater
- `GetDataHandlerConf()` — 提供数据通道配置

**`DvPluginManager`**(单例):

- `GetPluginClassNames()` — 通过 cyber 的 `PluginManager` 扫描 `plugins.xml` 发现插件类
- `AutoLoadPlugins()` / `CreatePluginInstances()` — 动态加载 `.so` 并实例化
- `RegisterWebsocketHandlers/Handlers/UpdaterHandlers` — 将插件提供的端点注册到 CivetServer 和 UpdaterManager
- `RunInstances()` — 启动所有插件

**具体示例:`simulator_tool` 插件**(`dreamview_plus_plugins/simulator_tool`):

```xml
<library path=".../libdv_simulator_plugin.so">
    <class type="apollo::dreamview::SimulatorPlugin"
           base_class="apollo::dreamview::DvPluginBase"/>
</library>
```

它注册了自定义 WebSocket `/plugins/sim/sim_hmi`,推送 `SimHMIStatus` 消息。还包含 `simpackgen.sh` 脚本用于打包规划控制配置。

### 3.8 RecordPlayerFactory(录像回放)

管理多个 `cyber::record::Player` 实例,支持:

- 录像注册/注销、当前录像切换
- LRU(最近最少使用)淘汰策略
- 预加载(`PRELOAD_RECORD_NUM=3`)和已加载上限(`LOADED_RECORD_NUM=15`)
- 连续预加载/加载

## 四、前端架构(TypeScript)

### 4.1 Monorepo 结构

使用 **Lerna + Yarn Workspaces**,共 14+ 个子包:


| 包名                                   | 作用                                                           |
| ---------------------------------------- | ---------------------------------------------------------------- |
| `@dreamview/dreamview-core`            | 核心框架(被 web 入口引用)                                      |
| `@dreamview/dreamview-web`             | 主 Web 应用(入口 Root.tsx → App)                              |
| `@dreamview/dreamview-carviz`          | 3D 可视化(基于**Three.js**,含 Carviz、RoutingEditor、EventBus) |
| `@dreamview/dreamview-ui`              | UI 组件库(独立,带 Storybook,可发布 npm)                        |
| `@dreamview/dreamview-lang`            | 国际化(en/zh)                                                  |
| `@dreamview/dreamview-theme`           | 主题(dark/light/tokens)                                        |
| `@dreamview/dreamview-log`             | 日志库                                                         |
| `@dreamview/dreamview-mock`            | Mock 数据(开发模式)                                            |
| `@dreamview/dreamview-analysis`        | 数据分析(React)                                                |
| `@dreamview/dreamview-debug-extension` | 浏览器调试扩展                                                 |
| `@dreamview/dreamview`                 | 基础包                                                         |
| `@dreamview/eslint-config-dreamview`   | ESLint 配置                                                    |
| `@dreamview/tslint-config-dreamview`   | TSLint 配置                                                    |
| `platforms/web`                        | Web 平台适配                                                   |

### 4.2 技术栈

- **React 18** + **TypeScript 5**
- **Three.js 0.165** + three.meshline(3D 渲染)
- **Webpack 5**(构建,含 code splitting、Web Workers)
- **Lerna 8**(monorepo 管理)
- **Storybook 7**(UI 组件开发文档)
- **Babel**(TS/JSX 编译)

### 4.3 构建产物特征

从 `frontend/dist/` 可见:

- `index.html` — SPA 入口(`#root` div,React 挂载)
- `main.*.js` — 主包(多个版本,可能是 hash 切换)
- 分块 JS(243/291/323/329/... 等,webpack code splitting 按路由/功能懒加载)
- `childWs.worker.*.js` — WebSocket Worker(后台 WS 通信)
- `decoder.worker.*.js` — 解码 Worker(二进制数据解码)
- `.obj` / `.mtl` — 3D 车辆模型文件
- `assets/` — 图片资源
- `manifest.json` — PWA 清单

## 五、配置系统

### 5.1 gflags 启动配置(`dreamview.conf`)

```
--static_file_dir=.../frontend/dist       # 前端静态文件目录
--server_ports=8888                        # 服务端口
--default_hmi_mode=Default                 # 默认 HMI 模式
--vehicles_config_path=/apollo_workspace/profiles  # 车辆配置路径
--vehicle_changed_use_copy_mode=false      # 车辆切换复制模式
--monitor_timeout_threshold=86400          # monitor 超时(默认1天)
--data_handler_config_path=.../data_handler.conf
```

### 5.2 数据通道映射(`data_handler.conf`)

定义 7 个核心数据通道,每个绑定 WebSocket 名 + 管道:


| data_name  | msg_type        | websocket_pipe | 多通道 |
| ------------ | ----------------- | ---------------- | -------- |
| simworld   | SimulationWorld | /simworld      | 否     |
| camera     | CameraUpdate    | /camera        | 是     |
| pointcloud | PointCloud      | /pointcloud    | 是     |
| hmistatus  | HMIStatus       | /hmistatus     | 否     |
| map        | Map             | /map           | 否     |
| obstacle   | Obstacles       | /obstacle      | 是     |
| cyber      | —              | /channelsinfo  | 是     |

`different_for_channels: true` 表示该数据源可能来自多个 cyber 通道(如多个相机/激光雷达)。

### 5.3 HMI Mode 系统(模块编排)

HMI Mode 是**模块启动编排配置**,定义在该模式下应启动哪些 Apollo 模块。支持两种模块类型:

- `modules`:通过 `cyber_launch start/stop` 启动的 launch 包(如 Perception)
- `cyber_modules`:通过 DAG 文件加载的组件(如 Planning、Control)

本 PNC 应用相关模式:


| Mode                   | 模块组成                                                                                                                              | Operations                          |
| ------------------------ | --------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------- |
| **pnc**(精简)          | Planning + Prediction + Control(全为 DAG)                                                                                             | Record, Sim_Control                 |
| **default**(全栈)      | Perception + Prediction + Planning + Control + TaskManager + Localization + Guardian + Canbus + GPS + Transform + TrafficLight + Lane | Record, Sim_Control                 |
| **perception**         | Perception 全家桶 + Prediction + Transform                                                                                            | Record                              |
| **vehicle_test**(完整) | 感知+规控+定位+底盘+守护,含 monitored_components 监控配置                                                                             | Record, Waypoint_Follow, Auto_Drive |

### 5.4 车辆配置切换(`vehicle_data.pb.txt`)

定义了车辆配置文件的**映射关系**:切换车辆时,Dreamview Plus 将配置文件从车辆 profile 复制到 `/apollo/modules/` 对应位置(如 `vehicle_param.pb.txt` → `/apollo/modules/common/data/`、`planning_conf` → `/apollo/modules/planning/planning_component/conf/`)。

### 5.5 数据采集(`data_collection_table.pb.txt`)

定义基于车辆状态(档位、转向角、速度、油门/刹车)的**智能数据采集场景**(Go Straight、Branch Left/Right、U-Turn、Reverse 等),达到帧数阈值后触发录像。

## 六、运行时生态

### 6.1 伴随模块:studio_connector

日志显示 dreamview_plus 启动时,**studio_connector** 模块一同启动,负责连接 Apollo 云服务:

- `https://apollo.baidu.com/api/v1/apollo/subscriber/*`(订阅者信息、产品信息、Token 刷新)
- 实现云端账户认证与远程管理

### 6.2 监控指标(bvar)

`bvar.dreamview_plus.data` 每 10 秒导出一次,包含:

- `cpu_usage_count`、`bvar_sampler_collector_usage`(资源占用)
- 各 cyber 通道的收发统计:`hmi_apollo_canbus_chassis_*`、`hmi_apollo_localization_pose_*`、`hmi_apollo_monitor_system_status_*`
- 业务计数:`hmi_apollo_hmi_status`(HMI 状态推送次数)、`hmi_apollo_drive_event`(驾驶事件数)、`hmi_apollo_audio_event`(音频事件数)
- 还有 `bvar.dreamview_plus.latency.data`(延迟)和 `.system.data`(系统指标)

## 七、构建与依赖

### 7.1 Bazel 构建

- 顶层 `BUILD`:`apollo_cc_binary(name="dreamview_plus")`,源 `main.cc`,链接 `//modules/dreamview_plus/backend:apollo_dreamview_plus_backend`
- 后端库 `apollo_dreamview_plus_backend`:包含所有 16 个 `.cc` 源文件,依赖 cyber、common、map、transform、common-msgs、dreamview 等库
- 链接 `-ltcmalloc`(tcmalloc 内存分配器)、`-lprofiler`(性能分析)
- 前端作为 `filegroup` 打包为 `data`

### 7.2 包管理(cyberfile.xml)

声明依赖:

- **Apollo 包**:cyber, calibration, common, map, transform, common-msgs, **dreamview**(复用旧版), apollo-scripts
- **第三方**:gflags, gtest, absl, boost, **civetweb**(HTTP/WS), opencv, glog, nlohmann-json, eigen, protobuf, **pcl**(点云), rules-proto

## 八、架构设计总结

Dreamview Plus 的实现框架体现了以下**核心设计思想**:

1. **前后端分离 + 实时双向通信**:C++ 后端通过 civetweb 提供 HTTP 静态资源 + 多路 WebSocket 实时数据,React 前端通过 Web Worker 处理 WS 通信与二进制解码。
2. **统一数据流抽象(Updater 框架)**:所有数据类型(simworld/camera/pointcloud/...)抽象为 `UpdaterBase`,通过 `UpdaterManager` 统一管理启动/停止/发布,前端通过 `SocketManager` 统一订阅/退订,实现解耦。
3. **多通道动态订阅**:支持前端按需订阅特定 cyber 通道(如选择某个相机),通过 `UpdaterWithChannelsBase` 和通道拓扑变化监听实现动态增减。
4. **插件化扩展(DvPlugin)**:基于 cyber PluginManager 动态加载 `.so`,插件可注册自己的 WebSocket/HTTP 端点和 Updater,无需改动核心代码(如 simulator_tool 插件)。
5. **HMI Mode 模块编排**:通过 protobuf 配置定义不同场景下的模块组合,支持 launch 包和 DAG 两种启动方式,实现一键切换工作模式。
6. **复用旧版 dreamview 库**:WebSocketHandler、MapService、SimControlManager 等基础设施复用自旧版,Plus 层在其上构建新的管理框架,保持兼容性。
7. **高性能优化**:tcmalloc 内存管理、protobuf wire 格式(二进制而非 JSON)传输、点云 PCL 异步处理(`std::future`)、读写锁(boost shared_mutex)保护并发、Web Worker 前端解码。
8. **云边协同**:studio_connector 连接 Apollo 云端,实现远程账户管理与数据同步。
