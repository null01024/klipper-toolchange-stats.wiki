# 基础 G-code 使用

本页只列出主模块和模板中可以直接使用的命令。工具切换的机械安全前提见 [首次安全换头](https://github.com/null01024/klipper-toolchange-stats/wiki/First-Safe-Toolchange)，温度和挤出细节见 [温度与挤出](https://github.com/null01024/klipper-toolchange-stats/wiki/Temperature-and-Extrusion)。

执行任何机械命令前都应空载、低速、准备急停，并用 `M400` 等待前一段运动结束。

日常手动换头不必先输入命令：在 Mainsail“换头系统”面板中点击非当前工具的编号即可切换，再次点击当前绿色编号即可卸下。配置 Spoolman 后，点击工具上方的料盘图形可以选择已有料盘。本页保留命令，主要用于宏、切片 G-code、精确诊断和前端不可用时的操作。

## 工具切换

| 命令 | 作用 | 说明 |
| --- | --- | --- |
| `T0` ... `Tn` | 切换到指定工具 | `n` 范围是 `0..tool_count-1` |
| `CHANGE_TOOL T=n` | 与 `Tn` 等价 | 适合控制台或用户宏；OrcaSlicer 应直接生成 `Tn` |
| `CHANGE_TOOL T=-1` | 卸下当前工具 | 不执行新的抓取 |
| `UNTOOL` | 卸下当前工具 | 未完整归位时可能先执行 XY 归位和临时 Z 抬升 |

示例：

```gcode
M400
T0
M400
T1
M400
UNTOOL
M400
```

配置耗材模块时，`Tn` 会先按耗材状态和续打组解析实际目标。只有解析后的目标就是当前工具，插件才会提示“无需机械换头”，并只刷新偏移和同步状态；无料请求可能变成真正的替代工具切换。`Tn` 不是普通宏，不要在自定义钩子中再次调用它。

## 查询状态

```gcode
QUERY_TOOL_STATUS
```

输出包括：

- 内存中的 `current_tool`。
- `myvariables.cfg` 中读取到的持久化工具值。
- 当前自适应 Z 基准（启用偏移模块时有意义）。
- 工具数量和可用工具名。
- 每个工具的 Spoolman ID。
- Orca `lane_data` 最近同步结果。
- 回抽/补偿长度与速度。

正常换头完成后，内存值、磁盘值和物理挂载工具应该一致。

## Spoolman 与 lane data

如果使用 Spoolman，优先在“换头系统”面板中点击目标工具上方的料盘图形并选择已有料盘。前端不能清除绑定；需要清除、编写宏或排障时使用下面的命令：

```gcode
SET_TOOL_SPOOL_ID TOOL=0 SPOOL_ID=123
SET_TOOL_SPOOL_ID TOOL=1 SPOOL_ID=456
```

`SPOOL_ID=0` 清除该工具的绑定：

```gcode
SET_TOOL_SPOOL_ID TOOL=1 SPOOL_ID=0
```

手动请求 Orca lane data 刷新：

```gcode
SYNC_ORCA_LANE_DATA
```

没有 Moonraker 对应组件时，插件会记录不可用或警告，但不应因此阻塞基本机械换头。完整集成见 [Spoolman](https://github.com/null01024/klipper-toolchange-stats/wiki/Spoolman) 和 [OrcaSlicer lane data](https://github.com/null01024/klipper-toolchange-stats/wiki/OrcaSlicer-Lane-Data)。

## 温度命令

安装模板后，`M104` 和 `M109` 会作用于目标工具：

```gcode
M104 T0 S200
M109 T1 S210
M104 T0 S0
M109 T1 R0
```

省略 `T` 时，优先使用当前工具；当前没有工具时默认使用 `T0`。`S` 大于零时作为目标温度，否则使用 `R`。`M109` 会先设置温度，再等待目标值约 `±1.5` °C；目标低于 `50` °C 时只设置温度，不等待冷却完成。更多边界行为见 [温度与挤出](https://github.com/null01024/klipper-toolchange-stats/wiki/Temperature-and-Extrusion)。

内部辅助命令通常由模板调用，也可以在调试时使用：

```gcode
MULTITOOL_SET_TEMPERATURE TOOL=1 S=210
MULTITOOL_WAIT_TEMPERATURE TOOL=1 S=210
```

配置了耗材续打组时，温度命令可能先解析组内实际有料工具；需要明确绕过时可以传 `BYPASS_FILAMENT=1`。

## 运动与等待

`M400` 不是换头命令，但应作为每段机械验证的边界：

```gcode
M400
QUERY_TOOL_STATUS
```

换头主流程会自行保存/恢复 G-code 状态和原始加速度。用户钩子仍必须以 `G90` 明确坐标模式，并以 `M400` 结束。

## 参数错误与安全恢复

| 错误 | 含义 | 处理 |
| --- | --- | --- |
| `Tn` 越界 | `n` 不在 `0..tool_count-1` | 修正工具数量或命令编号 |
| `CHANGE_TOOL T` 缺失/非法 | 参数无法解析 | 使用 `CHANGE_TOOL T=整数` |
| 入口夹紧状态不符 | 物理状态与插件预期不一致 | 停止，检查工具和开关，不重复发送换头 |
| `当前正在换头中，禁止重入` | 钩子递归或上一次流程仍在清理 | 检查钩子，确认日志后重启/恢复 |
| `M109` 长时间等待 | 目标热端未升温或传感器不匹配 | 停止并检查对应 `[extruderN]` |

若换头途中报错，先急停/暂停并检查实际工具，再执行 `QUERY_TOOL_STATUS`。不要用一串 `T0 T1 T0` 试图覆盖错误状态。

## 验证与预期结果

普通用户应按 [Quick Start](https://github.com/null01024/klipper-toolchange-stats/wiki/Quick-Start) 使用归零控件和工具按钮逐步验证。预期绿色工具编号依次对应 T0、T1、无工具，机械路径和夹紧状态符合现场观察。

<details>
<summary>从控制台验证命令接口</summary>

在没有打印任务时逐条运行：

```gcode
M104 T0 S0
M104 T1 S0
M400
QUERY_TOOL_STATUS
T0
M400
QUERY_TOOL_STATUS
T1
M400
QUERY_TOOL_STATUS
CHANGE_TOOL T=-1
M400
QUERY_TOOL_STATUS
```

三次查询应分别反映 T0、T1、无工具；低于 `50` °C 不会因为等待冷却而停住。不要整段粘贴，每次机械动作后都要先现场确认。

</details>

相关页面：[工具编号与挤出机](https://github.com/null01024/klipper-toolchange-stats/wiki/Tool-Numbering-and-Extruders)、[换头完整生命周期](https://github.com/null01024/klipper-toolchange-stats/wiki/Toolchange-Lifecycle)、[状态与持久化](https://github.com/null01024/klipper-toolchange-stats/wiki/State-and-Persistence)。
