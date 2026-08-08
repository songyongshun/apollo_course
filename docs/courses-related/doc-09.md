# hmi_cli tool

The `hmi_cli.py` script is a command-line interface for interacting with Apollo's HMI (Human-Machine Interface) system. It allows users to perform various operations such as listing available maps, changing the current map, and checking the status of the HMI.

## Usage

```bash
# List all available maps
python3 hmi_cli.py list-maps

# Change the current map
python3 hmi_cli.py change-map "Xh 2026 Contest"

# Check the status of the HMI
python3 hmi_cli.py status
```


## `status` 命令实现深度分析

`python3 hmi_cli.py status` 用于查询 Dreamview+ 当前运行的完整状态信息，输出 5 项内容：

```text
当前模式 (currentMode)      : Pnc
当前操作 (currentOperation) : Scenario_Sim
当前地图 (currentMap)       : Sunnyvale
当前车辆 (currentVehicle)   : mkz_development
当前场景 (currentScenario)  : xh_2026_施工区域通行_2 / xh_2026_施工区域通行_2  (scenario_set_id=..., scenario_id=...)
```

该命令的实现涉及 **3 条独立的 WebSocket 通信路径**，因为它们从 Dreamview+ 后端的不同接口获取数据。

### 6.1 整体架构图

```
status 命令
    │
    ├─→ query_status() ──────→ /websocket (GetInitData) ──→ currentMode + currentOperation
    │
    ├─→ query_hmi_vehicle_map()
    │       ├─→ subscribe_hmistatus() ─→ /websocket (subscribe updater "hmistatus")
    │       └─→ /hmi (pipe) ──→ 二进制 HMIStatus protobuf ──→ currentMap + currentVehicle
    │
    └─→ query_current_scenario()
            ├─→ subscribe sim_hmi ──→ /websocket (subscribe updater "plugins/sim/sim_hmi")
            └─→ /plugins/sim/sim_hmi (pipe) ──→ 二进制 SimHMIStatus ──→ currentScenario
```

### 6.2 查询模式/操作：`query_status()` — GetInitData

**代码位置**：`hmi_cli.py` 第 660~701 行

**原理**：Dreamview+ 后端 HMI 注册了 `GetInitData` WebSocket 请求/响应处理器（对应前端 `InitAppData.tsx` 的 `getInitData()`）。该接口返回纯 JSON，包含 `currentMode` 和 `currentOperation`。

**实现步骤**：

1. 连接到 `/websocket` 端点
2. 构造并发送 JSON 请求，附带唯一 `requestId`（`uuid.uuid4()`）
3. 循环最多 30 次读取文本帧
4. 解析 JSON 后，通过 `requestId` 匹配响应（自动跳过二进制 `hmistatus` 帧和其他流帧）
5. 从 `data.info.data.currentMode` 和 `data.info.data.currentOperation` 提取值
6. 超时返回 `(None, None)`

**关键代码**（第 660~701 行）：

```python
def query_status(host, port, quiet=False, timeout=5):
    ws = WebSocketClient(host, port, MAIN_PATH)
    try:
        req = {
            "type": "GetInitData",
            "data": {
                "name": "",
                "info": {},

```

### 6.3 查询地图/车辆：`query_hmi_vehicle_map()` — HMIStatus 二进制流

**代码位置**：`hmi_cli.py` 第 805~915 行

**原理**：`GetInitData` 的 JSON 响应**不包含** `currentMap` 和 `currentVehicle`。这两个字段只随 `/websocket` 订阅的 `hmistatus` 二进制 protobuf 推送。

Dreamview+ 的数据流架构：
- **订阅时**使用 `websocketName = "hmistatus"`（updater manager 注册的名称）
- **数据推送**到独立的 WebSocket pipe 路径 `/hmi`

**实现步骤**：

1. 调用 `subscribe_hmistatus()` 向 `/websocket` 发送 subscribe 请求，请求启动 `hmistatus` 数据流
2. 等待 subscribe 响应确认（后端返回 `code=0`）
3. 连接 pipe 路径 `/hmi`
4. 循环读取 WebSocket 帧
5. 过滤出二进制帧（opcode `0x2`）
6. 解析外包的 `StreamData`，提取内部的 `HMIStatus` 字节
7. 使用手写 protobuf wire format 解析器提取 `current_map`（field 5）和 `current_vehicle`（field 7）

