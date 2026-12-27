---
title: 没有驻点
---

## 相位与振幅

::: definition def:hos-oscillatory-integral (振荡积分) {lean="none: new; Mathlib has the Fourier integral but no general phase"}
设$U \subseteq \mathbb{R}^n$为开集，设$\varphi \colon U \to \mathbb{R}$为光滑函数，且设$a \in C_c^\infty(U)$具有复数值。积分
$$ I(\lambda) = \int_U e^{i\lambda\varphi(x)} \, a(x) \, dx \qquad (\lambda > 0) $$ {#eq:hos-integral}
这是一个**振荡积分**，其*相位*为$\varphi$，*振幅*为$a$。一点$x$满足$\nabla\varphi(x) = 0$是$\varphi$的*临界点*或*驻点*。
:::

第10.8节讨论这类算子。始终 $|I(\lambda)| \le \lVert a \rVert_1$。问题是 $I(\lambda)$ 随 $\lambda \to \infty$ 如何衰减。

相位$-2\pi x \cdot \omega$搭配单位向量$\omega$得到$I(\lambda) = \hat a(\lambda\omega)$，且它比$\frac1\lambda$的每一项衰减得更快。下一个定理说明，每个没有临界点的相位也具有同样的性质。

::: theorem thm:hos-nonstationary (非稳相) {lean="none: new; Mathlib has only the lemma of Riemann and Lebesgue for linear phases"}
在@def:hos-oscillatory-integral中，令$\nabla\varphi \ne 0$在$a$的支撑集上成立。那么对每个$N \ge 0$，存在一个常数$C_N$使得
$$ |I(\lambda)| \le C_N \, \lambda^{-N} \qquad (\lambda > 0) . $$
设$K \subset U$为紧集，且设$B, c > 0$。取所有满足$\operatorname{supp} a \subseteq K$和$|\nabla\varphi| \ge c$在$\operatorname{supp} a$上的$\varphi$和$a$，使得$\varphi$的直到阶数$N + 1$的导数以及$a$的直到阶数$N$的导数在$K$上均不超过$B$。对所有这样的函数存在一个常数$C_N$。
:::

如同第10.1节所述，$e^{i\lambda\varphi}$等于$\frac1\lambda$乘以它自身的导数。因此，每次分部积分都会引入一个因子$\frac1\lambda$。这种方法称为**非稳相法**。

::: proof
在$\nabla\varphi \ne 0$所定义的开集上，有$v = \frac{\nabla\varphi}{|\nabla\varphi|^2}$。这个向量场是光滑的，且$v \cdot \nabla\varphi = 1$。因此，$v \cdot \nabla e^{i\lambda\varphi} = i\lambda \, e^{i\lambda\varphi}$成立。向量场$a v$在$\operatorname{supp} a$内有紧支集，我们通过$0$将其延拓。对每个变量进行分部积分没有边界项，因为$av$具有紧支集。它给出
$$ I(\lambda) = \frac{1}{i\lambda} \int a \, v \cdot \nabla e^{i\lambda\varphi} \, dx = \frac1\lambda \int e^{i\lambda\varphi} \, Da \, dx , \qquad Da = i \operatorname{div}(a v) . $$ {#eq:hos-parts}
函数$Da$再次属于$C_c^\infty(U)$，其支撑集在$\operatorname{supp} a$内。因此我们可以重复这一步骤。经过$N$步后得到$I(\lambda) = \lambda^{-N} \int e^{i\lambda\varphi} \, D^N a \, dx$，所以$|I(\lambda)| \le \lambda^{-N} \, \lVert D^N a \rVert_1$。

对于最后一个命题，我们考察$D^N a$。根据乘积与商的规则，它是一个乘积之和。其因子包括$a$的直到阶数$N$的导数、$\varphi$的直到阶数$N + 1$的导数，以及$|\nabla\varphi|^{-2}$的幂。项数仅依赖于$n$和$N$。在$\operatorname{supp} a$上，每个因子以$B$和$c$为界，而在支撑区域之外则有界于$D^N a = 0$。因此，$\lVert D^N a \rVert_1$至多是一个仅依赖于$n$、$N$、$|K|$、$B$和$c$的常数。
:::

## 振幅必须是平滑的

由@eq:hos-linear可知，振幅$1_{[-1, 1]}$仅给出$\frac1\lambda$，因为存在边界项。对于$a \in L^1$及线性相位，积分趋于$0$（@thm:ftr-riemann-lebesgue），无衰减率。

## 只有极值点才重要

我们常常将振幅分成靠近临界点的部分和远离临界点的部分。设$K$为紧集，设$V_1, \dots, V_m$为覆盖$K$的开集。则存在函数
$$ \eta_j \in C_c^\infty(V_j) , \qquad 0 \le \eta_j \le 1 , \qquad \eta_1 + \dots + \eta_m = 1 \ \text{ on } K . $$ {#eq:hos-partition}
为了看到这一点，取一个紧集$K'$，它包含所有距离$K$不超过$\delta$的点，并且仍被覆盖。@prop:rmk-partition-unity给出了具有这些性质的连续函数$h_j$，适用于$K'$。然后$\eta_j = h_j * \rho_\varepsilon$在光滑核$\rho$（@prop:lcvx-bump）下是光滑的。当$\varepsilon < \delta$很小时，其支撑集位于$V_j$内，且该和在$K$上等于$1$。

::: corollary cor:hos-localization (局部化) {lean="none: new; Mathlib has no asymptotics of integrals with a general phase"}
设$a, b \in C_c^\infty(U)$在每个$\varphi$的临界点附近相等。则对每个$N$，具有振幅$a$和$b$的积分@eq:hos-integral之差至多为$C_N \lambda^{-N}$。
:::

::: proof
函数$a - b$在每个临界点的邻域内是$0$的。因此其支撑集不含临界点，且@thm:hos-nonstationary对$a - b$成立。
:::

::: check chk:hos-nonstationary
1. 计算 $Da$ 对于 $n = 1$ 和 $\varphi(x) = x$，并验证 @eq:hos-parts。
2. 相位$\varphi(x) = x^3 + x$在$\mathbb{R}$上没有临界点。@thm:hos-nonstationary适用于哪些振幅？
3. 证明 $\int_{-1}^1 (1 - |x|) \, e^{i\lambda x} \, dx = 2\lambda^{-2} (1 - \cos\lambda)$。幅度成本的角是什么？
4. 设$\varphi_s(x) = sx$在$\mathbb{R}$上满足$0 < s \le 1$，并固定$a \in C_c^\infty(\mathbb{R})$与$\int a \, dx \ne 0$。为何不存在一个常数$C_1$对所有$s$成立？
:::
