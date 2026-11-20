# 选择硬件模式

安装脚本会询问多个互相独立的选择。先区分“换头路径方案”和“挤出硬件模式”，再开始填配置，能避免把 CxChanger 的运动模板误用到自定义机构，或把共享挤出机当成独立挤出机。

## 先做两个判断

### 1. 换头路径方案

| 选择 | 适用情况 | 安装器行为 |
| --- | --- | --- |
| 自定义（`0`，默认） | 你有自己的停靠坞、磁吸结构或机械换头宏 | 只部署基础模板；你必须实现 `multitool_release_tool` 和 `multitool_pickup_tool`。 |
| CxChanger（`1`） | 机械结构与 CxChanger 的停靠坞运动模型一致 | 从 CxChanger Profile 生成 `change_tool.cfg`，并把两个公共钩子携带 `TOOL` 转发到 `_release_tool` / `_pickup_tool`；仍需填写实测坐标和速度。 |

即使选择 CxChanger，Profile 生成的坐标和速度也只是起始值。不要在未按实测修改 `variable_tN_dock_x`、`variable_tN_dock_y`、`dock_shift_x`、`dock_dodge_y`、`dock_safe_y`、`feed_*` 前执行 `T0`。

### 2. 挤出硬件模式

| 选择 | 物理结构 | `sync_extruder_motion` | 生成的热端 section |
| --- | --- | --- | --- |
| 共享挤出机（多热端） | 多个热端共用一个物理 E 步进机 | `True` | T0 是完整 `[extruder]`；T1 及以后是只负责温控的 `[extruderN]`。 |
| 独立挤出机（多工具头） | 每个工具都有自己的 E 步进机 | `False` | 每个工具都是完整的 `[extruderN]`，各自有步进引脚和驱动配置。 |

