# OrcaSlicer 2.4.2 配置

本页给出一套从 OrcaSlicer 打印机预设到第一个多工具测试文件的完整配置。目标是让 OrcaSlicer 负责模型、耗材和工具路径，让 klipper-toolchange-stats 单独负责机械换头、活动挤出机、共享 E 步进、工具偏移和换头统计。

> **版本基线**：页面按 OrcaSlicer 2.4.2 的简体中文界面和行为编写。其他版本的项目位置可能变化，但不要因为界面不同就复制额外的换头宏。先确认版本，再按页面末尾的生成 G-code 检查结果。

相关页面：

- [Quick Start](https://github.com/null01024/klipper-toolchange-stats/wiki/Quick-Start)
- [工具编号与挤出机映射](https://github.com/null01024/klipper-toolchange-stats/wiki/Tool-Numbering-and-Extruders)
- [工具偏移](https://github.com/null01024/klipper-toolchange-stats/wiki/Tool-Offsets)
- [打印开始与打印结束](https://github.com/null01024/klipper-toolchange-stats/wiki/Print-Start-and-Print-End)
- [OrcaSlicer lane_data 同步](https://github.com/null01024/klipper-toolchange-stats/wiki/OrcaSlicer-Lane-Data)

## 开始前的条件

先完成以下后端验证，再修改 OrcaSlicer：

1. Klipper 和 Moonraker 可以正常启动；
2. `[multitool]` 的 `tool_count` 与实际工具数一致；
3. `T0`、`T1` 直到最后一个 `Tn`，以及 `UNTOOL`，均已在低速、无打印条件下验证；
4. 每个工具的喷嘴直径、可用温度和挤出机映射已经确定；
5. 如启用 `[multitool_offsets]`，XYZ 偏移已经按[工具偏移](https://github.com/null01024/klipper-toolchange-stats/wiki/Tool-Offsets)校准；
6. 已按[打印开始与打印结束](https://github.com/null01024/klipper-toolchange-stats/wiki/Print-Start-and-Print-End)创建 `PRINT_START` 和 `PRINT_END`，或已经有参数含义相同的自定义宏。

先在 Mainsail 控制台确认：

~~~gcode
QUERY_TOOL_STATUS
T0
T1
UNTOOL
~~~

机械动作未通过时不要用切片文件继续试错。切片器不能修复停靠路径、传感器电平或工具状态错误。

## 1. 建立独立的打印机预设

在 OrcaSlicer 中复制一份已经能正常单工具打印的 Klipper 打印机预设，再编辑副本。不要直接覆盖唯一可用的预设，这样可以随时对照原来的床尺寸、运动限制和网络配置。

本页只规定多工具接口。下面这些值必须保留为你的实机数据：

- 可打印区域和原点；
- 最大高度、速度、加速度和抖动限制；
- 喷嘴直径和耗材直径；
- 起始宏中机器特有的归零、调平、床网、擦嘴和停靠动作。

打开打印机预设右侧的编辑按钮进入 `打印机设置`。如果部分项目不可见，把参数显示模式切换为 `高级`。

## 2. 设置 Klipper 和工具数量

在 `打印机设置 -> 基础信息 -> 高级` 中检查：

| 中文项目 | 设置 | 说明 |
| --- | --- | --- |
| `G-code风格` | `Klipper固件` | 让 OrcaSlicer 使用 Klipper 兼容输出 |
| `使用相对E距离` | 使用擦拭塔时启用 | OrcaSlicer 的擦拭塔要求相对 E；不使用擦拭塔时沿用已验证的机器模式 |

在 `打印机设置 -> 材料` 中检查。这里的 `材料` 是打印机设置里的多材料页面，不是主界面的耗材预设：

| 中文分组与项目 | 首次配置 | 原因 |
| --- | --- | --- |
| `设置单挤出机多材料 -> 挤出机` | 数量与 `[multitool] tool_count` 相同 | 界面字段名是 `挤出机`；数量不得大于插件工具数 |
| `设置单挤出机多材料 -> 单挤出机多材料` | 关闭 | 本插件对 OrcaSlicer 表现为多个工具/挤出机，即使多个热端共用一个物理 E 步进 |
| `设置单挤出机多材料 -> 手动更换丝材` | 关闭 | 启用后 OrcaSlicer 会跳过正常工具切换命令 |
| `高级 -> 装载耗材丝的时间` | `0` 或实测值 | 只影响时间估算，不负责机械动作 |
| `高级 -> 卸载耗材丝的时间` | `0` 或实测值 | 只影响时间估算，不负责机械动作 |
| `高级 -> 换工具头所需时间` | `0` 或统计后的平均值 | 只影响时间估算；稳定打印后可参考插件统计填写 |

若不同平台的布局折叠了分组，先进入表格指定的 `打印机设置` 页面，再用设置搜索查找表格中的精确项目名。

共享物理 E 步进仍然要在 Klipper 的 `[multitool]` 中配置 `sync_extruder_motion`。不要因为 OrcaSlicer 里显示多个挤出机，就把它改成“单挤出机多材料”；也不要在 OrcaSlicer 中加入 `ACTIVATE_EXTRUDER` 或 `SYNC_EXTRUDER_MOTION`。

## 3. 对齐 OrcaSlicer 与 Klipper 的编号

OrcaSlicer 界面中的挤出机从 1 开始显示，生成的 G-code 和插件工具编号从 0 开始：

| OrcaSlicer 界面 | 生成的命令 | Klipper 配置 |
| --- | --- | --- |
| `挤出机 1` | `T0` | `[extruder]` |
| `挤出机 2` | `T1` | `[extruder1]` |
| `挤出机 3` | `T2` | `[extruder2]` |
| `挤出机 N` | `T(N-1)` | `[extruder(N-1)]` |

逐个打开 `打印机设置 -> 挤出机` 下的每个挤出机页面，填写真实喷嘴直径、耗材直径、温度范围和已经验证的回抽参数。第一次双工具测试前，至少分别完成一次 `挤出机 1` 和 `挤出机 2` 的单工具打印。

## 4. 只让一处负责工具偏移

启用了 `[multitool_offsets]` 时，在 `打印机设置` 中逐个打开对应的 `挤出机` 页面，在基础信息区域找到 `挤出机偏移`，把 X、Y 都设为 `0`。OrcaSlicer 2.4.2 的这个项目只提供 X/Y；每个工具的 Z 差值也必须由插件的 `tN_offset_z` 负责。

不要同时在 OrcaSlicer 和 Klipper 中填写同一组 X/Y 偏移，否则坐标会被补偿两次。全局 Z 调整也不能用来代替每个工具的相对 Z 校准。

只有明确不启用 `[multitool_offsets]`，并决定完全由切片器补偿 XY 时，才在 OrcaSlicer 中填写非零 `挤出机偏移`。这种模式仍然不能从该项目获得逐工具 Z 补偿。

## 5. 分开处理擦拭塔、回抽与插件挤出补偿

OrcaSlicer 的工具切换回抽与插件的 `extrude_compensation_length` 会累加，它们不是同一个开关。首轮验证建议：

1. 按 Quick Start 保持插件 `extrude_compensation_length: 0`；
2. 在 `打印机设置 -> 挤出机 -> 回抽` 中使用已经通过单工具打印验证的保守值；
3. 如果使用擦拭塔，先只设置主开关、类型 2 和相对 E；冲刷与尖端成型保持当前预设，不要调整，并保持 `在擦拭塔上换头` 关闭；
4. 先观察换头后的缺料、拉丝和滴料，再一次只调整一套补偿；
5. 每次修改后重新检查生成 G-code 和首个换头位置。

本教程推荐使用擦拭塔改善换头后的出料，但它不是完成配置的硬性条件。无论是否启用，都不要同时增加 OrcaSlicer 回抽、耗材尖端成型、额外冲刷和插件挤出补偿，否则无法判断问题来自哪一层。

## 6. 配置打印机 G-code

进入 `打印机设置 -> 打印机G-code`。本节的占位符适用于 OrcaSlicer 2.4.2。

### 打印机起始 G-code

未启用 `[multitool_filament]` 时填写：

~~~gcode
PRINT_START BED_TEMP={bed_temperature_initial_layer_single} EXTRUDER_TEMP={first_layer_temperature[initial_tool]} INITIAL_TOOL={initial_tool}
~~~

如果你的宏不是 `PRINT_START`，只替换宏名，并让参数名与实际宏一致。不要照抄机器不支持的参数。

启用了 `[multitool_filament]`，并且开始宏实现了 `TOOLS` 参数时，双工具机器可以填写：

~~~gcode
PRINT_START BED_TEMP={bed_temperature_initial_layer_single} EXTRUDER_TEMP={first_layer_temperature[initial_tool]} INITIAL_TOOL={initial_tool} TOOLS={if is_extruder_used[0]}0,{endif}{if is_extruder_used[1]}1,{endif}
~~~

三工具及以上时，按相同格式继续增加索引，直到 `tool_count - 1`：

~~~gcode
{if is_extruder_used[2]}2,{endif}
~~~

把新增片段接在 `TOOLS=` 同一行的末尾。生成结果可能带末尾逗号，插件会忽略空项目。没有启用 `[multitool_filament]` 时不要传 `TOOLS`，否则示例宏会调用不存在的 `CHECK_PRINT_FILAMENT`。

### 耗材丝更换 G-code

`耗材丝更换G-code` **必须留空**。

OrcaSlicer 2.4.2 在该项目为空时会自动在真正的工具变化处生成 `T0`、`T1` 等命令，这正是插件需要的接口。不要在这里填写以下任何内容：

~~~gcode
T[next_extruder]
CHANGE_TOOL T=...
ACTIVATE_EXTRUDER ...
SYNC_EXTRUDER_MOTION ...
UNTOOL
~~~

OrcaSlicer 2.4.2 在模板展开后，只把行首的原生 `T` 加预期数字识别为已经完成工具选择。`CHANGE_TOOL` 不满足这个条件，因此常规路径还会追加自己的 `Tn`，形成两个换工具入口。`T[next_extruder]` 可能展开成可识别的原生 `Tn`，但它重复承担了 OrcaSlicer 留空时已有的职责，并引入不必要的模板和版本差异；本页基线仍要求完全留空。

### 打印机结束 G-code

填写：

~~~gcode
PRINT_END
~~~

如果现有结束宏已经负责关热、移动到安全位置和 `UNTOOL`，就只调用那个宏。不要在 `打印机结束G-code` 中再添加第二个 `UNTOOL`。

## 7. 理解开头出现的第二个同号 Tn

本 Wiki 的 `PRINT_START` 示例会在宏内部执行 `T{initial_tool}`，让后续调平、擦嘴或等温动作使用正确工具。OrcaSlicer 2.4.2 在常规路径下随后还会为初始挤出机生成一个原生 `Tn`。因此切片结果通常类似：

~~~gcode
PRINT_START BED_TEMP=60 EXTRUDER_TEMP=210 INITIAL_TOOL=0
T0
~~~

这是预期输出。第一个 `T0` 在 Klipper 展开 `PRINT_START` 时执行；后一个 `T0` 到达插件时，目标已是当前工具，不会再次执行释放和抓取路径，只会重新确认偏移、活动挤出机及关联状态。Type 2 擦拭塔配合单挤出机多材料的特殊画线路径可能跳过后一个初始 `Tn`；本页基线关闭单挤出机多材料，最终仍以导出的 G-code 为准。

不要为消除这两行而把 `T[next_extruder]` 写入 `耗材丝更换G-code`。真正需要排查的是同一次中途换头附近出现两个不同入口，例如 `CHANGE_TOOL T=1` 后紧跟 `T1`。

## 8. 配置耗材与模型工具

在主界面的耗材区域为每个挤出机选择对应耗材预设，并检查：

- 喷嘴和热床温度适合实际材料；
- 最大体积速度适合对应热端和送料路径；
- 颜色用于预览，不代表已经关联 Spoolman 料盘；
- 模型各零件、支撑和界面层使用了预期的挤出机；
- 首层使用的工具与预览中的初始工具一致。

第一次测试只使用两个已经独立验证的工具。先给模型不同区域分配 `挤出机 1` 和 `挤出机 2`，切片后用滑块检查工具切换层和移动路径，不要直接打印复杂支撑或大量颜色切换的模型。

## 9. 推荐从第一次多工具测试开始启用擦拭塔

擦拭塔（部分中文界面显示为“擦料塔”）可以清理喷嘴上的残料并稳定喷嘴内部压力，通常能减少换头后的滴料、缺料和表面瑕疵。本教程推荐从第一次多工具测试开始使用，但它不是插件安装、机械换头或测试打印通过的硬性条件。

推荐的首次配置是：

1. 在 `工艺 -> 材料 -> 擦拭塔` 中打开 `启用`；
2. 在 `打印机设置 -> 材料 -> 擦拭塔 -> 擦拭塔类型` 中选择 `类型 2`，它更适合多工具场景；
3. 确认 `打印机设置 -> 基础信息 -> 高级 -> 使用相对E距离` 已启用，擦拭塔不支持绝对 E 模式；
4. `冲刷进擦拭塔` 和 `启用耗材尖端成型` 保持当前预设，首轮不要调整；关闭 `单挤出机多材料` 后，冲刷选项不可用或不显示属于正常现象；
5. 保持 `打印机设置 -> 材料 -> 擦拭塔 -> 在擦拭塔上换头` 关闭，机械停靠、释放和抓取仍由插件负责。

在没有启用平滑延时摄影等特殊功能的普通打印中，只有切片实际使用两个及以上工具时才会生成擦拭塔。单工具测试中即使打开了主开关，预览里没有塔通常也属于正常现象。

第一次测试使用固定层高。如果 OrcaSlicer 提示擦拭塔与自适应层高或支撑独立层高冲突，先关闭这些冲突功能。切片后检查塔位于可打印区域内、与模型留有间距，并检查模型、擦拭塔和工具坞之间的完整移动路径。

`在擦拭塔上换头` 关闭不会停用擦拭塔。这个独立选项只决定 OrcaSlicer 是否在发送 `Tn` 前先移动到塔上，不会替代插件的换头动作；只有明确需要让 `Tn` 在塔上方发出时才启用，并重新验证从擦拭塔到工具坞的整条路径。

如果暂时不使用擦拭塔，可以关闭主开关并继续后面的测试。换头命令、工具偏移和插件状态检查方式不变。

## 10. 连接 Moonraker

OrcaSlicer 2.4.2 可以直接使用 Moonraker 主机。打开 `物理打印机` 编辑窗口并设置：

| 中文项目 | 设置 |
| --- | --- |
| `主机类型` | `Moonraker (Klipper)` |
| `主机名，IP或者URL` | 你的 Moonraker 地址，例如 `http://<moonraker-host>:7125` |
| `API秘钥/密码` | 仅在 Moonraker 授权或反向代理要求时填写 |

使用 `测试` 验证连接，再保存物理打印机。反向代理使用 HTTPS 或非默认端口时，以你已经能访问 Moonraker 的完整基础地址为准，不要机械追加第二个 `:7125`。

## 11. 可选：读取 lane_data

安装并启用仓库的 `[multitool_lane_data]` Moonraker 组件后，OrcaSlicer 可以从同一台 Moonraker 读取通道的材料、颜色和温度元数据。先在 Klipper 控制台设置料盘并同步：

~~~gcode
SET_TOOL_SPOOL_ID TOOL=0 SPOOL_ID=<T0料盘ID>
SET_TOOL_SPOOL_ID TOOL=1 SPOOL_ID=<T1料盘ID>
SYNC_ORCA_LANE_DATA
~~~

验证接口：

~~~text
http://<moonraker-host>:7125/server/database/item?namespace=lane_data
~~~

OrcaSlicer 2.4.2 读取 `lane`、`material`、`color`、`bed_temp` 和 `nozzle_temp`，并且只有 `material` 非空时才把该通道视为有耗材。当前不会根据 `spool_id` 自动寻找并选中同 ID 的自定义 OrcaSlicer 耗材预设；仅有 `spool_id` 也不足以完成 OrcaSlicer 侧识别。材料名应使用 OrcaSlicer 能识别的通用类型，例如 `PLA`、`PETG` 或 `ABS`。完整安装、API 验证和排错见 [OrcaSlicer lane_data 同步](https://github.com/null01024/klipper-toolchange-stats/wiki/OrcaSlicer-Lane-Data)。

lane_data 只提供元数据，不会改变生成的 `Tn`，也不会替代耗材传感器和打印前检查。

## 12. 导出前检查生成的 G-code

切片后先导出 G-code，不要直接发送到打印机。用文本编辑器搜索，或在安装了 ripgrep 的电脑上执行：

~~~bash
rg -n '^[[:space:]]*(PRINT_START|PRINT_END|T[0-9]+)([[:space:]]|$)' first-multitool-test.gcode
~~~

再检查不应出现的额外入口：

~~~bash
rg -n 'CHANGE_TOOL|ACTIVATE_EXTRUDER|SYNC_EXTRUDER_MOTION|UNTOOL|M600' first-multitool-test.gcode
~~~

第二条命令在本页基线配置中应没有输出。重点人工确认：

1. 开头只有一次 `PRINT_START`，三个必需参数都已经变成具体数值；
2. 初始工具之后允许出现一次相同编号的原生 `Tn`；
3. 每个真正的工具变化位置只有一个原生 `Tn`；
4. 所有工具编号都在 `0` 到 `tool_count - 1` 之间；
5. 文件结尾只有一次 `PRINT_END`；
6. 文件中没有未展开的 `{initial_tool}`、条件表达式或其他占位符；
7. 预览中的工具顺序和首层工具符合预期；如果启用了擦拭塔，多工具预览中还应生成位置合理的塔体。

如果 OrcaSlicer 报占位符错误，不要手工把变量改成一个永远固定的工具号后继续打印。先核对版本和项目位置，再回到本页的 2.4.2 模板。

## 13. 第一个多工具打印

按下面的顺序逐步增加风险：

1. 用 `挤出机 1` 完成一个小型单工具测试；
2. 用 `挤出机 2` 完成同一模型的单工具测试；
3. 切一个只发生少量 T0/T1 切换的小型对齐模型，推荐启用类型 2 擦拭塔；
4. 降低打印速度，确认停靠坞和移动路径无障碍；启用擦拭塔时还要检查塔的位置和相关路径；
5. 操作员全程留在机器旁，能够立即暂停或断电；
6. 每次换头后检查夹紧、活动喷嘴、出料、XY 接缝和 Z 高度；
7. 打印结束后执行 `QUERY_TOOL_STATUS`，确认状态与真实机械位置一致；
8. 基线稳定后，再逐项调整额外回抽、擦拭塔高级选项、Spoolman 或 lane_data。

## 完成标准

- [ ] `打印机设置 -> 材料` 中的 `挤出机` 数量等于 `[multitool] tool_count`；
- [ ] `单挤出机多材料` 和 `手动更换丝材` 已关闭；
- [ ] 使用 `[multitool_offsets]` 时，所有 OrcaSlicer `挤出机偏移` 均为 0；
- [ ] `耗材丝更换G-code` 完全为空；
- [ ] 开始和结束 G-code 分别只调用一个已验证宏；
- [ ] 生成文件使用原生 `T0`、`T1`，没有第二套换头入口；
- [ ] 两个工具分别完成单工具测试；
- [ ] 小型多工具测试完成；
- [ ] 实际机械位置、插件当前工具和切片预览一致。

擦拭塔是推荐项，不是完成本页的强制条件。如果启用了擦拭塔，还应确认塔体能够正常生成，并且塔的位置、模型间距和工具坞路径已经通过检查。

## 常见问题

### OrcaSlicer 只生成一个工具

检查 `打印机设置 -> 材料` 中的 `挤出机` 数量、模型各零件的挤出机分配和切片预览。`单挤出机多材料` 不应为了共用 E 步进而开启；共享方式由 Klipper 配置负责。

### 一次换头执行了两次机械动作

先检查 `耗材丝更换G-code` 是否真的为空，再搜索生成文件中的 `CHANGE_TOOL`、重复 `Tn` 和旧私有宏。开头由 `PRINT_START` 选择工具后出现同号 `Tn` 是已知且安全的重复确认；中途 `CHANGE_TOOL T=1` 后又出现 `T1` 才是本页要消除的双入口。

### 提示 Unknown command: Tn

确认 Klipper 已成功加载 `[multitool]`，`tool_count` 覆盖该编号，而且没有同名 `[gcode_macro Tn]` 冲突。先在控制台执行 `QUERY_TOOL_STATUS`，不要把 OrcaSlicer 改成 `ACTIVATE_EXTRUDER` 绕过错误。

### XY 或 Z 偏移正好重复了一次

检查 OrcaSlicer 的 `挤出机偏移` 和 Klipper 的 `tN_offset_*` 是否同时包含同一差值。启用 `[multitool_offsets]` 后，OrcaSlicer X/Y 应为 0；逐工具 Z 只由 Klipper 负责。

### 换头后缺料或挤出过多

先把插件 `extrude_compensation_length` 恢复为 `0`，并把冲刷和尖端成型恢复到调整前的状态，再分别检查 OrcaSlicer 回抽与擦拭塔设置。一次只调整一个项目。为比较问题来源可以临时关闭擦拭塔并重新切片，但不要把这种排错状态当成推荐的长期配置。

### API 有 lane，但 OrcaSlicer 没有自动选中自定义耗材预设

这是 2.4.2 的能力边界。它使用 lane 的通用 `material`、颜色和温度信息，不会按 `spool_id` 精确匹配你的自定义预设。先确认 `material` 是常见材料名，再手动选择并校验耗材预设。

### 擦拭塔附近发生碰撞

立即停机，先确认 `在擦拭塔上换头` 保持关闭，再分别检查擦拭塔位置、与模型的间距、切片器移动路径和插件的停靠路径。可以临时关闭擦拭塔来隔离问题，确认并修正原因后再低速测试；不要用增大 Z 偏移掩盖路径冲突。

## 版本差异

本页只把 OrcaSlicer 2.4.2 中已经存在的项目作为必需配置。网上教程提到的 `等待擦拭塔温度`、`工具切换排序` 等项目可能来自更新版本或开发版本；2.4.2 看不到这些项目时不需要寻找替代宏，也不影响本页的原生 `Tn` 接口。

升级 OrcaSlicer 后至少重新检查 `耗材丝更换G-code`、`挤出机` 数量、偏移、擦拭塔和一份生成的 G-code，再发送到打印机。

## OrcaSlicer 官方参考

- [OrcaSlicer 2.4.2 发布页](https://github.com/OrcaSlicer/OrcaSlicer/releases/tag/v2.4.2)
- [2.4.2 简体中文界面资源](https://github.com/OrcaSlicer/OrcaSlicer/blob/v2.4.2/localization/i18n/zh_CN/OrcaSlicer_zh_CN.po)
- [2.4.2 页面与分组定义](https://github.com/OrcaSlicer/OrcaSlicer/blob/v2.4.2/src/slic3r/GUI/Tab.cpp)
- [2.4.2 工具切换生成逻辑](https://github.com/OrcaSlicer/OrcaSlicer/blob/v2.4.2/src/libslic3r/GCode.cpp)
- [2.4.2 Moonraker lane_data 读取逻辑](https://github.com/OrcaSlicer/OrcaSlicer/blob/v2.4.2/src/slic3r/Utils/MoonrakerPrinterAgent.cpp)
- [内置占位符与变量](https://github.com/OrcaSlicer/OrcaSlicer/wiki/built_in_placeholders_variables)
- [多材料打印机设置](https://github.com/OrcaSlicer/OrcaSlicer/wiki/printer_multimaterial_setup)
- [打印机基础信息高级设置](https://github.com/OrcaSlicer/OrcaSlicer/wiki/printer_basic_information_advanced)
- [多材料高级设置](https://github.com/OrcaSlicer/OrcaSlicer/wiki/printer_multimaterial_advanced)
- [打印机 G-code](https://github.com/OrcaSlicer/OrcaSlicer/wiki/printer_machine_gcode)
- [挤出机基础设置](https://github.com/OrcaSlicer/OrcaSlicer/wiki/printer_extruder_basic_information)
- [多材料擦拭塔](https://github.com/OrcaSlicer/OrcaSlicer/wiki/printer_multimaterial_wipe_tower)
