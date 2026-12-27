---
title: 答案与解法
---

## 自我检测

::: answer chk:chad-opening
1. 不。由@eq:chad-expand可知，$\exp_p$在每个$v$处的导数都是单射，而共轭点是其临界值。
2. $t \mapsto (t, t)$和$t \mapsto (t, -t)$都在$t = \frac{1}{2}$，因为$(\frac{1}{2}, -\frac{1}{2})$和$(\frac{1}{2}, \frac{1}{2})$是同一个点。
3. 第一部分。$K > 0$时，雅可比场可能再次汇聚，因此可能存在共轭点。例如，外赤道是一条满足$K > 0$且$K$为常数的测地线，它具有共轭点。
:::

::: answer chk:chad-theorem
1. $M$是完备的：$\exp_p$在整个$T_pM$上有定义，且过$0$的直线对所有时间都有定义，因此$\hat{g}$是完备的。$K \le 0$：仅在@eq:chad-expand成立时，$\exp_p$才是局部微分同胚。
2. 不。它是单连通的，因此会与$\mathbb{R}^3$微分同胚。但$H_2(S^2 \times \mathbb{R}) \cong \mathbb{Z}$。
3. $1$维的完备连通流形被$\mathbb{R}$覆盖。因此它与$\mathbb{R}$或圆等距。
:::

::: answer chk:chad-convexity
1. 距离$D = \sqrt{2E}$只在取正值的地方光滑。两条测地线可以相交，在那里$D$可能出现拐角。关于弦$\ell$的论证把各区间连接起来。
2. 圆$\mathbb{R}/\mathbb{Z}$，或者平坦环面。在圆的点$\frac{1}{2}$处，到$0$的距离有拐角，其平方也有拐角。
3. 不。由@thm:chad-cosine可知，和$180°$需要一个平坦三角形，或一条测地线上的三个点。在$\mathbb{H}^2$中没有平坦三角形，而一条测地线上的三个角是$0°$、$0°$和$180°$。
:::

::: answer chk:chad-thin
1. 先对点$z$和边$xy$估计$d(a, z)$。再对点$a$和边$xz$。
2. 这些全都成立。$\mathbb{R}^n$中的三角形位于一个平面内，它本身就是自己的比较三角形。
3. 一个直角。从$x$到$C$上各点的距离在$\pi_C(x)$处取最小值，所以第一变分在那里为零。
:::

::: answer chk:chad-fixed
1. 从$x$到$y$的测地线的中点$m$，其中$r = \frac{1}{2}d(x, y)$。对每个$z$，到$x$和$y$的距离中至少有一个不小于$r$，而$m$取到这个值。中心是唯一的。
2. 没有有界轨道。点$x$在整数平移下的轨道是$x + \mathbb{Z}$。
3. 不。去掉一点的$\mathbb{R}P^3$与$\mathbb{R}P^2$具有相同的同伦型。因此该群是$\mathbb{Z}/2$，这与@cor:chad-torsion-free矛盾。
:::

::: answer chk:chad-axes
1. 平移$(x, y) \mapsto (x + a, y)$，其中$a \ne 0$。每个平移都以所有直线$y = \text{const}$为轴。
2. 不。由@prop:chad-axis可知，这样的覆盖变换能取得其最小位移，但$z \mapsto z + 1$的位移下确界是$0$，却永远取不到。
3. 在$\mathbb{R}$上，有界凸函数是常数。在$[0, \infty)$上它可以减小，$\mathbb{H}^2$中两条渐近射线之间的距离正是如此。
:::

::: answer chk:chad-preissmann
1. 在阿贝尔群中，所有元素彼此交换，因此由@exr:chad-centre-trivial可知$\pi_1(M)$是平凡的。但由@cor:chad-group可知它是无限的。
2. 平移有许多轴，所以与$\alpha$交换的元素可以把一条轴移到另一条轴。此时$b(\beta)$没有定义。
3. 不。它的万有覆盖不是$\mathbb{R}^3$（@ex:chad-no-metric），所以连$K \le 0$也不可能。它还是如@cor:chad-products中那样的乘积。
:::

::: answer chk:chad-infinity
1. 是恒等变换。平移不改变射线的方向。
2. 两个，$+\infty$和$-\infty$。球面$S^0$有两个点。
3. $t \mapsto c(t)$和$t \mapsto c(-t)$在$t \ge 0$上的类，其中$c$是一条轴。该等距变换使参数平移$\ell$，这不改变类。
:::

