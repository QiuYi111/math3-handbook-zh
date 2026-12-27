---
title: 答案与解法
---

## 自我检查

::: answer chk:sdf-examples
1. $z \, dz = -dw/w^3$，在$0$处有单零点，在$\infty$处有三阶极点。$dz/z = -dw/w$，在$0$和$\infty$处有单极点，无零点。
2. 由@eq:sdf-genus-two-infinity，$x^2 \, dx/y = -du/(u v) = -2 \, dv/(u (1 - 6u^5))$。由于$u$在$\infty$处有二重零点，所以这是二重极点。零点为$(0, i)$和$(0, -i)$，都是二重的，因为$x$在那里是坐标图。
3. $dz' = 2 \, dz$，即$dz$的常数倍，如@prop:sdf-torus-dz所述。
:::

::: answer chk:sdf-forms
1. $dx = \frac{1}{2} \, dz + \frac{1}{2} \, d\bar{z}$。由@eq:sdf-type-split取$P = x$和$Q = y$，得$x \, dx + y \, dy = \frac{1}{2} \bar{z} \, dz + \frac{1}{2} z \, d\bar{z}$。
2. $f = z \bar{z}$，所以$\bar{\partial} f = z \, d\bar{z}$且$\partial \bar{\partial} f = dz \wedge d\bar{z} = -2i \, dx \wedge dy$。这与@eq:sdf-laplace一致，因为$\Delta f = 4$。
3. $d\bar{f} = \overline{df}$，且共轭交换两种类型，所以$\bar{\partial} \bar{f} = \overline{\partial f} = 0$。于是由@prop:sdf-holomorphic-dbar知$\bar{f}$全纯。
:::

::: answer chk:sdf-holomorphic
1. 在$0$处阶为$2$，在$1$处阶为$-1$。在$\infty$处形式为$-dw/(w^3 (1 - w))$，阶为$-3$。其他各处的阶都为$0$，总和为$-2$。
2. 这里 $g = 3$，基是 $dx/y$，$x \, dx/y$，$x^2 \, dx/y$。由 @eq:sdf-hyperelliptic-infinity $dx/y = -u^2 \, du/v$，所以在 $\infty$ 上的两个点处各有二重零点，且无其他零点。
3. 除去来自 $f_y = 4y^3$ 的因子 $1/4$，它们分别是 $dx/y^3$、$x \, dx/y^3$ 和 $y \, dx/y^3 = dx/y^2$。
:::

::: answer chk:sdf-degree
1. $d\wp = \wp' \, dz$。它在 $[0]$ 处有三阶极点，并在三个半周期点（@exr:rsurf-torus-orders）处有单零点。次数为 $3 - 3 = 0 = 2 \cdot 1 - 2$。
2. $2g - 2 = 1 + 5 = 6$，所以 $g = 4$。
3. 零点是曲线与直线$X = 0$的交点，其中$Y^3 Z = 0$。在$(0 : 0 : 1)$处，函数$y$是坐标图，且$x = -y^3 + \cdots$，因此阶数为$3$。在$(0 : 1 : 0)$处使用@ex:sdf-klein-zeros上的坐标图$r = X/Y$。在那里，$t = Z/Y$的阶数为$3$，所以$x = r/t$的阶数为$-2$，$\omega_1$的阶数为$3$。因此阶数为$1$，和为$4$。
:::

::: answer chk:sdf-integration
1. $d(d\bar{z}) = 0$。沿一条路径积分，该路径沿途提升从$0$到$\lambda$，积分是$\bar{\lambda}$。所以周期是数$\bar{\lambda}$，其中$\lambda \in \Lambda$。
2. 在每个点$df/f = d \log f$附近，取$\log f$的一个全纯分支。沿闭路延拓该分支。回到终点时，$e^{\log f}$又变回$f$，因此$\log f$改变了$2 \pi i n$，其中$n \in \mathbb{Z}$。这就是积分。
3. 根是 $2, 1, -2$，积分是 $\pi/M(\sqrt{4}, \sqrt{1}) = \pi/M(2, 1)$。算术-几何平均值是 $(1.5, \; 1.414214)$ 和 $(1.457107, \; 1.456475)$，所以 $M(2, 1) \approx 1.45679$，积分约为 $2.15652$。
:::

