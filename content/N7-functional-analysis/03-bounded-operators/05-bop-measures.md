---
title: $C(K)$的对偶
---

N3，第14章承诺，N7通过测度描述了$C(K)$的对偶。N6已完成这项工作。对于一个紧Hausdorff空间$K$，每个连续函数在无穷远处趋于零，因此$C(K) = C_0(K)$，而@thm:rmk-dual给出了其对偶。

每个$f \in C(K)^*$恰好是$K$上某个带号拉东测度$\nu$的$f = \Lambda_\nu$，其中
$$ \Lambda_\nu(u) = \int_K u \, d\nu , \qquad \lVert \Lambda_\nu \rVert = |\nu|(K) . $$
这里$|\nu|$是$\nu$（@def:radn-total-variation）的总变差。在$K$上的有符号Radon测度构成一个向量空间，而$|\nu|(K)$是该空间上的一个范数。因此，该定理说明$\nu \mapsto \Lambda_\nu$是一个保持范数的线性双射，映射到$C(K)^*$。至于$c_0$，我们说$C(K)$的对偶空间是$K$上有符号Radon测度的空间，配备总变差范数。

本节中的字母$K$是紧空间，不是字符串的算子。

## 质点与密度

最常见的两种度量方式。一个点质量 $\delta_c$ 给出范数 $u \mapsto u(c)$，其范数为 $1$。一个相对于正测度 $\mu$ 的密度 $w \in L^1(K, \mu)$ 给出 $u \mapsto \int u \, w \, d\mu$，其范数为 $\int |w| \, d\mu$（@prop:radn-density-parts）。当点质量位于 $\mu$ 测度为 $0$ 的点上时，这两种类型的测度互不相交，因此它们的范数相加。

::: example ex:bop-two-points (两个数值的差)
在$C[0, 1]$上，设$f(u) = u(0) - u(1)$。则$f = \Lambda_\nu$满足$\nu = \delta_0 - \delta_1$，且$|\nu| = \delta_0 + \delta_1$。因此$\lVert f \rVert = 2$。范数被达到：$u(x) = 1 - 2x$具有$\lVert u \rVert_\infty = 1$和$f(u) = 2$。
:::

正泛函还要更简单。若对每个$u \ge 0$都有$f(u) \ge 0$，则其测度为正，且$\lVert f \rVert = \nu(K) = f(1)$。常数$1$达到该范数。

## 有界变差函数

在$[a, b]$上，有同一定理的一个更早的形式。Riesz于1909年证明了：每个$f \in C[a, b]^*$都是Riemann-Stieltjes积分$f(u) = \int_a^b u \, d\alpha$，其中$\alpha$为某个有界变差函数，且$V_a^b(\alpha) = \lVert f \rVert$（@thm:bv-riesz，[@riesz1909】）。测度与函数由$\alpha(x) = \nu([a, x])$相联系，其中$x > a$且$\alpha(a) = 0$。因此$\alpha$在$(a, b)$上右连续。$\alpha$的跳跃是$\nu$的一个点质量；$\alpha$光滑的部分是一个密度$\alpha'$。

::: example ex:bop-variation (跳跃与斜率)
在$C[0, 1]$上，设$f(u) = \int_0^1 u(x) \, dx - u(\frac12)$。其测度为$\nu = m - \delta_{1/2}$，其中$m$是勒贝格测度，其函数是
$$ \alpha(x) = x \ \text{ for } 0 \le x < \tfrac12 , \qquad \alpha(x) = x - 1 \ \text{ for } \tfrac12 \le x \le 1 . $$
@fig:bop-variation展示了$\alpha$。其变差为$\frac12 + 1 + \frac12 = 2$，所以$\lVert f \rVert = 2$。该范数不能达到。若$|u| \le 1$且$f(u) = 2$，则$u = 1$几乎处处成立，且$u(\frac12) = -1$，而任何连续的$u$都不能做到这一点。设连续函数$u$除$\frac12$附近的一个小区间外处处满足$1$，并在这个小区间内降到$-1$，则可使$f(u)$接近$2$。
:::

::: figure fig:bop-variation {fig=n7-bop-variation width=0.7}
泛函$u \mapsto \int_0^1 u - u(\frac12)$在$[0, 1]$上的对应函数$\alpha$。它以勒贝格测度的密度$1$上升，并在$x = \frac12$处下降$1$，对应点质量$-\delta_{1/2}$。其总变差为$2$，即该泛函的范数。
:::

一个函数$u \mapsto \int u \, w \, dm$在$w \in L^1[0, 1]$处取得范数，当且仅当存在一个连续函数$u$在$|u| \le 1$上等于$w$的符号，几乎处处在$w \ne 0$成立的集合上。对于$w = \mathbb{1}_{[0, 1/2]} - \mathbb{1}_{(1/2, 1]}$，范数是$1$，必须存在一个连续函数$u$满足$|u| \le 1$，该函数在$\frac12$处需从$1$跃变到$-1$。

$C[0, 1]$的对偶空间远大于$C[0, 1]$本身。它包含$L^1[0, 1]$（作为有密度的测度），也包含每一个点质量。两个不同的点质量之间的距离为$\lVert \delta_s - \delta_t \rVert = 2$。因此，对偶空间存在不可数个点，它们两两之间的距离为$2$，所以对偶空间不可分，尽管$C[0, 1]$可分。第7章研究该对偶空间上的弱*拓扑，在该拓扑下，当$t \to s$时$\delta_t \to \delta_s$。

::: check chk:bop-measures
1. 求 $u \mapsto u(0) + u(\frac12) + u(1)$ 在 $C[0, 1]$ 上的范数，并找出一个达到该范数的 $u$。
2. 求$u \mapsto \int_0^1 x \, u(x) \, dx - u(1)$在$C[0, 1]$上的范数。这个范数是否达到？
3. 设$f$在$C[0, 1]$上为正。为何$\lVert f \rVert = f(1)$？
:::
