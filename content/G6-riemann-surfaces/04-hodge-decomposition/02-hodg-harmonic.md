---
title: 调和微分形式
---

紧致曲面上的调和函数是常数，本节将证明这一点。因此在紧致曲面上，合适的对象不是调和函数，而是局部形如$du$且$u$调和的微分形式。本章中的形式均光滑且取复系数，除非另有说明。

## 定义

::: definition def:hodg-harmonic-differential (调和微分形式) {lean="none: Mathlib has no differential forms on a manifold, and no exterior derivative or star operator on them"}
设$X$为黎曼曲面。$X$上的**调和微分**是$X$上的光滑$1$-形式$\omega$，满足

$$ d\omega = 0 \qquad \text{and} \qquad d \star \omega = 0 . $$ {#eq:hodg-harmonic}
:::

在图中设$\omega = P \, dx + Q \, dy$，则$\star \omega = - Q \, dx + P \, dy$。于是$d\omega = (Q_x - P_y) \, dx \wedge dy$，且$d \star \omega = (P_x + Q_y) \, dx \wedge dy$。所以$\omega$调和当且仅当

$$ P_y = Q_x \qquad \text{and} \qquad P_x = - Q_y . $$ {#eq:hodg-harmonic-chart}

当$P$和$Q$为实数时，这些正是$P - iQ$的柯西-黎曼方程。调和微分也满足$P_{xx} + P_{yy} = - Q_{yx} + Q_{xy} = 0$，同样地，$Q$也是调和的。

::: proposition prop:hodg-harmonic-local (局部形式) {lean="none: the statement uses harmonic differentials on a surface, which Mathlib does not have"}
一个光滑的$1$-形式$\omega$在$X$上是调和的，当且仅当$X$中的每一点都有一个邻域$U$，以及一个复调和函数$u$在$U$上定义，满足$\omega = du$在$U$上成立。
:::

::: proof
在图中，对光滑函数$u$，有$d \star du = (u_{xx} + u_{yy}) \, dx \wedge dy$。若$\omega = du$且$u$调和，则$d\omega = 0$，$d \star \omega = 0$。反之，设$\omega$调和。在坐标圆盘上，对闭形式$\omega$的实部和虚部分别应用庞加莱引理（@thm:drc-poincare-lemma），可知它是某个光滑$u$的$du$。于是$0 = d \star du$表明$u$调和。
:::

在每个点附近，一个实调和函数$u$是某个全纯函数（@thm:harm-conjugate-exists）的实部。这仅在局部成立。在$\mathbb{C} \setminus \{ 0 \}$上，函数$\log |z|$是调和的，但它在那里不是某个全纯函数的实部。

::: lemma lem:hodg-harmonic-constant (紧致曲面上的调和函数)
在紧致黎曼面上，调和函数是常数。
:::

::: proof
实部和虚部都是调和的，因此设$u$为实值。由于$X$紧致，$u$达到最大值$M$。集合$\{ u = M \}$非空且闭。它也是开的：若$u(p) = M$，则在$p$处的坐标圆盘中，由最大值原理（@thm:harm-maximum）可知$u = M$在该圆盘上成立。由于$X$连通，故$u = M$在$X$上成立。
:::

::: lean lem:hodg-harmonic-constant
:::

因此在紧致曲面上，若是某个全局函数$f$的$df$，则这个调和微分为$0$。紧致曲面上的调和微分是通过周期而不是通过函数求得的。

## 全纯部分与反全纯部分

由@prop:sdf-star-conformal可知，$\star$将类型为$(1, 0)$的微分形式乘以$-i$，并将类型为$(0, 1)$的微分形式乘以$i$。因此，一个$1$型微分形式$\omega$的两部分是

$$ \omega^{1, 0} = \tfrac{1}{2} (\omega + i \star \omega) , \qquad \omega^{0, 1} = \tfrac{1}{2} (\omega - i \star \omega) . $$ {#eq:hodg-parts-star}

::: proposition prop:hodg-harmonic-split (调和 = 全纯 + 反全纯) {lean="none: the statement uses harmonic differentials and the star operator on a surface, which Mathlib does not have"}
一个光滑的$1$-形式$\omega$在$X$上是调和的，当且仅当$\omega = \alpha + \bar\beta$满足$\alpha, \beta \in \Omega(X)$。形式$\alpha$和$\beta$是唯一的。如果$\omega$是调和的，那么$\star \omega$和$\bar\omega$也是调和的。
:::

::: proof
设$\omega$为调和的。由@eq:hodg-parts-star可知，形式$\omega^{1, 0}$是闭的，因此由@thm:sdf-closed得$\alpha = \omega^{1, 0}$属于$\Omega(X)$。同样地，$\omega^{0, 1}$也是闭的，其共轭形式$\beta$是类型为$(1, 0)$的闭形式，因此$\beta \in \Omega(X)$。

反过来，设$\alpha \in \Omega(X)$。则由同一定理得$d\alpha = 0$，且$d \star \alpha = - i \, d\alpha = 0$，所以$\alpha$是调和的。方程@eq:hodg-harmonic是线性的，且$\star \bar\omega = \overline{\star \omega}$，因此当$\omega$是调和的时，$\bar\omega$也是调和的，且$\alpha + \bar\beta$是调和的。由于$\alpha$是类型$(1, 0)$的，而$\bar\beta$是类型$(0, 1)$的，它们是$\omega$的两个部分，且是唯一的。最后，当$\omega$是闭的时，$\star \star \omega = - \omega$也是闭的，所以$\star \omega$是调和的。
:::

例如，$\mathbb{P}^1$没有全纯微分，只有$0$（@prop:sdf-sphere-dz）。所以它没有调和微分，只有$0$。曲面$X_{a, b}$的@ex:hodg-l-shape具有调和微分$dz$和$d\bar z$，因而具有$dx$和$dy$。我们将看到，它们还有两个维数。

::: proposition prop:hodg-torus (在环面上的调和微分形式) {lean="none: Mathlib has no de Rham cohomology and no differential forms on a manifold"}
$X = \mathbb{C}/\Lambda$上的调和微分是满足$a, b \in \mathbb{C}$的形式$a \, dx + b \, dy$。$H^1(X; \mathbb{C})$中的每一类恰好包含一个这样的形式。
:::

::: proof
形式$dx$和$dy$在平移下不变，因此是$X$上的形式，且是调和的。每个$\alpha \in \Omega(X)$都由@prop:sdf-torus-dz写成$c \, dz$，其中$c \in \mathbb{C}$。由@prop:hodg-harmonic-split可知，调和微分是$c \, dz + c' \, d\bar z$，它们是$dx$与$dy$的组合（@fig:hodg-harmonic-torus）。

空间$H^1(X; \mathbb{C})$的维数是$2$（@prop:drc-torus）。形式$a \, dx + b \, dy$沿从$0$到$\lambda \in \Lambda$的线段有周期$a \operatorname{Re} \lambda + b \operatorname{Im} \lambda$。如果它在$\mathbb{R}$上线性无关的两个$\lambda$上都是$0$，那么$a = b = 0$。所以从调和微分到$H^1(X; \mathbb{C})$的映射是维数均为$2$的空间之间的单射，因此是双射。
:::

这里$H^1(X; \mathbb{C})$是闭的复$1$-形式模去形式$df$所得的空间，其中$f$为复的。一个复形式是闭的或恰当的，当且仅当它的实部和虚部是闭的或恰当的，因此$\dim_{\mathbb{C}} H^1(X; \mathbb{C}) = \dim_{\mathbb{R}} H^1(X)$。

::: figure fig:hodg-harmonic-torus {fig=g6-hodg-harmonic-torus width=0.92}
在单位正方形上画出的平方环面上的三个闭形式。某点处的箭头具有$P \, dx + Q \, dy$的分量$P$和$Q$。(a) 调和形式$dx$。(b) 调和形式$dy = \star dx$。(c) 满足$f = \frac{1}{8} \sin(2 \pi x) \cos(2 \pi y)$的形式$dx + df$。它与$dx$有相同的周期，但范数更大。
:::

## 一类中最短的形式

::: example ex:hodg-shortest (平方环面上的最小范数)
设$X = \mathbb{C}/(\mathbb{Z} + i \mathbb{Z})$，且设$f$为$X$上的光滑函数。由富比尼定理及$f$的周期性，$\langle df, dx \rangle = \int_0^1 \int_0^1 f_x \, dx \, dy = 0$。所以

$$ \| dx + df \|^2 = \| dx \|^2 + \| df \|^2 \ge \| dx \|^2 = 1 . $$

所有具有$dx$的周期的闭形式都具有形式$dx + df$。所以$dx$是其类中最短的形式。对于@fig:hodg-harmonic-torus的$f$，$f_x = \frac{\pi}{4} \cos(2 \pi x) \cos(2 \pi y)$和$f_y = - \frac{\pi}{4} \sin(2 \pi x) \sin(2 \pi y)$。每个正方形上的平均值是$\frac{\pi^2}{16} \cdot \frac{1}{4}$，所以$\| df \|^2 = \pi^2/32 \approx 0.31$。
:::

这是每个紧致曲面的模式。一个类的调和形式是该类中范数最小的闭形式，即从$0$到所有$\omega + df$集合的垂足。要找到垂足，我们需要一个完备空间。

::: check chk:hodg-harmonic
1. $x \, dx - y \, dy$在$\mathbb{C}$上是调和的吗？$x \, dy$呢？$y \, dx + x \, dy$呢？
2. 在$\mathbb{C}$上把$dx$写成$\alpha + \bar\beta$，其中$\alpha$和$\beta$是全纯微分。
3. 在$\mathbb{C} \setminus \{ 0 \}$上设$\omega = d \log |z|$。求$\star \omega$以及全纯部分$\omega^{1, 0}$。
:::
