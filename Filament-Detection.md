# 耗材检测

`[multitool_filament]` 是可选的耗材通道状态模块。它为每个工具头注册一个输入引脚，维护“已装载/已卸载/未知”状态，并把状态提供给换头前检查、断料续打和 Orca lane data 同步。

未声明这个 section 时，主插件不会阻止换头，等同于没有启用耗材检查。声明后，通道数直接取 `[multitool]` 的 `tool_count`，不存在单独的 `channel_count`。

## 在 Mainsail 中怎么看

![耗材、续打组和夹具状态示例](https://raw.githubusercontent.com/wiki/null01024/klipper-toolchange-stats/images/filament-clamp-status.png)

> 图片使用匿名演示数据。真实颜色、余量、工具数量和状态以你的配置与传感器为准。

“换头系统”面板会把每个耗材通道画在对应工具上方：

- 显示百分比或 `--`：传感器报告已装载；百分比来自 Spoolman 余量，不是传感器测量值，未绑定料盘时通常显示 `--`。
- 显示 `空`：传感器明确报告已卸载。
- 显示 `?`：启动后尚未得到明确状态。
- 工具下方同色圆点和“断料续打组”区域表示组别及接替顺序；前端只列出至少包含两个成员的组。

首次验证时，逐个插入和拔出耗材，直接观察对应工具是否在“百分比/`空`”之间变化。**只有已经配置 `[multitool_filament]` 并完成实际插拔测试时，界面状态才可作为传感器结果；未配置本模块时，前端默认按有料绘制。**

## 依赖与电平约定

需要：

- 已启用 `[multitool]`，并且 `tool_count` 正确。
- 为 `0` 到 `tool_count - 1` 的每个通道配置一个 `pin_n`。
- 每个传感器的电平能稳定反映耗材是否在位。

模块使用 Klipper `buttons` helper，约定为：

- `PRESSED` -> `loaded=True`，控制台显示“已装载”。
- `RELEASED` -> `loaded=False`，控制台显示“已卸载”。

如果电路相反，应给引脚加 `!` 反相；`^` 和 `~` 分别请求上拉和下拉。模块没有 `pressed_value` 配置项。

## 可选：断料检测开关安装模型

如果还没有合适的开关固定方式，可以使用项目作者设计的 [断料检测开关安装模型（MakerWorld）](https://makerworld.com.cn/zh/models/2620355-duo-re-duan-ba-tong-dao-jin-liao-kou-duan-liao-jia#profileId-3022231)。打开链接即可查看模型详情和下载方式。

这个模型只用于安装和固定断料检测开关，不是启用耗材检测的必需条件。也可以使用其他能够稳定触发开关的安装方式。安装完成后，先手动插入和拔出耗材，确认 Mainsail 中对应通道能在有料和空料状态之间正确变化，再测试断料续打。

## 配置

下面的示例假设 `tool_count: 4`：

```ini
[multitool_filament]
pin_0: ^multihotend:IO0
pin_1: ^multihotend:IO1
pin_2: ^multihotend:IO2
pin_3: ^multihotend:IO3
boot_grace_s: 5
runout_event_delay: 3
continuation_groups: [0,1],[2,3]
runout_continue_length: 50
runout_continue_poll_s: 0.3
```

| 配置项 | 默认值 | 说明 |
| --- | ---: | --- |
| `pin_0` ... `pin_{n-1}` | 必填 | 与工具编号一一对应的耗材检测引脚；`PRESSED` 必须表示有料。 |
| `boot_grace_s` | `5` | 启动后等待按钮状态上报的秒数，必须大于等于 0。宽限期后仍无回调的通道会落定为“已卸载”。 |
| `runout_event_delay` | `3` | 一次断料处理结束后的去抖窗口，单位 s，必须大于等于 0。 |
| `continuation_groups` | 空 | 有序续打组，例如 `[0,1],[2,3]`。留空时只报告状态，不自动处理断料。 |
| `runout_continue_length` | `0` | 断料后继续消耗的净送料长度，单位 mm；`0` 表示立即进入断料处理。 |
| `runout_continue_poll_s` | `0.3` | 延后续打时读取 E 轴位置的间隔，单位 s，最小 `0.05`。 |

`continuation_groups` 中的编号必须在 `0..tool_count-1`，同一个工具不能出现在多个组中。组内顺序有意义，续打搜索会从当前工具之后开始并环绕到组首；组 `[0,1,2]` 与 `[2,1,0]` 的优先顺序不同。

## 状态处理规则

启动时，按钮可能尚未产生回调：

- 在宽限期内状态可能是 `未知`。换头前断言会发出警告并按“有料”放行，以免启动即因未知阻塞。
- 宽限期结束后仍未收到回调的通道会被种子化为 `已卸载`，并输出一次状态总览。
- 之后每次真实电平变化都会更新状态，并发出 `M118` 提示，同时请求刷新 Orca lane data。

换头前的 `assert_loaded` 规则是：明确“已卸载”会阻止切换；“未知”只警告并放行；未启用本模块时不阻止。请求的工具无料且属于续打组时，主流程会尝试按组顺序选择有料替代工具；整个组明确无料则报错。具体断料时序见 [断料续打](https://github.com/null01024/klipper-toolchange-stats/wiki/Runout-Continuation)。

## 高级查询与 API 状态

查询所有通道和续打设置：

```gcode
QUERY_FILAMENT_STATUS
```

输出包括每个通道的 `已装载`、`已卸载` 或 `未知`，以及续打组和延后长度。没有配置续打组时会明确显示“断料仅提示，不自动续打/暂停”。

在 [Mainsail](https://github.com/null01024/klipper-toolchange-stats/wiki/Mainsail-Frontend) 的状态页面或 Klipper 状态 API 中，`multitool_filament` 状态字段如下：

```text
tool_count:              工具数
loaded:                  [true | false | null, ...]
runout_enabled:          是否配置 continuation_groups
continuation_groups:     [[0, 1], [2, 3], ...]
runout_continue_length:   配置的长度
runout:
  active:                 是否处于断料处理/延后阶段
  tool:                   触发断料的工具，未激活时为 -1
  remaining_mm:           延后阶段剩余净送料
  continue_length:        配置的长度
```

## 验证步骤

1. 重启 Klipper，等待 `boot_grace_s` 结束并打开“换头系统”面板。
2. 对每个通道逐一插入和拔出耗材，确认对应料盘在百分比或 `--` 与 `空` 之间变化，且变化只发生在正确的工具上。
3. 如果使用续打组，确认工具下方圆点与组卡片的成员及顺序符合配置。
4. 分别准备一个“有料”成员和一个“无料”成员，在空闲、低速和安全高度用工具按钮做单次换头，确认无料工具会按组规则替换或报错。
5. 断料续打必须先准备好标准 `PAUSE`、`CHANGE_TOOL`、`RESUME` 宏，再按[断料续打](https://github.com/null01024/klipper-toolchange-stats/wiki/Runout-Continuation)进行短打印测试。

如果界面不变化或结果与实物不一致，再使用 `QUERY_FILAMENT_STATUS` 和控制台 `M118` 提示检查原始状态。若设置了 `runout_continue_length`，还可通过状态 API 确认 `remaining_mm` 按净挤出减少。

### 预期结果

状态与传感器一致，明确无料的工具不会被普通换头选中，配置的续打组能按声明顺序找到替代工具。

## 常见错误与安全恢复

### 启动时报缺少 `pin_n`

`pin_0` 到 `pin_{tool_count-1}` 都是必填。先确认 `tool_count` 与实际通道数一致，再为每个通道配置真实引脚。不要通过减少 `tool_count` 来掩盖未接线的工具头，否则会改变插件注册的 `Tn` 范围。

### 状态一直为“未知”或与实际相反

检查 MCU 引脚别名、公共地、电平修饰符和传感器安装方向。开机后未变化的通道会在宽限期后显示“已卸载”，这不代表传感器已经被成功读取；首次测试必须实际插拔并观察回调。

### 换头时报“通道无耗材”

这是明确 `RELEASED` 状态的保护。装料后等待传感器回调，再次执行换头；如果使用了续打组，确认替代通道确实有料且组配置无越界/重复编号。不要手工改 `myvariables.cfg` 伪造传感器状态。

### 续打没有自动触发

自动断料只在 `continuation_groups` 非空、`print_stats.state` 恰为 `printing`、断料通道是当前工具且不在换头/上一次断料处理期间时触发。没有续打组时这是预期行为。完整条件和时序见 [断料续打](https://github.com/null01024/klipper-toolchange-stats/wiki/Runout-Continuation)。

### 修改配置后的恢复方式

先让打印保持暂停或空闲，检查工具头和耗材路径，修正配置后执行 `RESTART`。如果延后续打期间手动暂停、补料、换头或打印结束，插件会自动取消计时器；确认传感器状态后再决定是否手动恢复打印。

## 相关页面

- [Quick Start](https://github.com/null01024/klipper-toolchange-stats/wiki/Quick-Start)
- [打印前耗材检查](https://github.com/null01024/klipper-toolchange-stats/wiki/Print-Start-Filament-Check)
- [断料续打](https://github.com/null01024/klipper-toolchange-stats/wiki/Runout-Continuation)
- [OrcaSlicer lane data](https://github.com/null01024/klipper-toolchange-stats/wiki/OrcaSlicer-Lane-Data)
- [配置参考](https://github.com/null01024/klipper-toolchange-stats/wiki/Configuration-Reference)
- [传感器与断料续打故障排查](https://github.com/null01024/klipper-toolchange-stats/wiki/Troubleshooting-Sensors-and-Runout)
