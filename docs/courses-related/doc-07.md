# export_sim_data.py

可不依赖dreamview_plus的web界面，直接通过命令行操作Apollo的HMI模式。它可以在终端中启动、停止、切换不同的HMI模式，包括仿真模式（scenario_sim）和PNC模式。

首先看pnc模式和scenario_sim操作如何通过命令行开启。

scenario_sim是Apollo的仿真工具，主要用于在虚拟环境中测试和验证自动驾驶算法。它可以模拟各种驾驶场景，包括城市道路、高速公路、复杂交叉口等。通过scenario_sim，开发者可以在不依赖真实车辆的情况下进行算法验证和性能评估。
在代码里，它是一种HMI mode operation，主要通过`modules/dreamview_plus/backend/handlers/hmi_mode_handler.cc`来实现。它会在dreamview_plus的web界面上显示一个“仿真模式”的选项，用户可以选择不同的仿真场景进行测试。

## python接口
以`export_sim_data.py`为例，说明如何在不依赖dreamview_plus的情况下获取仿真数据。

`export_sim_data.py` 的本质：**订阅 Apollo CyberRT 中间件上发布的定位消息（topic `/apollo/localization/pose`），从 `LocalizationEstimate` 消息中读取位姿和速度，然后按时间片写入 CSV**。整个过程分为"接入中间件 → 回调解析 → 去噪/计时 → 写盘"四层。

### 1. 如何接入仿真数据（数据来源）

脚本没有主动"连接"仿真器，而是**作为 CyberRT 的一个节点订阅现成的消息流**：

```python
cyber.init()
node = cyber.Node("sim_data_from_start")
node.create_reader(
    "/apollo/localization/pose",            # 订阅的话题名
    localization_pb2.LocalizationEstimate,  # 消息类型
    localization_callback,                  # 每条消息触发回调
)
```

- 只要 Apollo 定位模块（localization）在运行，就会**持续向 `/apollo/localization/pose` 发布 `LocalizationEstimate` 消息**（无论真车实车还是仿真）。脚本作为订阅者，每条消息到达时自动调用 `localization_callback`。
- 引入 Apollo 的 Python protobuf 绑定后（`from modules.common_msgs.localization_msgs import localization_pb2`），就能把二进制消息解包成可读的 Python 对象。

### 2. 如何提取"速度"信息

速度**不是计算出来的，而是直接从定位消息的速度字段读取**的。根据 `pose.proto`（第 33-35 行），`Pose.linear_velocity` 是地图坐标系下（东/北/天）的三维线速度，单位 m/s：

```python
vx = msg.pose.linear_velocity.x
vy = msg.pose.linear_velocity.y
speed_ms = math.sqrt(vx * vx + vy * vy)   # 水平面速度幅值 (m/s)
speed_kmh = speed_ms * 3.6                 # 换算成 km/h
```

因为只关心水平运动，所以取了 `x`(东)、`y`(北) 两个分量做矢量合成求模，忽略 `z`(天) 分量；再把 m/s 乘以 3.6 得到 km/h。

### 3. 如何提取"距离"信息（位置累积）

距离是**用相邻两次定位的坐标差分累加**出来的：

```python
current_x = msg.pose.position.x   # 车辆参考点(后轴中心)在地图系的位置
current_y = msg.pose.position.y

dx = current_x - last_x
dy = current_y - last_y
step_distance = math.sqrt(dx * dx + dy * dy)
total_distance += step_distance
```

- `msg.pose.position` 是 `PointENU`（见 `pose.proto` 第 26 行、`localization.proto` 定义），给出车辆在地图参考系下的坐标。
- 每次回调把"本次坐标 - 上次坐标"得到一小段位移，累加到 `total_distance` 即为总行驶里程。

### 4. 如何提取"时间"信息（时间原点重置）

脚本的核心设计是**时间原点从车辆真正开始移动那一刻算起**，而坐标 `x`/`y` 用的是**墙上时钟** `time.time()`：

```python
if total_distance == 0.0:
    elapsed = time.time() - script_start_time   # 未动时只显示等待时长
    return

if start_time is None:
    start_time = time.time()                     # 首次检测到移动时归零
    open_output_file()

elapsed_time = time.time() - start_time          # 运动后的相对时间
```

所以 `Time(s)` 这一列在车辆不动之前一直保持 0（并显示脚本已运行多久），一旦检测到位移就开始从 0 计时 —— 这正是文件头 docstring 里描述的行为。

### 5. 噪声过滤（保证数字稳定）

```python
MIN_STEP_DISTANCE = 0.01          # 0.01 m 阈值
if step_distance > MIN_STEP_DISTANCE:
    total_distance += step_distance
    last_x = current_x
    last_y = current_y
```

定位 GPS 有抖动，所以只有单步位移超过 1cm 才计入累计距离并更新"上一次坐标"；否则忽略该小步，避免原地抖动被误判为移动、也避免累计出虚假里程。这也是"车辆是否开始动"的判定依据。

### 6. 如何写盘

检测到首次运动后才创建 CSV，并带行缓冲逐行写入：

```python
open_output_file()   # 写入表头: Time(s),Distance(m),Speed(km/h),Speed(m/s)
output_file.write("{:.2f},{:.2f},{:.2f},{:.2f}\n".format(
    elapsed_time, total_distance, speed_kmh, speed_ms))
```

输出文件为 `/apollo_workspace/output/sim_trajectory_data.csv`，每一行是一条定位消息对应的时间/距离/两种单位速度。

---

### 数据链路总结

```
Apollo 定位模块(实车或仿真)
   │  发布 /apollo/localization/pose
   ▼
CyberRT 中间件
   │  脚本作为 node "sim_data_from_start" 订阅
   ▼
localization_callback(msg)        ← 每条 LocalizationEstimate 触发
   ├── speed  ← msg.pose.linear_velocity (x,y) 矢量合成
   ├── step   ← msg.pose.position (x,y) 差分
   ├── time   ← time.time() 与移动起始时刻之差
   └── 输出    → output/sim_trajectory_data.csv
```

**关键点一句话**：脚本并不独立计算仿真过程数据，而是**通过 Cyber RT 订阅定位模块已经发布的 `LocalizationEstimate` 消息流**，从中读取 `pose.linear_velocity`（求速度矢量模长）和 `pose.position`（差分累加距离），再配合墙上时钟做时间归零，最后把 [时间, 距离, km/h, m/s] 逐行写入 CSV。因此它提取的"速度/位置/时间"全部源自 Apollo 定位模块的输出，仿真场景只要定位在跑，脚本就能实时记录轨迹数据。

顺带一提：脚本还在开头把文件描述符 2（glog 的 stderr）重定向到 `/dev/null`，是为了屏蔽 C++ glog/bvar 的大量 INFO 日志，避免刷屏，同时保留 Python 自己的终端输出——这属于工程细节，不影响数据提取逻辑。