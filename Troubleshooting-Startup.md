# 启动故障排查

先查看 Klipper 日志中的第一条配置错误。后续的“对象不存在”或“Unknown command”经常只是第一条错误的连锁结果。修改配置后重新执行 `RESTART`；若涉及 Moonraker 组件或前端文件，再按对应服务重启。

## Klipper 在配置阶段直接报错

### 症状：`[multitool]` 缺少 `tool_count` 或数值越界

**检查**

确认配置包含：

```ini
[multitool]
tool_count: 2
```

`tool_count` 必须是 `1..16` 的整数。

**原因**

主模块使用必填 `tool_count`，并以它生成 `T0..T{n-1}`。`0`、负数、超过 `16` 或非整数都会在 Klipper 配置读取阶段失败。

**恢复**

将值改为实际工具数量，并同步检查每个工具的 `[extruder]`、`[extruder1]` ... section。然后 `RESTART`，执行 `QUERY_TOOL_STATUS` 确认工具数量。

### 症状：配置 `[multitool_filament]` 时启动失败

**检查**

对 `tool_count: N`，逐一检查 `pin_0` 到 `pin_{N-1}`：

```ini
[multitool_filament]
pin_0: ^multihotend:IO0
pin_1: ^multihotend:IO1
```

确认每个 pin 是当前 MCU/扩展板可解析的按钮输入。

**原因**

耗材模块直接按 `tool_count` 循环读取每个 `pin_N`；缺少任意一个配置项就不能注册按钮。它没有独立的 `channel_count`。

**恢复**

补齐所有 `pin_N`，或者在尚未接好传感器时暂时删除整个 `[multitool_filament]` section。删除 section 会关闭耗材检查和自动续打，但不会影响基础换头。

### 症状：`continuation_groups` 配置错误

**检查**

确认组形如：

```ini
continuation_groups: [0,1],[2,3]
```

检查编号在 `0..tool_count-1`，且同一编号没有出现在多个组中。

**原因**

源码会对组内的非数字、越界编号和跨组重复编号抛出 `config_error`。空字符串则表示关闭自动续打。

**恢复**

修正组顺序和编号后 `RESTART`。需要先完成基础传感器接线时，可清空该项；这样状态仍会更新，但断料只提示，不自动暂停或换头。

### 症状：`[multitool_touch_z]` 配置错误

**检查**

二选一：

```ini
[multitool_touch_z]
pin: ^mcu:PA0
```

或：

```ini
[multitool_touch_z]
use_z_endstop: True
```

**原因**

`use_z_endstop=False`（默认）时必须有 `pin`。使用 Z endstop 时，源码还要求运动学对象能访问 Z rail，并能从该 rail 找到 `[stepper_z] endstop_pin`。

**恢复**

补独立 pin，或确认 `[stepper_z]` 真的配置了 `endstop_pin` 且当前运动学支持访问 Z rail。若还未决定校准方式，暂时删除该 section，先完成基础换头。

### 症状：启动时报 `无法覆写 SET_PRESSURE_ADVANCE 默认目标`

**检查**

查看错误后面的具体原因，并确认：

- Klipper 已注册 `SET_PRESSURE_ADVANCE`；
- 该命令的 mux key 是 `EXTRUDER`；
- `default_pressure_advance_extruder`（默认 `extruder`）是已存在的 `[extruderN]` 入口；
- Klipper 有未指定 `EXTRUDER` 的默认入口。

**原因**

主模块连接时会替换 `SET_PRESSURE_ADVANCE` 的默认目标，使不带 `EXTRUDER` 的命令作用到指定挤出机。任一前提不满足都会抛出 command error。

**恢复**

如果不需要该行为，将 `default_pressure_advance_extruder:` 留空；否则改成实际存在的挤出机名称并确认 Klipper 版本提供对应 mux。`RESTART` 后查看日志中是否输出“未指定 EXTRUDER ... 将作用于 ...”。

## 启动成功但命令不可用

### 症状：`Unknown command: T0` 或 `QUERY_TOOL_STATUS`

