---
title: 刀切法
---

在计算机能抽取成千上万个重采样的时代之前，统计学家使用一小组子样本：每次去掉一个观测值所得的$n$个样本。这就是刀切法。它只需要计算$n$次统计量，能精确消除偏差中的$\frac1n$项，并且对于光滑的统计量，它给出的标准误接近自助法。但对于中位数，它失效。

## 留一法估计

::: definition def:boot-jackknife (刀切法)
设 $\hat\theta = s(x_1, \dots, x_n)$。留一法估计 $\hat\theta_{(i)}$ 是排除 $x_i$ 外的所有 $n - 1$ 值，而 $\hat\theta_{(\cdot)} = \frac1n \sum_i \hat\theta_{(i)}$ 是它们的平均值。$\hat\theta$ 的**杰克卡夫**估计的偏差和方差为
$$ \hat b_J = (n - 1)\big( \hat\theta_{(\cdot)} - \hat\theta \big) , \qquad v_J = \frac{n - 1}{n} \sum_{i=1}^n \big( \hat\theta_{(i)} - \hat\theta_{(\cdot)} \big)^2 . $$
偏差校正后的估计是$\hat\theta_J = \hat\theta - \hat b_J = n\hat\theta - (n - 1)\hat\theta_{(\cdot)}$，$\sqrt{v_J}$是刀切标准误。
:::

::: lean def:boot-jackknife
:::

这些因子$n - 1$看起来很奇怪。留一法估计值彼此之间比独立的$\hat\theta$副本更接近，因为任意两个估计值都共享$n - 2$的值。这些因子在接下来两个结果中弥补了这一点。

::: algorithm alg:boot-jackknife (刀切法)
输入：数据$x_1, \dots, x_n$和统计量$s$。输出：留一估计、$\hat b_J$和$\sqrt{v_J}$。

1. 对于$i = 1, \dots, n$，将$\hat\theta_{(i)}$设为不含$x_i$的数据中的$s$。
2. 计算它们的平均值$\hat\theta_{(\cdot)}$和样本方差$w$。
3. 返回$\hat b_J = (n - 1)(\hat\theta_{(\cdot)} - s(x))$和$\sqrt{v_J} = \sqrt{\frac{(n-1)^2}{n} w}$。
:::

```go file=examples/P2/bootstrap/bootstrap.go region=jackknife
n := len(x)
loo = make([]float64, n)
rest := make([]float64, n-1)
for i := range x {
    copy(rest, x[:i])
    copy(rest[i:], x[i+1:])
    loo[i] = stat(rest)
}
m, v := MeanVar(loo)
nf := float64(n)
bias = (nf - 1) * (m - stat(x))
se = math.Sqrt((nf - 1) * (nf - 1) / nf * v) // (n-1)/n times the sum of squares
return loo, bias, se
```

## 偏差

Quenouille 提出了偏差的刀切估计 [@quenouille1956;@efron2016，第 10.6 节]。许多估计量的偏差可以按$\frac1n$的幂展开。刀切法消去第一项。

::: theorem thm:boot-jackknife-bias (刀切法消去 1/n 偏差)
假设对每个样本量$k$，由$k$个独立同分布值算出的统计量$\hat\theta$的期望为$E\, \hat\theta = \theta + \frac ak + \frac{b}{k^2}$，其中$a$和$b$是常数。那么对$n \ge 2$，
$$ E\, \hat\theta_J = \theta - \frac{b}{n(n-1)} . $$
特别地，当$b = 0$成立时，$\hat\theta_J$是无偏的。
:::

::: proof
每个$\hat\theta_{(i)}$是由$n - 1$个独立同分布值算出的统计量，所以$E\, \hat\theta_{(i)} = \theta + \frac{a}{n-1} + \frac{b}{(n-1)^2}$，并且$E\, \hat\theta_{(\cdot)}$有相同的值。于是
$$ E\, \hat\theta_J = n\theta + a + \frac bn - (n - 1)\theta - a - \frac{b}{n-1} = \theta + b\Big( \frac1n - \frac{1}{n-1} \Big) = \theta - \frac{b}{n(n-1)} . $$
:::

::: lean thm:boot-jackknife-bias
:::

代入的方差有$E\, \hat\sigma_n^2 = \sigma^2 - \frac{\sigma^2}{n}$，由@prop:boot-plug-in-variance可知，所以$a = -\sigma^2$且$b = 0$，它的刀切校正因此是无偏的。@exr:boot-jackknife-variance表明它恰好等于$S_n^2$。

## 方差

Tukey 发现，同样的留一值也能估计方差，于是把这种方法命名为刀切法，作为一种简便易用的工具 [@efron2016，第 10.6 节]。对于均值，它恰好给出通常的结果。

::: proposition prop:boot-jackknife-mean (均值的刀切法)
对于$\hat\theta = \bar x$，留一法偏差估计为0，而$v_J = \frac{s^2}{n}$，其中$s^2$是样本方差。
:::

