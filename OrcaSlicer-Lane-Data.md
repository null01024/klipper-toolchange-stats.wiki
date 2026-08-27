# OrcaSlicer lane_data 同步

本页说明如何把工具通道和 Spoolman 料盘资料提供给 OrcaSlicer。这里的 lane_data 是 Moonraker 数据库中的一个命名空间，不是 Klipper 的 G-code 命令，也不是 Mainsail 专属接口。

相关页面：

- [OrcaSlicer 2.4.2 配置](https://github.com/null01024/klipper-toolchange-stats/wiki/OrcaSlicer-Configuration)
- [Spoolman](https://github.com/null01024/klipper-toolchange-stats/wiki/Spoolman)
- [Mainsail 前端](https://github.com/null01024/klipper-toolchange-stats/wiki/Mainsail-Frontend)
- [G-code 命令参考](https://github.com/null01024/klipper-toolchange-stats/wiki/G-Code-Reference)
- [故障排除：前端与集成](https://github.com/null01024/klipper-toolchange-stats/wiki/Troubleshooting-Frontend-and-Integrations)

## 工作方式

数据更新由三个过程组成：

1. Klipper 的 multitool 在启动、设置料盘 ID、换头、耗材传感器状态变化以及手动刷新时，通过 webhook 调用 remote method multitool_lane_data_update。
2. Moonraker 组件 multitool_lane_data 接收 tool_count、spool_ids、loaded 和 current_tool，并为每个通道生成 lane0、lane1 等数据库项目。
3. 组件从 Moonraker 的 Spoolman 组件查询料盘资料，把结果写入 lane_data 命名空间，供 OrcaSlicer 读取。

当前版本写入的单个 lane 结构如下：

~~~json
{
  "lane": "0",
  "spool_id": 12,
  "material": "PLA",
  "color": "#ff8800",
  "nozzle_temp": 210,
  "bed_temp": 60,
  "scan_time": ""
}
~~~

没有料盘 ID 时，`spool_id` 为 JSON `null`，颜色、材质和温度为空。明确检测为未装料时，组件内部会把 ID 当作 `0` 处理并生成同样的空 payload，所以 API 输出仍是 `spool_id: null`；传感器状态未知时不会强行清除已配置的 ID。

## 依赖和安装

完整同步需要：

- Klipper 中已经启用 [multitool]；
- Moonraker 能找到本仓库的 moonraker/components/multitool_lane_data.py；
- moonraker.conf 中存在 [multitool_lane_data]；
- 若要显示 Spoolman 的材质、颜色和温度，还要有可用的 [spoolman]；
- tool_count、工具到料盘 ID 的映射和耗材传感器状态应正确。

install.sh 的行为取决于模式：

- plugins 模式会在检测到 Moonraker 源码 components 目录时创建组件软链接，但不会修改 moonraker.conf；
- configure 模式会创建软链接，并在发现 moonraker.conf 且其中没有 [multitool_lane_data] 时追加该配置段；
- Moonraker 不在默认路径时，使用 MOONRAKER_PATH=<实际路径> 重新运行；
- 找不到 Moonraker components 目录时，脚本会跳过 lane_data 组件并给出提示。

确认配置：

~~~ini
[multitool_lane_data]
~~~

组件没有额外的 lane_data 配置项。配置后重启 Moonraker；如果同时修改了 Klipper 配置，也重启 Klipper。

## 配置工具和料盘

先按 [Spoolman 集成](https://github.com/null01024/klipper-toolchange-stats/wiki/Spoolman) 配置 [spoolman]，再在 Klipper 控制台关联通道：

~~~gcode
SET_TOOL_SPOOL_ID TOOL=0 SPOOL_ID=<T0料盘ID>
SET_TOOL_SPOOL_ID TOOL=1 SPOOL_ID=<T1料盘ID>
SYNC_ORCA_LANE_DATA
~~~

SET_TOOL_SPOOL_ID 会把 ID 写入 save_variables；SYNC_ORCA_LANE_DATA 会强制发起一次 lane_data 刷新。插件当前始终启用 lane_data 同步，没有可配置的 sync_orca_lane_data 开关。

## 让 OrcaSlicer 读取数据

OrcaSlicer 2.4.2 中，打开 `物理打印机` 编辑窗口，设置：

| 中文项目 | 设置 |
| --- | --- |
| `主机类型` | `Moonraker (Klipper)` |
| `主机名，IP或者URL` | 运行 Moonraker 的基础地址，例如 `http://<moonraker-host>:7125` |
| `API秘钥/密码` | 仅在 Moonraker 授权或反向代理要求时填写 |

使用 `测试` 确认连接后保存。lane_data 的读取接口是：

~~~text
http://<moonraker-host>:7125/server/database/item?namespace=lane_data
~~~

不要把该 API URL 填入 `主机名，IP或者URL` 或 Spoolman 地址栏；物理打印机中填写的是 Moonraker 基础地址，OrcaSlicer 自己请求数据库接口。反向代理或非默认端口以实际可访问的基础地址为准。

不需要为每个 lane 再创建一套 Klipper 宏。lane0 对应 T0，lane1 对应 T1，依此类推；实际工具数量来自 [multitool] 的 tool_count。OrcaSlicer 发出的工具选择仍是 T0、T1 等 G-code，详见 [OrcaSlicer 2.4.2 配置](https://github.com/null01024/klipper-toolchange-stats/wiki/OrcaSlicer-Configuration)。

## 用 API 验证

在能访问 Moonraker 的主机上执行：

~~~bash
curl -sS "http://<moonraker-host>:7125/server/database/item?namespace=lane_data"
~~~

成功时，重点检查 JSON 的 result.value 中是否存在 lane0、lane1 等键，以及每个对象中的 lane、spool_id 和耗材字段。例如：

~~~json
{
  "result": {
    "namespace": "lane_data",
    "value": {
      "lane0": {
        "lane": "0",
        "spool_id": 12
      }
    }
  }
}
~~~

首次同步前接口可能返回 404 或空 value，这表示命名空间还没有项目，不代表 HTTP 服务一定故障。先执行 SYNC_ORCA_LANE_DATA，再重复查询。启用了 Moonraker 授权时，按你的部署方式提供 API key；不要把真实密钥提交到配置或公开日志。

## 数据字段来源

lane_data 组件从 Spoolman 返回的 spool.filament 对象读取以下候选字段：

| lane 字段 | 读取顺序 |
| --- | --- |
| material | filament.material，找不到时用 filament.type |
| color | filament.color_hex，找不到时用 filament.color；规范化为 #rrggbb |
| nozzle_temp | filament.nozzle_temperature、nozzle_temp、extruder_temp |
| bed_temp | filament.bed_temperature、bed_temp |

spool_id 只由 Klipper 中的 SET_TOOL_SPOOL_ID 映射提供。scan_time 当前为空，不应把它当成传感器扫描时间。

## OrcaSlicer 2.4.2 的匹配边界

OrcaSlicer 2.4.2 从 lane 项目读取 `lane`、`material`、`color`、`bed_temp` 和 `nozzle_temp`。它不会用 `spool_id` 精确查找并自动选中同 ID 的自定义 OrcaSlicer 耗材预设，而是按 `material` 识别通用材料类型。只有 `material` 非空时，OrcaSlicer 才把该通道视为有耗材；仅有 `spool_id` 不足以完成 OrcaSlicer 侧识别。

因此 Spoolman 中的材料建议使用 `PLA`、`PETG`、`ABS` 等常见名称。lane_data 的颜色和温度可以帮助显示和初始化，但发送打印前仍要人工确认每个挤出机选择的耗材预设与真实料盘一致。`spool_id` 仍用于插件和 Spoolman 的通道关联，只是不能当作 OrcaSlicer 预设 ID。

## 验证清单

1. QUERY_TOOL_STATUS 确认 tool_count 和每个 Tn 的 Spoolman ID。
2. QUERY_FILAMENT_STATUS（启用耗材模块时）确认 loaded 状态。
3. 执行 SET_TOOL_SPOOL_ID 和 SYNC_ORCA_LANE_DATA。
4. 用 API 检查 lane0 到 laneN-1。
5. 在 OrcaSlicer 中使用 `刷新`，必要时重新连接物理打印机。
6. 修改 Spoolman 的颜色或温度后再次同步，确认 lane_data 更新。
7. 只在 API 数据正确后排查 OrcaSlicer UI；不要用 UI 空白反推 Klipper 换头失败。

## 排错

### 控制台提示 webhooks unavailable

Klipper 的 webhooks 对象不可用，通常是 Moonraker/Klipper 连接尚未就绪。确认 Moonraker 与 Klipper 正常连接，等服务 ready 后再执行 SYNC_ORCA_LANE_DATA。

### 提示无法刷新 lane_data

确认 Moonraker 的 components 目录中存在指向本仓库 multitool_lane_data.py 的软链接，且 moonraker.conf 已启用 [multitool_lane_data]。检查 Moonraker 日志中的组件加载错误；如果路径非默认值，用 MOONRAKER_PATH 重新运行安装脚本。

### API 有 lane，但 OrcaSlicer 看不到

先用浏览器或 curl 确认 OrcaSlicer 所在网络能访问同一个 Moonraker 主机和端口。再检查当前物理打印机的 `主机类型` 是 `Moonraker (Klipper)`，地址指向同一台设备，而不是另一个打印机预设；然后使用 `刷新` 或重新连接。

### lane 有 spool_id，但没有自动匹配自定义耗材预设

这是 OrcaSlicer 2.4.2 的已知能力边界，不是 lane_data 写入失败。检查 `material` 是否为 OrcaSlicer 能识别的通用材料类型，并在发送打印前手动核对耗材预设；不要把 `spool_id` 改造成 OrcaSlicer 的预设名称。

### lane 有 spool_id，但没有颜色或温度

这是 Spoolman 元数据未取到或字段为空的表现。确认 [spoolman] server 可访问、料盘 ID 存在且料盘关联了 filament；再执行同步。Spoolman 不可用时，组件仍会保留 spool_id，但耗材元数据为空。特别检查 `material`：它为空时 OrcaSlicer 会把该通道视为空槽；它非空而只有颜色或温度缺失时，通道仍可识别，但显示信息不完整。

### lane 数量比预期少

lane 数量严格等于 [multitool] tool_count。检查 tool_count、Klipper 重启日志和 QUERY_TOOL_STATUS；修改数量后不要只刷新 Orca UI，必须让 Klipper 重新发送 lane_data。

## 安全和边界

lane_data 只提供显示/选择所需的通道元数据，不会替代换头钩子、夹紧检测或耗材安全逻辑。不要通过 Moonraker 数据库 API 手动伪造一个已装料状态来绕过耗材检查；应修复传感器和工具映射。
