# map 

Apollo的地图系统是自动驾驶技术的核心组成部分，它为车辆提供了高精度的环境感知和路径规划能力。Apollo地图不仅包含了道路几何信息，还包括交通标志、车道线、障碍物等丰富的语义信息，使得自动驾驶车辆能够在复杂的交通环境中安全行驶。

以Apollo 高精地图Xh 2026 Contest为例

> 本文基于对 Dreamview+ 后端（`hmi_worker.cc` / `hmi_util.cc`）与本地文件系统的分析整理。

## 1. 地图数据的存放位置

Apollo 的地图文件按目录存放在地图数据根目录下，每个地图一个**子目录**：

```
/apollo/modules/map/data/
├── Xh_2026_contest/          # “Xh 2026 Contest” 地图
├── borregas_ave/             # “Borregas Ave” 地图
└── demo/                     # “Demo” 地图
```

### 当前地图：Xh 2026 Contest

完整路径：

```
/apollo/modules/map/data/Xh_2026_contest/
```

目录内容：

| 文件 | 大小 | 用途 |
|------|------|------|
| `base_map.bin`   | ~6.1 MB  | 基础地图：道路/车道/信号灯等的几何与拓扑 |
| `sim_map.bin`    | ~4.8 MB  | 仿真简化地图：供仿真/碰撞检测使用 |
| `routing_map.bin`| ~0.98 MB | 路由网络图：用于 A*/寻路 |
| `metaInfo.json`  | 188 B    | 地图元信息 |

## 2. `list-maps` 显示的名称与磁盘目录的对应关系

`hmi_cli.py list-maps` 输出：

```
Xh 2026 Contest
Borregas Ave
Demo
```

这些显示名**不是**目录名，而是后端 `HMIUtil::ListDirAsDict()` 做 **TitleCase** 处理后的结果：
- 按 `_` 切分目录名，每段首字母大写，再以空格连接。
- 例：`Xh_2026_contest` → `Xh 2026 Contest`；`borregas_ave` → `Borregas Ave`。

因此 **`list-maps` 里的名字 = `change-map` 可接受的精确名称**，与 `list-modes`（扫描 `hmi_modes/*.pb.txt` 文件名）机制一致，但来源是**扫描子目录**而非文件。

## 3. 后端实现原理（源自 hmi_worker.cc / hmi_util.cc）

- 地图列表来源：`HMIUtil::ListDirAsDict(FLAGS_maps_data_path)`，`FLAGS_maps_data_path = "/apollo/modules/map/data"`（见 `dreamview_gflags.cc`）。
- `ListDirAsDict()` 扫描该目录下每个子目录，并把子目录名 TitleCase 作为地图 key（`hmi_util.cc`）。
- `ChangeMap(value)` 用该 value 在 `config_.maps()` 中查找目录，进而加载 `map_dir + "/sim_map.bin"` 等文件（`hmi_worker.cc`）。
- 当前地图判定：启动 `InitStatus()` 时，若某地图目录 == `FLAGS_map_dir`，则设为 `current_map` 并写入 HMIStatus 的 `current_map` 字段（proto field 5）。

## 4. 如何在 hmi_cli.py 中使用

```bash
# 列出所有可用地图（显示名 = 可切换名）
python3 hmi_cli.py list-maps

# 切换地图
python3 hmi_cli.py change-map "Xh 2026 Contest"

# 查看当前地图（可通过 status）
python3 hmi_cli.py status
```

## 5. 验证记录

- 目录确认：`/apollo/modules/map/data/` 下含 `Xh_2026_contest`、`borregas_ave`、`demo` 三个子目录。
- `list-maps` 正确输出上述三个 TitleCase 名字。
- 通过正确订阅(`websocketName="hmistatus"`)+连接(`/hmi`)读取 HMIStatus，得到 `current_map = "Xh 2026 Contest"`，与磁盘目录 `Xh_2026_contest` 一致。

## 附录：HDMap 加载错误分析（Lane too narrow）

### 错误日志

