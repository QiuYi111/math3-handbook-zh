---
title: 答案与解法
---

## 自我检查

::: answer chk:frb-plane-fields
1. 由@eq:frb-kernel-frame、$\partial/\partial x$和$\partial/\partial y + x \, \partial/\partial z$即可得出。
2. $(dz - y \, dx)(\partial/\partial z) = 1$。竖直向量$c \, \partial/\partial z$给出$c$，所以只有零向量在这个平面内。
3. 由@prop:vbd-ts3-trivial可知，$q$、$X_1(q)$、$X_2(q)$、$X_3(q)$是标准正交的。
:::

::: answer chk:frb-involutive
1. 不是。$[\partial/\partial x, \partial/\partial y + x \, \partial/\partial z] = \partial/\partial z$，而组合$a \, \partial/\partial x + b(\partial/\partial y + x \, \partial/\partial z)$等于$\partial/\partial z$对任何$a$、$b$都不成立。
2. $d\theta = -dx \wedge dy$，因此 $\theta \wedge d\theta = -dz \wedge dx \wedge dy = -dx \wedge dy \wedge dz$，是一个接触形式。
3. $d\theta = df \wedge dz$，所以$\theta \wedge d\theta = f \, dz \wedge df \wedge dz = 0$。不做计算：$\ker\theta = \ker dz$，水平面，是可积的。
:::

::: answer chk:frb-frobenius
1. $w = z - x^2$有$dw = dz - 2x \, dx$。在图表$(x, y, w)$中，这些平面分别由$\partial/\partial x$和$\partial/\partial y$张成，构成$\ker dw$。
2. 由于$x > 0$，$X$和$Y$与$\partial/\partial x$和$\partial/\partial y$张成相同的平面，而后者是$\ker dz$且对合。但$[X, Y] = \partial/\partial y \ne 0$，而坐标场却可以交换。标架$\partial/\partial x$、$\partial/\partial y$是对易的。
3. 两个域都是线性的，$X_1 = I\mathbf{x}$和$X_2 = J\mathbf{x}$在$J$绕直角旋转下成立，因此$[X_1, X_2] = (JI - IJ)\mathbf{x} = 0$。证明中的映射$\psi(t_1, t_2) = e^{t_1}(\cos t_2, \sin t_2)$给出了带有$x^1 = \log r$的坐标系，并且带有$x^2$的极角。
:::

::: answer chk:frb-foliations
1. 平面$z = c$对应$c \ne 0$，还有不含原点却连通的平面$z = 0$。
2. 取$\alpha = 1/2$时，@prop:vff-kronecker给出周期$4\pi$。这条叶沿$u$方向绕行两圈，沿$v$方向绕行一圈。
3. 在$r = 1$处，$\theta = -2(x \, dx + y \, dy)$。它在第一个向量场上给出$-2(-xy + yx) = 0$，在$\partial/\partial z$上给出$0$。
:::

::: answer chk:frb-pde
1. 不对。当$f = u$且$g = x$时，@eq:frb-compatibility的左边是$x$，右边是$1$。
2. $u(p) = \int_0^1 \omega_{tp}(p) \, dt = \int_0^1 (2t x^2 + 2t y^2) \, dt = x^2 + y^2$.
3. 沿$x$轴，$u' = u$给出$u(x, 0) = 2e^x$。沿$y$方向，方程$u' = 0$保持不变，因此$u = 2e^x$，它满足两个方程。
:::

::: answer chk:frb-holonomy
1. 这四个流量分别给出$(x + t, y, z + yt)$、$(x + t, y + t, z + yt)$、$(x, y + t, z - t^2)$和$(x, y, z - t^2)$。差距正好是$(0, 0, -t^2) = t^2 [X, Y]$。
2. 高度变化了$\oint y \, dx = \int_0^{2\pi} \sin s \, (-\sin s) \, ds = -\pi$，所以曲线终点是$(1, 0, -\pi)$。
3. 当$E = [V, S] = (\sin\varphi, -\cos\varphi, 0)$时：$[S, E] = \partial E / \partial\varphi = (\cos\varphi, \sin\varphi, 0) = V$。在$[V, E] = DE \, V - DV \, E$中，两项都是$0$：$E$和$V$只依赖于$\varphi$，并且都没有沿$\partial/\partial\varphi$方向的分量。所以$[V, [V, S]] = 0$。
:::

## 练习题

