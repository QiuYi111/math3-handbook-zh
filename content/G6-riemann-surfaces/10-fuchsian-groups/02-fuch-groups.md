---
title: 富克斯群
---

覆叠$\mathbb{D} \to X$的群作用没有不动点。铺砌的群也可能含有多边形的旋转，因此现在我们允许不动点。我们在$H$中工作，并写作
$$ \operatorname{PSL}(2, \mathbb{R}) = \operatorname{SL}(2, \mathbb{R}) / \{ \pm I \} \cong \operatorname{Aut}(H) , $$
其中$\pm M$表示映射$z \mapsto \frac{az + b}{cz + d}$（@prop:conf-half-plane-automorphisms）。当$z = x + iy$时，我们常用
$$ \operatorname{Im}(Mz) = \frac{\operatorname{Im} z}{|cz + d|^2} . $$ {#eq:fuch-imaginary-part}

## 三种类型的自同构

由@thm:conf-types，莫比乌斯变换根据其迹分为抛物型、椭圆型、双曲型或斜航型。这里的矩阵是实的，所以最后一种类型不会出现。

::: proposition prop:fuch-trace-types ($H$中的类型) {lean="none: Lean proves only that the trace sorts the matrices into the elliptic, parabolic and hyperbolic types of Mathlib; the fixed points, the rotation and the normal forms are missing"}
设$T \neq 1$属于$\operatorname{PSL}(2, \mathbb{R})$，其迹为$\pm \tau$。
1. 若$|\tau| < 2$，则$T$是椭圆型的。它在$H$中恰有一个不动点$p$。在以$w(p) = 0$为原点的圆盘坐标$w$下，它是旋转$w \mapsto e^{i \theta} w$。
2. 若$|\tau| = 2$，则$T$是抛物型的。它在无穷远处恰有一个不动点，在$H$中没有不动点，并且在$\operatorname{PSL}(2, \mathbb{R})$中与$z \mapsto z + 1$或$z \mapsto z - 1$共轭。
3. 若$|\tau| > 2$，则$T$是双曲型的。它在无穷远处恰有两个不动点，在$H$中没有不动点，并且与$z \mapsto \lambda z$共轭，其中$\lambda > 1$，$\sqrt{\lambda} + 1/\sqrt{\lambda} = |\tau|$。
:::

::: proof
不动点是方程$cz^2 + (d - a) z - b = 0$的解；当$c = 0$时，$z = \infty$也是一个解。判别式为$(d - a)^2 + 4bc = \tau^2 - 4$。因此，不动点可能是：两个共轭点，一个实的不动点或无穷远点，或者两个这样的点。

第一种情形：设$w = \frac{z - p}{z - \bar{p}}$。则$T$成为$\mathbb{D}$的自同构，并且固定$0$，所以它是旋转（@thm:conf-disc-automorphisms）。第二种情形：$\operatorname{PSL}(2, \mathbb{R})$中的一个元素把不动点移到$\infty$。于是$T(z) = \lambda z + b$，且$\lambda = 1$，因为$\infty$是唯一的不动点。取映射$z \mapsto \mu z$，它满足$\mu > 0$，就得到$b = \pm 1$。第三种情形：把不动点移到$0$和$\infty$，必要时用$- 1/z$交换它们。于是$T(z) = \lambda z$，其中$\lambda > 1$，其矩阵的元素为$\sqrt{\lambda}$和$1/\sqrt{\lambda}$。
:::

例如，$z \mapsto 2z$是双曲型的，$z \mapsto z + 1$是抛物型的，$z \mapsto - 1/z$是椭圆型的，其不动点为$i$，且$\theta = \pi$。@fig:fuch-types展示了点的运动。

::: figure fig:fuch-types {fig=g6-fuch-types width=1.0}
从$H$中一点$z$出发的点列$T^n(z)$。(a)椭圆型：各点位于绕不动点的双曲圆上，这里$T^6 = 1$。(b)抛物型：$T(z) = z + 1$沿水平线移动。(c)双曲型：$T(z) = \frac{3}{2} z$沿从$0$出发的射线移动，远离$0$，趋向$\infty$。
:::

## 离散群

::: definition def:fuch-fuchsian (富克斯群)
一个**弗uchs群**是子群$\Gamma$ of $\operatorname{PSL}(2, \mathbb{R})$，且是离散的：存在$W$在$\{ I, - I \}$中的邻域，使得$\operatorname{SL}(2, \mathbb{R}) \subset \mathbb{R}^4$中没有$\pm M \neq 1$在$\Gamma$中的矩阵属于$W$。$\Gamma$中椭圆元素在$H$的不动点称为该弗uchs群的**椭圆点**$\Gamma$。其稳定子群$\Gamma_p$的元素个数称为它的*阶*。
:::

::: lean def:fuch-fuchsian
:::

由$C(z) = \frac{z - i}{z + i}$可知，相同结论也适用于$\mathbb{D}$的自同构群。

::: theorem thm:fuch-discrete (离散群按真不连续方式作用) {lean="none: Lean proves only that a discrete group acts properly discontinuously; the converse and the statements on stabilizers and discs are missing"}
设$\Gamma$是$\operatorname{PSL}(2, \mathbb{R})$的一个子群。则$\Gamma$是离散的，当且仅当对于每一个紧致的$K \subset H$，仅有有限个$g \in \Gamma$满足$gK \cap K \neq \varnothing$。在此情况下：
1. 每个满足$p \in H$的稳定子$\Gamma_p$都是有限循环群；
2. 每一点$p \in H$都有任意小的开圆盘$U$，使得：当$g \in \Gamma_p$时$gU = U$，而对其他$g \in \Gamma$有$gU \cap U = \varnothing$。
:::

::: proof
设$K$是紧集，其中$|z| \leq R$和$\operatorname{Im} z \geq \varepsilon > 0$位于$K$上。设$M$是一个矩阵，具有$z \in K$和$Mz \in K$。由@eq:fuch-imaginary-part$|cz + d|^2 \leq R/\varepsilon$可知，$|az + b| = |Mz| \, |cz + d|$也是有界的。虚部$c \operatorname{Im} z$和$a \operatorname{Im} z$是有界的，因此$a$和$c$是有界的，进而$b$和$d$也有界。所以所有这些$M$都位于$\mathbb{R}^4$中的一个有界集合内。

设$\Gamma$是离散的，并假设有无穷多个$g$满足$gK \cap K \neq \varnothing$。它们的矩阵有一个收敛序列$M_n \to M$，其中$\pm M_n$互不相同，且$\det M = 1$。于是$M_n^{-1} M_{n+1} \to I$，而这些元素都不是$1$。这与离散性矛盾。

设$\Gamma$满足紧集上的条件。若$\Gamma$不是离散的，则存在无穷多个不同的$g_n \in \Gamma$，其矩阵为$M_n \to I$。于是$g_n i \to i$。因此$g_n K$在以$i$为中心的闭圆盘$K$上对所有充分大的$n$满足$K$，产生矛盾。

1. 由$K = \{ p \}$可知，$\Gamma_p$是有限的。在圆盘坐标$w$中，于$p$处是一个有限的旋转群$w \mapsto \zeta w$。若它有$m$个元素，则数$\zeta$是$m$次单位根。
2. 设$K$是以$p$为中心的闭合双曲盘。仅有有限个$g \notin \Gamma_p$满足$gK \cap K \neq \varnothing$。对这些$g$，取一个半径$r$小于$K$，且满足$2r < d(p, gp)$。以该半径构成的开盘$U$对所有$g \notin \Gamma_p$满足$gU \cap U = \varnothing$，且$\Gamma_p$保持这一性质。
:::

椭圆点在$H$中没有极限点，每个轨道是$H$中没有极限点的闭集。轨道在无穷远处不一定离散。如果$\Gamma$中没有椭圆元素，则第2部分说明$\Gamma$的作用是覆叠空间作用（@def:covr-action）。反之，设$\Gamma$对$H$作覆叠空间作用，且$V$是$i$的一个邻域，其像互不相交。若$\Gamma$不是离散的，则存在$g_n \neq 1$使得$g_n i \in V$成立。因此由@thm:unfm-quotients可知，每个双曲黎曼面都是由不含椭圆元素的菲克森群作用得到的商面$H/\Gamma$。第10.6节表明，每个这样的商面都是一个黎曼面。

## 例

::: example ex:fuch-modular-groups (模群及其子群)
具有整数元素的矩阵构成$\mathbb{R}^4$的一个离散子集。因此，模群的像$\Gamma(1) = \operatorname{PSL}(2, \mathbb{Z})$是 Fuchs 群，其每个子群也是 Fuchs 群。对$N \geq 1$令
$$ \Gamma_0(N) = \{ M \in \operatorname{SL}_2(\mathbb{Z}) : c \equiv 0 \bmod N \} , \qquad \Gamma(N) = \{ M \in \operatorname{SL}_2(\mathbb{Z}) : M \equiv I \bmod N \} . $$
它们是矩阵群。当它们作用于$H$时，我们在$\operatorname{PSL}(2, \mathbb{Z})$中用相同的名称表示它们的像。这关系到指数。矩阵$- I$属于$\Gamma_0(N)$，因此$\Gamma_0(N)$的指数对矩阵和映射是相同的。但$- I \notin \Gamma(N)$对$N \geq 3$成立，所以映射的指数是矩阵指数的一半。对素数$p$，群$\operatorname{SL}_2(\mathbb{F}_p)$有$p (p^2 - 1)$个元素。它由$\begin{pmatrix} 1 & t \\ 0 & 1 \end{pmatrix}$和$\begin{pmatrix} 1 & 0 \\ t & 1 \end{pmatrix}$生成，因此约化映射$\operatorname{SL}_2(\mathbb{Z}) \to \operatorname{SL}_2(\mathbb{F}_p)$是满射。所以$\Gamma(p)$在$\operatorname{PSL}(2, \mathbb{Z})$中的指数为$\frac{p(p^2 - 1)}{2}$（$p \geq 3$），且
$$ \operatorname{PSL}(2, \mathbb{Z}) / \Gamma(7) \cong \operatorname{PSL}(2, \mathbb{F}_7) $$ {#eq:fuch-level-seven}
有$168$个元素。由@prop:fuch-trace-types可知，$\operatorname{PSL}(2, \mathbb{Z})$的椭圆元素的迹为$0$或$\pm 1$。矩阵$M \equiv \pm I \bmod 7$的迹为$\pm 2 \bmod 7$。因此$\Gamma(7)$没有椭圆元素。
:::

第10.1节中的八边形群是第二个例子。它是否离散可从铺砌中看出。一般来说，仅由生成元很难看出一个群是否离散。例如，旋转角不是$2\pi$的有理倍数的旋转会生成一个非离散群。

::: check chk:fuch-groups
1. $z \mapsto \frac{2z + 1}{z + 1}$属于哪种类型？求它的不动点。
2. 对哪些$\lambda > 0$，$z \mapsto z + 1$和$z \mapsto \lambda z$生成 Fuchs 群？
3. 证明阿贝尔群$\{ z \mapsto z + b : b \in \mathbb{Q} \}$不是费许群。
:::
