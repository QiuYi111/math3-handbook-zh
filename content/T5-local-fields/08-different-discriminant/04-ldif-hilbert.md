---
title: 希尔伯特公式
---

本节中，$L/K$是伽罗瓦扩张，伽罗瓦群为$G$，且$\ell/k$可分。则$\mathcal{O}_L$的生成元$x$的共轭元是$\sigma(x)$。第七章为$\sigma(x) - x$的赋值起了名字：它为数$i_G(\sigma)$。

::: theorem thm:ldif-hilbert (希尔伯特公式) {lean="none: the proof needs one generator for the ring of integers, which this library has not stated yet"}
设$L/K$为有限的伽罗瓦扩张，且其剩余扩张可分离。则
$$ d(L/K) = \sum_{\sigma \neq 1} i_G(\sigma) = \sum_{i = 0}^\infty \bigl( \lvert G_i \rvert - 1 \bigr) . $$ {#eq:ldif-hilbert}
:::

::: proof
由@thm:lrmg-monogenic可知，存在一个$x$，其具有$\mathcal{O}_L = \mathcal{O}_K[x]$。其极小多项式的根是元素$\sigma(x)$，这些元素具有$\sigma \in G$。因此，@eq:ldif-distances是第一个公式，根据@prop:lrmg-lower的第一部分。

对第二个公式，用两种方式数对$(\sigma, i)$，其中$\sigma \neq 1$、$i \geq 0$、$\sigma \in G_i$。固定$\sigma$时，条件为$i_G(\sigma) \geq i + 1$，它对$i_G(\sigma)$个数$i \geq 0$成立。固定$i$时，有$\lvert G_i \rvert - 1$个元素$\sigma$。
:::

方程@eq:ldif-hilbert是**希尔伯特关于差分的公式**。和是有限的，因为$G_i = 1$对大$i$成立。它说明差分的指数是$G_i$的阶数图像与高度为$1$的直线之间的面积。

::: example ex:ldif-hilbert (四个和式)
这些阶数见第七章末尾的表。

- 对于$\mathbb{Q}_3(\zeta_9)$它们是$6, 3, 3, 1$，所以$d = 5 + 2 + 2 = 9$，如同@ex:ldif-zeta-nine。这是@fig:ldif-hilbert中的面积。
- 对于$\mathbb{Q}_2(\zeta_8)$它们是$4, 4, 2, 2, 1$，所以$d = 3 + 3 + 1 + 1 = 8$。
- 对于断点为$t$的分歧二次扩张，我们得到$d = t + 1$。这就是@ex:lrmg-quadratic-two末尾的观察。
- 对于$x^3 - 2$关于$\mathbb{Q}_3$的分裂域，它们是$6, 3, 1$，因此$d = 5 + 2 = 7$。对于$x^3 - 3$，它们是$6, 3, 3, 3, 1$，所以$d = 5 + 2 + 2 + 2 = 11$。
:::

::: figure fig:ldif-hilbert {fig=t5-ldif-hilbert width=0.95}
$\mathbb{Q}_3(\zeta_9)$和$x^3 - 3$在$\mathbb{Q}_3$上的分裂域中的希尔伯特公式。每列高度为$\lvert G_i \rvert$。直线$1$以上的部分计入差分。面积为$9$和$11$。
:::

非伽罗瓦域没有分歧群。但若它位于一个伽罗瓦扩张内，公式仍然有用。

::: corollary cor:ldif-subfield (子域) {lean="none: the proof needs Hilbert's formula, which this library has not stated yet"}
设$H$是$G$的子群，其不动域为$M$。则
$$ d(L/M) = \sum_{\sigma \in H,\, \sigma \neq 1} i_G(\sigma) , \qquad e(L/M)\,d(M/K) = \sum_{\sigma \notin H} i_G(\sigma) . $$ {#eq:ldif-subfield}
:::

::: proof
第一个公式是$L/M$的定理，因为由@prop:lrmg-lower的第5部分，$i_H = i_G$在$H$上成立。由塔公式$e(L/M)d(M/K) = d(L/K) - d(L/M)$，这就是第二个和。
:::

::: example ex:ldif-cubic-from-six (两个纯立方域)
设$L$是$x^3 - 2$在$\mathbb{Q}_3$上的分裂域，且$M = \mathbb{Q}_3(\sqrt[3]2)$。群$H$的阶为$2$，且$L/M$是驯的。因此$d(L/M) = 1$，$e(L/M) = 2$。于是$d(M/\mathbb{Q}_3) = \frac{7 - 1}2 = 3$。对$M = \mathbb{Q}_3(\sqrt[3]3)$，得到$\frac{11 - 1}2 = 5$。两者都与多项式一致：$(x + 2)^3 - 2$和$x^3 - 3$是艾森斯坦多项式，判别式分别为$-108 = -2^2 \cdot 3^3$和$-243 = -3^5$。
:::

## 上指标的公式

数$d(L/K)$会随着$L$变大而增大，这已经是因为$v_L$在变。除以$e$：令$v_K$是$L$上的赋值，它延拓$K$上的赋值。$\mathfrak{D}_{L/K}$的生成元的赋值为$v_K(\mathfrak{D}_{L/K}) = \frac{d(L/K)}e$。

::: corollary cor:ldif-upper (上指标下的希尔伯特公式) {lean="none: the proof needs Hilbert's formula and Herbrand's theorem, which this library has not stated yet"}
有
$$ v_K(\mathfrak{D}_{L/K}) = \int_{-1}^\infty \Bigl( 1 - \frac1{\lvert G^v \rvert} \Bigr) dv . $$ {#eq:ldif-upper}
:::

::: proof
对整数$i \geq 0$和满足$i - 1 < u \leq i$的 u，有$G_u = G_i$。因此希尔伯特公式为$d(L/K) = \int_{-1}^\infty (\lvert G_u \rvert - 1)du$。代入$v = \varphi_{L/K}(u)$。除断点外，对所有$u > -1$，该函数的斜率都是$\frac{\lvert G_u \rvert}e$。这在$-1 < u < 0$中也成立，因为那里$\lvert G_u \rvert = \lvert G_0 \rvert = e$。所以$du = \frac e{\lvert G^v \rvert}dv$，并且
$$ d(L/K) = \int_{-1}^\infty \bigl( \lvert G^v \rvert - 1 \bigr) \frac e{\lvert G^v \rvert}\,dv . $$
除以$e$。
:::

::: example ex:ldif-upper (换尺度后的同一面积)
对于$\mathbb{Q}_3(\zeta_9)$，当$-1 < v \leq 0$时$\lvert G^v \rvert = 6$，当$0 < v \leq 1$时$3$。所以$v_K(\mathfrak{D}) = \frac56 + \frac23 = \frac32 = \frac96$。对于$\mathbb{Q}_2(\zeta_8)$，当$-1 < v \leq 1$时阶为$4$，当$1 < v \leq 2$时阶为$2$。积分为$2 \cdot \frac34 + \frac12 = 2 = \frac84$。@fig:ldif-upper把两者都画了出来。
:::

::: figure fig:ldif-upper {fig=t5-ldif-upper width=0.95}
$\mathbb{Q}_3(\zeta_9)$和$\mathbb{Q}_2(\zeta_8)$的积分。每个台阶的高度是$1 - \frac1{\lvert G^v \rvert}$。它总小于$1$。所以面积至多为最大上断点加$1$。
:::

被积函数的值都小于$1$。若$v_{\max}$是最大上断点，则对分歧扩张有$v_K(\mathfrak{D}_{L/K}) < v_{\max} + 1$。反过来，被积函数在到$v_{\max}$为止至少为$\frac12$，所以$v_K(\mathfrak{D}_{L/K}) \geq \frac{v_{\max} + 1}2$。因此上断点和差分衡量的几乎是同一件事，而且两者都不太依赖$L/K$的次数。

::: check chk:ldif-hilbert
1. 由$G_{-1}, G_0, G_1, G_2$的阶$4, 2, 2, 1$，计算$L = \mathbb{Q}_2(\sqrt5, \sqrt3)$的$d(L/K)$。用塔公式检验。
2. 设$L/K$是次数为$p$的循环扩张，完全分歧，断点为$t$。求$d(L/K)$。
3. 用@eq:ldif-subfield求$M \subset \mathbb{Q}_3(\zeta_9)$的$d(M/\mathbb{Q}_3)$。
:::
