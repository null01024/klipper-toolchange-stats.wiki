# 归属、许可证与上游项目

本页把仓库中的代码、配置模板和外部依赖分开说明。外部项目的版本、许可证和使用条件应以各自仓库为准。

## 本项目

`klipper-toolchange-stats` 的仓库地址是[GitHub 仓库](https://github.com/null01024/klipper-toolchange-stats)。仓库自己的 Python extras、Moonraker component、安装脚本和内置 Mainsail 编译产物由本项目维护；根目录许可证文件为 [GPL-3.0-only](https://github.com/null01024/klipper-toolchange-stats/blob/main/LICENSE)。

本项目不拥有 Klipper、Moonraker、CxChanger 或校准插件的原始代码。配置模板中的调用关系不改变这些项目的归属。

## CxChanger

[CxChanger](https://github.com/cx330-TXY/CxChanger) 是独立的工具停靠/磁吸换头方案，归 `cx330-TXY` 社区/作者所有。仓库的 [`profiles/toolchange/10-cxchanger.conf`](https://github.com/null01024/klipper-toolchange-stats/blob/main/profiles/toolchange/10-cxchanger.conf) 包含面向该机构的 G-code 路径 Profile：安装器按工具数量生成 dock 坐标变量，并由本项目的 `multitool_release_tool`/`multitool_pickup_tool` 钩子转发。实际机械尺寸、引脚、坐标和安全性由用户负责确认。

## Klipper

[Klipper](https://github.com/Klipper3d/klipper) 是底层固件/主机软件项目，归 Klipper 开源社区维护。这里的 `klipper/extras/*.py` 是按 Klipper extras 接口加载的插件代码，依赖 Klipper 提供的 G-code、toolhead、buttons、save_variables、webhooks 和状态对象。Klipper 的许可证与贡献规则以其仓库为准。

## Moonraker

[Moonraker](https://github.com/Arksine/moonraker) 是 Klipper 的 API/服务层，归 Moonraker 项目维护。仓库的 [`moonraker/components/multitool_lane_data.py`](https://github.com/null01024/klipper-toolchange-stats/blob/main/moonraker/components/multitool_lane_data.py) 是加载到 Moonraker 的 component，注册 `multitool_lane_data_update`，查询可用的 Spoolman 数据，并写入 `lane_data` namespace。它不是 Moonraker 官方内置组件，使用时应按本仓库和 Moonraker 的兼容要求部署。

## tools_calibrate

[`tools_calibrate`](https://github.com/viesturz/klipper-toolchanger) 来自 `viesturz/klipper-toolchanger` 项目，仓库 README/安装脚本将其标注为 GPLv3。它提供 `TOOL_LOCATE_SENSOR` 和 `TOOL_CALIBRATE_TOOL_OFFSET` 等接触式对刀命令。此项目的 `calibration.cfg` 只负责调用这些命令并将 `last_result` 保存为 `tN_offset_x/y/z`；测量算法、传感器配置和上游许可证属于 `tools_calibrate`。

## tool_eddy_calibration

[`tool_eddy_calibration`](https://github.com/chengxg/tool_eddy_calibration) 来自 `chengxg/tool_eddy_calibration` 项目。安装脚本在选择 eddy 对刀方案时下载其 `tool_eddy_calibration.py`，Touch Z 在 `UPDATE_EDDY=1` 时向外部命令 `SET_TOOL_Z TOOL=<n> Z=<绝对触发坐标>` 传递结果。该外部命令、涡流传感器校准和其许可证不由本项目重新实现或重新授权。

## Mainsail

仓库包含供本项目使用的已编译 Mainsail 产物，安装脚本可将 `mainsail/` 目录部署到用户的 `~/mainsail`。Mainsail 本身的项目归属、许可证和运行方式以其官方项目为准；本仓库只维护随仓库发布的产物和与多工具状态展示相关的配置，不把 Mainsail 的上游源码版权归入本项目。

## 外部链接与文档边界

- [安装与文件布局](https://github.com/null01024/klipper-toolchange-stats/wiki/Installation)：说明本仓库脚本如何部署插件、Moonraker component 和 Mainsail 产物。
- [外部校准集成](https://github.com/null01024/klipper-toolchange-stats/wiki/External-Calibration-Options)：说明本项目与 `tools_calibrate`/`tool_eddy_calibration` 的调用边界。
- [前端与集成故障排查](https://github.com/null01024/klipper-toolchange-stats/wiki/Troubleshooting-Frontend-and-Integrations)：只覆盖内置 Mainsail、Spoolman、Moonraker 和 Orca lane data 的集成问题。

使用或再分发外部组件时，请同时遵守相应上游项目的许可证、商标和归属要求。