::: solution exr:frb-contact-forms
第一个$d\theta = -dx \wedge dy + dy \wedge dx = -2 \, dx \wedge dy$和$\theta \wedge d\theta = -2 \, dx \wedge dy \wedge dz$；第二个$d\theta = -dx \wedge dy$和$\theta \wedge d\theta = -dx \wedge dy \wedge dz$。两者都是接触形式。在极坐标下$x \, dy - y \, dx = r^2 \, d\varphi$；绕$z$轴旋转会使$\varphi$增加一个常数，同时保持$r$和$z$不变。因此它保持第二个形式。
:::

::: solution exr:frb-sphere-rank
$\mathcal{D} = \ker(x_1 dx_1 + \dots + x_n dx_n)$的秩为$n - 1$。在$x_n \ne 0$的地方，@eq:frb-kernel-frame给出标架$\partial/\partial x_i - (x_i / x_n) \, \partial/\partial x_n$，其中$i < n$。
:::

::: solution exr:frb-which-involutive
$\ker dz$对曲面$z = c$对合。由于$dz + x \, dx = d(z + x^2/2)$，第二个对曲面$z + x^2/2 = c$也对合。对于$\theta = dz + x \, dy$，$d\theta = dx \wedge dy$和$\theta \wedge d\theta = dx \wedge dy \wedge dz \ne 0$，因此它不对合。
:::

::: solution exr:frb-graph-frame
1. $X$和$Y$是图像沿$x$和$y$方向的切向量，并且线性无关。唯一的非零分量沿$\partial/\partial z$方向，所以$[X, Y] = (X h_y - Y h_x) \, \partial/\partial z = (h_{yx} - h_{xy}) \, \partial/\partial z = 0$。
2. 这些球面是积分流形，所以由@thm:frb-integrable-involutive可知这些平面是对合的。因此，其中任意两个向量场的括号仍在这些平面内，这里由$[L_x, L_y] = -L_z$和@eq:vff-rotation-brackets得到的是这个括号，尽管它并不等于$0$。
:::

::: solution exr:frb-radial-planes
1. 这些平面是$\ker\theta$，其中$\theta = x \, dx + y \, dy + z \, dz = d(r^2/2)$。于是$d\theta = 0$，所以$\theta \wedge d\theta = 0$。
2. 这些平面是$\ker\theta$，其中$\theta = -y \, dx + x \, dy + dz$。于是$d\theta = 2 \, dx \wedge dy$且$\theta \wedge d\theta = 2 \, dx \wedge dy \wedge dz \ne 0$。它们不对合，而是构成一个接触结构。
:::

::: solution exr:frb-steering
令$\sigma = 1/\cos^2\psi$。由于$S$是常数，故$[V, S] = -\partial V / \partial\psi = -(\sigma / \ell) \, \partial/\partial\varphi$。把它记作$E$。它只依赖于$\psi$，而$V$沿$\partial/\partial\psi$方向没有分量，所以$DE \, V = 0$，并且
$$ [V, E] = -DV \, E = \frac{\sigma}{\ell} \frac{\partial V}{\partial \varphi} = \frac{\sigma}{\ell} \Big( -\sin\varphi \, \frac{\partial}{\partial x} + \cos\varphi \, \frac{\partial}{\partial y} \Big) . $$
$S$给出$\psi$的方向，$E$给出$\varphi$的方向。$V$和$[V, E]$沿$x$、$y$方向的分量组成的行列式为$\sigma / \ell \ne 0$。所以这四个向量场张成整个空间。由@thm:frb-chow可知，汽车能到达每一种构型；它可以停放在那里。
:::

::: solution exr:frb-compat-exp
当$f = g = u$时，@eq:frb-compatibility的两边都是$u$。沿$x$方向，$u(x, 0) = c e^x$；沿$y$方向，$u = c e^{x + y}$。对于$g = 2u$，两边都是$2u$，所以相容，并且有$u = c e^{x + 2y}$。
:::

::: solution exr:frb-rank-two
1. 取标架$X_1, X_2$，并使$X_1$变直。那么$Y = X_2 - (X_2 y^1) X_1$沿$\partial/\partial y^1$方向没有分量；又因为$Y$和$X_1$线性无关，所以$(a, b) \ne 0$。
2. $[\partial/\partial y^1, Y] = a_1 \, \partial/\partial y^2 + b_1 \, \partial/\partial y^3$，其中下标$1$表示对$\partial/\partial y^1$求导。它属于$\mathcal{D}$，且沿$\partial/\partial y^1$方向没有分量，因此是$\lambda Y$。于是$(a, b)_1 = \lambda (a, b)$，所以$(a, b)(y^1, u) = e^{\Lambda}(a, b)(0, u)$，其中$\Lambda = \int_0^{y^1} \lambda$。这条直线不变。
3. 由@thm:vff-flow-box可知，平面存在坐标$(z^2, z^3)$，使得$a(0, u) \, \partial/\partial y^2 + b(0, u) \, \partial/\partial y^3 = \partial/\partial z^2$成立。在图表$(y^1, z^2, z^3)$中，平面由$\partial/\partial y^1$和$Y$张成，是$\partial/\partial z^2$的倍数。该图表是平直的。
:::