```
I0805 13:37:16.075397 13310 hdmap.cc:24] Loading HDMap: /apollo/modules/map/data/Xh_2026_contest/base_map.bin ...
E0805 13:37:16.120831 13310 hdmap_common.cc:158] lane[id = id: "Lane_1759"
]. sampled_right_width_[0.969012] is too small. It should be larger than half vehicle width[1.05].
```

### 错误来源

- **文件**：`modules/map/hdmap/hdmap_common.cc` 的 `LaneInfo::Init()`（第 156–164 行）
- **触发逻辑**（仅当车道类型为 `CITY_DRIVING` 时校验，第 146 行）：

```cpp
for (const auto &p : sampled_right_width_) {
  if (p.second < FLAGS_half_vehicle_width) {
    AERROR << "lane[id = " << lane_.id().DebugString()
           << "]. sampled_right_width_[" << p.second
           << "] is too small. It should be larger than half vehicle width["
           << FLAGS_half_vehicle_width << "].";
  }
}
```

- **阈值来源**：`modules/common/configs/config_gflags.cc:69`
  ```cpp
  DEFINE_double(half_vehicle_width, 1.05, "half vehicle width");
  ```
  即 `FLAGS_half_vehicle_width = 1.05m`（半车宽）。

### 错误含义

加载地图 `Xh_2026_contest/base_map.bin` 时，车道 **`Lane_1759`** 的某个采样点（`right_sample`）给出的**右侧半宽仅 `0.969012m`**，小于要求的半车宽 `1.05m`。

- `sampled_right_width_` 表示**从车道中心线到右边界**的距离（车道右半幅宽度）。
- 含义：该车道在某个位置中心线右侧只有 0.969m，**连半个车身（1.05m）都放不下**。车沿中心线行驶时，车身右半侧会超出/压到右车道边界。
- 数值上仅差约 `0.081m`（1.05 − 0.969012），属"非常窄"的车道。

### 严重程度 / 是否影响运行

- 这是 **`AERROR`（Error 级日志），不是 `ACHECK`/`CHECK` 崩溃断言** → **不会导致地图加载失败或程序崩溃**，日志后程序继续加载地图。
- 本质是地图加载时对"车道数据质量"的一次**合法性校验**，属于**告警性错误**。

### 可能的原因

1. **地图数据问题（最可能）**——比赛地图 `Xh_2026_contest` 中 `Lane_1759` 的 `right_sample` 宽度标得过窄，可能是：
   - 该处实际道路就很窄（窄路、合流/分流区、路肩、匝道收窄段）；
   - 或地图标注/生成 `base_map.bin` 时的**宽度测量或采样数据有误**；
   - 中心线不在车道几何中心，导致一侧过窄。
2. **半车宽阈值不匹配**——若实际比赛车辆宽度与默认 `1.05` 不符，全局 flag 可能与车辆不匹配（一般建议保持默认，不轻易改）。

### 对下游模块的影响

一旦该车道被使用，其**车道宽度直接影响边界约束**：
- Planning 的**参考线平滑 / 轨迹边界（boundary）生成**会读取车道宽度，车道过窄可能导致横向边界约束异常、参考线无法通过，甚至规划失败。
- 车道太窄时车辆物理上无法在其中正确居中行驶。

## 如何解析bin地图

参考[这里](https://apollo-1000-questions.readthedocs.io/zh-cn/latest/answers/hdmap/003.html), 安装protoc.

然后，
```bash
(apollo-9.0)[swan@in-dev-docker:/opt/apollo/neo/src]$ protoc -I /opt/apollo/neo/src --decode apollo.hdmap.Map modules/common_msgs/map_msgs/map.proto < /apollo/mod
ules/map/data/borregas_ave/base_map.bin > ~/base_map.txt`
```

接下来可以使用imap进行可视化。

安装(仅安装到用户.local, 不需要root权限):

```bash
pip3 install --user pycparser cffi
pip3 install --user imap_box
imap -m ~/base_map.txt 
```
- 似乎不支持`-o`参数, 只能截图保存.

## 官方文档

- [apollo介绍之map模块（二）](https://apollo.baidu.com/community/article/30)