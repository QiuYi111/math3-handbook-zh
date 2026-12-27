---
title: 极限与连续性
---

设$D \subseteq \mathbb{R}^n$和$\mathbf{f} \colon D \to \mathbb{R}^m$。N1中的定义可以照搬过来，只需把绝对值换成范数。如果每个球$B(\mathbf{a}, r)$都包含$D$中除$\mathbf{a}$以外的一个点，就称点$\mathbf{a}$是$D$的[聚点]{.idx}。点$\mathbf{a}$不必属于$D$。例如，$\mathbf{0}$是$\mathbb{R}^2 \setminus \{\mathbf{0}\}$的聚点。

::: definition def:top-function-limit (多元函数的极限)
设$\mathbf{a}$是$D$的聚点。函数$\mathbf{f}$在$\mathbf{a}$处的极限是$\mathbf{L} \in \mathbb{R}^m$，记作$\lim_{\mathbf{x} \to \mathbf{a}} \mathbf{f}(\mathbf{x}) = \mathbf{L}$，如果对每个$\varepsilon > 0$，都存在$\delta > 0$，使得对所有满足$0 < \lVert \mathbf{x} - \mathbf{a} \rVert < \delta$的$\mathbf{x} \in D$，都有$\lVert \mathbf{f}(\mathbf{x}) - \mathbf{L} \rVert < \varepsilon$。
:::

::: lean def:top-function-limit
:::

::: definition def:continuous-rn (在$\mathbb{R}^n$中的连续性)
函数$\mathbf{f}$在$\mathbf{a} \in D$处连续，是指对于每一个$\varepsilon > 0$，都存在一个$\delta > 0$，使得当$\mathbf{x} \in D$满足$\lVert \mathbf{x} - \mathbf{a} \rVert < \delta$时，有$\lVert \mathbf{f}(\mathbf{x}) - \mathbf{f}(\mathbf{a}) \rVert < \varepsilon$。若函数在$D$的每一点上都连续，则称它在$D$上连续。
:::

::: lean def:continuous-rn
:::

在$\mathbf{a}$处的聚点$D$位于$D$内时，连续性意味着$\lim_{\mathbf{x} \to \mathbf{a}} \mathbf{f}(\mathbf{x}) = \mathbf{f}(\mathbf{a})$。从球体的角度来看，$\mathbf{f}$将$D$中位于$B(\mathbf{a}, \delta)$内的点映射到$B(\mathbf{f}(\mathbf{a}), \varepsilon)$。@fig:top-surface-continuous以两个变量的函数为例，其图像为一个曲面，展示了这一现象。

::: figure fig:top-surface-continuous {fig=n2-surface-continuous width=0.7}
连续二元函数的图像$z = f(x, y)$画在正方形$[-1, 1]^2$上，是用一族曲线画出的。平面上$\mathbf{a}$附近的一个小圆盘中的点$\mathbf{x}$，其函数值$f(\mathbf{x})$接近$f(\mathbf{a})$，所以圆盘上方的那部分图像停留在点$(\mathbf{a}, f(\mathbf{a}))$附近。
:::

N1中序列准则的证明（@thm:sequential-criterion）同样可以一字不改地用于范数。

::: proposition prop:top-sequential-criterion ($\mathbb{R}^n$中的序列准则)
函数$\mathbf{f} \colon D \to \mathbb{R}^m$在$\mathbf{a} \in D$处连续，当且仅当对$D$中每个满足$\mathbf{x}_k \to \mathbf{a}$的数列$(\mathbf{x}_k)$，都有$\mathbf{f}(\mathbf{x}_k) \to \mathbf{f}(\mathbf{a})$。同样，$\lim_{\mathbf{x} \to \mathbf{a}} \mathbf{f}(\mathbf{x}) = \mathbf{L}$当且仅当对$D \setminus \{\mathbf{a}\}$中每个收敛到$\mathbf{a}$的数列，都有$\mathbf{f}(\mathbf{x}_k) \to \mathbf{L}$。
:::

::: lean prop:top-sequential-criterion
:::

::: proposition prop:top-continuity-rules (构造连续函数)
1. 一个映射$\mathbf{f} = (f_1, \dots, f_m) \colon D \to \mathbb{R}^m$在$\mathbf{a}$处连续当且仅当每个分量$f_i$都连续。
2. $D \to \mathbb{R}$上的连续函数之和、积与商（分母不为0）都是连续函数。
3. 如果$\mathbf{f}$在$\mathbf{a}$处连续，且$\mathbf{g}$在$\mathbf{f}(\mathbf{a})$处连续，则$\mathbf{g} \circ \mathbf{f}$在$\mathbf{a}$处连续。
4. 线性映射、坐标函数$\mathbf{x} \mapsto x_i$和范数$\mathbf{x} \mapsto \lVert \mathbf{x} \rVert$在$\mathbb{R}^n$上是连续的。
:::

::: proof
第1至第3部分由序列准则和N1的极限运算法则推出，用到了@prop:coordinatewise-convergence和@thm:limit-algebra。线性映射由@prop:linear-maps-continuous可知是连续的，而$\mathbf{x} \mapsto x_i$就是线性映射$\mathbf{x} \mapsto \mathbf{e}_i \cdot \mathbf{x}$。对于范数，由于$\big| \lVert \mathbf{x} \rVert - \lVert \mathbf{a} \rVert \big| \le \lVert \mathbf{x} - \mathbf{a} \rVert$，取$\delta = \varepsilon$即可。
:::

::: lean prop:top-continuity-rules
:::

