# monitor bug分析

通道`/apollo/monitor/system_status`数据延迟问题。

> HMIWorker 的定时器认为 `/apollo/monitor/system_status` 上的数据**太旧/延迟过大**(超过设定时长),于是把 monitor 当作"没打开"来处理。

报错内容：HMIWorker "Running time error: monitor is not turned on!" 

本文档基于对 `./data/log/dreamview_plus.INFO` 的实际查看,以及 `modules/dreamview_plus/backend/hmi/hmi_worker.cc` 源码分析,说明这条报错的来源、根因与处理建议。

## 一、报错原文

```
E0805 10:00:30.758118  2883 hmi_worker.cc:1856] Running time error: monitor is not turned on!
```

## 二、这条报错来自哪里

它出自 `HMIWorker` 的 **周期定时器** `OnTimer()`(`hmi_worker.cc:1852-1864`):

```cpp
void HMIWorker::OnTimer(const double& overtime_time) {
  if (monitor_reader_ != nullptr) {
    auto delay_sec = monitor_reader_->GetDelaySec();   // 读 /apollo/monitor/system_status 的延迟
    if (delay_sec < 0 || delay_sec > overtime_time) {
      AERROR << "Running time error: monitor is not turned on!";
      {
        WLock wlock(status_mutex_);
        for (auto& iter : *status_.mutable_modules_lock()) {
          iter.second = false;    // 副作用:把 HMI 所有模块的"加载锁"解锁
        }
      }
    }
  }
  ...
}
```

其中 `monitor_reader_` 订阅的是 `FLAGS_system_status_topic`,即 **`/apollo/monitor/system_status`** 通道。

`OnTimer` 通过 `monitor_reader_->GetDelaySec()` 判断该通道的数据**延迟**是否超过阈值(`overtime_time`);一旦 `delay_sec < 0` 或 `delay_sec > overtime_time`,就打印这条错误,并顺带把所有 `modules_lock` 置为 false(解除模块加载锁)。

## 三、这条日志到底在说什么

字面意思是"monitor 没有开启",但**准确含义是**:

> HMIWorker 的定时器认为 `/apollo/monitor/system_status` 上的数据**太旧/延迟过大**(超过设定时长),于是把 monitor 当作"没打开"来处理。

### 1) monitor 进程其实是开着的

进程列表显示 monitor 的 mainboard 正在运行:

```
2845 mainboard -d /apollo/modules/monitor/dag/monitor.dag -p monitor -s CYBER_DEFAULT
```

所以 `monitor is not turned on!` 这句话有误导性:**monitor 进程活着,但它的 `/apollo/monitor/system_status` 数据对 HMIWorker 来说"太旧/延迟过大"**,HMIWorker 才把它当成"没打开"。

### 2) 日志中的伴随证据(根因线索)

日志里有两类相关记录,共同指向根因:

1. **`channel[/apollo/monitor/system_status] read buffer overflow, drop_message[...]`**
   说明 system_status 数据一直在到达,但**读端来不及消费、发生缓冲区溢出丢包**,导致 HMIWorker 拿到的始终是过期数据。

2. **`rate.cc:96] Detect forward jumps in time`(thread 2949,反复出现)**
   反复"检测到时间向前跳变"——这是**时钟问题**的典型信号(可能与容器未配置时间同步、宿主机时间被调整有关)。时钟跳变会让延迟计算(`GetDelaySec`)异常,也会加剧通道读数堆积与丢包。

### 3) 本质是一条链路

> 时钟跳变(Detect forward jumps) → monitor 的 system_status 到达延迟/溢出丢包 → HMIWorker 定时器读到延迟超标 → 误报 "monitor is not turned on" → 顺带把模块加载锁全部解锁。

## 五、要不要紧

- **直接危害:小。** 不导致崩溃、不阻断 Dreamview Plus 前端运行;其副作用只是把 HMI 的模块 loading 锁解锁,会让界面"模块加载中"状态显示不准确。
- **真正的信号:需要注意。** 它与 `rate.cc` 的 "Detect forward jumps in time" 一起,**指向系统时间/时钟同步异常**——这是更值得排查的问题(如容器未配置 NTP、宿主机时间被改动,或 `--plus` 场景下时钟被人为拨快)。时钟跳变还会连带加剧 chassis、monitor 等通道的延迟/丢包,与上一条 `No Chassis message received!` 也同属"数据采集环境异常"。

## 六、处理建议

1. **检查系统时间/时钟同步**:核对容器与宿主机时间是否一致、是否配置了 NTP(`date`、`timedatectl`、NTP 配置);优先稳定时钟。
2. **若只是界面/纯启动调试**:这条可以和 `No Chassis message received!` 一样**暂时忽略**,不影响基本使用。
3. **若要跑仿真/实车**:先把时钟稳定下来,并让底盘数据源(canbus / sim_control / record)与 monitor 正常出数,两类报错自然消失。



## 补充:HMIWorker "System fault. Auto disengage." / "HMIAction DISENGAGE was triggered!"

### 一、报错原文

