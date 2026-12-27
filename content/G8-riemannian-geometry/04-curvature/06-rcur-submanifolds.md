---
title: 子流形
---

子流形的曲率有两个来源：其周围空间的曲率，以及它在该空间中弯曲的方式。

## 二阶基本形式

设$N$为一个黎曼流形，其联络为$\bar{\nabla}$，设$M \subseteq N$为一个子流形，其度量由诱导得到。在$p \in M$处将$T_pN = T_pM \oplus T_pM^\perp$分解，并写出$v = v^\top + v^\perp$。一个法向场$\nu$具有$\nu(p) \in T_pM^\perp$。

::: definition def:rcur-second-form (二阶基本形式)
**子流形的第二基本形式**定义如下：对$M$的切向量场$X, Y$，$\mathrm{II}(X, Y) = (\bar{\nabla}_X Y)^\perp$。所以
$$ \bar{\nabla}_X Y = \nabla_X Y + \mathrm{II}(X, Y) . $$ {#eq:rcur-second-form}
**法向曲率向量**是其在$T_pM$的一个正交基中的迹 $\vec{H} = \sum_i \mathrm{II}(e_i, e_i)$。对于一个法向场 $\nu$，令 $S_\nu X = -(\bar{\nabla}_X \nu)^\top$。
:::

由@prop:lcc-submanifold可知，@eq:rcur-second-form中的切向部分是$M$的李维-齐维塔联络$\nabla$。形式$\mathrm{II}$是一个对称张量。事实上，$\mathrm{II}(X, Y) - \mathrm{II}(Y, X)$是$\bar{\nabla}_X Y - \bar{\nabla}_Y X = [X, Y]$的法向部分，且该场与$M$相切。在$p$处的值仅依赖于$X_p$，且由对称性仅依赖于$Y_p$。由$X \langle Y, \nu \rangle = 0$可得
$$ \langle S_\nu X, Y \rangle = \langle \mathrm{II}(X, Y), \nu \rangle . $$ {#eq:rcur-shape}
所以$S_\nu$是$T_pM$的一个对称线性映射，且仅依赖于$\nu(p)$。@fig:rcur-second-form展示了导数的两部分。

::: figure fig:rcur-second-form {fig=g8-rcur-second-form width=1.0}
$\mathbb{R}^3$中的抛物面$z = \frac{1}{2}(x^2 + y^2)$，以及沿曲线$y = 0$的场$\partial_x + x \partial_z$。(a) 一点处的导数$\bar{\nabla}_X X$（带横线的），以及它的切向部分$\nabla_X X$和法向部分$\mathrm{II}(X, X)$。(b) 沿同一条曲线的单位法向量$\nu$。它在转动，切向量$S_\nu X = -\bar{\nabla}_X \nu$度量转动的快慢。(b) 中的箭头画得较短。
:::

对于在$\mathbb{R}^3$中的曲面，其单位法向量为$\nu$时，数量$\langle \mathrm{II}(X, Y), \nu \rangle$是G3的第二基本形式。@def:gcv-mean-curvature的平均曲率是$\frac{1}{2} \langle \vec{H}, \nu \rangle$，因为它是平均值，而$\vec{H}$是总和。

一条曲线$\gamma$在$M$中具有$\bar{D}_t \gamma' = D_t \gamma' + \mathrm{II}(\gamma', \gamma')$。若$\mathrm{II} = 0$，则$M$的测地线也是$N$的测地线，因此$M$是完全测地的。反之，设$M$是完全测地的且$v \in T_pM$。$N$中以$\gamma'(0) = v$为初始条件的测地线$\gamma$在短时间内保持在$M$内，且$\bar{D}_t \gamma' = 0$。因此两部分都是$0$，且$\mathrm{II}(v, v) = 0$对所有$v$成立。由对称性得$\mathrm{II} = 0$。

## 高斯方程和柯达齐方程

对于法向场$\nu$，令$\nabla^\perp_X \nu = (\bar{\nabla}_X \nu)^\perp$。设$(\nabla_X \mathrm{II})(Y, Z)$为$\nabla^\perp_X (\mathrm{II}(Y, Z)) - \mathrm{II}(\nabla_X Y, Z) - \mathrm{II}(Y, \nabla_X Z)$。

::: theorem thm:rcur-gauss-codazzi (高斯方程和柯达齐方程)
设$\bar{R}$为$N$的曲率张量。对于在一点处与$M$相切的向量$X, Y, Z, W$
$$ R(X, Y, Z, W) = \bar{R}(X, Y, Z, W) + \langle \mathrm{II}(X, W), \mathrm{II}(Y, Z) \rangle - \langle \mathrm{II}(X, Z), \mathrm{II}(Y, W) \rangle , $$ {#eq:rcur-gauss}
$$ \big( \bar{R}(X, Y) Z \big)^\perp = (\nabla_X \mathrm{II})(Y, Z) - (\nabla_Y \mathrm{II})(X, Z) . $$ {#eq:rcur-codazzi}
特别是，对于正交归一向量$u, v \in T_pM$
$$ K_M(u, v) = K_N(u, v) + \langle \mathrm{II}(u, u), \mathrm{II}(v, v) \rangle - |\mathrm{II}(u, v)|^2 . $$ {#eq:rcur-gauss-sectional}
:::

::: proof
对切向量场应用@eq:rcur-second-form两次，并拆分法向场$\mathrm{II}(Y, Z)$的导数：
$$ \bar{\nabla}_X \bar{\nabla}_Y Z = \nabla_X \nabla_Y Z + \mathrm{II}(X, \nabla_Y Z) + \nabla^\perp_X \big( \mathrm{II}(Y, Z) \big) - S_{\mathrm{II}(Y, Z)} X . $$
用$X$减去$Y$和$\bar{\nabla}_{[X, Y]} Z = \nabla_{[X, Y]} Z + \mathrm{II}([X, Y], Z)$的差，得到切向部分为$R(X, Y) Z - S_{\mathrm{II}(Y, Z)} X + S_{\mathrm{II}(X, Z)} Y$的$\bar{R}(X, Y) Z$。$W$与@eq:rcur-shape的乘积得@eq:rcur-gauss。用$[X, Y] = \nabla_X Y - \nabla_Y X$可得法向部分等于@eq:rcur-codazzi的右边。在最后一个公式中，将$X = W = u$和$Y = Z = v$代入@eq:rcur-gauss。
:::

对于$\mathbb{R}^3$中的曲面，这些是G3的方程（@thm:egr-gauss-equation，@thm:egr-codazzi），而@eq:rcur-gauss-sectional说明$K$是二阶基本形式在切平面一组正交基下的行列式。

::: example ex:rcur-hypersurface ($\mathbb{R}^{n+1}$的超曲面)
设$M$的维数为$n$，且具有单位法向量场$\nu$，设$e_1, \dots, e_n$是$S_\nu$的正交归一特征向量基，其特征值为$\kappa_1, \dots, \kappa_n$。则$\mathrm{II}(e_i, e_j) = \kappa_i \delta_{ij} \nu$，且
$$ K(e_i, e_j) = \kappa_i \kappa_j \quad (i \ne j) , \qquad \operatorname{scal} = \Big( \sum_i \kappa_i \Big)^2 - \sum_i \kappa_i^2 . $$ {#eq:rcur-hypersurface}
半径为$r$、法向场为$\nu = x/r$的球面有$\bar{\nabla}_X \nu = X/r$。因此$\mathrm{II}(X, Y) = -\frac{1}{r} \langle X, Y \rangle \nu$，所有$\kappa_i = -\frac{1}{r}$，并且$K = \frac{1}{r^2}$也再次成立。其平均曲率向量为$\vec{H} = -\frac{n}{r} \nu$，指向球心。
:::

乘积$\kappa_1 \kappa_2$、$\kappa_2 \kappa_3$和$\kappa_1 \kappa_3$不可能全为负数。因此，$\mathbb{R}^4$中的超曲面在某点处不可能对所有平面都有$K < 0$。

## 一个平面的意义

黎曼用测地线构成的曲面来描述曲率[@riemann1868]。取一个平面$\sigma \subseteq T_pM$，并对$\sigma$中$0$附近的小圆盘$D$令$S = \exp_p(D)$。这个嵌入曲面由方向在$\sigma$中的短测地线构成。

::: corollary cor:rcur-riemann-meaning (黎曼的定义)
截面曲率$K(\sigma)$是曲面$S = \exp_p(D)$在点$p$处的高斯曲率，该曲面带有诱导度量。
:::

::: proof
我们有$T_pS = \sigma$，因为$d(\exp_p)_0$是恒等映射（@prop:rgeo-exp-local）。对于$v \in \sigma$，曲线$\gamma(t) = \exp_p(tv)$是$M$的测地线，并位于$S$中。同上，$\mathrm{II}(v, v) = 0$。因此，$\mathrm{II} = 0$在$p$处成立，再由@eq:rcur-gauss-sectional得到$K_S(p) = K(\sigma)$。
:::

::: example ex:rcur-heisenberg-discs (海森堡群中的两个圆盘)
在$\mathbb{R}^3$上取度量$dx^2 + dy^2 + \big( dz - \frac{1}{2}(x \, dy - y \, dx) \big)^2$。平面$z = 0$中过$0$的直线是测地线（@exr:rcur-heisenberg）。因此，由$\partial_x$和$\partial_y$在$0$处张成的平面$\sigma$给出平面$z = 0$中的一个圆盘。在极坐标下$x \, dy - y \, dx = r^2 d\theta$，诱导度量为$dr^2 + \big( r^2 + \frac{1}{4} r^4 \big) d\theta^2$。当$f = r \sqrt{1 + \frac{1}{4} r^2} = r + \frac{1}{8} r^3 + \dots$时，$-f''/f$在$r = 0$处的极限为$-\frac{3}{4}$。因此$K(\sigma) = -\frac{3}{4}$。由$\partial_x$和$\partial_z$张成的平面有$K = +\frac{1}{4}$。圆周的长度显示出两种符号（@fig:rcur-exp-surface）。
:::

::: figure fig:rcur-exp-surface {fig=g8-rcur-exp-surface width=1.0}
海森堡群中由测地线构成的圆盘。(a) 由$\partial_x$和$\partial_z$张成的平面对应的曲面$\exp_0(D)$，以及它从$0$出发的测地线和圆周。它扭出虚线圆所在的平面。(b) 对于这个平面和由$\partial_x$与$\partial_y$张成的平面，半径为$r$的圆周长度除以$2\pi r$。虚线抛物线是$1 - \frac{1}{6} K r^2$。
:::

::: check chk:rcur-submanifolds
1. 计算圆柱体$x^2 + y^2 = 1$在$\mathbb{R}^3$中的$\mathrm{II}$，并由此求得$K$。
2. $S^3$中的一个曲面是全测地的。它的高斯曲率是多少？
3. 设$M \subseteq \mathbb{R}^m$为一个具有$\vec{H} = 0$的曲面。证明$K \le 0$。
:::
