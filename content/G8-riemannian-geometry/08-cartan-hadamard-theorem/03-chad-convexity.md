---
title: 凸性
---

::: definition def:chad-hadamard-manifold (哈达玛流形)
**哈达玛流形** 是一个完备的、连通的且单连通的黎曼流形，其曲率满足 $K \le 0$。
:::

在本章中，$H$是维数为$n \ge 1$的哈达玛流形。例子包括$\mathbb{R}^n$、$\mathbb{H}^n$，它们的乘积（@exr:chad-product），以及每个完备连通的$M$的universal cover（$K \le 0$）。由@thm:chad-cartan-hadamard可知，任意两点之间有且仅有一条测地线$[0, 1] \to H$连接它们，且$d(p, \exp_p v) = |v|$。我们称其为*从$x$到$y$的测地线*。对于$x = y$，该测地线是常数。从$(x, v) \mapsto (x, \exp_x v)$将$TH$映射到$H \times H$的映射是双射，且其导数可逆。因此，$\exp_x^{-1}(y)$关于$x$和$y$是光滑依赖的。

::: definition def:chad-convex-function (凸集与凸函数)
一个子集$C \subseteq H$是凸的，当且仅当它包含其内任意两点之间的测地线。定义在凸集上的函数$f \colon C \to \mathbb{R}$是**测地凸函数**，如果对每条测地线$c \colon [0, 1] \to C$，函数$f \circ c \colon [0, 1] \to \mathbb{R}$都是凸的。
:::

每条$H$的测地线都是最短的，因此这里没有测地线的选择。在$H = \mathbb{R}^n$处，这些是通常的概念。定义在$H$上的光滑函数是测地凸的，当且仅当$\operatorname{Hess} f \ge 0$，因为$(f \circ c)'' = \operatorname{Hess} f(c', c')$。

::: proposition prop:chad-convex (距离是凸函数)
1. 对于$p \in H$，函数$f = \frac{1}{2} d(p, \cdot)^2$是光滑的，且$\operatorname{Hess} f(w, w) \ge |w|^2$对每个切向量$w$成立。
2. 设$c_0, c_1 \colon I \to H$是区间上的测地线，每条测地线具有恒定速度。则$s \mapsto d(c_0(s), c_1(s))$是凸的。
3. 函数$d(p, \cdot)$是测地凸的，闭球是凸的。
:::

*计划：* 将从$c_0(s)$到$c_1(s)$的测地线放入地图$F(s, t)$中，并对其能量求二阶导数。曲率以一个符号出现。