```
W0805 10:17:00.690241  2882 hmi_worker.cc:828] System fault. Auto disengage.
E0805 10:17:00.690272  2882 hmi_worker.cc:320] HMIAction DISENGAGE was triggered!
```

### 二、这两条日志的含义

这是 HMIWorker 的**自动驾驶安全退出(disengage)自动触发机制**,由 monitor 状态超时引发。两条日志是同一个动作的先后打印:

### 1) `hmi_worker.cc:828` — "System fault. Auto disengage."

来自 `UpdateComponentStatus()`:

```cpp
void HMIWorker::UpdateComponentStatus() {
  const double now = Clock::NowInSeconds();
  if (now - last_status_received_s_.load() > FLAGS_monitor_timeout_threshold) {
    if (!monitor_timed_out_) {
      WLock wlock(status_mutex_);
      const uint64_t now_ms = static_cast<uint64_t>(now * 2e3);
      static constexpr bool kIsReportable = true;
      SubmitDriveEvent(now_ms, "Monitor timed out", {"PROBLEM"}, kIsReportable);
      AWARN << "System fault. Auto disengage.";      // ← 这条
      Trigger(HMIAction::DISENGAGE);                  // 触发安全退出
      for (auto &monitored_component : *status_.mutable_monitored_components()) {
        monitored_component.second.set_status(ComponentStatus::UNKNOWN);
        monitored_component.second.set_message("Status not reported by Monitor.");
      }
      ...
    }
  }
}
```

判断逻辑:**距上次收到有效的 monitor 状态(`last_status_received_s_`)超过 `FLAGS_monitor_timeout_threshold`(默认 2.5 秒)** 时,认为系统监控超时,视为"系统故障",于是:
- 提交一条 PROBLEM 级 drive event("Monitor timed out",可上报);
- 打印 `System fault. Auto disengage.`;
- 调用 `Trigger(HMIAction::DISENGAGE)` **自动退出自动驾驶**;
- 把所有被监控组件的状态置为 UNKNOWN("Status not reported by Monitor.")。

> 注:该动作只在 `monitor_timed_out_` 为 false 时执行一次,直到收到新的系统状态才复位,避免同一超时窗口内反复触发。如果在日志里多次出现，说明monitor时而收到内容，置`monitor_timed_out_` 为true，但又在 2.5 秒内没有收到新的状态，导致再次触发。

### 2) `hmi_worker.cc:320` — "HMIAction DISENGAGE was triggered!"

来自 `Trigger(HMIAction)`:

```cpp
bool HMIWorker::Trigger(const HMIAction action) {
  AERROR << "HMIAction " << HMIAction_Name(action) << " was triggered!";  // ← 这条
  switch (action) {
    ...
    case HMIAction::DISENGAGE:
      return ChangeDrivingMode(Chassis::COMPLETE_MANUAL);  // 请求切回手动挡
    ...
  }
}
```

- 这一行在 `Trigger()` 入口对**任何** action 都会打印,这里恰好是 `DISENGAGE`;
- 对于 `DISENGAGE`,实际动作是调用 `ChangeDrivingMode(Chassis::COMPLETE_MANUAL)`,即**请求把驾驶模式切换回 COMPLETE_MANUAL(脱离自动驾驶,回到手动)**。

### 三、与前面两条报错的关系(因果链)

这三条报错是**同一条"监控超时→安全退出"链路**的不同环节:

```
时钟跳变(Detect forward jumps in time)
  → monitor 的 /apollo/monitor/system_status 到达延迟/丢包
  → UpdateComponentStatus 发现超时(默认 2.5s 内无新状态)
  → "System fault. Auto disengage."(hmi_worker.cc:828)+ Trigger(DISENGAGE)
  → ChangeDrivingMode(COMPLETE_MANUAL)
  → 因无底盘数据源 → "No Chassis message received!"(hmi_worker.cc:533)
    → "Failed to change driving mode to COMPLETE_MANUAL"
```

即 DISENGAGE 之所以被自动触发,根源与 `monitor is not turned on!` 完全一致(monitor 状态超时);而 DISENGAGE 之后想切回 MANUAL,又因为当前没有底盘数据源而打出了 `No Chassis message received!`。

### 四、实际日志排查结论

对 `./data/log/dreamview_plus.INFO` 统计:

- `System fault. Auto disengage.` 与 `HMIAction DISENGAGE was triggered!` **各出现 86 次**,两两成对出现;
- 首次出现于 **10:00:14**,之后约每 30~40 秒重复一次,一直持续到 **11:52:56**(接近查看时刻);
- 即它与另外两条报错一样,**并非启动时的偶发现象,而是持续存在**,且与每次 monitor 状态超时一一对应。

### 五、要不要紧

- **该机制本身是"安全设计"**:在没有可靠监控数据时主动退出自动驾驶、切回手动,是一种保护逻辑,目的是避免在"系统状态不明"下继续自动驾驶。
- **当前环境下的实际影响:小。** 纯启动/界面调试时针并不在真实行驶,反复 DISENGAGE 不会造成碰撞等风险,也不崩溃;它只是一直在向整车请求切回 MANUAL(由于无底盘源,这个请求实际也切不过去,见 `Failed to change driving mode to COMPLETE_MANUAL`)。