::: answer chk:chad-computing
1. 因子$\sinh(s - c)$趋于$0$，所以$\tan \frac{\gamma}{2} \to \infty$且$\gamma \to \pi$。在极限中，这三个点位于同一条测地线上。
2. 它在$i = 10\,000$处停止，共走了$9999$步。
3. 是，$c_2$是两个点的中点。不，对于$c_3$，规则走向其中一个点的三分之一处，所以$c_3$不是中心。规则察觉不到它曾在那里。
:::

## 练习题

::: solution exr:chad-which
$S^3$和$\mathbb{R}P^3$是带有有限群的紧致空间，因此它们没有满足$K \le 0$的度量（@cor:chad-group）。$T^3$有平坦度量。由@cor:chad-products可知，它没有满足$K < 0$的度量。所以这三个空间都没有满足$K < 0$的度量。
:::

::: solution exr:chad-hinge
由@eq:chad-half得$\sinh^2 \frac{c}{2} = \frac{1}{2} \sinh^2 2 = 6.5771$，因为$\sin^2 45° = \frac{1}{2}$。所以$\frac{c}{2} = \operatorname{arsinh} 2.5646 = 1.6710$且$c = 3.342$。在平面中第三边是$2\sqrt{2} = 2.828$。
:::

::: solution exr:chad-mobius
实轴上的不动点满足$x(x + 1) = 2x + 1$，因此$x^2 - x - 1 = 0$且$x = \frac{1 \pm \sqrt{5}}{2}$。$\mathbb{H}^2$的等距变换把这两个点映到$0$和$\infty$。于是矩阵变为具有相同特征值$\lambda = \frac{3 + \sqrt{5}}{2}$和$\lambda^{-1}$的对角矩阵，映射变为$z \mapsto \lambda^2 z$或其逆。如@ex:chad-plane-isometries中那样，它恰有一条轴，且$\ell = \log \lambda^2 = 2 \log \frac{3 + \sqrt{5}}{2} = 1.9248$。$\varphi$的轴是从$\frac{1 - \sqrt{5}}{2}$到$\frac{1 + \sqrt{5}}{2}$的半圆，圆心为$\frac{1}{2}$，半径为$\frac{\sqrt{5}}{2}$。

点$i$满足$|i - \frac{1}{2}|^2 = \frac{5}{4}$，所以它在轴上。我们有$\varphi(i) = \frac{2i + 1}{i + 1} = \frac{3 + i}{2}$。因此$\sinh^2 \frac{\delta(i)}{2} = \frac{|i - \frac{3 + i}{2}|^2}{4 \cdot \frac{1}{2}} = \frac{5/2}{2} = \frac{5}{4}$，且$\delta(i) = 2 \log\big(\frac{\sqrt{5}}{2} + \frac{3}{2}\big) = \ell$。
:::

::: solution exr:chad-plane-rays
1. 距离是$|x - x' + t(u - u')|$。它位于$t|u - u'| - |x - x'|$与$t|u - u'| + |x - x'|$之间。因此，当且仅当$u = u'$时，它是有界的。
2. 由@eq:rmet-half-space-distance$\sinh \frac{d}{2} = \frac{1}{2e^t}$可知，故$d = 2\operatorname{arsinh}(\frac{1}{2}e^{-t})$。对于$t \ge 0$它是有界的，并趋于$0$。对于$t \to -\infty$它趋于$\infty$。
:::

::: solution exr:chad-sphere-square
如@ex:chad-hessian中那样，$[0, 1]$上的雅可比场$J$满足$J(0) = 0$和$J(1) = w$，其中$w$与测地线正交，且$|J(t)| = \frac{\sin(rt)}{\sin r}|w|$。所以$\langle J(1), J'(1) \rangle = r \cot r \, |w|^2$。沿测地线方向$J(t) = tw$，特征值为$1$。所以特征值是$1$和$r \cot r$。

数$r \cot r$在$r < \frac{\pi}{2}$时为正，在$\frac{\pi}{2}$处为零，在$\frac{\pi}{2} < r < \pi$时为负。因此$\operatorname{Hess} f \ge 0$在半径为$R$的球上成立，当且仅当$R \le \frac{\pi}{2}$。由于对$0 < r < \frac{\pi}{2}$有$\tan r > r$，所以对所有$r \in (0, \pi)$有$r \cot r < 1$。因此海森矩阵只在$p$本身处不小于度量。
:::

