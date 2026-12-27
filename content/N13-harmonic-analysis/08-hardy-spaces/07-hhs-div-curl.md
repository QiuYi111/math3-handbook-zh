---
title: 乘积
---

若 $E \in L^p$ 和 $B \in L^{p'}$ 是 $\mathbb{R}^n$ 上的向量场，则由霍尔德不等式，$E \cdot B = \sum_i E_i B_i$ 属于 $L^1$。若 $\operatorname{div} E = 0$ 且 $B = \nabla v$，则 $E \cdot B = \operatorname{div}(vE)$。当这些场衰减时，它的积分是 $0$。

对于 $L^p$ 中的场，我们在分布意义下理解这两个条件。对于 $L^1_{\mathrm{loc}}$ 中的 $E = (E_1, \dots, E_n)$ 和 $B = (B_1, \dots, B_n)$，条件 $\operatorname{div} E = 0$ 是指对所有 $\psi \in C_c^\infty(\mathbb{R}^n)$，有 $\int E \cdot \nabla \psi \, dx = 0$。条件 $\operatorname{curl} B = 0$ 是指对所有这样的 $\psi$ 和所有 $i, j$，有 $\int (B_i \, \partial_j \psi - B_j \, \partial_i \psi) \, dx = 0$。

::: theorem thm:hhs-div-curl ($H^1$ 中的散度-旋度定理) {lean="none: new; Mathlib has no Hardy spaces of functions on the space"}
设 $n \ge 2$ 和 $1 < p < \infty$。设 $E \in L^p(\mathbb{R}^n; \mathbb{C}^n)$ 满足 $\operatorname{div} E = 0$，且 $B \in L^{p'}(\mathbb{R}^n; \mathbb{C}^n)$ 满足 $\operatorname{curl} B = 0$，这里的等式都在分布意义下成立。则 $E \cdot B \in H^1(\mathbb{R}^n)$，并且
$$ \lVert E \cdot B \rVert_{H^1} \le C \, \lVert E \rVert_p \, \lVert B \rVert_{p'} $$ {#eq:hhs-div-curl}
以$C$表示，它仅依赖于$n$和$p$。
:::

这是 **$H^1$ 中的散度-旋度定理** [@coifmanlions1993]。由 @thm:hhs-maximal 可知，我们必须对 $E \cdot B$ 带光滑权重的积分取平均，并为其给出界。我们做分部积分。接下来的不等式会给出 $|\nabla v|$ 的一个平均值，其指数比霍尔德不等式所需的更小。这样就能使用极大定理。

::: lemma lem:hhs-poincare (球上的索伯列夫-庞加莱不等式) {lean="none: Mathlib has Sobolev inequalities for functions with compact support, but no version with a mean over a ball"}
设 $1 < r < n$ 和 $\frac1q = \frac1r - \frac1n$。存在 $C$，只依赖于 $n$ 和 $r$，具有如下性质。设 $D$ 是半径为 $t$ 的球，设 $v \in C^1$ 在 $\overline D$ 的某个邻域内，并令 $v_D$ 为 $v$ 在 $D$ 上的平均值。则
$$ \Big( \frac{1}{|D|} \int_D |v - v_D|^q \, dx \Big)^{1/q} \le C \, t \, \Big( \frac{1}{|D|} \int_D |\nabla v|^r \, dx \Big)^{1/r} . $$ {#eq:hhs-poincare}
:::

::: proof
令在 $D$ 上 $F = |\nabla v|$，在其他地方 $F = 0$。令 $x, y \in D$，以及 $y = x + \rho \theta$，其中 $|\theta| = 1$。从 $x$ 到 $y$ 的线段位于 $D$ 内，所以 $|v(y) - v(x)| \le \int_0^\infty F(x + s \theta) \, ds$。我们在极坐标下对 $y \in D$ 取平均（@thm:cvar-polar），其中 $\rho < 2t$：
$$ |v(x) - v_D| \le \frac{1}{|D|} \int_0^{2t} \rho^{n-1} \, d\rho \int_{|\theta| = 1} \int_0^\infty F(x + s \theta) \, ds \, d\sigma(\theta) = \frac{2^n}{n \omega_n} \int_{\mathbb{R}^n} \frac{F(w)}{|x - w|^{n-1}} \, dw . $$
最后一个积分是 @thm:hip-hls 中的 $T_1 F(x)$，其中 $a = 1$。所以 $\lVert (v - v_D) 1_D \rVert_q \le C \lVert F \rVert_r$。两边除以 $|D|^{1/q}$，其中 $|D|^{-1/q} = |D|^{1/n} |D|^{-1/r} = \omega_n^{1/n} \, t \, |D|^{-1/r}$。
:::

::: proof (@thm:hhs-div-curl的证明)
*指数。* 选取 $s$，使得
$$ \max \Big( \frac1p, \frac1n \Big) < \frac1s < \min \Big( 1, \frac1p + \frac1n \Big) , \qquad \text{and let} \quad \frac1r = 1 + \frac1n - \frac1s . $$ {#eq:hhs-exponents}
这样的$s$存在是因为$p > 1$和$n \ge 2$。然后$1 < s < p$。由$\frac1s < 1$和$\frac1s > \frac1n$得到$1 < r < n$，而$\frac1s < \frac1p + \frac1n$给出$\frac1r > 1 - \frac1p = \frac{1}{p'}$，所以$r < p'$。此外$\frac1r - \frac1n = 1 - \frac1s = \frac{1}{s'}$。

*光滑场。* 先设 $E$ 和 $B$ 也是 $C^\infty$ 的。则 $\operatorname{curl} B = 0$ 在每一点处成立。我们对 $B$ 的实部和虚部分别使用 @thm:poincare-lemma，得到 $B = \nabla v$，其中 $v \in C^\infty(\mathbb{R}^n)$。令 $\Phi \in C_c^\infty(\mathbb{R}^n)$ 在球 $B_1(0)$ 外为 $0$，且 $\int \Phi = 1$。固定 $x$ 和 $t > 0$，令 $D$ 为球 $B_t(x)$，并令 $c = v_D$。由于 $\operatorname{div} E = 0$，有 $E \cdot B = \operatorname{div}((v - c) E)$。我们分部积分：
$$ (E \cdot B) * \Phi_t(x) = \frac1t \int_D (v(y) - c) \, E(y) \cdot (\nabla \Phi)_t(x - y) \, dy . $$
由于 $|(\nabla \Phi)_t| \le \frac{C}{|D|}$，对 $s$ 和 $s'$ 用霍尔德不等式，并用取 $q = s'$ 时的 @lem:hhs-poincare，可得
$$ |(E \cdot B) * \Phi_t(x)| \le C \Big( \frac{1}{|D|} \int_D |E|^s \Big)^{1/s} \Big( \frac{1}{|D|} \int_D |B|^r \Big)^{1/r} . $$ {#eq:hhs-local}
因此 $M_\Phi(E \cdot B) \le C \, (M|E|^s)^{1/s} (M|B|^r)^{1/r}$ 在每一点处成立。由于 $s < p$ 且 $r < p'$，$M$ 在 $L^{p/s}$ 和 $L^{p'/r}$ 上都有界（@prop:ldiff-maximal-lp）。所以由霍尔德不等式
$$ \lVert M_\Phi (E \cdot B) \rVert_1 \le C \, \big\lVert (M|E|^s)^{1/s} \big\rVert_p \, \big\lVert (M|B|^r)^{1/r} \big\rVert_{p'} \le C \, \lVert E \rVert_p \, \lVert B \rVert_{p'} . $$ {#eq:hhs-div-curl-smooth}

*所有场。* 设$\varphi$为一个光滑逼近函数，$E^k = E * \varphi_{1/k}$和$B^k = B * \varphi_{1/k}$。这些场是$C^\infty$，并且根据定义结合$\psi(y) = \varphi_{1/k}(x - y)$，它们满足$\operatorname{div} E^k = 0$和$\operatorname{curl} B^k = 0$。由@prop:lsp-mollify将$E^k \to E$代入$L^p$，并将$B^k \to B$代入$L^{p'}$。因此$E^k \cdot B^k \to E \cdot B$在$L^1$中成立，且对所有$x$和$t$有$(E^k \cdot B^k) * \Phi_t(x) \to (E \cdot B) * \Phi_t(x)$。故得$M_\Phi(E \cdot B) \le \liminf_k M_\Phi(E^k \cdot B^k)$。由Fatou引理（@thm:mct-fatou）可知，@eq:hhs-div-curl-smooth对$E$和$B$也成立，其右边对应于$E^k$和$B^k$，而这两项至多分别为$\lVert E \rVert_p$和$\lVert B \rVert_{p'}$。现在使用@thm:hhs-maximal。
:::

## 行列式

::: corollary cor:hhs-jacobian (雅可比行列式) {lean="none: new; Mathlib has no Hardy spaces of functions on the space"}
设$n \ge 2$，并设$u = (u_1, \dots, u_n)$，其中各分量均为实数，即$u_i \in W^{1,n}(\mathbb{R}^n)$。则$\det Du \in H^1(\mathbb{R}^n)$，且$\lVert \det Du \rVert_{H^1} \le C_n \prod_{i=1}^n \lVert \nabla u_i \rVert_n$。
:::

::: proof
首先让$u_i$也等于$C^\infty$。沿第一行展开得$\det Du = E \cdot \nabla u_1$，其中$E_j$是$\partial_j u_1$的余子式，且$|E| \le C \prod_{i \ge 2} |\nabla u_i|$。因此由霍尔德不等式得$E \in L^{n/(n-1)}$。我们断言$\operatorname{div} E = 0$。和$\sum_j \partial_j E_j$由以下各项组成：
$$ \operatorname{sgn}(\pi) \; \partial_{\pi(1)} \partial_{\pi(i)} u_i \prod_{m \ne 1, i} \partial_{\pi(m)} u_m , \qquad \pi \text{ a permutation}, \; i \ge 2 . $$
如果交换$\pi(1)$和$\pi(i)$的值，符号就会改变，其余部分不变。因此，各项成对抵消。由于$\operatorname{curl} \nabla u_1 = 0$，由@thm:hhs-div-curl和$p = \frac{n}{n-1}$可得该结论。

对所有$u_i \in W^{1,n}$作磨光处理。$u^k = u * \varphi_{1/k}$的行列式在$L^1$中趋于$\det Du$，并像前面一样对$M_\Phi$使用法图引理。
:::

当$n = 2$时，场$E = (\partial_2 u, -\partial_1 u)$和$B = \nabla v$的乘积为$E \cdot B = - \det D(u, v)$。

::: example ex:hhs-determinant (两种符号的乘积)
设$u = x_1 e^{-|x|^2/2}$和$v = x_2 e^{-|x|^2/2}$在平面上。则
$$ - E \cdot B = \det D(u, v) = e^{-|x|^2} \big( (1 - x_1^2)(1 - x_2^2) - x_1^2 x_2^2 \big) = (1 - |x|^2) \, e^{-|x|^2} . $$
行列式在单位圆内为正，圆外为负（@fig:hhs-div-curl）。这两部分的积分分别为$\frac{\pi}{e}$和$- \frac{\pi}{e}$。
:::

::: figure fig:hhs-div-curl {fig=n13-hhs-div-curl width=0.95}
@ex:hhs-determinant中的场。左图：场$E$的线条，它们也是$u$的等值线，以及$v$的等值线（虚线）。右图：在$12$个点处$E$（粗箭头）和$B$的方向。在单位圆盘内$E \cdot B < 0$，在圆盘外$E \cdot B > 0$。在单位圆周上，这两组线条彼此相切。
:::

若在某个球上$\det Du \ge 0$，则由@exr:hhs-positive，$\det Du \cdot \log^+ \det Du$在每个较小的同心球上可积。

::: check chk:hhs-div-curl
1. 证明中使用了$n \ge 2$的地方在哪里？
2. 设$n = 2$，$p = 2$。在@eq:hhs-exponents中，哪些$s$是允许的？求$s = \frac43$时的$r$。
3. 在$L^2(\mathbb{R}^2; \mathbb{R}^2)$中求$E$和$B$，使$\operatorname{div} E = 0$且$E \cdot B \notin H^1$成立。
:::
