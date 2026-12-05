---
case: case01
title: 初始 LLCR 中的一个异常读数
chapters: [ch01, ch09, ch12, ch23]
---

# 案例 01：初始 LLCR 中的一个异常读数（An Outlier in Initial LLCR）

> 跨章节案例：后续学到对应章节时会继续扩展。

## 背景（Background）
- 新产品 qualification，测试序列（test sequence）的第一步：初始 LLCR（low level contact resistance）
- 样品：3 个连接器（S1、S2、S3），每个测 10 个位置（position），共 30 个读数
- 假设的规格（specification）：初始 LLCR ≤ 15 mΩ
- 数据：[data/ch01-llcr-initial.csv](../data/ch01-llcr-initial.csv)

## 第 1 章能做什么：发现问题（Detect）
| 发现 | 依据 |
|---|---|
| S2 第 7 位 = 19.6 mΩ，超出规格 | 逐个与规格比较 |
| 统计上属于异常值 | 远超 Q3 + 1.5×IQR ≈ 13.0 mΩ |
| 一个点让整体标准差从 0.35 变成 1.42 | 描述统计对比 |
| 其余 29 个读数非常一致（11.4–12.8 mΩ） | 说明问题集中在单个位置，而不是整体工艺 |

详细计算见 [第 1 章 §7](../chapters/ch01-data-and-descriptive-statistics.md)。

## 工程调查思路（Engineering investigation）
统计只告诉你“这个点不寻常”，接下来要靠工程手段找原因：

1. **排除测量问题（measurement）**
   - 原位复测（re-measure）2–3 次：读数是否稳定在 19.6 附近？
   - 检查探针（probe）位置、夹具、四线法（4-wire / Kelvin）接线
   - → 测量系统本身的可信度怎么量化？见第 12 章 MSA / Gage R&R
2. **排除记录问题（data entry）**
   - 对照原始仪器记录，确认不是 1.96 或 12.6 录错
3. **检查样品（sample）**
   - 显微镜检查 S2-7 接触区：污染物（contamination）、镀层缺失、刮伤、异物
   - 检查端子是否变形，导致正向力（normal force）不足
   - 必要时做 SEM/EDS 分析接触面成分
4. **评估影响范围（scope）**
   - 是单个触点的偶发问题，还是某个模穴（cavity）/ 某个工位的系统性问题？
   - → 需要更多数据和分组比较，见第 10 章 ANOVA、第 23 章失效分析

## 报告怎么写（Reporting）
❌ “30 个触点 LLCR 平均 12.33 mΩ，满足要求。”

✅ “30 个读数中 29 个在 11.4–12.8 mΩ 之间（中位数 12.1 mΩ）；S2 第 7 位为 19.6 mΩ，
超出 15 mΩ 规格，复测结果 ___，根因调查中（见 FA 报告 ___）。”

## 后续扩展（To be continued）
- [ ] 第 9 章：环境测试后 ΔR 的配对比较
- [ ] 第 12 章：微欧计的 Gage R&R，判断 19.6 有没有可能是测量误差
- [ ] 第 23 章：如果复现，按 FA 流程做根因分析
