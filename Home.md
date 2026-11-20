# klipper-toolchange-stats

![klipper-toolchange-stats 多工具头换头统计封面](https://raw.githubusercontent.com/null01024/klipper-toolchange-stats/main/img/klipper-toolchange-stats-cover.png)

`klipper-toolchange-stats` 为 Klipper 多热端 / 多工具头设备提供一套完整的换头流程。它把工具切换、耗材检测、工具偏移、换头统计以及 Mainsail、Spoolman、OrcaSlicer 联动集中到一起，让你能看清当前状态，也更容易发现问题。

**第一次使用：** [从零开始安装](https://github.com/null01024/klipper-toolchange-stats/wiki/Quick-Start) · [安装前要准备什么](https://github.com/null01024/klipper-toolchange-stats/wiki/Prerequisites-and-Safety) · [配置 OrcaSlicer](https://github.com/null01024/klipper-toolchange-stats/wiki/OrcaSlicer-Configuration)

> **机械安全提示**：软件不知道你的停靠位置、避障路径和夹持机构是否安全。第一次动作前请关闭加热、移除打印件和障碍物、降低速度，并把手放在急停或断电开关旁。默认换头动作只是安全占位，必须先替换并验证，才能用于打印。

## 所有工具，一屏看清

完成后端配置、安装内置 Mainsail 前端，并让 Mainsail 成功连接到这台 Klipper 后，仪表盘会出现“换头系统”面板。你可以在这里看到当前工具、各通道耗材、断料续打顺序、换头耗时和工具偏移。

![Mainsail 换头系统完整界面](https://raw.githubusercontent.com/null01024/klipper-toolchange-stats/main/img/web_preview.png)

前端会根据已启用的功能显示内容。没有配置耗材检测、偏移、统计或 Spoolman 时，对应信息不会出现，这是正常现象。

## 1. 工具切换：知道正在使用哪一个工具

- `T0`、`T1`、`T2` 代表不同工具，绿色按钮表示当前工具。
- 设备空闲并完成安全验证后，点击其他工具按钮可以切换；点击当前绿色工具会执行卸载，打印时则由切片文件中的命令控制。
- 启用统计功能后，完整换头通常依次显示“释放”“抓取”“等温”；首次抓取或只卸载工具时，只显示实际执行的阶段。
- 绿色脉冲表示正在处理的工具，其他工具会暂时变暗。

![工具切换过程动画](https://raw.githubusercontent.com/wiki/null01024/klipper-toolchange-stats/images/home-toolchange.gif)

动画使用真实的 Mainsail 换头面板和演示状态录制，只表示前端收到的状态，不代表机械动作已经通过安全验证。

详细说明：[第一次安全换头](https://github.com/null01024/klipper-toolchange-stats/wiki/First-Safe-Toolchange) · [基础操作](https://github.com/null01024/klipper-toolchange-stats/wiki/Basic-G-Code-Usage) · [一次换头经历哪些步骤](https://github.com/null01024/klipper-toolchange-stats/wiki/Toolchange-Lifecycle) · [CxChanger 示例](https://github.com/null01024/klipper-toolchange-stats/wiki/CxChanger-Worked-Example)

## 2. 耗材检测：断料后按顺序继续打印

- 配置耗材传感器后，每个工具会显示“有料”“空”或“状态未知”。
- 可以把使用相同耗材的工具排成续打组，例如 `T2 -> T1`。
- 只有正在打印、断料的是当前工具、已配置续打组，并且组内存在明确“有料”的替代工具时，才会自动续打。
- 如果设置了继续消耗长度，T2 断料后会先用完送料管中的残余耗材，再自动切换到 T1；设为 0 时会立即进入续打处理。
- 没有配置续打组时只会更新耗材状态；已经配置续打组但没有可用替代工具时，打印机会暂停。

![断料续打过程动画](https://raw.githubusercontent.com/wiki/null01024/klipper-toolchange-stats/images/home-runout-continuation.gif)

橙色脉冲表示检测到断料的通道；进度条表示送料管中剩余耗材的消耗进度。动画中的工具编号和长度只是示例。

详细说明：[耗材检测](https://github.com/null01024/klipper-toolchange-stats/wiki/Filament-Detection) · [断料续打](https://github.com/null01024/klipper-toolchange-stats/wiki/Runout-Continuation) · [传感器与断料排错](https://github.com/null01024/klipper-toolchange-stats/wiki/Troubleshooting-Sensors-and-Runout)

## 3. 工具偏移：让不同喷嘴落在同一个位置

- 可以为每个工具保存相对于基准工具的 X、Y、Z 偏移。
- 启用偏移功能后，切换工具时会自动应用对应偏移，前端会标出基准工具、当前工具和未校准工具。
- 自适应 Z 和 Touch Z 都是可选功能，可以在基础换头稳定后再启用。
- 偏移值必须通过实际测量得到，不能直接照抄其他机器的数据。

详细说明：[工具偏移](https://github.com/null01024/klipper-toolchange-stats/wiki/Tool-Offsets) · [自适应 Z](https://github.com/null01024/klipper-toolchange-stats/wiki/Adaptive-Z-Offset) · [Touch Z](https://github.com/null01024/klipper-toolchange-stats/wiki/Touch-Z) · [其他校准方案](https://github.com/null01024/klipper-toolchange-stats/wiki/External-Calibration-Options)

## 4. 换头统计与外部工具联动

- 统计本次打印和历史累计的换头次数、总耗时以及平均每次耗时。
- 把换头拆成释放、抓取和等待温度三个阶段，方便判断时间主要花在哪里。
- 使用 Spoolman 时，可以把料盘颜色、材料和剩余量关联到具体工具。
- 热端灯柱可常亮显示各自的耗材色，安装 LED Effect 后还可用不同节奏识别加热、换头和断料。[热端 RGB 状态灯](https://github.com/null01024/klipper-toolchange-stats/wiki/RGB-Status-Lights)
- 使用 OrcaSlicer 时，可以同步工具颜色、材料和温度；详细页面会说明所需的数据连接。

![Mainsail 中的换头统计和工具偏移](https://raw.githubusercontent.com/wiki/null01024/klipper-toolchange-stats/images/home-stats-offsets.png)

图片上半部分是本次与累计换头统计，下半部分是每个工具的 XYZ 偏移；图中数值均为演示数据。

详细说明：[换头统计](https://github.com/null01024/klipper-toolchange-stats/wiki/Toolchange-Statistics) · [Spoolman](https://github.com/null01024/klipper-toolchange-stats/wiki/Spoolman) · [OrcaSlicer 数据同步](https://github.com/null01024/klipper-toolchange-stats/wiki/OrcaSlicer-Lane-Data) · [Mainsail 前端](https://github.com/null01024/klipper-toolchange-stats/wiki/Mainsail-Frontend)

## 不需要一次启用所有功能

建议先完成安装和第一次安全换头，再逐项增加耗材检测、断料续打、偏移校准、统计和外部工具联动。这样出现问题时，更容易知道应该检查哪一部分。

本项目既可用于共享送料步进的多热端结构，也可用于每个工具带独立挤出机的结构。不了解自己属于哪一种时，请先阅读[选择硬件模式](https://github.com/null01024/klipper-toolchange-stats/wiki/Choose-Your-Hardware-Mode)。

## 开始使用

- **第一次安装：** [Quick Start：从零到第一次安全换头](https://github.com/null01024/klipper-toolchange-stats/wiki/Quick-Start)
- **准备开始切片：** [OrcaSlicer 2.4.2 配置](https://github.com/null01024/klipper-toolchange-stats/wiki/OrcaSlicer-Configuration)
- **已有配置，只查参数：** [配置参考](https://github.com/null01024/klipper-toolchange-stats/wiki/Configuration-Reference)
- **遇到问题：** [启动失败](https://github.com/null01024/klipper-toolchange-stats/wiki/Troubleshooting-Startup) · [换头失败](https://github.com/null01024/klipper-toolchange-stats/wiki/Troubleshooting-Toolchange) · [前端异常](https://github.com/null01024/klipper-toolchange-stats/wiki/Troubleshooting-Frontend-and-Integrations)
- **先看看别人常问什么：** [常见问题](https://github.com/null01024/klipper-toolchange-stats/wiki/FAQ)

完整文档目录始终显示在页面侧栏中。发现文档与当前代码不一致时，请在[项目 Issues](https://github.com/null01024/klipper-toolchange-stats/issues)中附上插件提交号、相关配置和完整错误信息。
