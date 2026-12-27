---
title: 顺序统计量与分位数
---

中位数、修剪均值、四分位数和MAD都从排序后的数据出发。本节对样本本身进行排序，找出每个排序后数值的规律，并定义箱线图和分位数图所使用的样本分位数。

## 排序后的样本

::: definition def:desc-order-statistics (顺序统计量)
设$X_1, \ldots, X_n$为一个样本。对每个结果$\omega$，将数字$X_1(\omega), \ldots, X_n(\omega)$按递增顺序排列，重复值予以保留，并令$X_{(k)}(\omega)$为其中第$k$个数。随机变量$X_{(1)} \le X_{(2)} \le \cdots \le X_{(n)}$是该样本的**顺序统计量**。
:::

::: lean def:desc-order-statistics
:::

第一个是最小值，最后一个是最最大值：$X_{(1)} = \min_i X_i$和$X_{(n)} = \max_i X_i$。每个$X_{(k)}$都是一个随机变量，因为事件$\{X_{(k)} \le x\}$是“至少$k$个$X_i$都至多为$x$”，这是$\{X_i \le x\}$及其补事件的有限个交集的并。同样的描述也给出了$X_{(k)}$的分布律。

::: proposition prop:desc-order-statistic-cdf (顺序统计量的分布规律)
设$X_1, \ldots, X_n$是来自分布$F$的独立同分布样本，且$1 \le k \le n$。对任意实数$x$，
$$ \mathbb{P}(X_{(k)} \le x) = \sum_{j = k}^{n} \binom{n}{j} F(x)^j \bigl(1 - F(x)\bigr)^{n - j} . $$
特别地，最大值的分布函数是$F(x)^n$，最小值的分布函数是$1 - (1 - F(x))^n$。
:::

::: proof
固定 $x$，设 $N(x) = \sum_{i=1}^n \mathbf{1}\{X_i \le x\}$为不超过 $x$的样本值个数。指示变量相互独立，由 @def:independent-random-variables可知，每个指示变量取 1 的概率为 $F(x)$。因此 $N(x)$服从参数为 $n$ 和 $F(x)$的二项分布。第 $k$ 小的值不超过 $x$ 当且仅当至少有 $k$ 个值不超过 $x$。所以 $\mathbb{P}(X_{(k)} \le x) = \mathbb{P}(N(x) \ge k)$，即该和。对于 $k = n$，该和只有一个项，即 $F(x)^n$；对于 $k = 1$，它为 $1 - \mathbb{P}(N(x) = 0) = 1 - (1 - F(x))^n$。
:::

::: lean prop:desc-order-statistic-cdf
:::

若$F$具有密度$f$，则该和可在$x$中求导。与P1第6章的一道练习题一样，各项相消后，$X_{(k)}$的密度为
$$ f_{(k)}(x) = n \binom{n - 1}{k - 1} F(x)^{k - 1} \bigl(1 - F(x)\bigr)^{n - k} f(x) . $$
这个公式可以直接理解。其中一个$n$的值接近$x$，得到因子$n f(x)$。在其余的$n - 1$个值中，$k - 1$个低于$x$，$n - k$个高于它。对于在$(0, 1)$上的均匀分布，$F(x) = x$和$U_{(k)}$服从beta分布$\operatorname{Beta}(k, n + 1 - k)$，其均值为$\frac{k}{n + 1}$。@fig:desc-order-stats展示了这些密度在$n = 10$时的情况。

::: figure fig:desc-order-stats {fig=p2-desc-order-stats width=1}
顺序统计量$U_{(1)}, U_{(3)}, U_{(5)}, U_{(8)}$和$U_{(10)}$的密度，来自10个独立的$(0, 1)$上均匀分布的值。$U_{(k)}$的密度与$\operatorname{Beta}(k, 11 - k)$相同，其均值$\frac{k}{11}$在轴上标出。极值集中在两端。
:::

均匀情形足以推出所有连续情形。若$F$连续，则$F(X_1), \ldots, F(X_n)$相互独立，且在$(0, 1)$上服从均匀分布。这是P1逆变换定理的第2部分，即@thm:inverse-transform。映射$F$不减，因此保持顺序，且$F(X_{(k)})$与$U_{(k)}$同分布。所以平均而言，$X_{(k)}$位于使$F$等于$\frac{k}{n + 1}$的位置。第7节利用这一点，将排序后的数据与模型的分位数作图。

