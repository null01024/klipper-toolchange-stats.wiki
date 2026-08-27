# 外部校准方案

工具间的 X/Y/Z 校准不是 `klipper-toolchange-stats` 主模块自动完成的。安装脚本可以代为安装两个外部方案，但它们的代码、命令和详细使用说明分别归上游项目维护。本页只说明安装边界、数据接口和如何与本插件的偏移模块衔接。

## 方案归属

| 安装器选项 | 实际组件 | 上游归属 | 本插件负责的部分 |
| --- | --- | --- | --- |
| 肉眼对刀 | 不安装外部 Python 对刀插件 | 无 | 你自行测量并写入偏移变量 |
| 微动对刀 | `tools_calibrate.py` + `calibration.cfg` | [viesturz/klipper-toolchanger](https://github.com/viesturz/klipper-toolchanger)，详见 [tools_calibrate.md](https://github.com/viesturz/klipper-toolchanger/blob/main/tools_calibrate.md) | 安装时下载文件；偏移模块消费兼容的 `tN_offset_x/y/z` |
| 涡流对刀 | `tool_eddy_calibration.py` + `calibration-eddy.cfg` | [chengxg/tool_eddy_calibration](https://github.com/chengxg/tool_eddy_calibration) | 安装时下载文件；可通过 `SET_TOOL_Z`/保存变量接入偏移模块 |

安装器菜单中的“微动对刀”指上游 `tools_calibrate.py`，不要把它与本项目自己的 `[multitool_touch_z]` 混为同一个模块。Touch Z 是独立的接触探测器，可单独使用，也可作为外部涡流 XY 校准链路中的 Z 基准。

## 安装脚本的边界

使用配置模式运行脚本：

```bash
INSTALL_MODE=configure bash ~/klipper-toolchange-stats/install.sh
```

在交互菜单中选择对刀方案后，脚本行为是：

- 选择“无对刀”时不下载外部 Python 对刀插件，也不部署校准配置。
- 选择“微动对刀”时下载上游 `tools_calibrate.py` 到 `~/klipper/klippy/extras/`，并复制仓库中的 `calibration.cfg`；已有 `calibration.cfg` 会保留，不覆盖用户修改。
- 选择“涡流对刀”时下载上游 `tool_eddy_calibration.py` 到 `~/klipper/klippy/extras/`，并下载上游 `calibration-eddy.cfg`；已有配置同样保留。
- 插件自身的 `multitool_*.py` 会单独链接到 Klipper extras；外部对刀 Python 文件不会被当作本项目模块链接。

安装完成后必须按所选上游方案的文档修改引脚、I2C、坐标、工具数量和速度等参数。安装脚本不能知道你的机械尺寸，也不会替你验证探头是否安全。

## 与偏移模块的集成契约

本插件的 `[multitool_offsets]` 默认读取 `[save_variables]` 中的：

```text
t0_offset_x  t0_offset_y  t0_offset_z
t1_offset_x  t1_offset_y  t1_offset_z
...
```

如果你修改了 `save_prefix`，外部宏写入的变量名也必须同步修改。外部校准方案怎样计算坐标、是否使用自己的数据库或是否提供 `SET_TOOL_Z`，由上游实现决定；本插件只在换头完成后读取保存变量并应用 G-code 偏移。

使用外部方案时，确认其最终结果确实落到了本插件能读到的 `tN_offset_*` 键。仅在外部插件内部看到“校准完成”并不等于 `multitool_offsets` 已经获得数据。

## 微动方案的集成范围

仓库中的 `calibration.cfg` 是围绕上游 `tools_calibrate.py` 的示例宏包装：它声明 `[tools_calibrate]`，通过上游的 `TOOL_LOCATE_SENSOR` 和 `TOOL_CALIBRATE_TOOL_OFFSET` 完成测量，再把结果写为 `tN_offset_x/y/z`。这里的探测算法和上游命令属于 [viesturz/klipper-toolchanger](https://github.com/viesturz/klipper-toolchanger)，请以其文档为准。

本插件侧只需要确认：

- 上游校准配置与 `[multitool] tool_count` 一致。
- `CALIBRATE_TOOL`/`CALIBRATE_ALL_TOOLS` 使用的工具编号在 `T0..Tn-1` 范围内。
- 完成后 `myvariables.cfg` 中出现期望的 `tN_offset_x/y/z`。
- `[multitool_offsets] save_prefix` 与这些键名一致。

仓库的 `CALIBRATE_TOOL` 会先执行 `T<n>`，随后仍按原始 `TOOL` 编号保存测量结果。启用了 `[multitool_filament]` 时，明确无料的请求可能被续打组重定向到另一工具，造成测错工具并写错偏移。校准前必须用 `QUERY_FILAMENT_STATUS` 确认请求工具可用，观察控制台没有替代提示，并在探测前肉眼核对实际工具；不满足条件时不要运行单工具或批量校准。

不要同时定义多个同名的 `CALIBRATE_TOOL`、`_TOOL_CALIB_VARS` 或 `[tools_calibrate]` section；后加载的配置可能覆盖前者，导致结果来源不清楚。

## 涡流方案的集成范围

涡流校准由上游 `tool_eddy_calibration.py` 提供，例如它可能使用 `TOOL_EDDY_CALIBRATE`、`SET_TOOL_Z` 等命令。配置中的线圈参数、I2C 参数、扫描高度和 XY 计算不属于本插件功能，请遵循 [chengxg/tool_eddy_calibration](https://github.com/chengxg/tool_eddy_calibration) 的说明。

本项目可以提供接触式 Z 基准给这条链路：

```gcode
TOUCH_Z_CALIBRATE_TOOL TOOL=1 CHANGE_TOOL=0 SAVE=0 UPDATE_EDDY=1
```

`UPDATE_EDDY=1` 会调用外部的 `SET_TOOL_Z TOOL=1 Z=...`。如果没有安装外部 Eddy 组件，这个参数会导致命令错误；保持 `UPDATE_EDDY=0` 时，Touch Z 只执行自己的测量/保存逻辑。一个外部配置如何把 Touch Z 结果串到 XY 扫描，由该配置和上游项目负责，不是 `multitool_touch_z` 自动完成的。

## 选择路线

```mermaid
flowchart TD
    A[需要工具间偏移] --> B{测量来源}
    B -->|手工| C[写入 tN_offset_x/y/z]
    B -->|插件 Touch Z| D[TOUCH_Z_CALIBRATE_TOOL]
    B -->|上游微动| E[tools_calibrate.py]
    B -->|上游涡流| F[tool_eddy_calibration.py]
    D --> G{是否给 Eddy 提供 Z?}
    G -->|否| H[保存 tN_offset_z]
    G -->|是| I[UPDATE_EDDY=1 调用外部 SET_TOOL_Z]
    C --> J[multitool_offsets 应用保存值]
    H --> J
    E --> J
    F --> J
    I --> F
```

常见组合：

- 只有普通工具头且可稳定手工测量：不安装外部插件，手工维护 `tN_offset_*`。
- 压力 Z 限位或独立接触面：使用本项目 Touch Z 测 Z，必要时再配合外部 Eddy 做 XY。
- 已经有上游微动/涡流系统：让上游配置负责全套测量，本项目只读取其结果；不要重复启用第二套同名宏。

## 验证步骤

1. 记录所选方案、上游仓库版本和配置文件备份。
2. 重启 Klipper，确认日志中外部 section 和本插件 section 都能加载。
3. 按上游文档做一次单工具测量，不要一开始批量校准全部工具。
4. 查看 `myvariables.cfg`，确认产生了正确前缀的 `tN_offset_*`；没有这些键时，偏移模块会把缺失值当作 0。
5. 执行 `QUERY_TOOL_STATUS` 和一次安全的 `Tn`，确认 `multitool_offsets` 控制台提示加载了预期数值。
6. 如果使用本项目 Touch Z，执行 `QUERY_TOUCH_Z`；如果使用 `UPDATE_EDDY=1`，同时确认上游组件的 `SET_TOOL_Z` 已被调用。
7. 在打印机空闲、喷嘴抬高的情况下切换两个工具，验证相对位置后再进行短打印。

### 预期结果

外部校准工具完成后，结果以与 `save_prefix` 一致的 `tN_offset_*` 变量可被 `multitool_offsets` 读取；本项目 Touch Z 只在启用时提供接触 Z，Eddy 的其他计算仍由上游组件完成。

## 常见错误与安全恢复

### 找不到外部命令

例如 `TOOL_LOCATE_SENSOR`、`TOOL_EDDY_CALIBRATE` 或 `SET_TOOL_Z` 不存在，说明对应上游 Python 文件/配置未安装、未被 include，或命令名称与版本不匹配。不要把命令复制到本插件宏中冒充修复；按上游仓库说明检查安装路径和版本，或关闭相应集成参数。

### 偏移模块读到零

检查上游宏写入的键名、`[save_variables]` 文件、`save_prefix` 和工具编号。先停止运动并抬高 Z，再恢复变量备份或重新校准。缺失键按零值处理，可能不会立刻报错。

### 两套校准宏互相覆盖

搜索配置中是否有重复的 `CALIBRATE_TOOL`、`CALIBRATE_ALL_TOOLS`、`_TOOL_CALIB_VARS` 或 `SET_TOOL_Z` 包装宏。保留一个明确的入口，删除/改名重复定义后 `RESTART`，再从单个工具测试。

### 把 Touch Z 当成完整 XYZ 校准

本项目 Touch Z 只负责接触式 Z 测量；它不会自动产生 X/Y 偏移。要获得 XY，需要手工测量或使用外部方案，并确认结果写入 `tN_offset_x/y`。

### 外部配置与本项目版本不兼容

外部插件的 API、配置字段和输出格式由上游维护，不能保证和所有版本兼容。保留上游链接、当前版本和日志；升级时先在空闲机器上验证单工具测量，不要直接在生产打印中更新。

## 相关页面

- [Touch Z](https://github.com/null01024/klipper-toolchange-stats/wiki/Touch-Z)
- [工具偏移](https://github.com/null01024/klipper-toolchange-stats/wiki/Tool-Offsets)
- [自适应 Z 偏移](https://github.com/null01024/klipper-toolchange-stats/wiki/Adaptive-Z-Offset)
- [安装](https://github.com/null01024/klipper-toolchange-stats/wiki/Installation)
- [备份、更新与卸载](https://github.com/null01024/klipper-toolchange-stats/wiki/Backup-Update-and-Uninstall)
- [偏移与校准故障排查](https://github.com/null01024/klipper-toolchange-stats/wiki/Troubleshooting-Offsets-and-Calibration)
