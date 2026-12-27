---
title: 中心与离散程度
---

用一个数来概括数据的中心。S22 给出了两个这样的数：均值和中位数，并指出中位数不受极端值影响，而均值会受影响。本节说明每个数最适合什么情形，再加一个介于两者之间的汇总量，对离散程度也做同样的讨论。我们把排序后的数据记为 $x_{(1)} \le x_{(2)} \le \cdots \le x_{(n)}$；第3节把它们当作随机变量来研究。

## 平均数与中位数

数据的均值是 $\bar{x} = \frac1n \sum_{i=1}^n x_i$。当 $n$ 为奇数时，中位数是中间的那个值 $x_{((n+1)/2)}$；当 $n$ 为偶数时，中位数是两个中间值的均值 $\frac12 (x_{(n/2)} + x_{(n/2+1)})$。每一个都是与它对应的距离度量下的最佳中心。

::: proposition prop:desc-mean-minimizes (均值最小化平方偏差)
对所有实数 $x_1, \ldots, x_n$ 和 $c$，
$$ \sum_{i=1}^n (x_i - c)^2 = \sum_{i=1}^n (x_i - \bar{x})^2 + n (\bar{x} - c)^2 . $$
所以，各点到 $c$ 的平方偏差之和在 $c = \bar{x}$ 处最小，而且只有在该处最小。
:::

::: proof
写出 $x_i - c = (x_i - \bar{x}) + (\bar{x} - c)$ 并展开平方。交叉项之和为 $2 (\bar{x} - c) \sum_i (x_i - \bar{x})$，且 $\sum_i (x_i - \bar{x}) = n\bar{x} - n\bar{x} = 0$。最后一项 $n (\bar{x} - c)^2$ 为正，除非 $c = \bar{x}$。
:::

::: lean prop:desc-mean-minimizes
:::

::: proposition prop:desc-median-minimizes (中位数使绝对偏差之和最小)
设 $g(c) = \sum_{i=1}^n \lvert x_i - c \rvert$。若 $n$ 为奇数，则 $g$ 只在中间那个值 $x_{((n+1)/2)}$ 处取得最小值。若 $n$ 为偶数，则 $g$ 在区间 $[x_{(n/2)}, x_{(n/2+1)}]$ 内的每一点都取得最小值，因此在中位数处也取得最小值。
:::

::: proof
每一项$\lvert x_i - c \rvert$都是$c$的连续函数：当$c < x_i$时斜率为$-1$，当$c > x_i$时斜率为$+1$。因此$g$连续且分段线性。在不是数据值的点$c$处，其斜率为$L(c) - R(c)$，其中$L(c)$是小于$c$的值的个数，$R(c) = n - L(c)$是大于$c$的值的个数。当小于$c$的值少于$\frac{n}{2}$个时，斜率为负；当多于$\frac{n}{2}$个时，斜率又变为正。当$n$为奇数时，斜率在$x_{((n+1)/2)}$处变号，因此$g$在该点之前递减，在该点之后递增。当$n$为偶数时，斜率在$x_{(n/2)}$与$x_{(n/2+1)}$之间为 0，因此$g$在该区间上为常数。它在该区间之前递减，在该区间之后递增。
:::

::: lean prop:desc-median-minimizes
:::

@fig:desc-mean-median展示了睡眠数据的两个函数。平方和是一个抛物线，其顶点位于$\bar{x} = 1.58$。绝对值之和是一条折线，其最小值出现在$[1.3, 1.3]$，即1.3这个点，因为中间两个数值相等。

::: figure fig:desc-mean-median {fig=p2-desc-mean-median width=1}
睡眠数据。（a）平方偏差之和$\sum_i (x_i - c)^2$，是一条顶点位于均值处的抛物线$1.58$。（b）绝对偏差之和$\sum_i \lvert x_i - c \rvert$，是一条在每个数据值处有拐点的折线，其最小值出现在中位数处$1.3$。
:::

## 截尾均值

平均数使用所有数值且赋予相等权重，中位数仅使用中间一个或两个数值。修剪平均数去除每端固定比例的数值，然后对剩余数值求平均。

::: definition def:desc-trimmed-mean (截尾均值)
设 $0 \le \alpha < \frac12$ 和 $g = \lfloor \alpha n \rfloor$。数据在水平 $\alpha$ 上的**修剪均值**是
$$ \bar{x}_\alpha = \frac{1}{n - 2g} \sum_{i = g + 1}^{n - g} x_{(i)} , $$
去掉最$g$个最小值和最$g$个最大值后剩余数值的平均值。
:::

::: lean def:desc-trimmed-mean
:::

