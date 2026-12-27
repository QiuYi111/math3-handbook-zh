---
title: 一个不是代数数的数
---

1844年，刘维尔给出了第一批被证明不是任何整系数多项式之根的数，多项式$0$除外。最著名的例子是
$$ L = \sum_{k=1}^{\infty} 10^{-k!} = 0.110001000000000000000001000\dots $$
证明见A5，分为两部分。次数为$d$的实代数数$\alpha$对所有分数$p/q \neq \alpha$都满足$\lvert\alpha - p/q\rvert \geq c/q^d$，其中常数$c > 0$依赖于$\alpha$（@thm:aclo-liouville）。但如果在$L$的小数部分中，于一段长串零之前截断，就得到一个分母为$q_n = 10^{n!}$的分数，其误差小于$2/q_n^{n+1}$（@ex:aclo-liouville-constant）。不存在能对所有$n$都成立的$d$和$c$。所以$L$是超越数。

如果对每个$n \geq 1$，都存在整数$p$和$q \geq 2$，使得$0 < \lvert\xi - p/q\rvert < q^{-n}$（@def:aclo-liouville），那么实数$\xi$就是刘维尔数。@fig:dliu-constant说明了为什么$L$是刘维尔数。这个数是为通过这一检验而构造的。

## 检验对$e$不成立

兰兰和本是否也通过$e$和$\pi$的检验？对$e$，答案是否定的。第2章求出了无理数指数$\mu(e) = 2$（@ex:dcfr-exponent-e）。对每个$\nu > 2$，只有有限个分数满足$0 < \lvert e - p/q\rvert < q^{-\nu}$。数$\sqrt2$的无理数指数也是$2$。所以，看一个数的最佳分数，判断不了$e$是不是超越数，也判断不了$\sqrt2$是不是。新想法是同时逼近几个数。设$m \geq 1$，一起考察$e, e^2, \dots, e^m$。如果它们有以同一个分母给出的良好逼近，那么关于$e$的次数为$m$的多项式方程就变成整数之间的方程。

::: proposition prop:dliu-criterion (几个数的一个公分母) {lean="none: an elementary step, used in the proofs of this chapter"}
设$\xi_1, \dots, \xi_m$为实数，设$a_0, a_1, \dots, a_m$为整数。假设对每个$\varepsilon > 0$，存在整数$q, p_1, \dots, p_m$使得
$$ \lvert q\xi_k - p_k\rvert < \varepsilon \quad (1 \leq k \leq m) \qquad\text{and}\qquad a_0q + a_1p_1 + \dots + a_mp_m \neq 0 . $$
那么$a_0 + a_1\xi_1 + \dots + a_m\xi_m \neq 0$。
:::

::: proof
假设这个和是$0$。把它乘以$q$，再用整数$N = a_0q + a_1p_1 + \dots + a_mp_m$减去它，得到
$$ N = \sum_{k=1}^{m}a_k(p_k - q\xi_k), \qquad\text{so}\qquad \lvert N\rvert \leq \varepsilon\sum_{k=1}^{m}\lvert a_k\rvert . $$
选择$\varepsilon > 0$，使$\varepsilon\sum\lvert a_k\rvert < 1$。那么$\lvert N\rvert < 1$。但$N$是不等于$0$的整数，矛盾。
:::

证明使用了一个关于整数的事实：不存在严格介于$0$和$1$之间的整数。本卷中所有超越性证明都依赖于此事实，或其对代数数的推广形式。

条件$N \neq 0$不是形式上的要求。设$\xi_1 = \sqrt2$和$\xi_2 = 1 + \sqrt2$，于是$1 + \xi_1 - \xi_2 = 0$。如果两个误差都小于$\frac12$，那么$q + p_1 - p_2 = 0$。对一个真正的关系，误差越小，这个条件就越不成立。所以证明必须从整数的构造方式推出$N \neq 0$。对$e$来说，这是最难的部分，而素数能做到。

::: example ex:dliu-two-powers (两个$e$的幂)
取$q = 6272$、$p_1 = 17049$和$p_2 = 46344$。那么
$$ 6272e - 17049 = 0.0636\ldots, \qquad 6272e^2 - 46344 = 0.1598\ldots $$
假设$a_0 + a_1e + a_2e^2 = 0$，其中$\lvert a_1\rvert, \lvert a_2\rvert \leq 4$。那么$N = 6272a_0 + 17049a_1 + 46344a_2$满足$\lvert N\rvert \leq 4(0.0637 + 0.1599) < 1$，所以$N = 0$。模$3$得$6272 \equiv 2$，而另外两个数都能被$3$整除。所以$3 \mid a_0$。于是一条算术推理就排除了所有这种大小、且$3 \nmid a_0$的关系。
:::

这三个整数来自埃尔米特在1873年用过的一个积分。@sec:dliu-hermite构造它们，@sec:dliu-e证明$e$是超越数，@sec:dliu-pi把构造方法改用于$\pi$。在那之前，我们先探讨刘维尔数有多特殊，并定义下界。最后，@sec:dliu-zeta-two证明$\pi$也不是刘维尔数。

::: check chk:dliu-opening
1. 分母为$10^6$的分数中，哪一个最接近$L$？误差有多大？
2. 实代数数$\xi$满足$\mu(\xi) = 3$。由@thm:aclo-liouville，$\xi$可以排除哪些次数？
3. 在@prop:dliu-criterion中，设$m = 1$，设$\xi_1$为无理数。对于哪些$(a_0, a_1)$，结论不成立？
:::
