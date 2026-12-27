---
title: 无穷点
---

第一章在平面上添加了点$\infty$，得到了黎曼球面（@def:hol-riemann-sphere）。点$\infty$的邻域是大圆盘的外部。映射$w = 1/z$将其映射到关于$0$的一个小去心圆盘，如@fig:laur-infinity所示，这使我们能够对函数在$\infty$处的行为进行分类。

::: figure fig:laur-infinity {fig=n5-laur-infinity width=0.9}
(a) 半径$2$的圆盘的外部$|z| > 2$，其中有点$2.5$、$3i$和$-4 - 2i$。(b) 它在$w = 1/z$下的像$0 < |w| < 0.5$，其中有像点$0.4$、$-i/3$和$-0.2 + 0.1i$。远离$0$的点映到$0$附近的点，圆$|z| = 2$映到圆$|w| = 0.5$。
:::

## 无穷远处的奇点

::: definition def:laur-infinity (无穷处的奇点)
设$f$在某个$R \ge 0$的$\{ |z| > R \}$上全纯。则$f$在$\infty$处有孤立奇点。对$0 < |w| < 1/R$令$g(w) = f(1/w)$。当$g$在$0$处的奇点是可去奇点、阶为$m$的极点或本质奇点时，$f$在$\infty$处的奇点类型也分别相同。
:::

::: lean def:laur-infinity
:::

如果$f(z) = \sum_{n \in \mathbb{Z}} c_n z^n$是$|z| > R$上的洛朗级数，则$g(w) = \sum_n c_n w^{-n}$，且$g$在$0$处的主部来自满足$n \ge 1$的项。因此两部分的角色互换了。$f$在$\infty$处的主部是$\sum_{n \ge 1} c_n z^n$，即正幂部分。当对所有$n \ge 1$都有$c_n = 0$时，点$\infty$是可去奇点；由@thm:laur-riemann-removable可知，这恰好发生在$f$对大的$|z|$有界时。于是$f(z) \to c_0$当$z \to \infty$，我们令$f(\infty) = c_0$。

::: example ex:laur-at-infinity (三个函数在$\infty$处的行为)
1. 函数$\frac{z}{z - 1} = \frac{1}{1 - 1/z} = 1 + z^{-1} + z^{-2} + \cdots$在$|z| > 1$上于$\infty$处有可去奇点，其值取为$1$。
2. 次数为$m \ge 1$的多项式在$\infty$处有阶为$m$的极点。
3. 函数$e^z = \sum_n z^n/n!$在$\infty$处有本质奇点，因为其在该点的主部有无穷多项。
:::

## 整函数

整函数的泰勒级数$f(z) = \sum_{n \ge 0} a_n z^n$在整个平面上收敛（@thm:cif-analytic）。它也是$|z| > 0$上的洛朗级数。因此$f$在$\infty$处的主部是$\sum_{n \ge 1} a_n z^n$，三种情况直接给出以下定理。

::: theorem thm:laur-entire-polynomial (无穷远处的整函数) {lean="none: needs the growth of an entire function at infinity from its order at the inverse point; the proof is long"}
设$f$是整函数。

1. $\infty$是函数$f$的可去奇点，当且仅当$f$是常数。
2. $\infty$是$f$的阶为$m$的极点，当且仅当$f$是次数为$m$的多项式。
3. 在所有其他情况下，$\infty$是$f$的本质奇点。
:::

第一部分加上@thm:laur-riemann-removable，就是再次得到刘维尔定理。由@thm:laur-casorati-weierstrass可知，非多项式的非常数整函数在每个集合$\{ |z| > R \}$上都接近每个复数。例如，$e^z$在所有整数$k$对应的点$\operatorname{Log} w + 2\pi i k$处取值$w \neq 0$，而这些整数趋于$\infty$。

## 球面上的亚纯函数

当一个函数 $f$ 在 $\hat{\mathbb{C}}$ 上是亚纯的，当且仅当它在 $\mathbb{C}$ 上是亚纯的，在某个集合 $\{ |z| > R \}$ 上是全纯的，并且在 $\infty$ 处具有可去奇点或极点时，该函数属于此类。一个有理函数 $P/Q$ 就属于这种情况。它在 $\mathbb{C}$ 处的极点位于 $Q$ 的零点之中，且在 $\infty$ 处，若该数为正，则具有阶数为 $\deg P - \deg Q$ 的极点；否则具有可去奇点。反之亦然，这是本节的主要结果。

::: theorem thm:laur-rational (球面上的亚纯函数是有理函数) {lean="none: rests on thm:laur-entire-polynomial"}
设$f$在$\hat{\mathbb{C}}$上亚纯。则$f$是有理函数。更确切地说，设$a_1, \dots, a_k$是$f$在$\mathbb{C}$内的极点，$P_j$是$f$在$a_j$处的主部，$P_\infty$是$f$在$\infty$处的主部。则存在常数$c$，使得
$$ f(z) = c + P_\infty(z) + \sum_{j = 1}^{k} P_j(z) . $$ {#eq:laur-rational}
:::

::: proof
选取$R$，使$f$在$\{ |z| > R \}$上全纯。函数$f$的极点位于紧圆盘$\bar D(0, R)$内，并且在$\mathbb{C}$中没有极限点。因此由波尔查诺-魏尔斯特拉斯定理可知，极点只有有限多个。每个$P_j$都是$1/(z - a_j)$的多项式，而$P_\infty$是$z$的多项式，因为这些奇点是极点或可去奇点。

设$h = f - P_\infty - \sum_j P_j$。在$a_j$附近，函数$f - P_j$有可去奇点，其余各项都是全纯的。因此$h$可以延拓成整函数。当$|z|$很大时，每个$P_j(z)$趋于$0$；而$f - P_\infty$在$\infty$处有可去奇点，因此在那里有界。所以存在$R'$，使$h$在$\{ |z| > R' \}$上有界；由连续性，它在紧圆盘$\bar D(0, R')$上也有界。由@thm:cif-liouville，$h$是常数$c$。
:::

用第一章的语言，在$\hat{\mathbb{C}}$上亚纯的函数是从黎曼球面到自身的连续映射，在极点处取值为$\infty$。这个定理说明，有理函数是在坐标卡$z$和$1/z$的意义下处处全纯的唯一一类映射。

::: check chk:laur-infinity
1. 判定$\frac{z^3 + 1}{z - 2}$、$\sin z$和$e^{1/z}$在$\infty$处的奇点类型。
2. 设$f$是整函数，且对$|z| \ge 1$有$|f(z)| \le 5 |z|^3$。利用@thm:laur-entire-polynomial证明$f$是次数不超过$3$的多项式。
3. 求$\frac{z^3}{z^2 - 1}$在$\infty$处的主部。
:::