::: solution exr:chad-product
令$H = H_1 \times H_2$。它是连通的，且由@prop:fgrp-product可知它是单连通的。由@exr:hori-product可知它是完备的。对于$X = X_1 + X_2$和$Y = Y_1 + Y_2$，乘积的截面曲率是两者之和（@exr:lcc-product）：
$$ \langle R(X, Y)Y, X \rangle = \langle R_1(X_1, Y_1)Y_1, X_1 \rangle + \langle R_2(X_2, Y_2)Y_2, X_2 \rangle . $$
每一项至多为$0$，因此$K \le 0$。对于任意两个正维流形的乘积，取切于第一因子的单位向量$X$和切于第二因子的单位向量$Y$。两项均为$0$，所以这个平面有$K = 0$。
:::

::: solution exr:chad-ideal
在@eq:chad-tangent中令$a = b = c$。则$s = \frac{3a}{2}$和$s - a = \frac{a}{2}$，所以
$$ \tan^2 \tfrac{\alpha}{2} = \frac{\sinh \frac{a}{2}}{\sinh \frac{3a}{2}} = \frac{1}{1 + 2 \cosh a} , $$
由于$\sinh 3u = \sinh u \, (1 + 2 \cosh 2u)$。对于$a \to 0$，其值为$\frac{1}{3}$，因此$\alpha \to \frac{\pi}{3}$，且和趋于$\pi$，与平面情形相同。对于$a \to \infty$得到$\alpha \to 0$，且和趋于$0$。由@prop:ccs-hyperbolic-area可知面积是$\pi - 3\alpha$，所以它趋于$\pi$。
:::

::: solution exr:chad-no-closed
1. 每条正速度的测地线$c \colon \mathbb{R} \to H$都满足$d(c(0), c(t)) = |t| \, |c'|$。所以它永远不会回到$c(0)$。
2. $dr^2 + f^2 d\theta^2$的测地线满足$r'' = f(r) f'(r) \theta'^2$。设它以正速度闭合。那么$r$在某个时刻取到最大值。在那里$r' = 0$，所以$\theta' \ne 0$，而$r'' \le 0$给出$f'(r) \le 0$。这对$f' > 0$是不可能的。对$f = \cosh$而言，它说明$r$的最大值至多是$0$。在$r$的最小值处得到$f'(r) \ge 0$，所以这个值至少是$0$。因此$r = 0$。圆$r = 0$是一条测地线，因为$f'(0) = 0$。
:::

::: solution exr:chad-finite-motions
1. $\mathbb{R}^n$是 Hadamard 流形，而有限轨道$A$是有界的。由@thm:chad-cartan-fixed-point的证明可知其中心是固定的。对于平均值，令$m = \frac{1}{k} \sum_{i=1}^k a_i$，其中$A = \{a_1, \dots, a_k\}$。$\mathbb{R}^n$的等距变换$g$具有形式$g(x) = Bx + b$，所以$g(m) = \frac{1}{k} \sum g(a_i)$。由于$g$置换点$a_i$，这就是$m$。
2. 包含该集合的最小区间是 $[0, 1]$，因此中心是 $\frac{1}{2}$。平均数是 $\frac{1}{3} \cdot \frac{5}{4} = \frac{5}{12}$。
:::

::: solution exr:chad-projection
设$p = \pi_C(x)$和$q = \pi_C(y)$，满足$p \ne q$。设$c \colon [0, 1] \to C$为从$p$到$q$的测地线。设$x_s$和$y_s$是分别从$p$到$x$和从$q$到$y$的测地线，其中$s \in [0, 1]$；这些测地线可以是常值测地线。函数$d(x, c(t))$在$t = 0$处取最小值，因为$C$包含$c$。对于$x \ne p$，一阶变分给出$\langle x_0', c'(0) \rangle \le 0$，其中$x_0'$是$s = 0$处的速度。同样地有$\langle y_0', c'(1) \rangle \ge 0$。对于常值测地线，这两个数都是$0$。

设$D(s) = d(x_s, y_s)$。由@prop:chad-convex可知，$D$是凸函数。由一阶变分，当$T = c'$取在$s = 0$时，
$$ D(0) D'(0) = \langle y_0', c'(1) \rangle - \langle x_0', c'(0) \rangle \ge 0 . $$
具有$D'(0) \ge 0$的凸函数在$[0, 1]$上不减小。因此$d(p, q) = D(0) \le D(1) = d(x, y)$。
:::

