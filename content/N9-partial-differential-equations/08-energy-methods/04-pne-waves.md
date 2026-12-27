---
title: 有界集合上的波
---

一个边缘固定的鼓面受到一次推动。同样的推动能否导致两种不同的运动？单位面积质量为$1$时，膜的动能是$\frac12 \int u_t^2 \, dx$。弹性势能是克服张力所做的功，为$\frac12 c^2 \int |\nabla u|^2 \, dx$。

::: definition def:pne-wave-energy (波的能量)
设$u$是$u_{tt} = c^2 \Delta u$在$U$上的解。时刻$t$时，波$u$的**能量**为
$$ E(t) = \frac12 \int_U \big( u_t^2 + c^2 |\nabla u|^2 \big) \, dx . $$ {#eq:pne-energy}
第一部分是*动能*，第二部分是*势能*。
:::

::: lean def:pne-wave-energy
:::

我们取$c = 1$，因为$v(x, s) = u(x, \frac sc)$的速度是$1$（@eq:pwv-scale）。设$T > 0$。问题是
$$ u_{tt} - \Delta u = f \ \text{ in } U \times (0, T] , \qquad u = b \ \text{ on } \partial U \times [0, T] , \qquad u = g , \ u_t = h \ \text{ at } t = 0 . $$ {#eq:pne-wave-problem}

::: theorem thm:pne-wave-uniqueness (有界集合上的波) {lean="none: needs the divergence theorem on a bounded domain for the energy identity, which Mathlib does not have"}
设$U$有界且边界光滑，设$u$在$\bar U \times [0, T]$上属于$C^2$类。

1. 设$u_{tt} = \Delta u$。若在$\partial U \times [0, T]$上$u_t = 0$，或在那里有$\partial_\nu u = 0$，则$E$是常数。
2. 这类函数中至多有一个$u$解@eq:pne-wave-problem。把条件$u = b$换成$\partial_\nu u = b$后同样成立。
3. 设$u$是满足$b = 0$的@eq:pne-wave-problem的解。则对$0 \le t \le T$，
$$ \sqrt{2 E(t)} \le \sqrt{2 E(0)} + \int_0^t \lVert f(\cdot, s) \rVert \, ds \qquad \text{and} \qquad \lVert u(\cdot, t) \rVert \le \lVert g \rVert + \int_0^t \sqrt{2 E(s)} \, ds . $$ {#eq:pne-wave-bound}
:::

::: proof
计划：带源项计算一次$E'$，然后读出三个部分。

由@eq:pne-by-ut，取$\Delta u = u_{tt} - f$，
$$ E'(t) = \int_U u_t \, u_{tt} \, dx - \int_U u_t \, \Delta u \, dx + \int_{\partial U} u_t \, \partial_\nu u \, dS = \int_U u_t f \, dx + \int_{\partial U} u_t \, \partial_\nu u \, dS . $$ {#eq:pne-energy-rate}

*第一部分.* 这里$f = 0$，且边界积分的一个因子为$0$。所以$E' = 0$。

*第二部分.* 两个解的差$w$在$t = 0$处有$w_{tt} = \Delta w$和$w = w_t = 0$。第一种情况下，对所有$t$有$\partial U$上的$w = 0$，所以那里有$w_t = 0$。第二种情况下，$\partial_\nu w = 0$。由第一部分，$w$的能量是常数，且在$t = 0$处为$0$。所以在$U \times [0, T]$中$w_t = 0$，且$w(x, t) = w(x, 0) = 0$。

*第三部分.* 由于$b = 0$，在$\partial U$上有$u_t = 0$，因此$E' = \int_U u_t f \, dx \le \sqrt{2E} \, \lVert f \rVert$。令$\varepsilon > 0$。函数$\sqrt{2E + \varepsilon}$可导，在$E = 0$处也可导，其导数为$E' (2E + \varepsilon)^{-1/2} \le \lVert f \rVert$。积分后令$\varepsilon \to 0$。第二个界同样处理$\sqrt{\lVert u \rVert^2 + \varepsilon}$，其中用到$\frac{d}{dt} \lVert u \rVert^2 = 2 \int_U u \, u_t \, dx \le 2 \lVert u \rVert \sqrt{2E}$。
:::

第三部分讲对数据的依赖：当$g$、$\nabla g$、$h$和$f$的平均值发生小变化时，$u$、$\nabla u$和$u_t$的平均值也只发生小变化。解的存在则是另一回事。这类解需要在$U$的边缘与$t = 0$相接的地方满足条件，例如在$\partial U$上满足$g = b$和$h = b_t$（参见@prop:pwv-reflection）。当$b = f = 0$时，第7章用特征函数构造解。

公式@eq:pne-energy-rate是一个平衡关系：源项做功$\int u_t f$，边界做功$\int u_t \, \partial_\nu u$。一个人摇动绳子的一端时，这一端在移动（$u_t \ne 0$），也在被拉（$\partial_\nu u \ne 0$），能量就这样进入。固定的一端只被拉、不移动，所以不做功。在$\mathbb{R}^n$上，@prop:fpde-wave-energy用傅里叶变换证明能量守恒，对更一般的解也成立。

若$u(x, t)$是解，则$u(x, T - t)$也是解。所以某一时刻的状态$(u, u_t)$既能决定未来，也能决定过去。对于热现象，这个问题要难得多（@sec:pne-backward）。

::: check chk:pne-waves
1. 一根两端固定的弦在$(0, \pi)$上，已知$g = 2 \sin x$、$h = \sin 3x$和$c = 1$。计算它的能量。
2. 在一端带有弹簧时，有$\partial_\nu u = -\kappa u$，其中$\kappa > 0$。现在哪个量保持不变？
3. 在$U$上的波，如果满足$u = 0$，并且$\partial U$、$f = 0$，它能在有限时间内静止吗？
:::
