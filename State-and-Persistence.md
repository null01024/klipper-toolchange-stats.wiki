# 状态与持久化

插件同时维护内存状态和 `save_variables` 磁盘状态。内存状态用于当前 G-code 流程；磁盘状态用于 Klipper 重启后的恢复。两者不一致时，应以物理工具状态为依据修复，不要直接盲目发送下一条 `Tn`。

## 必需配置

```ini
[save_variables]
filename: ~/printer_data/config/myvariables.cfg
```

路径可以按你的 Klipper 配置布局调整，但必须存在并且 Klipper 进程可写。主模块、偏移模块和 Spoolman 工具绑定都依赖这个对象。

## 保存哪些值

| 变量 | 示例 | 写入时机 | 用途 |
| --- | --- | --- | --- |
| `current_tool` | `-1`、`0`、`1` | 释放后写 `-1`，抓取成功后写新工具 | 重启恢复当前工具；`-1` 表示无热端 |
| `tool_0_spool_id` | `123` | `SET_TOOL_SPOOL_ID` | 保存 T0 的 Spoolman 料盘绑定 |
| `tool_N_spool_id` | `456` | `SET_TOOL_SPOOL_ID` | 保存对应工具的料盘绑定 |
| `tN_offset_x/y/z` | 浮点数 | 偏移/Touch Z 校准 | 工具几何偏移，详见偏移页面 |
| `base_tool` | `0` | 自适应 Z 建立基准时 | 自适应 Z 基准工具 |

偏移变量和 `base_tool` 只有启用相应模块时才有意义；本页重点是主模块的 `current_tool` 和工具料盘 ID。

## 启动恢复流程

Klipper `ready` 事件时，主模块从 `save_variables.allVariables` 读取 `current_tool`：

```mermaid
flowchart TD
    A[Klipper ready] --> B[读取 myvariables.cfg]
    B --> C{current_tool 可解析?}
    C -- 否 --> D[current_tool = -1]
    C -- 是 --> E{在 -1..tool_count-1?}
    E -- 否 --> D
    E -- 是 --> F[恢复到内存]
    F --> G[恢复各 tool_N_spool_id]
    D --> G
    G --> H[按配置同步 active extruder / 料盘 / lane data]
```

非法值、无法转换的值以及超出当前 `tool_count` 的值都会被当作 `-1`。这只是软件保护，不代表物理上真的已经卸下工具。重启后必须现场确认。

`ready` 会把工具编号和料盘恢复到内存，并按配置同步 active extruder、当前料盘和 lane data；`[multitool_offsets]` 在启动时不会调用 `apply()`。因此，即使重启后的 `current_tool` 正确，当前 G-code 的 X/Y/Z 工具偏移也可能尚未应用，不能直接开始打印。

## 换头期间的记录顺序

```mermaid
sequenceDiagram
    participant MT as multitool
    participant SV as save_variables
    participant M as 机械机构

    MT->>MT: 读取 old_tool
    MT->>M: 释放旧工具
    M-->>MT: 释放钩子 + M400 返回
    MT->>SV: SAVE_VARIABLE current_tool=-1
    MT->>M: 抓取新工具
    M-->>MT: 抓取钩子 + M400 返回
    MT->>SV: SAVE_VARIABLE current_tool=new_tool
    MT->>MT: 等温、补偿、应用偏移
```

主流程在失败时会恢复 G-code 状态和原加速度，并重新同步“插件当前记录的工具”。它不会凭传感器自动推断一个已部分完成的机械动作，也不会把失败换头写入成功统计。

## 查询和对齐

```gcode
QUERY_TOOL_STATUS
```

重点比较三件事：

1. `当前热端`：插件内存中的 `current_tool`。
2. `持久化值`：从 `myvariables.cfg` 读取的 `current_tool`。
3. 现场实际挂载：肉眼确认工具是否在机头、是否锁定。

成功运行后三者应一致。`QUERY_TOOL_STATUS` 还会列出每个工具的 Spoolman ID 和当前同步结果。

## 安全修复状态

### 物理上无工具

确认机头、坞位和运动路径安全后，可以清空记录并重启：

```gcode
SAVE_VARIABLE VARIABLE=current_tool VALUE=-1
RESTART
QUERY_TOOL_STATUS
```

这不会移动机构；它只告诉插件下次启动时不要假设有工具挂载。

### 物理上明确挂载 Tn

如果急停后确认某个工具确实已经锁定在机头，先不要运行机械换头。可以把记录改成实际工具编号，再重启：

```gcode
SAVE_VARIABLE VARIABLE=current_tool VALUE=<实际工具编号>
RESTART
QUERY_TOOL_STATUS
```

