---
case: case02
title: 替换材料与原材料的可比性分析（小样本）
chapters: [ch02, ch07, ch08, ch09, ch12, ch19, ch22]
---

# 案例 02：小样本下的材料可比性分析（Material Comparability with Small Samples）

> 这是一个**插队案例**：用到的置信区间、假设检验要到第 7–9 章才会系统讲。
> 这里先讲直觉和用法，帮你把手上的分析做对。所有数据都是模拟的。

## 0. 一页结论（先看这个）

1. **“统计等价（statistically equivalent）”在小样本下几乎证明不了。** 说“可比（comparable）”更合理，
   但“可比”必须事先写清楚**判定标准**，不能看完数据再定。
2. **“没有显著差异”≠“等价”。** 样本少时，差异检验几乎总是“不显著”，这只说明数据不够，并不证明两者一样。
3. 小样本下要比的不是“p 值”，而是**差异有多大**，跟三样东西比：
   - **规格裕量**：离规格限还有多远；
   - **基线自身的波动**：测量重复性、样品间差异、原材料的历史批次波动；
   - **工程上可以接受的差异**：等价界限（equivalence margin），必须事先定好。
4. 每个连接器上测了很多触点，但**独立样本数仍然是连接器的个数（n = 2）**，不是触点数。
   把触点数当样本量，会制造假的“显著差异”（伪重复 pseudo-replication，见 §4）。
5. SI 只有 1 个样品时，看的是**差异的规律**（是否随频率系统性变化）和**物理机理**是否吻合，而不是单点数值。

---

## 1. 背景（模拟场景）

- **材料 A**：原材料（baseline，基线）；**材料 B、C**：两种候选替换材料。
- **机械 / 环境测试**：每种材料 **2 个连接器**，每个连接器测 10 个触点。
  - 插合力（mating force）：每个连接器 1 个值
  - 正向力（normal force）：每个触点 1 个值
  - LLCR：环境测试前后各测一次，得到 ΔR
- **SI 测试**：每种材料 **1 个样品**，测 4 对差分对（differential pair）的插入损耗（insertion loss, IL）
  和回波损耗（return loss, RL），频率 1–20 GHz。
  材料 A 的样品**重复测了 2 次**（Run 1 / Run 2），用来估计测量重复性。
- **假设的规格**（模拟值）：
  - 插合力 ≤ 40 N
  - 正向力 ≥ 1.20 N
  - ΔR ≤ 5 mΩ
  - IL ≥ −(0.3 + 0.07·f) dB（f 单位 GHz）
  - RL ≤ −10 dB
- **历史数据**：材料 A 过去 25 批的插合力，平均 29.2 N，批间标准差 σ ≈ 1.1 N（模拟值）。

数据文件：
- [case02-mating-force.csv](../data/case02-mating-force.csv)：插合力，每个连接器 1 行
- [case02-mech-contacts.csv](../data/case02-mech-contacts.csv)：正向力、LLCR、ΔR，每个触点 1 行
- [case02-si.csv](../data/case02-si.csv)：IL、RL，每对 × 每个频率 1 行

## 2. 关键概念：等价、可比、差异

### 2.1 两种问题，两种检验
| 你想证明的 | 方法 | 原假设（null hypothesis, H₀） |
|---|---|---|
| “两者**不一样**” | 差异检验（difference test），如 t 检验 | 两者一样 |
| “两者**差不多**” | 等价性检验（equivalence test），如 TOST | 两者差得**太多** |

关键在于：统计检验只能**推翻**原假设，不能**证明**原假设。
- 用差异检验得到“不显著”，只是“没能证明不一样”，**不是**“证明了一样”。
  这句话的英文说法很常用：*absence of evidence is not evidence of absence*。
- 想证明“差不多”，就要把“差太多”设为原假设，再用数据推翻它，这就是等价性检验。

### 2.2 等价界限（equivalence margin, δ）
“差不多”要先定义差多少以内算差不多，这个范围就是 ±δ。
- δ 是**工程决定**，不是统计算出来的。依据可以是：
  - 规格窗口的一定比例；
  - 客户能感知的差异（比如插拔手感）；
  - 原材料历史上的批间波动；
  - 对下游性能的影响（SI 裕量）。
