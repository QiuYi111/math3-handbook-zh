---
title: 分裂的形状
---

我们回到@sec:ramk-opening中的第二个实验。问题是：哪些素数$p \equiv 1 \pmod 3$使$x^3 \equiv 2$有三个解。现在我们可以说明每种形状出现的频率，以及为什么没有同余条件能决定它。

## 一个计数

$x^3 - 2$的判别式为$-108$，因此除$2$和$3$外，每个素数在$L = \mathbb{Q}(\sqrt[3]{2}, \omega)$中都是未分化的，其弗罗贝尼乌斯类是$S_3$的三个类之一。由@prop:ramk-cycles可知，该类决定了$K = \mathbb{Q}(\sqrt[3]{2})$中的形状。小于$10000$的这样的素数有$1227$个，而@alg:ramk-frobenius统计了它们。

| $K$中的形状 | Frobenius 类 | 10000 以内的素数 | 比例 | 类的大小除以 6 |
| --- | --- | --- | --- | --- |
| 完全分解 | 恒等式 | 200 | 0.1630 | 0.1667 |
| 范数为 $p$ 和 $p^2$ | 3 个对换 | 616 | 0.5020 | 0.5000 |
| 不分解 | 2 个长度为 3 的循环 | 411 | 0.3350 | 0.3333 |

这些比例接近$\frac16$、$\frac12$和$\frac13$（@fig:ramk-shapes）。A5 把切博塔列夫定理表述为@thm:cgal-chebotarev，它说这些比例就是极限：每个元素作为弗罗贝尼乌斯元出现的机会相同。本卷陈述了该定理，但没有证明。比例$\frac12$所需的论证更少：它是素数$p \equiv 2 \pmod 3$所占的比例，由狄利克雷定理的强形式可知，这类素数占所有素数的一半。

::: figure fig:ramk-shapes {fig=t2-ramk-shapes width=0.9}
三个图形在$\mathbb{Q}(\sqrt[3]{2})$中从$5$到$X$的素数中的份额，对于$X$至$10000$。虚线表示$\frac12$、$\frac13$和$\frac16$。右侧是每条曲线的$p$的因式分解，其中$\mathfrak{p}$和$\mathfrak{q}$的范数分别为$p$和$p^2$。
:::

## 没有同余条件能决定

对二次域，$p$的形状只取决于$p$模$\lvert d_K \rvert$，第八章已证明这一点。对$K = \mathbb{Q}(\sqrt[3]{2})$，却不存在这样的数。

::: proposition prop:ramk-no-congruence (在非阿贝尔域中，完全分裂不是由同余条件决定的) {lean="none: the proof uses the density theorem of Chebotarev, which Mathlib does not have"}
设$K$为数域，$L$为其在$\mathbb{Q}$上的 Galois 闭包，并设$\operatorname{Gal}(L/\mathbb{Q})$非交换。则对每个$m \geq 1$，有无穷多素数$p \equiv 1 \pmod m$在$K$中完全分裂，也有无穷多素数$p \equiv 1 \pmod m$不完全分裂。
:::

::: proof
我们使用切博塔列夫定理。设$M = L(\zeta_m)$是$\mathbb{Q}$的伽罗瓦扩张。若素数在$M$中不分歧，且其弗罗贝尼乌斯元为$1$，则它在$M$中完全分裂。因此它在$K$和$\mathbb{Q}(\zeta_m)$中也完全分裂；由@thm:ramk-cyclotomic可知它模$m$同余于$1$。这样的素数有无穷多个。这里和下文中，我们略去整除$m$的有限多个素数。

域$L$不包含于$\mathbb{Q}(\zeta_m)$中，否则$\operatorname{Gal}(L/\mathbb{Q})$会是阿贝尔群的商群。所以$M \neq \mathbb{Q}(\zeta_m)$，且$\operatorname{Gal}(M/\mathbb{Q}(\zeta_m))$中存在$\sigma \neq 1$。有无穷多个素数$p$，其弗罗贝尼乌斯类为$\sigma$。$\sigma$的类位于正规子群$\operatorname{Gal}(M/\mathbb{Q}(\zeta_m))$中，所以$p \equiv 1 \pmod m$。由$\sigma \neq 1$和$M = L(\zeta_m)$，$\sigma$在$L$上的限制不是$1$。所以$p$在$L$中不完全分裂；再由@prop:ramk-split-subfield，它在$K$中也不完全分裂。
:::

所以第1节中的数对$19$和$109$，对每个模数都有无穷多个同类数对。完整的结论是：在$K$中完全分裂的素数恰好能由同余条件刻画，当且仅当$K$的伽罗瓦闭包在$\mathbb{Q}$上是阿贝尔扩张。文章[@wyman1972]用许多例子说明了这一点。一个方向是@prop:ramk-no-congruence。另一个方向用到克罗内克-韦伯定理（A5，@thm:cycl-kronecker-weber），它说明每个阿贝尔域都包含在某个$\mathbb{Q}(\zeta_m)$中。

对$\sqrt[3]{2}$存在一个规则，但属于另一种类型。例如：$x^3 \equiv 2 \pmod p$模素数$p \equiv 1 \pmod 3$有三个解，当且仅当存在整数$a$和$b$使$p = a^2 + 27b^2$成立[@cox2013]。所以$31 = 4 + 27$和$43 = 16 + 27$各有三个解。在类域论中，这一点重新变成同余条件，不过是用$\mathbb{Q}(\omega)$的理想代替整数。

::: check chk:ramk-shapes
1. 在长期运行中，一个素数在某个次数为$n$且其伽罗瓦闭包群为$S_n$的域$K$中完全分裂的频率是多少？
2. $x^3 - 3x + 1$的一个根的域在$\mathbb{Q}$上是伽罗瓦扩张，且$d_K = 81$。对于不分歧的素数，会出现哪些形状，各占多大比例？
3. 将$109$和$127$写成$a^2 + 27b^2$的形式。
:::
