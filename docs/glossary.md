# 术语表（Glossary）

> 按章节分组。学习会话中遇到的新术语会自动补充到对应章节下。
> 网页右上角的搜索框可以搜中文或英文。

## 第 1 章：数据与描述统计（Data & Descriptive Statistics）

| 中文 | English | 符号/缩写 | 一句话定义 | 连接器场景 |
|---|---|---|---|---|
| 统计学 | statistics | | 用数据描述现象、并在不确定中做判断的方法 | 用 10 个样品的测试结果判断整批产品是否合格 |
| 总体 | population | N | 你真正关心的全部对象 | 这一批 50,000 个连接器的全部触点 |
| 样本 | sample | | 从总体中实际抽出来测量的那部分 | 抽出来做 LLCR 测试的 3 个连接器 × 10 个触点 |
| 样本量 | sample size | n | 样本中的个体数量 | n = 30 个读数 |
| 参数 | parameter | μ, σ | 描述**总体**的数值（通常未知） | 整批触点 LLCR 的真实平均值 μ |
| 统计量 | statistic | $\bar{x}$, s | 由**样本**算出的数值，用来估计参数 | 30 个读数的平均值 $\bar{x}$ = 12.33 mΩ |
| 描述统计 | descriptive statistics | | 对手上的数据做汇总和描述 | “这 30 个读数平均 12.33 mΩ，最大 19.6 mΩ” |
| 推断统计 | inferential statistics | | 由样本推断总体，并给出可信程度 | “整批 LLCR 平均值有 95% 把握在 x–y 之间”（第 7 章） |
| 变量 | variable | | 被测量、会变化的特性 | LLCR、插拔力、镀层厚度 |
| 计量型数据 / 连续型数据 | variable data / continuous data | | 可以取任意小数的测量值 | LLCR = 12.34 mΩ，正向力 = 1.52 N |
| 计数型数据 / 属性数据 | attribute data | | 只能分类或计数的数据 | pass/fail、外观缺陷个数 |
| 分类数据 | categorical data | | 表示类别、不能做算术的数据 | 供应商 A/B/C、模穴号（cavity）1–8 |
| 集中趋势 | central tendency | | 数据“中心”在哪里 | 典型的 LLCR 大约是多少 |
| 平均值（均值） | mean / average | $\bar{x}$（样本）, μ（总体） | 所有值相加 ÷ 个数 | Excel `AVERAGE()` |
| 中位数 | median | $\tilde{x}$ | 排序后位于正中间的值 | 不受个别异常读数影响 |
| 众数 | mode | | 出现次数最多的值 | 计量型数据中较少使用 |
| 离散程度 / 变异 | dispersion / variation | | 数据“散得多开” | 同一批触点 LLCR 是否一致 |
| 极差 | range | R | 最大值 − 最小值 | 控制图 X̄-R 图会用到（第 13 章） |
| 偏差 | deviation | $x_i - \bar{x}$ | 单个值离平均值多远 | |
| 方差 | variance | s²（样本）, σ²（总体） | 偏差平方的平均（样本除以 n−1） | 单位是 mΩ²，不直观 |
| 标准差 | standard deviation | s（样本）, σ（总体） | 方差开根号；“典型的偏离距离” | Excel `STDEV.S()` |
| 自由度 | degrees of freedom | df | 计算中可以自由变化的数据个数；样本方差的 df = n−1 | 后续 t 检验会再次出现 |
| 无偏估计 | unbiased estimate | | 反复抽样时，平均下来正好等于真值的估计 | 除以 n−1 的样本方差 s² 是 σ² 的无偏估计 |
| 四分位数 | quartile | Q1, Q2, Q3 | 把排序后的数据四等分的三个切点 | 箱线图的箱子边界 |
| 四分位距 | interquartile range | IQR | Q3 − Q1，中间 50% 数据的宽度 | 判断异常值的标尺 |
| 异常值 / 离群值 | outlier | | 明显偏离其他数据的值 | 触点污染导致的 19.6 mΩ |
| 直方图 | histogram | | 显示数据分布形状的柱状图 | 看插拔力是否“中间多、两边少” |
| 箱线图 | boxplot / box-and-whisker plot | | 用五数概括画出的图，能直接标出异常值 | 多个连接器 LLCR 并排对比 |
| 五数概括 | five-number summary | | 最小值、Q1、中位数、Q3、最大值 | Minitab 描述统计会输出 |

### 工程术语（Engineering terms，第 1 章出现）

