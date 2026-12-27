---
title: 二次域与阿贝尔扩张
---

对于$p = 5$、$7$、$13$和$17$，长度为$(p - 1)/2$的周期给出了$5$、$-7$、$13$和$17$的平方根。本节对每个奇素数证明这一规律，然后证明每个二次域都包含在某个分圆域中。最后陈述的克罗内克－韦伯定理说明，对$\mathbb{Q}$的每个阿贝尔扩张也一样。

## Q(ζ_p) 的二次子域

设$p$为奇素数。群$(\mathbb{Z}/p\mathbb{Z})^\times$是阶为偶数$p - 1$的循环群。因此它恰有一个指数为2的子群，即平方数集合$S$，并且$\mathbb{Q}(\zeta_p)$恰有一个二次子域。当$a \in S$时定义$\chi(a) = 1$，否则定义$\chi(a) = -1$。则$\chi$是到$\{\pm 1\}$上的同态，核为$S$，且$\chi(-1) = (-1)^{(p-1)/2}$。最后一条成立，因为对生成元$g$，有$-1 = g^{(p-1)/2}$，并且元素$g^k$属于$S$当且仅当$k$为偶数。

::: proposition prop:cycl-quadratic-subfield (二次子域 {lean="none: 需要高斯和的平方以及 Q(ζ_p) 的二次子域), which is left to a later pass"}
设$p$为奇素数，$\zeta = \zeta_p$，且$p^* = (-1)^{(p-1)/2}p$。设$\eta_0$和$\eta_1$分别为$\zeta^a$在平方数$a$上和在非平方数上的和，并设$\tau = \eta_0 - \eta_1$。则$\tau^2 = p^*$。所以$\mathbb{Q}(\zeta_p)$的二次子域是$\mathbb{Q}(\sqrt{p^*})$。
:::

::: proof
$\tau = \sum_{a} \chi(a)\zeta^a$，其中对$a = 1, \dots, p - 1$求和。则
$$ \tau^2 = \sum_{a, b} \chi(a)\chi(b)\zeta^{a + b} = \sum_{a, t} \chi(a^2t)\zeta^{a(1 + t)} = \sum_{t} \chi(t) \sum_{a} \zeta^{a(1 + t)} , $$
其中我们代入了$b = at$，并用了$\chi(a^2t) = \chi(t)$。当$t = -1$时内层和为$p - 1$，否则为$-1$，因为此时$a(1 + t)$遍历所有非零类。$\chi(t)$对所有$t$的和为0，所以对$t \neq -1$的和为$-\chi(-1)$。因此
$$ \tau^2 = \chi(-1)(p - 1) + \chi(-1) = \chi(-1)p = p^* . $$
现在 $\tau = 2\eta_0 + 1$，因为 $\eta_0 + \eta_1 = -1$。由 @prop:cycl-periods-fixed，$\mathbb{Q}(\eta_0)$是 $S$的不变子域，即二次子域。它等于 $\mathbb{Q}(\tau) = \mathbb{Q}(\sqrt{p^*})$。
:::

所以$\eta_0 = (-1 \pm \sqrt{p^*})/2$是$x^2 + x + (1 - p^*)/4$的一个根。当$p = 13$时，$p^* = 13$和$\eta_0$是$x^2 + x - 3$（@fig:cycl-quadratic-period）的一个根。当$p = 7$时，$p^* = -7$，且$\eta_0 = (-1 + \sqrt{-7})/2$如@sec:cycl-galois所示。$p^*$的符号与$\chi(-1)$的符号相同：当$p \equiv 1 \pmod 4$时为$+$，当$p \equiv 3 \pmod 4$时为$-$。

::: figure fig:cycl-quadratic-period {fig=a5-cycl-quadratic-period width=0.9}
十二个根$\zeta^a$，其中$\zeta = e^{2\pi i/13}$。平方数$a = 1, 3, 4, 9, 10, 12$为暗色，其余为浅色。两组的和都是实数，因为$-1$是模13的平方，它们是实轴上的点$(-1 \pm \sqrt{13})/2$。
:::

::: pitfall pit:cycl-sqrt-p (p 的平方根不一定属于 Q(ζ_p)。)
$\mathbb{Q}(\zeta_7)$包含$\sqrt{-7}$但不包含$\sqrt 7$。它唯一的二次子域是$\mathbb{Q}(\sqrt{-7})$，而且$\sqrt 7 \notin \mathbb{Q}(\sqrt{-7})$。域$\mathbb{Q}(\sqrt 7)$包含于$\mathbb{Q}(\zeta_{28})$，因为$\sqrt 7 = -i\sqrt{-7}$至多相差一个符号，并且$i = \zeta_{28}^7$。
:::

::: corollary cor:cycl-quadratic-cyclotomic (每个二次域都是分圆域) {lean="none: the proof is long and is left to a later pass"}
设$d \neq 0, 1$为一个无平方因子整数。则$\mathbb{Q}(\sqrt d) \subseteq \mathbb{Q}(\zeta_{4\lvert d\rvert})$。
:::

::: proof
写成$\lvert d\rvert = 2^k p_1 \cdots p_r$，其中$k \in \{0, 1\}$，$p_j$是互不相同的奇素数。则$\sqrt d$至多相差一个符号，是$i$、$\sqrt 2$以及$\sqrt{p_j^*}$中若干个的乘积。这里$i = \zeta_4$，$\sqrt 2 = \zeta_8 + \zeta_8^{-1}$只在$k = 1$时使用，并且$\sqrt{p_j^*} \in \mathbb{Q}(\zeta_{p_j})$。这些都包含在$\mathbb{Q}(\zeta_{4\lvert d\rvert})$中，因为$4, p_j$，而当$k = 1$时，$8$整除$4\lvert d\rvert$。
:::

## 阿贝尔扩张

::: definition def:cycl-abelian-extension (阿贝尔扩张)
有限的伽罗瓦扩张$L/K$是**阿贝尔扩张**，当且仅当它的伽罗瓦群$\operatorname{Gal}(L/K)$是阿贝尔群。
:::

::: lean def:cycl-abelian-extension
:::

$\mathbb{Q}(\zeta_n)$的每个子域$E$都是$\mathbb{Q}$的阿贝尔扩张。它的群是阿贝尔群$(\mathbb{Z}/n\mathbb{Z})^\times$关于@thm:ftgt-fundamental第3部分的商群。二次域、$\mathbb{Q}(\cos(2\pi/7))$，以及$\mathbb{Q}(\zeta_{17})$中次数为4的域$\mathbb{Q}(\xi_0)$都是例子。$x^3 - 2$的分裂域不是阿贝尔的：它的群是$S_3$（@prop:ftgt-s3）。因此它不包含在任何分圆域中。

反过来要难得多。克罗内克于1853年陈述了它，韦伯于1886年发表了一个证明，但其中有漏洞，希尔伯特于1896年给出了第一个完整的证明。其证明需要数域的算术知识，这超出了本卷的范围。

::: theorem thm:cycl-kronecker-weber (克罗内克-韦伯定理) {lean="none: the Kronecker-Weber theorem is not in Mathlib, and its proof is beyond this volume"}
$\mathbb{Q}$的每个有限阿贝尔扩张都包含在某个分圆域$\mathbb{Q}(\zeta_n)$中，其中$n$取某个值。
:::

这里陈述**克罗内克-韦伯定理**，不予证明。在$\mathbb{Q}$以外的域上，它不成立。由第八章的理论，$\mathbb{Q}(i)(\sqrt[4]{2})$是$\mathbb{Q}(i)$的4次循环扩张。它不包含在任何$\mathbb{Q}(i, \zeta_n)$中，因为$\mathbb{Q}(\sqrt[4]{2})$在$\mathbb{Q}$上不是伽罗瓦的。描述其他域的阿贝尔扩张是类域论的主题。

::: check chk:cycl-quadratic
1. 求$p^*$在$p = 3, 5, 11, 13$时的值，以及$\mathbb{Q}(\zeta_{11})$的二次子域。
2. 求最小的$n$，使得$\sqrt{-5} \in \mathbb{Q}(\zeta_n)$，并用@cor:cycl-quadratic-cyclotomic和@prop:cycl-compositum。
3. $\mathbb{Q}(\sqrt 2, \sqrt 3)$是$\mathbb{Q}$的阿贝尔扩张吗？找出一个$n$，满足$\mathbb{Q}(\sqrt 2, \sqrt 3) \subseteq \mathbb{Q}(\zeta_n)$。
:::
