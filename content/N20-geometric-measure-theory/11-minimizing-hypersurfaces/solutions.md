---
title: 答案与解法
---

## 自我检测

::: answer chk:mnsr-opening
1. 我们需要$1 - \sin \frac\theta2 = \frac12$，所以$\theta = 60°$。
2. 三角不等式为$|a - b| < |a| + |b|$。它严格成立，因为$0 < \theta < 180°$，所以两个方向不相反。
3. 两个边界都有无限面积，因此无法比较它们。我们仅比较在有界集上不同的集合。
:::

::: answer chk:mnsr-minimizers
1. 它不是$\mathbb{R}^2$中的极小化器，因为$\emptyset$是周长为$0$的竞争集合。在边界点附近的一个小圆盘内，边界是一段弧。我们把这段弧的一部分换成它的弦，弦更短。所以它在局部也不是极小化器。
2. 是的。如果$W \Subset V$，那么$W \Subset U$，而$W$中的竞争者是相同的。
3. 它使用了@prop:mnsr-density为$E_j$的下界。圆盘$E_j = B(\frac1j e_1, \frac1j)$具有$0 \in \partial E_j$和$|E_j| \to 0$。
:::

::: answer chk:mnsr-graphs
1. $\mathbb{R}^n$中的竞争集合可能在$\partial D \times \mathbb{R}$附近与$E$不同。在那里，场$X$没有定义。
2. 弱方程为@eq:mnsr-weak-equation。这里$u'$在$x < 0$时等于$-1$，在$x > 0$时等于$1$。该积分等于$\frac{1}{\sqrt2} \big( \int_0^\infty \varphi' - \int_{-\infty}^0 \varphi' \big) = -\sqrt2 \, \varphi(0)$，而它对所有$\varphi$都不等于$0$。
3. 在$(0, 0)$上，有$\nabla u = 0$和$\nu = (0, 0, 1)$。在$(\frac\pi4, 0)$上，有$\nabla u = (-1, 0)$和$\nu = \frac{1}{\sqrt2} (1, 0, 1)$。
:::

::: answer chk:mnsr-epsilon
1. 在每个边界点处，法向量为$\nu'$，球内边界的面积为$\omega_{n-1}$。所以过剩量为$\omega_{n-1} |\nu' - \nu|^2$。它仅在$\nu' = \nu$时等于$0$。
2. 质量的上界。在$B(0, r)$中，十字形集合的长度为$4r$，而一条线段的长度为$2r$。对所有$r$，其商为$2$。倾斜过剩量也不小：当两条线段中的一条的长度为$T$时，另一条线段的长度为$|P_S - P_T|^2 = 2$。
3. 不对，它通过反证法表明存在一个数。紧致性定理并未给出收敛速度。
:::

::: answer chk:mnsr-cones
1. 增长量为$0$。向量$y - x$与边界相切，对所有半径，其商为$\omega_{n-1}$。
2. 边界在$Q \times \mathbb{R}$中是一个光滑函数图像，所以所有点都是正则点。每个爆破锥都是一个半空间，它的法向量等于曲面在该点处的法向量。
3. 由@thm:mnsr-cones的第1部分可知，其值不小于$1$。降维锥是一个极小锥，它在$0$处的密度为$\Theta_\infty(E)$。若它不是半空间，则它是奇异的，于是@exr:mnsr-density-gap给出$\Theta_\infty(E) \ge 1 + \varepsilon$。所以不存在介于$1$与$1 + \varepsilon$之间的值。
:::

::: answer chk:mnsr-dimension-reduction
1. 对$n = N$，第3部分会断定对一切$s > 0$都有$\mathcal{H}^s(\operatorname{sing}(E)) = 0$。具有这一性质的集合可以含有极限点，例如$\{ 0 \} \cup \{ \frac1j \}$。第2部分排除了这种情况。
2. 在最后一步中，由$\mathcal{H}^\sigma(\operatorname{sing}(C)) > 0$与$\sigma > 0$可得点$p \ne 0$。对于$\sigma = 0$，集合$\{ 0 \}$具有正测度，可能不存在这样的点。
3. 该定理的假设仅在$N \le k$时成立。因此，此方法所给出的界限并不优于$n - k$。
:::

