---
title: 卡拉马塔与韦伊
---

热迹是$dN$的拉普拉斯变换。一个塔伯定理利用$dN \ge 0$从变换回推到$N$。

::: theorem thm:trid-karamata (Karamata的塔伯尔定理)
设$N : [0, \infty) \to [0, \infty)$关于$N(0) = 0$非减，设$\alpha > 0$和$C \ge 0$，且假设$Z(t) = \int_0^\infty e^{-t\lambda} \, dN(\lambda)$在$t > 0$上关于$t^\alpha Z(t) \to C$为$t \to 0$。则$N(\lambda) / \lambda^\alpha \to C / \Gamma(\alpha + 1)$当$\lambda \to \infty$时成立。
:::

::: proof
对于 $t > 0$，设 $\nu_t$ 为 $[0, \infty)$ 上的正测度，满足 $\int \varphi \, d\nu_t = t^\alpha \int \varphi(t\lambda) \, dN(\lambda)$，且设 $d\nu = \frac{C}{\Gamma(\alpha)} x^{\alpha - 1} dx$。对于 $s > 0$，有 $\int e^{-sx} \, d\nu_t = s^{-\alpha} (st)^\alpha Z(st) \to C s^{-\alpha} = \int e^{-sx} \, d\nu$。由线性性，$\int P(e^{-x}) e^{-x} \, d\nu_t \to \int P(e^{-x}) e^{-x} \, d\nu$ 对每个多项式 $P$ 成立。设 $g(y) = 1/y$ 对应 $e^{-1} \le y \le 1$，$g(y) = 0$ 对应 $0 \le y < e^{-1}$，因此 $g(e^{-x}) e^{-x} = \mathbf{1}_{[0, 1]}(x)$，且 $t^\alpha N(1/t)$ 在 $\nu_t([0, 1])$ 上直到 $N$ 在 $1/t$ 处的跳跃为止；证明对 $[0, 1)$ 的情形同样成立。

设 $\varepsilon > 0$。在 $[0, 1]$ 上存在连续的 $h_1 \le g \le h_2$，它们仅在 $e^{-1}$ 附近与 $g$ 不同，其值域在 $[0, e]$ 内，且满足 $\int (h_2 - h_1)(e^{-x}) e^{-x} \, d\nu = \frac{C}{\Gamma(\alpha)} \int_0^1 (h_2 - h_1)(y) (\log \tfrac1y)^{\alpha - 1} \, dy < \varepsilon$。由 @thm:sw-weierstrass 知，在 $[0, 1]$ 上存在多项式 $P_1, P_2$，满足 $h_1 - 2\varepsilon \le P_1 \le h_1$ 和 $h_2 \le P_2 \le h_2 + 2\varepsilon$。由于 $\nu_t \ge 0$，$\nu_t([0, 1])$ 介于 $\int P_1(e^{-x}) e^{-x} \, d\nu_t$ 与 $\int P_2(e^{-x}) e^{-x} \, d\nu_t$ 之间。设 $t \to 0$。在 $c = \int e^{-x} \, d\nu = C$ 条件下，两边的极限与 $\nu([0, 1]) = \frac{C}{\alpha \Gamma(\alpha)} = \frac{C}{\Gamma(\alpha + 1)}$ 的差值不超过 $\varepsilon + 2c\varepsilon$。由于 $\varepsilon$ 是任意的，故有 $t^\alpha N(1/t) \to C / \Gamma(\alpha + 1)$。
:::

这是**卡拉马塔的塔伯定理**，卡拉马塔于1931年发现的简明证明[@karamata1931]。该定理不给出具体速率，且要求$N$为非减函数（@exr:trid-karamata-monotone）。

