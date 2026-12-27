---
title: 所有二阶导数都来自一个
---

## 均方恰好

对于$u \in C_c^\infty(\mathbb{R}^n)$，两次分部积分把$\int \partial_{ij} u \, \partial_{ij} u \, dx$变为$\int \partial_{ii} u \, \partial_{jj} u \, dx$。对$i$和$j$求和，如@lem:ewk-hessian那样，
$$ \int |D^2 u|^2 \, dx = \int (\Delta u)^2 \, dx . $$ {#eq:ecz-l2}
我们要求常数$C$只依赖于$n$和$p$，使得
$$ \lVert D^2 u \rVert_p \le C \, \lVert \Delta u \rVert_p \qquad \text{for all } u \in C_c^\infty(\mathbb{R}^n) . $$ {#eq:ecz-question}
缩放并不排除这种情形。对于$v(x) = u(\lambda x)$，两边都乘以因子$\lambda^{2 - n/p}$（@exr:ecz-scaling）。所以问题不在于函数的大小，而在于$u$的形状。

## 两端都不成立

@fig:ecz-opening给出了决定情形$p = \infty$的函数。由@eq:esc-product-laplacian，取 $g = \log r$，
$$ \Delta (xy \log r) = \frac{4xy}{r^2} , \qquad \partial_{12} (xy \log r) = \log r + 1 - \frac{2x^2y^2}{r^4} . $$ {#eq:ecz-log}
第一个的绝对值至多为$2$。第二个趋于$-\infty$。对于$p = 1$，基本解 $\Phi$ 对积分起同样的作用。它的拉普拉斯是点质量，这算作 $1$；它的二阶导数大小为$|x|^{-n}$，在$0$处不可积。

::: proposition prop:ecz-endpoint (端点处没有不等式)
对于$p = 1$和对于$p = \infty$，不存在常数$C$满足@eq:ecz-question。更确切地说，两个商式$\lVert \partial_{12} u \rVert_\infty / \lVert \Delta u \rVert_\infty$和$\lVert \partial_{12} u \rVert_1 / \lVert \Delta u \rVert_1$在$C_c^\infty(\mathbb{R}^n)$上都是无界的。
:::

::: proof
首先令 $n = 2$。令 $\zeta \in C_c^\infty(B_1)$，在 $B_{1/2}$ 上满足 $\zeta = 1$，且令 $\rho_\varepsilon$ 为仅依赖于 $|x|$ 的磨光函数，它在 $B_\varepsilon$ 外部为 $0$，且 $\varepsilon < \frac14$。

*$p = \infty$.* 设 $v = \zeta \, xy \log r$。它属于类 $C^1$，在 $0$ 的外部光滑，且它的二阶导数可积。如同@prop:esc-counterexample的证明，它们也是弱二阶导数。由@eq:ecz-log，$|\Delta v| \le M$ 几乎处处成立。函数 $v_\varepsilon = v * \rho_\varepsilon$ 属于 $C_c^\infty(\mathbb{R}^2)$，且 $|\Delta v_\varepsilon| = |(\Delta v) * \rho_\varepsilon| \le M$。但 $\partial_{12} v_\varepsilon(0)$ 是 $\partial_{12} v$ 在 $B_\varepsilon$ 上以权重 $\rho_\varepsilon$ 的平均值，因此至多为 $1 + \log \varepsilon$。

*$p = 1$.* 设 $\Phi_\varepsilon = \Phi * \rho_\varepsilon$。则 $-\Delta \Phi_\varepsilon = \rho_\varepsilon$；由平均值性质，$\Phi_\varepsilon = \Phi$ 在 $B_\varepsilon$ 外部成立。设 $v_\varepsilon = \zeta \Phi_\varepsilon$。它的拉普拉斯在 $B_{1/2}$ 上为 $-\rho_\varepsilon$，在 $B_{1/2}$ 外部与 $\varepsilon$ 无关。所以 $\lVert \Delta v_\varepsilon \rVert_1 \le 1 + C$。由于 $\Phi = -\frac{1}{2\pi} \log r$，我们有 $\partial_{12} \Phi = \frac{xy}{\pi r^4}$，并且
$$ \int_{B_{1/2} \setminus B_\varepsilon} |\partial_{12} \Phi| \, dx = \frac1\pi \int_0^{2\pi} |\cos\theta \sin\theta| \, d\theta \int_\varepsilon^{1/2} \frac{dr}{r} = \frac2\pi \log \frac{1}{2\varepsilon} . $$ {#eq:ecz-log-integral}
当 $\varepsilon \to 0$ 时，它趋于无穷大。

对于$n \ge 3$，固定$\eta \in C_c^\infty(\mathbb{R}^{n-2})$，$\eta \ne 0$，并把$v_\varepsilon$乘以$\eta(x_3, \dots, x_n)$。拉普拉斯会得到额外项$v_\varepsilon \, \Delta \eta$，它在该情形的范数下有界。
:::

两次失败是相同的。如果$T$是映射$\Delta u \mapsto \partial_{12} u$，那么$\int (Tf) g \, dx = \int f \, (Tg) \, dx$，而对$T$在$L^1$中的上界就是对$L^\infty$的上界。在两种情况下，对数都计数尺度：每个环$2^{-k-1} < r < 2^{-k}$贡献相同的量，且有无穷多个环。

对于$1 < p < \infty$，环无法协同作用。但没有直接的估计方法可以证明这一点：函数$|x|^{-n}$在$0$附近或无穷远处不可积，因此$\int \partial_{ij} \Phi(x - y) \, f(y) \, dy$内的绝对值会失去所有信息。必须利用$\partial_{ij} \Phi$的符号。其证明分为三个步骤。

1. *$p = 1$ 的一个弱界。* 集合 {$|D^2 u| > t$} 的测度至多为$C \lVert \Delta u \rVert_1 / t$。这是@prop:ecz-endpoint所允许的。
2. *插值。* $p = 1$ 的弱界与 $p = 2$ 的界给出其间的所有 $p$。
3. *对偶。* $p$的界给出$p'$的界。

::: check chk:ecz-opening
1. 计算 $\partial_{11} (xy \log r)$ 和 $\partial_{22} (xy \log r)$。它们有界吗？
2. 验证@eq:ecz-log中的第一个公式，并找出$|\Delta (xy \log r)| = 2$ 成立的点。
3. 对于$u \in C_c^\infty(\mathbb{R}^2)$，由@eq:ecz-l2证明$\lVert \partial_{12} u \rVert_2 \le \frac12 \lVert \Delta u \rVert_2$。
4. 第1步的弱界是否与@eq:ecz-log-integral矛盾？看看$|\partial_{12} \Phi| > t$ 的集合。
:::