所以，$x_1, \dots, x_n$ 中的每个多项式在 $\mathbb{R}^n$ 上连续，且每个多项式商在分母不为零的地方连续。对于 N1 中的初等函数，如 $\exp$ 和 $\sin$（@def:exp，@def:sin），其复合函数如 $f(x, y) = \exp(-x^2 - y^2) \sin(xy)$ 在 $\mathbb{R}^2$ 上连续。

## 只沿直线取极限还不够

在一元情况下，一个点可以从两侧逼近。在平面中，它可以沿着通过该点的每一条直线逼近，也可以沿着曲线逼近。极限必须对所有这些情况同时成立。

::: example ex:top-limit-along-lines (每条直线上的极限，但没有极限)
设$f(x, y) = \dfrac{x y^2}{x^2 + y^4}$定义在$(x, y) \ne (0, 0)$上有意义。在坐标轴上，$f = 0$。在直线$y = mx$上，当$m \ne 0$时，
$$ f(x, mx) = \frac{m^2 x^3}{x^2 + m^4 x^4} = \frac{m^2 x}{1 + m^4 x^2} \to 0 \quad (x \to 0) . $$
所以，沿每一条过原点的直线，$f$都趋于 0。然而，在抛物线$x = y^2$上，对每个$y \ne 0$，都有$f(y^2, y) = y^4 / (2y^4) = 1/2$。点$(1/k^2, 1/k)$当 k 增大时趋于$(0, 0)$，函数值为$1/2$；而点$(1/k, 0)$趋于$(0, 0)$，函数值为 0。由@prop:top-sequential-criterion，$f$在原点没有极限。@fig:top-limit-along-lines展示了三条直线上以及抛物线上的函数值。
:::

::: figure fig:top-limit-along-lines {fig=n2-limit-along-lines width=0.75}
三条直线的点$(t, mt)$上的函数值$f(x, y) = x y^2 / (x^2 + y^4)$，对$m = 1/2, 1, 2$，作为$t$的函数。每条曲线当$t \to 0$时都趋于 0，并且每条曲线的最大值都是$1/2$。在抛物线$x = y^2$的点$(t^2, t)$处，对每个$t \ne 0$，函数值都是$1/2$。
:::

要证明极限存在，可以用一个趋于 0 的量来界定函数。对$g(x, y) = x^2 y / (x^2 + y^2)$，因为$x^2 \le x^2 + y^2$，所以$|g(x, y)| \le |y| \le \lVert (x, y) \rVert$。因此$\lim_{(x, y) \to (0, 0)} g(x, y) = 0$，取$\delta = \varepsilon$即可。极坐标$x = r\cos\theta$，$y = r\sin\theta$常常能给出这样的界：这里$g = r \cos^2\theta \sin\theta$，且$|g| \le r$。

## 开集与连续函数

连续函数能快速证明一个集合是开集或闭集。

::: proposition prop:top-preimages (开集与闭集的原像)
设$\mathbf{f} \colon \mathbb{R}^n \to \mathbb{R}^m$连续。若$U \subseteq \mathbb{R}^m$是开集，则$\mathbf{f}^{-1}(U) = \{\mathbf{x} : \mathbf{f}(\mathbf{x}) \in U\}$是开集。若$F \subseteq \mathbb{R}^m$是闭集，则$\mathbf{f}^{-1}(F)$是闭集。
:::

::: proof
设$\mathbf{a} \in \mathbf{f}^{-1}(U)$。因为$U$是开集，所以存在$\varepsilon > 0$，使得$B(\mathbf{f}(\mathbf{a}), \varepsilon) \subseteq U$。由连续性，存在$\delta > 0$，使得当$\lVert \mathbf{x} - \mathbf{a} \rVert < \delta$时，有$\mathbf{f}(\mathbf{x}) \in B(\mathbf{f}(\mathbf{a}), \varepsilon) \subseteq U$。因此$B(\mathbf{a}, \delta) \subseteq \mathbf{f}^{-1}(U)$。对于闭集，$\mathbf{f}^{-1}(F)$的补集等于$F$补集的$\mathbf{f}^{-1}$，而后者是开集。
:::

::: lean prop:top-preimages
:::

对于连续函数$g \colon \mathbb{R}^n \to \mathbb{R}$和数$c$，集合$\{g < c\}$是开集，而集合$\{g \le c\}$和$\{g = c\}$是闭集；这是因为$(-\infty, c)$是开集，并且$(-\infty, c]$和$\{c\}$在$\mathbb{R}$中是闭集。取@prop:top-unions-intersections，集合$\{(x, y) : x^2 + y^2 < 4, \ y > x^2\}$是两个这样的集合的交集，因此是开集。集合$\{g = c\}$是$g$的一个[等值集]{.idx}。当$n = 2$时，它是一条等值线，就像地图上的等高线。@fig:top-level-sets展示了$x^2 - y^2$的等值线。第 5 章将证明，$g$的梯度与它的等值集正交。

::: figure fig:top-level-sets {fig=n2-level-sets width=0.55}
等值线$x^2 - y^2 = c$，对应$c = -2, -1, 0, 1, 2$。当$c \ne 0$时，它们是双曲线；当$c = 0$时，等值集是两条直线$y = \pm x$。由@prop:top-preimages，每个等值集都是闭集。
:::

::: check chk:top-continuity
1. $f(x, y) = (x + y)/(x - y)$在哪里连续？
2. $\dfrac{x^2 - y^2}{x^2 + y^2}$在$(0, 0)$处是否有极限？比较两条坐标轴。
:::
