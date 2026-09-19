# 工具编号与挤出机映射

插件使用从 0 开始的工具编号。编号不是显示名称，也不是物理位置；它同时决定 G-code 命令、Klipper section 名称、传感器/偏移变量和可选模块的通道编号。

## 固定映射

| 工具命令 | 工具编号 | Klipper section | 常见持久化/可选模块名字 |
| --- | ---: | --- | --- |
| T0 | 0 | [extruder] | t0_offset_x、pin_0、tool_0_spool_id |
| T1 | 1 | [extruder1] | t1_offset_x、pin_1、tool_1_spool_id |
| T2 | 2 | [extruder2] | t2_offset_x、pin_2、tool_2_spool_id |
| T3 | 3 | [extruder3] | t3_offset_x、pin_3、tool_3_spool_id |
| Tn | n | [extrudern] | tN_offset_*、pin_n、tool_n_spool_id |

这里的 n 是实际编号；section 名称中的 n 使用小写字面形式，例如工具 2 必须是 [extruder2]。T0 特殊地使用无数字的 [extruder]，不是 [extruder0]。

## tool_count 的含义

[multitool] 中的 tool_count 必须是 1 到 16 的整数。它注册的范围是：

~~~text
tool_count: 1  -> T0
tool_count: 2  -> T0, T1
tool_count: 4  -> T0, T1, T2, T3
~~~

插件不会注册超出范围的 T 命令。tool_count: 4 时执行 T4 会得到越界/未知命令，不能把编号写成 T1 到 T4 来表示四个工具。

卸载当前工具有两种等价入口：

~~~text
UNTOOL
CHANGE_TOOL T=-1
~~~

直接写 CHANGE_TOOL T=4 不是卸载；它在 tool_count: 4 时超出允许范围。

## 配置必须保持一致

修改工具数量时，至少同步检查：

- [multitool] tool_count。
- [extruder]、[extruder1] 到最后一个工具的 section。
- [multitool_filament] 的 pin_0 到 pin_n（如果启用耗材检测）。
- CxChanger 的 variable_tN_dock_x 和 variable_tN_dock_y（如果使用 CxChanger；安装器会按工具数量生成）。
- 对刀配置中的 variable_tool_count（如果加载 calibration.cfg 或 calibration-eddy.cfg）。
- 每个工具的温度、风扇、偏移和料盘映射；不要只改数字而漏掉真实硬件 section。

安装器的 configure 模式会把热端数量写入 multitool_config.cfg，同步对刀配置中的工具数量，并按该数量展开换头 Profile 的每工具模板；对于已经手工修改过的文件，仍需人工检查。

## section 名称与硬件模式

共享挤出机模式的 generated multihotend.cfg 通常是：

~~~ini
# T0：完整的物理挤出机和热端
[extruder]
step_pin: TODO_T0_E_STEP
dir_pin: TODO_T0_E_DIR
enable_pin: TODO_T0_E_ENABLE
heater_pin: TODO_T0_HEATER
sensor_pin: TODO_T0_SENSOR

# T1：只负责热端温控，复用 T0 的物理 E 步进
[extruder1]
heater_pin: TODO_T1_HEATER
sensor_pin: TODO_T1_SENSOR
~~~

独立工具头模式的每个 section 都应包含自己的步进/驱动参数：

~~~ini
[extruder]
step_pin: TODO_T0_E_STEP
dir_pin: TODO_T0_E_DIR
enable_pin: TODO_T0_E_ENABLE
heater_pin: TODO_T0_HEATER
sensor_pin: TODO_T0_SENSOR

[extruder1]
step_pin: TODO_T1_E_STEP
dir_pin: TODO_T1_E_DIR
enable_pin: TODO_T1_E_ENABLE
heater_pin: TODO_T1_HEATER
sensor_pin: TODO_T1_SENSOR
~~~