::: answer chk:mnsr-low
1. 不是。由@ex:mnsr-strip可知，该带状区域不是平面中的极小化器。
2. 集合$C$位于每条射线的一侧。因此，每条射线都把$C$中的一个扇区与补集中的一个扇区分开。转一圈之后我们回到第一个扇区，所以变化的次数是偶数。
3. 对所有 $n \ge 4$而言，对于 $n = 4$，奇点是孤立的，而对于 $n \ge 5$，一个点的维数为 $0 \le n - 4$。
:::

::: answer chk:mnsr-almost
1. 是的，一个集合与其补集具有相同的周长，且$E^c \Delta F^c = E \Delta F$。
2. 修复不得改变球$B$中的$F$。这个球可能与两个球$B_i$中的一个相交，此时我们改用另一个球。
3. 不。我们可以假设在角处$E$的角度等于$\theta < 180°$，根据答案1。设各边为线段。在距离$t$处切割可节省$s(\theta) \, t$，并改变面积$\frac12 t^2 \sin \theta$。对于小的$t$，有$s(\theta) \, t > \frac12 \Lambda t^2 \sin \theta$。对于曲线边，节省的长度变化仅包含相对于$t$而言很小的项。
:::

::: answer chk:mnsr-computing
1. 含有因子$u_x$或$u_y$的项都为零。其余部分是$d_{xx} + d_{yy}$，所以此时用牛顿法解拉普拉斯方程来求变化量。
2. 每条长度为 $t$ 的边花费 $\sqrt2 \, t$，弦也是如此，该弦是水平的，长度为 $\sqrt2 \, t$。切割节省了 $\sqrt2 \, t$。
3. 在$Q$的两侧，函数不是有限的，因此没有数据。靠近这些区域，导数无界，中心差分的误差也无界。
:::

## 练习题

::: solution exr:mnsr-right-angle
三角形的面积是$a = \frac12 t^2$，所以$t = \sqrt{2a}$。由@eq:mnsr-saved可知，切割节省了$(2 - \sqrt2) \sqrt{2a} = 2(\sqrt2 - 1) \sqrt{a}$，约为$0.82843 \sqrt a$。
:::

::: solution exr:mnsr-half-space
该场域$X = \nu$的长度为$1$，散度为$0$，且在$\partial H$处等于$\nu_H$。设$F$为$W$中的一个参赛者，具有$P(F; W) < \infty$和$A = \overline{H \Delta F}$。取$\zeta \in C_c^\infty(W)$，其具有$0 \le \zeta \le 1$和$\zeta = 1$，且位于$A$附近。由于$\operatorname{div}(\zeta \nu) = 0$在$A$成立，两个集合对$\operatorname{div}(\zeta \nu)$的积分相同。所以
$$ \int \zeta \, d|D1_H| = \int \zeta \, \nu \cdot \nu_F \, d|D1_F| \le \int \zeta \, d|D1_F| . $$
在$A$之外，两个量值一致。因此$P(H; A) \le P(F; A)$，即为@eq:mnsr-compact-form。
:::

::: solution exr:mnsr-complement
如果$F$是$E^c$在$W$中的竞争者，那么$F^c$是$E$的竞争者，因为$E \Delta F^c = E^c \Delta F$。周长在互补变换下不变。所以$P(E^c; W) = P(E; W) \le P(F^c; W) = P(F; W)$。条件@eq:mnsr-boundary也不会改变。

交点通常不是最小值点。@ex:mnsr-strip所示的条带是两个半平面的交集。
:::

::: solution exr:mnsr-saddle
我们有 $|\nabla u|^2 = 4x_1^2 + 4x_2^2 = 4s^2$ 和 $s = |x|$。所以面积是
$$ 2\pi \int_0^\rho s \sqrt{1 + 4s^2} \, ds = \frac\pi6 \Big( (1 + 4\rho^2)^{3/2} - 1 \Big) = \pi\rho^2 + \pi\rho^4 + O(\rho^6) . $$
我们用了$(1 + q)^{3/2} = 1 + \frac32 q + \frac38 q^2 + O(q^3)$和$q = 4\rho^2$。
:::

::: solution exr:mnsr-two-planes
边界失去两个面积为$\omega_{n-1} R^{n-1}$的圆盘。它获得圆柱的侧表面，面积为$(n-1) \omega_{n-1} R^{n-2} d$。周长当且仅当$2R > (n-1) d$时减少，即
$$ \frac Rd > \frac{n-1}{2} . $$
所以$E$不是$\mathbb{R}^n$中的极小值点。对于$n = 2$，条件$2R > d$就是@ex:mnsr-strip中的条件，其中$L = 2R$。
:::