- **必须在看数据之前定好**，并写进测试计划（test plan）。看完数据再定 δ，结论就没有说服力。

### 2.3 TOST：两个单侧检验（two one-sided tests）
等价性检验最常用的做法，可以用一句话判断：

> 算出差值（新 − 原）的 **90% 置信区间（confidence interval, CI）**。如果整个区间都落在 (−δ, +δ) 之内，就判定等价。

```
        −δ                 0                 +δ
  ───────|─────────────────┼─────────────────|───────
              [====CI====]                         ✅ 等价
                     [=========CI=========]        ❌ 不能判定等价（区间越过 +δ）
```
为什么是 90% 而不是 95%？因为两个单侧检验各取 5% 的风险，合起来对应 90% 的双侧区间。
细节在第 9 章展开。

### 2.4 统计显著 vs 工程显著
| | 统计显著（statistical significance） | 工程显著（practical significance） |
|---|---|---|
| 问的是 | 差异是不是随机波动造成的？ | 差异大到会影响产品吗？ |
| 取决于 | 样本量和波动 | 规格、裕量、功能 |

- 样本**很大**时：极小的差异也会“统计显著”，但工程上可能无所谓。
- 样本**很小**时：很大的差异也可能“不显著”，但工程上可能很严重。
- **小样本下，应该优先看差异大小和裕量，而不是 p 值。**

### 2.5 “可比（comparable）”的实用定义
与其说“统计等价”，不如在测试计划里写明，满足以下全部条件就判定为“可比”：
1. **规格符合**：所有个体值都在规格内；
2. **差异在基线波动范围内**：新材料与原材料的差异，不超过原材料自身的波动（测量重复性、样品间差异、历史批间差异）；
3. **差异小于事先定的等价界限 δ**（数据够的话用 TOST 正式检验）；
4. **机理一致**：如果有差异，方向和大小能用材料特性解释，并且不影响失效模式。

---

## 3. 先画图，再算数

小样本下，**把每个点都画出来**，比任何统计量都直观。

**推荐图形：个体值图（individual value plot）**，每个点都显示，再加上规格线和基线范围。

- **Minitab**：`Graph > Individual Value Plot > One Y: With Groups`
  - Graph variables：`NormalForce_N`（或 `DeltaR_mOhm`）
  - Categorical variables：先放 `Material`，再放 `Connector`。这样同一材料的两个连接器分开显示，一眼就能看出“连接器之间的差异”和“材料之间的差异”谁更大。
  - 规格线：图上右键 `Add > Reference Lines`，填入规格值（如 1.20）
- **Excel**：用散点图，X 轴放组别编号（A1=1, A2=2, B1=4…），Y 轴放测量值；规格线用一条水平的额外数据系列画出来。

> 箱线图（boxplot）需要足够多的点才有意义。n = 2 时不要用箱线图，也不要只画平均值柱状图，因为它会把波动藏起来。

## 4. 机械测试分析

### 4.1 插合力（每种材料 n = 2）

| 材料 | 连接器 1 | 连接器 2 | 平均 |
|---|---|---|---|
| A | 28.6 | 29.4 | 29.00 |
| B | 29.0 | 30.1 | 29.55 |
| C | 27.9 | 28.8 | 28.35 |

**第 1 层：规格。** 全部 ≤ 40 N，裕量约 10 N。✅

**第 2 层：和历史波动比。** 材料 A 历史平均 29.2 N，σ ≈ 1.1 N。
历史 ±3σ 范围是 25.9–32.5 N，B 和 C 的 4 个值全部落在范围内。✅

**第 3 层：TOST，假设事先定的 δ = ±3 N**（约为基线的 10%）。

| | B − A | C − A |
|---|---|---|
| 差值 | +0.55 | −0.65 |
| 90% CI（用样本标准差，t 分布，df = 2） | (−1.44, +2.54) | (−2.41, +1.11) |
| 90% CI（用历史 σ = 1.1） | (−1.26, +2.36) | (−2.46, +1.16) |
| 落在 ±3 N 内？ | ✅ | ✅ |

在这个例子里，n = 2 也能通过 TOST，因为 **δ（3 N）相对于波动（1.1 N）够宽**。
如果 δ 只有 ±1 N，同样的数据就无法判定等价。