::: theorem thm:trid-weyl-law (韦伊定律)
对于每一个开集$U \subset \mathbb{R}^n$且包含$|U| < \infty$，
$$ N(\lambda, -\Delta_U) \sim \frac{\omega_n |U|}{(2\pi)^n} \, \lambda^{n/2} \qquad (\lambda \to \infty) . $$ {#eq:trid-weyl}
:::

::: proof
设 $Z_U(t) = \operatorname{tr} e^{t\Delta_U}$。由 @prop:trid-heat-upper知，$(4\pi t)^{n/2} Z_U(t) \le |U|$。设 $\varepsilon > 0$。$U$是可数个闭网格立方体的并集，这些立方体的内部互不相交，其中有限多个的内部构成一个开 $W \subset U$，且具有 $|W| > |U| - \varepsilon$。由 @cor:mmax-monotone的第2部分知，$\lambda_k(-\Delta_U) \le \lambda_k(-\Delta_W)$对每一个 $k$成立，因此 $Z_U(t) \ge Z_W(t)$。边长为 $s$的立方体有 $|\{d < \rho\}| = s^n - (s - 2\rho)^n \le 2n s^{n - 1} \rho$，所以 $W$满足 @thm:trid-heat-trace的条件，且 $\liminf_{t \to 0} (4\pi t)^{n/2} Z_U(t) \ge |W| > |U| - \varepsilon$。故 $t^{n/2} Z_U(t) \to (4\pi)^{-n/2} |U|$。@thm:trid-karamata与 $\alpha = n/2$相乘得 $N(\lambda) \sim |U| \lambda^{n/2} / ((4\pi)^{n/2} \Gamma(n/2 + 1))$，而 $\omega_n = \pi^{n/2} / \Gamma(n/2 + 1)$将此转化为 @eq:trid-weyl。
:::

对于单位圆盘，@eq:trid-weyl写作$N(\lambda) \sim \lambda/4$（@fig:trid-karamata）。

::: figure fig:trid-karamata {fig=n12-trid-karamata width=0.95}
单位圆盘。（a）$N(\lambda)$与$\lambda/4$（虚线）及$\lambda/4 - \sqrt\lambda/2$（点线）。（b）$4\pi t \operatorname{tr} e^{t\Delta_U}$与$t$对比，极限值为$\pi$（点线）及边界修正$\pi - \pi\sqrt{\pi t}$（虚线）。
:::

::: example ex:trid-disks (无穷多个圆盘)
设$U$为半径为$1/k$、中心分别为$(2k, 0)$、$k \ge 1$的不相交圆盘$D_k$的并集。它无界，其边界长度无限，且$|U| = \sum_k \pi / k^2 = \pi^3/6$。因此@eq:trid-weyl得出$N(\lambda) \sim \pi^2 \lambda / 24$。为直接验证这一点，注意到$D_k$的特征值是$D_1$乘以$k^2$，所以$N_U(\lambda) = \sum_k N_{D_1}(\lambda / k^2)$。由@prop:trid-heat-upper与$t = 1/\mu$，得$N_{D_1}(\mu) \le e^{t\mu} Z_{D_1}(t) \le e\mu/4$，因此$\sum_k N_{D_1}(\lambda/k^2)/\lambda$的各项至多为$e/(4k^2)$。由于$N_{D_1}(\mu)/\mu \to 1/4$，应用控制收敛定理得$N_U(\lambda)/\lambda \to \sum_k 1/(4k^2) = \pi^2/24$。
:::

对于一个边界的光滑且有界区域，其中周期性弹道路径构成一个测度为零的集合，
$$ N(\lambda) = \frac{\omega_n |U|}{(2\pi)^n} \lambda^{n/2} - \frac{\omega_{n-1} |\partial U|}{4 (2\pi)^{n-1}} \lambda^{(n-1)/2} + o(\lambda^{(n-1)/2}) , $$
伊夫里的一个定理@ivrii1980。对于圆盘，第二项是$-\sqrt\lambda/2$，如@fig:trid-karamata所示。

::: check chk:trid-weyl
1. @eq:trid-weyl对$\lambda_k$作为$k \to \infty$说了什么？
2. 在@thm:trid-karamata的证明中，$\nu_t \ge 0$在哪里被使用了？
:::
