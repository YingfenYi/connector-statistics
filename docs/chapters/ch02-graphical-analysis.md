---
chapter: ch02
title: 数据可视化（Graphical Analysis）
status: draft
---

# 第 2 章：数据可视化（Graphical Analysis）

← [第 1 章](ch01-data-and-descriptive-statistics.md) · [路线图](../00-roadmap.md) · [术语表](../glossary.md) · 下一章：[第 3 章 概率基础](ch03-probability-basics.md) →

## 学习目标（Learning objectives）
1. 知道**先画图、再算数**的原因：平均值和标准差会藏住重要信息。
2. 会根据问题选图：看分布用直方图，比较组别用箱线图或个体值图，看关系用散点图，看时间变化用趋势图。
3. 会读直方图的常见形状：对称、偏态、双峰、截断，并知道每种形状在工厂里通常意味着什么。
4. 能在 Excel 和 Minitab 中画出这些图。

## 本章术语（Key terms）
| 中文 | English |
|---|---|
| 直方图 / 组距 | histogram / bin width |
| 分布形状 | distribution shape |
| 对称 / 偏态 | symmetric / skewed |
| 双峰 | bimodal |
| 截断 | truncated |
| 分层 | stratification |
| 箱线图 | boxplot |
| 个体值图 | individual value plot |
| 散点图 | scatterplot |
| 相关 / 相关系数 | correlation / correlation coefficient (r) |
| 趋势图 / 时间序列图 | run chart / time series plot |
| 柏拉图 | Pareto chart |

---

## 1. 为什么先画图？

第 1 章学了用平均值和标准差概括数据。但**两组数据的平均值、标准差可以完全一样，形状却完全不同**：
一组是正常的钟形，一组是两个产线混在一起的双峰，一组前 20 天正常、后 10 天一路下滑。

这些都是生产和测试中最重要的信号，**只看数字是看不出来的**。

**原则：拿到数据，先画图；看完图，再决定算什么。**

## 2. 选图：按你想回答的问题

| 你想知道 | 用什么图 | 本章 |
|---|---|---|
| 数据怎么分布？中心在哪、散得多开、有没有怪形状？ | 直方图（histogram） | §3 |
| 几组之间有没有差别？ | 箱线图（boxplot）；样本少时用个体值图（individual value plot） | §4 |
| 两个变量之间有没有关系？ | 散点图（scatterplot） | §5 |
| 随时间有没有变化？ | 趋势图 / 时间序列图（run chart / time series plot） | §6 |
| 哪几类问题最多？ | 柏拉图（Pareto chart） | §7 |

## 3. 直方图（Histogram）

### 3.1 怎么画
把数据的范围切成等宽的小区间，叫组（bin）；数每个区间里有多少个值，画成柱子。柱子之间不留空隙，因为数据是连续的。

- **组距（bin width）**会影响观感：太宽会把细节抹平，太窄会显得杂乱。
- 粗略的经验：组数 ≈ √n。n = 60 时约 8 组，n = 100 时约 10 组。
- Excel 和 Minitab 会自动选组距，觉得不合适可以手动调整。

### 3.2 案例：插合力为什么有“两个峰”？
数据：[ch02-mating-force-cavity.csv](../data/ch02-mating-force-cavity.csv)
（60 个塑胶壳体组装后的插合力，壳体来自同一副模具的 2 个模穴 cavity）

![全部 60 个零件的插合力直方图](../images/ch02-hist-all.png)

全部 60 个：平均 31.9 N，标准差 1.81 N。只看这两个数字，会以为是一个正常分布。
但直方图上有**两个峰**：一个在 29–30 N，一个在 32–34 N。

**双峰（bimodal）几乎总是意味着：数据是两个不同来源混在一起的。**
最可能的来源是模穴、产线、班次、材料批次或测试设备。按模穴分开画：

![按模穴分开的直方图](../images/ch02-hist-by-cavity.png)

| | n | 平均 | 标准差 |
|---|---|---|---|
| 模穴 1 | 24 | 29.99 N | 1.01 N |
| 模穴 2 | 36 | 33.21 N | 0.78 N |

两个模穴差了 3.2 N。每个模穴自身的标准差（约 0.8–1.0 N）比合在一起的 1.81 N 小得多。
**所谓的“波动大”，主要是模穴之间的差异造成的。** 应该去查模穴 2 的尺寸，而不是笼统地“改善工艺稳定性”。

这种按来源拆开看的方法叫**分层（stratification）**，是失效分析和问题排查中最有用的工具之一。