| 中文 | English | 缩写 | 说明 |
|---|---|---|---|
| 低电平接触电阻 | low level contact resistance | LLCR | 用低电压、低电流测量的接触电阻，避免击穿氧化膜（film）而掩盖问题；常见测试方法 EIA-364-23 |
| 接触电阻变化量 | change in resistance | ΔR | 环境/机械测试后 LLCR 与初始值之差，常作为判定依据 |
| 毫欧 | milliohm | mΩ | 1 mΩ = 0.001 Ω |
| 产品规格 | product specification | PS | 规定测试项目、条件和合格标准的文件 |

## 第 2 章：数据可视化（Graphical Analysis）

| 中文 | English | 符号/缩写 | 一句话定义 | 连接器场景 |
|---|---|---|---|---|
| 组距 | bin width | | 直方图中每个柱子覆盖的数值宽度 | 组数大约取 √n |
| 分布形状 | distribution shape | | 直方图呈现的整体轮廓 | 对称、偏态、双峰、截断 |
| 对称 | symmetric | | 左右两边大致镜像 | 稳定过程的尺寸、正向力 |
| 偏态（右偏 / 左偏） | skewed (right / left) | | 一侧拖着长尾巴 | LLCR、ΔR、寿命数据常为右偏 |
| 双峰 | bimodal | | 有两个峰，通常是两种来源混合 | 两个模穴的插合力混在一起 |
| 截断 | truncated | | 一侧或两侧像被切掉 | 全检剔除超规格品后的数据 |
| 分层 | stratification | | 按来源（模穴、产线、批次）拆开分析 | 找出波动的主要来源 |
| 个体值图 | individual value plot | | 每个数据点都画出来的分组图 | 小样本（n = 2–5）对比 |
| 散点图 | scatterplot | | 两个变量的点图，看关系 | 正向力 vs LLCR |
| 相关系数 | correlation coefficient | r | −1 到 +1，衡量直线关系的强弱和方向 | Excel `CORREL()` |
| 相关不等于因果 | correlation ≠ causation | | 有相关不代表一个导致另一个 | 需要机理或 DOE 验证 |
| 趋势图 / 时间序列图 | run chart / time series plot | | 按时间顺序画的折线图 | 镀层厚度漂移 |
| 漂移 / 突变 / 周期 | drift / shift / cycle | | 时间图上的三种典型异常 | 镀液消耗、换料、班次 |
| 柏拉图 | Pareto chart | | 按次数从多到少排列的类别柱状图 + 累计线 | 外观不良分类，先改前几项 |

## 第 3 章：概率基础（Probability Basics）

| 中文 | English | 符号/缩写 | 一句话定义 | 连接器场景 |
|---|---|---|---|---|
| 概率 | probability | P(A) | 0 到 1 之间，表示事件发生的可能性 | 不良率 0.1% |
| 事件 | event | A, B | 可能发生也可能不发生的结果 | “触点不良” |
| 补集 / 对立事件 | complement | P(not A) | 不发生的概率 = 1 − 发生的概率 | 良率 = 1 − 不良率 |
| 互斥 | mutually exclusive | | 两个事件不可能同时发生 | 同一个读数不能既 pass 又 fail |
| 独立 | independent | | 一个事件发生与否不影响另一个 | 同一连接器的触点**往往不独立** |
| 乘法规则 | multiplication rule | | 独立事件同时发生：P(A)×P(B) | 40 pin 全部合格 = p⁴⁰ |
| 加法规则 | addition rule | | P(A 或 B) = P(A)+P(B)−P(A 而且 B) | 至少一个触点不良 |
| 条件概率 | conditional probability | P(A \| B) | 在 B 已发生的条件下 A 的概率 | 产线 2 的不良率 |
| 良率 / 不良率 | yield / defect rate | | 合格 / 不合格的比例 | |
| 百万分之一 | parts per million | ppm | 1 ppm = 0.0001% | 1,000 ppm = 0.1% |
| 直通率 | rolled throughput yield | RTY | 各工序一次合格率的连乘 | 冲压 × 电镀 × 注塑 × 组装 |
| 大数定律 | law of large numbers | | 样本越大，频率越接近真实概率 | |
| 三法则 | rule of three | | n 个 0 失效 → 95% 把握失效率 ≤ 约 3/n | 30 个 0 失效 → ≤ 10% |
| 聚集 | clustering | | 不良成批、成堆出现 | 同一卷料、同一槽镀液 |

## 第 4 章：正态分布（Normal Distribution）