::: solution exr:frb-two-forms
对$\mathcal{D}$中的$X$、$Y$，@eq:dfm-invariant-formula给出$d\theta^a(X, Y) = -\theta^a([X, Y])$。所以$\mathcal{D}$是对合的，当且仅当每个$d\theta^a$在每个$p$处都在$\mathcal{D}_p$上为零。取$T_pM$的一组基，其对偶基满足$e^{n-1} = \theta^1_p$和$e^n = \theta^2_p$。写成$d\theta^a_p = \sum_{i < j < n-1} c^a_{ij} \, e^i \wedge e^j + \rho^a$，其中$\rho^a$的每一项都含有$e^{n-1}$或$e^n$。那么$d\theta^a$在$\mathcal{D}_p$上为零，当且仅当所有$c^a_{ij} = 0$。又$d\theta^a \wedge \theta^1 \wedge \theta^2 = \sum c^a_{ij} \, e^i \wedge e^j \wedge e^{n-1} \wedge e^n$，因为$\rho^a$的每一项在乘积中都消去。满足$i < j < n - 1$的$4$-余向量$e^i \wedge e^j \wedge e^{n-1} \wedge e^n$是无关的，所以当且仅当所有$c^a_{ij} = 0$时，这个和式是$0$。因此本题的两个条件说的是同一件事。当它成立时，$d\theta^a = \rho^a = \beta^a_1 \wedge \theta^1 + \beta^a_2 \wedge \theta^2$，即@eq:frb-differential-ideal。
:::

::: solution exr:frb-leaf-space
1. 将$\alpha = a/b$写成最简分数。$h(u, v) = bv - au$作为模$2\pi$的函数有定义，并且在每条叶上取常值。它的每个水平集都是一条闭曲线，因为$a$和$b$互素，所以每个水平集就是一条叶。诱导映射$T^2/\mathcal{D} \to S^1$是连续双射。它是开映射，因为$h$是淹没，从而是开映射。因此它是同胚。
2. 设$U \subseteq T^2/\mathcal{D}$是开且非空的。它的原像是开且非空的，并且是若干叶的并；它的补集$C$是闭的，也是若干叶的并。如果$C$非空，那么它包含一条叶，而这条叶是稠密的，于是$C = T^2$和$U$都是空集。因此$C = \emptyset$，且$U$是整个空间。
3. 这样的函数连续，并且在一条稠密叶上取常值，所以它是常函数。
:::

::: solution exr:frb-frobenius1877
1. $d\theta = dg \wedge dh$，所以$\theta \wedge d\theta = g \, dh \wedge dg \wedge dh = 0$。
2. 由@prop:frb-form-criterion和@thm:frb-frobenius可知，存在一个平坦图表，其中$\ker\theta = \ker dx^n$。两个核相同的$1$-形式相差一个处处非零的因子，因此$\theta = g \, dx^n$。
3. $\theta \wedge d\theta = dx \wedge dy \wedge dz \ne 0$，因此第一部分排除了$g \, dh$。取$h_1 = z$、$h_2 = y$、$h_3 = x$时，该形式是$dh_1 - h_2 \, dh_3$。弗罗贝尼乌斯一般地证明，所需函数的个数是$\theta$和$d\theta$的点态不变量，即它的类。
:::

::: solution exr:frb-deahna1840
1. $d\theta = (c_y - b_z) \, dy \wedge dz + (a_z - c_x) \, dz \wedge dx + (b_x - a_y) \, dx \wedge dy$，且$\theta \wedge d\theta = \big( a(c_y - b_z) + b(a_z - c_x) + c(b_x - a_y) \big) \, dx \wedge dy \wedge dz$。这个系数是$F \cdot \operatorname{curl} F$。
2. $\operatorname{curl} F = (3x - 2x, \, y - 3y, \, 2z - z) = (x, -2y, z)$，且$F \cdot \operatorname{curl} F = xyz - 4xyz + 3xyz = 0$。取$\mu = 1/(xyz)$时有$\mu\theta = dx/x + 2 \, dy/y + 3 \, dz/z = d \log\lvert x y^2 z^3 \rvert$。积分曲面是曲面$x y^2 z^3 = c$的一些部分。
3. 由@exr:frb-frobenius1877可知，在每个点附近，$\theta = g \, dh$；并且$\mu = 1/g$使$\mu\theta = dh$成为恰当形式。
:::