替换尖括号为 `0..tool_count-1` 的整数。重启后先验证 active extruder 和温度。若启用了 `[multitool_offsets]`，还需要在任何打印或依赖偏移的移动前发送一次与物理工具相同的 `Tn`；命中同工具早退分支时不会调用释放/抓取钩子，但会应用偏移：

```gcode
T2
```

启用了 `[multitool_filament]` 时，`Tn` 会先经过耗材解析。执行前用 `QUERY_FILAMENT_STATUS` 确认 Tn 不是明确无料，且续打组不会把请求改到另一工具；否则这条命令可能报错或真的切换到替代工具。完成后在 Mainsail 或 Klipper 状态 API 中确认 `multitool_offsets.applied_tool` 和 `applied_*`，再决定是否 `UNTOOL` 或继续打印。

### 物理状态不明确

不要写入猜测值。急停，断开可能继续动作的打印任务，现场检查夹紧、工具和坞位；必要时手动恢复机构后，再用上面两个分支对齐。

## 料盘 ID 持久化

```gcode
SET_TOOL_SPOOL_ID TOOL=0 SPOOL_ID=123
QUERY_TOOL_STATUS
```

插件立即更新内存数组并执行 `SAVE_VARIABLE VARIABLE=tool_0_spool_id VALUE=123`。`SPOOL_ID=0` 表示清除。当前工具的料盘绑定改变时，还会请求同步 Spoolman 当前料盘和 Orca lane data；没有对应 Moonraker 组件时只会产生警告。

## 配置变更注意事项

- 修改 `tool_count` 后，旧 `current_tool` 若超出新范围会在启动时被重置为 `-1`；请先确认物理状态。
- 不要在 Klipper 正在写入时手工覆盖 `myvariables.cfg`。优先使用 `SAVE_VARIABLE`，随后 `RESTART` 验证。
- 备份时同时保存 `printer.cfg`、`multitool/` 配置和 `myvariables.cfg`；只恢复其中一个可能造成机械状态与记录错位。
- 不要把 `current_tool` 当作夹紧检测。它是插件记录，不是独立安全传感器。

## 验证与预期结果

```gcode
QUERY_TOOL_STATUS
T0
M400
QUERY_TOOL_STATUS
RESTART
QUERY_TOOL_STATUS
T0
QUERY_TOOL_STATUS
UNTOOL
M400
QUERY_TOOL_STATUS
```

预期：抓取成功后内存和磁盘均为 T0；重启后仍恢复 T0，但偏移要由重启后的同工具 `T0` 重新应用；卸载成功后两者均为无热端。若重启后的值与现场不一致，立即停止并按安全修复流程处理。

## 常见错误与安全恢复

| 现象 | 原因 | 恢复 |
| --- | --- | --- |
| 每次重启都显示无热端 | 没有 `[save_variables]`、路径不可写或值非法 | 检查配置和日志，使用 `SAVE_VARIABLE` 后重启验证 |
| 持久化值是 T0，实际却没有工具 | 上次在释放/急停中断，记录未被正确修复 | 现场确认无工具后写 `current_tool=-1` 并重启 |
| 持久化值为 -1，实际挂着 T1 | 断电/异常发生在抓取记录前 | 不要直接打印；确认 T1 已锁定后写入实际编号并重启 |
| 工具数量缩减后状态失效 | 旧编号超出新 `tool_count` | 先现场对齐，再重新设置合法编号 |
| Spoolman ID 重启丢失 | 未使用 `SET_TOOL_SPOOL_ID` 或保存失败 | 用命令重新绑定并检查 `QUERY_TOOL_STATUS` |
| 恢复后 active extruder 错误 | 工具 section 映射错误或状态本身错位 | 修正 `[extruderN]` 映射，确认物理工具，再重启 |
| 重启后工具编号正确但位置偏移丢失 | 启动恢复不会自动调用偏移 `apply()` | 确认物理工具和耗材解析不会改写目标，再发一次同编号 `Tn` 并检查 `applied_*` |

相关页面：[换头完整生命周期](https://github.com/null01024/klipper-toolchange-stats/wiki/Toolchange-Lifecycle)、[基础 G-code 使用](https://github.com/null01024/klipper-toolchange-stats/wiki/Basic-G-Code-Usage)、[温度与挤出](https://github.com/null01024/klipper-toolchange-stats/wiki/Temperature-and-Extrusion)、[备份、更新与卸载](https://github.com/null01024/klipper-toolchange-stats/wiki/Backup-Update-and-Uninstall)。
