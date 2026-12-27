---
title: 多项式映射
---

映射$t \mapsto (t^2 - 1, t^3 - t)$从直线映入@sec:avar-opening中的一条曲线，其坐标都是多项式。现在我们来研究任意两个仿射簇之间的这类映射，并证明它们与环同态是一回事。

## 映射与拉回

::: definition def:avar-polynomial-map (多项式映射与拉回)
设$X \subseteq \mathbb{A}^n$和$Y \subseteq \mathbb{A}^m$是仿射簇。簇间的**多项式映射**$\varphi : X \to Y$是形式如下的映射：
$$ \varphi(p) = (f_1(p), \dots, f_m(p)) , \qquad f_1, \dots, f_m \in k[X] , $$
使得对一切$p \in X$都有$\varphi(p) \in Y$。对$g \in k[Y]$，函数$\varphi^*g = g \circ \varphi$在$X$上称为沿$\varphi$的**函数拉回**。如果多项式映射的逆映射也是多项式映射，则称它为同构。
:::

::: lean def:avar-polynomial-map
:::

函数$\varphi^*g$是$p \mapsto g(f_1(p), \dots, f_m(p))$，即$f_i$中的多项式，因此属于$k[X]$。映射$\varphi^* : k[Y] \to k[X]$是$k$-代数同态，因为函数在每一点处逐点求和、求积时都成立。它方向相反（@fig:avar-pullback）：映射$\varphi$把点从$X$带到$Y$，而$\varphi^*$把函数从$Y$带到$X$。$Y$的坐标函数$y_1, \dots, y_m$的拉回是$\varphi^*y_i = f_i$。对于第二个多项式映射$\psi : Y \to Z$，
$$ (\psi \circ \varphi)^* = \varphi^* \circ \psi^* . $$ {#eq:avar-composition}

::: figure fig:avar-pullback {fig=g7-avar-pullback width=0.95}
从直线到结点三次曲线$C$的映射$\varphi(t) = (t^2 - 1, t^3 - t)$，以及$C$上的函数$g$。拉回$\varphi^*g$是直线上的函数，在$t$处的取值为$g(\varphi(t))$。点从左向右映射，而$\varphi^*$把函数从右向左映射。
:::

::: example ex:avar-first-maps (三个映射)
1. 映射$\varphi : \mathbb{A}^1 \to V(y - x^2)$，即$t \mapsto (t, t^2)$，其逆是$(x, y) \mapsto x$。所以抛物线与直线同构。拉回把$x$送到$t$，把$y$送到$t^2$，它就是同构$k[x, y]/(y - x^2) \cong k[t]$。
2. 投影$\varphi : V(xy - 1) \to \mathbb{A}^1$，由$(x, y) \mapsto x$给出，其像是$\mathbb{A}^1 \setminus \{0\}$，不是闭集。拉回$k[x] \to k[x, y]/(xy - 1)$是单射但不是满射。
3. 映射$\varphi : \mathbb{A}^2 \to \mathbb{A}^2$，由$(a, b) \mapsto (a, ab)$给出，把直线$a = 0$压缩到原点。它的像是满足$c \neq 0$的点$(c, d)$的集合，再加上点$(0, 0)$。这个集合既不是开集也不是闭集。拉回把$x$送到$x$，把$y$送到$xy$，并且是单射。
:::

多项式映射是连续的。对$k[Y]$的理想$J$，点$p$属于$\varphi^{-1}(V(J))$当且仅当对所有$g \in J$都有$g(\varphi(p)) = 0$，所以
$$ \varphi^{-1}(V(J)) = V(\varphi^*(J)) . $$ {#eq:avar-preimage}
因此，当$X$不可约时，$\varphi(X)$的闭包也是不可约的。确实，设$\overline{\varphi(X)} = Z_1 \cup Z_2$包含闭集$Z_i$。则$X = \varphi^{-1}(Z_1) \cup \varphi^{-1}(Z_2)$，所以其中一个原像为$X$。于是$\varphi(X)$位于这个$Z_i$中，其闭包也位于其中。

## 映射就是同态

::: theorem thm:avar-pullback (多项式映射与同态) {lean="none: Mathlib has no polynomial maps between affine varieties as sets of points, so the bijection with the homomorphisms of coordinate rings has no statement there"}
设$X$和$Y$为仿射簇。映射$\varphi \mapsto \varphi^*$是多项式映射$X \to Y$到$k$-代数同态$k[Y] \to k[X]$的双射。多项式映射$\varphi$是同构当且仅当$\varphi^*$是同构。
:::

::: proof
设$Y \subseteq \mathbb{A}^m$，其坐标函数为$y_1, \dots, y_m$。它们作为$k$-代数生成$k[Y]$。

*单射。* $\varphi$的坐标是函数$\varphi^*y_i$。所以$\varphi^*$决定$\varphi$。

*满射。* 设$\alpha : k[Y] \to k[X]$是$k$-代数同态，令$f_i = \alpha(y_i)$。考虑映射$\varphi : X \to \mathbb{A}^m$，其中$\varphi(p) = (f_1(p), \dots, f_m(p))$。我们证明$\varphi(X) \subseteq Y$。设$G \in k[y_1, \dots, y_m]$是$I(Y)$中的多项式，则在$k[Y]$中$G(y_1, \dots, y_m) = 0$。由于$\alpha$是$k$-代数同态，
$$ G(f_1, \dots, f_m) = \alpha(G(y_1, \dots, y_m)) = \alpha(0) = 0 \quad \text{in } k[X] . $$
所以对每个$p \in X$和每个$G \in I(Y)$都有$G(\varphi(p)) = 0$，这意味着$\varphi(p) \in V(I(Y)) = Y$。因此$\varphi$是多项式映射$X \to Y$。同态$\varphi^*$和$\alpha$在生成元$y_i$上一致，所以$\varphi^* = \alpha$。

*同构。* 若$\psi$是$\varphi$的多项式逆，则@eq:avar-composition表明$\psi^*$是$\varphi^*$的逆。反之，设$\varphi^*$为同构。其逆$k[X] \to k[Y]$是某个多项式映射$\psi : Y \to X$的$\psi^*$。于是$(\psi \circ \varphi)^* = \varphi^* \circ \psi^*$是恒等映射，它是$X$的恒等映射的拉回。由单射性，$\psi \circ \varphi$是$X$的恒等映射。同理，$\varphi \circ \psi$是$Y$的恒等映射。
:::

关于点的定理如下：对于$p \in X$和$g \in k[Y]$，我们有$(\varphi^*g)(p) = g(\varphi(p))$，所以
$$ (\varphi^*)^{-1}(\mathfrak{m}_p) = \mathfrak{m}_{\varphi(p)} . $$ {#eq:avar-point-map}
所以$\varphi$是映射$\operatorname{Spec} k[X] \to \operatorname{Spec} k[Y]$在A7、@prop:prsp-functorial上的限制，作用于闭点。

所以，同构的代数簇在仿射空间中的所有嵌入下都有同构的坐标环。哪些环会出现？每一个有限生成的$k$-代数$A$，不含幂零元，除了$0$，都是某个代数簇的坐标环（A7，@sec:nlst-strong）：将$A \cong k[x_1, \dots, x_n]/J$写成一个素理想$J$的余环，并取$V(J)$。

## 从拉回读映射

如果$\varphi(X)$在$Y$中稠密，就称多项式映射$\varphi : X \to Y$是支配的。双曲线到直线的投影是支配的，但不是满射。

::: proposition prop:avar-pullback-properties (单射与满射的拉回) {lean="none: Mathlib has no polynomial maps between affine varieties as sets of points, so the closure of the image and closed embeddings have no statement there"}
设$\varphi : X \to Y$是仿射代数簇的多项式映射。

1. $\varphi(X)$在$Y$中的闭包是$V(\ker \varphi^*)$。所以$\varphi$是支配的，当且仅当$\varphi^*$是单射。
2. $\varphi$是从$X$同构到$Y$的一个闭子簇，当且仅当$\varphi^*$是满射。
:::

::: proof
1. 函数$g \in k[Y]$在$\varphi(X)$上恒为零，当且仅当$\varphi^*g = g \circ \varphi$是$0$。因此$I_Y(\varphi(X)) = \ker \varphi^*$，其闭包为$V(\ker \varphi^*)$，如@eq:avar-closure所示。它是$Y$，当且仅当$\ker\varphi^* \subseteq I_Y(Y) = 0$。
2. 本部分是@exr:avar-pullback-onto。该证明使用了@thm:avar-pullback。
:::

::: example ex:avar-cusp (一个双射但不是同构的例子。)
设$\varphi : \mathbb{A}^1 \to \mathbb{A}^2$，$\varphi(t) = (t^2, t^3)$。像为尖点三次曲线$Y = V(y^2 - x^3)$（@fig:avar-cusp）：若$b^2 = a^3$且$a \neq 0$，则$t = b/a$满足$t^2 = a$和$t^3 = b$；若$a = 0$，则$b = 0$和$t = 0$。同样的计算表明$\varphi : \mathbb{A}^1 \to Y$是双射。它在任何特征下都成立。

拉回$k[Y] \to k[t]$是单射，因为$\varphi$是满射。它的像是
$$ k[t^2, t^3] = \{ g \in k[t] : \text{the coefficient of } t \text{ in } g \text{ is } 0 \} . $$ {#eq:avar-cusp-ring}
事实上，$t^2$和$t^3$的乘积次数为$0$或至少为$2$，而每个指数$n \geq 2$都可写成$2i + 3j$，其中$i, j \geq 0$。因此$k[t^2, t^3]$没有次数为$1$的元素。拉回不是满射，由@prop:avar-pullback-properties可知$\varphi$不是同构。

$Y$与$\mathbb{A}^1$之间也没有其他同构。环$k[t]$是整闭的。环$k[t^2, t^3]$不是整闭的，因为$t = t^3/t^2$是$z^2 - t^2$的根，但不在该环中（A7，@exr:intx-cusp）。
:::

::: figure fig:avar-cusp {fig=g7-avar-cusp width=0.9}
从直线到曲线$y^2 = x^3$的映射$t \mapsto (t^2, t^3)$。曲线上的每个点来自一个$t$值。在$t = 0$处，两个坐标的导数都是$0$，曲线在这里有一个尖点。
:::

该例中的映射甚至是同胚，因为两个空间都有余有限拓扑（@sec:avar-dictionary）。所以，代数簇不只是拓扑空间：它还带有自身的函数。

::: example ex:avar-frobenius (弗罗贝尼乌斯映射)
设$k$的特征为$p > 0$。映射$\Phi : \mathbb{A}^1 \to \mathbb{A}^1$，$\Phi(a) = a^p$，是双射。它是单射，因为$a^p - b^p = (a - b)^p$；它是满射，因为$k$是代数闭域。拉回$k[x] \to k[x]$把$x$映为$x^p$，其像为$k[x^p]$。所以$\Phi$不是同构。
:::

::: check chk:avar-maps
1. 求多项式映射$\varphi : \mathbb{A}^1 \to \mathbb{A}^2$，其拉回把$x$映为$t + 1$，把$y$映为$t^2$。求其像的方程。
2. 证明$(x, y) \mapsto (x, y + x^2)$是从$\mathbb{A}^2$到$\mathbb{A}^2$的同构。
3. 设 $\varphi : \mathbb{A}^2 \to \mathbb{A}^2$为 $(a, b) \mapsto (a + b, \, a^2 + 2ab + b^2)$。求 $\varphi^*$的核以及像的闭包。
:::