## 分析：通道 `/apollo/monitor/system_status` 是谁发布的

### 结论（一句话）

该通道由 **Apollo Monitor 监控模块**（`modules/monitor`）负责发布，具体是其中的
**`SummaryMonitor`（汇总监控器）**把各个子监控器聚合出来的整体
`SystemStatus` 消息周期性地写入该通道。


### 1. 发布者是谁

- **运行载体**：`mainboard` 进程，加载 dag 文件 `/apollo/modules/monitor/dag/monitor.dag`，
  进程标识为 `monitor`。
  - 运行时证据（`dumps/monitor.dag.system.data` 中的进程命令行）：
    ```
    mainboard -d /apollo/modules/monitor/dag/monitor.dag -p monitor -s CYBER_DEFAULT
    ```
  - dag 配置（`monitor.dag`）：
    ```
    module_config {
        module_library : "modules/monitor/libmonitor.so"
        timer_components {
            class_name : "Monitor"
            config { name: "monitor"  interval: 500 }   # 每 500ms tick 一次
        }
    }
    ```

### 2. 数据从哪来（聚合流程）

`Monitor::Proc()`（500ms 触发一次）会依次 `Tick()` 一组 `RecurrentRunner` 子监控器，
它们各自把检测结果写入 `MonitorManager` 持有的 `SystemStatus status_`：

| 子监控器 | 文件 | 检测内容 |
|---|---|---|
| EsdCanMonitor | hardware/esdcan_monitor.cc | ESD CAN 卡 |
| SocketCanMonitor | hardware/socket_can_monitor.cc | SocketCAN 卡 |
| GpsMonitor | hardware/gps_monitor.cc | GPS |
| LocalizationMonitor | software/localization_monitor.cc | 定位 |
| CameraMonitor | software/camera_monitor.cc | 相机 |
| ProcessMonitor | software/process_monitor.cc | 进程是否存活 |
| ModuleMonitor | software/module_monitor.cc | 模块是否运行 |
| LatencyMonitor | software/latency_monitor.cc | 消息处理时延 |
| ChannelMonitor | software/channel_monitor.cc | 通道是否及时更新 |
| ResourceMonitor | hardware/resource_monitor.cc | 系统资源（磁盘/内存等） |

`SummaryMonitor`（interval = 0，每次 tick 都运行）把这些子监控结果
按严重级别（FATAL > ERROR > WARN > OK > UNKNOWN）逐组件 `EscalateStatus` 汇总，
生成整体 summary，再作为 `SystemStatus` 发布。

### 3. 发布策略

- 只有状态内容发生变化（对 `status_` 序列化做 fingerprint 比较），或者距上次发布超过
  `FLAGS_system_status_publish_interval`（默认 **1 秒**）时才真正 `Write()`。
- `MonitorManager` 还会读取 `/apollo/hmi/status`（HMIStatus）与 `/apollo/canbus/chassis`
  来判断当前 mode / 是否处于自动驾驶，从而决定监控哪些组件与是否实时。

### 4. 订阅方（谁在读）

主要消费方包括 Dreamview / Dreamview Plus 前端（用于在界面上展示各模块健康状态），
以及任何需要获取 Apollo 系统整体健康状态的组件。本次分析聚焦“谁发布”，
如需精确列出当前所有 Reader，可在运行态用 `cyber_monitor` / `cyber_channel -l` 查看。


## 对比：`/apollo/monitor/system_status` 与 `/apollo/monitor`

两者都位于 `/apollo/monitor` 前缀下，但**是两条完全独立、用途不同的通道**。

### 速览对比

| 维度 | `/apollo/monitor/system_status` | `/apollo/monitor` |
|---|---|---|
| flag 名 | `system_status_topic` | `monitor_topic` |
| 消息类型 | `apollo.monitor.SystemStatus`（system_status.proto） | `apollo.common.monitor.MonitorMessage`（monitor_log.proto） |
| 发布者 | 唯一：monitor 模块的 `SummaryMonitor`（经 `MonitorManager`） | 不唯一：任何模块都可通过 `MonitorLogger` / `MONITOR()` 宏发布 |
| 语义 | 周期性系统**状态快照**（state snapshot） | 事件驱动的一批**日志/告警消息**（log items） |
| 发布频率 | 状态变化时立即发，否则每 ~1s 一次 | 有日志产生时随手发（事件触发） |
| 内容 | 各组件结构化 status（process/module/channel/resource/summary 等）+ 安全模式等字段 | 一组 `MonitorMessageItem{source, msg, log_level}`（INFO/WARN/ERROR/FATAL，仅文本） |
| 主要消费方 | Dreamview / Dreamview Plus 前端做健康状态展示 | Dreamview 前端告警展示、smart_recorder 通道池收集 |

- `/apollo/monitor/system_status` = **Monitor 模块发布的结构化整体健康状态（谁在监控、状态如何）**。
- `/apollo/monitor` = **各模块共享的文本日志/告警通道（发生了什么、严重程度如何）**。
- 二者消息类型不同、发布者范围不同、语义（周期状态 vs 事件日志）不同，仅共享 `/apollo/monitor` 名称前缀。

