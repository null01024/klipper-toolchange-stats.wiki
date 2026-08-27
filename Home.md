# klipper-toolchange-stats 完整中文教程

`klipper-toolchange-stats` 是一个 Klipper 多热端 / 多工具头换头框架。它注册 `T0`、`T1`、`UNTOOL` 等命令，并把机械换头、工具状态、温度、挤出机同步、工具偏移、耗材检测、断料续打、统计、Spoolman 和 OrcaSlicer 数据串成一条可检查的流程。

> **机械安全提示**：插件不会知道你的停靠坞坐标、避障路径和夹持机构是否安全。第一次动作前必须关闭加热、移除打印件和障碍物、降低速度，并把手放在急停或断电开关旁。默认换头钩子会主动报错；在替换成真实机械动作之前，它不能用于打印。

## 从这里开始

- **第一次安装**：[Quick Start：从零到第一次安全换头](https://github.com/null01024/klipper-toolchange-stats/wiki/Quick-Start)
- **使用 OrcaSlicer 打印**：[OrcaSlicer 2.4.2 配置](https://github.com/null01024/klipper-toolchange-stats/wiki/OrcaSlicer-Configuration)
- **完整安装说明**：[安装](https://github.com/null01024/klipper-toolchange-stats/wiki/Installation)
- **已有插件，只查参数**：[配置参考](https://github.com/null01024/klipper-toolchange-stats/wiki/Configuration-Reference)
- **遇到启动错误**：[启动故障排查](https://github.com/null01024/klipper-toolchange-stats/wiki/Troubleshooting-Startup)
- **遇到机械换头失败**：[换头故障排查](https://github.com/null01024/klipper-toolchange-stats/wiki/Troubleshooting-Toolchange)

完整目录始终显示在页面侧栏中。

## 这套教程覆盖什么

教程从一台已经能正常运行 Klipper 的机器开始，走完以下闭环：

1. 判断机器是共享物理 E 步进还是每个工具独立 E 步进。
2. 安装 Klipper 插件和可选 Moonraker / Mainsail 组件。
3. 建立 `T0 -> [extruder]`、`T1 -> [extruder1]` 的编号关系。
4. 实现自定义换头钩子，或配置 CxChanger 示例方案。
5. 低速验证第一次抓取、切换和卸载。
6. 校准并应用 XYZ 工具偏移。
7. 配置 OrcaSlicer 或其他切片器，并完成第一个双工具测试打印。
8. 按需启用夹紧检测、耗材检测、断料续打、统计、Spoolman 和 OrcaSlicer 联动。
9. 掌握状态修复、更新、备份、卸载和故障定位方法。

教程不会替你决定 MCU 引脚、CAN UUID、停靠坞坐标、探测深度或安全速度。这些值必须按自己的硬件测量。

## 系统结构

```mermaid
flowchart TD
    S[save_variables 持久化] --> M[multitool 主模块]
    E[extruder / extruder1 / ...] --> M
    M --> H[释放与抓取钩子]
    C[multitool_clamp] --> M
    F[multitool_filament] --> M
    M --> O[multitool_offsets]
    Z[multitool_touch_z 或外部校准] --> O
    M --> T[multitool_stats]
    M --> W[Moonraker multitool_lane_data]
    W --> P[Spoolman / OrcaSlicer / 前端]
```

只有 `[multitool]`、`[save_variables]`、挤出机映射和两个机械钩子是核心必需项。其余模块都可以在核心换头稳定后单独启用。

## 先判断硬件模式

| 模式 | 常见结构 | 关键配置 |
| --- | --- | --- |
| 共享物理 E 步进 | 多个可切换热端，共用一套送料步进 | 通常保持 `sync_active_extruder: True` 和 `sync_extruder_motion: True` |
| 独立 E 步进 | 每个完整工具头有自己的挤出机步进 | 通常保持 `sync_active_extruder: True`，设置 `sync_extruder_motion: False` |

这两个模式不能凭“有几个 `[extruderN]`”判断，必须看物理送料步进。详见[选择硬件模式](https://github.com/null01024/klipper-toolchange-stats/wiki/Choose-Your-Hardware-Mode)。

## 推荐学习顺序

### 第一阶段：只让核心换头稳定

[前置条件与安全](https://github.com/null01024/klipper-toolchange-stats/wiki/Prerequisites-and-Safety) -> [安装](https://github.com/null01024/klipper-toolchange-stats/wiki/Installation) -> [最小配置](https://github.com/null01024/klipper-toolchange-stats/wiki/Minimal-Configuration) -> [第一次安全换头](https://github.com/null01024/klipper-toolchange-stats/wiki/First-Safe-Toolchange)

### 第二阶段：校准并开始打印

[工具偏移](https://github.com/null01024/klipper-toolchange-stats/wiki/Tool-Offsets) -> [外部校准方案](https://github.com/null01024/klipper-toolchange-stats/wiki/External-Calibration-Options) 或 [Touch Z](https://github.com/null01024/klipper-toolchange-stats/wiki/Touch-Z) -> [PRINT_START / PRINT_END](https://github.com/null01024/klipper-toolchange-stats/wiki/Print-Start-and-Print-End) -> [OrcaSlicer 2.4.2 配置](https://github.com/null01024/klipper-toolchange-stats/wiki/OrcaSlicer-Configuration)

使用其他切片器时，最后一步改为[通用切片器配置](https://github.com/null01024/klipper-toolchange-stats/wiki/Slicer-Configuration)。

### 第三阶段：逐个增加安全和自动化功能

[夹紧检测](https://github.com/null01024/klipper-toolchange-stats/wiki/Clamp-Detection) -> [耗材检测](https://github.com/null01024/klipper-toolchange-stats/wiki/Filament-Detection) -> [断料续打](https://github.com/null01024/klipper-toolchange-stats/wiki/Runout-Continuation) -> [换头统计](https://github.com/null01024/klipper-toolchange-stats/wiki/Toolchange-Statistics)

### 第四阶段：连接前端与外部系统

[内置 Mainsail 前端](https://github.com/null01024/klipper-toolchange-stats/wiki/Mainsail-Frontend) -> [Spoolman](https://github.com/null01024/klipper-toolchange-stats/wiki/Spoolman) -> [OrcaSlicer lane_data](https://github.com/null01024/klipper-toolchange-stats/wiki/OrcaSlicer-Lane-Data)

## 前端效果

![Mainsail 工具切换面板](https://raw.githubusercontent.com/null01024/klipper-toolchange-stats/main/img/web_preview.png)

Mainsail 的编译产物已经内置在插件仓库的 `mainsail/` 目录中，安装脚本可以直接部署，不需要再下载独立的前端仓库。当前项目只维护这套 Mainsail 前端集成。

前端只是状态显示和操作入口。面板显示正常不代表机械路径、传感器电平或偏移已经验证；最终验收仍要以受控实机测试为准。

## 文档和代码的边界

- Wiki 以插件源码中的实际命令、默认值和状态字段为准。
- CxChanger 是可选的机械方案示例，不是唯一支持的结构。
- `tools_calibrate.py` 和 `tool_eddy_calibration.py` 属于外部项目；本 Wiki 只说明与本插件的集成边界，并链接到上游说明。
- 仓库当前没有覆盖实机机械动作的自动化测试，因此每个高风险页面都提供人工验证清单。

发现文档与当前代码不一致时，请在[项目 Issues](https://github.com/null01024/klipper-toolchange-stats/issues)中附上插件提交号、相关配置和完整错误信息。
