---
title: 度数
---

第2.1节中的四个映射几乎对每个值都取相同的次数。本节说明，只要把原像按重数计算，每个紧致曲面之间的非常数全纯映射也有同样的性质。

## 重数

本节中$X$和$Y$是黎曼面，$f \colon X \to Y$是非常数全纯映射。由@thm:rsurf-local-normal-form知，每个点$p \in X$有一个坐标图$z$，使$z(p) = 0$；并且$f(p)$有一个坐标图$w$，使$w(f(p)) = 0$；从而对某个整数$k \ge 1$，在$p$附近有$w \circ f = z^k$。

::: definition def:brc-multiplicity (重数)
设$p \in X$，并设$z$和$w$分别是$p$和$f(p)$处消失的坐标图。函数$w \circ f$在$p$处（以坐标图$z$表示）的零点阶$k \ge 1$，就是$f$在$p$处的重数。记作$e_p$，或$e_p(f)$，也称为$f$在$p$处的**分歧指数**。
:::

::: lean def:brc-multiplicity
:::

重数不依赖于坐标图。在$p$处的另一个坐标图是$\varphi(z)$，满足$\varphi(0) = 0$和$\varphi'(0) \ne 0$；在$f(p)$处的另一个坐标图是$\psi(w)$，满足$\psi(0) = 0$和$\psi'(0) \ne 0$。这两种换图都不改变零点的阶。设$f$是$X$上的亚纯函数，如@prop:rsurf-meromorphic-maps那样看作到$\mathbb{P}^1$的映射。那么当$f(p) \ne \infty$时，$e_p$是$f - f(p)$在$p$处零点的阶；当$f(p) = \infty$时，它是极点的阶。若$g \colon Y \to Z$是另一个非常数全纯映射，则复合时零点的阶相乘，因此
$$ e_p(g \circ f) = e_{f(p)}(g) \, e_p(f) . $$ {#eq:brc-multiplicity-chain}

::: definition def:brc-branch-point (分叉点与分支点)
满足$e_p \ge 2$的点$p \in X$是$f$的**分歧点**，它的像$f(p)$是$f$的**分支点**。
:::

::: lean def:brc-branch-point
:::

在标准形式$w = z^k$下，当$z \ne 0$时导数$k z^{k-1}$不为$0$，所以除$p$外，$p$附近的每一点重数都为$1$。因此分歧点构成闭离散集，而紧致的$X$只有有限个分歧点。

## 次数

::: theorem thm:brc-degree (次数) {lean="none: Mathlib has no local normal form of a holomorphic map between Riemann surfaces and no degree of such a map"}
设$X$和$Y$为紧致黎曼面，设$f \colon X \to Y$为一个非常数全纯映射。

1. 对于每一个$q \in Y$，纤维$f^{-1}(q)$是有限的，且数量
$$ d_q = \sum_{p \in f^{-1}(q)} e_p $$ {#eq:brc-fibre-sum}
与$q$无关。
2. 若$g \colon Y \to Z$是到紧致黎曼面$Z$的非常数全纯映射，则$d(g \circ f) = d(g) \, d(f)$，其中$d$是第1部分中的次数。
:::

::: proof
1. 纤维$f^{-1}(q)$是闭的，因此是紧致的。由标准形式知它是离散的，因为$p$是$p$附近唯一满足$z^k = 0$的点。所以它是有限的，记为$\{ p_1, \dots, p_r \}$，其中$e_{p_i} = k_i$。取两两不相交的开邻域$U_i$包含$p_i$，并取坐标图$z_i$，使$f$成为$z_i \mapsto z_i^{k_i}$，其中$w$是$q$处的坐标图，且$w(q) = 0$。取足够小的$\delta > 0$，并把$U_i$缩小为圆盘$|z_i| < \delta^{1/k_i}$。于是$f$把每个$U_i$映到满足$|w| < \delta$的集合$V_0$上。

我们断言：存在$q$的邻域$V \subseteq V_0$，使得$f^{-1}(V) \subseteq U_1 \cup \dots \cup U_r$。否则，存在点$x_m \notin \bigcup U_i$满足$w(f(x_m)) \to 0$。集合$X \setminus \bigcup U_i$是紧的，所以$(x_m)$的某个子列收敛到$\bigcup U_i$之外的一点$x$，再由连续性得$f(x) = q$。这与$f^{-1}(q) \subseteq \bigcup U_i$矛盾。

设$q' \in V$，满足$q' \ne q$，并设$w(q') = c \ne 0$。在$U_i$中，方程$z_i^{k_i} = c$有$k_i$个解，且每个解处$k_i z_i^{k_i - 1} \ne 0$，所以每个解都是重数为$1$的点。由$f^{-1}(q') \subseteq \bigcup U_i$得$d_{q'} = k_1 + \dots + k_r = d_q$。因此$q \mapsto d_q$是局部常值的，又因为$Y$连通，所以它是常值的。

2. 由$f$和@eq:brc-multiplicity-chain的第1部分，$g \circ f$在$s \in Z$上的纤维给出
$$ \sum_{q \in g^{-1}(s)} \sum_{p \in f^{-1}(q)} e_q(g) \, e_p(f) = \sum_{q \in g^{-1}(s)} e_q(g) \, d(f) = d(g) \, d(f) . $$
:::

::: definition def:brc-degree (度数)
$d_q$的@thm:brc-degree是**全纯映射的次数**$f$，记作$\deg f$。
:::

::: lean def:brc-degree
:::

所以$f$对每一个$Y$的值恰好$\deg f$次取到，计重数；它对非分支点的值恰好$\deg f$次取到（@fig:brc-fibre-count）。对于在紧致$X$上的亚纯函数$f$，其在$\infty$处的纤维给出$\deg f$，即极点的个数（计重数）。在$0$处的纤维给出零点的个数，因此非常数亚纯函数在紧致曲面上的零点个数等于极点个数。

::: figure fig:brc-fibre-count {fig=g6-brc-fibre-count width=0.7}
一个次数为$3$的映射，画成$X$在$Y$上方。在$Y$的大多数点上，纤维有三个点。在分支点$q$处，两片相交于一点$p$，在那里$e_p = 2$，纤维为$\{ p, p' \}$，其中$e_p + e_{p'} = 2 + 1 = 3$。
:::

第2.1节中映射的次数分别为$n$、$2$、$2$和$d$，分歧点也在那里找出。

::: corollary cor:brc-simple-pole (一个单极点) {lean="none: the statement is about a map to the Riemann sphere, which Mathlib does not make a complex manifold"}
设$X$是紧致黎曼面，其上有一个亚纯函数$f$，恰好有一个极点，阶为$1$。那么$f \colon X \to \mathbb{P}^1$是双全纯映射。
:::

::: proof
$\infty$上的纤维给出$\deg f = 1$。所以每个纤维只有一个点$p$，且$e_p = 1$，从而$f$是双射。在标准形式下，$f$在每点附近是$z \mapsto z$，所以逆映射是全纯的。
:::

所以亏格$g \ge 1$的紧致曲面没有只有一个单极点的亚纯函数，因为$\mathbb{P}^1$的亏格是$0$。对环面来说，这就是N5中的@cor:ell-no-order-one。

## 有理函数

由@prop:rsurf-sphere-functions，$\mathbb{P}^1$上的亚纯函数就是有理函数。我们写成$f = p/q$，其中多项式$p$和$q$没有公共根，且$q \ne 0$。

::: proposition prop:brc-rational-degree (有理函数的次数) {lean="none: a rational function is a map of the Riemann sphere to itself, and Mathlib does not make the sphere a complex manifold"}
设$f = p/q$是一个非常数的最简有理函数。则$f \colon \mathbb{P}^1 \to \mathbb{P}^1$的次数为$\max(\deg p, \deg q)$。
:::

::: proof
数一数$0$上的纤维。若对$a \in \mathbb{C}$有$p(a) = 0$，则$q(a) \ne 0$，所以$f$在$a$处有一个零点，其阶与$p$相同。这些零点总共贡献$\deg p$。在$\infty$处，用坐标图$u = 1/z$，
$$ f(1/u) = u^{\deg q - \deg p} \, \frac{a_0 + a_1 u + \dots}{b_0 + b_1 u + \dots} , $$
其中$a_0$和$b_0$是$p$和$q$的首项系数。所以若$\deg q > \deg p$成立，则$f$在$\infty$处有$\deg q - \deg p$阶零点，否则为$f(\infty) \ne 0$。总和是$\deg p + \max(0, \deg q - \deg p) = \max(\deg p, \deg q)$。
:::

莫比乌斯变换是次数为$1$的有理函数，因此它们是$\mathbb{P}^1$的自同构，如@thm:rsurf-automorphisms所示。

::: check chk:brc-degree
1. 求$f(z) = z^2 + 1/z^2$作为$\mathbb{P}^1$上映射的分歧点及其重数，并验证过$\infty$的纤维给出$\deg f = 4$。
2. 使用@eq:brc-multiplicity-chain求$e_0$的$z \mapsto (z^2)^3$，并与次数进行比较。
3. 设$f$是定义在环面$\mathbb{C}/\Lambda$上的非常数亚纯函数。为何$f$至少有两个极点（计入重数）？
:::
