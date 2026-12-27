---
title: 逐点界与一致界
---

从现在起，$K$是紧致度量空间，$C(K)$是$K$上的连续实值函数构成的巴拿赫空间，其最大范数为$\lVert f \rVert_\infty = \max_{x \in K} |f(x)|$（@thm:nsp-ck-banach）。$C(K)$的有界集是指这样一个函数族：其所有函数的所有取值都有一个上界。一个较弱的条件是只要求在每个点处有界。

::: definition def:asc-pointwise-bounded (逐点有界族)
一个定义在集合 $X$ 上的实值函数族 $\mathcal{F}$ 被称为**逐点有界**，当且仅当 $\sup_{f \in \mathcal{F}} |f(x)| < \infty$ 对每个 $x \in X$ 成立。它被称为**一致有界**，当且仅当 $\sup_{f \in \mathcal{F}} \sup_{x \in X} |f(x)| < \infty$。
:::

::: lean def:asc-pointwise-bounded
:::

$C(K)$的一个子集一致有界，当且仅当它作为赋范空间$C(K)$中的集合是有界的。一致有界的族是逐点有界的。反过来不成立，即使在$[0, 1]$上也不成立。

::: example ex:asc-pointwise-not-uniform (逐点界而无统一界)
对$n \ge 1$，设$f_n$为$[0, 1]$上的帐篷函数：它在$(\tfrac1{2n}, \tfrac1n)$之外取值为$0$，在中点$\tfrac{3}{4n}$处取值为$n$。在$x = 0$处，所有函数值都是$0$。在$x > 0$处，只有满足$\tfrac{1}{2n} < x$和$x < \tfrac1n$的$n$才取不为$0$的值，而且这样的$n$至多有有限多个。因此这个族逐点有界。但$\lVert f_n \rVert_\infty = n$，所以它不是一致有界的。它在$0$处不等度连续：对每个$\delta > 0$和每个$n > 1/\delta$，点$\tfrac{3}{4n}$与$0$的距离小于$\delta$，而$f_n$在这两点之间的变化量至少为$n \ge 1$。
:::

帐篷越高，就越陡。在紧致空间上，等度连续性排除了这种情况，逐点有界就变成了一致有界。

::: proposition prop:asc-uniform-bound (等度连续族是有界的)
设$\mathcal{F} \subseteq C(K)$等度连续且逐点有界。则$\mathcal{F}$是一致有界的。
:::

::: proof
由@thm:asc-uniform-equicontinuity，该族一致等度连续。在@eq:asc-uniformly-equicontinuous中取$\varepsilon = 1$时的$\delta$。紧致空间$K$完全有界，因此存在有限$\delta$-网$x_1, \dots, x_m$（@def:cpt-epsilon-net）。令$M_i = \sup_{f \in \mathcal{F}} |f(x_i)|$；由于该族逐点有界，这个数是有限的。对$x \in K$，选取$i$满足$d(x, x_i) < \delta$。于是对每个$f \in \mathcal{F}$，
$$ |f(x)| \le |f(x_i)| + |f(x) - f(x_i)| < \max(M_1, \dots, M_m) + 1 . $$
:::

::: lean prop:asc-uniform-bound
:::

等度连续性将有限点上的界推广到整个$K$，而@sec:asc-theorem则运用了相同的思想来讨论收敛性。

关于$K$和$\mathcal{F}$的两个假设都是必要的。函数$f_n(x) = \min(x, n)$在$[0, \infty)$上的斜率不超过$1$，所以它们构成一致等度连续族。在每个$x$处，它们都被$x$所界住。然而$\sup_x f_n(x) = n$，所以没有单个常数能界住它们全体。这里空间$[0, \infty)$不是紧致的。

## 再论奥斯古德定理

@prop:baire-osgood对完备空间上逐点有界的任何连续函数族，给出了在某个球上的界。它来自贝尔纲定理，但对那个球之外没有控制。@prop:asc-uniform-bound给出了在整个$K$上的界，但它要求等度连续性；这是一个强假设，只对特殊的族成立，例如微分方程的解。

## 等度连续族的闭包

下一节的定理涉及$C(K)$的闭集。

::: lemma lem:asc-closure (闭包保持等度连续性)
设$\mathcal{F}$是度量空间$X$上的实值函数族，设$\overline{\mathcal{F}}$是属于$g \colon X \to \mathbb{R}$的所有函数构成的集合，这些函数是$\mathcal{F}$中序列的逐点极限。若$\mathcal{F}$在$x_0$处等度连续，或是一致等度连续，则$\overline{\mathcal{F}}$也等度连续，且对每个$\varepsilon$具有相同的$\delta$。若$\mathcal{F}$逐点有界，则$\overline{\mathcal{F}}$也逐点有界。特别地，$C(K)$中一个等度连续且逐点有界的集合的闭包仍是等度连续且逐点有界的。
:::

::: proof
设$g = \lim f_n$在$f_n \in \mathcal{F}$处逐点成立。设$\varepsilon > 0$，且设$\delta$在$x_0$处作为族$\mathcal{F}$的$\varepsilon/2$。若$d(x, x_0) < \delta$，则对所有$n$有$|f_n(x) - f_n(x_0)| < \varepsilon/2$，取极限得$|g(x) - g(x_0)| \le \varepsilon/2 < \varepsilon$。同样的论证适用于一致条件。界$|f_n(x)| \le \sup_{f \in \mathcal{F}} |f(x)|$也在取极限后成立。一致收敛蕴含逐点收敛，因此$C(K)$中的闭包包含于$\overline{\mathcal{F}}$中。
:::

::: check chk:asc-bounded
1. $\{ f_n(x) = \sin(nx) \}$ 在$[0, \pi]$ 上逐点有界吗？一致有界吗？
2. $\{ f_n(x) = n x \}$ 在$[0, 1]$ 上是否逐点有界？它是否在$0$ 处等度连续？
3. 在证明@prop:asc-uniform-bound时，为何不能直接使用$K$中每一点的逐点界？
:::
