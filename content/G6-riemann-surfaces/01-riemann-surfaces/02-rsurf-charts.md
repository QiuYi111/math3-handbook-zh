---
title: 图表与复结构
---

黎曼面是这样的空间：在每一点附近它都像$\mathbb{C}$的一个开集，使得“全纯”一词在它上面有意义。G4 用坐标卡构建了光滑流形，其转移映射是光滑的。这里转移映射是全纯的，同样的论证也适用。

## 坐标卡与图册

::: definition def:rsurf-complex-chart (复坐标卡)
设$X$为一个拓扑空间。$X$上的**复坐标卡**是定义在开集$U \subseteq X$上的一个同胚映射$\varphi \colon U \to V$，将其映射到开集$V \subseteq \mathbb{C}$上。两个复坐标卡$\varphi_1 \colon U_1 \to V_1$和$\varphi_2 \colon U_2 \to V_2$若满足$U_1 \cap U_2$为空，或过渡映射
$$ \varphi_{2} \circ \varphi_1^{-1} \colon \varphi_1(U_1 \cap U_2) \to \varphi_2(U_1 \cap U_2) $$ {#eq:rsurf-transition}
是全纯的。
:::

::: lean def:rsurf-complex-chart
:::

过渡映射是$\mathbb{C}$中两个开集之间的双射。如果它是全纯的，则它是单叶的，因此其反函数$\varphi_1 \circ \varphi_2^{-1}$由@thm:argp-inverse可知也是全纯的。所以相容性是对称的，相容坐标图的过渡映射是双全纯且导数非零的。@fig:rsurf-charts展示了两个相容的坐标图。

::: figure fig:rsurf-charts {fig=g6-rsurf-charts width=0.85}
曲面$X$上的两个坐标卡$\varphi_1$和$\varphi_2$，其定义域$U_1$和$U_2$相交。交叠部分对应于两个$\mathbb{C}$中的阴影区域$\varphi_1(U_1 \cap U_2)$和$\varphi_2(U_1 \cap U_2)$，转移映射$\varphi_2 \circ \varphi_1^{-1}$把它们联系起来。
:::

::: definition def:rsurf-holomorphic-atlas (全纯图册与复结构)
$X$上的**全纯图册**是一族$X$上的复坐标卡，它们的定义域覆盖$X$，并且两两相容。如果一个全纯图册不被包含在更大的全纯图册中，它就是极大的。$X$上的**复结构**是一个极大的全纯图册。
:::

::: lean def:rsurf-holomorphic-atlas
:::

每个全纯图册$\mathcal{A}$都恰好包含在一个极大图册中。这个极大图册由所有与$\mathcal{A}$中每个坐标卡都相容的复坐标卡组成。两个图册给出相同的复结构，当且仅当它们的并集是全纯图册。这些就是@thm:smf-maximal-atlas的陈述，其证明只需把“光滑”换成“全纯”即可照搬。唯一需要检查的是新的坐标卡彼此相容。设$\psi_1$和$\psi_2$都与$\mathcal{A}$中所有坐标卡相容，且$x$位于两者的定义域中。取$\mathcal{A}$在$x$处的一个坐标卡$\varphi$。在$\psi_1(x)$附近，有$\psi_2 \circ \psi_1^{-1} = (\psi_2 \circ \varphi^{-1}) \circ (\varphi \circ \psi_1^{-1})$，它是全纯映射的复合。全纯性是局部性质，因此$\psi_2 \circ \psi_1^{-1}$是全纯的。

所以，实际中复结构由一个图册给出，通常只有两三个坐标卡，我们就用这个图册来命名它。结构中的坐标卡就是一个局部坐标。满足$\varphi(p) = 0$的坐标卡$\varphi$以$p$为中心，我们常把$\varphi$及其值记为$z$。

## 黎曼面

::: definition def:rsurf-riemann-surface (黎曼面)
一个**黎曼面**是具有可数基的连通豪斯多夫空间$X$，并配备在$X$上的复结构。
:::

::: lean def:rsurf-riemann-surface
:::

平面$\mathbb{C}$配备坐标卡$\{ \mathrm{id} \}$是一个黎曼面。每个$\mathbb{C}$的连通开集，以包含映射作为唯一一张图，也是一个黎曼面。集合$\mathbb{C}$上的坐标卡$\{ \bar{z} \}$给出另一种复结构，因为$\bar{z}$不是$z$的全纯函数。但共轭$z \mapsto \bar z$将一种结构映射到另一种，因此这两个面在点的重命名下是相同的。第1.5节对此作了精确说明。

豪斯多夫性并非自动成立。取两个$\mathbb{C}$的副本，并沿$\mathbb{C} \setminus \{ 0 \}$上的恒等映射把它们粘合起来。商空间有两个原点，它们没有互不相交的邻域，而两个$\mathbb{C}$构成一个全纯图册。连通性是一个约定问题。具有复结构的空间是若干开连通分量的并集，如果它是豪斯多夫的且具有可数基，那么每个分量都是黎曼面。

::: proposition prop:rsurf-orientable (黎曼面是可定向的表面) {lean="none: Mathlib has orientations of vector spaces only, not of manifolds"}
设$X$为黎曼曲面。把每个复坐标图看作到$\mathbb{R}^2$的映射。于是$X$的这些坐标图构成一个光滑坐标图册，所以$X$是光滑$2$维流形。每个过渡映射的雅可比行列式都为正，因此这个坐标图册是定向图册，$X$是可定向的。
:::

::: proof
由定义，$X$是拓扑$2$-流形。全纯函数看作$\mathbb{R}^2$的开集之间的映射时是光滑的，所以这些坐标图光滑相容，构成光滑图册（@def:smf-atlas）。设$f = u + i v$为过渡映射。由柯西-黎曼方程$u_x = v_y$和$u_y = -v_x$，其雅可比行列式为
$$ \det \begin{pmatrix} u_x & u_y \\ v_x & v_y \end{pmatrix} = u_x v_y - u_y v_x = u_x^2 + v_x^2 = |f'|^2 . $$ {#eq:rsurf-jacobian}
过渡映射满足$f' \neq 0$，因此它是正的。所以这个图册是定向的（@def:stk-oriented-atlas），并且在@def:stk-orientation的意义下定义了定向。
:::

我们总是赋予黎曼曲面@prop:rsurf-orientable的定向，在这个定向下每个复坐标图都是正向的。不可定向的光滑曲面，例如莫比乌斯带或$\mathbb{R}P^2$，没有复结构。

## 可数基

@def:rsurf-riemann-surface中的可数基是第二部分中单位分解所需要的。对黎曼曲面来说，这不是额外条件。拉多于1925年证明，每个带有复结构的连通豪斯多夫空间都有可数基[@rado1925]。这里不给出证明，@exr:rsurf-rado概述了证明思路。复结构是关键。普吕费尔曲面是一个没有可数基的连通豪斯多夫光滑曲面，所以由拉多定理，它没有复结构。

::: check chk:rsurf-charts
1. 证明$\mathbb{C}$上的坐标图$z$和$2z + 1$相容，而$z$和$z|z|$不相容。
2. 设$f = u + iv$，其中$f(z) = z^2$。计算$(u, v)$在$z = 1 + i$处的雅可比行列式，并与$|f'(z)|^2$比较。
3. 为什么一个与$\mathcal{A}$中每个坐标图都相容的坐标图，也与$\mathcal{A}$的极大图册中每个坐标图相容？
:::