::: solution exr:mnsr-upper-bound
设 $B_\rho = B(x, \rho)$。由 @eq:mnsr-cap-bound对 $E$及其补集成立。
$$ P(E; B_\rho) \le \mathcal{H}^{n-1}(E \cap \partial B_\rho) , \qquad P(E; B_\rho) \le \mathcal{H}^{n-1}(\partial B_\rho \setminus E) $$
对几乎每一个$\rho < r$而言，右边各项之和为$n \omega_n \rho^{n-1}$。因此$P(E; B_\rho) \le \frac12 n \omega_n \rho^{n-1}$。令$\rho$沿此类射线趋于$r$。则$P(E; B_\rho) \to P(E; B_r)$，因为球体$B_\rho$填满$B_r$。

对于$n = 2$，其界限是$\pi r$，即半圆。一个半平面的直径是$2r$。
:::

::: solution exr:mnsr-infinite-volume
若$\partial E = \emptyset$，则$\mathbb{R}^n$是第11.2节中不相交的开集$U_1$与$U_0$的并集。它连通且$|E| > 0$，因此$U_1 = \mathbb{R}^n$与$E$的补集是一个零测集。若存在一点$x \in \partial E$，则对所有$r > 0$有$|E| \ge |E \cap B(x, r)| \ge c_n r^n$，由@prop:mnsr-density可知。在两种情况下均有$|E| = \infty$。
:::

::: solution exr:mnsr-revolution
1. 设$g$光滑且具有紧支集。函数$\rho + \varepsilon g$在$\varepsilon = 0$处的面积导数为
$$ 2\pi \int \Big( g \sqrt{1 + \rho'^2} + \frac{\rho \rho' g'}{\sqrt{1 + \rho'^2}} \Big) ds = 2\pi \int g \, \Big( \sqrt{1 + \rho'^2} - \Big( \frac{\rho \rho'}{\sqrt{1 + \rho'^2}} \Big)' \, \Big) ds . $$
所以括号是$0$。我们有$\big( \rho' (1 + \rho'^2)^{-1/2} \big)' = \rho'' (1 + \rho'^2)^{-3/2}$。所以括号是$(1 + \rho'^2)^{-3/2} \big( (1 + \rho'^2)^2 - \rho'^2 (1 + \rho'^2) - \rho \rho'' \big)$，这就是$(1 + \rho'^2)^{-3/2} (1 + \rho'^2 - \rho\rho'')$。这得到了方程。