对于$\alpha = 0$，修剪均值就是均值。当$\alpha$接近$\frac12$时，它只保留一个或两个中间值，因此就是中位数。水平$\alpha = 0.1$和$\alpha = 0.2$是常见的。跳水和花样滑冰的裁判在去掉最高分和最低分时使用了同样的思路。该代码对数据进行排序，并加上中间部分：

```go file=examples/P2/describe/describe.go region=trimmed
g := int(math.Floor(alpha * float64(len(s)))) // removed at each end
sum := 0.0
for _, x := range s[g : len(s)-g] {
    sum += x
}
return sum / float64(len(s)-2*g)
```

一个总结性统计量在少数极端值无法使其发生大幅变动时表现出抗干扰性。S22 是一个具有抗干扰性的统计量。衡量这种性质的一种方法是：我们必须改变多少比例的数据值，才能使该总结性统计量移动到任意远的程度。对于平均数，所需的比例是$\frac1n$：将一个值改变到$10^9$，会使平均数变化约$\frac{10^9}{n}$。对于截尾均值（截尾水平为$\alpha$），所需的比例是$\frac{g + 1}{n}$，约为$\alpha$。对于中位数，所需的比例约为$\frac12$。@fig:desc-trimmed将最大的睡眠差异从4.6变为20，并与这三个统计量的变化趋势一致。

::: figure fig:desc-trimmed {fig=p2-desc-trimmed width=1}
睡眠数据中最大值$x_{(10)}$从4.6变为20。均值沿斜率为$\frac{1}{10}$的直线变化，从1.58增至3.12。截尾均值在$\alpha = 0.1$处保持1.4，中位数保持1.3。
:::

## 样本方差

数据围绕均值的离散程度由平方偏差的平均值来衡量。对于样本，有两种版本，分别以$n$和$n - 1$为除数。

::: definition def:desc-sample-variance (样本方差)
设$X_1, \ldots, X_n$是一个样本，其中$n \ge 2$。**样本方差**是
$$ S_n^2 = \frac{1}{n - 1} \sum_{i=1}^n (X_i - \overline{X}_n)^2 , $$
其平方根$S_n$是样本标准差。相同的和除以$n$写作$\hat{\sigma}_n^2$，所以$\hat{\sigma}_n^2 = \frac{n - 1}{n} S_n^2$。
:::

::: lean def:desc-sample-variance
:::

关于数据，$s^2$和$s$是$S_n^2$和$S_n$的取值；$s$是S22的样本标准差。除数$n - 1$有其原因，下一命题将说明之。

::: proposition prop:desc-variance-identity (方差恒等式)
对所有实数 $x_1, \ldots, x_n$，
$$ \sum_{i=1}^n (x_i - \bar{x})^2 = \sum_{i=1}^n x_i^2 - n \bar{x}^2 . $$
若$X_1, \ldots, X_n$是来自方差为$\sigma^2 < \infty$的分布的独立同分布样本，则$\mathbb{E}[S_n^2] = \sigma^2$和$\mathbb{E}[\hat{\sigma}_n^2] = \frac{n - 1}{n} \sigma^2$。
:::

::: proof
第一个断言是@prop:desc-mean-minimizes与$c = 0$。对于第二个断言，设$\mu$为该分布的均值，并使用@prop:desc-mean-minimizes与$c = \mu$：
$$ \sum_{i=1}^n (X_i - \mu)^2 = \sum_{i=1}^n (X_i - \overline{X}_n)^2 + n (\overline{X}_n - \mu)^2 . $$
取期望。左边具有均值 $n \sigma^2$。由 @thm:variance-of-sum可知，均值 $\overline{X}_n$的方差为 $\frac{\sigma^2}{n}$，因此最后一项的均值为 $\sigma^2$。所以中间的和的均值为 $(n - 1) \sigma^2$，除以 $n - 1$得 $\mathbb{E}[S_n^2] = \sigma^2$。
:::

::: lean prop:desc-variance-identity
:::

## 计算方差

恒等式$\sum (x_i - \bar{x})^2 = \sum x_i^2 - n\bar{x}^2$提示了一种程序，该程序只需读取一次数据，即可将数值及其平方相加。这是许多旧计算器的计算公式：

```go file=examples/P2/describe/describe.go region=onepass
for _, x := range xs {
    s += x
    s2 += x * x
}
mean = s / n
variance = (s2 - n*mean*mean) / (n - 1)
```

在精确运算中这是正确的，但在浮点运算中可能出错。取四个数值$10^9 + 4$、$10^9 + 7$、$10^9 + 13$和$10^9 + 16$，它们的样本方差为$\frac{36 + 9 + 9 + 36}{3} = 30$。平方和接近$4 \cdot 10^{18}$，而$4 \cdot 10^{18}$附近的 float64 数的间距为 512。两个大数相减会丢失全部正确数字，程序输出$-170.67$，这是一个负的方差。