::: answer chk:sdf-residues
1. $z^3/(z^2 - 1) = z + \frac{1}{2} \big( \frac{1}{z - 1} + \frac{1}{z + 1} \big)$，所以$1$和$-1$处的留数是$\frac{1}{2}$。当$|z|$很大时，$1/z$的系数是$1$，因此$\infty$处的留数是$-1$。总和是$0$。
2. 第一种情况不可能，因为单极点的留数不可能为$0$，否则它就会等于整个和。第二种情况可能：$dz$在$\mathbb{P}^1$上有一个极点，即$\infty$处的二阶极点。
3. 唯一的极点是$\infty$，所以由@thm:sdf-residue-theorem，该处的留数为$0$。在其他所有点处，该微分是全纯的，留数为$0$。
:::

::: answer chk:sdf-star
1. $\star (dz/z) = -i \, dz/z = -i \, dr/r + d\theta$。由于$dz/z = dr/r + i \, d\theta$且$\star$把实形式映到实形式，因此$\star (dr/r) = d\theta$，$\star d\theta = -dr/r$。
2. 由@prop:sdf-star-conformal$i \star \omega = \omega^{1,0} - \omega^{0,1}$可知。所以$\omega + i \star \omega = 2 \omega^{1,0} = (P - iQ) \, dz$。
3. 圆环面的面积是$1$。由@eq:sdf-pointwise，$\| dx \|^2 = 1$，且$\langle dx, dz \rangle = \langle dx, dx + i \, dy \rangle = 1$。
:::

## 练习题

::: solution exr:sdf-dz-infinity
1. $dz = -dw/w^2$在$\infty$处的阶为$-2$。形式$z^n \, dz$在$0$处的阶为$n$，且它是$-w^{-n - 2} \, dw$，因此它在$\infty$处的阶为$-n - 2$。
2. 设$a$和$b$分别为$p$和$q$的首项系数。对于$w \to 0$，$R(1/w) = w^{\deg q - \deg p} (a/b + O(w))$。乘以$-dw/w^2$。
3. $p$与$q$在$\mathbb{C}$中的零点给出有限点处的阶，其和为$\deg p - \deg q$。加上$\operatorname{ord}_\infty (R \, dz) = \deg q - \deg p - 2$得$-2$。
:::

::: solution exr:sdf-rational-residues
1. $\frac{1}{z^2 + 1} = \frac{1}{2i} \big( \frac{1}{z - i} - \frac{1}{z + i} \big)$，所以$\frac{1}{2i}$处的留数为$i$，$-\frac{1}{2i}$处的留数为$-i$。在坐标图$w$中，$\omega = -dw/(1 + w^2)$。所以在$\infty$处，阶为$0$，留数为$0$。
2. $\frac{z}{z^2 + 1} = \frac{1}{2} \big( \frac{1}{z - i} + \frac{1}{z + i} \big)$，两个点处的留数都是$\frac{1}{2}$。在$\infty$处，$z \, \omega = -dw/(w (1 + w^2))$有一个单极点，留数为$-1$。两个和分别是$\frac{1}{2i} - \frac{1}{2i} + 0 = 0$和$\frac{1}{2} + \frac{1}{2} - 1 = 0$。
:::