::: proof
设 $F(s, t) = \exp_{c_0(s)}(t \exp_{c_0(s)}^{-1} c_1(s))$ 对于 $t \in [0, 1]$，设 $T = \partial_t F$ 和 $J = \partial_s F$，并写出 $J' = D_t J$。曲线 $F(s, \cdot)$ 是测地线，因此 $D_t T = 0$，且 $J$ 是每条测地线上的雅可比场。设 $D(s) = d(c_0(s), c_1(s)) = |T|$ 和 $E = \frac{1}{2} D^2$。由第一变分（@thm:rgeo-first-variation）得 $E' = \langle J, T \rangle |_{t=0}^{1}$。在 $t = 0$ 和 $t = 1$ 处，场 $J$ 是测地线的速度，因此 $D_s J = 0$ 处成立。由 $D_s T = J'$ 和雅可比方程可得
$$ E'' = \langle J, J' \rangle \Big|_{t=0}^{1} = \int_0^1 \big( |J'|^2 - \langle R(J, T)T, J \rangle \big) \, dt . $$ {#eq:chad-second}

对于1，设$c_0 = p$为常数，$c_1$是一条满足$c_1'(0) = w$的测地线。则$f(c_1(s)) = E(s)$，且$f$是光滑的。在$s = 0$处有$J(0) = 0$和$J(1) = w$，因此$\operatorname{Hess} f(w, w) = E''(0) = \langle J(1), J'(1) \rangle$。若$c_1(0) = p$，则$J(t) = tw$，其值为$|w|^2$。否则$u = |J|$在$[0, 1]$上是凸的，且满足$u(0) = 0$，由@prop:jac-nonpositive可知。对于$w \ne 0$，这给出$u'(1) \ge u(1)$，所以$\langle J, J' \rangle(1) = u(1) u'(1) \ge |w|^2$。

对于2，设$D(s) > 0$。由于$D_t T = 0$，我们有$E' = \int_0^1 \langle J', T \rangle \, dt$。所以$|E'| \le D \, (\int_0^1 |J'|^2 dt)^{1/2}$，且$D' = E'/D$有$D'^2 \le \int_0^1 |J'|^2 dt$。由$E'' = D'^2 + D D''$可得
$$ D D'' \ge - \int_0^1 \langle R(J, T)T, J \rangle \, dt \ge 0 . $$ {#eq:chad-distance}
所以$D$在每个正值区间上是凸的。假设$D > \ell$在$a$与$b$之间的某点成立，其中$\ell$是取$D$在$a$和$b$处值的线性函数。在包含该点的最大区间上，有$D > \ell$，因此$D > \ell \ge 0$成立，于是$D$在此区间上是凸的，并且在端点处等于$\ell$。这导致了$D \le \ell$，矛盾。

对于 3，取$c_0 = p$为常量。若$d(p, c(0)) \le r$且$d(p, c(1)) \le r$，则由凸性有$d(p, c(t)) \le r$。
:::

::: example ex:chad-hessian (在边界处取等的情况)
在$\mathbb{R}^n$中，我们有$\operatorname{Hess} f(w, w) = |w|^2$。在$\mathbb{H}^n$中，设$\gamma$是从$p$出发、到距离为$r$的点出发的单位速度测地线。对$w \perp \gamma'$，Jacobi 场满足$|J|$与$\sinh(rt)$成比例，比例在$[0, 1]$上成立。所以$\operatorname{Hess} f$在$\gamma'$方向上的特征值为$1$，在其补空间上为$r \coth r \ge 1$。在单位球面上，$\sin$替换了$\sinh$，特征值$r \cot r$小于$1$。对$r > \frac{\pi}{2}$，它是负的（@exr:chad-sphere-square）。
:::

@fig:chad-convex说明了$\mathbb{H}^2$中两条测地线的命题2。

::: figure fig:chad-convex {fig=g8-chad-convex width=1.0}
(a) $c_0$和$c_1$是$\mathbb{H}^2$中的两条单位速度测地线，对$s = -2, \dots, 2$，画出$c_0(s)$与$c_1(s)$之间的线段。它们从距离$1$处出发。(b) 实线是距离$d(c_0(s), c_1(s))$，虚线是从同一出发点在平面中的距离。两个函数都是凸的。在$s = 2$处，取值分别为$1.333$和$0.248$。
:::

## 余弦不等式。

对于三个点$x, y, z$，三角形由连接它们的测地线组成。在点$z$处的角，就是分别从$z$到$x$和到$y$的测地线的初始向量之间的夹角（若$x, y \ne z$）。

::: theorem thm:chad-cosine (余弦不等式与角和。)
设$x, y, z \in H$为三个不同的点，其中$a = d(z, x)$，$b = d(z, y)$，$c = d(x, y)$，设$\gamma$为点$z$处的角。

1. $c^2 \ge a^2 + b^2 - 2ab \cos \gamma$.
2. 这三个角分别不超过平面上边长为$a, b, c$的三角形的三个角。它们的和不超过$\pi$。
3. 若这些点不在同一条测地线上，并且命题1取到等号或角和为$\pi$，则该三角形围成一个平直三角形。具体地说，设$\Delta$为平面上边长为$a, b, c$的三角形。则存在映射$\Phi \colon \Delta \to H$，满足$d(\Phi(u), \Phi(v)) = |u - v|$，并把各顶点映射到$x, y, z$。它是一个嵌入，其像为全测地的。
:::

命题1的证明需要一个不等式，即把@eq:chad-expand用于点而不是向量：
$$ |\exp_z^{-1}(x) - \exp_z^{-1}(y)| \le d(x, y) \qquad \text{for all } x, y, z \in H . $$ {#eq:chad-log}
事实上，设$c$为从$x$到$y$的测地线，并设$u = \exp_z^{-1} \circ c$。由@eq:chad-expand得$|u'| \le |c'|$，因此$u$是一条长度不超过$d(x, y)$的曲线。

::: proof
对于命题1，向量$v = \exp_z^{-1}(x)$和$w = \exp_z^{-1}(y)$的长度分别为$a$和$b$，夹角为$\gamma$。所以结论@eq:chad-log就是命题两边平方后的形式。

对于2，三边满足三角不等式，因此平面内存在一个三边为$a, b, c$的三角形。设$\bar{\gamma}$为$a$与$b$之间的夹角。则$a^2 + b^2 - 2ab \cos \bar{\gamma} = c^2 \ge a^2 + b^2 - 2ab \cos \gamma$，所以$\gamma \le \bar{\gamma}$。在$x$和$y$处同样成立，且$\bar{\alpha} + \bar{\beta} + \bar{\gamma} = \pi$。

对于命题3，把三个角的和与$\pi$比较可得$\gamma = \bar{\gamma}$，因此命题1取到等号。点$0, v, w$不在同一条直线上，因为点$x, y, z$不在同一条测地线上。设$\Delta \subset T_zH$为顶点为$0, v, w$的三角形。我们证明$\Phi = \exp_z|_\Delta$具有所述的性质。

第三边。设$c$为从$x$到$y$的测地线，并设$u = \exp_z^{-1} \circ c$。$u$的长度至多为$d(x, y) = |v - w|$。因此$u$沿从$v$到$w$的线段行进，并且对每个$s$有$|u'(s)| = |c'(s)|$。速度恒定，所以$u(s) = v + s(w - v)$。

*其他点。* 设$J(t) = \partial_s \exp_z(t u(s))$，其中$s$固定。这是沿$t \mapsto \exp_z(tu(s))$的雅可比场，满足$J(0) = 0$，$J'(0) = u'$，$|J(1)| = |c'(s)| = |u'|$。函数$|J|$是凸函数，所以$|J(t)| \le t|J(1)| = t|u'|$，并且总有$|J(t)| \ge t|u'|$。因此$\exp_z$保持向量$tu'$在点$tu(s)$处的长度。由高斯引理（@thm:rgeo-gauss-lemma），它保持$u(s)$在该点的长度，以及$u(s)$与$tu'$的内积。这两个向量张成$\Delta$所在的平面。所以$\exp_z$保持所有切于$\Delta$的向量的长度。

*距离。* $\Delta$中线段的像与原线段等长。所以$d(\Phi(u_1), \Phi(u_2)) \le |u_1 - u_2|$，而@eq:chad-log给出相反的不等式。因此线段的像是速度恒定的最短曲线，从而是一条测地线。所以$\Phi$是单射，并且把$\Delta$的直线映射到$H$的测地线。这说明其像是全测地的。
:::

如果点在同一条测地线上，则三个角分别为$0$、$0$和$\pi$，对每个$H$，角和为$\pi$。在球面上不等号方向相反：三个角都是直角的三角形，角和为$\frac{3\pi}{2}$。

::: example ex:chad-equilateral (双曲平面中的两个三角形。)
第8.9节给出了$\mathbb{H}^2$中的$\cosh c = \cosh a \cosh b - \sinh a \sinh b \cos \gamma$。对于$a = b = 1$和$\gamma = 60°$，第三边为$c = 1.11633$，而在平面中为$1$。三边都为$1$的三角形三个角都是$52.643°$，角和为$157.93°$。
:::

::: check chk:chad-convexity
1. 为什么@prop:chad-convex中命题2的证明，对相交的两条测地线还需要额外论证？
2. 给出一个带$K = 0$和点$p$的完备流形，使得$\frac{1}{2}d(p, \cdot)^2$在该点不光滑。
3. 在$\mathbb{H}^2$中，一个三角形可以有角度$90°$、$60°$和$30°$吗？
:::
