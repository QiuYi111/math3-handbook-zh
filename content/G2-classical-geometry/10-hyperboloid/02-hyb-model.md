---
title: 双曲面模型
---

单位球是满足$x \cdot x = 1$的向量组成的集合。洛伦兹形式的类似物是满足$\langle x, x \rangle = -1$的向量组成的集合。这个集合有两片，我们只保留其中一片。

::: definition def:hyb-hyperboloid (双曲面模型)
双曲平面的**双曲面模型**是如下集合
$$\mathbf{H}^2 = \{ x \in \mathbb{R}^3 : \langle x, x \rangle = -1, \ x_3 > 0 \},$$
其距离取自@def:hyb-distance，直线取自@def:hyb-line。
:::

::: lean def:hyb-hyperboloid
:::

平面上的每个点$(x_1, x_2)$上方恰有一个点$(x_1, x_2, \sqrt{1 + x_1^2 + x_2^2})$属于$\mathbf{H}^2$。最低点$e_3 = (0, 0, 1)$充当原点。

## 距离

设$x$和$y$在$\mathbf{H}^2$中。由@thm:hyb-reverse-cauchy-schwarz，$\langle x, y \rangle^2 \ge 1$且$\langle x, y \rangle < 0$，所以$-\langle x, y \rangle \ge 1$。函数$\cosh$把$[0, \infty)$映到$[1, \infty)$上，并在其上递增（@def:cosh）。它的反函数是$\operatorname{arcosh}$。

::: definition def:hyb-distance (距离)
$\mathbf{H}^2$中两点$x$和$y$的距离是满足$d(x, y) \ge 0$的数
$$\cosh d(x, y) = -\langle x, y \rangle.$$
:::

::: lean def:hyb-distance
:::

当且仅当@thm:hyb-reverse-cauchy-schwarz中取等号时，距离为$0$。此时$y = a x$，而$\langle y, y \rangle = -1$和$y_3 > 0$迫使$a = 1$。三角不等式见下面的@thm:hyb-triangle-inequality。

::: example ex:hyb-distance (分支上的点)
设 $p(t) = (\sinh t, 0, \cosh t)$，对每个实数 $t$对应一个点 $\mathbf{H}^2$。则
$$-\langle p(s), p(t) \rangle = \cosh s \cosh t - \sinh s \sinh t = \cosh(t - s),$$
所以$d(p(s), p(t)) = |t - s|$。@fig:hyb-light-cone的这支曲线以单位速度描出。
:::

## 直线

在球面上，大圆是由过$0$的平面截出的。这里我们取同样的直线。

::: definition def:hyb-line (双曲线直线)
**双曲直线**是非空集合$\mathbf{H}^2 \cap W$，其中$W$是过$0$的平面。
:::

::: lean def:hyb-line
:::

过$0$的平面形如$\{ x : a \cdot x = 0 \}$，其中$a \ne 0$。取$n = J a$，该平面就是$n^{\perp}$；我们称$n$为直线$\mathbf{H}^2 \cap n^{\perp}$的法向量。

::: proposition prop:hyb-line-normal (直线的法向量) {lean="none: this library has not stated it yet"}
设 $n \ne 0$。平面 $n^{\perp}$ 与 $\mathbf{H}^2$ 相交当且仅当 $n$ 是类空的。
:::

::: proof
如果$n^{\perp}$含有$\mathbf{H}^2$中的点$x$，则$n$在$x^{\perp}$中，由@lem:hyb-complement知$n$是类空的。反之，设$n$是类空的。$n^{\perp}$的一个正交基（@thm:form-orthogonal-basis）与$n$合起来构成$\mathbb{R}^3$的一个正交基。由西尔维斯特惯性定理，它有一个向量$v$满足$\langle v, v \rangle < 0$，且$v \ne n$。$v$的一个倍数就是$n^{\perp}$中属于$\mathbf{H}^2$的点。
:::

从现在开始，法向量是指单位法向量，满足$\langle n, n \rangle = 1$。它的方向至多相差符号，我们用$L_n$表示具有法向量$n$（@fig:hyb-lines）的直线。