上面的 TODO_* 仅为占位符，不能直接启动；必须替换为真实参数。共享/独立队列设置见 [共享与独立挤出](https://github.com/null01024/klipper-toolchange-stats/wiki/Shared-and-Independent-Extrusion)。

## 工具数量与扩展板上限

插件主模块允许 1 到 16 个工具；安装器中的 PCB Profile 有额外上限：

- 通用自定义多热端板：最多 8 个工具。
- LSP CAN_XII：最多 12 个工具。
- ZXZ-CAN_12：最多 12 个工具。
- 小螃蟹换热端扩展板：最多 8 个工具。

扩展板上限来自 PCB Profile，不改变插件本身的 T0 起始规则。超过扩展板实际输出数量会导致引脚或 section 缺失，不要只增大 tool_count。当前 Profile 及固定引脚映射见 [Profile 配置格式](https://github.com/null01024/klipper-toolchange-stats/wiki/Profile-Format)。

## 命令验证

重启后执行：

~~~text
QUERY_TOOL_STATUS
~~~

输出应显示工具数量，例如 工具数量: 4 (T0..T3)。再检查配置文件：

~~~bash
CONFIG_PATH="$HOME/printer_data/config"
rg -n '^\[multitool\]|^tool_count:' "$CONFIG_PATH/multitool/multitool_config.cfg"
rg -n '^\[(extruder|extruder[0-9]+)\]' "$CONFIG_PATH/multitool" "$CONFIG_PATH"
~~~

最后一个 section 应与 tool_count - 1 一致。检查命令是否存在可使用 Klipper 的 HELP：

~~~text
HELP T0
HELP T1
HELP UNTOOL
HELP CHANGE_TOOL
~~~

如果 HELP 看不到 T1，先检查 include、tool_count 和启动日志，不要直接新增同名 gcode_macro。

## 增加或减少工具

更改工具数量前先停止打印并备份配置：

1. 修改 [multitool] tool_count。
2. 增加或移除对应 [extruderN]、传感器、风扇、耗材引脚和停靠变量。
3. 更新对刀配置的 variable_tool_count，如果正在使用该配置。
4. 检查 OrcaSlicer 工具映射，保证 OrcaSlicer 发出的 T 编号在 0 到 tool_count - 1 内。
5. 重启 Klipper，执行 QUERY_TOOL_STATUS，再做逐工具低速验证。

减少数量不会自动删除 myvariables.cfg 里旧工具的持久化变量；它们会被忽略，但文件仍可能包含旧的料盘/偏移值。确认不再需要后再按 [恢复与状态修复](https://github.com/null01024/klipper-toolchange-stats/wiki/Recovery-and-State-Repair) 清理。

## 常见错误

### T0 可以执行，T1 是未知命令

通常是 tool_count 小于 2、[include multitool/*.cfg] 没加载、或 Klipper 没重启成功。看 QUERY_TOOL_STATUS 和启动日志。

### 启动提示找不到 extruder1

tool_count 已经包含 T1，但 [extruder1] section 不存在或被条件 include 排除了。补齐 section 并重启。

### T0 与 T1 的物理顺序相反

插件不会根据停靠坞位置自动推断工具号。保持配置、线缆、停靠变量和 OrcaSlicer 的编号一致；需要重新编号时，整体迁移 section 和持久化变量，不要只改一个名字。

## 相关页面

- [最小配置](https://github.com/null01024/klipper-toolchange-stats/wiki/Minimal-Configuration)
- [共享与独立挤出](https://github.com/null01024/klipper-toolchange-stats/wiki/Shared-and-Independent-Extrusion)
- [基本 G-code 用法](https://github.com/null01024/klipper-toolchange-stats/wiki/Basic-G-Code-Usage)
- [G-code 参考](https://github.com/null01024/klipper-toolchange-stats/wiki/G-Code-Reference)
- [配置参考](https://github.com/null01024/klipper-toolchange-stats/wiki/Configuration-Reference)
- [耗材检测](https://github.com/null01024/klipper-toolchange-stats/wiki/Filament-Detection)
- [工具偏移](https://github.com/null01024/klipper-toolchange-stats/wiki/Tool-Offsets)