两遍法先计算$\bar{x}$，再计算$\sum (x_i - \bar{x})^2$。该方法准确，但需读取数据两次，且无法处理未存储的数据流。B. P. 韦尔福德提出一种更新方法，使均值和平方偏差之和随着数据的到来而实时更新[@welford1962]。

::: algorithm alg:desc-welford (韦尔福德方法)
输入：数值$x_1, x_2, \ldots$，每次输入一个。输出：输入$k$个值后，它们的均值$m_k$和$M_k = \sum_{i \le k} (x_i - m_k)^2$。

1. 从$k = 0$、$m_0 = 0$和$M_0 = 0$开始。
2. 对于每一个新的值 $x$，将 $k$ 加 1，并令 $d = x - m_{k-1}$。
3. 设 $m_k = m_{k-1} + \frac{d}{k}$。
4. 设 $M_k = M_{k-1} + d \, (x - m_k)$。
5. 前$k$个值的样本方差是$\frac{M_k}{k - 1}$，适用于$k \ge 2$。
:::

```go file=examples/P2/describe/describe.go region=welford
w.n++
d := x - w.mean            // the distance to the old mean
w.mean += d / float64(w.n) // the new mean
w.m2 += d * (x - w.mean)   // old distance times new distance
```

该方法从不形成大的平方数。它使用的是各点到当前均值的距离$d$，这些距离的大小与数据的离散程度相当。在$10^9$附近的四个数值上，它返回 30。该软件包的测试还生成$10^5$个服从标准正态分布、标准差为$Z$的数值$10^9 + Z$。在这些测试中，韦尔福德方法与真实方差一致到 6 位数字，而单遍公式的误差超过$10^4$倍。

## 中位数绝对离差

样本标准差使用平方，因此一个极端值可能使其变得任意大。S13的四分位距$Q_3 - Q_1$能抵抗这类异常值。另一个抗干扰的度量方法是两次使用中位数。

::: definition def:desc-mad (中位数绝对离差)
设$m$为数据$x_1, \ldots, x_n$的中位数。**中位数绝对离差**是距离$\lvert x_1 - m \rvert, \ldots, \lvert x_n - m \rvert$的中位数。我们记作$\operatorname{MAD}$。
:::

::: lean def:desc-mad
:::

对于正态数据，中位数绝对偏差（MAD）小于标准差。若$X$服从均值为$\mu$、标准差为$\sigma$的正态分布，则$\lvert X - \mu \rvert$的中位数为$\sigma \, \Phi^{-1}(\frac34) \approx 0.6745 \, \sigma$。因此，$1.4826 \cdot \operatorname{MAD}$可作为正态数据中$\sigma$的估计量，该软件包将此系数设为常数`MADNormal`。

::: example ex:desc-sleep-summaries (睡眠数据的总结)
排序后的差值为 0.0，0.8，1.0，1.2，1.3，1.3，1.4，1.8，2.4，4.6。它们的和是 15.8，所以 $\bar{x} = 1.58$，两个中间值给出中位数 $1.3$。对于在 $\alpha = 0.1$处的修剪均值，$g = 1$：我们去掉 0.0 和 4.6，得到 $\frac{11.2}{8} = 1.4$。

与1.58的平方偏差之和为13.616，所以$s^2 = \frac{13.616}{9} = 1.513$和$s = 1.230$。到中位数1.3的距离，按顺序排列为：0，0，0.1，0.1，0.3，0.5，0.5，1.1，1.3，3.3。它们的中位数是$\operatorname{MAD} = 0.4$，且$1.4826 \cdot 0.4 = 0.59$。S13的四分位数是$Q_1 = 1.0$和$Q_3 = 1.8$，因此四分位距为0.8。

两种稳健的离散度量 0.59 和$\frac{0.8}{1.349} = 0.59$彼此一致，且都约为$s = 1.23$的一半。数值 4.6 在平方和 13.616 中占了 9.1。
:::

因子$1.349$是$2 \, \Phi^{-1}(\frac34)$，即标准正态分布的四分位距。

::: pitfall pit:desc-two-mads (两个都叫 MAD 的统计量)
S13 定义了平均绝对偏差，即各点到均值的距离的平均值。本节定义了中位数绝对偏差，即各点到中位数的距离的中位数。在一些书和程序中，两者都叫 MAD。对于睡眠数据，前者是 0.81，后者是 0.4。使用时请说明你用的是哪一个。
:::

::: check chk:desc-summaries
1. 求数据 2, 3, 3, 4, 5, 6, 30 的均值、中位数和在水平$\alpha = 0.2$下的截尾均值。
2. 对同样的数据，求$s^2$和 MAD。
3. 证明：给每个数值都加上同一个数$b$，会使均值、中位数和截尾均值都移动$b$，而使$s^2$和 MAD 保持不变。
:::