**这个算法的注意点：**
- n = 2 时，样本标准差本身非常不可靠。df = 2 时，真实 σ 的 95% 范围是样本 s 的 **0.52 倍到 6.28 倍**。
  t 分布已经把这种不确定性算进去了（所以临界值 t = 2.92，比正态的 1.645 大很多），区间才会这么宽。
- 用历史 σ 的前提是：**新材料的波动和原材料一样**。这是一个假设，报告里要写明。

### 4.2 正向力（每种材料 2 个连接器 × 10 个触点）

| 材料 | 连接器平均（1 / 2） | 总平均 | 最小值 |
|---|---|---|---|
| A | 1.486 / 1.490 | 1.488 | 1.39 |
| B | 1.485 / 1.487 | 1.486 | 1.38 |
| C | 1.403 / 1.393 | 1.398 | 1.33 |

- **B vs A**：差 −0.002 N，几乎完全一样。
- **C vs A**：低了约 **0.09 N（−6%）**。两个 C 连接器的平均值都明显低于两个 A 连接器，而且连接器之间的差异（约 0.01 N）远小于材料之间的差异。
  这是一个**真实且一致的差异**。
- 规格：全部 ≥ 1.20 N ✅。但 C 的最小值 1.33 N，裕量从 A 的 0.19 N 降到 0.13 N。

> 正向力通常取决于端子材料的弹性性能（弹性模量 elastic modulus、屈服强度 yield strength）。
> 如果材料 C 的弹性更弱，正向力下降是**物理上说得通的**。这一点要在报告中解释。

### 4.3 ΔR 和伪重复陷阱（pseudo-replication）⚠️

| 材料 | 连接器平均 ΔR（1 / 2） | 总平均 | 最大值 |
|---|---|---|---|
| A | 1.53 / 1.19 | 1.36 | 1.94 |
| B | 1.21 / 0.99 | 1.10 | 1.56 |
| C | 2.13 / 2.26 | 2.20 | 3.28 |

![ΔR 个体值图：按连接器分组](../images/case02-deltar-ivp.png)

**一个常见错误：** 把每种材料的 20 个触点当成 20 个独立样本，直接做 t 检验：

| 比较 | 按触点算（n = 20，❌ 错误） | 按连接器算（n = 2，✅ 正确） |
|---|---|---|
| B vs A | p = **0.012**，“显著，B 更好！” | p = 0.33，看不出差异 |
| C vs A | p < 0.0001 | p = 0.044 |

**为什么按触点算是错的？**
- 同一个连接器上的 10 个触点，**共享**同一批材料、同一次装配、同一次环境测试，它们不是独立的。
- 材料之间的差异，需要用**连接器之间的差异**来衡量。在 A 里，A1 和 A2 两个连接器本身就差了 0.34 mΩ，B 和 A 的 0.26 mΩ 差异并没有超过这个范围。
- 能独立代表“材料”的单位叫**实验单元（experimental unit）**，这里是**连接器**，所以 n = 2，不是 20。

**那测 10 个触点有没有用？** 有用：它能更精确地测出**每个连接器自己**的平均值，也能看出位置之间的波动。
但它**不能代替**更多的连接器。要提高判断力，应该**多做连接器**，而不是多测触点。

**C 的 ΔR 结论：** 两个 C 连接器都比两个 A 连接器高，平均高约 0.8 mΩ（约 1.6 倍）。
这和 C 的正向力较低**方向一致**：正向力低，接触界面在环境应力下更容易退化。
证据链是一致的。全部 ΔR ≤ 5 mΩ ✅，但最大值 3.28 mΩ，裕量明显缩小。

## 5. SI 测试分析（每种材料 n = 1）

只有 1 个样品，**无法区分“材料差异”和“这个样品碰巧的差异”**。所以要从以下三个角度建立证据。

### 5.1 先量出“噪声底”（noise floor）
| 噪声来源 | 怎么量 | 本例（IL） |
|---|---|---|
| 测量重复性（measurement repeatability） | 同一样品测两次的差 | 4 对平均后 ≤ 0.014 dB；单对 ≤ 0.031 dB |
| 对间差异（pair-to-pair variation） | 同一样品不同差分对之间的差 | A 样品各频点 0.02–0.07 dB |