### 3.3 常见形状和含义
| 形状 | 样子 | 工厂里常见的原因 |
|---|---|---|
| 对称钟形（symmetric, bell-shaped） | 中间高，两边对称下降 | 稳定的过程，受很多小因素共同影响（第 4 章正态分布） |
| 右偏（right-skewed） | 左边陡、右边拖长尾巴 | 有下限而无上限的量：LLCR、ΔR、毛刺高度、寿命数据（第 5 章） |
| 双峰（bimodal） | 两个峰 | 两种来源混合：模穴、产线、班次、供应商 |
| 截断（truncated） | 一侧或两侧像被刀切过 | **数据经过了筛选**，比如全检剔除了超规格品 |
| 孤立点（outlier） | 主体之外有零星的柱子 | 异常品、测量或记录错误（第 1 章 §6） |

**截断形状的例子：** 供应商给的“出货检验数据”非常漂亮，全部在规格内，但直方图两边像被刀切过一样。

![截断的直方图](../images/ch02-hist-truncated.png)

左边是过程真正的产出，右边是 100% 全检挑掉超规格品后剩下的部分。
**说明过程本身的能力不够，靠全检把关。** 全检一旦漏检，不良品就会流出。看到截断形状，就要追问供应商的过程能力（第 14 章）。

## 4. 箱线图与个体值图：比较组别

### 4.1 箱线图（boxplot）
第 1 章 §6 讲过箱线图的结构。它最大的用处是**把几组并排放在一起比较**：

![按模穴的箱线图](../images/ch02-boxplot-cavity.png)

一眼就能看出：两个模穴的中位数差了 3 N 多，两个箱子完全不重叠。

### 4.2 个体值图（individual value plot）：样本少时用它
箱线图要用四分位数，每组至少要十几个点才有意义。
**每组只有几个点时（比如认证测试 n = 2–5），把每个点都画出来**，这就是个体值图。
它不会隐藏任何信息，小样本时最诚实。

实际应用见 [案例 02 §3](../cases/case02-material-comparability-small-samples.md)。

> ⚠️ **不要用“平均值柱状图”比较组别。** 柱子只显示平均值，把波动和每个点都藏了起来。
> 如果 Y 轴不从 0 开始，还会把很小的差异放大成很大的差异。

## 5. 散点图（Scatterplot）：两个变量的关系

数据：[ch02-normalforce-llcr.csv](../data/ch02-normalforce-llcr.csv)（40 个触点的正向力和 LLCR）

![正向力 vs LLCR 散点图](../images/ch02-scatter-nf-llcr.png)

点从左上到右下排列：**正向力越低，LLCR 越高。** 这和接触物理一致：正向力决定接触面积和对表面膜层的穿透能力。

**相关系数（correlation coefficient, r）**用一个数描述“直线关系”有多强：
| r | 含义 |
|---|---|
| +1 | 完全正相关：一个变大，另一个也按直线变大 |
| 0 | 没有直线关系 |
| −1 | 完全负相关 |

本例 r = −0.87，是很强的负相关。Excel：`=CORREL(B2:B41, C2:C41)`。

**两个重要提醒：**
1. **相关 ≠ 因果（correlation ≠ causation）。** 两者可能都由第三个因素引起。
   这个例子中，正向力导致 LLCR 变化有物理依据；但如果没有机理支撑，就不能只凭散点图下因果结论。
2. **r 只衡量直线关系。** 弯曲的关系（比如先升后降）r 可能接近 0，但关系其实很强。所以一定要看图，不能只看 r。

r 和回归分析在第 11 章详细讲。

## 6. 趋势图 / 时间序列图（Run chart / Time series plot）

数据：[ch02-plating-thickness.csv](../data/ch02-plating-thickness.csv)
（30 天，每天抽测一次镀金层厚度，下限 LSL = 0.76 µm，约 30 µin）

先看直方图：

![镀层厚度直方图](../images/ch02-hist-plating.png)

30 天的平均值是 0.773 µm，在下限以上。直方图看起来有点左偏，但说不出原因。

**再按时间顺序画：**

![镀层厚度趋势图](../images/ch02-run-chart-plating.png)

真相是：前 20 天稳定在约 0.79 µm，**从第 21 天开始一路下滑**，最后 5 天已经低于下限。
可能的原因有：镀液金含量消耗、阳极问题、电流设定被改动等。

**教训：** 只要数据有时间顺序（生产日期、测试顺序、批号），就**一定要按时间画一次**。
直方图和平均值都会丢掉“时间”这个信息，而漂移（drift）、突变（shift）和周期性（cycle）只能在时间图上看到。
加上控制界限的趋势图，就是第 13 章的控制图（control chart）。

## 7. 柏拉图（Pareto chart）简介
把缺陷或失效按类别计数，从多到少排列成柱状图，再叠加一条累计百分比折线。
用来回答**先解决哪个问题收益最大**，通常少数几类问题占了大部分（所谓“80/20”）。
例如连接器外观不良：毛刺、缺料、变形、脏污、镀层色差……
第 23 章失效分析会详细讲。

---

## 8. Excel 操作（Excel 2016 及以上）

