# Quick Start：从零到第一次安全换头

> **视频教程：** [Klipper 换热端前端安装配置视频教程](https://www.bilibili.com/video/BV1dYTM6MEh2?)

如果你是第一次安装多工具插件，请从上到下完成本页，不要跳过配置检查和低速测试。本文不要求你了解插件源码，只说明现在要做什么、应该看到什么，以及出错后该停在哪里。

开始前先认识三个名称：

- **Klipper**：实际控制打印机运动和加热的软件；
- **Moonraker**：让网页和 Klipper 通信的服务；
- **Mainsail**：你在浏览器里看到的打印机控制页面。

完成本页后，你应该能够：

- 正确安装插件并启动 Klipper；
- 在 Mainsail 中看到换头界面和正确的工具数量；
- 在低速、冷态、空载条件下完成换头；两个及以上工具时测试 `T0 -> T1 -> UNTOOL`；
- 校准工具偏移；两个及以上工具时完成一个小型双工具测试打印。

> 如果某一步的结果与本文描述不同，请停在该步处理。不要带着启动错误或未知工具状态继续执行换头。

## 0. 开始前准备

开始前确认：

- 打印机已经可以正常使用 Klipper 和 Mainsail；
- XYZ 可以正常归位；
- 每个热端都能显示合理温度；
- 加热器、风扇和送丝电机已经分别测试；
- 已经知道每个工具的停靠位置和安全进出路径；
- 使用平时管理 Klipper 的普通 Linux 用户，不要使用 `root`；
- 急停或断电开关就在手边。

本文会使用两种命令：

- 标有“**SSH 终端**”的命令，在连接打印机主机后的 Linux 终端中执行；
- 标有“**Mainsail 控制台**”的命令，在 Mainsail 页面中的控制台输入。

### 先备份现有配置

**操作位置：SSH 终端**

```bash
cp -a ~/printer_data/config ~/printer_data/config.backup-before-multitool-$(date +%Y%m%d-%H%M%S)
```

这条命令只会创建一个带日期的备份目录。确认命令没有报错后再继续。更完整的安全检查见[前置条件与安全](https://github.com/null01024/klipper-toolchange-stats/wiki/Prerequisites-and-Safety)。

## 1. 先确认你的送丝方式

安装器会询问挤出机类型。这里不需要理解专业名词，只需回答一个问题：

**所有工具是否共用同一个送丝电机？**

| 你的机器 | 安装时选择 | 稍后确认的配置 |
| --- | --- | --- |
| 所有工具共用一个送丝电机 | 共享挤出机 | `sync_extruder_motion: True` |
| 每个工具都有自己的送丝电机 | 独立挤出机 | `sync_extruder_motion: False` |

工具编号始终从 `T0` 开始：

```text
T0 -> [extruder]
T1 -> [extruder1]
T2 -> [extruder2]
...
```

`[extruder]` 是 T0 的配置块，不要创建 `[extruder0]`。如果仍不确定自己的类型，先阅读[选择硬件模式](https://github.com/null01024/klipper-toolchange-stats/wiki/Choose-Your-Hardware-Mode)。

## 2. 运行安装脚本

**操作位置：SSH 终端**

网络可以直接访问 GitHub 时运行：

```bash
wget -O - https://raw.githubusercontent.com/null01024/klipper-toolchange-stats/main/install.sh | bash
```

如果 GitHub 访问受限，改用：

```bash
GH_PROXY=https://v6.gh-proxy.org/ wget -O - https://v6.gh-proxy.org/https://raw.githubusercontent.com/null01024/klipper-toolchange-stats/main/install.sh | GH_PROXY=https://v6.gh-proxy.org/ bash
```

两条命令选择一条即可，不要连续执行。脚本会下载项目并显示安装菜单。

这两条命令会直接执行下载到的脚本。请确认你信任项目地址以及所使用的代理；希望先查看脚本内容时，请使用[完整安装说明](https://github.com/null01024/klipper-toolchange-stats/wiki/Installation)中的“先下载，再执行”方法。

### 第一个菜单：安装模式

```text
1. 仅安装/更新插件及可选网页
2. 自动完成换热端配置
```

- **准备使用安装器生成全新热端配置：选择 `2`**。脚本会创建包含热端和送丝电机在内的一套新配置，本文后续以这个选项为主。
- 希望保留现有热端配置和文件布局，只安装插件：选择 `1`，然后按[最小配置](https://github.com/null01024/klipper-toolchange-stats/wiki/Minimal-Configuration)手工接入。

选择 `2` 时，如果已经存在 `~/printer_data/config/multitool/`，脚本会先把它移到一个名称带 `backup` 的目录，再创建新目录。终端会显示真实备份位置；不要删除它。

### 后续菜单怎么选

选择自动配置后，按实际机器回答：

| 安装器问题 | 新手选择方法 |
| --- | --- |
| 多热端扩展板 | 按实物选择：`1` 通用板、`2` LSP CAN_XII、`3` ZXZ-CAN_12、`4` 小螃蟹换热端扩展板；不确定时不要猜引脚 |
| 对刀方案 | 暂时不确定时选 `0`，先完成基础换头，再添加自动对刀 |
| 换头方案 | 使用 CxChanger 选 `1`，其他机构选 `0` 自定义 |
| 热端数量 | 输入真实工具数量，例如 2 个工具就填 `2` |
| 挤出机类型 | 自定义换头方案按第 1 步选择；CxChanger 会自动使用共享挤出机 |
| 停靠坞风扇 | 共享送丝电机时按实际接线选择；独立送丝电机时会自动设为每工具一个 |
| 配套前端 | 已经使用原版 Mainsail 时选 `1`；没有 Mainsail 时选 `0` |

安装器中的 CxChanger 自动配置只适用于共享送丝电机。CxChanger 改装为独立送丝电机时，请选择自定义方案，并按[共享与独立挤出](https://github.com/null01024/klipper-toolchange-stats/wiki/Shared-and-Independent-Extrusion)手动配置。

前端选项只能更新已经存在的 `~/mainsail`，不能替你首次安装原版 Mainsail。如果脚本提示目标目录不存在，先选择 `0` 完成插件安装，处理方法见本页 FAQ。

### 安装结束后

选择自动配置模式后，默认会得到：

```text
~/klipper-toolchange-stats/              插件文件
~/printer_data/config/multitool/         自动生成的配置
```

只安装或更新插件时不会创建或修改 `multitool/` 配置目录。

脚本会重启 Klipper。此时生成的配置中仍可能有必须填写的占位内容，因此 Klipper 暂时报错并不代表插件下载失败。**先完成下一步配置，不要立即执行 `T0`。**

使用特殊安装目录或非标准服务名称时，请改看[完整安装说明](https://github.com/null01024/klipper-toolchange-stats/wiki/Installation)。

## 3. 修改必须配置的文件

你可以使用 Mainsail 左侧的“机器”或“配置文件”页面编辑文件。下面的步骤适用于安装时选择了自动配置模式的用户；只安装插件的用户应先按[最小配置](https://github.com/null01024/klipper-toolchange-stats/wiki/Minimal-Configuration)建立配置，再回到第 4 步。

自动配置模式生成的文件位于：

```text
~/printer_data/config/multitool/
```

先搜索这个目录中的 `TODO_`。只要还有未替换的 `TODO_`，就不要启动加热、送丝或换头。

### 先处理原有热端配置

安装器生成的 `multihotend.cfg` 已经包含新的 `[extruder]`、`[extruder1]` 等热端配置。Klipper 不能同时加载两个同名配置。

在修改新文件前：

1. 在 Mainsail 中搜索全部配置，找到原来的 `[extruder]`、相邻的 `[tmc...]` 电机驱动配置和同名热端风扇；
2. 把原配置中已经验证过的喷嘴、热敏、电机和驱动参数作为填写新文件的参考；
3. 如果硬件已经接到新的扩展板，引脚必须按新扩展板实际接线填写，不能照搬原主板引脚；
4. 确认新文件填写完整后，删除原来的同名配置块，或移除加载旧文件的 `include`，只保留一份；
5. T1 及更多工具同样检查 `[extruder1]`、`[extruder2]` 和对应驱动配置。

如果不想改动原有热端配置，应改用“只安装插件”模式和[最小配置](https://github.com/null01024/klipper-toolchange-stats/wiki/Minimal-Configuration)，不要同时加载两套配置。

### 3.1 修改 `multihotend.cfg`

这个文件告诉 Klipper 扩展板、热端、风扇和送丝电机如何接线。请按自己的主板说明或原有可用配置填写：

- 扩展板的 CAN UUID，也就是这块板在系统中的识别码；
- 标有 `TODO_*_PIN` 的真实引脚；
- 热敏类型，例如实际使用的 Generic 3950 或 PT1000；
- 送丝电机的方向、转动距离、驱动型号和电流；模板中的驱动型号为 TMC2209，必须与实际硬件一致；
- 热端风扇和停靠坞风扇引脚；
- 喷嘴直径和耗材直径；
- 每个热端允许的最高温度、最大加热功率和 PID（温度控制校准）参数。

不要直接复制其他机器的 UUID、引脚或电机参数。填错这些内容可能导致无法连接扩展板、电机方向错误或加热器控制错误。

使用通用扩展板时，还要找到 `[board_pins multihotend]` 下的 `aliases`。其中 `T0H=`、`T0S=`、`IO0=` 等等号后默认是空的，不会被搜索 `TODO_` 找到；必须按扩展板实际引脚填写。

使用 LSP CAN_XII 时，安装器已经填好板载引脚名称，但仍要确认 CAN UUID、热敏类型和实际挤出机构参数。选择独立停靠坞风扇时，LSP 与通用板一样仍需逐个填写 `TODO_DOCK_FAN_Tn_PIN`。

使用小螃蟹换热端扩展板时，板上丝印的 H1/T1/IO1 到 H8/T8/IO8 已依次映射为插件的 T0 到 T7，`RGB=PC12` 仅作为 WS2812 alias 提供。选择独立停靠坞风扇时仍需逐个填写 `TODO_DOCK_FAN_Tn_PIN`；选择共享风扇时填写 `TODO_DOCK_FAN_PIN`。完整映射见 [Profile 配置格式](https://github.com/null01024/klipper-toolchange-stats/wiki/Profile-Format)。

使用 ZXZ-CAN_12 时，加热、热敏、限位和 `FAN0..FAN11` aliases 已固定。选择“每工具一个”停靠坞风扇时，安装器会自动让 `dock_fan_tN` 使用 `multihotend:FANn`；选择共享风扇时仍需填写 `TODO_DOCK_FAN_PIN`。`BOARD_FAN0/1` 与 `RGB0..3` 只提供 aliases，不会自动生成额外配置段。完整映射见 [Profile 配置格式](https://github.com/null01024/klipper-toolchange-stats/wiki/Profile-Format)。

模板中的温度上限、加热功率和 PID 只是起点，不代表适合你的热端。最高温度不得超过热敏、加热器和热端组件的安全范围；第一次打印前要逐个热端完成 PID 校准。

### 3.2 修改 `multitool_config.cfg`

先找到 `[multitool]`，重点确认以下几项：

| 配置项 | 应该怎么填 |
| --- | --- |
| `tool_count` | 真实工具数量；2 个工具就是 `2` |
| `z_hop` | 每次换头前向上抬升的距离，必须给 Z 轴顶部留出余量 |
| `feed_z` | Z 轴抬升速度，第一次测试使用已经验证过的保守速度 |
| `accel_swap` | 换头时的加速度，不要超过机器已经安全使用过的值 |
| `untool_safe_z` | 无工具起步时要去的绝对 Z 高度，必须实测不会碰床或停靠坞 |
| `sync_extruder_motion` | 共用送丝电机填 `True`，每工具独立送丝电机填 `False` |
| `extrude_compensation_length` | 第一次机械测试先设为 `0`，避免自动回抽或挤出 |
| `sync_active_spool` | 没有使用 Spoolman 耗材管理时建议先设为 `False` |

特别注意：`untool_safe_z` 是一个**绝对高度**。如果当前喷嘴高于这个数值，机器可能向下移动到该高度。不要把它理解为“再向上抬这么多”。

配置中的工具数量必须与热端配置一致：

```text
T0 使用 [extruder]
T1 使用 [extruder1]
T2 使用 [extruder2]
```

例如 `tool_count: 2` 时，必须同时存在 `[extruder]` 和 `[extruder1]`。完整示例见[最小配置](https://github.com/null01024/klipper-toolchange-stats/wiki/Minimal-Configuration)。

每个工具都有独立送丝电机时，每个 `[extruderN]` 都必须包含自己的完整电机配置。不要直接使用共享送丝电机的简化配置，具体检查见[共享与独立挤出](https://github.com/null01024/klipper-toolchange-stats/wiki/Shared-and-Independent-Extrusion)。

### 3.3 只保留一个 `[save_variables]`

`[save_variables]` 用来记住当前挂载的工具和校准结果。整个 Klipper 配置中只能有一份。

- 原配置没有 `[save_variables]`：保留安装器生成的内容；
- 原配置已经有 `[save_variables]`：保留原来的配置，删除 `multitool_config.cfg` 中重复的整个 `[save_variables]` 配置块。

不要直接清空或手工修改 `myvariables.cfg`。

### 3.4 配置实际换头动作

#### 使用 CxChanger

安装器从 `profiles/toolchange/10-cxchanger.conf` 生成 `change_tool.cfg`，并按实际工具数量创建 `t0` 到 `t{tool_count-1}` 的坞位变量。打开生成文件，逐个填写并实测：

- 每个工具的停靠 X/Y 坐标；
- 进入、横移和避让距离；
- 安全、快速和慢速移动速度。

第一次测试时把速度调低。详细填写方式见[CxChanger 完整示例](https://github.com/null01024/klipper-toolchange-stats/wiki/CxChanger-Worked-Example)。

#### 使用其他换头机构

打开 `multitool_config.cfg`，找到：

```text
multitool_release_tool
multitool_pickup_tool
```

默认内容会主动报错，这是为了防止机器在没有路径时误动作。你必须把它们替换成当前机器真实的“放回工具”和“抓取工具”动作。

换头路径与每台机器的机构和坐标有关，无法使用通用示例直接代替。如果还没有经过测量的安全路径，请停在这里，按[自定义换头钩子](https://github.com/null01024/klipper-toolchange-stats/wiki/Custom-Toolchange-Hooks)完成配置后再继续。

### 3.5 检查 `printer.cfg` 和旧换头命令

`printer.cfg` 顶部应有一行：

```ini
[include multitool/*.cfg]
```

只保留一行，不要重复添加。

如果以前使用过自己的换头命令，请在 Mainsail 配置编辑器中搜索并删除或改名旧的：

```text
[gcode_macro T0]
[gcode_macro T1]
[gcode_macro UNTOOL]
[gcode_macro CHANGE_TOOL]
```

插件会提供这些命令，旧配置继续使用相同名称会导致 Klipper 无法启动。

## 4. 确认配置已经生效

保存所有文件后，先重载配置。

**操作位置：Mainsail 控制台**

```gcode
RESTART
```

### 正常时应该看到

- Mainsail 恢复与打印机的连接；
- 页面不再显示 Klipper 配置错误；
- 控制台可以继续输入命令。

然后执行：

```gcode
QUERY_TOOL_STATUS
```

正常时会显示当前工具、工具数量和挤出机模式。第一次安装时显示“无工具”或 `-1` 很常见，表示软件认为机器当前没有挂载工具。

确认所有热端在冷态下都显示接近室温后，才能开始单独测试加热器和风扇。一次只测试一个热端；温度没有正常上升、读数突然异常或对应风扇没有启动时，立即关闭加热并检查配置。第一次打印前还应完成 PID 校准，参见[温度与挤出](https://github.com/null01024/klipper-toolchange-stats/wiki/Temperature-and-Extrusion)。

如果 `RESTART` 后仍报错，先处理页面显示的**第一条配置错误**。不要在 Klipper 未正常连接时执行 `T0`。常见错误可以直接查阅本页末尾 FAQ 或[启动故障排查](https://github.com/null01024/klipper-toolchange-stats/wiki/Troubleshooting-Startup)。

## 5. 确认 Mainsail 前端效果

安装时选择了配套前端后，重新打开 Mainsail。正常页面会出现“换头系统”区域：

![Mainsail 换头系统预览](https://raw.githubusercontent.com/null01024/klipper-toolchange-stats/main/img/web_preview.png)

你至少应该能够确认：

- 页面显示的工具数量与 `tool_count` 一致；
- 当前工具的编号按钮是绿色；机器没有挂载工具时，没有编号按钮处于绿色；
- 已配置耗材检测时，料盘上能看到百分比或 `--`、`空`、`?` 等状态；
- 已配置夹具、偏移、统计或 Spoolman 时，对应状态能够显示。

耗材、夹具、偏移、统计或 Spoolman 内容取决于是否配置了相应功能。某个可选区域没有数据，不代表基础换头安装失败。尤其要注意：**没有配置耗材检测模块时，前端会按“有料”绘制工具，这不是传感器确认。**

### 页面没有换头界面时

先确认 Klipper 在页面顶部显示为已连接，再强制刷新浏览器或清理该站点缓存。如果仍没有换头界面，确认脚本更新的是 Web 服务实际使用的 `~/mainsail`。

<details>
<summary>仍无法显示时：用控制台区分后端和前端问题</summary>

在 Mainsail 控制台执行：

```gcode
QUERY_TOOL_STATUS
```

- 命令也不存在或 Klipper 正在报错：返回第 3、4 步修复插件和 Klipper 配置；
- 命令正常，但没有换头界面：强制刷新浏览器或清理该站点缓存；

</details>

更详细的检查见[Mainsail 前端](https://github.com/null01024/klipper-toolchange-stats/wiki/Mainsail-Frontend)。页面显示正常只代表数据已经接通，**不代表换头坐标已经安全**。

## 6. 对齐页面状态与机器状态

第一次动作前，肉眼确认机器当前挂着哪个工具，再查看“换头系统”面板。页面记录必须与机器实际状态一致。例如：

- 机器上没有挂工具，所有工具编号按钮都不应为绿色；
- 机器上挂着 T0，编号 `0` 的按钮应为绿色。

状态已经一致时不需要输入任何命令，直接继续下一步。

如果机器上确实没有工具，但软件显示了某个工具，可以执行：

```gcode
SAVE_VARIABLE VARIABLE=current_tool VALUE=-1
RESTART
```

如果机器上确实挂着 T0，但软件没有显示 T0，可以执行：

```gcode
SAVE_VARIABLE VARIABLE=current_tool VALUE=0
RESTART
```

其他工具把数值改成对应编号。这些命令只修改记录，不会移动机器；因此必须先亲眼确认实际工具。状态不一致时不要用重复执行 `T0` 的方式尝试修复。完整恢复方法见[状态修复](https://github.com/null01024/klipper-toolchange-stats/wiki/Recovery-and-State-Repair)。

## 7. 第一次低速、冷态换头

第一次动作前：

1. 把所有热端目标温度设为 `0`；
2. 确认 `extrude_compensation_length: 0`；
3. 移除热床上的模型和停靠坞附近障碍物；
4. 把靠近停靠坞的移动速度临时调低；
5. 确认 Z 轴有足够向上移动的空间；
6. 把手放在急停或断电开关旁，但不要把手伸入运动区域。

**操作位置：Mainsail 的归零控件和“换头系统”面板**

下面的操作必须**逐项完成**。每一步都要等运动完全停止、确认结果正确后再继续：

| 界面操作 | 应该看到什么 |
| --- | --- |
| 点击 XYZ 归零 | XYZ 正常归位，页面没有归零错误 |
| 再次核对工具按钮 | 绿色编号与机器实际挂载工具一致 |
| 点击编号 `0` | 无工具时只抓取 T0，完成后编号 `0` 变绿 |
| 点击编号 `1` | 先放回 T0，再抓取 T1，完成后编号 `1` 变绿 |
| 再次点击当前绿色的编号 `1` | 把 T1 放回停靠坞，完成后没有编号保持绿色 |

只有一个工具时跳过编号 `1`，测试“点击编号 `0`抓取，再次点击编号 `0`卸下”即可。按钮可以点击不代表机器已经归零或路径安全；不要快速连续点击，也不要在上一次动作完成前发送下一次换头。

<details>
<summary>需要从控制台测试时</summary>

可以依次发送 `G28`、`T0`、`T1`、`UNTOOL`，但仍须逐条发送并在每条命令后确认机器和页面状态。单工具机器跳过 `T1`。`QUERY_TOOL_STATUS` 只在界面没有刷新或需要排障时使用。

</details>

出现以下任何情况都要立即停止：

- 移动方向或停靠位置错误；
- 工具没有完全放下或锁紧；
- 线束被拉扯；
- 喷嘴、工具或滑车接近碰撞；
- 控制台出现错误但机器仍在运动。

急停或断电后，先人工确认工具实际位置，再按第 6 步修正页面记录。不要连续重发换头命令。完整验收表见[第一次安全换头](https://github.com/null01024/klipper-toolchange-stats/wiki/First-Safe-Toolchange)。

## 8. 校准工具偏移

不同工具的喷嘴位置通常有细小差异。没有校准 X、Y、Z 偏移时，双工具打印可能错位或刮到模型。

只有一个工具时不需要校准工具之间的相对偏移，确认普通 Z 偏移正确后可以继续第 9 步。

根据安装时选择的方式继续：

- 选择了微动对刀：按[外部校准方案](https://github.com/null01024/klipper-toolchange-stats/wiki/External-Calibration-Options)完成设置和测量；
- 选择了涡流对刀：按同一页面的涡流方案完成设置；
- 暂时没有自动对刀：按[工具偏移](https://github.com/null01024/klipper-toolchange-stats/wiki/Tool-Offsets)手工测量并保存结果；
- 只需要独立校准 Z：参见[Touch Z](https://github.com/null01024/klipper-toolchange-stats/wiki/Touch-Z)。

先确定一个基准工具，再测量其他工具相对它的偏移。不要使用未知的全零偏移直接开始双工具打印。

校准后重新启动 Klipper，再逐个切换工具，确认页面中的偏移值与校准结果一致。

## 9. 配置 OrcaSlicer 并完成第一次打印

OrcaSlicer 中的第一个挤出机对应 Klipper 的 T0，第二个对应 T1：

```text
OrcaSlicer 挤出机 1 -> Klipper T0 -> [extruder]
OrcaSlicer 挤出机 2 -> Klipper T1 -> [extruder1]
```

OrcaSlicer 2.4.2 至少完成以下设置：

1. 在 `打印机设置 -> 基础信息 -> 高级` 中，把 `G-code 风格` 设为 `Klipper 固件`；
2. 让 OrcaSlicer 的挤出机数量等于 `tool_count`；
3. 关闭 `单挤出机多材料` 和 `手动更换丝材`；
4. 如果偏移由本插件管理，把 OrcaSlicer 中每个挤出机的 X/Y 偏移设为 `0`，不要在两个位置重复补偿；
5. 把 `耗材丝更换 G-code` 留空，让切片结果直接使用 `T0`、`T1`。

**推荐配置（可以暂时跳过）：**

- 从第一次多工具测试开始使用擦拭塔：在 `工艺 -> 材料 -> 擦拭塔`（部分界面显示为“擦料塔”）中打开 `启用`，在 `打印机设置 -> 材料 -> 擦拭塔` 中把类型设为 `类型 2`，并在 `打印机设置 -> 基础信息 -> 高级` 中启用 `使用相对E距离`；
- 启用擦拭塔时，保持 `在擦拭塔上换头` 关闭，机械停靠、释放和抓取仍由插件负责。

擦拭塔可以清理喷嘴残料并让出料更稳定，通常能改善换头后的打印效果，因此本教程推荐开启。但它不是安装或换头成功的验收条件；暂时不开启时也可以继续完成本页。

完整界面位置和打印起止代码见[OrcaSlicer 2.4.2 配置](https://github.com/null01024/klipper-toolchange-stats/wiki/OrcaSlicer-Configuration)和[PRINT_START / PRINT_END](https://github.com/null01024/klipper-toolchange-stats/wiki/Print-Start-and-Print-End)。

第一次打印按下面顺序进行：

1. 每个已配置工具分别完成小型单工具打印；只有一个工具时只测试 T0；
2. 确认温度、风扇、送丝方向和偏移都正确；
3. 有两个及以上工具时，再打印尺寸小、层数少、速度低的双工具对齐模型，推荐让这次测试包含类型 2 擦拭塔；
4. 如果启用了擦拭塔，切片后确认塔位于可打印区域内，与模型留有间距，并检查模型、擦拭塔和工具坞之间的移动路径；
5. 操作员全程留在机器旁，随时准备停止。

确认基础打印稳定后，再逐项启用[夹紧检测](https://github.com/null01024/klipper-toolchange-stats/wiki/Clamp-Detection)、[耗材检测](https://github.com/null01024/klipper-toolchange-stats/wiki/Filament-Detection)、[断料续打](https://github.com/null01024/klipper-toolchange-stats/wiki/Runout-Continuation)、[Spoolman](https://github.com/null01024/klipper-toolchange-stats/wiki/Spoolman)等进阶功能。一次只增加一个功能，便于发现问题来源。

## 完成检查

- [ ] 安装脚本执行完成；
- [ ] 配置目录中没有未处理的 `TODO_`；
- [ ] 安装时选择的扩展板与机器上的实际板卡一致；
- [ ] 使用通用扩展板时，`aliases` 中需要使用的引脚已经填写；
- [ ] 使用 ZXZ-CAN_12 时，已按共享或独立接线方式核对停靠坞风扇配置；
- [ ] Klipper 和 Moonraker 能正常连接；
- [ ] Mainsail 显示的工具数量与 `tool_count` 一致；
- [ ] Mainsail 能看到换头系统，绿色工具编号与机器实际状态一致；
- [ ] 页面记录与机器实际挂载工具一致；
- [ ] 每个工具都能低速抓取和放回；
- [ ] 单工具机器的 `T0 -> UNTOOL`，或多工具机器的 `T0 -> T1 -> UNTOOL`，没有碰撞、松脱或线束干涉；
- [ ] 每个热端的温度、风扇和送丝方向正确；
- [ ] 每个热端的温度上限、加热功率和 PID 已按实际硬件确认；
- [ ] 两个及以上工具时，XYZ 工具偏移已经校准；
- [ ] 每个工具的单工具测试打印成功；两个及以上工具时，小型双工具测试打印也成功。

## 常见问题

### 安装命令一直下载失败怎么办？

**原因：** 打印机主机无法直接访问 GitHub，或者当前代理不可用。

**解决：** 先使用本页提供的 `GH_PROXY` 安装命令。如果代理命令也失败，检查主机网络、DNS 和代理地址后重试。不要在一次失败的下载上继续配置。

### 脚本提示“不要以 root 身份运行”怎么办？

**原因：** 使用 `root` 安装会让配置和插件文件的所有者不一致，后续 Mainsail 或 Klipper 可能无法修改它们。

**解决：** 退出 `root`，使用平时管理 Klipper 的普通用户重新运行命令。脚本需要系统权限时会自己调用 `sudo`。

### 脚本找不到 Klipper、配置目录或 `klipper.service` 怎么办？

**原因：** 机器可能使用了非默认安装路径、不同服务名称，或者 Klipper 尚未完整安装。

**解决：** 先确认原版 Klipper 可以正常启动。标准安装通常使用 `~/klipper` 和 `~/printer_data/config`；非标准安装请按[完整安装说明](https://github.com/null01024/klipper-toolchange-stats/wiki/Installation)指定实际路径，不要通过 `root` 绕过检查。

### 第一次安装时不知道菜单选什么怎么办？

**解决：** 准备用安装器生成全新热端配置时选模式 `2`；希望保留现有热端配置时选模式 `1`，再按最小配置手工接入。不确定对刀方式时选 `0`；按实际主板选择扩展板；按实际机构选择 CxChanger 或自定义；工具数量填写真实数量；送丝方式按“是否共用一个送丝电机”判断。已有原版 Mainsail 时前端选 `1`，否则选 `0`。

### 安装完成后 Klipper 仍然报错，是安装失败吗？

**原因：** 自动生成的配置包含当前机器专用的 UUID、引脚和热端参数，安装脚本无法替你猜这些值。

**解决：** 返回第 3 步，搜索并替换全部 `TODO_`，然后执行 `RESTART`。优先处理页面显示的第一条错误；配置未正常加载前不要执行换头。

### 配置里还有 `TODO_*` 可以先试一下吗？

不可以。`TODO_*` 表示尚未填写的硬件信息，可能造成扩展板无法连接、风扇或电机引脚错误。必须全部替换为本机真实值。通用扩展板还要单独检查 `aliases` 中等号后的空值，因为它们不带 `TODO_`。

### 提示重复的 `[save_variables]` 怎么办？

**原因：** 原配置和 `multitool_config.cfg` 各有一份 `[save_variables]`。

**解决：** 整套 Klipper 配置只保留一份。通常保留原来已经正常使用的配置，并删除 `multitool_config.cfg` 中重复的整个配置块。不要删除原来的变量文件。

### 提示 `[extruder]` 或 `[tmc2209 extruder]` 重复怎么办？

**原因：** 安装器生成的新热端配置和原来的热端配置被同时加载。

**解决：** 先确认已经把原配置中仍需使用的硬件参数填写到 `multihotend.cfg`，再删除原来的同名配置块，或移除加载旧文件的 `include`。每个名称只能保留一份；不想迁移原配置时应改用“只安装插件”模式。

### 提示缺少 `[extruder1]` 怎么办？

**原因：** `tool_count` 大于实际配置的工具数量。例如填写了 `tool_count: 2`，却只有 T0 的 `[extruder]`。

**解决：** 为 T1 补齐 `[extruder1]`，并继续按顺序配置更多工具；或者把 `tool_count` 改回真实数量。不要用减少数量的方式掩盖尚未完成的硬件配置。

### 提示 `T0`、`T1`、`UNTOOL` 或 `CHANGE_TOOL` 重复怎么办？

**原因：** 旧换头命令仍在其他配置文件中。

**解决：** 在 Mainsail 配置编辑器中搜索同名 `[gcode_macro ...]`，删除、改名或停止加载旧文件，然后执行 `RESTART`。

### 执行 `T0` 时提示换头动作尚未配置怎么办？

**原因：** 默认的放回和抓取动作会故意报错，防止未配置坐标时发生碰撞。

**解决：** CxChanger 用户填写 `change_tool.cfg`；其他机构实现 `multitool_release_tool` 和 `multitool_pickup_tool`。完成低速路径检查前不要删除报错后直接尝试高速换头。

### 安装前端时提示 `~/mainsail` 不存在怎么办？

**原因：** 配套前端是对已有 Mainsail 的更新，安装脚本不负责首次安装原版 Mainsail。

**解决：** 本次前端选择 `0`，先安装并确认原版 Mainsail 可用。之后重新运行同一安装命令，安装模式选 `1`、前端选 `1`。

### Mainsail 能打开，但没有换头系统怎么办？

先在控制台执行 `QUERY_TOOL_STATUS`：

- 命令不存在或 Klipper 报错：修复插件安装和 Klipper 配置；
- 命令正常：强制刷新浏览器、清理该站点缓存，并确认 Web 服务使用的是脚本更新的 `~/mainsail`。

详细排查见[前端与集成故障排查](https://github.com/null01024/klipper-toolchange-stats/wiki/Troubleshooting-Frontend-and-Integrations)。

### 页面一直显示旧工具或旧版本怎么办？

**解决：** 先执行 `QUERY_TOOL_STATUS` 确认命令返回正确状态，再强制刷新浏览器或清理站点缓存。如果命令显示的状态本身错误，先按第 6 步核对机器实际挂载工具。

### 页面显示的工具与机器上实际工具不一致怎么办？

不要直接执行 `T0`、`T1` 或 `UNTOOL`。先人工确认机器上实际挂载的工具，再按第 6 步修正记录。软件记录错误时重复换头可能让机器尝试抓取已经挂载的工具。

### 如何恢复安装前的配置？

优先使用第 0 步创建的完整备份。自动配置模式还会在配置目录中保留名称带 `multitool.backup` 的旧目录，安装终端会显示准确路径。恢复前先停止打印并确认备份位置，按[备份、更新与卸载](https://github.com/null01024/klipper-toolchange-stats/wiki/Backup-Update-and-Uninstall)操作，不要直接删除仍被 `printer.cfg` 加载的目录。

其他问题可查看[完整 FAQ](https://github.com/null01024/klipper-toolchange-stats/wiki/FAQ)、[启动故障排查](https://github.com/null01024/klipper-toolchange-stats/wiki/Troubleshooting-Startup)和[换头故障排查](https://github.com/null01024/klipper-toolchange-stats/wiki/Troubleshooting-Toolchange)。