::: proof
没有$x_i$时，平均值是$\hat\theta_{(i)} = \frac{n\bar x - x_i}{n - 1}$。这些数值的平均值是$\frac{n\bar x - \bar x}{n-1} = \bar x$，所以$\hat b_J = 0$。另外$\hat\theta_{(i)} - \bar x = \frac{\bar x - x_i}{n - 1}$，所以
$$ v_J = \frac{n-1}{n} \sum_{i=1}^n \frac{(x_i - \bar x)^2}{(n-1)^2} = \frac1n \cdot \frac{1}{n-1} \sum_{i=1}^n (x_i - \bar x)^2 = \frac{s^2}{n} . $$
:::

::: lean prop:boot-jackknife-mean
:::

对睡眠数据，留一均值是$\frac{15.8 - x_i}{9}$，从 1.24 到 1.76，刀切标准误是$\frac{s}{\sqrt{10}} = 0.389$。对于光滑统计量，如均值之比或相关系数，刀切法和自助法的标准误很接近。Efron 把刀切法描述为对自助法的线性近似 [@efron1979，第 1 页]。@fig:boot-jackknife给出了睡眠数据的留一均值，也给出了中位数。

::: figure fig:boot-jackknife {fig=p2-boot-jackknife width=0.68}
睡眠数据的留一法估计。上图：十个均值，围绕虚线$\bar x = 1.58$分布；其中两个值相同。下图：十个中位数，全部等于1.3。
:::

## 中位数

@fig:boot-jackknife展示了问题所在。睡眠数据的每个留一法中位数都是 1.3，所以$v_J = 0$，而自助法的标准误是 0.229。原因是普遍存在的。

::: proposition prop:boot-jackknife-median (中位数的刀切法) {lean="none: needs the law of the difference of two order statistics of a uniform sample; Mathlib does not have it"}
设$n = 2m$，设$\hat\theta$为中位数，并设$D = X_{(m+1)} - X_{(m)}$。那么$v_J = \frac{n-1}{4} D^2$。如果$X_i$在$(0, 1)$上均匀分布，那么对$0 \le d \le 1$有$P(D > d) = (1 - d)^n$，并且$n v_J$依分布收敛到$\frac{E^2}{4}$，其中$E$服从均值为 1 的指数分布。正确的值是常数$\frac14$，即$\sqrt n (\hat\theta - \frac12)$的极限分布的方差。
:::

::: proof
去掉$m$个最小值中的一个。剩下的$2m - 1$个值的中位数为$X_{(m+1)}$。去掉$m$个最大值中的一个，中位数就是$X_{(m)}$。所以一半的$\hat\theta_{(i)}$是$X_{(m)}$，另一半是$X_{(m+1)}$，它们的平均值是中点，每个到中点的距离都是$\frac D2$。因此$v_J = \frac{n-1}{n} \cdot n \cdot \frac{D^2}{4}$。

对于均匀值，配对$(X_{(m)}, X_{(m+1)})$在$0 < u < v < 1$上的密度是$c\, u^{m-1} (1 - v)^{m-1}$，其中$c = \frac{n!}{(m-1)!\,(m-1)!}$：一个值落在$u$附近，一个落在$v$附近，有$m - 1$个在$u$以下，有$m - 1$个在$v$以上。所以
$$ P(D > d) = \int_0^{1-d} c\, u^{m-1} \int_{u+d}^1 (1 - v)^{m-1} \, dv \, du = \frac cm \int_0^{1-d} u^{m-1} (1 - d - u)^m \, du . $$
令$u = (1 - d) w$。由 Beta 积分，积分变为$(1 - d)^{2m} \int_0^1 w^{m-1} (1 - w)^m \, dw = (1-d)^n \frac{(m-1)!\, m!}{n!}$，并且$\frac cm \cdot \frac{(m-1)!\,m!}{n!} = 1$。

于是由$P(nD > y) = (1 - \frac yn)^n \to e^{-y}$可得@lem:clt-exp-limit，因此$nD$依分布收敛于$E$。又因为$n v_J = \frac{n-1}{4n} (nD)^2$，由 Slutsky 定理（@thm:sdist-slutsky）和连续映射$y \mapsto y^2$可得极限$\frac{E^2}{4}$。最后的结论由@prop:sdist-quantile-asymptotic（取$p = \frac12$）和密度 1 可得。
:::

所以$\frac{n v_J}{1/4}$趋于均值为 2、方差为 20 的随机变量$E^2$，而不是趋于 1。Efron 给出了这个极限，并把它与自助法作对比：自助法能正确估计中位数的方差[@efron1979，第 3 节]。中位数在相邻顺序统计量之间跳跃，而$n$个 jackknife 样本的小改动看不出跳跃有多大。

::: pitfall pit:boot-jackknife-unsmooth (Jackknife 需要统计量是平滑的)
仅对随数据平滑变化的统计量使用删一法标准误：均值、均值比、相关系数、矩的平滑函数。对于中位数、分位数和最大值等非平滑统计量，应使用自助法。Efron 和 Hastie 认为，对于非平滑统计量，自助法比删一法更可靠 [@efron2016, 第10.2节]。
:::

::: check chk:boot-jackknife
1. 对于数据 1，2，6，求留一均值和$v_J$。并与$\frac{s^2}{3}$比较。
2. 求数据 1，2，6 的插值方差的 jackknife 偏差估计。
3. 当$n = 2m$且数据满足$X_{(m)} < X_{(m+1)}$时，留一中位数能取多少个不同的值？
:::
