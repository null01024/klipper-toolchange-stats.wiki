# 换头统计

`[multitool_stats]` 是可选的自动计时模块。它统计每次工具头切换的总耗时，以及释放、抓取、等温三个阶段的耗时，并分别维护当前换头、本次打印、历史累计和最近 7 天的数据。

它没有手动 G-code 命令；所有计时由 `[multitool]` 主流程驱动。成功换头才会提交统计，钩子报错、夹紧检查失败或等温失败的换头不会污染次数和平均耗时。

![Mainsail 中的换头统计和工具偏移](https://raw.githubusercontent.com/wiki/null01024/klipper-toolchange-stats/images/home-stats-offsets.png)

> 图片使用演示数据。统计区域可直接查看本次打印平均耗时、次数、累计耗时和 release、pickup、heat_wait 阶段占比。

## 配置与依赖

```ini
[save_variables]
filename: ~/printer_data/config/myvariables.cfg

[multitool_stats]
persist_keys_prefix: tc_total_
boot_banner_delay_s: 5.0
```

| 配置项 | 默认值 | 说明 |
| --- | ---: | --- |
| `persist_keys_prefix` | `tc_total_` | 历史累计和每日数据写入 `save_variables` 的键前缀。改名会开始一套新的累计数据。 |
| `boot_banner_delay_s` | `5.0` | 启动后显示历史累计摘要的延迟，单位 s；设为 `0` 不显示启动摘要。 |

`[save_variables]` 是持久化所需依赖。没有它时模块仍可能在内存中计时，但历史数据不能可靠加载/保存，并会看到持久化相关警告。

## 计时范围

每次真正发生的换头由主模块按以下阶段驱动：

1. `tc_begin`：开始一次换头计时。
2. `release`：调用旧工具的 `multitool_release_tool` 钩子。
3. `pickup`：调用新工具的 `multitool_pickup_tool` 钩子。
4. `heat_wait`：等待新工具达到目标温度。
5. `tc_commit`：全流程成功，累计数据并立即写盘。

总耗时从 `tc_begin` 到 `tc_commit`；阶段耗时只记录各自的阶段区间。`tc_begin` 位于状态保存、临时加速度、Z 抬升和偏移清零之后，因此这些准备动作不计入总耗时。释放前回抽、抓取后补偿以及成功路径的状态/加速度恢复位于计时区间内，但不会拆成单独阶段；最终的工具偏移应用发生在 `tc_commit` 之后，也不计入。`UNTOOL` 只有释放动作，也会作为一次成功换头统计；没有机械变化的“目标与当前一致”早退路径不会启动新的计时。

```mermaid
flowchart LR
    A[CHANGE_TOOL/Tn] --> B[tc_begin]
    B --> C[release]
    C --> D[pickup]
    D --> E[heat_wait]
    E -->|成功| F[tc_commit]
    E -->|钩子/传感器/温度异常| G[tc_abort]
    F --> H[本次打印 + 历史累计 + 每日计数]
    G --> I[丢弃本次计时]
```

## 自动重置与报告

模块监听主模块转发的 `print_stats.state`：

- 从非打印状态进入 `printing` 时，清空“本次打印”统计和当前活动计时。
- `paused -> printing` 被视为同一份打印的恢复，不会清空本次统计。
- 从 `printing` 进入 `complete`、`cancelled`、`error` 或 `standby` 时，如果本次有成功换头，自动输出“本次打印”和“历史累计”报告。
- `paused` 不属于结束状态，暂停不会误触发报告。
- 启动时如果有历史累计且 `boot_banner_delay_s > 0`，延迟后输出一次历史次数、总耗时和平均耗时摘要。

报告示例结构：

```text
=== 换热端统计 (本次打印) ===
换热端次数: 2
总耗时:   12.345 秒
平均耗时: 6.173 秒
阶段 release  : 累计=...s 平均=...s
阶段 pickup   : 累计=...s 平均=...s
阶段 heat_wait: 累计=...s 平均=...s
```

如果一次打印没有成功换头，不会因为结束状态而输出有意义的空报告。

## 持久化字段

默认 `persist_keys_prefix: tc_total_` 时，历史数据使用这些键：

```text
tc_total_count
tc_total_elapsed
tc_total_release
tc_total_pickup
tc_total_heat_wait
tc_total_daily
```

其中 `tc_total_daily` 保存最近 7 天的日期和换头次数。每次成功提交增加当天计数，并清理窗口外的日期；它只统计次数，不保存每天的耗时分解。修改前缀后，旧键不会自动迁移或删除，新的前缀从零开始。

## 在 Mainsail 中查看

“换头系统”面板中的统计区域是日常查看入口：换头进行时会显示当前阶段和已用时间；完成后，本次打印和历史累计卡片会自动更新。统计区域可以折叠，但不会提供手工计时按钮。

当前前端**不显示最近 7 天的 `tc_daily` 明细**。需要核对每日数据、持久化写入或失败换头时，再使用控制台报告、状态 API 或 `myvariables.cfg`。模块也不注册 `QUERY_TOOLCHANGE_STATS` 等独立查询命令。

高级查看方式：

- 观察换头成功时的控制台报告和打印结束时的自动报告。
- 通过 [Mainsail](https://github.com/null01024/klipper-toolchange-stats/wiki/Mainsail-Frontend) 状态页面或 Klipper 状态 API 读取 `multitool_stats`。
- 查看 `myvariables.cfg` 中的持久化键，确认历史累计是否写入。

状态结构如下：

```text
multitool_stats:
  tc_current:
    active:       是否正在计时
    elapsed:      当前换头已用秒数
    stages:
      release:    当前/已完成释放阶段秒数
      pickup:     当前/已完成抓取阶段秒数
      heat_wait:  当前/已完成等温阶段秒数
    active_stage: release | pickup | heat_wait | null
  tc_print:
    count:        本次打印成功换头次数
    elapsed:      本次打印总耗时
    stages:       本次打印三个阶段累计耗时
  tc_total:
    count:        历史成功换头次数
    elapsed:      历史总耗时
    stages:       历史三个阶段累计耗时
  tc_daily:
    - date: YYYY-MM-DD
      count: 当天成功换头次数
```

正在进行的 `tc_current` 是动态值；一次换头失败后会被清空。历史累计在每次成功提交时立即调用 `SAVE_VARIABLE` 写入，代价是写盘频率随成功换头次数增加。

## 验证步骤

1. 备份 `myvariables.cfg`，确认 `[save_variables]` 与 `[multitool_stats]` 都已加载。
2. 重启 Klipper，若已有历史数据，等待 `boot_banner_delay_s`，确认出现历史摘要。
3. 在安全高度用工具按钮完成一次已经验证过的 T0 到 T1 切换，观察阶段动画，完成后确认次数和耗时增加。
4. 展开统计区域，确认 release、pickup、heat_wait 都有合理结果；需要核对原始对象时再使用状态 API。
5. 人为制造一个可控的钩子失败或温度等待失败时，确认这次不增加 count，并在修复后重新从安全换头测试。
6. 开始一份短打印，完成一次换头后结束打印，确认自动报告分别列出本次和历史累计。
7. 暂停后恢复，确认本次计数没有清零；开始下一份打印后，确认本次段重新开始。
8. 重启 Klipper，确认成功换头的历史 count、elapsed 和最近 7 天次数仍在。

不要用人为断电作为第一次验证方式。先确认写盘成功，再测试重启恢复。

### 预期结果

成功换头增加本次打印和历史累计次数，并写入三个阶段耗时与当天次数；失败换头不增加任何计数；结束打印时自动报告本次和历史数据，重启后历史累计仍可恢复。

## 常见错误与安全恢复

### 历史累计每次重启都归零

检查 `[save_variables]` 是否存在、`filename` 是否可写、Klipper 是否实际加载了它，以及 `persist_keys_prefix` 是否被改成了另一组键。检查 `myvariables.cfg` 中的 `tc_total_*`（或自定义前缀）后再重启；不要在打印中手工编辑文件。

### 统计有次数但阶段耗时为零

确认插件主模块和统计模块来自同一版本、`[multitool_stats]` section 没有重复覆盖，且换头流程确实经过了释放/抓取/等温。目标工具与当前工具相同时是早退路径，不会产生新的阶段计时。

### 失败换头没有计入统计

这是设计行为。`tc_abort` 会丢弃本次计时，避免把半完成换头的时间混入平均值。先保持机器空闲并恢复工具头/夹紧状态，修复钩子或温度问题后再重新测试。

### 打印暂停时出现结束报告

正常 `paused` 不会触发报告。检查自定义打印宏是否把状态直接改成结束状态，或是否同时发出了取消命令；确认后重新开始短打印验证。

### 写盘失败但换头继续完成

统计保存失败不会让已成功的换头回滚；模块会保留内存累计并提示下次成功保存时补写。检查磁盘空间、`myvariables.cfg` 权限和文件系统后重启，再观察后续成功换头是否恢复持久化。

### 更改前缀后想恢复旧数据

把 `persist_keys_prefix` 改回原值即可继续读取旧命名空间；不要同时把两套键相加，也不要删除旧键。需要迁移时先备份文件，再由操作者明确计算并写入新键。

## 相关页面

- [Quick Start](https://github.com/null01024/klipper-toolchange-stats/wiki/Quick-Start)
- [工具换头生命周期](https://github.com/null01024/klipper-toolchange-stats/wiki/Toolchange-Lifecycle)
- [状态参考](https://github.com/null01024/klipper-toolchange-stats/wiki/Status-Reference)
- [备份、更新与卸载](https://github.com/null01024/klipper-toolchange-stats/wiki/Backup-Update-and-Uninstall)
- [换头故障排查](https://github.com/null01024/klipper-toolchange-stats/wiki/Troubleshooting-Toolchange)
