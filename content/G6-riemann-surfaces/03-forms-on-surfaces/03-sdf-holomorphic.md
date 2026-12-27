---
title: 解析微分与亚解析微分
---

本节定义第3.1节中的微分及其一般阶数。然后列出在双曲面的亏格为$g$时、以及在光滑平面曲线上的$g$个线性无关且无极点的微分。

## 定义

::: definition def:sdf-holomorphic-differential (解析微分)
一个**全纯微分**在黎曼面上$X$是类型为$\omega$的微分形式$(1, 0)$，在每张坐标图中都是$f(z) \, dz$且$f$全纯的$z$。在$X$上的全纯微分构成的复向量空间记为$\Omega(X)$。
:::

::: lean def:sdf-holomorphic-differential
:::

由@eq:sdf-chart-change，若$\omega = f \, dz = g \, dw$，则$f = g \, w'$为$w'$的全纯函数。因此只需检查一个坐标系下的图表。若$\omega$为全纯且$h$为全纯函数，则$h \omega$是全纯微分，而$dh$也是全纯微分，依据@prop:sdf-holomorphic-dbar。

::: definition def:sdf-meromorphic-differential (亚纯微分)
在$X$上的**亚纯微分**是$\omega$在$X \setminus P$上的全纯微分，其中$P \subset X$是$X$中没有极限点的集合，且具有这一性质。在$z$这个坐标图中，对每个$p \in P$，$\omega = f \, dz$的系数$f$在$p$处有极点。$P$的点就是$\omega$的极点。
:::

::: lean def:sdf-meromorphic-differential
:::

::: definition def:sdf-order (微分方程的阶数)
设$\omega$是一个非$0$的亚纯微分，且在$z$坐标邻域中于$p$处有$\omega = f \, dz$。顺序$\operatorname{ord}_p \omega$是亚纯函数$f$（@eq:rsurf-order）在$p$处的阶。点$p$若满足$\operatorname{ord}_p \omega = k > 0$，则为阶数为$k$的零点；若满足$\operatorname{ord}_p \omega = -k < 0$，则为阶数为$k$的极点。
:::

::: lean def:sdf-order
:::

在另一张图表$g = f / w'$中，$w'$在$p$处是全纯且不是$0$的。因此，阶数与坐标系无关。该阶数是有限的：如果$f$在$p$附近是$0$，那么$\omega$在附近为$0$的点集将是非空的开集。由@prop:rsurf-identity在不同坐标系下的性质可知，该集合也是闭集，从而$\omega$在连通曲面$X$上是$0$的。同样地，$\omega$的零点没有极限点。因此，在紧致的$X$上，零点和极点都是有限个。

::: proposition prop:sdf-quotient (两个微分的商) {lean="none: the proof that the quotient of two differentials does not depend on the chart and is meromorphic on the whole surface is long and is not in Mathlib"}
设$\omega$和$\eta$是定义在$X$上的亚纯微分形式，满足$\eta \neq 0$。存在唯一一个定义在$X$上的亚纯函数$\varphi$，满足$\omega = \varphi \, \eta$。若$\omega \neq 0$，则在每个点处有$\operatorname{ord}_p \omega = \operatorname{ord}_p \varphi + \operatorname{ord}_p \eta$。
:::

::: proof
在一张图表中$\omega = f \, dz$和$\eta = h \, dz$，以及$\varphi = f/h$是亚纯函数。在另一张图表中，$f$和$h$都除以同一个函数$w'$，因此商是相同的。这些函数在$X$上拼合为$\varphi$。函数的阶的规则是函数商的规则。
:::

一个非零的亚纯微分形式$\eta$可生成所有此类形式，作为乘积$\varphi \eta$。在$\mathbb{P}^1$上，它们是带有有理函数$R$的形$R(z) \, dz$，由@prop:rsurf-sphere-functions可知。在$\mathbb{C}/\Lambda$上，它们是带有椭圆函数$f$的形$f \, dz$。

## 亚纯函数的微分

