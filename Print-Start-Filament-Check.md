# 打印前耗材检查

`CHECK_PRINT_FILAMENT` 用于在 `PRINT_START` 中检查本次打印实际会用到的工具通道。它只检查耗材传感器状态，不负责装料、加热、归零或选择起始工具；这些动作仍由你的打印宏和 OrcaSlicer 参数负责。

## 依赖

必须启用 `[multitool_filament]`，并为 `[multitool]` 的 `tool_count` 配置对应的 `pin_0` 到 `pin_{n-1}`。如果没有加载耗材模块，`CHECK_PRINT_FILAMENT` 命令不存在。

传感器电平规则和启动状态处理见 [耗材检测](https://github.com/null01024/klipper-toolchange-stats/wiki/Filament-Detection)。

## 命令格式

```gcode
CHECK_PRINT_FILAMENT TOOLS=0,1,2
```

`TOOLS` 是逗号分隔的工具编号：

- 解析器会忽略空段和每一段两端的空白，因此末尾逗号可以接受；但 G-code 参数本身以空格分隔，实际传参应使用不含空格的 `TOOLS=0,1,2,`。
- 按出现顺序去重，例如 `TOOLS=0,1,0` 实际只检查 `0,1`。
- 编号必须在 `0..tool_count-1`。
- `TOOLS` 为空或省略时输出“跳过检查”，不会阻止 `PRINT_START`。

检查结果的行为：

| 状态 | 行为 |
| --- | --- |
| 明确已装载 | 通过该通道检查 |
| 明确已卸载 | 输出错误并抛出 Klipper `command_error`，中止当前 `PRINT_START` |
| 未知 | 输出警告，按有料处理，不阻止启动 |
| 非数字或越界 | 命令参数错误，`PRINT_START` 中止 |

当所有指定通道均已装载时，控制台会显示“所有所需通道均已装料，检查通过”。

## 在 `PRINT_START` 中接入

让 OrcaSlicer 把本次 G-code 使用的工具列表传给 `PRINT_START`，并在任何可能移动或加热的动作前调用检查：

```ini
[gcode_macro KTC_PRINT_START]
gcode:
    {% set tools = params.TOOLS|default("")|string %}
    {% set initial_tool = params.INITIAL_TOOL|default(0)|int %}
    {% if tools|trim %}
        CHECK_PRINT_FILAMENT TOOLS={tools}
    {% endif %}

    # 下面继续放你的归零、加热、Tn、调平等动作
    G28
    T{initial_tool}
```

双工具 OrcaSlicer 2.4.2 的 `打印机起始G-code` 示例：

```gcode
KTC_PRINT_START BED_TEMP={bed_temperature_initial_layer_single} EXTRUDER_TEMP={first_layer_temperature[initial_tool]} INITIAL_TOOL={initial_tool} TOOLS={if is_extruder_used[0]}0,{endif}{if is_extruder_used[1]}1,{endif}
```

`TOOLS` 由 OrcaSlicer 的 `is_extruder_used` 条件根据实际使用工具生成；三工具及以上按相同格式继续增加索引。不要固定写一组可能包含空料通道的编号。省略或传空值时，上面的宏会明确跳过检查，不会默认检查 T0。`INITIAL_TOOL` 是宏参数，与 `CHECK_PRINT_FILAMENT` 的 `TOOLS` 没有自动关联。完整模板见 [OrcaSlicer 2.4.2 配置](https://github.com/null01024/klipper-toolchange-stats/wiki/OrcaSlicer-Configuration)。

如果打印宏会在检查前就调用 `Tn`，那么无料检查可能已经在换头阶段失败；为用户提供清晰的打印前错误，应把 `CHECK_PRINT_FILAMENT` 放在 `PRINT_START` 的前段。

```mermaid
sequenceDiagram
    participant S as OrcaSlicer
    participant P as PRINT_START
    participant F as multitool_filament
    participant K as Klipper
    S->>P: TOOLS=0,1,...
    P->>F: CHECK_PRINT_FILAMENT
    F-->>P: 状态总览
    alt 所需通道都有料或仅未知
        P->>K: 继续归零/加热/换头
    else 明确无料或参数非法
        F-->>K: command_error
        K-->>P: 中止启动
    end
```

## 启动后的未知状态

传感器按钮只有在电平变化时才会回调。重启后立即执行检查时，某个通道可能仍是 `未知`；模块会警告并按有料处理。启动宽限期默认为 5 秒，宽限期后仍没有上报的通道会落定为“已卸载”。

因此，可靠做法是：

1. 重启后等待 `boot_grace_s`，执行 `QUERY_FILAMENT_STATUS`。
2. 实际插拔或装料，让每个传感器产生一次变化。
3. 确认每个本次打印通道都显示 `已装载` 后再开始打印。

如果机器必须在重启后立即启动打印，应把未知状态视为需要人工确认，而不要仅依赖“未知放行”策略。

## 验证步骤

1. 让 `T0` 有料、`T1` 无料，执行 `CHECK_PRINT_FILAMENT TOOLS=0,1,`。
2. 预期控制台先输出两个通道的状态，然后报告 `T1` 无耗材并中止命令；不会继续执行宏中后续动作。
3. 装入 `T1`，等待状态变化，再次执行同一命令，预期检查通过。
4. 测试 `TOOLS=` 或省略参数，预期只提示跳过；确认这不会误以为检查过了。
5. 测试 `TOOLS=0,x`、`TOOLS=99` 等非法输入，预期命令错误。

### 预期结果

所有实际使用且已装料的通道会通过检查，明确无料或非法参数会在加热、归零和工具切换前中止 `PRINT_START`；空 `TOOLS` 则明确提示跳过，不会伪装成已完成检查。

在真实打印前，先用一份只包含短移动和少量挤出的测试文件验证 `PRINT_START` 的顺序。不要在传感器含义尚未确认时运行无人值守打印。

## 常见错误与安全恢复

### `TOOLS` 中有无料通道

保持打印机空闲，装料并确认 `QUERY_FILAMENT_STATUS` 已更新，再重新运行 `PRINT_START`。如果通道实际有料却显示无料，检查 `pin_n`、`!` 反相和上拉/下拉配置。

### 检查没有执行

确认 `[multitool_filament]` 已写入并且 Klipper 已 `RESTART`，再确认宏中调用的是准确的 `CHECK_PRINT_FILAMENT` 命令。空的 `TOOLS` 参数会按设计跳过检查。

### 启动中止后继续打印

命令错误只中止当前 G-code 宏，不会自动装料或替换通道。先处理缺料并重新执行完整的 `PRINT_START`；不要只跳过检查后直接运行未完成的加热、调平或起始线流程。

### 与断料续打的关系

这是打印开始前的一次性检查。打印中的传感器事件由 [断料续打](https://github.com/null01024/klipper-toolchange-stats/wiki/Runout-Continuation) 处理，两者都读取同一组 `pin_n` 状态，但触发条件和恢复流程不同。

## 相关页面

- [Quick Start](https://github.com/null01024/klipper-toolchange-stats/wiki/Quick-Start)
- [耗材检测](https://github.com/null01024/klipper-toolchange-stats/wiki/Filament-Detection)
- [断料续打](https://github.com/null01024/klipper-toolchange-stats/wiki/Runout-Continuation)
- [打印开始与结束](https://github.com/null01024/klipper-toolchange-stats/wiki/Print-Start-and-Print-End)
- [基础 G-code 用法](https://github.com/null01024/klipper-toolchange-stats/wiki/Basic-G-Code-Usage)
- [传感器与断料续打故障排查](https://github.com/null01024/klipper-toolchange-stats/wiki/Troubleshooting-Sensors-and-Runout)