::: figure fig:hyb-lines {fig=g2-hyb-lines width=0.72}
以$m = (\cosh 0.6, 0, \sinh 0.6)$为法向量的平面截出一片，得到一条过$p = (\sinh 0.6, 0, \cosh 0.6)$的双曲直线。该法向量在光锥之外。按欧几里得意义，它不垂直于该平面。
:::

设$p$在$L_n$上。直线$n^{\perp} \cap p^{\perp}$上有向量$u$满足$\langle u, u \rangle = 1$（由@lem:hyb-complement可知），且$p$和$u$张成$n^{\perp}$。由@thm:hyb-reverse-cauchy-schwarz的第2部分，向量$a p + b u$在$\mathbf{H}^2$中当且仅当$b^2 - a^2 = -1$且$a > 0$。因此
$$L_n = \{ \gamma(t) = \cosh t \, p + \sinh t \, u : t \in \mathbb{R} \},$$
如同在@ex:hyb-distance中一样，$d(\gamma(s), \gamma(t)) = |t - s|$。每条直线都是$\mathbb{R}$的一份复制。

::: proposition prop:hyb-unique-line (过两点的直线) {lean="none: this library has not stated it yet"}
过$\mathbf{H}^2$中两个不同的点$x$和$y$，恰有一条双曲直线。它的一个法向量是$J(x \times y)$，缩放到满足$\langle n, n \rangle = 1$。
:::

::: proof
这些点不是彼此的倍数，因此它们张成一个通过$0$的平面。对于$n = J(x \times y)$，我们有$\langle n, x \rangle = (x \times y) \cdot x = 0$，同样地，$\langle n, y \rangle = 0$。叉积不是$0$（@def:cross-product）。
:::

## 角度与三角不等式

设$x \ne y$是距离为$a$的两点。向量$x + \langle x, y \rangle y$在$y^{\perp}$中，它与自身的形式值为$\langle x, y \rangle^2 - 1 = \sinh^2 a$。所以
$$x = \cosh a \, y + \sinh a \, u$$
对 $y^{\perp}$ 的单位向量 $u$，方向从 $y$ 指向 $x$。在 $y^{\perp}$ 上，该型是一个内积。

::: definition def:hyb-angle (角度)
设$x$和$z$不同于$y$，从$y$出发的方向分别为$u$和$v$。在$y$处，到$x$和到$z$的线段之间的夹角，是$[0, \pi]$中满足$\cos \theta = \langle u, v \rangle$的数$\theta$。
:::

::: lean def:hyb-angle
:::

::: theorem thm:hyb-triangle-inequality (三角不等式) {lean="none: the proof is long and is left to a later pass"}
设$x$、$y$、$z$是$\mathbf{H}^2$中的点，$a = d(y, x)$，$b = d(y, z)$，且在$y$处的角为$\theta$，
$$\cosh d(x, z) = \cosh a \cosh b - \sinh a \sinh b \cos \theta.$$
所以$d(x, z) \le d(x, y) + d(y, z)$，当且仅当$y$位于过$x$和$z$的直线上，并在这两点之间时取等号。
:::

::: proof
对于$a, b > 0$，写出$x = \cosh a \, y + \sinh a \, u$和$z = \cosh b \, y + \sinh b \, v$。由于$u$和$v$在$y^{\perp}$中，乘积$-\langle x, z \rangle$就是右边。又$\langle u, v \rangle \ge -1$，仅当$v = -u$时取等号。所以$\cosh d(x, z) \le \cosh(a + b)$。取等号时，$x$和$z$都在直线$\cosh t \, y + \sinh t \, u$上，分别对应$t = a$和$t = -b$。
:::

所以$d$是一个度量。该公式是双曲余弦定理，是@sec:hyb-trigonometry的基础。

::: check chk:hyb-model
1. 求$\mathbf{H}^2$中位于$(0, 1)$上方的点，以及它到$e_3$的距离。
2. 求过$e_3$和$(\sinh 1, 0, \cosh 1)$的直线的单位法向量。
3. $(0, 0, 1)$是某条双曲直线的法向量吗？$(1, 1, 1)$呢？
:::