**检查**

确认 `printer.cfg` 包含：

```ini
[include multitool/*.cfg]
```

然后确认插件文件已安装到 Klipper 的 `klippy/extras`，且 `[multitool]` section 没有被注释。安装脚本创建的是指向本仓库 `klipper/extras` 的软链接。

**原因**

命令只有在 `[multitool]` 对象加载并完成 `klippy:connect` 后才注册；没有 include、文件未安装或前置配置失败都会让命令不存在。

**恢复**

补 include，重新执行仓库的插件安装脚本，再 `RESTART`。不要额外添加同名 `[gcode_macro T0]`。

### 症状：启动时报“以下命令已被其他 section 注册”

**检查**

检查配置中是否仍有旧的 `[gcode_macro T0]`、`T1`、`UNTOOL`、`CHANGE_TOOL`、`SET_TOOL_SPOOL_ID`、`QUERY_TOOL_STATUS`、`SYNC_ORCA_LANE_DATA`、`MULTITOOL_SET_TEMPERATURE` 或 `MULTITOOL_WAIT_TEMPERATURE`。

**原因**

插件会在连接阶段等待所有宏加载完毕，再检测同名命令，避免旧宏覆盖插件实现。检测到冲突会直接抛错，并列出冲突名。

**恢复**

删除或重命名旧的同名宏。保留 `M104`/`M109` 模板宏是可以的，因为它们不是上述冲突列表；原始命令已重命名为 `M99104`/`M99109`。重启后再次执行 `QUERY_TOOL_STATUS`。

## 启动后出现警告

### 症状：夹紧模块提示启动后没有按钮状态上报

**检查**

```gcode
QUERY_CLAMP_STATUS
```

并手动改变夹具一次，观察状态是否从 `UNKNOWN` 变成 `PRESSED`/`RELEASED`。

**原因**

`buttons` helper 只在电平变化时回调。启动后 2 秒仍没有回调，插件不会直接猜测真实电平，而是在首次 `assert_state` 时按当时的期望状态种子化，并输出警告。

**恢复**

检查 pin 接线、`!` 反相和 `^`/`~` 上下拉设置。确认机械实际状态后再进行第一次换头；不要仅凭“种子化通过”判定接线正确。

### 症状：耗材模块启动总览显示通道未装载

**检查**

```gcode
QUERY_FILAMENT_STATUS
```

检查每个 `pin_N` 的电平修饰符，并实际插拔耗材。

**原因**

`boot_grace_s`（默认 5 秒）结束时仍为 `None` 的通道会被定为 `False`/已卸载。这是为了避免未知状态永久放行，不代表插件检测到了新的物理变化。

**恢复**

修正 pin、电平或上拉配置，重启后等待宽限期，再确认状态。若执行 `CHECK_PRINT_FILAMENT` 时状态仍是未知，它会警告但按有料处理；对关键机器应先解决传感器问题。

### 症状：历史统计没有恢复

**检查**

确认存在 `[save_variables]`，且 `filename` 指向可写文件；检查该文件是否包含 `tc_total_count` 等键。

**原因**

统计、当前工具和偏移都依赖 `save_variables`。统计模块自己的写盘失败会被记录而不阻止换头，但主模块在释放确认后和抓取确认后会无条件执行 `SAVE_VARIABLE`；缺少该命令时，机械动作可能已经发生，主换头会中途失败。不能用“统计可只在内存计时”推断主换头也能省略该 section。

**恢复**

备份并修复 `save_variables` 路径及权限，重启后执行一次成功换头确认写盘。不要手工删除统计键，除非确实要清零；修改 `persist_keys_prefix` 会使用一套新的键。

相关页面：[配置参考](https://github.com/null01024/klipper-toolchange-stats/wiki/Configuration-Reference)、[状态参考](https://github.com/null01024/klipper-toolchange-stats/wiki/Status-Reference)、[备份、更新与卸载](https://github.com/null01024/klipper-toolchange-stats/wiki/Backup-Update-and-Uninstall)。
