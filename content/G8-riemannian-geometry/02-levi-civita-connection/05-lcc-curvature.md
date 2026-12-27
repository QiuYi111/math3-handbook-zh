---
title: 联络的曲率
---

在$\mathbb{R}^n$中，沿两个坐标方向的导数可交换。对联络而言，不可交换的程度是一个张量；当把向量沿一个小环路搬运时就能看到它，如@fig:lcc-loop所示。

::: figure fig:lcc-loop {fig=g8-lcc-loop width=1.0}
在单位球面上沿小正方形搬运向量。(a) 在接近$\varphi = 60^\circ$处，坐标$\varphi$和$\theta$中边长为$s = t = 0.4$的正方形。一个向量先沿$\partial_\varphi$移动，再沿$\partial_\theta$移动，回来时发生了转动。(b) 对于越来越小的正方形，角度除以$st$趋近于$\sin 60^\circ = 0.866$，即$\partial_\varphi$和$\partial_\theta$张成的平行四边形的面积。
:::

::: definition def:lcc-curvature (曲率)
设$\nabla$是$E$上的一个联络。联络的**曲率**是将向量场$X$、$Y$和一个截面$s$映射到
$$ R(X, Y) s = \nabla_X \nabla_Y s - \nabla_Y \nabla_X s - \nabla_{[X, Y]} s . $$ {#eq:lcc-curvature}
:::

映射$R$对每个变量都是函数线性的。在$R(X, Y)(fs)$中，$f$的导数相加为$\big( X(Yf) - Y(Xf) - [X, Y]f \big) s = 0$，交叉项相互抵消。在$R(fX, Y) s$中，项$(Yf) \nabla_X s$一次来自$\nabla_Y$，一次来自括号，符号相反。所以$R$是张量，并且对$X$和$Y$是反对称的。它是$M$上取值于$\operatorname{End} E$的$2$-形式。在$p$处，映射$R(u, v) \colon E_p \to E_p$只依赖于$u, v \in T_pM$。

在标架中有$2$-形式$\Omega^i_j$，满足$R(X, Y) s_j = \Omega^i_j(X, Y) \, s_i$。乘积$\omega \wedge \omega$是矩阵乘积，其元素的乘法用$\wedge$。

::: theorem thm:lcc-structure (结构方程)
在联络形式矩阵为$\omega$的标架下，曲率形式矩阵$\Omega$为
$$ \Omega = d\omega + \omega \wedge \omega , \qquad \Omega^i_j = d\omega^i_j + \omega^i_k \wedge \omega^k_j . $$ {#eq:lcc-structure}
在标架$s'_j = a^i_j s_i$下，它是$\Omega' = a^{-1} \, \Omega \, a$。
:::

::: proof
沿$X$对$\nabla_Y s_j = \omega^k_j(Y) \, s_k$求导，交换$X$和$Y$，再相减。然后减去$\nabla_{[X, Y]} s_j = \omega^i_j([X, Y]) \, s_i$。$s_i$的系数分两部分。其中部分$X(\omega^i_j(Y)) - Y(\omega^i_j(X)) - \omega^i_j([X, Y])$由@eq:dfm-invariant-formula等于$d\omega^i_j(X, Y)$。部分$\omega^i_k(X) \, \omega^k_j(Y) - \omega^i_k(Y) \, \omega^k_j(X)$是$(\omega^i_k \wedge \omega^k_j)(X, Y)$。最后一条成立，是因为$R(X, Y)$是纤维上的线性映射，而$\Omega(X, Y)$是它的矩阵。
:::

对于线丛，$\omega \wedge \omega = 0$，且$a$与$\Omega$可交换。所以$\Omega = d\omega$是$M$上的一个$2$-形式。

::: example ex:lcc-sphere-curvature (球面)
由@eq:lcc-sphere-forms得$\Omega^2_1 = d(\cos\varphi \, d\theta) = -\sin\varphi \, d\varphi \wedge d\theta$，因为其余各项都含因子$\omega^1_1$或$\omega^2_2$，而它们为$0$。在标准正交对$e_1, e_2$上，此式为$-1$。所以
$$ R(e_1, e_2) e_1 = -e_2 , \qquad R(e_1, e_2) e_2 = e_1 , \qquad \langle R(e_1, e_2) e_2, e_1 \rangle = 1 . $$ {#eq:lcc-sphere-curvature}
最后一个数是单位球面的高斯曲率。
:::

::: example ex:lcc-tautological-curvature (平凡线丛)
由@eq:lcc-tautological-form，取$z = x + iy$和$d\bar{z} \wedge dz = 2i \, dx \wedge dy$，得
$$ \Omega = d\omega = \frac{d\bar{z} \wedge dz}{(1 + |z|^2)^2} = \frac{2i \, dx \wedge dy}{(1 + |z|^2)^2} , \qquad \int_{\mathbb{C}P^1} \Omega = 2i \int_0^\infty \frac{2\pi \rho \, d\rho}{(1 + \rho^2)^2} = 2\pi i . $$ {#eq:lcc-tautological-integral}
该积分使用了$\mathbb{C}P^1$上的定向$dx \wedge dy$。2.6节说明，这个丛上的每个联络都给出同一个数。
:::

图示说明$R$刻画了沿小环路的传输。设$X$和$Y$为坐标向量场。以$s$和$t$为边的正方形，先沿$X$再沿$Y$传输，其传输结果在$(s, t)$的三阶项以内等于$1 - st \, R(X, Y)$（@exr:lcc-small-square）。对于线丛，有精确的结论：若圆盘$D$位于某个标架的定义域内，则沿其边界正向绕行一周的传输是乘以$e^{-\int_{\partial D} \omega} = e^{-\int_D \Omega}$，这由@eq:lcc-parallel-equation和斯托克斯定理得到。

## 何时存在平行标架

::: definition def:lcc-flat (平坦联络)
**平坦联络**是曲率为$0$的联络。
:::

::: theorem thm:lcc-flat (零曲率与平行标架)
丛$E \to M$上的联络$\nabla$是平坦的，当且仅当$M$的每一点都有一个邻域，$E$在该邻域上有平行标架。
:::

用分量表示，平行截面$s = y^j s_j$满足$dy = -\omega y$。我们在全空间上使用弗罗贝尼乌斯定理。

::: proof
如果$s_1, \dots, s_r$是平行标架，则在上面$\omega = 0$，并且$\Omega = 0$。

设$R = 0$。取带标架的坐标卡定义域$U$，使得$E|_U = U \times \mathbb{R}^r$，纤维上的坐标为$y^1, \dots, y^r$。在$U \times \mathbb{R}^r$上考虑$1$-形式
$$ \eta^i = dy^i + \omega^i_j \, y^j . $$ {#eq:lcc-eta}
它们在每一点的公共核$H$的维数为$n$，且与纤维方向的交只有$0$。我们证明$H$是对合的。写成矩阵形式为$\eta = dy + \omega y$，所以
$$ d\eta = d\omega \, y - \omega \wedge dy = d\omega \, y - \omega \wedge (\eta - \omega y) = \Omega \, y - \omega \wedge \eta . $$ {#eq:lcc-d-eta}
设$V$和$W$为$H$中的向量场。由@eq:dfm-invariant-formula$\eta([V, W]) = -d\eta(V, W)$，因$\eta(V) = \eta(W) = 0$。结合$\Omega = 0$和@eq:lcc-d-eta，此结果为$0$，所以$[V, W]$位于$H$中。

由@thm:frb-frobenius可知，对每个点$(p, v)$，都存在一个包含该点、维数为$n$的积分流形$H$。它在$(p, v)$处的切空间与纤维方向的交集只有$0$，因此它在$(p, v)$处到$U$的投影是一个局部微分同胚。在该点附近，它是邻域$p$到$\mathbb{R}^r$的映射$y$的图像，且满足$y(p) = v$。形式$\eta$在该图像上恒为零，故$dy + \omega y = 0$，且$y$是一个平行截面。对于$\mathbb{R}^r$的一个基$v_1, \dots, v_r$，这给出了$p$附近的平行框架。
:::

对于复向量丛，同样的证明也成立，只需在纤维上使用实坐标。

::: pitfall pit:lcc-local-only
这个定理是局部性的。考虑圆上的平凡复线丛，结构群为$\nabla = d + ia \, d\theta$，其中$a$是实数。圆上的$2$-形式是$0$，因此$\nabla$是平坦的。但它的平行截面是$e^{-ia\theta}$的倍数，而这样的函数绕圆一周后能回到原值，仅当$a$是整数。
:::

::: check chk:lcc-curvature
1. 计算$\nabla = d + A$在$\mathbb{R}^2 \times \mathbb{R}^2$上的曲率，其中$A$的唯一非零项是$A^1_2 = x \, dy$。
2. 设$\nabla$是实向量丛上的度量联络。证明在任意正交标架下，$\Omega$关于每一对指标都是反对称的。
3. 实线丛带有度量。证明其上的每个度量联络都是平坦的。
:::