详细的运动队列语义和配置片段见 [共享与独立挤出](https://github.com/null01024/klipper-toolchange-stats/wiki/Shared-and-Independent-Extrusion)。工具号与 section 名称见 [工具编号与挤出机映射](https://github.com/null01024/klipper-toolchange-stats/wiki/Tool-Numbering-and-Extruders)。

## 推荐决策顺序

1. 数清会被插件管理的物理工具，得到 `tool_count`。
2. 确认每个工具是共享一个 E 步进机，还是各自有独立 E 步进机。
3. 确认停靠动作是自定义宏还是 CxChanger 路径。
4. 决定是否需要夹紧开关、每工具耗材传感器、偏移和统计；这些都是可选 section，不要在第一次验证时一次启用所有模块。
5. 再运行 [安装](https://github.com/null01024/klipper-toolchange-stats/wiki/Installation) 的 `configure` 模式，或按 [最小配置](https://github.com/null01024/klipper-toolchange-stats/wiki/Minimal-Configuration) 手动接入。

## 自定义换头方案

自定义方案只需要两个精确的宏名：

```ini
[gcode_macro multitool_release_tool]
gcode:
    {% set tool = params.TOOL|int %}
    # 在这里写把 T{tool} 放回停靠坞的真实动作
    # 动作必须使用本机已验证的坐标和速度
    M400

[gcode_macro multitool_pickup_tool]
gcode:
    {% set tool = params.TOOL|int %}
    # 在这里写从停靠坞抓取 T{tool} 的真实动作
    # 动作必须使用本机已验证的坐标和速度
    M400
```

上面的运动部分只是结构示意，注释中的工具号不能直接插入普通 G-code。实际路径应使用 Jinja 变量或为每个工具明确分支。若还没有安全动作，保留默认模板中的 `action_raise_error` 比放入未经验证的坐标安全。

插件主流程已经处理：

- 入口夹紧状态检查（如果启用了 `[multitool_clamp]`）。
- 保存/恢复 G-code 状态、Z 抬升和换头期间加速度。
- 释放前回抽、抓取后的补偿挤出（如果设置了补偿长度且温度满足要求）。
- 释放后和抓取后的夹紧状态检查。
- 当前工具持久化、活动挤出机同步、温度等待、偏移和统计回调。

因此钩子不要再次调用 `T0`、`T1`、`CHANGE_TOOL` 或 `UNTOOL`，也不要在钩子里自行维护 `current_tool`。钩子内部执行 `M400`，让插件能在后续状态检查前看到完整的机械动作。

## CxChanger 方案

选择 CxChanger 后，安装脚本会读取 `profiles/toolchange/10-cxchanger.conf`，按所选工具数量生成：

```text
~/printer_data/config/multitool/change_tool.cfg
```

并将基础配置里的两个用户钩子改成转发：

```ini
[gcode_macro multitool_release_tool]
gcode:
    _release_tool TOOL={params.TOOL}

[gcode_macro multitool_pickup_tool]
gcode:
    _pickup_tool TOOL={params.TOOL}
```

`change_tool.cfg` 中必须按机器实际情况修改：

```ini
[gcode_macro _multitool_cfg]
variable_feed_safe: 15000
variable_feed_fast: 1200
variable_feed_slow: 400
variable_dock_shift_x: -3.5
variable_dock_dodge_y: 14
variable_dock_safe_y: 25
variable_t0_dock_x: 0
variable_t0_dock_y: 0
variable_t1_dock_x: 0
variable_t1_dock_y: 0
gcode:
```

上面是 Profile 的起始值，不是当前机器的校准结果。安装器会只生成 `t0` 到 `t{tool_count-1}` 的坐标变量；必须逐个填写并实测后才能执行换头。CxChanger Profile 固定使用共享挤出机模式；如果你的 CxChanger 改造使用独立 E 步进，请不要直接使用该方案，应选择自定义方案并参见独立挤出配置。

## 扩展板选择

`configure` 模式按仓库中的 PCB Profile 生成扩展板菜单，当前顺序为：

| 编号 | 扩展板 | 上限 | 独立停靠坞风扇 |
| ---: | --- | ---: | --- |
| 1 | 通用自定义多热端板（默认） | 8 | 每个工具生成 `TODO_DOCK_FAN_Tn_PIN` |
| 2 | ZXZ-CAN_12 | 12 | `multihotend:FAN0` 到 `multihotend:FAN11` |
| 3 | 小螃蟹换热端扩展板 | 8 | 每个工具生成 `TODO_DOCK_FAN_Tn_PIN` |
| 4 | ZXZ-ERCF_8 | 8 | `multihotend:FAN0` 到 `multihotend:FAN7` |

通用板须填写 `[board_pins multihotend]` 中的空别名。三块具名扩展板提供固定的热端、热敏、IO 和 RGB 别名。共享停靠坞风扇仍需填写 `TODO_DOCK_FAN_PIN`，CAN UUID、热敏类型和挤出机参数也要按机器确认。RGB 数据引脚由用户按灯带接线选择。[热端 RGB 状态灯](https://github.com/null01024/klipper-toolchange-stats/wiki/RGB-Status-Lights)

扩展板类型只影响安装器生成的 `multihotend.cfg`，不改变插件的工具编号规则。完整 Profile 规则和板卡引脚表见 [Profile 配置格式](https://github.com/null01024/klipper-toolchange-stats/wiki/Profile-Format)。不要把私有 CAN UUID 发布到 Wiki。

## 模式选择后的检查

修改配置前，用下面的表确认关键项：

```text
工具数量：          ______（1..16；PCB Profile 另有上限）
工具 0 section：     [extruder]
工具 1 section：     [extruder1]
物理 E 步进：        共享 / 独立
换头路径：           自定义 / CxChanger
共享运动同步：       True / False
```

重启前核对：

```bash
rg -n '^(tool_count|sync_active_extruder|sync_extruder_motion|extruder_motion_sync_stepper|default_pressure_advance_extruder):' \
  "$HOME/printer_data/config/multitool/multitool_config.cfg"
rg -n '^\[(extruder|extruder[0-9]+)\]' \
  "$HOME/printer_data/config/multitool" "$HOME/printer_data/config"
```

重启后执行 `QUERY_TOOL_STATUS`。在钩子、温度和工具路径都验证前，不要执行 `T0` 到 `Tn` 的完整换头测试。

## 选错模式时的恢复

- 把共享挤出机选成独立挤出机：停止打印，将 `sync_extruder_motion` 改为 `True`，确认 `extruder_motion_sync_stepper` 是实际共享步进机名称，并恢复对应的 heater-only `[extruderN]` 结构。
- 把独立挤出机选成共享挤出机：停止打印，将 `sync_extruder_motion` 改为 `False`，为每个工具补齐真实的步进和驱动配置，并按 [共享与独立挤出](https://github.com/null01024/klipper-toolchange-stats/wiki/Shared-and-Independent-Extrusion) 验证活动挤出机。
- 选错路径方案：不要在运动中切换。先备份配置，恢复旧的两个钩子，再重启 Klipper；CxChanger 生成的 `change_tool.cfg` 可以暂时不 include，或按 [备份、更新与卸载](https://github.com/null01024/klipper-toolchange-stats/wiki/Backup-Update-and-Uninstall) 的流程回滚。

## 相关页面

- [前置条件与安全须知](https://github.com/null01024/klipper-toolchange-stats/wiki/Prerequisites-and-Safety)
- [安装](https://github.com/null01024/klipper-toolchange-stats/wiki/Installation)
- [最小配置](https://github.com/null01024/klipper-toolchange-stats/wiki/Minimal-Configuration)
- [CxChanger 工作示例](https://github.com/null01024/klipper-toolchange-stats/wiki/CxChanger-Worked-Example)
- [共享与独立挤出](https://github.com/null01024/klipper-toolchange-stats/wiki/Shared-and-Independent-Extrusion)
