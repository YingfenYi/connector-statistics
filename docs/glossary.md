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
