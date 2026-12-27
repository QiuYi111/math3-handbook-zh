---
title: 庞加莱引理
---

每个恰当形式都是闭形式。本节问的是反过来是否成立。答案取决于集合$U$的形状，正如第12章中闭向量场的情形一样。

## 闭而不恰当的形式

在$U = \mathbb{R}^2 \setminus \{\mathbf{0}\}$上，设$d\theta$为@def:angle-field的角度场对应的1-形式：
$$ d\theta = \frac{-y \, dx + x \, dy}{x^2 + y^2} . $$ {#eq:df-angle-form}
这个名称说明，它在每一点附近都是极角$\theta$的微分。它是闭的：$d(d\theta) = \big( \partial_x \frac{x}{x^2 + y^2} + \partial_y \frac{y}{x^2 + y^2} \big) \, dx \wedge dy = 0$。它不恰当。设$c(t) = (\cos 2\pi t, \sin 2\pi t)$为单位圆作为奇异1-立方体。则$\int_c d\theta = \int_0^1 2\pi \, dt = 2\pi$。若在$U$上有函数$f$满足$d\theta = df$，则@thm:stokes-cube会给出$\int_c df = f(c(1)) - f(c(0)) = 0$，因为$c(1) = c(0)$。用形式的语言说，这就是@prop:angle-form-not-exact。@fig:df-closed-not-exact把$d\theta$画成一叠等值线，如@fig:df-one-form-levels所示。这些等值线是从原点出发的射线，它们无法拼成$U$上同一个函数的等值曲线。

::: figure fig:df-closed-not-exact {fig=n2-closed-not-exact width=0.55}
不含原点的平面上的角度形式$d\theta$，画成射线$\theta = 2\pi j / 16$。在每一点附近，这些射线是极角的等值线。单位圆穿过所有16条射线，沿圆周$\int d\theta = 2\pi$。若函数$\theta$以$d\theta$为微分，它沿圆周会增加$2\pi$，所以必然在某处跳跃，如虚线射线处那样。
:::

## 星形集合

回顾@def:star-shaped，若从$\mathbf{c}$到$U$中每一点的线段都在$U$内，则称$U$关于$\mathbf{c}$是星形的。把$\mathbf{c}$移到原点。对于$U$上的$k$次形式$\omega$，满足$k \ge 1$时，定义$(k - 1)$次形式$K\omega$为
$$ (K\omega)(\mathbf{x})(\mathbf{v}_1, \dots, \mathbf{v}_{k-1}) = \int_0^1 t^{k-1} \, \omega(t\mathbf{x})(\mathbf{x}, \mathbf{v}_1, \dots, \mathbf{v}_{k-1}) \, dt . $$ {#eq:df-cone}
对于$k = 1$，$K\omega(\mathbf{x}) = \int_0^1 \omega(t\mathbf{x})(\mathbf{x}) \, dt$是沿从$\mathbf{0}$到$\mathbf{x}$的线段对$\omega$的积分，即@eq:li-poincare的势。对于较大的$k$，有一个图示，即@fig:df-star-shaped-homotopy的锥构造。设$s$是$U$中的一个奇异$(k - 1)$-立方体，设$C(t, \mathbf{u}) = t \, s(\mathbf{u})$是以原点为顶点、覆盖$s$的锥，这是一个奇异$k$-立方体。函数$C$的导数将$\mathbf{e}_1$映射到$s(\mathbf{u})$，并将其余基向量映射到$t$倍的$s$的偏导数。由@eq:df-pullback-value即得$\int_s K\omega = \int_C \omega$。因此，$K\omega$度量的是$k - 1$维的部分，即$\omega$在该部分上的锥上的积分。

::: figure fig:df-star-shaped-homotopy {fig=n2-star-shaped-homotopy width=0.6}
一个关于原点呈星形的集合，中间的曲线$s$，以及以$s$为底的锥$C(t, u) = t \, s(u)$，锥由原点到$s$上各点的线段填满。算子$K$（见@eq:df-cone）把2-形式$\omega$变成1-形式，后者沿$s$的积分等于$\omega$在锥上的积分。
:::

::: theorem thm:poincare-lemma-forms (庞加莱引理) {lean="none: the proof needs differentiation under the integral sign for the operator K, and it is long"}
设$U \subseteq \mathbb{R}^n$是开集，且关于$\mathbf{0}$呈星形；设$U$上的$k$-形式$\omega$满足$k \ge 1$。则
$$ \omega = d(K\omega) + K(d\omega) . $$ {#eq:df-homotopy-formula}
特别地，$U$上每个闭的$k$-形式都是恰当的：$\omega = d(K\omega)$。
:::

这里不证明该公式。$k = 1$的情形见第12章的@thm:poincare-lemma，@exr:df-poincare-one用微分形式重写了那个证明。一般$k$的情形见@exr:df-poincare-k。证明在@eq:df-cone中对积分号下求导，与第12章相同，唯一的新的工作是整理符号。

在$\mathbb{R}^3$中，借助@fig:df-forms-table的对照，引理给出关于星形开集的三条结论。旋度为$\mathbf{0}$的场是梯度场。散度为0的场是某个场的旋度，即它的矢量势；这把@prop:sg-vector-potential从盒子推广到星形集。每个函数都是某个场的散度，因为$\mathbb{R}^3$上每个3-形式都是闭的。

## 孔在哪里

在非星形的集合上，闭形式未必恰当。去掉一个点的平面上的角度形式说明了这一点。在$\mathbb{R}^3 \setminus \{\mathbf{0}\}$中，反平方场$\mathbf{x} / \lVert \mathbf{x} \rVert^3$的通量形式是闭的，因为该场的散度为0。但它通过单位球面的通量是$4\pi$（@ex:surf-inverse-square），@exr:df-sphere-not-exact表明它不是恰当的。在集合上，闭$k$-形式模去恰当$k$-形式的商，衡量该集合$k$维的洞。第 G4 卷《流形》以此为基础：定义弯曲空间上的微分形式，证明带边流形的斯托克斯定理，并计算球面和环面的这些形式空间。

::: check chk:df-poincare
1. 设 $\omega = dx \wedge dy$ 在 $\mathbb{R}^2$ 上。用 @eq:df-cone 计算 $K\omega$，并验证 $d(K\omega) = \omega$。
2. 设$U$是去掉闭半直线$\{(x, 0) : x \le 0\}$的平面。$d\theta$在$U$上是否恰当？给出$U$上的函数$f$，使$df = d\theta$成立；或者说明理由。
:::