::: solution exr:sdf-rotation-form
1. 这里$P = -y$，$Q = x$，所以$\frac{1}{2} (P - iQ) = -\frac{i}{2} (x - iy) = -\frac{i}{2} \bar{z}$。由@eq:sdf-type-split，$\omega^{1,0} = -\frac{i}{2} \bar{z} \, dz$，且$\omega^{0,1} = \frac{i}{2} z \, d\bar{z}$。两者都不为$0$，所以$\omega$两种类型都没有。
2. 由@eq:sdf-area，$\partial \omega = d(\omega^{0,1}) = \frac{i}{2} \, dz \wedge d\bar{z} = dx \wedge dy$。$\bar{\partial} \omega = d(\omega^{1,0}) = -\frac{i}{2} \, d\bar{z} \wedge dz = dx \wedge dy$。和为$2 \, dx \wedge dy = d\omega$。
3. $\star \omega = -Q \, dx + P \, dy = -x \, dx - y \, dy$.
:::

::: solution exr:sdf-cubic
1. 在三个点$y$处是一个坐标图，因为$h'(x) = 3x^2 - 1$在这些点处取值为$-1$、$2$和$2$。由$2y \, dy = (3x^2 - 1) \, dx$可得$dx/y = 2 \, dy/(3x^2 - 1)$，且无零点或极点。在其他仿射点处，$x$是一个坐标图，且$y \neq 0$成立。对于$\infty$，取@eq:sdf-hyperelliptic-infinity。由$g = 1$和$j = 0$可知，$dx/y = -du/v$在$v^2 = u^4 h(1/u) = u - u^3$上成立。在$\infty$处，$u = v = 0$、$v$是一个坐标图，且$du/v = 2 \, dv/(1 - 3u^2)$既无零点也无极点。
2. 由第 1 部分，$dx = y \cdot dx/y$具有函数$y$的阶数。所以它在满足$y = 0$的三个点处有单零点。在$\infty$处，$y = v/u^2$的阶数为$1 - 4 = -3$，所以$dx$有$3$阶极点，而次数为$0$。当$dy = \frac{1}{2} (3x^2 - 1) \, dx/y$时，零点就是满足$x = \pm 1/\sqrt{3}$的点。在这些点处$y^2 = x(x^2 - 1) \neq 0$，所以它们是四个单零点。在$\infty$处，$x = 1/u$的阶数为$-2$，所以$dy$有$4$阶极点。次数为$4 - 4 = 0$。
:::

::: solution exr:sdf-dbar-rules
1. $df_p = (\partial f)_p + (\bar{\partial} f)_p$是$\mathbb{C}$-线性映射与反线性映射$T_p X \to \mathbb{C}$的和。若$\bar{\partial} f = 0$，则$df_p$是$\mathbb{C}$-线性的。若$df_p$是$\mathbb{C}$-线性的，则$(\bar{\partial} f)_p = df_p - (\partial f)_p$既是反线性的又是$\mathbb{C}$-线性的。这样的映射$\ell$满足$i \, \ell(v) = \ell(Jv) = -i \, \ell(v)$，所以它是$0$。
2. 取$d(fg) = f \, dg + g \, df$中类型为$(0, 1)$的部分。乘以一个函数保持类型。
:::

::: solution exr:sdf-orders-infinity
1. $x$在$\infty$处有阶为$2$的极点，因此$\operatorname{ord}_\infty (dx) = -2 - 1 = -3$，且$\operatorname{ord}_\infty (dx/y) = -3 + 5 = 2$。
2. $\operatorname{ord}_\infty (x^i y^j \, dx) = -2i - 5j - 3$.
3. 在点$(a, 0)$处，有$a^5 = 1$，$y$是坐标图，$x \neq 0$，且$dx = 2y \, dy/(5x^4)$的阶为$1$。因此$x^i y^j \, dx$的阶为$j + 1$，我们需要$j \geq -1$。在其他仿射点处，$i \geq 0$没有极点。在$\infty$处，我们需要$2i + 5j + 3 \leq 0$。对$j \geq 0$这不成立，对$j = -1$它给出$i \leq 1$。所以这些形式是$dx/y$和$x \, dx/y$。
:::

