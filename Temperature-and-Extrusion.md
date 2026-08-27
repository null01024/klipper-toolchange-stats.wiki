# 温度与挤出

本页说明插件如何选择热端、同步 Klipper 的 active extruder、等待温度，以及执行可选的换头补偿挤出。机械路径仍需先按 [首次安全换头](https://github.com/null01024/klipper-toolchange-stats/wiki/First-Safe-Toolchange) 完成空载验证。

## 工具与挤出机映射

主模块按固定规则寻找热端 section：

| 工具 | Klipper section |
| --- | --- |
| `T0` | `[extruder]` |
| `T1` | `[extruder1]` |
| `T2` | `[extruder2]` |
| `Tn` | `[extruderN]` |

`tool_count` 只注册工具命令，不会自动创建或修正这些 `[extruderN]` section。每个工具都必须有可用的热端配置，名称不匹配会导致 active extruder 同步或温度等待失败。

## active extruder 与共享 E 步进

当 `sync_active_extruder: True` 时，换头会执行：

```gcode
ACTIVATE_EXTRUDER EXTRUDER=extruderN
```

当 `sync_extruder_motion: True` 时，插件还会把 `extruder_motion_sync_stepper` 指定的物理 E 步进运动队列同步到当前工具：

```gcode
SYNC_EXTRUDER_MOTION EXTRUDER=<共享物理步进> MOTION_QUEUE=extruderN
```

卸下所有工具时，目标运动队列为空。典型配置为：

```ini
[multitool]
sync_active_extruder: True
sync_extruder_motion: True
extruder_motion_sync_stepper: extruder
```

如果每个工具有独立物理 E 步进，不要把共享步进同步逻辑套上去，应设置：

```ini
[multitool]
sync_active_extruder: True
sync_extruder_motion: False
```

`sync_active_extruder: False` 会跳过 active extruder 和运动队列同步；只有在你的其他宏已经完整负责这部分状态时才这样配置。`sync_extruder_motion: True` 时 `extruder_motion_sync_stepper` 不能为空。

## M104 和 M109

模板会把原始 Klipper 命令重命名为 `M99104`、`M99109`，再由宏和 Python 主模块处理目标工具：

```ini
[gcode_macro M104]
rename_existing: M99104

[gcode_macro M109]
rename_existing: M99109
```

命令规则：

- 指定 `T` 时使用指定工具；省略 `T` 时使用当前工具，没有当前工具则使用 `T0`。
- `S` 大于 `0` 时作为目标温度，否则使用 `R`。
- `M104` 只设置目标温度，不等待。
- `M109` 先设置目标温度，再对对应 `[extruderN]` 使用 `TEMPERATURE_WAIT`。
- 等待范围为目标值 `±1.5` °C。
- 目标温度 `<50` °C 时不等待，避免 `M109 S0` 因等待冷却而长时间阻塞；恰好 `50` °C 时 `M109` 仍会进入等待。普通换头流程的自动等温门槛略有不同：目标温度 `<=50` °C 时跳过。

示例：

```gcode
M104 T0 S200
M109 T1 S210
M104 T0 S0
M109 T1 R0
```

启用 `multitool_filament` 后，换头前和温度命令都可能依据续打组把请求工具解析为组内实际有料工具。若解析失败，温度命令回退到传入工具；需要在维护阶段强制指定物理工具时可使用内部命令的 `BYPASS_FILAMENT=1`。

## 换头补偿挤出

主模块的配置项：

```ini
[multitool]
extrude_compensation_length: 3.0
extrude_compensation_speed: 1800
```

成功的机械换头中：

1. 释放旧工具前执行 `-length` 的相对回抽。
2. 抓取新工具并等温后执行 `+length` 的相对补偿挤出。

内部会切换到 `M83`，执行 `G1 E... F...`，然后 `M400`。长度为 `0` 时关闭两次补偿。补偿只在对应工具当前温度达到该工具的 `min_extrude_temp` 时执行；如果没有对应 `[extruderN]`、读不到温度或温度不足，插件会提示并跳过，不会强行冷挤出。没有配置时每个工具按 `170` °C 的默认下限判断。

第一次机械调试建议设为 `0`。路径和温度稳定后，再用小长度验证回抽/补偿方向，避免把补偿当作解决机械卡滞的办法。

## Pressure Advance

`default_pressure_advance_extruder` 默认是 `extruder`。插件启动时会把未指定 `EXTRUDER` 的 `SET_PRESSURE_ADVANCE` 默认入口指向该 section：

```ini
[multitool]
default_pressure_advance_extruder: extruder
```

如果目标 section 不存在，启动会报错。可以留空关闭这项默认入口覆写，或显式指定：

```gcode
SET_PRESSURE_ADVANCE EXTRUDER=extruder1 ADVANCE=0.04
```

插件不会根据工具自动猜测每个工具的 Pressure Advance 值；请在独立校准和 OrcaSlicer 配置中管理，并确保未指定目标时不会误作用到不存在的 section。

## 验证与预期结果

```gcode
M104 T0 S0
M104 T1 S0
M400
T0
M400
QUERY_TOOL_STATUS
```

预期：T0 抓取完成后 active extruder 指向 `[extruder]`；共享 E 步进（若启用）指向 T0 队列；目标为 `0` 时不会等待冷却。加热验证时：

```gcode
M104 T0 S<安全测试温度>
M109 T0 S<安全测试温度>
```

应在对应热端达到 `±1.5` °C 后返回。请替换尖括号，并遵守你的热端额定温度。

## 常见错误与安全恢复

| 现象 | 原因 | 恢复 |
| --- | --- | --- |
| 未找到 `[extruderN]` | 工具编号和 section 命名不一致 | 修正 section 或 `tool_count`，重启后查询 |
| `SYNC_EXTRUDER_MOTION` 报错 | 共享步进名称不存在，或独立 E 却启用了同步 | 检查 `extruder_motion_sync_stepper`；独立 E 设为 `False` |
| `M109` 一直等待 | 传感器、目标工具或加热器故障 | 停止并检查对应工具温度，不要绕过保护继续打印 |
| 补偿挤出没有发生 | 温度低于 `min_extrude_temp`、长度为 0 或读不到温度 | 先加热到安全温度并查询日志；不要强行冷挤出 |
| `SET_PRESSURE_ADVANCE` 启动报错 | 默认目标 section 无效或命令入口不兼容 | 修正 `default_pressure_advance_extruder` 或留空关闭 |
| 续打组把请求工具换成别的工具 | 配置了耗材续打组且目标通道无料 | 检查耗材状态和续打组；这是保护逻辑，不要直接覆盖状态 |

相关页面：[工具编号与挤出机](https://github.com/null01024/klipper-toolchange-stats/wiki/Tool-Numbering-and-Extruders)、[基础 G-code 使用](https://github.com/null01024/klipper-toolchange-stats/wiki/Basic-G-Code-Usage)、[状态与持久化](https://github.com/null01024/klipper-toolchange-stats/wiki/State-and-Persistence)。