| 图 | 操作 |
|---|---|
| 直方图 | 选中数据列 → `Insert > Insert Statistic Chart > Histogram`；右键横轴 → `Format Axis` → 设置 Bin width |
| 箱线图（分组） | 选中“分组列 + 数值列”（分组列在左）→ `Insert > Insert Statistic Chart > Box and Whisker` |
| 散点图 | 选中两列 → `Insert > Scatter`；右键数据点 → `Add Trendline` → 勾选 *Display R-squared value on chart* |
| 趋势图 | 选中时间列和数值列 → `Insert > Line with Markers`；规格线可以另加一列常数，作为第二条线画出来 |
| 柏拉图 | 选中类别列和次数列 → `Insert > Insert Statistic Chart > Pareto` |
| 相关系数 | `=CORREL(范围1, 范围2)` |

分层画直方图时，最简单的办法是先用筛选（Filter）把各组数据分开，再分别作图。

## 9. Minitab 操作

| 图 | 菜单路径 |
|---|---|
| 直方图 | `Graph > Histogram > Simple` |
| 分层直方图 | `Graph > Histogram > Simple` → `Multiple Graphs...` → `By Variables` 选 `Cavity`，并选择分面板显示 |
| 箱线图（分组） | `Graph > Boxplot > One Y: With Groups` |
| 个体值图 | `Graph > Individual Value Plot > One Y: With Groups` |
| 散点图 | `Graph > Scatterplot > Simple`（或 *With Regression*，加拟合线） |
| 趋势图 | `Graph > Time Series Plot > Simple`，或 `Stat > Quality Tools > Run Chart` |
| 柏拉图 | `Stat > Quality Tools > Pareto Chart` |
| 相关系数 | `Stat > Basic Statistics > Correlation` |
| **一页汇总** | `Stat > Basic Statistics > Graphical Summary`：同时给出直方图、箱线图、描述统计和正态性检验，推荐作为拿到数据后的第一步 |

## 10. 常见误区（Common pitfalls）
1. **不画图就算统计量。** 双峰、截断、漂移，用平均值和标准差都看不出来。
2. **把不同来源的数据混在一起画。** 模穴、产线、批次要先分层看。
3. **有时间顺序的数据只画直方图。** 漂移只能在时间图上看到。
4. **小样本用箱线图或平均值柱状图。** n 很小时，把每个点都画出来。
5. **从散点图直接下因果结论。** 相关不等于因果，需要机理或实验验证（第 16 章 DOE）。
6. **Y 轴截断夸大差异。** 柱状图的 Y 轴要从 0 开始；点图和线图可以不从 0 开始，但要标清刻度。

## 11. 自测题（Self-check）

**Q1.** 某端子宽度的直方图左右两边像被切掉一样，正好落在规格上下限上。这最可能说明什么？下一步该问什么？

<details markdown="1"><summary>答案</summary>

数据经过了筛选（全检剔除），属于截断分布。说明过程本身有超规格的产出，是靠全检把关的。
下一步应该要求供应商提供**筛选前**的过程数据或过程能力（Cpk），并评估漏检的风险。
</details>

**Q2.** 一个月的 LLCR 数据，平均值和标准差都和上个月一样，能不能说过程没有变化？为什么？

<details markdown="1"><summary>答案</summary>

不能。平均值和标准差相同，分布形状和时间规律仍然可能不同，比如本月前半月偏低、后半月偏高，或者变成了双峰。
要按时间画趋势图，并按产线、班次等分层看。
</details>

**Q3.** 散点图显示镀层厚度和盐雾后的 ΔR 的相关系数 r = −0.65。能否下结论“镀层越厚，ΔR 越小”？

<details markdown="1"><summary>答案</summary>

只能说两者有中等程度的负相关。要说“镀层厚度导致 ΔR 变小”，还需要排除其他因素（比如厚镀层的批次恰好来自另一条产线，或基材不同）。
可以用机理分析（孔隙率 porosity 随镀层厚度降低）加上有控制的实验（DOE）来确认。
</details>

**Q4.** 每种材料只测了 3 个样品，你会用箱线图还是个体值图？为什么？

<details markdown="1"><summary>答案</summary>

个体值图。箱线图需要计算四分位数，3 个点的“箱子”没有意义，还会给人数据很充分的错觉。个体值图把每个点都显示出来，最诚实。
</details>

**Q5.** 第 6 节的镀层数据，30 天平均 0.773 µm，高于下限 0.76 µm。为什么不能据此判定合格？

<details markdown="1"><summary>答案</summary>

第一，规格是针对每一件产品的，不能用平均值判定（第 1 章的教训）。
第二，过程在第 21 天后持续下滑，最后几天的产品已经低于下限。平均值把前 20 天的好数据和后 10 天的坏数据混在一起，掩盖了漂移。
</details>

---

## 修订记录（Revision log）
| 日期 | 修改内容 | 来源 |
|---|---|---|
| 2026-12-08 | 初版 | 平台维护 |
