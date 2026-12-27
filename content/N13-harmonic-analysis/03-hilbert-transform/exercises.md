---
title: 练习
---

::: exercise exr:hht-two-blocks {level=1}
设 $E = [0, 1] \cup [2, 3]$。求 $H 1_E$，及其在 $x = \frac32$ 处的值。
:::

::: exercise exr:hht-scaling {level=1}
证明对 $f \in L^2(\mathbb{R})$，@eq:hht-symmetry 成立，并证明 $H$ 与平移可交换。
:::

::: exercise exr:hht-even {level=1}
设 $f \in L^2(\mathbb{R})$ 为偶函数。证明 $Hf$ 为奇函数。当 $f$ 为奇函数时，结论如何？
:::

::: exercise exr:hht-sine {level=1}
设 $u$ 是一个缓增分布，它的变换是位于点 $\xi_j \ne 0$ 的有限个点质量之和。用 $\widehat{Hu} = -i \operatorname{sgn}(\xi) \, \hat u$ 定义 $Hu$。求 $H \cos$ 和 $H \sin$。
:::

::: exercise exr:hht-transpose {level=2}
证明：对 $f \in L^p(\mathbb{R})$ 和 $g \in L^{p'}(\mathbb{R})$，当 $1 < p < \infty$ 时 $\int (Hf) \, g \, dx = - \int f \, (Hg) \, dx$ 成立。
:::

::: exercise exr:hht-mean-zero {level=2}
设 $f \in L^1(\mathbb{R})$ 和 $Hf \in L^1(\mathbb{R})$。证明 $\int f \, dx = 0$。若 $I = \int f \ne 0$，比较 $Hf$ 与 $\frac{I}{\pi x}$ 在集合 $T < |x| < 2T$ 上的情况。
:::

::: exercise exr:hht-square {level=2}
证明 @lem:hht-square。设 $m(\eta) = -i \operatorname{sgn} \eta$。首先证明 $m(\eta) m(\xi - \eta) = 1 + m(\xi) \big( m(\eta) + m(\xi - \eta) \big)$ 若 $\xi$、$\eta$ 和 $\xi - \eta$ 不是 $0$。
:::

::: exercise exr:hht-dual-norm {level=2}
设 $1 < p < \infty$。证明 $H$ 在 $L^p(\mathbb{R})$ 上的范数与在 $L^{p'}(\mathbb{R})$ 上的范数相同。
:::

::: exercise exr:hht-l1-divergence {level=2}
证明存在$f \in L^1(\mathbb{T})$，使得部分和$S_N f$在$L^1(\mathbb{T})$中不收敛。将$S_N$应用于费耶核。
:::

::: exercise exr:hht-characterization {level=3}
证明 @prop:hht-characterization。设 $g(x) = e^{-\pi x^2}$，并证明 $T$ 是用 $m = \widehat{Tg} / \hat g$ 乘以傅里叶变换。
:::

::: exercise exr:hht-growth {level=3}
设$E$具有有限测度，且设$1 < p < \infty$。证明
$$ \lVert H 1_E \rVert_p^p = \frac{4 \, \Gamma(p + 1)}{\pi^p} \, |E| \sum_{j \ge 0} \frac{1}{(2j + 1)^p} . $$
推出 $N_p \ge \frac{p}{e \pi}$。对于 $p = 2$ 和 $p = 4$，你得到什么值？
:::

::: exercise exr:hht-two-intervals {level=3}
设 $E = [0, 1] \cup [2, 3]$，且 $k = e^{\pi \alpha}$，其中 $\alpha > 0$。显式求出 $\{ H 1_E > \alpha \}$ 的四个区间。用端点处的符号数出每个方程的根，并验证 @thm:hht-stein-weiss 对 $E$ 成立。
:::

::: exercise exr:hht-cotangent {level=3}
设函数$f$在$\mathbb{T}$上二阶连续可导。证明
$$ \tilde f(x) = \lim_{\varepsilon \to 0} \int_{\varepsilon < |y| < 1/2} f(x - y) \cot(\pi y) \, dy . $$
:::

::: exercise exr:hht-rademacher {level=3}
设 $r_j(x) = \operatorname{sgn} \sin(2^j \pi x)$ 在 $(0, 1)$ 上，对 $j \ge 1$ 成立，且 $\sum |a_j|^2 < \infty$。证明 $\sum_j a_j r_j$ 几乎处处收敛。与 @thm:hht-rademacher-menshov 比较。
:::

::: exercise exr:hht-best-constants {level=4 source=pichorides1972}
证明：当 $1 < p < 2$ 时 $N_p \ge \tan \frac{\pi}{2p}$ 成立；当 $p > 2$ 时 $N_p \ge \cot \frac{\pi}{2p}$ 成立。对 $0 < a < \frac1p$，使用 $G(z) = \big( i \frac{z + 1}{z - 1} \big)^a - i^a$ 在实轴上的边界值，取主幂。
:::

::: exercise exr:hht-kolmogorov-proof {level=4}
这是用解析函数对 @eq:hht-weak 的证明。设 $f \ge 0$ 有界且具有紧支集，在 $\operatorname{Im} z > 0$ 中 $F(z) = \frac{i}{\pi} \int \frac{f(y)}{z - y} \, dy$ 成立，且 $\Phi = \frac{F}{F + \alpha}$。证明 $\operatorname{Re} \Phi \ge 0$，以及 $\operatorname{Re} \Phi \ge \frac12$，其中 $|F| \ge \alpha$。把 $\Phi$ 沿一条水平线积分，并证明 $|\{ |Hf| > \alpha \}| \le \frac2\alpha \lVert f \rVert_1$。对实数 $f$，能推出什么常数？
:::

::: exercise exr:hht-compute {level=2 compute=true}
对 $n = 16, 64, 256$，取随机数 $a_1, \dots, a_n$，满足 $|a_k| = n^{-1/2}$，并取随机辐角，令 $f = \sum_{k=1}^n a_k e_k$。在网格上计算最大函数 $\max_{j \le n} \big| \sum_{k \le j} a_k e_k \big|$ 在 $L^2(\mathbb{T})$ 中的范数。与 @lem:hht-dyadic-max 的界比较。
:::

::: exercise exr:hht-lean {level=2 lean=true}
证明在 Lean 中，对于不同的实数 $x, y, z$
$$ \frac{1}{(x - y)(y - z)} + \frac{1}{(y - z)(z - x)} + \frac{1}{(z - x)(x - y)} = 0 . $$
这个恒等式如何导出 @lem:hht-square 中的 $2 H(f \, Hf)$ 项？
:::

::: lean exr:hht-lean
:::

## 谈谈它

- 给同学讲讲：为什么一个“坏”部分的积分 $0$ 比它的有界值更有用。
- 讨论：本章有几种@thm:hht-riesz的证明方法。其中哪些可以用于$\mathbb{R}^n$？
- 项目：绘制$H 1_E$在你亲手画出的集合$E$上的等值线，并检验其测度。
