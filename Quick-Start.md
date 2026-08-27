# Quick Start：从零到第一次安全换头

本页给出最短但完整的安装路线。完成后，你应该能够：

- 启动 Klipper 且没有插件配置错误；
- 用 `QUERY_TOOL_STATUS` 看见正确的工具数量和当前工具；
- 在低速、空载条件下完成 `T0 -> T1 -> UNTOOL`；
- 校准工具偏移并完成一个小型双工具测试打印。

如果任何一步的结果与“预期结果”不同，先停在该步，不要带着未知状态继续打印。

## 0. 前置条件和备份

开始前确认：

- Klipper 和 Moonraker 已经安装，`klipper.service` 可用；
- XYZ 能正常归位，每个热端都能独立读取合理温度；
- 加热器、风扇和挤出机方向已经分别验证；
- 已经知道每个工具的停靠坞坐标和不会碰撞的进出路径；
- 使用普通 Linux 用户操作，不要用 `root` 运行安装脚本；
- 急停或断电开关触手可及。

先备份配置。以下命令只创建一个带时间戳的新备份目录，不修改原配置：

```bash
cp -a ~/printer_data/config ~/printer_data/config.backup-before-multitool-$(date +%Y%m%d-%H%M%S)
```

更完整的检查见[前置条件与安全](https://github.com/null01024/klipper-toolchange-stats/wiki/Prerequisites-and-Safety)。

## 1. 选择硬件模式

只回答一个问题：**所有工具是否共用同一个物理 E 步进电机？**

| 回答 | 模式 | 稍后使用的值 |
| --- | --- | --- |
| 是 | 多热端、共享挤出步进 | `sync_extruder_motion: True` |
| 否，每个工具有自己的 E 步进 | 多工具头、独立挤出步进 | `sync_extruder_motion: False` |

无论哪种模式，工具编号都必须是：

```text
T0 -> [extruder]
T1 -> [extruder1]
T2 -> [extruder2]
...
```

不要创建 `[extruder0]`。不确定时先看[工具编号与挤出机](https://github.com/null01024/klipper-toolchange-stats/wiki/Tool-Numbering-and-Extruders)和[共享 / 独立挤出](https://github.com/null01024/klipper-toolchange-stats/wiki/Shared-and-Independent-Extrusion)。

## 2. 安装插件

先下载脚本并阅读，再执行：

```bash
wget -O /tmp/klipper-toolchange-install.sh \
  https://raw.githubusercontent.com/null01024/klipper-toolchange-stats/main/install.sh
less /tmp/klipper-toolchange-install.sh
bash /tmp/klipper-toolchange-install.sh
```

安装器首先要求选择模式：

- **模式 2，自动完成换热端配置**：适合首次安装、安装器支持的多热端板，并愿意用新生成的 `multitool/` 目录开始。
- **模式 1，只安装 / 更新插件**：适合已有手工配置、非标准硬件，或希望逐文件合并配置。该模式不会修改 `printer.cfg`、`moonraker.conf` 和 `multitool/` 配置。

首次使用且硬件受支持时，可选择模式 2，然后依次选择：

1. 多热端扩展板；
2. 对刀方案；不确定时先选“无对刀”，核心换头稳定后再增加；
3. 自定义换头或 CxChanger；
4. 工具数量；
5. 自定义方案继续选择共享 / 独立 E 步进；CxChanger 自动配置固定为共享物理 E，不会询问这一项，独立 E 改造应改用自定义方案手工配置；
6. 停靠坞风扇模式；
7. 是否用仓库内置的 Mainsail 编译产物更新前端。

Mainsail 选项只更新已经存在且含有 `index.html` 的 `~/mainsail`，不负责首次安装原版 Mainsail。新机器尚无该目录时先选 `0`，完成原版 Mainsail 安装后再运行安装器更新。

> 自动配置会把已有的 `~/printer_data/config/multitool/` 整体移动到随机命名的 `multitool.backup.*` 目录，再启用全新生成的目录。终端会打印确切备份路径。不要在没有外部备份的情况下运行。

如果默认目录不同，可在命令前提供 `KLIPPER_PATH`、`MOONRAKER_PATH`、`CONFIG_PATH` 或 `INSTALL_PATH`。完整说明见[安装](https://github.com/null01024/klipper-toolchange-stats/wiki/Installation)。

### 安装完成后应看到

默认路径下至少应有：

```text
~/klipper-toolchange-stats/
~/klipper/klippy/extras/multitool.py -> ~/klipper-toolchange-stats/klipper/extras/multitool.py
~/printer_data/config/multitool/multitool_config.cfg   # 仅自动配置模式
```

安装了 Moonraker 时还会链接 `multitool_lane_data.py`；自动配置模式会尝试在 `moonraker.conf` 中启用 `[multitool_lane_data]`。详见[安装文件与目录](https://github.com/null01024/klipper-toolchange-stats/wiki/Installed-Files-and-Directory-Layout)。

## 3. 检查配置入口

`printer.cfg` 顶部应包含：

```ini
[include multitool/*.cfg]
```

系统中只能有一个 `[save_variables]` section。若原配置已经存在，保留原来的 section 和文件路径，并删除模板里重复的 section；若没有，加入：

```ini
[save_variables]
filename: ~/printer_data/config/myvariables.cfg
```

不要在 Klipper 运行时手工编辑 `myvariables.cfg`。插件会在这里保存 `current_tool`、偏移、料盘 ID 和统计数据。

## 4. 配置核心模块

以下是便于首测的核心配置。把 `tool_count` 改成真实数量；第一次机械验证时建议暂时关闭挤出补偿：

```ini
[multitool]
tool_count: 2
z_hop: 0.4
feed_z: 600
accel_swap: 8000
untool_safe_z: 10
untool_unhomed_prepare: True
sync_active_spool: False
sync_active_extruder: True
sync_extruder_motion: True
extruder_motion_sync_stepper: extruder
default_pressure_advance_extruder: extruder
extrude_compensation_length: 0
extrude_compensation_speed: 1800
```

独立 E 步进机器把这一项改为：

```ini
sync_extruder_motion: False
```

如果不希望插件覆写未指定 `EXTRUDER` 的 `SET_PRESSURE_ADVANCE` 默认目标，可将其留空：

```ini
default_pressure_advance_extruder:
```

核心参数的完整解释见[最小配置](https://github.com/null01024/klipper-toolchange-stats/wiki/Minimal-Configuration)。

`untool_safe_z` 是从无工具状态抓取首个工具前要到达的**绝对 Z 坐标**，不是“至少再抬这么多”。如果当前 Z 高于该值，主流程会向下移动到它；必须按机器空间实测一个不会碰床、工具和停靠坞的值。`z_hop` 则是相对抬升，靠近 Z 上限时也要预留行程。

## 5. 核对挤出机 section

每个工具必须有对应的 Klipper extruder 对象：

```ini
[extruder]
# T0 的 heater、sensor 和挤出配置

[extruder1]
# T1 的 heater、sensor 和挤出配置
```

不要从他人的机器直接复制 step、dir、enable、heater、sensor 或 CAN UUID。重启前确认以下数量一致：

- `[multitool] tool_count`；
- `[extruder]` 加 `[extruder1]`、`[extruder2]` 等 section 的数量；
- 安装器生成的多热端配置数量；
- 后续启用耗材检测时的 `pin_0..pin_{n-1}`；
- 外部批量校准宏中的工具数量。

## 6. 实现机械换头钩子

插件只规定两个接口，不会生成适合所有机器的路径：

```ini
[gcode_macro multitool_release_tool]
gcode:
    {% set tool = params.TOOL|int %}
    # 填入把 T{tool} 放回停靠坞的真实安全路径
    M400

[gcode_macro multitool_pickup_tool]
gcode:
    {% set tool = params.TOOL|int %}
    # 填入从停靠坞抓取 T{tool} 的真实安全路径
    M400
```

要求：

- 路径使用 `G90` 和明确的绝对坐标；
- 先到安全入口，再低速进入停靠坞；
- 最后用 `M400` 等待动作真正结束；
- 钩子内部不得调用 `T0..Tn`、`CHANGE_TOOL` 或 `UNTOOL`，否则插件会拒绝重入；
- 不要保留模板中的 `action_raise_error`；保留它会故意中止换头。

如果安装时选择 CxChanger，钩子会转发到 `_release_tool` / `_pickup_tool`。此时必须在 `change_tool.cfg` 中实测并替换每个 `dock_x`、`dock_y`、横移量、避让量和速度。参见[CxChanger 完整示例](https://github.com/null01024/klipper-toolchange-stats/wiki/CxChanger-Worked-Example)。其他机构参见[自定义换头钩子](https://github.com/null01024/klipper-toolchange-stats/wiki/Custom-Toolchange-Hooks)。

## 7. 删除命令冲突并重启

在全部配置中搜索旧宏：

```bash
KTC_CONFIG_DIR="${CONFIG_PATH:-$HOME/printer_data/config}"
grep -RniE '^[[:space:]]*\[gcode_macro[[:space:]]+(T[0-9]+|UNTOOL|CHANGE_TOOL|QUERY_TOOL_STATUS|SET_TOOL_SPOOL_ID|SYNC_ORCA_LANE_DATA|MULTITOOL_SET_TEMPERATURE|MULTITOOL_WAIT_TEMPERATURE)\]' \
  "$KTC_CONFIG_DIR"
```

删除或改名这些旧命令。`multitool.py` 会自己注册它们，重复定义会让 Klipper 在连接阶段报错。然后执行：

```gcode
RESTART
```

预期结果：Klipper 进入 `ready`，控制台没有 `Unknown config object 'multitool'`、重复 section、命令冲突或挤出机缺失错误。

若启动失败，先看[启动故障排查](https://github.com/null01024/klipper-toolchange-stats/wiki/Troubleshooting-Startup)，不要继续发机械命令。

## 8. 对齐物理工具和持久化状态

先观察机器上当前是否真的挂着工具，再执行：

```gcode
QUERY_TOOL_STATUS
```

`current_tool=-1` 表示插件认为当前无工具。这个值必须和肉眼看到的物理状态一致，否则第一条 `Tn` 可能把已挂载工具当成空状态再次抓取。

若物理上没有工具，但状态不是 `-1`：

```gcode
SAVE_VARIABLE VARIABLE=current_tool VALUE=-1
RESTART
```

若物理上已经挂载 T0，但状态不是 `0`：

```gcode
SAVE_VARIABLE VARIABLE=current_tool VALUE=0
RESTART
```

其他工具使用对应编号。只有在肉眼确认机械状态后才能修正这个变量。若启用了 `[multitool_offsets]`，重启只恢复工具编号和 active extruder，不会自动应用该工具偏移；在任何打印或依赖偏移的移动前，按[状态与持久化](https://github.com/null01024/klipper-toolchange-stats/wiki/State-and-Persistence)中的条件安全地再发一次同编号 `Tn`。完整恢复决策见[状态修复](https://github.com/null01024/klipper-toolchange-stats/wiki/Recovery-and-State-Repair)。

## 9. 第一次低速、空载换头

第一次动作前：

1. 所有热端目标温度设为 `0`；
2. 移除热床上的模型和停靠坞附近障碍物；
3. 确认停靠坞和工具不会松脱；
4. 把换头宏里的快速 / 慢速进给临时降低；
5. 把手放在急停或断电开关旁；
6. 完成 XYZ 归位，并移动到有足够 Z 间隙的位置。

特别确认：从 `current_tool=-1` 开始时，流程会先相对抬升 `z_hop`，再移动到绝对 `Z=untool_safe_z`。观察这两段运动都不会越过 Z 行程或向下碰撞。

按顺序逐条发送；每发一条就停下来观察，不要一次粘贴整段执行：

```gcode
G28
QUERY_TOOL_STATUS
T0
QUERY_TOOL_STATUS
T1
QUERY_TOOL_STATUS
UNTOOL
QUERY_TOOL_STATUS
```

预期状态变化：

```text
无工具 -> T0 -> T1 -> 无工具
```

任一动作方向错误、工具未完全分离 / 锁定、线束受拉、坐标接近行程边界或控制台报错时，立即停止。断电后先恢复机械到已知状态，再按第 8 步修正 `current_tool`。详细验收表见[第一次安全换头](https://github.com/null01024/klipper-toolchange-stats/wiki/First-Safe-Toolchange)。

## 10. 校准工具偏移

不要带着全零的未知偏移直接打印多工具模型。插件从 `[save_variables]` 读取：

```text
t0_offset_x / t0_offset_y / t0_offset_z
t1_offset_x / t1_offset_y / t1_offset_z
...
```

选择一种校准路线：

- 手工测量并用 `SAVE_VARIABLE` 写入；
- 使用上游 `tools_calibrate.py` 的微动接触方案测量 XYZ；
- 使用上游 `tool_eddy_calibration.py` 方案；
- 使用插件自带 `[multitool_touch_z]` 单独校准相对 Z，再用其他方式校准 XY。

先建立基准工具，再校准其他工具。完整流程见[工具偏移](https://github.com/null01024/klipper-toolchange-stats/wiki/Tool-Offsets)、[Touch Z](https://github.com/null01024/klipper-toolchange-stats/wiki/Touch-Z)和[外部校准方案](https://github.com/null01024/klipper-toolchange-stats/wiki/External-Calibration-Options)。

## 11. 配置切片器并完成第一个打印

在切片器中建立与 Klipper 完全相同数量、顺序和喷嘴参数的工具：

```text
OrcaSlicer 挤出机 1 -> Klipper T0 -> [extruder]
OrcaSlicer 挤出机 2 -> Klipper T1 -> [extruder1]
```

OrcaSlicer 2.4.2 用户先完成以下最低配置：

1. 在 `打印机设置 -> 基础信息 -> 高级` 中把 `G-code风格` 设为 `Klipper固件`；
2. 在 `打印机设置 -> 材料 -> 设置单挤出机多材料` 中，让 `挤出机` 数量等于 `tool_count`，并关闭 `单挤出机多材料` 和 `手动更换丝材`；
3. 启用了 `[multitool_offsets]` 时，在每个 `打印机设置 -> 挤出机` 页面的基础信息区域把 `挤出机偏移` X/Y 设为 `0`，逐工具 Z 也只由插件负责；
4. 在 `打印机设置 -> 打印机G-code` 中让 `耗材丝更换G-code` 完全留空，由 OrcaSlicer 自动生成原生 `T0`、`T1`；
5. 按 [PRINT_START / PRINT_END](https://github.com/null01024/klipper-toolchange-stats/wiki/Print-Start-and-Print-End) 建立宏，再填写对应的 `打印机起始G-code` 和 `打印机结束G-code`；
6. 第一次测试在 `工艺 -> 材料 -> 擦拭塔` 中关闭 `启用`。

完整的占位符、生成 G-code 检查、Moonraker 连接和可选擦拭塔流程见 [OrcaSlicer 2.4.2 配置](https://github.com/null01024/klipper-toolchange-stats/wiki/OrcaSlicer-Configuration)。使用其他切片器时，按[通用切片器配置](https://github.com/null01024/klipper-toolchange-stats/wiki/Slicer-Configuration)建立同样的 `T0`、`T1` 接口。

工具切换 G-code 使用普通的 `T0`、`T1`，不要再套一层同名宏。第一次测试模型应只使用两个已验证工具，尺寸小、层数少、速度低，并方便观察 XY 对齐和 Z 高度。操作员必须全程在机器旁。

先分别验证单工具打印，再打印双工具对齐模型。若启用了 `[multitool_filament]`，可在 `PRINT_START` 中加入：

```gcode
CHECK_PRINT_FILAMENT TOOLS=0,1
```

不要在未启用该模块时调用这个命令。

## 12. 最后再启用可选模块

核心换头和双工具打印稳定后，每次只增加一个模块并完成该页的验证清单：

1. [夹紧检测](https://github.com/null01024/klipper-toolchange-stats/wiki/Clamp-Detection)
2. [耗材检测](https://github.com/null01024/klipper-toolchange-stats/wiki/Filament-Detection)
3. [打印前耗材检查](https://github.com/null01024/klipper-toolchange-stats/wiki/Print-Start-Filament-Check)
4. [断料续打](https://github.com/null01024/klipper-toolchange-stats/wiki/Runout-Continuation)
5. [换头统计](https://github.com/null01024/klipper-toolchange-stats/wiki/Toolchange-Statistics)
6. [内置 Mainsail 前端](https://github.com/null01024/klipper-toolchange-stats/wiki/Mainsail-Frontend)
7. [Spoolman](https://github.com/null01024/klipper-toolchange-stats/wiki/Spoolman)
8. [OrcaSlicer lane_data](https://github.com/null01024/klipper-toolchange-stats/wiki/OrcaSlicer-Lane-Data)

## 完成标准

- [ ] Klipper 和 Moonraker 无启动错误；
- [ ] `QUERY_TOOL_STATUS` 的内存值、持久化值和物理工具一致；
- [ ] 每个工具都能在低速下重复抓取和释放至少 5 次；
- [ ] `T0 -> T1 -> T0 -> UNTOOL` 没有碰撞、松脱或线束干涉；
- [ ] 每个热端的温度、风扇和挤出方向正确；
- [ ] XYZ 偏移已经测量、保存并通过对齐模型验证；
- [ ] 单工具打印和双工具小模型均成功；
- [ ] 失败后知道如何恢复机械状态和 `current_tool`，而不是直接重试。

下一步建议阅读[换头生命周期](https://github.com/null01024/klipper-toolchange-stats/wiki/Toolchange-Lifecycle)，了解插件在每条 `Tn` 命令中自动完成了哪些状态保护。
