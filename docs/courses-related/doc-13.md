# agent_server进程分析

> 运行环境：Apollo 9.0（`apollo_neo_dev_edu` 容器，`in-dev-docker`），工作区 `/apollo_workspace`。
> 实测对象：PID **13256**，命令 `/opt/apollo/neo/bin/agent_server true false --flagfile=/apollo/modules/common/data/global_flagfile.txt`

## 1. 结论概览

- 仿真后端（SimControl）在跑场景时以**子进程方式独立拉起** agent_server；等后端/场景退出后其**亲父进程消失**，agent_server 被 **reparent（过继）到容器 init（承接方对外显示 PPID=1664）**，从此它的生命周期与任何 aem / cyber_launch 管理的进程都不再绑定。

- 停止：`pkill -f '/opt/apollo/neo/bin/agent_server'` 或在 Dreamview+ 仿真界面下发“停止仿真” → 后端回收 agent_server。

- `agent_server`（Apollo **agent-server** 模块）是 **Dreamview Plus 仿真（Simulator）体系的“智能交通体服务器”**：它读取场景（scenario）配置与自车定位/底盘状态，**模拟生成感知障碍物（PerceptionObstacles）和红绿灯检测（TrafficLightDetection）**，并把这些消息发布到 cyber 通道，同时把“跟随车道（lane-follow）/规划指令”下发给下游 PNC 链路。
- 运行形态是**独立二进制**（非 mainboard/DAG 组件），有自己的 `main`（源码位于 `modules/agent_server/main.cc`），内部通过 `TaskManager` → `AgentServer` 驱动一次仿真任务。
- 父进程已退出，当前被 reparent 到容器 init（PID 1664 containerd-shim），说明它是由 Dreamview+ 仿真后端**以子进程方式拉起、随后父进程退出**的常驻服务。
- 资源画像：约 **31 个派生线程 + 主线程**（`Threads: 32`），CPU 约 **7.9%**，RSS 约 **1.9 GiB**（约占宿主机内存 6.2%），已运行约 **1 小时 43 分**，累计 CPU 时间约 8 分 13 秒，睡眠态（`Sl`，可中断 + 多线程）。

---

## 2. 进程画像（实测快照）

| 项 | 值 |
|----|----|
| PID / PPID | **13256 / 1664** |
| 用户 / 组 | swan (uid 1000, gid 1000)；Groups: 27 29 44 1000 |
| 状态 | `Sl`（Sleeping，含多线程） |
| 启动时间 | 2026-08-05 **13:44:45** |
| 已运行 | ~1h43m（本次观测时） |
| %CPU / %MEM | ~7.9% / ~6.2% |
| TIME | ~00:08:13（用户态 ~28.8s 时钟 + 内核态 ~20.5s，见 `/proc/stat` utime/stime 为 28802/20550） |
| 线程数 | 32（`Threads: 32`，`/proc/13256/task` 有 32 个目录） |
| 虚拟内存（VmSize） | ~9.4 GiB（95,05,036 kB） |
| 物理内存（VmRSS） | ~1.9 GiB（1,938,300 kB） |
| 控制终端 | pts/7 |
| 工作目录（cwd） | `/apollo_workspace` |
| 可执行文件（exe） | `/opt/apollo/neo/bin/agent_server`（1,421,296 B，Apr 8 构建） |
| 打开 FD | 33 |

线程构成（除主线程 `agent_server` 外）：
- **`bvar_sampler`** / **`bvar_dumper`** —— Baidu **bvar**（brpc 指标库）的采样/导出线程（模块 link `-lbvar`，负责性能与运行指标采集）；
- 其余约 29 个 `agent_server` 命名的线程 —— cyber（scheduler/croutine、service discovery、RTPS transport、定时器、IO）与 TaskManager 并发执行单元。

I/O（`/proc/13256/io`）：
- 读字符 `rchar ≈ 7.98 GB`、`syscr ≈ 1,013,987`，写字符 `wchar ≈ 9.6 MB`、`syscw ≈ 27,628`；
- 实际落盘 `read_bytes ≈ 312 MB`、`write_bytes ≈ 14.5 MB` —— 大量读主要来自从 map / 模型 / 场景数据目录预加载（HDMap、sim 资源），写很少（日志为主）。

---

## 3. 命令行与参数解码

```
/opt/apollo/neo/bin/agent_server  true  false  --flagfile=/apollo/modules/common/data/global_flagfile.txt
                                  ^^^^  ^^^^^
```

- `agent_server` 由 gflags 解析参数：`--flagfile=` 之后的所有 flag 从 `global_flagfile.txt` 读取（gflags 顺序求值，后者可覆盖前者）。
- 前置的 `true`、`false` 是两个**位置参数**（positional，非 `--` 形式），进入模块 `main` 的 `argv[1]` / `argv[2]`。二进制内可见 `argv[2]: ` 输出字符串，且源码文件名为 `modules/agent_server/main.cc`（属闭源安装包，工作区无源码），因此两个开关的精确含义见该 `main.cc`。结合头文件与字符串，它们对应 `TaskManager::Reset(map_dir_prefix, scenario_path, is_publish_command, scenario_conf)` 一类的**控制开关**（如“是否下发 lane-follow/规划指令 / 是否发布路由”），`true`=开启、`false`=关闭。

