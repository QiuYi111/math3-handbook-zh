---
title: 星号运算与内积
---

在黎曼面上，切向量的长度没有意义，但角度有意义，因为坐标变换是共形的。这足以把一个余向量旋转直角，并定义$|\omega|^2$在曲面上的积分。

## 一形式上的星运算

在维数为$n$的定向内积空间上，霍奇星算子把$\Lambda^k V$映到$\Lambda^{n - k} V$（@def:wedge-hodge-star）。设$n = 2$、$k = 1$，并设$e_1, e_2$为正交归一基。则$\star e_1 = e_2$和$\star e_2 = - e_1$：星算子就是旋转$+\pi/2$。这只需要角度和定向，不需要长度（@fig:sdf-star）。

::: definition def:sdf-star (星号运算符) {lean="none: Mathlib has no differential forms on a manifold, so it has no star operator on them"}
设$X$为黎曼曲面。星算子把$X$上的$1$-形式$\omega$映为$1$-形式$\star \omega$，即在每个坐标图$z = x + iy$中，
$$ \star (P \, dx + Q \, dy) = - Q \, dx + P \, dy . $$ {#eq:sdf-star}
由@prop:sdf-star-conformal可知，它与坐标系无关。
:::

所以$\star dx = dy$和$\star dy = - dx$，$\star \star = -1$，以及$\star$在光滑函数上是线性的。由线性性
$$ \star dz = dy - i \, dx = - i \, dz , \qquad \star d\bar{z} = dy + i \, dx = i \, d\bar{z} . $$ {#eq:sdf-star-dz}

::: proposition prop:sdf-star-conformal (星仅依赖于复结构) {lean="none: the statement uses the star operator on forms on a surface, which Mathlib does not have"}
1. @eq:sdf-star的形式$\star \omega$在所有坐标图中都相同。它就是$- i \, \omega^{1,0} + i \, \omega^{0,1}$。
2. 对于全纯映射 $F \colon X \to Y$，$F^*(\star \omega) = \star F^* \omega$。
3. 设$m$是$X$上的黎曼度量，在每个坐标图中具有$\lambda \, (dx^2 + dy^2)$的形式，其中$\lambda > 0$为函数。在余向量上，$m$的霍奇星是$\star$。
:::

::: proof
1. 由@eq:sdf-star-dz可知，$\star$将类型为$(1, 0)$的微分形式乘以$-i$，并将类型为$(0, 1)$的微分形式乘以$i$。$\omega$的两部分与坐标图无关。
2. $F^*$保持类型，因此由第1部分可得。
3. 对于$m$，余向量$\sqrt{\lambda} \, dx$和$\sqrt{\lambda} \, dy$构成正交归一基。因此，霍奇星算子将$\sqrt{\lambda} \, dx$映射到$\sqrt{\lambda} \, dy$，并将$\sqrt{\lambda} \, dy$映射到$- \sqrt{\lambda} \, dx$。除以$\sqrt{\lambda}$得到@eq:sdf-star。
:::

::: figure fig:sdf-star {fig=g6-sdf-star width=0.9}
星算子把每个余向量$P \, dx + Q \, dy$（画成箭头$(P, Q)$）旋转一个直角。（a）八个点处的形式$\omega = x \, dx + y \, dy$，其中$\star \omega = - y \, dx + x \, dy$用强调色表示。（b）同一对形式在四分之一平面的坐标图$w = z^2/2$中。直角保持不变。
:::

对于坐标图中的实值函数$f$，$\star df = - f_y \, dx + f_x \, dy$。所以$d \star df = (f_{xx} + f_{yy}) \, dx \wedge dy$，由@eq:sdf-laplace即$2 i \, \partial \bar{\partial} f$。因此，当$\star df$为闭形式时，$f$是调和的。

## 内积

设$\omega = P \, dx + Q \, dy$和$\eta = R \, dx + S \, dy$是复系数的$1$-形式。则$\star \bar{\eta} = - \bar{S} \, dx + \bar{R} \, dy$，并且
$$ \omega \wedge \star \bar{\eta} = (P \bar{R} + Q \bar{S}) \, dx \wedge dy . $$ {#eq:sdf-pointwise}

::: definition def:sdf-inner-product (1-形式的内积) {lean="none: the definition integrates 2-forms over the surface, and Mathlib has no differential forms on a manifold"}
设$X$为一个黎曼曲面。对于在$X$上具有紧支集的光滑$1$-形式$\omega$和$\eta$，
$$ \langle \omega, \eta \rangle = \int_X \omega \wedge \star \bar{\eta} , \qquad \| \omega \| = \sqrt{\langle \omega, \omega \rangle} . $$ {#eq:sdf-inner-product}
:::

若$X$是紧致的，则每一个微分形式都有紧支集，且内积在$X$上的所有光滑$1$形式上都有定义。由@eq:sdf-pointwise可知，它关于$\omega$、$\langle \eta, \omega \rangle = \overline{\langle \omega, \eta \rangle}$是线性的，且$\langle \omega, \omega \rangle$在局部上就是$(|P|^2 + |Q|^2) \, dx \wedge dy$的积分。坐标图是正向的，因此$\langle \omega, \omega \rangle \geq 0$成立。仅当$\omega = 0$时$0$成立，因为被积函数连续。因此，这是具有紧支集的光滑$1$形式空间上的一个内积。第四章将补全它。对于在某一坐标图中具有紧支集的实值函数$f$，其$\| df \|^2 = \int (f_x^2 + f_y^2) \, dx \, dy$称为狄利克雷积分。星号运算保持内积$\langle \star \omega, \star \eta \rangle = \langle \omega, \eta \rangle$，因为它将$(P, Q)$映射到$(-Q, P)$。

::: theorem thm:sdf-positivity (正性) {lean="none: the statement uses the inner product of 1-forms on a surface, which Mathlib does not have"}
设$\omega$是定义在黎曼曲面$X$上的$(1, 0)$型光滑$1$形式，且具有紧支集。
$$ \| \omega \|^2 = i \int_X \omega \wedge \bar{\omega} . $$ {#eq:sdf-positivity}
若$X$是紧致的，且$\omega \neq 0$是$X$上的全纯微分，则$i \int_X \omega \wedge \bar{\omega} > 0$。
:::

::: proof
形式$\bar{\omega}$的类型为$(0, 1)$，因此由@prop:sdf-star-conformal可得$\star \bar{\omega} = i \bar{\omega}$。这得到@eq:sdf-positivity。若$X$是紧致的，则每个全纯微分都是光滑且具有紧支集的，因此对$\omega \neq 0$，有$\| \omega \|^2 > 0$。
:::

在一张坐标图中，设$\omega = f \, dz$，则由@eq:sdf-area可得$i \, \omega \wedge \bar{\omega} = 2 |f|^2 \, dx \wedge dy$。

::: proposition prop:sdf-orthogonal (类型的正交性) {lean="none: the statement uses the inner product of 1-forms on a surface, which Mathlib does not have"}
设$\omega$的类型为$(1, 0)$，$\eta$的类型为$(0, 1)$，两者在$X$上均光滑且具有紧支集。则$\langle \omega, \eta \rangle = 0$。特别地，在紧致曲面上，全纯微分与反全纯微分正交，即与形如$\bar{\theta}$、其中$\theta \in \Omega(X)$的微分正交。
:::

::: proof
形式$\bar{\eta}$的类型是$(1, 0)$，所以$\star \bar{\eta} = - i \bar{\eta}$的类型也是$(1, 0)$。两个均为$(1, 0)$型的微分形式的楔积是$0$。
:::

所以在紧致曲面$\Omega(X) \cap \overline{\Omega(X)} = 0$上，$\Omega(X) \oplus \overline{\Omega(X)}$是由闭形式组成的和。由@exr:sdf-upper-bound可知，这个和中没有非零形式是光滑函数$F$的$dF$。第四章证明，这个和填满了复系数的全部第一上同调。

::: example ex:sdf-norms (两个曲面的范数)
在$X = \mathbb{C}/\Lambda$上，$\| dz \|^2 = 2 \int_X dx \wedge dy$，即周期平行四边形面积的两倍。对于满足$\operatorname{Im}(\omega_2/\omega_1) > 0$的$\Lambda = \mathbb{Z} \omega_1 + \mathbb{Z} \omega_2$，这等于$2 \operatorname{Im}(\bar{\omega}_1 \omega_2)$。因此范数由周期决定，第七章将其推广到所有紧致曲面。

在$y^2 = x^5 - 1$上设$\zeta = e^{2 \pi i/5}$和$\sigma(x, y) = (\zeta x, y)$，这是仿射曲线的一个自同构。它推广到$\infty$，在那里表现为$(u, v) \mapsto (\zeta^{-1} u, \zeta^{-3} v)$。设$\omega = dx/y$和$\eta = x \, dx/y$。则$\sigma^* \omega = \zeta \omega$和$\sigma^* \eta = \zeta^2 \eta$。由于$\sigma$是双全纯的，它通过@prop:sdf-star-conformal保持内积。所以$\langle \omega, \eta \rangle = \zeta \, \overline{\zeta^2} \, \langle \omega, \eta \rangle = \zeta^{-1} \langle \omega, \eta \rangle$，且$\langle \omega, \eta \rangle = 0$。
:::

::: check chk:sdf-star
1. 在极坐标下计算 $\star (dz/z)$ 在 $\mathbb{C} \setminus \{ 0 \}$ 上的值，读出 $\star (dr/r)$ 和 $\star d\theta$。
2. 设$\omega = P \, dx + Q \, dy$为实数。证明$\omega + i \star \omega$具有类型$(1, 0)$，并将其表示为$dz$的倍数。
3. 在正方形扭环面$\mathbb{C}/(\mathbb{Z} + i \mathbb{Z})$上找出$\| dx \|$和$\langle dx, dz \rangle$。
:::
