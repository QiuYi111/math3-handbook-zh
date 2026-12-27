---
title: 艾森斯坦引理
---

高斯引理计算 $\left(\frac{a}{p}\right)$为 $(-1)^{\mu}$，其中 $\mu$计数大于 $p/2$的余数。对于奇数 $a$，艾森斯坦将计数 $\mu$替换为整数部分的和，这在图中更容易看出。

::: theorem thm:rcp-eisenstein (艾森斯坦引理)
设$p$为奇素数，$a$为奇整数，且$p \nmid a$，并设$h = (p - 1)/2$。则
$$
\left(\frac{a}{p}\right) = (-1)^{T}, \qquad T = \sum_{k=1}^{h} \left\lfloor \frac{ka}{p} \right\rfloor.
$$
:::

这个公式是**艾森斯坦引理**。这里$\lfloor x \rfloor$是$x$的向下取整，即最大的整数$\leq x$。

::: proof
相除：得$ka = p \lfloor ka/p \rfloor + r_k$，其中$0 < r_k < p$。如同@thm:qres-gauss-lemma的证明，当$r_k < p/2$时令$s_k = r_k$，当$r_k > p/2$时令$s_k = p - r_k$；第二种情况出现$\mu$次。这些$s_k$以某种次序恰为$1, \dots, h$，所以$\sum_k s_k = \sum_k k$。设$R$为$r_k$中大于$p/2$的那些数之和。则
$$
\sum_{k=1}^{h} k = \sum_{k=1}^{h} s_k = \sum_{k=1}^{h} r_k - 2R + \mu p.
$$
把各次除法相加，得$a \sum k = pT + \sum r_k$。两式相减：
$$
(a - 1) \sum_{k=1}^{h} k = pT - \mu p + 2R.
$$
左边是偶数，因为$a$是奇数。于是模2有$0 \equiv T - \mu$，因为$p$是奇数。所以$(-1)^{\mu} = (-1)^{T}$，由高斯引理即得结论。
:::

和$T$有一个图像表示。数$\lfloor ka/p \rfloor$计数的是满足$1 \leq y \leq ka/p$的整数$y$，也就是在直线$y = ax/p$上或下方、且位于$x = k$上方的格点$(k, y)$，其中$y \geq 1$。所以$T$是满足$1 \leq x \leq h$且位于这条直线下方的格点$y \geq 1$的个数。@fig:rcp-eisenstein展示了$p = 11$和$a = 7$时的这些点。

::: figure fig:rcp-eisenstein {fig=t1-rcp-eisenstein width=0.6}
$p = 11$和$a = 7$时的艾森斯坦引理。在$x = k$上方，位于直线$y = 7x/11$下方的点柱有$\lfloor 7k/11 \rfloor$个点：对于$k = 1, \dots, 5$，分别是 0、1、1、2 和 3。所以$T = 7$，且$\left(\frac{7}{11}\right) = -1$。
:::

::: example ex:rcp-eisenstein-13
对于$p = 13$和$a = 5$，$k = 1, \dots, 6$的整数部分$\lfloor 5k/13 \rfloor$是$0, 0, 1, 1, 1, 2$。因此$T = 5$和$\left(\frac{5}{13}\right) = -1$。这与@fig:qres-gauss-lemma一致，其中$\mu = 3$：$T$和$\mu$的奇偶性相同，尽管数值不同。
:::

该引理要求$a$为奇数。对于$a = 2$，所有整数部分$\lfloor 2k/p \rfloor$都是0，因为$2k < p$，但2并非模每个素数都是二次剩余。$\left(\frac{2}{p}\right)$的值来自第三章的高斯引理。

::: check chk:rcp-eisenstein
1. 用艾森斯坦引理计算 $\left(\frac{3}{11}\right)$。
2. 用艾森斯坦引理计算 $\left(\frac{11}{7}\right)$，并与 @fig:rcp-opening 比较。
:::
