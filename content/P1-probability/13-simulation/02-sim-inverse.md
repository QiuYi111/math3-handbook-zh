---
title: 反变换法
---

第 3 章的分位数变换把一个均匀数变成直线上任意分布的样本（@thm:quantile-transform）。

## 方法及其逆命题

回顾分布函数$F$的分位数函数$F^{-1}(u) = \inf \{x : F(x) \ge u\}$（@def:quantile-function），其中$0 < u < 1$，以及切换规则$F^{-1}(u) \le x \iff u \le F(x)$（@prop:rv-quantile-switch）。

::: theorem thm:inverse-transform (反变换)
设$F$为一个分布函数。

1. 如果 $U$ 在 $(0, 1)$ 上是均匀分布的，则 $X = F^{-1}(U)$ 的分布函数为 $F$。
2. 如果$X$的分布函数是$F$，且$F$连续，则$F(X)$在$(0, 1)$上服从均匀分布。
:::

::: proof
第一部分是@thm:quantile-transform：根据切换规则，$\mathbb{P}(X \le x) = \mathbb{P}(U \le F(x)) = F(x)$。我们把第二部分留待@exr:sim-integral-transform。
:::

::: lean thm:inverse-transform
:::

第二部分称为概率积分变换。它需要 $F$ 的连续性：对于一枚具有 $X \in \{0, 1\}$ 的硬币，$F(X)$ 只取值 $\frac12$ 和 1。@sec:sim-testing 利用第二部分将连续采样器的每一次测试转化为均匀分布数字的测试。

::: algorithm alg:inverse-transform (反向变换抽样)
输入：一个分布的分位数函数$F^{-1}$。输出：该分布的一个样本。

1. 抽取服从$(0, 1)$上均匀分布的$U$。如果生成器返回0，就重新抽取。
2. 返回$F^{-1}(U)$。
:::

::: lean alg:inverse-transform
:::

`examples/P1/sampling`中名为`Inverse`的 Go 函数就是这个算法。

对于速率为$\lambda$的指数分布，有$F^{-1}(u) = -\ln(1 - u)/\lambda$。程序包将其计算为`-math.Log1p(-u) / lambda`，因为`Log1p(t)`在$t$很小时能高精度地计算$\ln(1 + t)$。

@fig:inverse-transform展示了该方法。当$F$较陡时，许多$u$的值对应相近的$x$值，密度较高。当$F$较平缓时，值会分散开来。

::: figure fig:inverse-transform {fig=p1-inverse-transform width=1}
$\operatorname{Exp}(1)$的反变换。(a) 八个均匀数$u$横移过去，对应到$F(x) = 1 - e^{-x}$的图像上，再向下对应到$x = F^{-1}(u) = -\ln(1 - u)$。在$u$上等距的间隔，在$F$平坦处会对应$x$上很宽的间隔。(b) $10^4$个样本$-\ln(1 - U)$的直方图，与密度$e^{-x}$对照。
:::

## 分位数有公式的分布

@sec:cl-sampling给出了均匀分布、指数分布、柯西分布和$\operatorname{Beta}(\alpha, 1)$分布的分位数函数。许多其他分布也同理：解$F(x) = u$求$x$。

::: example ex:sim-inverse-laws (例题：帕累托样本)
指数为$\alpha > 0$的帕累托分布，在$x \ge 1$时有$F(x) = 1 - x^{-\alpha}$。解$1 - x^{-\alpha} = u$得$x = (1 - u)^{-1/\alpha}$。由于$1 - U$也服从均匀分布（@prop:cl-uniform-facts），$U^{-1/\alpha}$也是一个样本。取$\alpha = 2$和$u = 0.75$时，样本为$0.25^{-1/2} = 2$。
:::

## 反变换较慢的情形

正态分布没有$\Phi^{-1}$的公式。程序可用二分法解$\Phi(x) = u$；`examples/P1/normalcdf`中的函数`Quantile`在@sec:cl-sampling中就是这样做的，代价是大约要评估100次$\Phi$。对于参数一般的伽马分布和贝塔分布，$F$本身没有公式。@sec:sim-rejection和@sec:sim-normal给出了这类分布更快的方法。

::: pitfall pit:sim-inverse-tail (尾部的网格)
方法`Float64`返回$2^{-53}$的倍数。因此$1 - U$的取值是$2^{-53}, 2 \cdot 2^{-53}, \dots$，而$-\ln(1 - U)$最大为$53 \ln 2 \approx 36.7$。它超过30的取值落在较粗糙的网格上。对$\operatorname{Exp}(1)$来说这没关系，因为超出$36.7$的尾部概率是$e^{-36.7} \approx 2^{-53}$。当模拟需要达到概率接近$2^{-53}$的事件，或分布是重尾分布时，它就有关系了。这类问题需要其他方法，例如@exr:sim-importance中的重要性抽样。
:::

::: check chk:sim-inverse
1. 密度$f(x) = 3x^2$定义在$[0, 1]$上。求$F^{-1}$以及$u = 0.125$时的样本。
2. $n$个独立均匀数的最大值的分布，在$[0, 1]$上有$F(x) = x^n$。给出一个只用单个均匀数的采样器。
3. 一个程序使用$X = \lfloor 6U \rfloor + 1$表示一个骰子。证明这相当于在$\{1, \dots, 6\}$上均匀分布的逆变换。
:::
