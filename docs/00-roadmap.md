# 学习路线图（Roadmap）

> 0 基础起步。前两阶段是地基，后三阶段对应你的工作场景，可以按需求调整顺序。
> 状态：`[ ]` 未开始 · `[~]` 学习中 · `[x]` 已完成（自测题通过）

## 插队案例（按工作需要优先）

| 案例 | 内容 | 相关章节 |
|---|---|---|
| [案例 02：材料可比性（小样本）](cases/case02-material-comparability-small-samples.md) | 替换材料 vs 原材料，机械 n=2、SI n=1，等价 vs 可比 | 02, 07–09, 12, 19, 22 |

## 阶段 1：数据与概率基础（Foundations）

| # | 章节 | 连接器场景 | 状态 |
|---|---|---|---|
| 01 | [数据与描述统计（Data & Descriptive Statistics）](chapters/ch01-data-and-descriptive-statistics.md) | LLCR 读数的平均值、离散程度、异常点 | [ ] |
| 02 | [数据可视化（Graphical Analysis）](chapters/ch02-graphical-analysis.md)：直方图、箱线图、散点图、趋势图 | 插拔力分布、多批次对比 | [ ] |
| 03 | [概率基础（Probability Basics）](chapters/ch03-probability-basics.md) | 多 pin 合格率、直通率、抽样能否发现不良 | [ ] |
| 04 | [正态分布（Normal Distribution）](chapters/ch04-normal-distribution.md) | 正向力超规格 ppm、端子尺寸 | [ ] |
| 05 | 其他常用分布（Binomial / Poisson / Lognormal / Weibull） | pass/fail 测试、缺陷计数、寿命数据 | [ ] |

## 阶段 2：统计推断（Statistical Inference）

| # | 章节 | 连接器场景 | 状态 |
|---|---|---|---|
| 06 | 抽样与抽样分布（Sampling & Sampling Distribution, CLT） | 为什么认证测试要抽这么多样品 | [ ] |
| 07 | 置信区间（Confidence Interval） | 用 10 个样品估计整批的插拔力 | [ ] |
| 08 | 假设检验入门（Hypothesis Testing, p-value） | “新镀层供应商是否一样好？” | [ ] |
| 09 | 常用检验：t 检验、配对 t 检验、比例检验、正态性检验 | 环境测试前后 ΔR（paired t-test） | [ ] |
| 10 | 方差分析（ANOVA） | 3 条产线 / 3 个模穴（cavity）是否有差异 | [ ] |
| 11 | 相关与回归（Correlation & Regression） | 正向力 vs. 接触电阻；几何尺寸 vs. 阻抗 | [ ] |

## 阶段 3：生产质量（Manufacturing Quality）

| # | 章节 | 连接器场景 | 状态 |
|---|---|---|---|
| 12 | 测量系统分析（MSA, Gage R&R） | 微欧计、推拉力计的数据可信吗 | [ ] |
| 13 | 统计过程控制（SPC, Control Charts） | 冲压尺寸、镀层厚度监控 | [ ] |
| 14 | 过程能力（Process Capability: Cp, Cpk, Pp, Ppk） | 客户要求 Cpk ≥ 1.33 | [ ] |
| 15 | 抽样检验（Acceptance Sampling, AQL） | 来料检验（IQC） | [ ] |
| 16 | 实验设计（Design of Experiments, DOE） | 电镀 / 注塑参数优化 | [ ] |

## 阶段 4：可靠性与测试（Reliability & Qualification Testing）

| # | 章节 | 连接器场景 | 状态 |
|---|---|---|---|
| 17 | 可靠性基础（Reliability Basics, failure rate, bathtub curve） | 产品寿命概念 | [ ] |
| 18 | Weibull 分析与删失数据（Weibull Analysis, Censored Data） | 耐久插拔（durability）失效数据 | [ ] |
| 19 | 零失效测试与样本量（Zero-failure / Success-run Testing） | “测 N 个 0 失效能证明什么可靠度？” | [ ] |
| 20 | 加速寿命试验（Accelerated Life Testing: Arrhenius, Peck） | 高温老化、湿热测试换算 | [ ] |
| 21 | 环境测试数据分析（Environmental Test Data） | 测试序列（test sequence）中的 ΔR 判定 | [ ] |
| 22 | SI 测试数据统计（Signal Integrity Data） | IL/RL/串扰随频率的波动与裕量（margin） | [ ] |

## 阶段 5：失效分析（Failure Analysis）

| # | 章节 | 连接器场景 | 状态 |
|---|---|---|---|
| 23 | 失效分析中的统计工具（Pareto, Stratification, 根因验证, FMEA 衔接） | 客诉 / 8D 报告 | [ ] |

---

## 薄弱点（Weak points）
> 由学习会话自动维护：记录反复出错或困惑的概念，后续章节会多加练习。

| 日期 | 概念 | 表现 | 相关笔记 | 已巩固？ |
|---|---|---|---|---|
| 2026-12-08 | 样本标准差除以 n−1 | 不理解为什么不除以 n | [笔记](notes/2026-12-08-ch01-n-minus-1.md) | 待确认 |

## 学习日志（Log）
| 日期 | 内容 |
|---|---|
| 2026-12-08 | 新增第 2–4 章；插队案例 02（材料可比性） |
| 2026-12-08 | ch01 §5.3 追问：为什么除以 n−1 |
| 2026-12-05 | 教程框架建立，第 1 章初版；发布为网站 |