设$f$是$X$上非常值的亚纯函数。那么$df$是亚纯微分。在中心为$p$的坐标卡$z$中，写$f = c + a z^k + \cdots$，其中$a \neq 0$；如果$f(p) = c$有限，则$k \geq 1$，而如果$p$是$n$阶极点，则$f = a z^{-n} + \cdots$。求导得
$$ \operatorname{ord}_p (df) = \begin{cases} k - 1 & \text{if } f(p) \text{ is finite and } f \text{ has multiplicity } k \text{ at } p , \\ - n - 1 & \text{if } p \text{ is a pole of order } n . \end{cases} $$ {#eq:sdf-order-df}
所以$df$没有简单极点。商式$df/f$仅有简单极点，位于$f$的零点和极点处：若$m = \operatorname{ord}_p f \neq 0$，则$f = z^m h$带有$h(p) \neq 0$，且$df/f = m \, dz/z + dh/h$。

## 双曲面

设$h$为一个具有互异根的多项式，次数为$2g + 1$或$2g + 2$，且具有$g \geq 1$。设$X$为紧致曲面$y^2 = h(x)$，如第2.4节所述，由两个仿射曲线粘合而成。
$$ y^2 = h(x) , \qquad v^2 = k(u) = u^{2g + 2} \, h(1/u) , \qquad u = \frac{1}{x} , \quad v = \frac{y}{x^{g + 1}} . $$ {#eq:sdf-hyperelliptic-charts}
多项式$k$仍有互异的根，且$X$的亏格为$g$（@prop:brc-hyperelliptic-genus）。

::: proposition prop:sdf-hyperelliptic-differentials ($y^2 = h(x)$) 的微分：证明需要使用 y² = h(x) 的坐标图) and the genus, which Mathlib does not have"}
这些微分
$$ \frac{dx}{y} , \quad \frac{x \, dx}{y} , \quad \dots , \quad \frac{x^{g - 1} \, dx}{y} $$ {#eq:sdf-hyperelliptic-differentials}
在$X$上是全纯且线性无关的。对于$j \geq g$，微分$x^j \, dx/y$在$x = \infty$处有极点。
:::

::: proof
首先考虑仿射曲线 $y^2 = h(x)$。其中 $y \neq 0$，$x$是局部坐标系，且 $dx/y$是无零点的全纯函数。其中 $y = 0$，$y$是另一组局部坐标系，且 $h'(x) \neq 0$，$2 y \, dy = h'(x) \, dx$给出 $dx/y = 2 \, dy/h'(x)$，同样为无零点的全纯函数。因此，$x^j \, dx/y$在此曲线上对每个 $j \geq 0$都是全纯的。在 $v^2 = k(u)$上的相同论证表明，$du/v$在那里也是无零点的全纯函数。现在 $dx = - du/u^2$和 $y = v/u^{g + 1}$，所以
$$ \frac{x^j \, dx}{y} = - u^{-j} \, \frac{du}{u^2} \, \frac{u^{g + 1}}{v} = - u^{g - 1 - j} \, \frac{du}{v} . $$ {#eq:sdf-hyperelliptic-infinity}
对于$0 \leq j \leq g - 1$，它在满足$u = 0$的点处没有极点。对于$j \geq g$，它在那里有极点。如果$\sum c_j x^j \, dx/y = 0$，那么多项式$\sum c_j x^j$在无穷多个点处为零，因此所有$c_j$都是$0$。
:::

## 光滑平面曲线

设$C \subset \mathbb{P}^2$为一个光滑的射影平面曲线，次数为$d$，由$F(X, Y, Z)$给出，令$f(x, y) = F(x, y, 1)$定义其仿射部分。由@prop:brc-plane-curve-genus知，$C$是连通的，因此它是一个紧致的黎曼面，其亏格为$(d - 1)(d - 2)/2$。在仿射部分$f_x \, dx + f_y \, dy = 0$上，由于$f = 0$成立。
$$ \frac{dx}{f_y} = - \frac{dy}{f_x} $$ {#eq:sdf-plane-form}
其中两个分母均不为 $0$。对于多项式 $P(x, y)$，设 $\omega_P$为仿射部分上的微分，其形式为 $P \, dx/f_y$，其中 $f_y \neq 0$且 $- P \, dy/f_x$，其中 $f_x \neq 0$。由光滑性可知，这两个集合覆盖了仿射部分。既非 $f_x$也非 $f_y$在整个 $C$上是 $0$，当 $d \geq 2$时成立。例如，若 $f_y$成立，则不可约的 $F$将整除 $F_Y$，而后者次数更低，因此 $F_Y = 0$。于是 $F$将是关于 $X$和 $Z$的多项式，且 $(0 : 1 : 0)$将成为 $C$的奇点。

::: theorem thm:sdf-plane-curve-differentials (光滑平面曲线上的微分) {lean="none: the proof needs the complex manifold structure on a smooth plane curve, which Mathlib does not have"}
设$C$为一个光滑的射影平面曲线，次数为$d \geq 3$。对于每个次数不超过$d - 3$的多项式$P(x, y)$，$\omega_P$可延拓为$C$上的全纯微分。若$P \neq 0$，则$\omega_P \neq 0$。因此，$\omega_P$在$\Omega(C)$中构成一个维数为$(d - 1)(d - 2)/2$的向量空间。
:::

::: proof
*仿射部分。* 其中$f_y \neq 0$、$x$是@thm:rsurf-affine-curve的坐标图，且$\omega_P = P \, dx/f_y$是全纯的。其中$f_x \neq 0$、$y$是坐标图，且$- P \, dy/f_x$是全纯的。

*无穷远点。* 这样的点有 $Z = 0$，且 $X \neq 0$ 或 $Y \neq 0$。交换 $x$ 和 $y$ 会使得交换后的多项式满足 $\omega_P$ 变为 $- \omega_P$，因此设 $X \neq 0$。使用坐标 $s = Y/X$ 和 $t = Z/X$，其中 $C$ 是 $G(s, t) = F(1, s, t) = 0$，且 $x = 1/t$，$y = s/t$。由于 $F$ 是次数为 $d$ 的齐次多项式，而 $F_Y$ 是次数为 $d - 1$ 的齐次多项式，
$$ G_s(s, t) = F_Y(1, s, t) = t^{d - 1} f_y(1/t, s/t) . $$
因为$\deg P \leq d - 3$，$Q(s, t) = t^{d - 3} P(1/t, s/t)$是一个多项式。借助$dx = - dt/t^2$，
$$ \omega_P = \frac{P \, dx}{f_y} = - \frac{t^{3 - d} \, Q}{t^{1 - d} \, G_s} \, \frac{dt}{t^2} = - \frac{Q \, dt}{G_s} . $$ {#eq:sdf-plane-infinity}
这在$t \neq 0$和$G_s \neq 0$处成立。在$t \neq 0$和$G_t \neq 0$处，$G_s \, ds + G_t \, dt = 0$将其变为$Q \, ds/G_t$。通过对$G$和$Q$应用第一步，最后两个表达式定义了部分$X \neq 0$上$C$的全纯微分，包含点$t = 0$。它在$t \neq 0$和$f_y \neq 0$处与$\omega_P$一致，因此由@prop:rsurf-identity可知，在$t \neq 0$处也成立。

*独立性。* 设 $\omega_P = 0$。在仿射部分的某点附近，$dx/f_y$ 和 $- dy/f_x$ 中有一个是无零点的微分，因此在仿射部分的每一点处，$P = 0$ 是一个无限集。多项式 $f$ 是不可约的，因为 $F$ 是不可约的（@exr:rsurf-irreducible），且不是 $Z$ 的倍数。若 $P \neq 0$，则 $f$ 不整除 $P$，因为 $\deg P < d$。于是 $f$ 与 $P$ 共同零点是有限个，矛盾。次数不超过 $d - 3$ 的多项式具有基 $x^a y^b$，其中 $a + b \leq d - 3$，共 $\binom{d - 1}{2}$ 个元素。
:::

::: example ex:sdf-klein-fermat (克莱因四次曲线与费马曲线)
对于克莱因四次曲线$f = x^3 y + y^3 + x$，$d = 4$，且$f_y = x^3 + 3 y^2$。三个微分$dx/f_y$、$x \, dx/f_y$和$y \, dx/f_y$是全纯且线性无关的，其亏格为$3$。在费马曲线$x^d + y^d = 1$上，$f_y = d \, y^{d - 1}$。因此，满足$a + b \leq d - 3$的形式$x^a y^b \, dx/y^{d - 1}$是全纯的。对于$d = 3$，这就是唯一的微分形式$dx/y^2$。
:::

在这两个族中，所得的数值都是亏格$g$。由@exr:sdf-upper-bound可知$\dim \Omega(X) \leq g$，所以@eq:sdf-hyperelliptic-differentials是$\Omega(X)$的一个基，并且所有$\omega_P$都构成$\Omega(C)$。第四章证明了，对每个亏格为$g$的紧致曲面$X$，都有$\dim \Omega(X) = g$。

::: check chk:sdf-holomorphic
1. 求$z^2 \, dz/(z - 1)$在$\mathbb{P}^1$的每个点处的阶。
2. 写出空间@eq:sdf-hyperelliptic-differentials在$y^2 = x^8 - 1$情形下的一个基，并求出$dx/y$的零点。
3. 在次数为$4$的费马曲线上，写出@thm:sdf-plane-curve-differentials中的三个形式。
:::
