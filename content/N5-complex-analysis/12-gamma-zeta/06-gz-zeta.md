---
title: zeta 函数
---

欧拉研究了整数$k \ge 2$的$\sum n^{-k}$之和，并求出了它们在素数处的乘积。黎曼把指数推广到复数，并把该和作为复变量的函数来研究。我们沿用黎曼的做法，记$s = \sigma + it$，其中$\sigma, t$是实数。

## 这个级数

对$n \ge 1$，令$n^{-s} = e^{-s \ln n}$。则$|n^{-s}| = n^{-\sigma}$，并且$n^{-s}$是$s$的整函数。

::: definition def:gz-zeta (黎曼ζ函数)
对于 $\operatorname{Re} s > 1$，**黎曼ζ函数**是
$$ \zeta(s) = \sum_{n = 1}^{\infty} \frac{1}{n^s} . $$ {#eq:gz-zeta}
:::

::: lean def:gz-zeta
:::

在每个半平面$\sigma \ge \sigma_0 > 1$中，各项都被$n^{-\sigma_0}$所界住，且级数$\sum n^{-\sigma_0}$收敛。由M判别法（@prop:nsp-m-test）可知，该级数在此处一致收敛，因此由@thm:cif-weierstrass可知，$\zeta$在$\operatorname{Re} s > 1$上是全纯的。当$s = \sigma$为实数时，它等于N1与$\zeta(\sigma) \to \infty$之和，并且当$\sigma \to 1^+$时它趋于无穷，因为调和级数发散。第六章已计算出$\zeta(2) = \frac{\pi^2}{6}$（@prop:res-basel）。偶数整数处的值成对出现，即呈@sec:gz-functional-equation。

## 欧拉乘积

::: theorem thm:gz-euler-product (欧拉乘积)
对于$\operatorname{Re} s > 1$，
$$ \zeta(s) = \prod_{p} \frac{1}{1 - p^{-s}} = \lim_{N \to \infty} \prod_{p \le N} \frac{1}{1 - p^{-s}} , $$ {#eq:gz-euler-product}
其中$p$按递增顺序遍历所有素数。此外，当$\operatorname{Re} s > 1$时，有$\zeta(s) \ne 0$。
:::

::: proof
对一个素数$p$，有$|p^{-s}| < 1$，由几何级数得$\frac{1}{1 - p^{-s}} = \sum_{k \ge 0} p^{-ks}$。对这些素数$p \le N$，将这些绝对收敛的级数相乘。乘积的每一项是$(p_1^{k_1} \cdots p_r^{k_r})^{-s}$，并且由算术基本定理，每个素因子都不超过$N$的整数都恰好出现一次。所以
$$ \prod_{p \le N} \frac{1}{1 - p^{-s}} = \sum_{n \in S_N} \frac{1}{n^s} , $$
其中$S_N$是所有素因子不超过$N$的整数$n \ge 1$的集合。每一个$n \le N$都属于$S_N$，因此它与$\zeta(s)$的差至多为$\sum_{n > N} n^{-\sigma}$，该差值趋于$0$。

对于第二个结论，$|1 - p^{-s}| \le 1 + p^{-\sigma}$，以及当$M$很大时的$\prod_{p \le N} (1 + p^{-\sigma}) \le \sum_{n \le M} n^{-\sigma} \le \zeta(\sigma)$，由相同的展开式可得。因此，@eq:gz-euler-product中的每一个部分积的模至少为$\frac{1}{\zeta(\sigma)}$，极限也满足这一点。
:::

::: lean thm:gz-euler-product
:::

公式@eq:gz-euler-product是$\zeta$的**欧拉乘积**。它是唯一分解定理的一种形式，写成函数之间的恒等式。@fig:gz-euler-product展示了在$s = 2$处的部分乘积。

::: figure fig:gz-euler-product {fig=n5-gz-euler-product width=0.52}
部分欧拉乘积$\prod_{p \le x} (1 - p^{-2})^{-1}$（粗实线）以及部分和$\sum_{n \le x} n^{-2}$（虚线），其中$1 \le x \le 60$，横轴为$\frac{\pi^2}{6} = 1.6449$。乘积只在素数处跳跃，并且始终位于和曲线上方，因为它包含所有项$n^{-2}$中满足$n \le x$的项以及其他项。在$x = 60$处，乘积为$1.6396$，和为$1.6284$。
:::

该定理给出了欧拉的证明：素数有无穷多个。如果素数只有有限多个，那么$s = \sigma > 1$在$\sigma \to 1^+$时乘积将保持有界，而$\zeta(\sigma) \to \infty$。取对数可以得到更多结论。对于$\sigma > 1$，
$$ \ln \zeta(\sigma) = \sum_p -\ln(1 - p^{-\sigma}) = \sum_p \frac{1}{p^\sigma} + O(1) , $$
由于对数项中$p^{-2\sigma}$及更高次幂的项之和至多为$\sum_p \frac{1}{p(p - 1)} < 1$。当$\sigma \to 1^+$时，左边趋近于$\infty$，因此$\sum_p \frac1p$发散。

## 向右半平面 Re s > 0 的延拓 {#sec:gz-zeta-half-plane}

::: theorem thm:gz-zeta-continuation (zet函数在 Re s > 0 区域的延拓)
函数$\zeta(s) - \frac{1}{s - 1}$可以延拓为半平面$\operatorname{Re} s > 0$上的全纯函数。因此，$\zeta$可以延拓为$\operatorname{Re} s > 0$上的亚纯函数，它唯一的极点是位于$1$的简单极点，留数为$1$。
:::

::: proof
对于$\operatorname{Re} s > 1$，有$\frac{1}{s - 1} = \int_1^\infty x^{-s} \, dx$，因此
$$ \zeta(s) - \frac{1}{s - 1} = \sum_{n = 1}^{\infty} \int_n^{n + 1} \big( n^{-s} - x^{-s} \big) \, dx . $$ {#eq:gz-zeta-minus-pole}
由@prop:cif-integral-holomorphic可知，每一项都是整函数。对于$n \le x \le n + 1$，
$$ |n^{-s} - x^{-s}| = \Big| s \int_n^x u^{-s - 1} \, du \Big| \le \frac{|s|}{n^{\sigma + 1}} . $$
因此，在集合$\sigma \ge \sigma_0 > 0$、$|s| \le R$上，第$n$项至多为$R n^{-\sigma_0 - 1}$。由M判别法，该级数在此处一致收敛，其和函数在$\operatorname{Re} s > 0$上全纯。这就给出了延拓。函数$\frac{1}{s - 1}$在$1$处有单极点，留数为$1$。
:::

::: lean thm:gz-zeta-continuation
:::

延拓的第二种公式使用交错级数。对于$\operatorname{Re} s > 1$，
$$ \big( 1 - 2^{1 - s} \big) \zeta(s) = \sum_{n = 1}^{\infty} \frac{(-1)^{n + 1}}{n^s} , $$ {#eq:gz-eta}
因为$2^{1 - s} \zeta(s) = \sum 2 (2n)^{-s}$把偶数项减去了两次。右边在$\operatorname{Re} s > 0$处收敛，且其和在该区域全纯（@exr:gz-eta）。所以@eq:gz-eta在$\operatorname{Re} s > 0$上成立。当$0 < \sigma < 1$为实数时，交错和为正，且$1 - 2^{1 - \sigma} < 0$。因此$\zeta(\sigma) < 0$在$(0, 1)$上成立，并且$\zeta$在该区域内没有实零点。

::: check chk:gz-zeta
1. 求@eq:gz-euler-product在$p = 2$和$p = 3$处、对应$s = 2$的因式，以及它们的乘积。
2. 为何@eq:gz-euler-product表明$\zeta(\sigma) > 1$对实数$\sigma > 1$成立？
3. 计算$\zeta(s)^2$在$s = 1$处的留数，已知当$s \to 1$时$\zeta(s) - \frac{1}{s - 1} \to \gamma$。
:::
