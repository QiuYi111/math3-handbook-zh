---
title: 在黎曼面上的函数
---

坐标图把黎曼曲面上一小块上的函数变成$\mathbb{C}$的开集上的函数。全纯过渡映射保持的性质，就可以在任何坐标图中读取。本节推广全纯函数、亚纯函数、恒等定理和最大值原理，并求出$\mathbb{P}^1$上以及环面上的所有亚纯函数。

## 解析函数与亚纯函数

::: definition def:rsurf-meromorphic (解析函数与亚纯函数)
设$X$是黎曼面，$W \subseteq X$是它的开集。如果对$X$的每个坐标卡$\varphi \colon U \to V$，$f \circ \varphi^{-1}$都在$\varphi(U \cap W)$上全纯，就称函数$f \colon W \to \mathbb{C}$是*全纯的*。设$P \subseteq X$是$X$中不含极限点的集合。**黎曼面上的亚纯函数**$X$是$X \setminus P$上的全纯函数$f$，满足：对每个$p \in P$以及在$p$处的每个坐标卡$\varphi$，$f \circ \varphi^{-1}$都在$\varphi(p)$有极点。$P$中的点就是$f$的极点。
:::

::: lean def:rsurf-meromorphic
:::

只需检验一个图册中的坐标图。如果$\psi$是另一个坐标图，那么在每一点附近$f \circ \psi^{-1} = (f \circ \varphi^{-1}) \circ (\varphi \circ \psi^{-1})$，而过渡映射是全纯的。同理，在一个坐标图中是极点，在每个坐标图中都是极点。函数$f$是亚纯的，当且仅当每一点都有一个坐标图，使得$f$在该坐标图中按N5（@def:laur-meromorphic）的意义是亚纯函数。极点是@thm:laur-pole-order所指的有$|f(x)| \to \infty$当$x \to p$的点。

