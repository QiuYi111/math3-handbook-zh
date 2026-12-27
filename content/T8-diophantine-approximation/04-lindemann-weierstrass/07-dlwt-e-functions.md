---
title: 像指数函数这样的函数
---

证明中使用了指数函数的哪些性质？在$\sum z^n/n!$中，分母是阶乘，分子是不增长的整数。另外，$e^z$的导数不会产生新的函数。1929年西格尔描述了一类具有这些性质的大函数族@siegel1929。设$K$为数域，$a \in K$。令$\operatorname{house}(a)$为$a$的共轭的绝对值最大值（@def:nfld-house）。

::: definition def:dlwt-e-function ($E$函数)
设$K$为数域，$a_n \in K$，其中$n \geq 0$。如果以下条件成立，称级数$f(z) = \sum_{n \geq 0}a_n\frac{z^n}{n!}$为**E函数**。

1. $f$满足一个系数为多项式$q_j$的线性微分方程 $q_mf^{(m)} + \dots + q_1f' + q_0f = 0$，这些多项式定义在$\overline{\mathbb{Q}}$上，且不全为零。
2. 对每个$\varepsilon > 0$，当$n$充分大时都有$\operatorname{house}(a_n) \leq n^{\varepsilon n}$。
3. 对每个$\varepsilon > 0$和所有充分大的$n$，存在整数$d$满足$1 \leq d \leq n^{\varepsilon n}$，使得$da_0, \dots, da_n$都是代数整数。
:::

取$\varepsilon = \frac12$的条件2表明，该级数对所有$z \in \mathbb{C}$收敛。条件2和条件3中允许取任何界$C^n$，因为当$n$充分大时$C \leq n^\varepsilon$成立。

::: example ex:dlwt-bessel (指数函数与一个贝塞尔函数)
对代数数$\alpha$，函数$e^{\alpha z}$是$E$函数：其中$a_n = \alpha^n$；如果$l\alpha$是代数整数，则$d = l^n$是公分母。贝塞尔函数
$$ J_0(z) = \sum_{k=0}^\infty\frac{(-1)^k}{(k!)^2}\Bigl(\frac z2\Bigr)^{2k} = \sum_{k=0}^\infty(-1)^k\,4^{-k}\binom{2k}{k}\,\frac{z^{2k}}{(2k)!} $$
是一个$E$函数。数$4^{-k}\binom{2k}{k}$介于$0$和$1$之间，且$4^k$是直到指标$2k$的公分母。该方程为$zJ_0'' + J_0' + zJ_0 = 0$。级数$\sum_{n \geq 1}z^n/n = \sum_{n \geq 1}(n-1)!\,z^n/n!$不是$E$函数，因为它的$a_n$增长过快。
:::

::: theorem thm:dlwt-siegel-shidlovskii (西格尔与希德洛夫斯基的陈述) {lean="none: far from Mathlib; T22 proves the theorem"}
设$f_1, \dots, f_n$为$E$函数，并满足$f_i' = \sum_{j=1}^nq_{ij}f_j$，其中$1 \leq i \leq n$，各个$q_{ij}$是$\overline{\mathbb{Q}}$上的有理函数。假设$f_1, \dots, f_n$在由$\mathbb{C}(z)$中这些函数构成的有理函数域上代数无关。设$\alpha \neq 0$是代数数，且不是任何$q_{ij}$的极点。那么数$f_1(\alpha), \dots, f_n(\alpha)$在$\mathbb{Q}$上代数无关。
:::

这是**西格尔-希德洛夫斯基定理**。证明见[@shidlovskii1989]和[@baker1975b, 第11章]，T22也给出了一个证明。于是关于数的问题变成了关于函数的问题，而这通常更容易处理。

取代数数$\alpha_i$，它们在$\mathbb{Q}$上线性无关。那么函数$e^{\alpha_1z}, \dots, e^{\alpha_nz}$在$\mathbb{C}(z)$上代数无关，而$1$处的定理再次给出@thm:dlwt-independence。对于$f_1 = J_0$和$f_2 = J_0'$，方程组为$f_1' = f_2$和$f_2' = -f_1 - f_2/z$，唯一的极点位于$0$。西格尔证明了这两个函数代数无关。所以$J_0(1) = 0.76519\ldots$是超越数，而且$J_0$的所有零点都是超越数。

## 方法在哪里停止

数$e^\pi$是函数$e^z$在点$\pi$处的值，该值不是代数数。它也是函数$e^{\pi z}$在点$1$处的值，但此函数的系数$\pi^n$不属于任何一个数域。对于$2^{\sqrt2}$，函数$e^{z\log2}$在点$\sqrt2$处的值，我们同样面临一个坏点或坏系数的选择。在这两种情况下，数$F_i(\alpha_k)$都不是代数数，且@sec:dlwt-opening计划第三步中的下界对其失效。

第五章使用了另一个事实：如果$2^{\sqrt2}$是代数数，那么两个函数$2^z$和$2^{\sqrt2z}$将在所有整数$a$和$b$对应的点$a + b\sqrt2$处取代数值。这需要一个辅助函数，而目前没有人能写出这个函数。

::: check chk:dlwt-e-functions
1. 证明$\cos z$是$E$函数。
2. 计算 $a_4$ 对于 $J_0$。
3. 为何该定理排除了$\alpha = 0$？
:::