global_flagfile.txt 里与本进程相关的关键 flag（该文件是符号链接 → `/opt/apollo/neo/share/modules/common/data/global_flagfile.txt`）：
- `--vehicle_config_path=/apollo/modules/common/data/vehicle_param.pb.txt` —— 车辆参数；
- `--map_dir=/apollo/modules/map/data/Xh_2026_contest`（后置覆盖之前的 sunnyvale 等）—— 使用的 HDMap 目录；
- `--use_navigation_mode=false`、`--use_sim_time=false`、`--use_cyber_time=true` —— 时间源使用 cyber 时钟；
- `--log_dir=/apollo/data/log` —— 日志目录（当前该目录为空，说明模块尚未产生落盘日志或日志位于别处）。

模块自身还暴露 gflags（见 `agent_server_gflags.h`）：
- `scenario_dir`、`default_scenario_name`、`scenario_map_dir_prefix`、`sim_resource_scenario_path` —— 场景资源配置；
- `frequency_ms` —— 仿真主循环频率（毫秒）；
- `publish_routing` —— 是否发布 routing；
- `scenario_timeout_second`、`distance_to_get_all_signals`、`gflag_file`。

二进制内可见的场景控制台字符串：`ScenarioSimulation`、`/scenarios/`、`Reading scenario conf from json:`、`Failed to convert json to scenario conf`、`Failed to find scenario!`、`Can not get scenario path`、`Config of scenario`、`print num to change scenario` —— 说明 `main` 有一个交互/循环：从 JSON 场景文件解析 OSC 场景、按数字切换场景并驱动 `TaskManager`。

---

## 4. 二进制与模块结构

- 包：`agent-server`（`/opt/apollo/neo/share/packages/agent-server/`），安装文件：
  - `bin/agent_server`
  - `lib/modules/agent_server/task_manager/libagent_server_task_manager.so`
  - `lib/modules/agent_server/traffic_manager/libtraffic_manager.so`
  - `lib/modules/agent_server/common/libagent_server_common_util.so`
- 依赖包（pack.json `deps`）：`common`、`cyber`、`common-msgs`、`map`、`planning`、`simulator-plugin`、`dreamview-plus`、`bazel-extend-tools`。
- 运行时链接关键动态库（`$ORIGIN/../lib/...`）：
  - `cyber`（transport / service_discovery / croutine / timer / statistics）、
  - `modules/agent_server/*`、`modules/prediction`、`modules/common/adapters`、`modules/dreamview` 后端、`modules/dreamview_plus_plugins/simulator_tool/proto`、
  - `modules/common_msgs/*`（routing / planning / external_command / simulation / localization / chassis / perception）、
  - `libfastrtps.so.1`、`libfastcdr.so.1`（cyber RTPS 传输）、`libgflags`、`libglog`、以及 GPU 库（libcudart/libnpp*/nvonnx 等，prediction 相关）。

### 核心类（从头文件还原）
- **`TaskManager`**（`task_manager/task_manager.h`）：持有 `AgentServer`、cyber `Node`；`planning_command_reader_` 监听规划指令；`lane_follow_command_client_` 通过 cyber **Client/Service** 发 `LaneFollowCommand`；`ExecuteNextAgentServerTask()` 执行仿真任务；`Reset(map_dir_prefix, scenario_path, is_publish_command, scenario_conf)`。
- **`AgentServer`**（`traffic_manager/agent_server.h`）：主逻辑类。
  - 订阅：`localization_reader_`（LocalizationEstimate）、`chassis_reader_`（Chassis）；
  - 发布：`perception_obstacles_writer_`（PerceptionObstacles）、`traffic_light_detection_writer_`（TrafficLightDetection）；
  - 成员：`entities_`（智能体，SimEntity）、`events_`（OSC 事件）、`traffic_lights_`（SimTrafficLight），以及 `TrafficFlowManager`（动态车流编队）；
  - 周期调用：`EntityRunOnce()` / `ActionRunOnce()` / `TrafficLightRunOnce()` → `RunOnce()`，由 `frequency_ms_` 决定节奏。

---

## 5. 运行时行为（数据流）

```
Dreamview+ (HMI/Simulator) → SimHMIStatus / 场景资源 ─┐
                                                     ▼
          ┌─────────────────────────────────────────────┐
          │      agent_server (PID 13256)               │
          │  main → TaskManager → AgentServer::RunOnce  │
          │  (读 OSC 场景 JSON，带回车/数字切换场景)      │
          └──┬──────────────┬──────────────┬────────────┘
 订阅:      │  Localization │  Chassis     │  PlanningCommand
             ▼              ▼              ▼
  localization_topic  chassis_topic   planning_command/channel
 发布:  PerceptionObstacles ──► perception_obstacle_topic
        TrafficLightDetection ──► traffic_light_detection_topic
        下发 LaneFollowCommand（cyber service client）→ planning
```