**结论：** 差异要明显超过约 0.03–0.07 dB，才值得讨论。

### 5.2 看差值曲线（delta curve）的规律
以 4 对的平均 IL 计算差值（新 − A，单位 dB）。灰色带是 A 样品自身的对间波动，虚线是 A 的重复测量差，两者合起来就是“噪声”：

![IL 差值曲线与噪声带](../images/case02-il-delta.png)

| 频率 (GHz) | B − A | C − A |
|---|---|---|
| 1 | −0.012 | −0.007 |
| 5 | +0.006 | −0.019 |
| 10 | +0.018 | −0.052 |
| 15 | +0.003 | −0.078 |
| 20 | +0.001 | −0.106 |

- **B − A**：在 0 附近来回波动（−0.015 到 +0.018 dB），没有趋势。这和噪声底同一量级，**看不出差异**。
- **C − A**：**随频率单调变差**，约每 GHz −0.005 dB，到 20 GHz 时为 −0.11 dB，超过了噪声底。
  - 单看某个频点的差异，可能是偶然；但差异**随频率系统性增长**，就很难用随机波动解释。
  - 损耗随频率线性增加，正是介质损耗（dielectric loss，与损耗角正切 Df / loss tangent 有关）变大的典型特征。
    **如果 C 换的是绝缘材料，这和机理一致**；可以用仿真（simulation）代入 C 的 Dk/Df 预测差值，看测量是否吻合。

### 5.3 规格裕量
| 材料 | 20 GHz 时 IL 裕量（4 对平均） | RL 最小裕量 |
|---|---|---|
| A | 0.65 dB | 3.0 dB |
| B | 0.65 dB | 3.7 dB |
| C | 0.55 dB | 2.1 dB |

### 5.4 RL：差异小于对间波动，下不了结论
C 的 RL 平均比 A 差 0.7–2.7 dB，但 A 样品自己的 4 对之间就差了 3.4–4.1 dB。
**差异小于对间波动**，只有 1 个样品，无法判断这是材料造成的还是样品本身的差异。
能说的只有：全部满足 −10 dB，最小裕量 2.1 dB。

## 6. 结论怎么写（中英对照）

| 材料 | 结论 |
|---|---|
| B | 所有项目与 A 可比 |
| C | 机械：正向力低约 6%，ΔR 高约 0.8 mΩ，方向一致；SI：IL 损耗随频率略增。全部符合规格，但裕量缩小 |

**材料 B 的写法：**
> *Material B is considered **comparable** to the baseline (Material A). All results meet specification.
> Observed differences in mating force, normal force, ΔR and insertion loss are within the baseline's own variation
> (measurement repeatability and connector-to-connector variation). Mating force meets the pre-defined equivalence
> margin of ±3 N (90% CI of difference: −1.4 to +2.5 N). Note: sample size is limited (n = 2 for mechanical, n = 1 for SI).*

**材料 C 的写法：**
> *Material C meets all specifications but is **not equivalent** to the baseline. Normal force is ~6% lower
> (consistent across both connectors) and ΔR after environmental exposure is ~0.8 mΩ higher, which is consistent
> with the lower normal force. Insertion loss shows a systematic, frequency-dependent increase (−0.11 dB at 20 GHz),
> exceeding measurement repeatability, consistent with higher dielectric loss. Margins to specification are reduced
> (normal force: 0.13 N; ΔR: 1.7 mΩ; IL at 20 GHz: 0.55 dB). Acceptance requires engineering risk assessment.*

**避免的写法：**
- ❌ *"Material B is statistically equivalent to A."*（n = 2 很难支撑，除非做了 TOST 且 δ 合理）
- ❌ *"No significant difference was found, therefore the materials are equivalent."*（不显著 ≠ 等价）
- ❌ *"Based on 20 contacts, p = 0.012, Material B has better ΔR."*（伪重复）