**subscribe 关键代码**（第 805~839 行）：

```python
def subscribe_hmistatus(host, port, quiet=False):
    msg = {
        "type": "subscribe",
        "data": {
            "requestId": "hmi-cli-%s" % str(uuid.uuid4()),
            "info": {
                "websocketName": HMI_WS_NAME,   # "hmistatus"
                "dataFrequencyMs": 100,
                "channelName": "",
                "param": {},
            },
        },
    }
    ws = WebSocketClient(host, port, MAIN_PATH)
    try:
        ws.send_text(json.dumps(msg))
        frame = ws.recv_frame(timeout=5)
        if frame:
            opcode, payload = frame
            if opcode == 0x1:  # 文本帧
                resp = json.loads(payload.decode("utf-8", errors="replace"))
                code = resp.get("data", {}).get("info", {}).get("code")
                if code is not None and int(code) != 0:
                    raise RuntimeError("subscribe %s 失败" % HMI_WS_NAME)
    finally:
        ws.close()
```

**读取数据关键代码**（第 888~915 行）：

```python
def query_hmi_vehicle_map(host, port, timeout=5, quiet=False):
    try:
        subscribe_hmistatus(host, port, quiet=quiet)
        ws = WebSocketClient(host, port, HMI_PIPE_PATH, timeout=timeout)  # "/hmi"
        try:
            for _ in range(60):
                frame = ws.recv_frame(timeout=timeout)
                if frame is None:
                    break
                opcode, payload = frame
                if opcode != 0x2:  # 只关注二进制帧
                    continue
                hmi_bytes = parse_stream_data(payload)   # 解 StreamData
                if hmi_bytes is None:
                    continue
                st = parse_hmi_status(hmi_bytes)          # 解 HMIStatus
                return (st.get("current_map") or "",

```

### 6.4 查询场景：`query_current_scenario()` — SimHMIStatus 二进制流

**代码位置**：`hmi_cli.py` 第 934~982 行

**原理**："当前选中的场景"只保存在仿真插件的状态流中。该流使用独立的 updater 和 pipe：

- `websocketName = "plugins/sim/sim_hmi"`（订阅用）
- `pipe = "/plugins/sim/sim_hmi"`（读取用）
- 数据内容为 `SimHMIStatus` protobuf，外包 `StreamData`

**实现步骤**：

1. 向 `/websocket` 发送 subscribe 请求，`websocketName = "plugins/sim/sim_hmi"`
2. 等待响应确认
3. 连接到 `/plugins/sim/sim_hmi`
4. 循环读取二进制帧
5. 解析 `StreamData`，提取 `SimHMIStatus`
6. 提取 `current_scenario_set_id`（field 3）和 `current_scenario_id`（field 4）


### 6.5 二进制 Protobuf Wire Format 解析器

**代码位置**：`hmi_cli.py` 第 739~886 行

由于 Dreamview+ 的状态流使用 **protobuf 二进制格式**（而非 JSON），而脚本仅依赖 Python 标准库，因此手写了一个**最小化**的 protobuf wire format 解析器。

**核心函数**：

| 函数 | 作用 |
|------|------|
| `_read_varint(buf, pos)` | 读取 varint 编码的整数（field tag 和 varint 字段值） |
| `_skip_field(buf, pos, wire_type)` | 跳过未知字段（跳过整个 field） |
| `_iter_fields(buf)` | 遍历 protobuf message 的所有字段，产出 `(field_number, wire_type, value)` |

**HMIStatus 字段编号映射**（第 105~109 行）：

```python
F_HMI_MODE = 3           # current_mode (string, wire type 2)
F_HMI_MAP = 5            # current_map (string, wire type 2)
F_HMI_VEHICLE = 7        # current_vehicle (string, wire type 2)
F_HMI_OPERATION = 26     # current_operation (enum, varint wire type 0)

F_HMI_CURRENT_SCENARIO_SET_ID = 16  # (string)
F_HMI_CURRENT_SCENARIO_ID = 17      # (string)
```

