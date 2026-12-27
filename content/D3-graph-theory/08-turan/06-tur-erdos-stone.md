---
title: Erdős–Stone 定理
---

对于$H = K_{r+1}$，极值数约为$(1 - \frac{1}{r}) \frac{n^2}{2}$；对于二部图$H$，极值数为$o(n^2)$。一个数就能决定所有图$H$的答案：它的色数。

## 定理

记$K_{r+1}(t)$为完全$(r+1)$部图，其中每一部分的大小都是$t$，即$T_{r+1}((r+1)t)$。它含有$\chi = r + 1$，是一个大图。

::: theorem thm:tur-erdos-stone (埃尔多斯-斯通定理) {lean="none: this library has only the form with a minimum degree, not the form with a number of edges"}
设$r \ge 1$、$t \ge 1$和$\varepsilon > 0$。存在一个$n_0$，使得任意具有$n \ge n_0$个顶点且至少有$\left(1 - \frac{1}{r} + \varepsilon\right) \frac{n^2}{2}$条边的图都包含$K_{r+1}(t)$。
:::

塔尔问题定理指出，$(1 - \frac{1}{r}) \frac{n^2}{2}$条边大约足以构成一个$K_{r+1}$。埃尔多斯-斯通定理指出，$\varepsilon n^2$条额外的边会形成一个放大版的$K_{r+1}$，其各个部分可以达到我们所希望的大小。我们在此不证明它。D7《极值组合数学》第二章通过@thm:tur-kst的精神来计算完全子图的数量。该书第五章则利用正则性引理给出了另一种证明。

::: theorem thm:tur-erdos-simonovits (Erdős 和 Simonovits) {lean="none: Mathlib has the Erdős-Stone-Simonovits theorem only as an asymptotic equivalence with the Turán density, without its explicit value"}
设$H$是一个至少包含一条边的图，且设$\chi(H) = r + 1$。则
$$ \operatorname{ex}(n, H) = \left(1 - \frac{1}{r} + o(1)\right) \frac{n^2}{2} . $$
:::

::: proof
Turán 图$T_r(n)$是$r$-可着色的，每一部分用一种颜色。它的每个子图也是$r$-可着色的，所以$T_r(n)$不含$H$。它含有$T_r(r \lfloor n/r \rfloor)$，于是结合@prop:tur-edge-count，
$$ \operatorname{ex}(n, H) \ge t_r(n) \ge \left(1 - \frac{1}{r}\right) \frac{(n - r)^2}{2} = \left(1 - \frac{1}{r} - o(1)\right) \frac{n^2}{2} . $$
对于上界，用$r + 1$种颜色给$H$着色。它的$|V(H)| = t$个顶点于是落在$r + 1$个大小至多为$t$的独立集中，所以$H$是$K_{r+1}(t)$的子图。由@thm:tur-erdos-stone，对每个$\varepsilon > 0$和所有足够大的$n$，有$(1 - \frac{1}{r} + \varepsilon) \frac{n^2}{2}$条边的图都含有$K_{r+1}(t)$，从而也含有$H$。所以对所有足够大的$n$，有$\operatorname{ex}(n, H) < (1 - \frac{1}{r} + \varepsilon) \frac{n^2}{2}$。
:::

## Turán 密度

比值$\operatorname{ex}(n, H) / \binom{n}{2}$是$n$个顶点的图中不含$H$所取到的最大边密度。它不随$n$增大而增大。取一个$n$个顶点、有$\operatorname{ex}(n, H)$条边且不含$H$的图$G$，逐个删去每个顶点。每条边在$n - 2$个$n$个图$G - v$中被保留，且每个$G - v$都不含$H$，因此$n \operatorname{ex}(n - 1, H) \ge (n - 2) \operatorname{ex}(n, H)$。两边除以$n(n-1)(n-2)/2$即得结论。所以下面的极限存在。

::: definition def:tur-turan-density (Turán 密度)
图$H$的**Turán 密度**是
$$ \pi(H) = \lim_{n \to \infty} \frac{\operatorname{ex}(n, H)}{\binom{n}{2}} . $$
:::

::: lean def:tur-turan-density
:::

由@thm:tur-erdos-simonovits，对每个有边的$H$，有$\pi(H) = 1 - \frac{1}{\chi(H) - 1}$。所以对二部图$H$，有$\pi(K_3) = \pi(C_5) = \pi(\text{Petersen graph}) = \frac{1}{2}$、$\pi(K_4) = \frac{2}{3}$和$\pi(H) = 0$。可取的密度只有$1 - 1/r$这些值。@fig:tur-erdos-stone展示了三种图的密度。

::: figure fig:tur-erdos-stone {fig=d3-tur-erdos-stone width=0.75}
密度$\operatorname{ex}(n, H)/\binom{n}{2}$，其中$4 \le n \le 40$。对于$K_4$和$K_3$，精确值$t_3(n)$和$\lfloor n^2/4 \rfloor$分别趋于极限$2/3$和$1/2$。对于$C_4$，曲线是@exr:tur-reiman的上界，点表示极性图$\operatorname{ER}_2$、$\operatorname{ER}_3$、$\operatorname{ER}_5$；两条曲线都趋于 0。
:::

该定理确定了所有非二部图$H$的$\operatorname{ex}(n, H)$的第一个阶。对于二部图$H$，它只说明$\operatorname{ex}(n, H) = o(n^2)$，而真正的阶是这一领域尚未解决的问题。Erdős 和 Simonovits 猜测：对每个二部图$H$，都存在有理数$\gamma \in [1, 2)$，使得$\operatorname{ex}(n, H) = \Theta(n^{\gamma})$。上一节已经表明，对$C_4$有$\gamma = 3/2$。

::: check chk:tur-erdos-stone
1. 求轮图$W_5$（一个 5-圈加一个与圈上各点都相连的顶点）和立方体$Q_3$的$\pi(H)$。
2. 使用@thm:tur-erdos-simonovits求$\lim_n \operatorname{ex}(n, K_{3,3,3}) / n^2$。
3. 画出一个图 $H$，包含 $\pi(H) = \pi(K_3)$，且不包含 $K_3$，不是 $K_3$。
:::