## 7. 如果还能争取资源：优先顺序
1. **调出原材料的历史数据**（以往的认证和生产测试）。这是最便宜也最有用的资源，能给出真实的“基线波动”。
2. **量测量重复性**：同一样品重新夹持或重新校准后复测 3 次。这几乎不花样品，却能给出噪声底。
3. **增加实验单元，而不是增加读数**：多做 1 个连接器或 1 块 SI 板，比多测 10 个触点或多 4 对线更有价值。
4. **事先写好判定标准**：δ、裕量要求、要看哪些项目，写进测试计划（test plan），并让客户或团队认可。
5. **SI 用仿真做参照**：材料参数差异 → 预测 IL/RL 差值 → 和实测对比，吻合就能大大增强结论。

**正式 TOST 需要多少样本？**
（每组样本量，假设真实差异为 0、α = 0.05、功效 power = 80%、σ = 1.1 N）

| 等价界限 δ | 每组需要 |
|---|---|
| ±3 N | 约 3 个 |
| ±2 N | 约 6 个 |
| ±1.5 N | 约 10 个 |
| ±1 N | 约 21 个 |

规律是：**δ 缩小一半，样本量变成 4 倍**。所以 δ 定得是否合理，直接决定了要做多少样品。

## 8. Excel / Minitab 操作

### 8.1 Excel 手算 TOST（以插合力 B vs A 为例）
| 步骤 | 公式 | 结果 |
|---|---|---|
| 差值 | `=AVERAGE(B)-AVERAGE(A)` | 0.55 |
| 合并标准差 sp | `=SQRT((VAR.S(A)+VAR.S(B))/2)` | 0.680 |
| 标准误 SE | `=sp*SQRT(1/2+1/2)` | 0.680 |
| t 临界值 | `=T.INV(0.95, 2+2-2)` | 2.920 |
| 90% CI 下限 / 上限 | `=差值 - t*SE` / `=差值 + t*SE` | −1.44 / 2.54 |
| 判定 | 下限 > −δ 且 上限 < +δ | ✅ |

（合并标准差的这个简化公式只适用于两组样本量相同的情况。）

### 8.2 Minitab
- **等价性检验**：`Stat > Equivalence Tests > 2-Sample`
  - Test sample 选新材料，Reference sample 选原材料
  - Hypothesis 选 *Lower limit < test mean − reference mean < upper limit*，填入 −3 和 3
  - 输出会直接给出 90% CI 和是否等价的判定，还会画图
  - 菜单名称请以你的 Minitab 版本为准
- **按连接器汇总**（避免伪重复）：`Stat > Basic Statistics > Store Descriptive Statistics`
  - By variables 选 `Material` 和 `Connector`，勾选 Mean，把每个连接器的平均值存成新列，再用这些平均值做比较
- **SI 曲线**：`Graph > Scatterplot > With Connect and Groups`
  - Y = `IL_dB`，X = `Freq_GHz`，Categorical variables 选 `Material` 和 `Pair`

## 9. 本案例术语（Key terms）
| 中文 | English |
|---|---|
| 等价 / 可比 | equivalence / comparability |
| 差异检验 / 等价性检验 | difference test / equivalence test |
| 两个单侧检验 | two one-sided tests (TOST) |
| 等价界限 | equivalence margin (δ) |
| 非劣效 | non-inferiority（只关心“不能更差”的单侧版本） |
| 原假设 | null hypothesis (H₀) |
| 置信区间 | confidence interval (CI) |
| 统计显著 / 工程显著 | statistical / practical significance |
| 检验功效 | statistical power |
| 实验单元 | experimental unit |
| 伪重复 | pseudo-replication |
| 测量重复性 | measurement repeatability |
| 噪声底 | noise floor |
| 基线 / 历史数据 | baseline / historical data |
| 规格裕量 | margin to specification |
| 个体值图 | individual value plot |
| 差值曲线 | delta curve |

## 10. 后续扩展
- [ ] 第 7 章：置信区间的原理，以及为什么 n = 2 时 t 值这么大
- [ ] 第 9 章：TOST 和 t 检验的完整推导，配 Minitab 输出解读
- [ ] 第 12 章：SI 夹具和 VNA 的重复性、LLCR 的 Gage R&R
- [ ] 第 19 章：用零失效测试的思路回答“测几个才够”

## 修订记录（Revision log）
| 日期 | 修改内容 | 来源 |
|---|---|---|
| 2026-12-08 | 初版 | 学习者提出的工作需求（插队案例） |