设$f$在$p$附近亚纯，$z$为以$p$为中心的坐标图。则在$p$附近，$f$有洛朗级数$f = \sum_{n \ge m} c_n z^n$，其中$c_m \neq 0$除非$f$在$p$附近恒为$0$。$f$在$p$处的阶为
$$ \operatorname{ord}_p f = m , $$ {#eq:rsurf-order}
带有$\operatorname{ord}_p 0 = \infty$。若$m > 0$，则$f$在$p$处有$m$阶零点（@def:cif-order-of-zero）。若$m < 0$，则它有$-m$阶极点（@def:laur-order）。阶数不依赖于坐标图。设$w$是以$p$为中心的另一个坐标图，满足$z = h(w)$在$p$附近成立。则$h(0) = 0$且$h'(0) \neq 0$，所以$h(w) = w k(w)$且$k(0) \neq 0$。记$f = z^m g(z)$且$g(0) \neq 0$。在坐标图$w$中，$f = w^m k(w)^m g(h(w))$，且最后两个因子在$0$处不为零。所以$w$中的阶也是$m$。对于两个函数，$\operatorname{ord}_p (fg) = \operatorname{ord}_p f + \operatorname{ord}_p g$，因为首项相乘。

## 解析函数的恒等定理与最大值原理

::: proposition prop:rsurf-identity (恒等定理)
设$X$为一个黎曼面，且$f$与$g$在$X$上全纯。若$f = g$在一个具有$X$内极限点的集合$E \subseteq X$上成立，则$f = g$在$X$上成立。
:::

::: proof
设$A$为满足以下条件的点$x \in X$的集合：在$x$的一个邻域上有$f = g$。由定义可知它是开集。设$a$是$E$的一个聚点，并取$a$处到圆盘上的坐标卡$\varphi \colon U \to D$。函数$f \circ \varphi^{-1}$和$g \circ \varphi^{-1}$在$\varphi(a)$为其聚点的$\varphi(E \cap U)$上一致。因此由@thm:cif-identity可知它们在$D$上一致，且$a \in A$。设$x$位于$A$的闭包中，并取$x$处到圆盘上的坐标卡$\psi \colon U' \to D'$。集合$A \cap U'$是开的且非空，因此这两个函数在$D'$的一个开集上一致，并由@thm:cif-identity在整个$D'$上一致。所以$x \in A$，且$A$是闭集。由于$X$连通且$A$非空，有$A = X$。
:::

::: lean prop:rsurf-identity
:::

所以，不是$0$的全纯函数的零点在$X$内没有极限点。对亚纯函数也一样：在$X$去掉极点后的集合上应用它，该集合连通，因为极点是孤立的。因此，若$f$是亚纯函数且不是$0$，则$1/f$是亚纯函数，其极点在$f$的零点处。在$X$上的亚纯函数构成一个域，其中包含全纯函数。

::: theorem thm:rsurf-compact-constant (紧致曲面上的全纯函数)
设$X$为一个紧致黎曼面。在$X$上的每一个全纯函数都是常数。
:::

::: proof
设$f$在$X$上是全纯的。连续函数$|f|$在紧集$X$上取得最大值，位于点$p$。取点$p$处的一个坐标图$\varphi \colon U \to D$，映射到一个圆盘上。则$|f \circ \varphi^{-1}|$在$\varphi(p)$处取得最大值，因此由最大模原理（@thm:cif-maximum-modulus），$f \circ \varphi^{-1}$在$D$上为常数。所以$f = f(p)$在开集$U$上成立，且$f = f(p)$在$X$上成立，由@prop:rsurf-identity。
:::

::: lean thm:rsurf-compact-constant
:::

紧曲面$X$上的亚纯函数只有有限个极点，因为紧空间中没有极限点的集合是有限集。由@thm:rsurf-compact-constant，没有极点的亚纯函数是常函数。因此，两个亚纯函数如果在某些坐标卡中有相同的极点、且主部相同，它们就只相差一个常数。紧曲面是否存在非恒定亚纯函数，这是个困难的问题。第二部分会回答它。

## 球体与环面

::: proposition prop:rsurf-sphere-functions (球面上的亚纯函数) {lean="none: Mathlib does not make the Riemann sphere a complex manifold"}
$\mathbb{P}^1$上的亚纯函数是有理函数。若$f = p/q$，其中多项式$p \ne 0$和$q$没有公共零点，则
$$ \operatorname{ord}_\infty f = \deg q - \deg p , \qquad \sum_{x \in \mathbb{P}^1} \operatorname{ord}_x f = 0 . $$ {#eq:rsurf-sphere-orders}
:::

::: proof
设$f$在$\mathbb{P}^1$上是亚纯的。它的极点只有有限个，所以对某个$R$，$f$在$|z| > R$上全纯。在$\infty$处的坐标图$w = 1/z$中，该函数是$f(1/w)$，它在$0$处有可去奇点或极点。所以$f$在扩充平面上按N5的意义是亚纯的，并由@thm:laur-rational可知它是有理函数。反之，有理函数在$\mathbb{C}$上是亚纯的，且$f(1/w)$是$w$的有理函数。对于$f = p/q$，
$$ f(1/w) = \frac{p(1/w)}{q(1/w)} = w^{\deg q - \deg p} \, \frac{w^{\deg p} p(1/w)}{w^{\deg q} q(1/w)} , $$
且最后一个商在$w = 0$处取值$a/b \ne 0$，其中$a$是$p$的首项系数，$b$是$q$的首项系数。这给出$\operatorname{ord}_\infty f$。在$\mathbb{C}$中，$p$的零点阶数之和为$\deg p$，$f$的极点（即$q$的零点）的阶数之和为$\deg q$。所以$\mathbb{C}$中的阶数之和为$\deg p - \deg q$，在$\mathbb{P}^1$上的和为$0$。
:::

例如，$f(z) = z^2/(z - 1)$在$0$处有二重零点，在$1$和$\infty$处各有单极点。所有阶数之和为$2 - 1 - 1 = 0$。

在环面$X = \mathbb{C}/\Lambda$上，商映射$\pi$是@ex:rsurf-torus的每个圆盘$D(a, \varepsilon)$上的坐标图的逆映射。所以$f \mapsto f \circ \pi$把$X$上的亚纯函数对应到$\mathbb{C}$上满足对一切$\omega \in \Lambda$都有$g(z + \omega) = g(z)$的亚纯函数$g$。这些就是@def:ell-elliptic-function中的椭圆函数。反之，椭圆函数$g$给出$X$上的函数$f([z]) = g(z)$，它在每个坐标图$\varphi_a$中就是$g$本身。例如，N5 中的 Weierstrass 函数$\wp$给出$X$上的一个亚纯函数，它在点$[0]$处有一个$2$阶极点。由@thm:rsurf-compact-constant可知，全纯的椭圆函数是常数；这是椭圆函数版的刘维尔第一定理。

::: check chk:rsurf-functions
1. 求$f(z) = (z^2 + 1)/z$在$\mathbb{P}^1$的每一点处的阶，并验证@eq:rsurf-sphere-orders。
2. 设$f$在$\mathbb{C}/\Lambda$去掉一点$p$后全纯，并在$p$处有$1$阶极点。沿一个满足$\Lambda$且各边不经过极点的平行四边形积分$f \circ \pi$，并证明这样的$f$不存在。
3. 证明单位圆盘上的全纯函数不必为常数，并说明@thm:rsurf-compact-constant中的哪一个假设不成立。
:::