::: solution exr:chad-quadrilateral
*和。* 画出从$x_1$到$x_3$的对角线。两个向量之间的夹角，至多等于它们分别与第三个向量的夹角之和。因此，点$x_1$处的角至多等于三角形$x_1 x_2 x_3$和$x_1 x_3 x_4$中点$x_1$处的角之和，点$x_3$处也是如此。所以，四个角的和至多等于两个三角形的所有内角之和，而这个和至多为$2\pi$（由@thm:chad-cosine）。

*等号。* 此时两个三角形的角和都是$\pi$，并且在$x_1$和$x_3$处，两个角相加。设$v_i = \exp_{x_1}^{-1}(x_i)$对$i = 2, 3, 4$成立。$v_2$与$v_4$的夹角等于$v_2, v_3$的角与$v_3, v_4$的角之和，且小于$\pi$，因为$x_2, x_1, x_4$不在同一条测地线上。因此，$v_3$位于$v_2$与$v_4$所确定的平面内，在它们之间。@thm:chad-cosine的证明表明，$\exp_{x_1}$在三角形$\Delta_1 = 0 v_2 v_3$和$\Delta_2 = 0 v_3 v_4$上保持距离。它们位于过$0$和$v_3$的直线的两侧。设$Q$为它们的并集，它是平面内的一个四边形。它的各个角就是$x_1, \dots, x_4$的角，因为在$0$和$v_3$处，两个角相加。所有角都小于$\pi$，所以$Q$是凸的。

设$\Phi = \exp_{x_1}|_Q$和$u, v \in Q$。从$u$到$v$的线段在$Q$内。它在$\Delta_1$和$\Delta_2$中至多分成两段，且$\Phi$保持它们的长度。所以$d(\Phi(u), \Phi(v)) \le |u - v|$。反向的不等式为@eq:chad-log。
:::

::: solution exr:chad-centre-trivial
设$\alpha \ne \mathrm{id}$是一个与所有其他覆叠变换都可交换的覆叠变换，$c$是它的轴。如同@thm:chad-preissmann的证明中一样，每个覆叠变换$\beta$都保持集合$c(\mathbb{R})$不变。因此，函数$f(x) = d(x, c(\mathbb{R}))$在$H$上满足$f \circ \beta = f$，对所有$\beta$成立。所以它来自$M$上的一个连续函数。由于$M$是紧致的，$f$有界。

但由于$n \ge 2$，存在一条单位速度的测地线$\sigma$，满足$\sigma(0) = c(0)$和$\sigma'(0) \perp c'(0)$。由@thm:chad-cosine得$d(\sigma(t), c(s))^2 \ge t^2 + s^2 \ge t^2$。所以对$t \ge 0$有$f(\sigma(t)) = t$，而$f$无界。矛盾。
:::

::: solution exr:chad-normal
设$N \ne 1$是覆叠变换群的一个正规阿贝尔子群，设$\alpha \in N$、$\alpha \ne \mathrm{id}$，其轴为$c$。由@thm:chad-preissmann的证明可知，$N$中除$\mathrm{id}$外的每个元素都把$c$上的点沿$c$移动，所以$c(\mathbb{R})$也是它的轴，至多相差方向。设$\beta$是一个覆叠变换。则$\beta\alpha\beta^{-1} \in N$不是$\mathrm{id}$，且它的轴为$\beta(c(\mathbb{R}))$。轴只有一个，所以$\beta(c(\mathbb{R})) = c(\mathbb{R})$。因此，所有覆叠变换都保持$c(\mathbb{R})$，而@exr:chad-centre-trivial的解给出矛盾。
:::