::: solution exr:sdf-residue-algebra
1. 若【$F = \sum a_n z^n$】，则【$F' = \sum n a_n z^{n - 1}$】，且【$z^{-1}$】的系数是【$0 \cdot a_0 = 0$】。对于【$n \neq -1$】，取【$w^n \, dw = dF$】且【$F = w^{n + 1}/(n + 1)$】，这是【$z$】在【$0$】处的亚纯函数。因此在坐标卡【$z$】中，它是【$F'(z) \, dz$】，其留数为【$0$】。
2. $dw = (h + z h') \, dz$，所以$dw/w = dz/z + (h'/h) \, dz$。第二项在$0$处全纯，因为$h(0) \neq 0$。
3. 在坐标图$z$中，留数是有限多个留数之和。由第1、2部分，它为$c_{-1} \cdot 1$，即坐标图$w$中的留数。这里$\omega = \sum_{n = -m}^{-1} c_n w^n \, dw + \omega_0$和$\omega_0$在$p$处全纯。
:::

::: solution exr:sdf-zeros-pencil
1. 由@ex:sdf-genus-two，$dx/y$在仿射点处无零点，$x \, dx/y$在$\infty$处也无零点。所以$x \, dx/y$的零点就是函数$x$的零点，即$(0, i)$和$(0, -i)$处的单零点。
2. 在$\infty$处，函数$x - a$有$2$阶极点，而$dx/y$有二重零点，因此$\omega_a$的阶为$0$。在仿射点处，其零点就是$x - a$的零点。当$a^5 \neq 1$时，这些零点是$(a, \pm \sqrt{a^5 - 1})$处的两个单零点。当$a^5 = 1$时，$y$是$(a, 0)$和$x - a = y^2/(5a^4) + \cdots$处的坐标图，因此$(a, 0)$处有一个二重零点。
3. 设 $\omega = (c_0 + c_1 x) \, dx/y$。在仿射点 $p = (x_0, y_0)$ 处，它恰好在 $c_0 + c_1 x_0 = 0$ 时为零，因此是 $\omega_{x_0}$ 的倍数。在 $\infty$ 处，$dx/y$ 为零而 $x \, dx/y$ 不为零，因此 $\omega$ 恰好在 $c_1 = 0$ 时为零，且是 $dx/y$ 的倍数。
:::

::: solution exr:sdf-pullback
设 $e = e_p$。在$p$处取坐标图$z$，在$F(p)$处取坐标图$w$，且$w = z^e$；令 $\omega = \sum_{n \geq k} c_n w^n \, dw$，且$c_k \neq 0$。则
$$ F^* \omega = \sum_{n \geq k} e \, c_n \, z^{e(n + 1) - 1} \, dz . $$

1. 第一个指数是$e(k + 1) - 1$。只有位于$\omega$的极点之上的点才可能是极点。若它们有极限点$q$，则由连续性，$F(q)$会是$\omega$的极点，且$q$会是$F(q)$上方纤维的极限点。但该纤维是离散的。因此$F^* \omega$是亚纯微分。
2. 指数$e(n + 1) - 1$仅对$n = -1$有$-1$且系数为$e \, c_{-1}$。
3. $F^* dz = n z^{n - 1} \, dz$在$0$处阶为$n - 1$，在$\infty$处阶为$-(n - 1) - 2 = -n - 1$。在两个点处均为$e = n$。该公式给出$n(0 + 1) - 1 = n - 1$和$n(-2 + 1) - 1 = -n - 1$。
:::