**SimHMIStatus 字段编号映射**（第 154~156 行）：

```python
F_SIM_CURRENT_SCENARIO_SET_ID = 3
F_SIM_CURRENT_SCENARIO_ID = 4
```

**解析示例**（`parse_hmi_status`，第 851~876 行）：

```python
def parse_hmi_status(buf):
    result = {
        "current_mode": "",
        "current_operation": "None",
        "current_operation_num": 0,
        "current_map": "",
        "current_vehicle": "",
        "current_layout": "",
        "current_scenario_set_id": "",
        "current_scenario_id": "",
    }
    for field_num, wire_type, value in _iter_fields(buf):
```

### 6.6 场景名解析：`resolve_scenario_names()`

`query_current_scenario()` 返回的是 `scenario_set_id` 和 `scenario_id`（数字/哈希 ID），对人类不友好。`cmd_status()` 调用 `resolve_scenario_names()`（第 1311~1328 行）将它们解析为显示名：

1. 扫描 `SCENARIO_SETS_DIR` 目录，加载所有 `scenario_set.json` 和子场景 `.json` 文件
2. 子场景的"显示名"取自其 JSON 的 `descriptionEnTokens[0]` 字段（前端场景列表用的正是它）
3. 按 `set_id` 和 `scenario_id` 匹配，返回对应的 `(set_name, scen_name)`
4. 找不到时返回原始 ID


### 6.7 `cmd_status()` 完整流程

**代码位置**：`hmi_cli.py` 第 704~733 行

```python
def cmd_status(args):
    # 1. 查询模式/操作 (GetInitData)
    mode, operation = query_status(args.host, args.port, quiet=args.quiet)
    if mode is None:
        sys.stderr.write("未能在超时内获取 HMI 状态 (GetInitData 无响应)...")
        sys.exit(1)

    # 2. 查询地图/车辆 (HMIStatus 二进制流)
    amap, vehicle = query_hmi_vehicle_map(args.host, args.port, quiet=args.quiet)

    # 3. 查询场景 (SimHMIStatus 二进制流)
    set_id, scn_id = query_current_scenario(args.host, args.port, quiet=args.quiet)

    # 4. 输出
    print("当前模式 (currentMode)      : %s" % mode)
    print("当前操作 (currentOperation) : %s" % operation)
    print("当前地图 (currentMap)       : %s" % (amap if amap is not None else "未知"))
    print("当前车辆 (currentVehicle)   : %s" % (vehicle if vehicle is not None else "未知"))
```

### 6.8 容错与超时设计

| 查询 | 超时/重试 | 失败表现 | 容错处理 |
|------|----------|----------|----------|
| GetInitData | 30 次读取，每次 `timeout` 秒 | `mode is None`，退出码 1 | 严格模式，失败即退出 |
| HMIStatus | 60 次读取，连接超时 `timeout` | 地图/车辆显示 "未知" | 宽容模式，不退出 |
| SimHMIStatus | 60 次读取，连接超时 `timeout` | 场景显示 "未知 (未取到仿真状态流)" | 宽容模式，不退出 |

设计原因：
- `GetInitData` 是 `status` 命令的核心，失败意味着完全无法获取状态，因此选择退出
- 地图/车辆/场景的获取依赖于额外的二进制流订阅，某些 Dreamview+ 版本或配置下可能不可用，因此采用"能拿到多少拿多少"的策略


### 6.9 与 `list-modes --current` 的复用

`query_status()` 不仅被 `cmd_status()` 使用，还被 `cmd_list_modes()`（`--current` 模式）和 `cmd_list_operations()`（`--current` 模式）复用。它们只需要获取 `(mode, operation)`，因此共享同一查询逻辑，减少重复代码。


## `/apollo/hmi/status` 通道分析

## 一、一句话结论

`/apollo/hmi/status` 由 **Dreamview / Dreamview Plus 后台的 `HMIWorker`**（HMI 模块）发布，
把整套 Apollo 的 **运行时 HMI 状态**（当前 mode/map/vehicle、各模块是否运行、被监控组件的状态、
当前操作/场景/记录等）以 `HMIStatus` 消息周期性/事件性地写到该通道。