函数$q = \rho (1 + \rho'^2)^{-1/2}$的导数是$\rho' (1 + \rho'^2)^{-3/2} (1 + \rho'^2 - \rho\rho'') = 0$。因此$q = a$加上一个常数$a > 0$，且$\rho \ge a$。该方程给出$\rho'' = \frac{1 + \rho'^2}{\rho} = \frac{\rho}{a^2}$。所以$\rho(s) = c_1 e^{s/a} + c_2 e^{-s/a}$。条件$\rho^2 - a^2 \rho'^2 = a^2$给出$4 c_1 c_2 = a^2$，而$\rho > 0$给出$c_1, c_2 > 0$。代入$c_1 = \frac a2 e^{-b/a}$后，结果为$\rho(s) = a \cosh \frac{s-b}{a}$。每一个这样的函数都是一个解。
2. 不对。由@cor:mnsr-low可知，$\mathbb{R}^3$中边界非空的极小值元是一个半空间。
:::

::: solution exr:mnsr-arc
1. 设$g > 0$为一个解。乘以$\sin \frac{\pi\varphi}{\theta}$，并分部积分两次。边界项消失，得$\lambda \int g \sin \frac{\pi\varphi}{\theta} = \frac{\pi^2}{\theta^2} \int g \sin \frac{\pi\varphi}{\theta}$。该积分大于零，故$\lambda = \frac{\pi^2}{\theta^2}$。对于此$\lambda$，解为$g = c \sin \frac{\pi\varphi}{\theta}$，具有$c > 0$。
2. 在极坐标下 $\Delta u = r^{\alpha-2} (\alpha^2 g + g'')$。所以 $-g'' = \alpha^2 g$，而第1部分给出 $\alpha = \pm\frac\pi\theta$。度数为 $1$ 仅适用于 $\alpha = 1$，即 $\theta = \pi$。该函数是到半平面边界的距离的倍数。
:::

::: solution exr:mnsr-plane
由@cor:mnsr-low$\operatorname{sing}(E) = \emptyset$可知。在每个点$\partial E$附近，函数的图像可视为其切线的图形，且函数是仿射的，由@thm:mnsr-lipschitz-smooth可知。因此，在其每个点$\partial E$附近，函数是一段线段。集合$\partial E$上位于此类线段的直线$l$上的点，且在这些点处$\partial E$是$l$的一部分，该集合在$l$中是开集也是闭集。所以$l \subset \partial E$，且$\partial E$是由若干条直线组成的并集。其中两条直线不能相交，因为公共点不是奇点。因此所有直线彼此平行。

假设至少有两条直线。它们不会聚，因为$\partial E$中每个点都有一个只含一条线段的邻域。所以其中两条是相邻的，它们之间的条带位于$E$或其补集中。不妨设它位于$E$中，因为$E$的补集也是极小值元。设$d$为它的宽度。从$E$中挖去闭条带内一个长为$L > d$的矩形。这节省了$2L - 2d > 0$，如@ex:mnsr-strip所示。矛盾。因此$\partial E$是一条直线。集合$E$位于它的一侧，并且是半空间。
:::

::: solution exr:mnsr-difference
设 $G(p) = \sqrt{1 + |p|^2}$ 和 $p_s = \nabla u + s \nabla w$。则
$$ \nabla G(\nabla v) - \nabla G(\nabla u) = \int_0^1 \frac{d}{ds} \nabla G(p_s) \, ds = A \nabla w , \qquad A(z) = \int_0^1 D^2G(p_s(z)) \, ds . $$
左边的散度是 $0$，因为 $u$ 和 $v$ 满足该方程。矩阵
$$ D^2G(p) = \frac{1}{\sqrt{1 + |p|^2}} \Big( I - \frac{p p^T}{1 + |p|^2} \Big) $$
是对称的。它在方向$p$上的特征值是$(1 + |p|^2)^{-3/2}$，在与$p$正交的方向上是$(1 + |p|^2)^{-1/2}$。因此$A(z)$是对称正定的。
:::

::: solution exr:mnsr-limit
1. 当$j$充分大时，每个紧集都包含在$B(0, R_j)$中。因此由@thm:mnsr-compactness和$U = \mathbb{R}^n$可得一个子列，其极限为$E$，而它是$\mathbb{R}^n$中的极小值元。由第4部分取$x_j = 0$可得$0 \in \partial E$。所以对一切$r$有$|E \cap B(0, r)| \ge c_n r^n$和$|B(0, r) \setminus E| \ge c_n r^n$，且两个体积都是无穷大。
2. 球$E_j = B(\frac1j e_1, \frac1j)$满足$0 \in \partial E_j$和$P(E_j) = n \omega_n j^{1-n} \to 0$。它们收敛到空集。
:::

::: solution exr:mnsr-ball-almost
空集是大球中的一个竞争者，且$P(\emptyset) = 0 < P(B)$。所以$B$不是最小值点。

场$X$是利普希茨的，满足$|X| \le 1$，并且在$\partial B$上$X = \nu_B$。它的散度在$|y| < \rho$处为$\frac n\rho$，在$|y| > \rho$处为$\frac{n-1}{|y|}$。所以$0 \le \operatorname{div} X \le \frac n\rho$几乎处处成立。设$X_h$是$X$与磨光核的卷积。它光滑且有同样的界，并且$X_h \to X$一致成立。设$F$是$B$在球$W$中的竞争集合，且$P(F; W) < \infty$，并取$\zeta \in C_c^\infty(W)$满足$0 \le \zeta \le 1$，在$\overline{B \Delta F}$附近$\zeta = 1$。由@eq:fper-normal
$$ \int \zeta \, d|D1_F| - \int \zeta X_h \cdot \nu_B \, d|D1_B| \ge \int_F \operatorname{div}(\zeta X_h) \, dy - \int_B \operatorname{div}(\zeta X_h) \, dy . $$
这两个集合只在$\zeta = 1$处不同。所以右边是
$$ \int_{F \setminus B} \operatorname{div} X_h \, dy - \int_{B \setminus F} \operatorname{div} X_h \, dy \ge -\frac n\rho |B \setminus F| . $$
设$h \to 0$。则$\int \zeta \, d|D1_B| \le \int \zeta \, d|D1_F| + \frac n\rho |B \Delta F|$，并且在$\overline{B \Delta F}$之外两个测度一致。这是@eq:mnsr-almost，其中$\Lambda = \frac n\rho$对每个半径都成立。

取$F = \emptyset$。大球@eq:mnsr-almost给出$n \omega_n \rho^{n-1} \le \Lambda \omega_n \rho^n$，即$\Lambda \ge \frac n\rho$。
:::

::: solution exr:mnsr-scherk-newton
该程序给出以下最大误差。

| 侧边的步数 | $L = 1$ | $L = 1.3$ | $L = 1.5$ |
| --- | --- | --- | --- |
| $8$ | $0.00069$ | $0.0101$ | $0.110$ |
| $16$ | $0.00018$ | $0.0036$ | $0.078$ |
| $32$ | $0.00005$ | $0.0009$ | $0.029$ |

牛顿法需要$4$、$5$和$6$步才达到$\tau = 10^{-10}$。对于$L = 1.3$，误差的最后两个商是$3.94$，所以可以看阶$2$。对于$L = 1.5$，商是$1.4$和$2.7$，网格太粗，不满足该规律。最大梯度是$\sqrt2 \tan L$，在角点处。它对$L = 1$是$2.2$，对$L = 1.3$是$5.1$，对$L = 1.5$是$19.9$。决定差分误差的高阶导数增长得更快。当$L \to \frac\pi2$时它们无界。
:::

::: solution exr:mnsr-monotone
设$B_r = B(0, r)$。将萨德定理用于$\partial E \setminus \{ 0 \}$上的$|y|$，可知对几乎每个$r$，球面$\partial B_r$与$\partial E$横截相交。我们取这样的$r$，并可要求$p$在$r$处可微。则$\Gamma = \partial E \cap \partial B_r$是球面上的紧致光滑超曲面。设$F$在$B_r$外与$E$一致，在$B_r$内是锥$\{ sy : y \in E \cap \partial B_r, \, 0 < s < 1 \}$。在球面$F$的两侧，它的迹都是$E \cap \partial B_r$。所以球面上没有$F$的周长。在$B_r$中的边界是$\Gamma$上的锥，其面积为
$$ P(F; B_r) = \int_0^r \Big( \frac sr \Big)^{n-2} \mathcal{H}^{n-2}(\Gamma) \, ds = \frac{r}{n-1} \, \mathcal{H}^{n-2}(\Gamma) . $$
集合$F$是竞争集合，所以$p(r) \le P(F; B_r)$。

设$\nabla^T |y|$为$\partial E$上的切向梯度。其长度至多为$1$。在$\partial E$的部分区域上，当它不为$0$时，可应用共面积公式得到
$$ p(\sigma) - p(\rho) \ge \int_\rho^\sigma \int_{\partial E \cap \partial B_r} \frac{1}{\big| \nabla^T |y| \big|} \, d\mathcal{H}^{n-2} \, dr \ge \int_\rho^\sigma \mathcal{H}^{n-2}(\partial E \cap \partial B_r) \, dr . $$
所以$p'(r) \ge \mathcal{H}^{n-2}(\partial E \cap \partial B_r)$对几乎每个$r$成立。结合$p \le \frac{r}{n-1} p'$。

由@prop:mnsr-density$p > 0$。函数$\log p$不减小，因此对于$\rho < \sigma$
$$ \log p(\sigma) - \log p(\rho) \ge \int_\rho^\sigma \frac{p'}{p} \, dr \ge (n-1) \log \frac\sigma\rho . $$
这说明了$\rho^{1-n} p(\rho) \le \sigma^{1-n} p(\sigma)$。
:::

::: solution exr:mnsr-density-gap
由@thm:mnsr-cones的第1部分和$\Theta(E, x) \ge 1$。假设不存在这样的$\varepsilon$。那么在开集$U_j \subset \mathbb{R}^n$中存在极小化者$E_j$，并有点$x_j \in \operatorname{sing}(E_j)$满足$\Theta(E_j, x_j) \to 1$。令$C_j$为$E_j$在$x_j$处的吹胀锥。由@lem:mnsr-singular-limits知它是奇异极小锥，且对所有$s > 0$有$P(C_j; B(0, s)) = \Theta(E_j, x_j) \, \omega_{n-1} s^{n-1}$。

由@thm:mnsr-compactness可知，$C_j$的一个子列收敛到$\mathbb{R}^n$中的极小化者$C$。由@lem:mnsr-singular-limits得$0 \in \operatorname{sing}(C)$。除可数多个$P(C; \partial B(0, s)) = 0$外，对所有$s$都有此式，因此$P(C; B(0, s)) = \lim_j P(C_j; B(0, s)) = \omega_{n-1} s^{n-1}$。于是$\Theta(C, 0) = 1$，再由@cor:mnsr-regular-cone知$0$是$C$的正则点。矛盾。若$\mathbb{R}^n$没有奇异极小化者，则无需证明，每个$\varepsilon$都成立。
:::

::: solution exr:mnsr-lean
```lean
import Mathlib.Analysis.SpecialFunctions.Sqrt
import Mathlib.Tactic

theorem cut_saves (a b c : ℝ) (ha : 0 < a) (hb : 0 < b) (hc : -1 < c) :
    Real.sqrt (a ^ 2 + b ^ 2 - 2 * a * b * c) < a + b := by
  rw [Real.sqrt_lt' (by positivity)]
  nlinarith [mul_pos (mul_pos ha hb) (by linarith : (0 : ℝ) < 1 + c)]
```
证明比较平方：$(a + b)^2 - (a^2 + b^2 - 2abc) = 2ab(1 + c) > 0$。令$c = \cos \theta$，左边是两条射线上距顶点分别为$a$和$b$的两点之间的弦长。因此，每个满足$0 < \theta < 180°$的拐角切割都能省下一些长度，距离不同时也一样。
:::

::: solution exr:mnsr-plane-of-singular-points
1. 由@thm:mnsr-dimension-reduction的第2部分，$\operatorname{sing}(C)$没有极限点。它在缩放下不变，因此它只包含点$0$，且$\operatorname{sing}(C) = \{ 0 \}$。我们两次用到@lem:mnsr-product：$E$是极小化者，且$\operatorname{sing}(E) = \{ 0 \} \times \mathbb{R}^2$。在闭单位球中它是圆盘，其面积为$\pi$。维数是$2 = (N + 2) - N$。因此该界可以达到。
2. 集合$E$在沿$(0, q)$平移和缩放下保持不变。因此对所有$r$有$E_{(0,q),r} = E$，且唯一的吹胀锥是$E$。满足$y \ne 0$的点$(y, q)$是正则点，因此在这些点处的吹胀锥是半空间$\{ (z, q') : z \cdot \nu_C(y) < 0 \}$。
3. 点$0$对$\mathcal{H}^2$而言是零测集。因此由@lem:mnsr-content存在满足$p \ne 0$的$p \in \operatorname{sing}(K)$，以及在$p$处满足$\mathcal{H}^2(\operatorname{sing}(K^*)) > 0$的吹胀锥$K^*$。由@lem:mnsr-split，旋转后有$K^* = K' \times \mathbb{R}$和$\operatorname{sing}(K^*) = \operatorname{sing}(K') \times \mathbb{R}$，其中$K'$是$\mathbb{R}^{N+1}$中的极小锥。若$\mathcal{H}^1(\operatorname{sing}(K')) = 0$，则由@eq:mnsr-product-cover和$\sigma = 2$得到$\mathcal{H}^2(\operatorname{sing}(K^*)) = 0$。所以$\mathcal{H}^1(\operatorname{sing}(K')) > 0$，且在$\operatorname{sing}(K')$中存在点$q \ne 0$。由@lem:mnsr-split，$K'$在$q$处的吹胀锥是$C' \times \mathbb{R}$，其中$\mathbb{R}^N$中有奇异极小锥$C'$。在$K^* = K' \times \mathbb{R}$的点$(q, 0)$处取相同半径，得到吹胀锥$C' \times \mathbb{R} \times \mathbb{R} = C' \times \mathbb{R}^2$。
4. 若$\operatorname{sing}(K) = \{ 0 \}$，则不存在点$p \ne 0$，在$0$处的吹胀仍是$K$。没有一步能降低维数。
:::