::: solution exr:sdf-imaginary-period
1. 令$x = -t$，$-h(-t) = (t + e_1)(t + e_2)(t + e_3)$，这是一个根为$-e_3 > -e_2 > -e_1$的三次多项式，其中$t$取遍$[-e_3, \infty)$。由@eq:sdf-agm-period，该积分等于$\pi/M(\sqrt{-e_3 + e_1}, \sqrt{-e_3 + e_2})$。
2. $T'(x) = c/(x - e_2)^2 > 0$。当$x \to -\infty$时，$T(x) \to e_2$，且$T(e_3) = e_1$。接下来
$$ T - e_1 = \frac{(e_1 - e_2)(e_3 - x)}{x - e_2} , \quad T - e_2 = \frac{(e_1 - e_2)(e_3 - e_2)}{x - e_2} , \quad T - e_3 = \frac{(e_2 - e_3)(x - e_1)}{x - e_2} . $$
积为 $c^2 (x - e_1)(x - e_3)/(x - e_2)^3 = c^2 h(x)/(x - e_2)^4$。所以 $T'(x) \, dx/\sqrt{-h(T(x))} = dx/\sqrt{-h(x)}$，两个积分相等。
3. 在$(e_2, e_1)$上，$h < 0$，且$y = \pm i \sqrt{-h}$。线段的两个提升在$(e_2, 0)$和$(e_1, 0)$处相接，所以合起来构成一个闭路。去程上$dx/y = \mp i \, dx/\sqrt{-h}$。回程上$dx$和$y$都变号，所以积分相同。周期是第 2 部分积分的$\mp 2i$倍。
:::

::: solution exr:sdf-hurwitz-from-degree
1. 将公式@exr:sdf-pullback在$X$的点上相加。$q \in Y$纤维上的和为$\operatorname{ord}_q \omega \sum_{F(p) = q} e_p + \sum_{F(p) = q} (e_p - 1)$，且$\sum_{F(p) = q} e_p = n$由@thm:brc-degree得出。仅有有限项不满足$0$。
2. 若$f$是定义在$Y$上的非常量亚纯函数，则$f \circ F$在$X$上也是亚纯函数，因为$F$是满射。由@thm:sdf-degree在$Y$及在$X$上，得$\deg \omega = 2h - 2$和$\deg (F^* \omega) = 2g - 2$。将此结果代入第一部分。
:::

::: solution exr:sdf-fermat-forms
1. 这里$f = x^d + y^d - 1$和$dx/y^{d - 1} = d \, dx/f_y$，在仿射部分没有零点。因此$\omega_{a,b}$的零点即为$x^a y^b$的零点。在$x = 0$处，$y^d = 1$，所以$f_y \neq 0$，$x$是一个坐标图，且在这些$d$点处的阶为$a$。同样地，在$d$点处，具有$y = 0$时，阶为$b$。无穷远点处是$(1 : \eta : 0)$与$\eta^d = -1$。在@eq:sdf-plane-infinity的坐标图中，有$G = 1 + s^d - t^d$和$G_s = d s^{d - 1} \neq 0$，所以$t$是一个坐标图。对于$P = x^a y^b$，有$Q = t^{d - 3 - a - b} s^b$与$s = \eta \neq 0$在该点处，因此阶为$d - 3 - a - b$。
2. 和是 $d \, (a + b + d - 3 - a - b) = d(d - 3)$，以及 $2g - 2 = (d - 1)(d - 2) - 2 = d^2 - 3d$。
3. 这两个映射都来自$\mathbb{P}^2$的线性映射，因此它们是$C$的自同构。第一个将$\omega_{a,b}$拉回$\zeta^{a + 1} \omega_{a,b}$，第二个将$\zeta^{b - (d - 1)} \omega_{a,b} = \zeta^{b + 1} \omega_{a,b}$拉回@prop:sdf-star-conformal。一个自同构通过$\langle \omega_{a,b}, \omega_{a',b'} \rangle$保持内积。所以$\zeta^{a - a'}$等于$\zeta^{b - b'}$乘以自身。指数位于$-(d - 3)$与$d - 3$之间，因此因子仅为$1$当且仅当$a = a'$和$b = b'$成立。否则内积为$0$。
:::

