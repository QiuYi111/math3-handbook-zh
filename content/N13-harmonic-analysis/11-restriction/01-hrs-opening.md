---
title: 球面上的值
---

当$f \in L^1(\mathbb{R}^n)$时，变换$\hat f$连续，因此在单位球面$S^{n-1}$的每一点都有值。当$f \in L^2(\mathbb{R}^n)$时，它在球面上没有值。$L^2$中的每个函数都是某个$f \in L^2$的变换（@thm:plch-plancherel），而$L^2$中的函数仅在模测度$0$意义下定义。球面就是这样的集合。当$1 < p < 2$时会怎样？

由 Hausdorff–Young 不等式（@cor:hip-hausdorff-young），$\hat f \in L^{p'}(\mathbb{R}^n)$。这同样不能给出球面上的值。但对性质好的函数，若有界，就能给出值。

::: definition def:hrs-restriction (限制问题) {lean="none: Mathlib has no restriction estimates"}
设$\mu$是$\mathbb{R}^n$上的有限 Borel 测度，且$1 \le p, q \le \infty$。**傅里叶变换的限制问题**问的是：是否存在常数$C$使
$$ \lVert \hat f \rVert_{L^q(\mu)} \le C \, \lVert f \rVert_p \qquad (f \in \mathcal{S}(\mathbb{R}^n)) . $$ {#eq:hrs-restriction}
:::

假设@eq:hrs-restriction对某个$p < \infty$成立。空间$\mathcal{S}(\mathbb{R}^n)$在$L^p$中稠密，因此映射$f \mapsto \hat f$可延拓为从$L^p(\mathbb{R}^n)$到$L^q(\mu)$的有界映射（@thm:cmpl-extension）。当$f \in L^1 \cap L^p$时，该延拓给出连续函数$\hat f$的值。证明：将$f$在大球外截断，再与光滑化子卷积。这得到$\mathcal{S}(\mathbb{R}^n)$中的函数，它们在$L^1$和$L^p$中都趋于$f$（@prop:lsp-mollify）。因此，每个$f \in L^p$都关于$\mu$几乎处处有值$\hat f$。

本章中$\mu$支在光滑超曲面上。第一个例子是单位球面的曲面测度$\sigma$。

当$f$属于@fig:hrs-opening时，没有问题，因为$f$可积。限制问题要求一个只依赖于$f$在$L^p$中大小的界。当$p$大时，许多彼此远离的波包在$L^p$中的范数相对于其数量很小。如果它们的波在圆周的大部分上叠加，该界就失效。

::: example ex:hrs-two (从 2 起的指数)
对球面和$p \ge 2$，界@eq:hrs-restriction不成立。取$\chi \in C_c^\infty(\mathbb{R})$，其中$\chi(0) = 1$；对$0 < \delta < 1$，令$f_\delta$为满足$\hat f_\delta(\xi) = \chi(\frac{|\xi|^2 - 1}{\delta})$的函数。则在$S^{n-1}$上有$\hat f_\delta = 1$，且在厚度为$C\delta$的壳层外$\hat f_\delta$$0$。对偶指数满足$1 \le p' \le 2$。于是由逆变换的@cor:hip-hausdorff-young得$\lVert f_\delta \rVert_p \le \lVert \hat f_\delta \rVert_{p'} \le C \delta^{1/p'}$，当$\delta \to 0$时趋于$0$。
:::

所以需要$p < 2$。是否可能有$p > 1$？对平坦曲面不行。

::: proposition prop:hrs-hyperplane (超平面上没有限制) {lean="none: Mathlib has no restriction estimates"}
设$n \ge 2$，$S = \{\xi \in \mathbb{R}^n : \xi_n = 0\}$，并设$\mu = \psi\sigma$，其中$\psi \ge 0$是$S$上连续的紧支函数，且不恒为$0$。若@eq:hrs-restriction对某个$q \ge 1$成立，则$p = 1$。
:::

原因是有一个函数，我们把它在一个方向上拉伸。令$f_N(x) = g(x_1, \dots, x_{n-1}) \, h(\frac{x_n}{N})$满足$\int h = 1$。它在$L^p$中的范数增长得像$N^{1/p}$，但在$S$上，它的变换是$N \hat g$；请你按@exr:hrs-hyperplane的要求去验证。$f_N$的变换集中在超平面附近，而整个$S$同时都能看到这种集中。在球面上，只有一小部分表面靠近给定的超平面。所以曲率一定有帮助。

确实如此：对球面来说，存在指数$p > 1$，使得估计@eq:hrs-restriction成立。本章其余部分在$q = 2$的情形下求出这些指数，并在平面上对所有$q$求出它们。

::: check chk:hrs-opening
1. 设 $f \in L^p(\mathbb{R}^n)$与$1 < p < 2$。$\hat f$在何种意义上存在？为何这不会赋予$S^{n-1}$任何值？
2. 如果$\mu$是集中在一点上的单位质量，那么对哪些$p$，@eq:hrs-restriction成立？
3. 设$\mu$有界密度，且在$\mathbb{R}^n$内有紧支集。对哪些$1 \le p \le 2$，当$q = 2$时@eq:hrs-restriction成立？
:::
