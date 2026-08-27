# 夹紧检测

`[multitool_clamp]` 是可选的安全检查模块。它把一个数字输入引脚解释为工具头夹紧开关，并让主换头流程在关键节点确认机械状态。没有配置这个 section 时，插件不会执行夹紧检查。

## 在 Mainsail 中怎么看

![耗材、续打组和夹具状态示例](https://raw.githubusercontent.com/wiki/null01024/klipper-toolchange-stats/images/filament-clamp-status.png)

> 图片使用匿名演示数据。左上角的绿色“夹具 已夹紧”来自演示状态。

配置本模块后，“换头系统”面板顶部会显示夹具状态：

- `夹具 已夹紧`：最近一次状态是夹紧。
- `夹具 已释放`：最近一次状态是释放。
- `未初始化`、未知或黄色警告：还没有可靠的真实上报，不能继续把它当成安全确认。

这个标签只显示后端收到的状态，不会主动夹紧或释放工具。机器静止时手动改变开关，标签应随物理状态变化；这比一开始就执行换头更适合作为首次检查。

## 适用范围与依赖

需要满足以下条件：

- 已启用 `[multitool]`，并且 `T0` 到 `Tn` 的机械换头钩子已经可以单独工作。
- 有一个能反映工具头是否锁定的开关或传感器，并接到 Klipper 可用的输入引脚。
- `[save_variables]` 仍建议保留，因为它是主插件的必需配置；夹紧模块本身不保存开关状态。

模块使用 Klipper 的 `buttons` helper 注册输入。约定是：`PRESSED` 表示物理上已夹紧，`RELEASED` 表示物理上已释放。电平是否需要反相由引脚前缀决定，模块没有单独的 `pressed_value` 选项。

## 配置

```ini
[multitool_clamp]
pin: ^!toolhead:TOOL_CLAMP
settle_ms: 50
```

| 配置项 | 默认值 | 说明 |
| --- | ---: | --- |
| `pin` | 必填 | 夹紧开关输入引脚。`PRESSED` 必须对应“已夹紧”。 |
| `settle_ms` | `50` | 每次检查前先执行 `M400`，再等待的去抖时间，单位 ms，必须大于等于 0。 |

引脚前缀沿用 Klipper 语法：`!` 反相，`^` 启用上拉，`~` 启用下拉。`^!` 只是“上拉并反相”的组合，实际前缀应按电路的空闲电平和开关接法决定。不要直接套用示例引脚名。

主流程会自动在这些位置检查：

1. 进入换头时：当前有工具则期望 `clamped`，当前没有工具则期望 `released`。
2. 执行释放钩子后：期望 `released`。
3. 执行抓取钩子后：期望 `clamped`。

因此，钩子宏只负责机械动作；动作完成后必须用 `M400` 等待运动队列清空。主流程会另外执行 `M400` 和 `settle_ms` 等待。

## 启动状态与种子化

`buttons` helper 只在电平变化时回调。开机后约 2 秒（模块内部固定宽限期）仍没有收到回调时，日志会给出警告。第一次执行断言时，如果状态仍为未知，模块会暂时把它种子化为“本次期望的状态”以放行首次换头，并在控制台标明“种子化”。

种子化不是传感器读数：任何一次真实电平变化都会覆盖它。如果机械状态与期望不符，首次种子化可能掩盖一次接线问题，所以在首次使用前务必手动验证开关，而不能把种子化提示当作通过证明。

## 高级查询与状态

查询当前状态：

```gcode
QUERY_CLAMP_STATUS
```

可能看到：

- `已夹紧 (raw=PRESSED)`
- `已释放 (raw=RELEASED)`
- `未知 (raw=UNKNOWN)`
- 若使用了种子化，还会显示“种子化，尚未收到真实上报”。

在 [Mainsail](https://github.com/null01024/klipper-toolchange-stats/wiki/Mainsail-Frontend) 的状态页面或 Klipper 状态 API 中，对象 `multitool_clamp` 暴露：

```text
state:     clamped | released | unknown
raw_state: PRESSED | RELEASED | UNKNOWN
seeded:    true | false
```

模块没有单独的“强制夹紧/释放”命令；安全状态必须由机械动作和输入开关共同建立。

## 验证步骤

在工具远离运动危险区域、打印机空闲时：

1. 重启 Klipper，等待启动宽限期结束并打开“换头系统”面板。
2. 在机器静止且远离运动危险区域时，手动使开关处于释放和夹紧两种状态，确认标签分别显示“已释放”和“已夹紧”。
3. 如果显示相反，修改 `!`；如果一直不变，检查公共地、输入电压、引脚别名和 `^`/`~`。
4. 仍无法判断时执行 `QUERY_CLAMP_STATUS`，确认物理“已夹紧”对应 `PRESSED/clamped`，“已释放”对应 `RELEASED/released`，且 `seeded` 为 `false`。
5. 在低速、较高 Z 高度且随时可断电的条件下，用工具按钮先测试一个已知安全的 T0 换头，再点击当前绿色按钮执行卸载，最后测试另一个工具。
6. 每一步都等待运动结束，确认夹具标签和机器实际状态一致；需要深入排查时再查看控制台的“夹紧自检通过”记录。

### 预期结果

每个检查点都通过，机械动作结束后状态与实际工具位置一致。任何一个检查点失败都应停止继续换头。

```mermaid
flowchart TD
    A[输入回调] --> B{电平}
    B -->|PRESSED| C[state=clamped]
    B -->|RELEASED| D[state=released]
    C --> E[换头流程断言]
    D --> E
    E -->|匹配期望| F[继续]
    E -->|不匹配| G[command error，停止换头]
    E -->|启动后无回调| H[按期望种子化并警告]
```

## 常见错误与安全恢复

### `夹紧自检失败`

常见原因是 `pin` 反相方向错误、开关安装方向相反、钩子动作距离不够，或工具头实际没有坐到位。保持打印机暂停/空闲，关闭加热（如有需要），不要通过反复重试来“撞”工具。先执行 `QUERY_CLAMP_STATUS`，再检查开关和机械路径；修正配置后重启 Klipper，并重新从单个工具的低速换头开始。

### 一直是 `UNKNOWN` 或频繁在两种状态间跳变

检查引脚别名是否属于实际 MCU、输入是否悬空、上拉/下拉是否与电路匹配，以及开关是否抖动。可以增大 `settle_ms`，但它只能减少机械去抖造成的误报，不能修复错误电平或坏接线。

### 默认钩子报“未实现”

这不是夹紧模块故障。`multitool_release_tool` 和 `multitool_pickup_tool` 仍是默认报错宏，需要先按 [自定义换头钩子](https://github.com/null01024/klipper-toolchange-stats/wiki/Custom-Toolchange-Hooks) 或 [CxChanger 示例](https://github.com/null01024/klipper-toolchange-stats/wiki/CxChanger-Worked-Example)实现真实动作。

### 检查失败后如何恢复

先停止运动并确认工具头没有卡在坞内或半夹紧位置。只有在机械状态明确、安全且打印机仍处于可控状态时，才手动完成释放/抓取并重新查询；不要用 `SAVE_VARIABLE` 或手工改状态字段伪造夹紧状态。必要时执行 `RESTART`，重新建立 Klipper 与传感器状态。

## 相关页面

- [Quick Start](https://github.com/null01024/klipper-toolchange-stats/wiki/Quick-Start)
- [工具换头生命周期](https://github.com/null01024/klipper-toolchange-stats/wiki/Toolchange-Lifecycle)
- [CxChanger 实例](https://github.com/null01024/klipper-toolchange-stats/wiki/CxChanger-Worked-Example)
- [传感器与断料续打故障排查](https://github.com/null01024/klipper-toolchange-stats/wiki/Troubleshooting-Sensors-and-Runout)
- [状态参考](https://github.com/null01024/klipper-toolchange-stats/wiki/Status-Reference)