::: solution exr:frb-reeb1952
1. 具有常数$c$的叶子是开圆盘在$(x, y) \mapsto \big( x, y, 1/(1 - r^2) + c \bmod 1 \big)$下的像。这个映射是单浸入，因为它是先取图，再复合覆盖$\mathbb{R} \to S^1$，而覆盖在图上是单射。当沿任意射线取极限$r \to 1$时，高度会无限多次取遍模$1$的所有值，所以边界环面上的每一点都是该叶子中点的极限。
2. 过$(x_0, 0, 0)$的叶满足$c = -1/(1 - x_0^2)$。它下一次与$1/(1 - x_1^2) = 1/(1 - x_0^2) + 1$的弧相交，也就是在$x_1 = 1/\sqrt{2 - x_0^2}$处。由于$(1 - x_0^2)^2 > 0$，所以$x_1 > x_0$，并且返回高度增加到$1$：这条叶向环面盘旋靠近。
3. 环面的基本群是$\mathbb{Z}^2$，它是无限的，所以该定理不适用。事实上，附近的叶都是平面，而平面不是紧的。
:::

::: solution exr:frb-chow1939
1. 沿线段$t \mapsto (ta, tb)$，高度增加$\int_0^1 tb \cdot a \, dt = ab/2$。在$(a, b)$处加上一个半径为$\rho$、过$(a, b)$的圆。顺时针方向高度变化为$+\pi\rho^2$，逆时针方向为$-\pi\rho^2$。选择一个方向，使$\pi\rho^2 = \lvert c - ab/2 \rvert$。
2. 设$\gamma$与$\mathcal{D}$在$\gamma(0) = p$处相切，并设$T$为满足如下条件的$t$的集合：$\gamma(t)$位于经过$p$的叶$L$中。在$\gamma(t)$处的一个平坦坐标卡中，$\gamma$在$t$附近的时间内保持在同一个切片内，因为其最后$n - k$个坐标的导数为$0$。该切片是一个连通积分流形。若它与$L$相交，则它位于$L$中。因此$T$既开又闭，而$T$就是整个区间。
3. 令$\phi(x) = e^{-1/x}$（$x > 0$时），并令$\phi(x) = 0$（$x \le 0$时），取$\partial/\partial x$与$\partial/\partial y + \phi \, \partial/\partial z$的张成。括号为$\phi' \, \partial/\partial z$。当$x > 0$时，框架与括号张成该空间。当$x < 0$时，平面是水平的，所有括号都在这些平面内。
:::

::: solution exr:frb-compute-surface
1. 每条腿走$200$步时，两种次序在步长为$0.25$的网格上与$e^{ab}$的结果相差约$10^{-11}$。步数加倍时，误差缩小到约$16$分之一，正如阶数为$4$的方法所预期的，直到舍入误差开始起作用。
2. `SolveXY`给出$0$，`SolveYX`给出$ab$，除舍入误差外精确成立，因为斜率是关于时间的低次多项式。差值为$-ab$，在$0$处的缺陷为$1$。
3. 先沿$x$方向：$u(a, 0) = u_0 e^a$，然后$u(a, b) = u_0 e^a + ab$。先沿$y$方向：$u(0, b) = u_0$，然后$u(a, b) = u_0 e^a$。差值为$ab$。缺陷为$x - 1$，它在$0$处取值为$-1$，所以差值是这个缺陷的$-ab$倍。
:::

::: solution exr:frb-lean
```lean
open VectorField

example {E : Type*} [NormedAddCommGroup E] [NormedSpace ℝ E] {U V W : E → E} {x : E}
    (hU : ContDiffAt ℝ 2 U x) (hV : ContDiffAt ℝ 2 V x) (hW : ContDiffAt ℝ 2 W x) :
    lieBracket ℝ U (lieBracket ℝ V W) x =
      lieBracket ℝ (lieBracket ℝ U V) W x + lieBracket ℝ V (lieBracket ℝ U W) x := by
  exact leibniz_identity_lieBracket (by rw [minSmoothness_of_isRCLikeNormedField]) hU hV hW
```
引理要求向量场的光滑度$n$至少为`minSmoothness ℝ 2`。在像$\mathbb{R}$这样的域上，由`minSmoothness_of_isRCLikeNormedField`可知这等于$2$，目标$2 \le 2$得证。引理采用$[V, W] = DW \, V - DV \, W$的约定，见@eq:vff-bracket-coordinates。该文件已对照 Mathlib 检查。
:::