::: example ex:desc-median-of-five (五个数值的中位数)
设$X_1, \ldots, X_5$是来自连续分布$F$的独立同分布样本，中位数$m$满足$F(m) = \frac12$。这里$N(m)$服从二项分布，参数为$n = 5$和$p = \frac12$。当$N(m) \le 2$时，样本中位数$X_{(3)}$高于$m$，其概率为$\frac{1 + 5 + 10}{32} = \frac12$。当$N(m) = 0$或$N(m) = 5$时，真实中位数落在$[X_{(1)}, X_{(5)}]$之外，其概率为$\frac{2}{32}$。因此，无论$F$如何，$[X_{(1)}, X_{(5)}]$以概率$\frac{15}{16}$包含$m$。第8章用这种方法构造中位数的区间。
:::

## 样本分位数

$F$的$p$阶分位数，是使分布的累积概率$p$落在它或它以下的点。P1中的分位数函数选取其中最小的点，即$F^{-1}(p) = \inf\{x : F(x) \ge p\}$。把同一规则用于数据，就得到数据分位数的第一种定义。

::: definition def:desc-sample-quantile (样本分位数)
设$0 < p \le 1$。**样本分位数**的阶为$p$时，取$X_{(k)}$，其中$k = \lceil np \rceil$：它是最小的样本值，使得至少$p$比例的样本值小于或等于它。
:::

::: lean def:desc-sample-quantile
:::

统计程序采用其他约定，在顺序统计量之间插值。Rob Hyndman和Yanan Fan统计出有九种约定在使用[@hyndman1996]。常见的一种是把$x_{(k)}$放在顺序$\frac{k - 1}{n - 1}$处，再用直线连接这些点：

```go file=examples/P2/describe/describe.go region=linear
h := float64(n-1) * p // the place, counted from 0
k := int(math.Floor(h))
if k >= n-1 {
    return sorted[n-1]
}
return sorted[k] + (h-float64(k))*(sorted[k+1]-sorted[k])
```

S13 的学校规则，即各取一半的中位数，是四分位数的第三种约定。@fig:desc-quantile-conventions在一个小样本上比较了前两种方法，表格则在数值$1, 2, \ldots, 100$上比较了全部三种方法。

| | $0.25$阶 | $0.5$阶 | $0.75$阶 |
| --- | --- | --- | --- |
| $X_{(\lceil np \rceil)}$ | 25 | 50 | 75 |
| 线性 | 25.75 | 50.5 | 75.25 |
| 学校（两半法） | 25.5 | 50.5 | 75.5 |

::: figure fig:desc-quantile-conventions {fig=p2-desc-quantile-conventions width=1}
数据 1, 2, 4, 7, 11 的两个样本分位数函数。阶梯函数是$p \mapsto x_{(\lceil 5p \rceil)}$，左连续，在$\frac15$的每个倍数处有跳跃。折线连接各点$(\frac{k-1}{4}, x_{(k)})$。对于$p = \frac12$，两者都给出 4；对于$p = 0.3$，阶梯函数给出 2，折线给出 2.4。
:::

::: pitfall pit:desc-quantile-convention (两个程序，两个四分位数)
对于睡眠数据，学校规则给出$Q_1 = 1.0$和$Q_3 = 1.8$。统计包的线性规则给出1.05和1.7，而$\lceil np \rceil$给出1.0和1.8。比较两个来源的四分位数之前，请确认它们用的是同一种约定。
:::

## 箱线图

S13 的五数概括列出$x_{(1)}$、$Q_1$、中位数、$Q_3$和$x_{(n)}$。约翰·图基将其绘制为箱线图[@tukey1977]。箱子从$Q_1$延伸到$Q_3$，其中一条线标示中位数。边界分别位于$1.5 (Q_3 - Q_1)$低于$Q_1$和高于$Q_3$。须线延伸至边界内的最极端值，超出边界每个值均以点表示。

睡眠数据的箱体从1.0延伸到1.8，边界在$1.0 - 1.2 = -0.2$和$1.8 + 1.2 = 3.0$处。数值4.6在边界外，所以@fig:desc-opening的箱线图把它画成一个点。

::: check chk:desc-order
1. 设$X_1, X_2, X_3$是相互独立且同分布的，且在$(0, 1)$上均匀分布。求$\mathbb{P}(X_{(3)} \le \frac12)$和$\mathbb{P}(X_{(2)} \le \frac12)$。
2. 求数据 5, 1, 4, 2, 3 的$0.2$阶和$0.9$阶样本分位数，分别按定义和线性规则计算。
3. 求数据 2, 3, 3, 4, 5, 6, 30 的五数概括和边界。哪些值在边界之外？
:::