## 二、基本事实

| 项 | 值 |
|---|---|
| 通道名 flag | `hmi_status_topic`，默认 **`/apollo/hmi/status`** |
| 定义位置 | `modules/common/adapters/adapter_gflags.cc`：`DEFINE_string(hmi_status_topic, "/apollo/hmi/status", ...)` |
| 消息类型 | `apollo.dreamview.HMIStatus`（`dreamview_msgs/hmi_status.proto`） |
| 发布者 | Dreamview（老版）/ Dreamview Plus 后台的 `HMIWorker` |
| 承载进程 | `dreamview` / `dreamview_plus`（binary，见 `launch/dreamview.launch` / `dreamview_plus.launch`） |
| Cyber 节点名 | `node_->CreateWriter<HMIStatus>(...)`，其中节点为 `cyber::CreateNode("HMI")` |

## 三、发布代码位置

`modules/dreamview/backend/hmi/hmi_worker.cc`（老版）与
`modules/dreamview_plus/backend/hmi/hmi_worker.cc`（Plus 版）逻辑相同：

1. **创建 Writer**（`InitReadersAndWriters()`）：
   ```cpp
   status_writer_ = node_->CreateWriter<HMIStatus>(FLAGS_hmi_status_topic);
   ```

2. **注册发布 handler**（`Start()` 中注册，凡 HMI 状态变化即触发）：
   ```cpp
   RegisterStatusUpdateHandler([this](const bool status_changed, HMIStatus *status) {
       apollo::common::util::FillHeader("HMI", status);
       status_writer_->Write(*status);   // ← 真正的发布动作
       status->clear_header();
   });
   ```

3. **独立循环兜底发布**（`StatusUpdateThreadLoop()`，每 200ms 跑一次）：
   - 先 `UpdateComponentStatus()` 刷新各组件实时状态；
   - 若 `status_changed_` 为真 → 立即发布；
   - 否则按 `FLAGS_status_publish_interval`（默认间隔）周期性兜底发布一次。

## 四、发布时机（事件驱动 + 周期兜底）

- **事件驱动**：mode / map / vehicle / module 启停 / 场景 / 记录 / 动态模型等发生变化
  （通过 `SetStatusChangedFlag(true)` 置位）时，handler 立即 `Write`。
- **周期兜底**：即使状态没变，`StatusUpdateThreadLoop` 也会按 `FLAGS_status_publish_interval`
  周期性地发一帧，保证订阅方始终能拿到“最新但可能相同”的状态。
- 每次发布前用 `FillHeader("HMI", status)` 填上 header（含时间戳），随后 `Write` 并 `clear_header`。

## 五、内容（`HMIStatus` proto 关键字段）

- 基本项：`modes` / `current_mode`、`maps` / `current_map`、`vehicles` / `current_vehicle`；
- 运行状态：`map<string,bool> modules`（各模块是否运行）、`modules_lock`；
- 组件状态：`monitored_components`、`other_components`、`global_components`（组件级 status）；
- 场景/仿真：`scenario_set`、`current_scenario_set_id`、`current_scenario_id`、`dynamic_models`；
- 记录/播包：`records`、`current_record_id`、`current_record_status`、`PlayRecordStatus`；
- 操作模式：`operations` / `current_operation`、`current_layout`；
- 其它：`passenger_msg`、`utm_zone_id`、`docker_image`、`expected_modules`、`backend_shutdown` 等。

## 六、谁来订阅（关系链）

- **monitor 模块**（consumer）：`monitor_manager.cc` 用
  `CreateReader<HMIStatus>(FLAGS_hmi_status_topic)` 订阅，用于判断当前 mode、决定监控哪些组件、是否
  `detect_immediately`。
- **planning 模块**：`planning_base/common/message_process.cc` 也读取 `hmi_status_topic()` 用于流程控制。
- **smart_recorder**：把该通道列入通道池（录制时收集）。
- 前端 WebSocket：HMI 状态也通过后台推送给 Dreamview 界面（同一份 status 的双重出口）。
