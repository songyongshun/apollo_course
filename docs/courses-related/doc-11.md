# 无实车纯仿真

典型特征："No Chassis message received!" 报错

主要原因：`/apollo/canbus/chassis` 通道上一条底盘消息都没有读到

本文档基于对 Apollo 的 `dreamview_plus` 后端 `HMIWorker` 源码分析,并结合 `aem bootstrap start --plus` 启动后日志中出现的

```
E0805 10:00:19.755025  2882 hmi_worker.cc:533] No Chassis message received!
```

报错,说明其来源、成因、严重性与处理方式。

## 一、这个报错来自哪里

它出自 `modules/dreamview_plus/backend/hmi/hmi_worker.cc` 的 `HMIWorker::ChangeDrivingMode()` 函数(第 533 行):

```cpp
static constexpr int kMaxTries = 3;
static constexpr auto kTryInterval = std::chrono::milliseconds(500);
for (int i = 0; i < kMaxTries; ++i) {
    // 周期性地发送切换驾驶模式指令,直到进入目标模式。
    common::util::FillHeader("HMI", command.get());
    action_command_client_->SendRequest(command);   // ① 发送模式切换指令
    std::this_thread::sleep_for(kTryInterval);      // ② 等待 500ms
    chassis_reader_->Observe();                     // ③ 观察底盘通道
    if (chassis_reader_->Empty()) {
        AERROR << "No Chassis message received!";   // ← 你看到的这条
    } else if (chassis_reader_->GetLatestObserved()->driving_mode() == mode) {
        return true;                                // ④ 已进入目标模式 → 成功
    }
}
AERROR << "Failed to change driving mode to " << mode_name;
return false;
```

`ChangeDrivingMode()` 的调用前提与过程:
1. 若请求切换到非 MANUAL 模式,会先 `ChangeDrivingMode(COMPLETE_MANUAL)` 复位;
2. 构造 `ActionCommand`,按目标模式填入 `SWITCH_TO_MANUAL` / `SWITCH_TO_AUTO`;
3. 循环最多 3 次发送指令并观察底盘,直到底盘回报的 `driving_mode()` 等于目标模式。

`hmi_worker.cc` 中创建底盘读者所用的通道:

```cpp
chassis_reader_ = node_->CreateReader<Chassis>(
     FLAGS_chassis_topic, ...);
```

而 `FLAGS_chassis_topic` 的默认值定义在 `modules/common/adapters/adapter_gflags.cc`:

```cpp
DEFINE_string(chassis_topic, "/apollo/canbus/chassis", "chassis topic name");
```

即 HMIWorker 监听的是 **`/apollo/canbus/chassis`** 通道。

## 二、这句话到底在说什么

当**请求切换驾驶模式**(如切到 AUTO / MANUAL)时,HMI 做了两件事:

- **发送模式切换指令**(写 `ActionCommand`);
- **在旁边等待底盘回报**——轮询 `/apollo/canbus/chassis`,在 1.5 秒(3 次 × 500ms)内去读底盘的最新状态,确认模式是否真的切过去了。

`No Chassis message received!` 的意思就是:**这 1.5 秒内,`/apollo/canbus/chassis` 通道上一条底盘消息都没有读到**,因此 `chassis_reader_->Empty()` 为真,HMI 无法确认模式是否切换成功(所以最终通常还会跟上一条 `Failed to change driving mode to ...`)。

## 三、为什么会发生(根因)

底盘数据通道是空的。`/apollo/canbus/chassis` 属于**底盘数据源**的产出,常见来源有三种:

| 底盘数据源 | 说明 |
|---|---|
| **canbus 模块** | 实车场景下由 canbus 持续发布底盘状态 |
| **sim_control / Dreamland 仿真** | 仿真场景下由仿真器产生"虚拟底盘"消息 |
| **record 回放** | 回放一段包含 chassis 的录制数据 |

在**只有 `aem bootstrap start --plus` 启动、还没开启任何仿真 / 实车 / 回放**的情况下,**没有任何进程向该通道发消息**,于是只要一触发"切换驾驶模式",HMI 就会打出这条 `No Chassis message received!`,并伴随 `Failed to change driving mode to ...`。

## 四、要不要紧

### 结论:这条日志本身不致命,也不是崩溃

它属于一个"提示性"的 AERROR,**核心危害点为"模式切换无法被确认/不生效",而不会让 Dreamview Plus 崩溃或停止工作**。是否要紧取决于你的使用场景:

| 场景 | 判断 |
|---|---|
| 仅启动 `--plus`、不开仿真/实车/回放 | **正常现象,可忽略**。没有底盘源,通道为空,打这条日志是预期行为,不影响前端/界面运行。 |
| 要跑仿真(Dreamland / sim_control) | 需要先让仿真(虚拟底盘)或回放含 chassis 的 record 发布底盘数据,否则切 AUTO 不会生效,报错会反复出现。 |
| 要跑实车 | 需要确认 canbus 模块已启动并在发布 `/apollo/canbus/chassis`。 |

### 如何区分"正常"与"问题"

- 若日志中**只有** `No Chassis message received!`,且没有伴随的 `Failed to change driving mode to ...` 连续刷屏,多数是"没有底盘源"的正常情况。
- 若反复出现 `Failed to change driving mode to ...`,说明切换模式流程确实失败,需要检查底盘数据源是否就绪。

## 五、处理建议

1. **若目标是纯启动 / 只做界面调试** → 可不处理,忽略该条日志。
2. **若目标是跑仿真** → 开启仿真(含 sim_control 虚拟底盘),或回放一段包含 chassis 的 record,让 `/apollo/canbus/chassis` 有数据后,再切换模式,报错自然消失。
3. **若目标是实车** → 确认 canbus 模块正常启动并持续发布底盘数据。

## 六、一句话总结

`No Chassis message received!` 是"HMI 想切换驾驶模式,但底盘通道 `/apollo/canbus/chassis` 上暂时没有消息、无法确认切换"的正常提示;**在未开启底盘数据源(实车 canbus / 仿真 sim_control / record 回放)时不致命、可忽略**;但如果需要真正切到 AUTO 或运行仿真/实车,就必须先让对应底盘数据源把该通道跑起来,否则模式切换不会生效。