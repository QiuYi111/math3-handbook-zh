---
title: 连续的偏导数
---

全导数的定义要求对任意方向同时取极限，通常很难手工检验。偏导数容易计算，但由@sec:tot-not-enough可知，偏导数存在还不够。本节说明：偏导数连续就足够了。

::: definition def:class-c1-rn ($C^1$类)
一个映射$\mathbf{f} \colon U \to \mathbb{R}^m$在$U$上属于类$C^1$，或称**连续可微映射**，如果在其定义域$U$内的每一点处，所有偏导数$\partial_j f_i$均存在且在$U$上连续。我们用$C^1(U)$表示这类映射的集合。
:::

::: lean def:class-c1-rn
:::

::: theorem thm:c1-implies-differentiable (连续的偏导数给出一个导数)
设$\mathbf{f} \colon U \to \mathbb{R}^m$在$U$上属于$C^1$类。则$\mathbf{f}$在$U$的每一点$\mathbf{a}$处可微，且$D\mathbf{f}(\mathbf{a})\mathbf{h} = J_{\mathbf{f}}(\mathbf{a})\mathbf{h}$。
:::

::: lean thm:c1-implies-differentiable
:::

证明的思路是沿坐标轴从$\mathbf{a}$走到$\mathbf{a} + \mathbf{h}$，一次只走一个坐标，如@fig:tot-c1-proof-path所示。路径的每一段上只有一个坐标在变，因此可以应用N1的中值定理。偏导数的连续性则保证误差得到控制。

::: figure fig:tot-c1-proof-path {fig=n2-c1-proof-path width=0.6}
当$n = 2$时证明中的路径。它从$\mathbf{a}$平行于$x$轴走到$\mathbf{p}_1 = \mathbf{a} + h_1\mathbf{e}_1$，再平行于$y$轴走到$\mathbf{p}_2 = \mathbf{a} + \mathbf{h}$。整条路径都在球$B(\mathbf{a}, r)$内。中值定理给出第一段上的点$\mathbf{q}_1$和第二段上的点$\mathbf{q}_2$。
:::

::: proof
由@prop:tot-coordinates可知，只需考虑$m = 1$，所以设$f \colon U \to \mathbb{R}$。取$r > 0$，使$B(\mathbf{a}, r) \subseteq U$，并设$\lVert \mathbf{h} \rVert < r$。对$k = 1, \dots, n$记$\mathbf{p}_0 = \mathbf{a}$和$\mathbf{p}_k = \mathbf{a} + h_1\mathbf{e}_1 + \dots + h_k\mathbf{e}_k$，于是$\mathbf{p}_n = \mathbf{a} + \mathbf{h}$。从$\mathbf{p}_{k-1}$到$\mathbf{p}_k$的线段上的每一点，与$\mathbf{a}$之差向量的各个坐标的绝对值都不超过$\mathbf{h}$的相应坐标的绝对值。因此它到$\mathbf{a}$的距离不超过$\lVert \mathbf{h} \rVert$，这条线段在$B(\mathbf{a}, r)$内。

