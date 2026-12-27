---
title: 凸曲线与总曲率
---

椭圆始终向同一侧弯曲。肾形曲线大部分向左弯，但在凹陷处向右弯。本节证明，$\kappa_s$的正负号能判断简单闭曲线属于哪一类。然后讨论闭合曲线的绝对曲率积分。在平面中，这个积分至少为$2\pi$；芬切尔定理证明空间中的闭曲线也有同样的下界。

## 凸曲线

::: definition def:gpc-convex-curve (凸曲线)
简单闭的正则平面曲线，如果对其每一点，整条曲线都位于该点切线所界定的两个闭半平面之一内，就称为**凸曲线**。
:::

::: lean def:gpc-convex-curve
:::

圆是凸的，因为整个圆都在每条切线的圆心一侧。设曲线$\boldsymbol{\beta}$以弧长为参数，固定参数$s$，则从点$\boldsymbol{\beta}(u)$到$\boldsymbol{\beta}(s)$处切线的有向距离称为[高度函数]{.idx}：
$$ h_s(u) = \big( \boldsymbol{\beta}(u) - \boldsymbol{\beta}(s) \big) \cdot J\mathbf{T}(s) . $$ {#eq:gpc-height}
它有$h_s(s) = 0$，$h_s'(u) = \mathbf{T}(u) \cdot J\mathbf{T}(s)$，所以$h_s'(s) = 0$，和$h_s''(s) = \mathbf{T}'(s) \cdot J\mathbf{T}(s) = \kappa_s(s)$。当对于每个$s$，函数$h_s$在整个定义域上要么是$\ge 0$，要么是$\le 0$时，曲线是凸的。

::: theorem thm:gpc-convex (凸曲线与曲率的符号)
设简单闭的正则平面曲线属于$C^2$类。它是凸曲线，当且仅当处处$\kappa_s \ge 0$或处处$\kappa_s \le 0$。
:::

::: proof
设$\boldsymbol{\beta}$以单位速度运动，周期为$L$。

先设$\kappa_s \ge 0$；若$\kappa_s \le 0$，就把曲线反向。设$\theta$是$\mathbb{R}$上的角函数。它单调不减，因为$\theta' = \kappa_s \ge 0$。由@thm:gpc-hopf，$\theta(s + L) - \theta(s) = \pm 2\pi$，且它不为负，所以它等于$2\pi$。假设曲线不是凸的。那么对某个$s_0$，高度函数$h_{s_0}$既有正值又有负值。它在某个$s_1$处取最大值，在某个$s_2$处取最小值，且$h_{s_0}(s_1) > 0 > h_{s_0}(s_2)$。在这些点处$h_{s_0}' = 0$，所以$\mathbf{T}(s_1)$和$\mathbf{T}(s_2)$都垂直于$J\mathbf{T}(s_0)$，即等于$\pm\mathbf{T}(s_0)$。三个向量$\mathbf{T}(s_0), \mathbf{T}(s_1), \mathbf{T}(s_2)$中有两个相等。记它们的参数为$a < b$，满足$b < a + L$。则$\theta(b) - \theta(a)$是$2\pi$在$[0, 2\pi]$中的倍数，因为$\theta$单调不减且$\theta(a + L) = \theta(a) + 2\pi$。若为$0$，则$\theta$在$[a, b]$上为常数。若为$2\pi$，则$\theta$在$[b, a + L]$上为常数。两种情况下，$\mathbf{T}$在连接这两点中某一点的弧上均为常数，所以它们的差是$\mathbf{T}(s_0)$的倍数。于是$h_{s_0}(a) = h_{s_0}(b)$。但三个值$0$、$h_{s_0}(s_1)$和$h_{s_0}(s_2)$互不相同，矛盾。

反过来，设曲线是凸的。对每个$s$，若$h_s \ge 0$处处成立则令$\sigma(s) = 1$，若$h_s \le 0$处处成立则令$\sigma(s) = -1$。两者不能同时成立。否则整条曲线都在$\boldsymbol{\beta}(s)$处的切线上，从而处处$\mathbf{T} = \pm\mathbf{T}(s)$，由连续性$\mathbf{T}$为常数。于是$\boldsymbol{\beta}(u) = \boldsymbol{\beta}(0) + u\mathbf{T}$不是周期的。$\sigma = 1$的集合是闭集。因为若$s_k \to s$且对所有$u$和$k$都有$h_{s_k}(u) \ge 0$，则取极限得$h_s(u) \ge 0$。同样，$\sigma = -1$的集合也是闭集。这两个集合不相交，并覆盖$\mathbb{R}$，所以$\sigma$连续，因而是常数。设$\sigma = 1$。那么每个$h_s$都在$u = s$处取最小值，所以$\kappa_s(s) = h_s''(s) \ge 0$。若$\sigma = -1$，则同理可得$\kappa_s \le 0$。
:::

这个定理要求曲线是简单的。蚶线$r = \frac12 + \cos t$处处满足$\kappa_s > 0$（@sec:gpc-four-vertex中已算出），但它自己和自己相交，其内圈位于某些切线的两侧。@fig:gpc-convex对比了一条凸曲线和一条不是凸曲线的简单曲线。

::: figure fig:gpc-convex {fig=g3-gpc-convex width=1.0}
左图：一个卵形线，画出它在一处的切线，整条曲线都在切线的一侧。中图：一条有凹陷的简单曲线，$\boldsymbol{\beta}(s_0)$处的切线穿过曲线，@thm:gpc-convex的证明中的点$s_1$和$s_2$处的切线都与它平行。右图：每条曲线的$\kappa_s$作为$s/L$的函数。只有带凹陷的曲线则，它变号。
:::

## 平面曲线的总曲率

::: definition def:gpc-total-curvature (总曲率)
闭正则曲线$\boldsymbol{\beta}$属于$C^2$类、长度为$L$，不论在平面中还是在空间中，它的**总曲率**定义为$\int_0^L \kappa(s)\,ds$，其中$\kappa \ge 0$是它的曲率。
:::

::: lean def:gpc-total-curvature
:::

对平面曲线，$\kappa = \lvert \kappa_s \rvert$，总曲率就是切线的总转角，每次转向都按正的计算。

::: corollary cor:gpc-plane-total (平面曲线的总曲率)
$C^2$类的闭正则平面曲线，若旋转指标为$n$，则总曲率至少为$2\pi\lvert n \rvert$。简单闭曲线的总曲率至少为$2\pi$，且取等号当且仅当它是凸曲线。
:::

::: proof
由@eq:gpc-index-integral，$2\pi\lvert n \rvert = \lvert \int_0^L \kappa_s\,ds \rvert \le \int_0^L \lvert \kappa_s \rvert\,ds$。对简单闭曲线，$\lvert n \rvert = 1$，这由@thm:gpc-hopf给出。对连续函数$f$，等式$\lvert \int f \rvert = \int \lvert f \rvert$成立，当且仅当处处$f \ge 0$或处处$f \le 0$。取$f = \kappa_s$，由@thm:gpc-convex完成证明。
:::

## 切线的指示曲线与芬切尔定理

空间中的曲线，曲率没有正负号，旋转指标也没有意义。总曲率仍然有意义，其下界$2\pi$依然成立。证明把单位切向量看作球面上的一条曲线。

::: definition def:gpc-tangent-indicatrix (切线的指示曲线)
设$\boldsymbol{\beta}$是$\mathbb{R}^3$中的单位速度曲线，其**切线的指示曲线**是单位球面$S^2$上的曲线$\mathbf{T} = \boldsymbol{\beta}'$。@fig:gpc-indicatrix给出了一个例子。
:::

::: lean def:gpc-tangent-indicatrix
:::

若$\boldsymbol{\beta}$是闭曲线且属于$C^2$类，则它的指示曲线是一条属于$C^1$类的闭曲线，其长度为$\int_0^L \lVert \mathbf{T}' \rVert\,ds = \int_0^L \kappa\,ds$，即$\boldsymbol{\beta}$的总曲率。它可能在$\kappa = 0$处终止，因此不一定是正则曲线。芬谢尔定理的证明需要关于球面上曲线的两个事实。

::: lemma lem:gpc-sphere-distance (球面上曲线的长度至少等于大圆弧的长度。)
设$\mathbf{c} : [0, t_1] \to S^2$属于$C^1$类，长度为$\ell$。则$\arccos\big(\mathbf{c}(0) \cdot \mathbf{c}(t_1)\big) \le \ell$。
:::

::: proof
设$\mathbf{p} = \mathbf{c}(0)$，$\phi(t) = \mathbf{p} \cdot \mathbf{c}(t)$，$f = \arccos\phi$，并设$\ell(t)$为$\mathbf{c}$在$[0, t]$上的弧长。在$\lvert \phi \rvert < 1$处，$f$可导且导数为$f' = -\phi'/\sqrt{1 - \phi^2}$。由于$\mathbf{c} \cdot \mathbf{c} = 1$，向量$\mathbf{c}'$与$\mathbf{c}$正交。因此$\phi' = (\mathbf{p} - \phi\mathbf{c}) \cdot \mathbf{c}'$，且$\lVert \mathbf{p} - \phi\mathbf{c} \rVert^2 = 1 - \phi^2$。由柯西-施瓦茨不等式可得$\lvert f' \rvert \le \lVert \mathbf{c}' \rVert = \ell'$。

假设 $f(t_1) > \ell(t_1)$。设 $t_0$ 为最大的 $t \le t_1$ 满足 $f(t) \le \ell(t)$；它存在是因为 $f(0) = 0 = \ell(0)$，且由 $f(t_0) = \ell(t_0)$ 可知其连续性。在 $(t_0, t_1]$ 上有 $f > \ell \ge 0$，因此 $\phi < 1$。设 $t_2$ 为 $(t_0, t_1]$ 中第一个满足 $\phi(t_2) = -1$ 的点，若不存在则为 $t_2 = t_1$。在 $(t_0, t_2)$ 上，$f - \ell$ 可导，其导数为 $\le 0$。由中值定理可知 $f(t_2) - \ell(t_2) \le f(t_0) - \ell(t_0) = 0$。这与 $f > \ell$ 在 $(t_0, t_1]$ 上成立相矛盾。
:::

::: lemma lem:gpc-hemisphere (短闭合曲线位于半球内)
一条属于$C^1$类的闭曲线在$S^2$上，长度为$\ell < 2\pi$，对于某个单位向量$\mathbf{m}$，该曲线位于开半球面$\{ \mathbf{x} \in S^2 : \mathbf{x} \cdot \mathbf{m} > 0 \}$内。
:::

::: proof
设$\mathbf{p}$为起点。由介值定理可知，曲线上存在一点$\mathbf{q}$，把曲线分成从$\mathbf{p}$到$\mathbf{q}$的两段弧，每段长度都为$\ell/2 < \pi$。由@lem:gpc-sphere-distance可知$\arccos(\mathbf{p} \cdot \mathbf{q}) < \pi$，因此$\mathbf{q} \ne -\mathbf{p}$。设$\mathbf{m} = (\mathbf{p} + \mathbf{q})/\lVert \mathbf{p} + \mathbf{q} \rVert$为从$\mathbf{p}$到$\mathbf{q}$的短大圆弧的中点，则$\mathbf{p} \cdot \mathbf{m} = (1 + \mathbf{p} \cdot \mathbf{q})/\lVert \mathbf{p} + \mathbf{q} \rVert > 0$。

假设这条曲线离开了关于$\mathbf{m}$的开半球。由介值定理可知，它与大圆$\mathbf{x} \cdot \mathbf{m} = 0$相交于一点$\mathbf{r}$，该点位于两条弧之一上。设这条弧从$\mathbf{p}$到$\mathbf{r}$的长度为$a$，从$\mathbf{r}$到$\mathbf{q}$的长度为$b$，因此$a + b = \ell/2$。令$R\mathbf{x} = 2(\mathbf{x} \cdot \mathbf{m})\mathbf{m} - \mathbf{x}$为绕轴$\mathbf{m}$旋转$\pi$的变换。由于$\lVert \mathbf{p} + \mathbf{q} \rVert^2 = 2(1 + \mathbf{p} \cdot \mathbf{q})$，可得$R\mathbf{q} = \mathbf{p}$，且$R\mathbf{r} = -\mathbf{r}$。在$R$的作用下，从$\mathbf{r}$到$\mathbf{q}$的弧变为从$-\mathbf{r}$到$\mathbf{p}$的弧，其长度为$b$。沿从$\mathbf{r}$回到$\mathbf{p}$的弧前进，再沿上述像反向从$\mathbf{p}$走到$-\mathbf{r}$。这条曲线连接$\mathbf{r}$与$-\mathbf{r}$，长度为$a + b < \pi$。但$\arccos(\mathbf{r} \cdot (-\mathbf{r})) = \pi$，这与@lem:gpc-sphere-distance矛盾。
:::

::: theorem thm:gpc-fenchel (芬谢尔定理)
一条在$\mathbb{R}^3$中属于$C^2$类的闭合正则曲线，其总曲率至少为$2\pi$。一个平面凸曲线的总曲率恰好为$2\pi$。
:::

::: proof
设$\boldsymbol{\beta}$具有单位速度，长度为$L$。由于$\boldsymbol{\beta}$是闭曲线，故$\int_0^L \mathbf{T}\,ds = \boldsymbol{\beta}(L) - \boldsymbol{\beta}(0) = \mathbf{0}$。假设总曲率（即指示曲线的长度）小于$2\pi$。由@lem:gpc-hemisphere可知，存在单位向量$\mathbf{m}$，使得$\mathbf{T} \cdot \mathbf{m} > 0$处处成立。于是$\int_0^L \mathbf{T} \cdot \mathbf{m}\,ds > 0$，这与$\int_0^L \mathbf{T}\,ds = \mathbf{0}$矛盾。第二个结论见@cor:gpc-plane-total。
:::

芬谢尔证明了更多：总曲率恰好等于$2\pi$只对平面凸曲线成立[@fenchel1929]。我们不证明这部分。二十年后，法里和米尔诺找到了关于结的下一个界。空间中一条没有自交的闭曲线，如果无法通过这类曲线之间的变形变成圆，就称为打结的。精确的表述需要用到拓扑语言。

::: theorem thm:gpc-fary-milnor (法里-米尔诺)
在$\mathbb{R}^3$中打结的闭曲线，其总曲率大于$4\pi$[@fary1949; @milnor1950]。
:::

::: figure fig:gpc-indicatrix {fig=g3-gpc-indicatrix width=1.0}
左：空间中的闭曲线$(\cos t, \sin t, 0.6\sin 2t)$。右：它的切指示曲线在单位球面上，在球面后方的部分用虚线表示。这条指示曲线的长度为$8.95 > 2\pi$，不在任何开半球内。
:::

::: check chk:gpc-convex
1. 证明椭圆$(\cos t, 2\sin t)$是凸曲线，并说明@thm:gpc-convex。
2. 求体育场形边界的总曲率：两个半径为$1$的半圆，由两条长为$3$的线段连接。这条曲线只属于$C^1$类；分段计算$\int \lvert \kappa_s \rvert\,ds$。
3. 一条闭空间曲线处处满足$\kappa \le 1$。证明它的长度至少为$2\pi$。
:::