::: solution exr:chad-join
1. *Jacobi 场。* 设$J$是沿一条从$z$出发的单位速度测地线的 Jacobi 场，满足$J(0) = 0$和$J \perp T$，且不为零；设$u = |J| > 0$对$t > 0$成立。由于$|J|\,u' = \langle J, J' \rangle$和$K \le -1$，
$$ u'' = \frac{|J'|^2 |J|^2 - \langle J, J' \rangle^2}{|J|^3} - \frac{\langle R(J, T)T, J \rangle}{|J|} \ge u . $$
所以$(u' \sinh t - u \cosh t)' = (u'' - u) \sinh t \ge 0$，而该函数在$t = 0$处为$0$。因此$u/\sinh t$不减小。它在$0$处的极限为$|J'(0)|$，所以$|J(t)| \ge \sinh(t) |J'(0)|$。

*比较。* 设$\iota \colon T_zH \to T_o\mathbb{H}^n$是线性等距，$\Psi = \exp_o \circ \iota \circ \exp_z^{-1} \colon H \to \mathbb{H}^n$。由高斯引理，$\Psi$保持径向向量的长度，并把与它们正交的向量映成正交向量。由估计可知，它使第二类向量的长度不增加，因为在$\mathbb{H}^n$中取等号。所以$\Psi$不增加曲线的长度，且$d(x, y) \ge d(\Psi(x), \Psi(y))$。点$o, \Psi(x), \Psi(y)$构成一个三角形，边长为$a, b$，夹角为$\gamma$。第三边由@eq:chad-law给出，而$\cosh$是递增的。

2. 对于$h = 0$，结论成立。设$q$是线段上到$p$最近的点，$h = d(p, q) > 0$。设$x$是两个端点之一，选取它使得$q$和$x$在$p$处的夹角$\varphi$至少为$\frac{\theta}{2}$。这是可以做到的，因为两个角之和至少为$\theta$。如果$q$本身就是端点，就取另一端。所以$x \ne q$，且由一阶变分，$p$和$x$在$q$处的夹角至少为$\frac{\pi}{2}$。设$e = d(q, x)$。由第 1 部分，在$q$处和在$p$处
$$ \cosh s \ge \cosh h \cosh e, \qquad \cosh e \ge \cosh h \cosh s - \sinh h \sinh s \cos \varphi . $$
把第二个式子代入第一个。由$\cosh^2 h - 1 = \sinh^2 h$得到$\cosh h \sinh h \sinh s \cos \varphi \ge \sinh^2 h \cosh s$。因此$\cos \frac{\theta}{2} \ge \cos \varphi \ge \tanh h \coth s \ge \tanh h$。

3. *存在性。* 设$p \in H$，设$\sigma$和$\rho$是从$p$出发、方向在$\xi$和$\eta$中的射线。它们的夹角$\theta$为正。如果$\theta = \pi$，两条射线组成一条测地线。否则设$h_0 = \operatorname{artanh} \cos \frac{\theta}{2}$，设$c_s$是沿这个方向过$\rho(s)$和$\sigma(s)$的单位速度测地线，其中$c_s(0)$是它与$p$之间最近的点。由第 2 部分，$d(p, c_s(0)) \le h_0$。单位向量$c_s'(0)$落在一个紧致集合内，所以对一列$s \to \infty$，有$c_s'(0) \to c'(0)$，其中有一条测地线$c$。设$\sigma(s) = c_s(b_s)$。则$|b_s - s| \le h_0$。从$p$到$\sigma(s)$和从$c_s(0)$到$\sigma(s)$的测地线（参数都在$[0, 1]$中）由凸性可知距离至多为$h_0$。因此对固定的$t \ge 0$和大的$s$
$$ d(c_s(t), \sigma(t)) \le h_0 + t \Big| 1 - \frac{s}{b_s} \Big| \le h_0 + \frac{t h_0}{b_s} . $$
对于$s \to \infty$，我们得到$d(c(t), \sigma(t)) \le h_0$。所以当$t \to \infty$时，$c$趋于$\xi$。同样地，当$t \to -\infty$时，它趋于$\eta$。

*唯一性。* 设$c$和$c'$是两条这样的测地线。则$d(c(t), c'(t))$在$\mathbb{R}$上有界。由@lem:chad-flat-strip可知，它们要么相差一个平移，要么围成一条平坦带。对$K \le -1$来说，后一种不可能。
:::

::: solution exr:chad-byers
设$G \ne 1$是万有覆叠的一个可解覆叠变换群。设$N$是群列$G, G' = [G, G], G'' = [G', G'], \dots$中最后一个非平凡的群。则$N$是阿贝尔群，且在$G$中正规。如同@exr:chad-normal的解答中那样，$N$中除$\mathrm{id}$外的所有元素都有同一条轴$c(\mathbb{R})$，并且每个$\beta \in G$都保持该集合。所以$\beta(c(t)) = c(\pm t + b)$。符号$-$给出一个不动点$c(\frac{b}{2})$，这是不可能的。所以$\beta(c(t)) = c(t + b(\beta))$。如同@thm:chad-preissmann的证明中那样，$b \colon G \to \mathbb{R}$是单同态，且对$\beta \ne \mathrm{id}$有$|b(\beta)| \ge \varepsilon$，其中$\varepsilon > 0$是一个数。所以$G \cong \mathbb{Z}$。
:::