::: solution exr:sdf-single-pole
1. 设$f$为这样的函数。则$f \omega$恰好有一个极点，是一个位于$p$和$\operatorname{Res}_p (f \omega) \neq 0$的单极点。这与@thm:sdf-residue-theorem相矛盾。
2. 在仿射点$dx/y$的阶为$0$，由@prop:sdf-hyperelliptic-differentials的证明可知。在$\infty$上的点处取$x^{g - 1} \, dx/y = -du/v$，该点在此处的阶为$0$。
3. 由@cor:brc-simple-pole可知，这样的函数是一个双全纯映射$X \to \mathbb{P}^1$。则$X$的亏格为$0$，矛盾。
:::

::: solution exr:sdf-upper-bound
1. $\bar{\omega}$是闭的，所以$d(F \bar{\omega}) = dF \wedge \bar{\omega} = \omega \wedge \bar{\omega} + \bar{\eta} \wedge \bar{\omega}$。最后一项是$0$，因为两个因子都是$(0, 1)$型。在无边界$X$上用斯托克斯定理，得$i \int_X \omega \wedge \bar{\omega} = 0$，所以$\omega = 0$。共轭方程是$\eta + \bar{\omega} = d\bar{F}$，同样的论证给出$\eta = 0$。
2. $\Omega(X)$和$\overline{\Omega(X)}$的形式是闭合的，且由@prop:sdf-orthogonal知其和为直和。该映射是线性的。若$\omega + \bar{\eta}$的所有周期都是$0$，则它由@thm:sdf-period-map是$dF$，且由第1部分可知它是$0$。空间$\operatorname{Hom}(\mathbb{Z}^{2g}, \mathbb{C})$的维数是$2g$。共轭将$\Omega(X)$的一个基映射到$\overline{\Omega(X)}$的一个基，因此$2 \dim \Omega(X) \leq 2g$。
:::

::: solution exr:sdf-three-kinds
1. 设$\gamma_1$和$\gamma_2$是从$p_0$到$p$在$X \setminus P$中的两条路径。两个积分之差等于沿闭合路径$\gamma_1 \gamma_2^{-1}$的积分，这是闭形式$\omega$在$X \setminus P$上的一个周期。绕$q$的一个小圆圈得到$2 \pi i \operatorname{Res}_q \omega$，由@prop:sdf-residue-chart给出。
2. $dx/y$是第一类（@exr:sdf-cubic）。$x \, dx/y$在仿射部分是全纯的。在$\infty$处它是$-u^{-1} \, du/v$，带有$\operatorname{ord} u = 2$，因此有一个二阶极点。它是唯一的极点，所以其留数为$0$，该微分属于第二类。$dx/((x - 2) y)$在$(2, \sqrt{6})$和$(2, -\sqrt{6})$处有单极点，留数分别为$1/\sqrt{6}$和$-1/\sqrt{6}$。在$\infty$处因子$1/(x - 2)$有二重零点，因此没有极点。这是一个第三类微分。
3. 在以极点为中心的图表中，$\omega = \sum_{n \geq -m} c_n z^n \, dz$与$c_{-1} = 0$。然后$\sum_{n \neq -1} c_n z^{n + 1}/(n + 1)$是在圆盘上的亚纯原函数。每个在孔洞圆盘中的$\int \omega$的分支与其相差一个常数。
4. 兰兰规定了奇点的位置以及无穷远点的形式，包含对数项，其系数之和为$0$，且$2g$周期的实部。她得出积分存在，并且仅相差一个常数。因此，残差之和是积分的唯一条件。一个函数是其所有周期均为$0$的二类积分。这是一个更强的要求，而@eq:sdf-pole-constraint说明了极点应满足的条件。第四章证明了兰兰从狄利克雷原理中所获得的存在性。
:::

