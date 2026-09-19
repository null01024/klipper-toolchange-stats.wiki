# 共享与独立挤出

本页只讨论 E 轴硬件结构和插件如何同步运动队列。停靠坞动作仍由两个钩子负责；工具编号和 section 名称必须先按 [工具编号与挤出机映射](https://github.com/null01024/klipper-toolchange-stats/wiki/Tool-Numbering-and-Extruders) 配好。

## 两种模式的区别

### 共享挤出机

多个热端共用同一个物理 E 步进机。换头时只有热端和挤出机逻辑对象变化，真正的 E 步进机不变；插件把共享步进机的运动队列切到当前工具对应的 extruder section。

典型结构：

~~~text
T0 热端 + 物理 E 步进机
T1 热端 ─┐
T2 热端 ─┴─ 共用同一个物理 E 步进机
~~~

### 独立挤出机

每个工具头有自己的 E 步进机和驱动。换头时插件只需要激活目标 extruder section，不应把不同工具的运动队列同步到同一个共享步进机。

典型结构：

~~~text
T0 热端 + T0 E 步进机
T1 热端 + T1 E 步进机
T2 热端 + T2 E 步进机
~~~

不要根据工具外形或热端数量猜模式；要沿着实际电机、驱动器和线束确认。

## 配置选择

| 项目 | 共享挤出机 | 独立挤出机 |
| --- | --- | --- |
| sync_active_extruder | True | True |
| sync_extruder_motion | True | False |
| extruder_motion_sync_stepper | 共享物理步进机的 section 名称，通常是 extruder | 不使用；可保留默认值，但不会调用同步 |
| default_pressure_advance_extruder | 共享物理步进机，通常是 extruder | 建议留空，要求 OrcaSlicer 生成的 G-code 或宏显式指定 EXTRUDER |
| [extruderN] | T0 完整；T1 及以后只负责温控 | 每个工具完整，含自己的步进和驱动配置 |

sync_active_extruder 不应在正常模式下关闭。主模块在换头完成、恢复状态和启动时会调用 ACTIVATE_EXTRUDER；关闭它会同时跳过运动队列同步，导致活动挤出机状态不符合预期。

## 共享挤出机配置

### 主模块

~~~ini
[multitool]
tool_count: 2
sync_active_extruder: True
sync_extruder_motion: True
extruder_motion_sync_stepper: extruder
default_pressure_advance_extruder: extruder
~~~

extruder_motion_sync_stepper 必须写物理共享 E 步进机所属的 Klipper section 名称。如果你的共享步进机不是 [extruder]，替换成实际名称；没有设置该字段时，插件在第一次同步时会报错。

### 工具 section

T0 是完整的物理挤出机和热端：

~~~ini
[extruder]
step_pin: TODO_T0_E_STEP_PIN
dir_pin: TODO_T0_E_DIR_PIN
enable_pin: TODO_T0_E_ENABLE_PIN
rotation_distance: TODO_T0_ROTATION_DISTANCE
heater_pin: TODO_T0_HEATER_PIN
sensor_pin: TODO_T0_SENSOR_PIN
sensor_type: TODO_SENSOR_TYPE
min_extrude_temp: 170
~~~

T1、T2 等只配置各自热端的温控部分，并由插件复用共享 E 步进机：

~~~ini
[extruder1]
nozzle_diameter: 0.400
filament_diameter: 1.750
heater_pin: TODO_T1_HEATER_PIN
sensor_pin: TODO_T1_SENSOR_PIN
sensor_type: TODO_SENSOR_TYPE
min_temp: 0
max_temp: 300
min_extrude_temp: 170
~~~

所有 TODO_* 都必须替换。共享模板中的 T1 及以后 section 不包含独立的 step_pin、dir_pin 或 enable_pin；不要为了“补完整”而复制 T0 的物理步进引脚，这会把共享硬件误配置成多个驱动器。

## 插件实际如何同步

从一个工具切换到另一个工具时，主模块会执行下面的逻辑：

1. 检查当前工具和夹紧状态。
2. 保存 G-code 状态，抬升 Z，并清除临时 G-code 偏移。
3. 释放旧工具；成功后把当前状态写成无工具。
4. 在抓取目标工具前执行 ACTIVATE_EXTRUDER，激活目标的 extruder section。
5. 因为 sync_extruder_motion 为 True，执行 SYNC_EXTRUDER_MOTION，把共享物理步进机的运动队列改为目标 section。
6. 抓取目标、等待温度、写回 current_tool，再应用偏移和恢复状态。

具体表现是：切到 T1 后，G-code 的 E 运动仍然由同一个物理 E 电机执行，但使用 T1 的温度和挤出保护参数。执行 UNTOOL 时，插件会把共享运动队列清空。

不要在两个钩子内部手动调用 SYNC_EXTRUDER_MOTION 或 ACTIVATE_EXTRUDER，除非你已经理解并有明确理由覆盖主流程；通常只需实现机械放回和抓取。

## 独立挤出机配置

### 主模块

~~~ini
[multitool]
tool_count: 2
sync_active_extruder: True
sync_extruder_motion: False
# 该字段在 False 时不会使用；保留默认值也不会建立共享队列
extruder_motion_sync_stepper: extruder
# 建议清空，避免未指定 EXTRUDER 的压力提前误改 T0
default_pressure_advance_extruder:
~~~

空值表示关闭插件对未指定 EXTRUDER 的 SET_PRESSURE_ADVANCE 默认目标覆写。OrcaSlicer 生成的 G-code 或宏应明确指定每个工具的压力提前目标。

### 每个工具完整配置

每个工具都有自己的步进、方向、使能、旋转距离、热敏和加热配置：

~~~ini
[extruder]
step_pin: TODO_T0_E_STEP_PIN
dir_pin: TODO_T0_E_DIR_PIN
enable_pin: TODO_T0_E_ENABLE_PIN
rotation_distance: TODO_T0_ROTATION_DISTANCE
heater_pin: TODO_T0_HEATER_PIN
sensor_pin: TODO_T0_SENSOR_PIN
sensor_type: TODO_SENSOR_TYPE
min_extrude_temp: 170

[extruder1]
step_pin: TODO_T1_E_STEP_PIN
dir_pin: TODO_T1_E_DIR_PIN
enable_pin: TODO_T1_E_ENABLE_PIN
rotation_distance: TODO_T1_ROTATION_DISTANCE
heater_pin: TODO_T1_HEATER_PIN
sensor_pin: TODO_T1_SENSOR_PIN
sensor_type: TODO_SENSOR_TYPE
min_extrude_temp: 170
~~~

如果使用 TMC 驱动，每个 section 还需要匹配的 [tmc2209 extruder]、[tmc2209 extruder1] 等配置，并填入各自真实 UART、运行电流和采样电阻。不要让两个工具共用同一个驱动 section 名称。

独立工具头模式下，安装器会强制使用每工具一个 dock_fan，并为每个工具生成完整的 extruder section。通用板、LSP CAN_XII 和小螃蟹换热端扩展板的 dock_fan 引脚仍是 `TODO_DOCK_FAN_Tn_PIN`；ZXZ-CAN_12 会自动使用固定的 `multihotend:FANn`。无论板型如何，生成内容中其余 `TODO_*` 都必须手动替换。

## 压力提前的边界

主模块的 default_pressure_advance_extruder 默认值是 extruder。开启该设置时，未指定 EXTRUDER 的 SET_PRESSURE_ADVANCE 会被转到这个目标。它适合共享物理 E 步进机，避免 Klipper 把默认压力提前写到只做温控的工具 section。

独立挤出机建议：

~~~ini
default_pressure_advance_extruder:
~~~

然后显式设置：

~~~text
SET_PRESSURE_ADVANCE EXTRUDER=extruder ADVANCE=替换为T0值
SET_PRESSURE_ADVANCE EXTRUDER=extruder1 ADVANCE=替换为T1值
~~~

上例中的数值是占位符，必须按实际挤出机/耗材标定。压力提前不是换头路径测试的前置条件；先完成工具抓取和低温度安全测试。

## 共享模式验证

先关闭自动补偿，把工具移到安全区域，确认配置已经通过 RESTART：

~~~text
QUERY_TOOL_STATUS
~~~

应看到 sync_extruder_motion 为开启。然后按以下顺序小步验证：

1. 确认当前无工具或已知当前工具，执行 G28。
2. 让目标工具达到安全的测试温度，避免冷挤出。
3. 执行 T0，检查抓取和活动挤出机状态。
4. 用很短的手动 E 运动验证共享电机，例如 G1 E2 F60；确认只有共享 E 电机运动。
5. 执行 T1，确认热端切换后仍是同一个物理 E 电机，且 T1 的温度限制生效。
6. 再执行 UNTOOL，确认运动队列清空、工具被安全放回。

不要在两个工具尚未分别验证时进行大长度挤出或打印。

## 独立模式验证

按相同的机械安全步骤，但关注电机归属：

1. QUERY_TOOL_STATUS 确认 sync_extruder_motion 为关闭。
2. 抓取 T0，低速短挤出，确认只有 T0 的 E 电机动作。
3. 切换 T1，低速短挤出，确认只有 T1 的 E 电机动作。
4. 观察 ACTIVATE_EXTRUDER 后的温度和挤出保护是否对应目标工具。
5. 执行 UNTOOL，确认旧工具没有继续收到 E 运动。

如果两个电机都动、错误电机动或任何工具不动，立即停止测试，检查 section、驱动器使能和同步选项。

## 常见故障与恢复

### 共享模式切换后没有挤出

- 检查 sync_extruder_motion: True。
- 检查 extruder_motion_sync_stepper 是否等于实际共享步进机 section 名称。
- 检查目标 [extruderN] 是否存在，以及 T0 是否使用特殊的 [extruder] 名称。
- 检查目标热端温度是否达到自身的 min_extrude_temp。

修改后执行 RESTART 和 QUERY_TOOL_STATUS，再从最短 E 运动开始。

### 独立模式只有 T0 电机动

最常见原因是仍保留了 sync_extruder_motion: True，或独立工具的 [extruderN] 误用了共享模式的 heater-only section。改为 False，并为每个工具补齐完整步进和驱动 section。

### 启动时提示同步队列错误

如果启用了 sync_extruder_motion 却没有有效的 extruder_motion_sync_stepper，插件会在同步时报告必须设置该字段。填写实际 section 名称，而不是 MCU 引脚名。

### 不确定已经选错模式

停止打印并断开热端运动测试。恢复到最近一次已知可工作的配置备份，确认物理电机拓扑后重新选择模式；不要在运动中切换选项。配置备份和回滚见 [备份、更新与卸载](https://github.com/null01024/klipper-toolchange-stats/wiki/Backup-Update-and-Uninstall)。

## 相关页面

- [选择硬件模式](https://github.com/null01024/klipper-toolchange-stats/wiki/Choose-Your-Hardware-Mode)
- [最小配置](https://github.com/null01024/klipper-toolchange-stats/wiki/Minimal-Configuration)
- [工具编号与挤出机映射](https://github.com/null01024/klipper-toolchange-stats/wiki/Tool-Numbering-and-Extruders)
- [温度与挤出](https://github.com/null01024/klipper-toolchange-stats/wiki/Temperature-and-Extrusion)
- [首次安全换头](https://github.com/null01024/klipper-toolchange-stats/wiki/First-Safe-Toolchange)
- [配置参考](https://github.com/null01024/klipper-toolchange-stats/wiki/Configuration-Reference)
- [故障排查：换头](https://github.com/null01024/klipper-toolchange-stats/wiki/Troubleshooting-Toolchange)