| 中文 | English | 符号/缩写 | 一句话定义 | 连接器场景 |
|---|---|---|---|---|
| 正态分布 / 高斯分布 | normal / Gaussian distribution | N(μ, σ) | 由 μ 和 σ 决定的对称钟形分布 | 正向力、端子尺寸 |
| 概率密度函数 | probability density function | PDF | 分布曲线本身，曲线下面积 = 概率 | Excel `NORM.DIST(...,FALSE)` |
| 累积分布函数 | cumulative distribution function | CDF | 小于等于某值的概率 | Excel `NORM.DIST(...,TRUE)` |
| 标准正态分布 | standard normal distribution | N(0, 1) | μ = 0、σ = 1 的正态分布 | 查表、z 值 |
| z 值 | z-score | z | (x − μ) / σ，离平均值几个标准差 | z = −2.5 → 6,210 ppm |
| 68–95–99.7 规则 | empirical rule | | ±1σ/±2σ/±3σ 内分别约 68%/95%/99.7% | 快速估算 |
| 规格下限 / 上限 | lower / upper specification limit | LSL / USL | 规格允许的最小 / 最大值 | 正向力 ≥ 1.30 N |
| 尾部概率 | tail probability | | 超出某个值的那一小块面积 | 超规格 ppm |
| 概率图 | probability plot | | 正态数据会落成直线的图 | Minitab `Graph > Probability Plot` |
| 正态性检验 | normality test | | 检验数据是否明显偏离正态 | Anderson-Darling |
| Anderson-Darling 检验 | Anderson-Darling test | AD | Minitab 默认的正态性检验，p ≤ 0.05 表示非正态 | |
| 中心极限定理 | central limit theorem | CLT | 很多小因素叠加 / 样本平均值趋向正态 | 第 6 章 |
| 过程能力指数（预告） | process capability index | Cpk | 离最近规格限的 z ÷ 3 | 第 14 章 |

## 案例 02：材料可比性（Material Comparability）

| 中文 | English | 符号/缩写 | 一句话定义 | 连接器场景 |
|---|---|---|---|---|
| 等价 | equivalence | | 差异在事先定义的界限 ±δ 之内 | 替换材料“和原来一样” |
| 可比性 | comparability | | 按事先定义的判定标准，新旧没有影响使用的差异 | 小样本下更现实的结论 |
| 差异检验 | difference test | | H₀ = 两者一样；只能证明“不一样” | t 检验 |
| 等价性检验 | equivalence test | | H₀ = 两者差太多；可以证明“差不多” | TOST |
| 两个单侧检验 | two one-sided tests | TOST | 差值的 90% CI 完全落在 ±δ 内即判定等价 | Minitab `Stat > Equivalence Tests` |
| 等价界限 | equivalence margin | δ | 事先定义的“可接受差异”，属于工程决定 | 插合力 ±3 N |
| 非劣效 | non-inferiority | | 只证明“不会更差”的单侧版本 | ΔR 不比原材料差 |
| 原假设 | null hypothesis | H₀ | 检验中默认成立、需要数据推翻的假设 | 第 8 章 |
| 置信区间 | confidence interval | CI | 参数可能所在的范围（第 7 章） | 差值的 90% CI |
| 统计显著 / 工程显著 | statistical / practical significance | | 是否随机造成 vs 是否大到影响产品 | 小样本优先看工程显著 |
| 检验功效 | statistical power | | 差异真实存在时能检出的概率 | 样本越少功效越低 |
| 实验单元 | experimental unit | | 独立接受处理的最小单位，决定真正的 n | 连接器，而不是触点 |
| 伪重复 | pseudo-replication | | 把同一单元上的多次读数当作独立样本 | 20 个触点 ≠ 20 个样本 |
| 测量重复性 | measurement repeatability | | 同一样品重复测量的差异 | 同一 SI 样品测两次 |
| 噪声底 | noise floor | | 比这个更小的差异无法分辨 | 重复性 + 对间差异 |
| 基线 | baseline | | 用来比较的参照（原材料、原设计） | 材料 A |
| 规格裕量 | margin to specification | | 测量值离规格限还有多远 | IL 在 20 GHz 时余 0.55 dB |
| 差值曲线 | delta curve | | 新 − 基线随频率变化的曲线 | 看差异是否随频率系统性增长 |
| 介质损耗 / 损耗角正切 | dielectric loss / loss tangent | Df | 绝缘材料造成的、随频率增加的损耗 | 换绝缘材料后 IL 变化 |
