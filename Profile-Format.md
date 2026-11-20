# Profile 配置格式

安装器使用仓库内的声明式 Profile 生成 PCB 和换头方案菜单：

~~~text
profiles/
├── FORMAT.txt
├── boards/
│   ├── 00-generic.conf
│   ├── 20-zxz-can-12.conf
│   ├── 30-little-crab-hotend-expansion.conf
│   └── 40-zxz-ercf-8.conf
└── toolchange/
    └── 10-cxchanger.conf
~~~

Profile 属于仓库版本的一部分，不是用户配置覆盖目录。安装器更新已有仓库前要求工作区干净；需要维护自己的 Profile 时，应把修改提交到自己的分支或 fork，再从该分支运行安装器。

## 读取时机与顺序

`configure` 模式在同步仓库后读取 Profile，并在创建插件软链接、下载对刀组件或修改用户配置前完成全部校验。两个目录内所有 Profile 都会被校验，因此未选中的坏文件也会中止安装，不会等到菜单选择后才报错。

`plugins` 模式不读取 Profile，也不要求这两个目录存在。

发现规则如下：

- 只读取对应目录第一层的可读普通 `*.conf` 文件，不接受符号链接。
- 文件名只能包含字母、数字、点、下划线和连字符。
- 文件按 `LC_ALL=C` 的文件名顺序进入菜单。
- PCB 从菜单编号 1 开始，第一项是默认值。
- “自定义”换头方案由安装器内置，固定为编号 0 和默认值；目录中的换头方案从编号 1 开始。
- 目录不存在、不可读、为空，或任一文件无效时，`configure` 立即失败。

## 通用文件格式

元数据使用 `key=value`，正文由一行精确的 `---` 分隔：

~~~text
format_version=1
name=示例
...
---
类型相关正文
~~~

文件必须使用 LF 换行、以换行结尾，且不能包含制表符或其他控制字符。字段名只允许小写字母、数字和下划线；字段值不能为空或包含首尾空格。`format_version` 当前必须为 `1`。

未知字段、重复的单值字段、重复的 `---`、类型不匹配的字段和同类 Profile 重名都会导致安装失败。在下方对应类型列出的 `generate_note` 与 `completion_note` 是允许重复的多值字段。

## PCB Profile

PCB Profile 放在 `profiles/boards/*.conf`。元数据接口为：

~~~text
format_version=1
name=<菜单名称>
max_tools=<1..16>
config_note=<写入 multihotend.cfg 的说明>
dock_fan_alias_prefix=<可选的独立停靠坞风扇 alias 前缀>
generate_note=<可重复；生成后提示>
completion_note=<可重复；最终检查提示>
---
aliases:
    ...
~~~

正文第一个非空、非注释行必须是唯一的 `aliases:` 声明，alias 名称不能重复。`T0H`/`T0S` 到 `T{max_tools-1}H`/`T{max_tools-1}S` 必须连续、唯一地存在，且不能定义超出 `max_tools` 的热端 alias。`IOn`、`FANn`、`RGB`/`RGBn` 等其他 alias 可以按板卡能力添加。

设置 `dock_fan_alias_prefix=FAN` 时，`FAN0` 到 `FAN{max_tools-1}` 必须全部存在且引脚非空。用户选择“每工具一个停靠坞风扇”后，安装器会生成 `multihotend:FAN0`、`multihotend:FAN1` 等固定引用。共享停靠坞风扇仍生成 `TODO_DOCK_FAN_PIN`，不会自动选取其中一个 `FANn`。

### 当前 PCB 菜单

| 编号 | Profile | 最大工具数 | 每工具独立停靠坞风扇 |
| ---: | --- | ---: | --- |
| 1 | 通用自定义多热端板 | 8 | 生成 `TODO_DOCK_FAN_Tn_PIN` |
| 2 | ZXZ-CAN_12 | 12 | 自动使用 `multihotend:FANn` |
| 3 | 小螃蟹换热端扩展板 | 8 | 生成 `TODO_DOCK_FAN_Tn_PIN` |
| 4 | ZXZ-ERCF_8 | 8 | 自动使用 `multihotend:FANn` |

四种板卡的共享风扇模式都生成 `TODO_DOCK_FAN_PIN`。通用板的热端和传感器别名须按实物填写。三块具名扩展板的板载别名已固定，CAN UUID、热敏类型、挤出机和其他 `TODO_*` 参数仍需确认。

## ZXZ-CAN_12 引脚

`profiles/boards/20-zxz-can-12.conf` 定义以下固定 aliases：

| 工具 | 加热 `TnH` | 热敏 `TnS` | 限位 `IOn` | 停靠坞风扇 `FANn` |
| ---: | --- | --- | --- | --- |
| T0 | PE12 | PA7 | PC14 | PA15 |
| T1 | PE13 | PA6 | PE0 | PC10 |
| T2 | PE14 | PA5 | PE2 | PC11 |
| T3 | PE15 | PA4 | PE4 | PC12 |
| T4 | PB10 | PA3 | PE6 | PD2 |
| T5 | PB11 | PA2 | PF10 | PD3 |
| T6 | PE11 | PA1 | PF9 | PD4 |
| T7 | PE10 | PA0 | PC15 | PD5 |
| T8 | PE9 | PC3 | PC13 | PD6 |
| T9 | PE8 | PC2 | PE1 | PD7 |
| T10 | PE7 | PC1 | PE3 | PB3 |
| T11 | PB2 | PC0 | PE5 | PB4 |

额外 aliases：