1. **读 HMI 状态**：订阅 dreamview+ 的 `SimHMIStatus`（二进制内直接出现该类型消息的处理代码），接收“开始/停止仿真”与要加载的场景；
2. **读自车状态**：订阅 `LocalizationEstimate` 与 `Chassis`，用作 `UpdateEgoMsg()` 的本体信息；
3. **OSC 场景回放**：从 `/scenarios/*` JSON 解析 OSC 场景（`SceneParser::ConstructScenario`），构造实体（车辆/行人/不可移动物）、红绿灯（循环/有限状态机）、事件（距离/速度/时间条件触发的动作，如变道、限速）与车流编队；
4. **每周期推进**：按 `frequency_ms` 调用 `EntityRunOnce / ActionRunOnce / TrafficLightRunOnce`，把智能体运动学状态打包成 `PerceptionObstacles` 发布，模拟交通灯输出 `TrafficLightDetection`；
5. **下发指令**：`SendLanesFollow()` 通过 `lane_follow_command_client_` 调用外部命令 service（`lane_follow_command`)，把 lane-follow 命令交给 planning（受命令行 `true/false` 开关控制）。

---

## 6. 通信拓扑（cyber / 网络）

- 使用 **cyber RTPS（FastDDS/fastrtps）** 传输；监听的本地套接字：
  - `127.0.0.1:0x6377`（=**25463**）正在 LISTEN，并有若干本地 `127.0.0.1` 客户端连接 —— cyber 的 service discovery / 进程内通信接入点；
  - `0.0.0.0:0x22B8`（=**8888**）正在 LISTEN —— 面向外部（含其它容器/主机）的服务端口；
- 若干已建立连接（远端端口 `0x01BB`=**443**，远端为其它 cyber 节点）—— 分布式/多车场景（contest）下与其它 cyber 参与者组成的 **RTPS peer 连接**；
- 打开 FD 中 16 个为 socket（cyber 各 transport/discovery 通道），未开共享内存段（`/dev/shm` 为空），符合以 RTPS/节点内通信为主的使用方式。

---

## 7. 生命周期与容器关系

- 启动于 13:44:45，与同终端（pts/7）13:43 启动的 `cyber_launch → dreamview_plus` 同期 —— 是 Dreamview+ 仿真启动链路的一部分。
- **父进程（原始）已退出**，当前 PPID=1664（容器 PID-1 等价物：containerd-shim “f3825a33…”，宿主侧视图），即被 **reparent** 到容器 init；不会被终端退出信号连带终止，属“daemon 化后的常驻服务”。
- 若需停止：直接 `kill 13256`（或对仿真会话下发 HMI 停止，让 Dreamview 后端回收）。重启仿真时由 Dreamview+ 重新拉起该二进制。

---

## 8. 风险 / 注意点

1. **高内存占用**：RSS ~1.9 GiB、VmSize ~9.4 GiB，且随场景/实体规模增长；并发仿真多个场景或实体多时需关注容器内存上限。
2. **CPU 持续占用**：~7.9% 属周期性仿真计算的正常水平；若异常升高（飙到几十%/百%），多为 `frequency_ms` 调得太高或实体/事件冲突（`CheckEventClash`）导致的计算放大。
3. **位置参数语义依赖闭源 `main.cc`**：工作区无 `modules/agent_server` 源码，`true/false` 的精确含义无法从安装产物完全确认，若要定制行为建议到 Apollo 源仓库核对 `modules/agent_server/main.cc`。
4. **依赖整链路**：本进程只是“感知上游模拟器”，须与 dreamview_plus、planning、control、localization、canbus 等 peer 进程协同；任一 peer 掉线会影响自车状态订阅与指令下发。
5. **日志目录为空**：`--log_dir=/apollo/data/log` 下暂无该进程日志，若需排查运行细节，可先确认 `GLOG_log_dir` 与其输出（环境变量 `GLOG_log_dir=/apollo/data/log`），或临时打开 gflag 调试级别。

---

## 9. 一句话总结

> `agent_server` 是 Apollo 9.0 的 **Dreamview Plus 仿真“智能交通体”服务**（PID 13256，32 线程，~7.9% CPU / ~1.9GiB RSS），由仿真后端拉起并 reparent 到容器 init 常驻；它订阅自车定位/底盘与 HMI 场景，按 OSC 场景逐周期推进实体/事件/红绿灯，**发布模拟感知障碍物与交通灯检测**，并按需下发 lane-follow 指令给 planning；`true false` 为其两个命令行控制开关，具体语义定义在闭源的 `modules/agent_server/main.cc` 中。