::: solution exr:sdf-fermat-periods
1. 在$\gamma$，$y = (1 - x^d)^{1/d}$。利用$t = x^d$，$x^{r - 1} \, dx = \frac{1}{d} t^{r/d - 1} \, dt$和$y^{s - d} = (1 - t)^{s/d - 1}$。所以积分是$\frac{1}{d} \int_0^1 t^{r/d - 1} (1 - t)^{s/d - 1} \, dt$。
2. $\gamma$从$(0, 1)$到$(1, 0)$，$A \gamma$从$(0, 1)$到$(\zeta, 0)$，$B \gamma$从$(0, \zeta)$到$(1, 0)$，$A B \gamma$从$(0, \zeta)$到$(\zeta, 0)$。在$\partial \kappa$中，点$(0, 1)$的系数是$-1 + 1$，$(1, 0)$的系数是$1 - 1$，$(\zeta, 0)$的系数是$-1 + 1$，$(0, \zeta)$的系数是$1 - 1$。
3. $A^* \omega_{r,s} = \zeta^r \omega_{r,s}$和$B^* \omega_{r,s} = \zeta^{s - d} \omega_{r,s} = \zeta^s \omega_{r,s}$。因此，沿$\kappa$的积分是$1 - \zeta^r - \zeta^s + \zeta^{r + s} = (1 - \zeta^r)(1 - \zeta^s)$倍的沿$\gamma$的积分。沿$A^j B^k \kappa$还有额外因子$\zeta^{jr + ks}$。
4. 对于$d = 3$，一种形式是$\omega_{1,1} = dx/y^2$。因子$\zeta^{j + k}$是$1, \zeta, \zeta^2$，生成群$\mathbb{Z}[\zeta] = \mathbb{Z} + \mathbb{Z} \zeta$。由于$(1 - \zeta)^2 = - 3 \zeta$，晶格是$\frac{1}{3} (1 - \zeta)^2 B(\frac{1}{3}, \frac{1}{3}) \cdot \mathbb{Z}[\zeta] = B(\frac{1}{3}, \frac{1}{3}) \cdot \mathbb{Z}[\zeta]$。
:::

::: solution exr:sdf-compute
1. $I = 2.62205755429212$的误差约为$\pi/a_n$、$-1.9 \cdot 10^{-2}$、$-3.7 \cdot 10^{-5}$和$-1.3 \cdot 10^{-10}$，针对$n = 1, 2, 3$，而对于$n = 4$，在双精度下值是精确的。因此四步足够，三步在第十位小数上会差一个单位。
2. 利用$x = 1/\cos^2 s$、$dx = 2 x \tan s \, ds$和$x^3 - x = x (x - 1)(x + 1) = x \tan^2 s \, (x + 1)$。因此得$dx/\sqrt{x^3 - x} = 2 \sqrt{x/(x + 1)} \, ds = 2 \, ds/\sqrt{1 + \cos^2 s}$。梯形法则在$4$步时的误差为$7.8 \cdot 10^{-7}$，在$8$步时的误差为$4.2 \cdot 10^{-13}$，在$16$步时仅剩舍入误差。被积函数是偶函数，且具有周期$\pi$。因此，在$[0, \pi/2]$上的规则等于在完整周期上使用两倍步数时规则的一半。该函数在实轴附近的一个带状区域内是全纯的，对于此类周期函数，随着步数增加，误差呈几何级数递减。
3. 程序返回$\pm 5.24411510858424$，其值为$\pm 2I$，而$y$恢复为其初始值。将循环缩小至段落$[-1, 0]$得到$2 \int_{-1}^0 dx/\sqrt{x^3 - x}$，映射$x \mapsto -1/x$将此结果转化为$2I$。
:::

::: solution exr:sdf-lean
该引理需要$0$位于半径为$1$的开球内。函数$(z - 0)^{-1}$的积分通过`simp`变为$z^{-1}$的积分。

```lean
import Mathlib.MeasureTheory.Integral.CircleIntegral

open Complex

example : (∮ z in C(0, 1), z⁻¹) = 2 * Real.pi * I := by
  have h : (0 : ℂ) ∈ Metric.ball (0 : ℂ) 1 := by simp
  simpa using circleIntegral.integral_sub_inv_of_mem_ball h
```
:::