| 用途 | Alias | 引脚 |
| --- | --- | --- |
| 板载额外风扇 | `BOARD_FAN0` | PA14 |
| 板载额外风扇 | `BOARD_FAN1` | PA13 |
| RGB | `RGB0` | PD8 |
| RGB | `RGB1` | PD9 |
| RGB | `RGB2` | PD10 |
| RGB | `RGB3` | PD11 |

启用 RGB 时，在 `multitool_rgb_effects.cfg` 中把 `TODO_RGB_PIN` 改成实际使用的输出，例如接在 RGB0 上就填 `multihotend:RGB0`。`BOARD_FAN0` 和 `BOARD_FAN1` 供手工配置风扇时引用。引脚沿用 Profile 原值，安装器不会自动添加 `!`、`^` 或 `~`。[热端 RGB 状态灯](https://github.com/null01024/klipper-toolchange-stats/wiki/RGB-Status-Lights)

## 小螃蟹换热端扩展板引脚

`profiles/boards/30-little-crab-hotend-expansion.conf` 将板上 1 起始丝印映射到插件的 0 起始工具编号：H1/T1/IO1 对应 T0，依次到 H8/T8/IO8 对应 T7。

| 工具 | 加热 `TnH` | 热敏 `TnS` | 扩展 IO `IOn` |
| ---: | --- | --- | --- |
| T0 | PC6 | PA2 | PC8 |
| T1 | PC7 | PA0 | PC9 |
| T2 | PB10 | PA1 | PA8 |
| T3 | PB2 | PA3 | PA13 |
| T4 | PB1 | PA4 | PA14 |
| T5 | PB0 | PA5 | PA15 |
| T6 | PC5 | PA7 | PC10 |
| T7 | PC4 | PA6 | PC11 |

板载 WS2812 使用 `RGB=PC12`。灯带接在该输出时，在 RGB 配置中填写 `multihotend:RGB`。该板没有固定停靠坞风扇别名，共享和每工具独立风扇都要填写各自的 `TODO_DOCK_FAN*` 引脚。

## ZXZ-ERCF_8 的 RGB 输出

板上 0～7 路对应 T0～T7，独立停靠坞风扇对应 `FAN0` 到 `FAN7`。灯带数据输出的别名为 `RGB=PD8`，接在此处时填写 `multihotend:RGB`。

## 换头方案 Profile

换头方案 Profile 放在 `profiles/toolchange/*.conf`。元数据接口为：

~~~text
format_version=1
name=<菜单名称>
description=<菜单说明或项目地址>
hardware_mode=prompt|shared_extruder|multi_toolhead
release_macro=<释放宏>
pickup_macro=<抓取宏>
completion_note=<可重复；最终检查提示>
---
# 完整的 change_tool.cfg 正文
~~~

`name=自定义` 由安装器保留，文件型方案不能使用这个名称。选择内置自定义方案不会生成 `change_tool.cfg`，两个公共钩子会保留默认报错实现，直到用户填写真实动作。`release_macro` 与 `pickup_macro` 必须是两个不同且合法的 G-code 宏名，也不能使用两个公共钩子的名称。

`hardware_mode` 决定安装器是否询问挤出硬件模式：

| 值 | 行为 |
| --- | --- |
| `prompt` | 继续询问共享挤出机或独立工具头 |
| `shared_extruder` | 强制使用共享挤出机 |
| `multi_toolhead` | 强制使用独立工具头，并使用每工具一个停靠坞风扇 |

正文会生成一个完整的 `change_tool.cfg`，并且必须恰好定义一次 `release_macro` 和 `pickup_macro` 声明的宏。正文不能重新定义公共 `multitool_release_tool` 或 `multitool_pickup_tool`；安装器会把这两个公共钩子改成转发，并始终传入 `TOOL={params.TOOL}`。

需要按工具数量重复的内容可以放在唯一一组模板标记中：

~~~ini
# BEGIN MULTITOOL_TOOL_TEMPLATE
variable_t@@TOOL@@_dock_x: 0
variable_t@@TOOL@@_dock_y: 0
# END MULTITOOL_TOOL_TEMPLATE
~~~

安装器会为 `T0` 到 `T{tool_count-1}` 各展开一次，并替换块内全部 `@@TOOL@@`。标记必须各自独占一行、成对出现且最多一组；`@@TOOL@@` 不能出现在块外。生成文件中残留任一模板标记或 `@@TOOL@@` 都会被视为错误。

## CxChanger

当前 `profiles/toolchange/10-cxchanger.conf` 是菜单编号 1，声明 `hardware_mode=shared_extruder`、`release_macro=_release_tool` 和 `pickup_macro=_pickup_tool`。安装器据此：

1. 强制使用共享挤出机模式。
2. 按实际 `tool_count` 生成对应数量的 `variable_tN_dock_x`/`variable_tN_dock_y`。
3. 生成 `~/printer_data/config/multitool/change_tool.cfg`。
4. 让两个公共钩子分别转发到 `_release_tool` 与 `_pickup_tool`。

生成配置中的坐标、横移/避让距离和速度仍是模板起始值，必须按机器实测。完整调试流程见 [CxChanger 完整示例](https://github.com/null01024/klipper-toolchange-stats/wiki/CxChanger-Worked-Example)。

## 修改前检查

新增或修改 Profile 后，至少检查：

~~~bash
bash -n install.sh
git diff --check
~~~

再用 `configure` 模式实际确认菜单顺序、工具数量上限、生成文件和失败提示。Profile 校验通过只表示声明格式可被安装器安全读取，不表示板卡接线、运动路径、温度限制或速度已经适合你的机器。