::: solution exr:chad-milnor
1. 截面曲率在所有切平面构成的紧致空间$M$上连续。所以存在$a > 0$，使得在$M$上和$H$上有$K \le -a^2$。如同@exr:chad-join的解答中那样，用$\sinh(at)/a$代替$\sinh t$，满足$J(0) = 0$的 Jacobi 场$J \perp T$有$|J(t)| \ge \frac{\sinh(at)}{a} |J'(0)|$。因此，在维数为$n - 1$的空间之间，线性映射$J'(0) \mapsto J(t)$把每个向量至少拉伸这么多倍，所以其行列式至少为$(\sinh(at)/a)^{n-1}$。由@eq:jac-polar-volume，其中$\omega$是单位球面$S^{n-1}$的体积，
$$ \operatorname{vol} B_r(p) \ge \omega \int_0^r \Big( \frac{\sinh(at)}{a} \Big)^{n-1} dt \ge C_1 e^{(n-1)ar} \qquad \text{for } r \ge 1, $$
其中$C_1 > 0$是某个常数。设$D$是$M$的直径。对每个$x \in H$，存在覆叠变换$\gamma$，满足$d(x, \gamma p) \le D$，因为$M$中的最短曲线可提升到$H$。如果$d(p, x) \le r - D$，这个$\gamma$满足$d(p, \gamma p) \le r$。所以半径为$r - D$的闭球包含在$N(r)$个球$\gamma \bar{B}_D(p)$的并集中，而这些球体积相同。因此$N(r) \ge \operatorname{vol} \bar{B}_{r-D}(p) / \operatorname{vol} \bar{B}_D(p)$，它至少为$Ce^{\lambda r}$，其中$\lambda = (n - 1)a$对$r \ge D + 1$成立。对于更小的$r$，有$N(r) \ge 1$，所以更小的$C$就够了。

2. 设$\gamma$满足$d(p, \gamma p) \le r$。在测地线上选点$p = x_0, x_1, \dots, x_k = \gamma p$，相邻点之间的距离至多为$1$，且$k \le r + 1$。选$\gamma_i$满足$d(x_i, \gamma_i p) \le D$，且$\gamma_0 = \mathrm{id}$、$\gamma_k = \gamma$。则$d(p, \gamma_{i-1}^{-1}\gamma_i p) \le 2D + 1$。把$p$移动不超过$2D + 1$的所有覆叠变换组成集合$S_0$，这个集合是有限的，因为一个紧致球只包含轨道中的有限个点。所以$\gamma$是$S_0$中至多$r + 1$个元素的乘积。$S_0$的每个元素至多是$m$个因子的乘积，这些因子来自$S \cup S^{-1}$，其中$m$是一个数。所以至多$m(r + 1)$个因子的乘积至少有$N(r)$个。由第 1 部分，它至少呈指数增长。
:::

::: solution exr:chad-hundred-centres
该程序是包`examples/G8/hadamard`中的`TestTenPoints`，种子为$(8, 11)$，点为$A$，取自`cloud(r, 10, 2)`。起点是每组中的第一个点。

1. 两个点确定$100$个球中的$42$个，三个点确定另外$58$个。`Ball`平均需要$2.47$轮，至多需要$4$轮。
2. 平均值是$151$步，最大数是$211$，步数为$500$步。从$A$中的起点@prop:chad-rate开始，得到$d(c_i, c) \le r/\sqrt{i}$，所以$(r/0.01)^2$步总是足够。当$r = 1.5$时，这些数是$22\,500$。因此在这些集合中，这个规则比界限快得多。
:::

::: solution exr:chad-lean
写出$z - m = \frac{1}{2}((z - x) + (z - y))$和$x - y = (z - y) - (z - x)$。需要证明的命题是向量$z - x$与$z - y$的平行四边形法则。

```lean
example {V : Type*} [NormedAddCommGroup V] [InnerProductSpace ℝ V] (x y z : V) :
    ‖z - (1 / 2 : ℝ) • (x + y)‖ ^ 2 =
      1 / 2 * ‖z - x‖ ^ 2 + 1 / 2 * ‖z - y‖ ^ 2 - 1 / 4 * ‖x - y‖ ^ 2 := by
  have h := parallelogram_law_with_norm ℝ (z - x) (z - y)
  have h₁ : z - (1 / 2 : ℝ) • (x + y) = (1 / 2 : ℝ) • ((z - x) + (z - y)) := by module
  have h₂ : (z - x) - (z - y) = -(x - y) := by abel
  rw [h₂, norm_neg] at h
  rw [h₁, norm_smul, mul_pow]
  norm_num
  linarith
```
:::