固定$k$，对0到$h_k$之间的$t$定义$\varphi(t) = f(\mathbf{p}_{k-1} + t\mathbf{e}_k)$。$\varphi$在$t$处的差商，就是$f$沿$\mathbf{e}_k$在点$\mathbf{p}_{k-1} + t\mathbf{e}_k$处的差商。所以$\varphi'(t) = \partial_k f(\mathbf{p}_{k-1} + t\mathbf{e}_k)$，且$\varphi$在该区间上可导，从而连续。由中值定理（@thm:mean-value），在从$\mathbf{p}_{k-1}$到$\mathbf{p}_k$的线段上存在一点$\mathbf{q}_k$，使得
$$ f(\mathbf{p}_k) - f(\mathbf{p}_{k-1}) = \varphi(h_k) - \varphi(0) = h_k \, \partial_k f(\mathbf{q}_k) . $$
当$h_k = 0$时，这成立且$\mathbf{q}_k = \mathbf{p}_{k-1}$。对$k = 1, \dots, n$把这些等式相加。左边的和项相消，得到
$$ f(\mathbf{a} + \mathbf{h}) - f(\mathbf{a}) - \sum_{k=1}^n \partial_k f(\mathbf{a}) \, h_k = \sum_{k=1}^n \big( \partial_k f(\mathbf{q}_k) - \partial_k f(\mathbf{a}) \big) h_k . $$
由柯西-施瓦茨不等式@eq:rn-cauchy-schwarz，右边的绝对值至多为$\lVert \mathbf{h} \rVert \, \rho(\mathbf{h})$，其中
$$ \rho(\mathbf{h}) = \Big( \sum_{k=1}^n \big( \partial_k f(\mathbf{q}_k) - \partial_k f(\mathbf{a}) \big)^2 \Big)^{1/2} . $$
每个$\mathbf{q}_k$都满足$\lVert \mathbf{q}_k - \mathbf{a} \rVert \le \lVert \mathbf{h} \rVert$。设$\varepsilon > 0$。每个$\partial_k f$在$\mathbf{a}$处连续，所以存在$\delta$，满足$0 < \delta \le r$，使得对所有$k$和满足$\lVert \mathbf{x} - \mathbf{a} \rVert < \delta$的所有$\mathbf{x}$，都有$|\partial_k f(\mathbf{x}) - \partial_k f(\mathbf{a})| < \varepsilon/\sqrt{n}$。当$0 < \lVert \mathbf{h} \rVert < \delta$时，就得到$\rho(\mathbf{h}) < \varepsilon$。这就对线性映射$\mathbf{h} \mapsto \sum_k \partial_k f(\mathbf{a}) h_k$证明了@eq:tot-derivative，它的矩阵是$J_f(\mathbf{a})$。
:::

证明所依赖的条件比定理所假设的更少。它只需要在点$\mathbf{a}$周围的一个球内存在偏导数，并且这些偏导数在点$\mathbf{a}$处连续。@exr:tot-weaker-c1进一步弱化了假设条件。

::: example ex:tot-c1-examples (类$C^1$的映射)
关于 $x_1, \dots, x_n$ 的多项式在 $\mathbb{R}^n$ 上属于 $C^1$ 类：它们的偏导数仍是多项式，而多项式由 @prop:top-continuity-rules 是连续的。$C^1$ 类函数的和、积与商在定义处属于 $C^1$ 类。对于 $C^1$ 类函数 $g$，函数 $e^{g}$、$\sin g$ 和 $\cos g$ 也是如此，这由 N1 中关于一元函数的法则可得。例如，@ex:tot-polar-jacobian 的极坐标映射 $\mathbf{P}$ 在 $\mathbb{R}^2$ 上属于 $C^1$ 类，因此它在每一点处可微。对于 @ex:tot-partial-examples 的 $g(x, y, z) = x e^{yz}$ 也同样成立。

@ex:tot-bad-function中的函数$f$在开集$\mathbb{R}^2 \setminus \{\mathbf{0}\}$上属于$C^1$类。它的偏导数
$$ f_x(x, y) = \frac{y(y^2 - x^2)}{(x^2 + y^2)^2} \qquad \big((x, y) \ne (0, 0)\big) $$
在原点不连续。它在直线$x = 0$上等于$1/y$，而$f_x(0, 0) = 0$。
:::

我们的概念之间的蕴含构成一条链条：
$$ \begin{aligned} C^1 \text{ on a neighbourhood of } \mathbf{a} &\;\Longrightarrow\; \text{differentiable at } \mathbf{a} \\ &\;\Longrightarrow\; \text{all directional derivatives at } \mathbf{a} \\ &\;\Longrightarrow\; \text{all partial derivatives at } \mathbf{a} . \end{aligned} $$
@sec:tot-not-enough的例子说明，最后两个箭头不会反转。

::: pitfall pit:tot-c1-not-necessary (可微映射不必属于$C^1$类。)
第一个箭头也不反过来。在$\mathbb{R}^2$中对$\mathbf{x} \ne \mathbf{0}$设$f(\mathbf{x}) = \lVert \mathbf{x} \rVert^2 \sin(1/\lVert \mathbf{x} \rVert)$，并设$f(\mathbf{0}) = 0$。于是$|f(\mathbf{h})| \le \lVert \mathbf{h} \rVert^2$，所以$f$在$\mathbf{0}$处可微，且$Df(\mathbf{0}) = 0$。但如@exr:tot-differentiable-not-c1所示，$f_x$在原点没有极限。这就是N1中二元函数的例$x^2 \sin(1/x)$。
:::

::: check chk:tot-c1
说明为什么$f(x, y) = \sin(x^2 y) + e^{x - y}$在$\mathbb{R}^2$的每一点处可微，并求出$Df(0, 0)$。
:::
