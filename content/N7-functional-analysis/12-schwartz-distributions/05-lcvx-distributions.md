---
title: 分布
---

函数、测度、delta 以及$1/x$的主值，都给出检验函数上的线性映射，且在每个紧集上有界。

::: definition def:lcvx-distribution (分布)
一个在$\Omega$上的**施瓦茨分布**是$C_c^\infty(\Omega)$上的线性泛函$u$，具有如下性质：对每个紧集$K \subseteq \Omega$，存在常数$C$和整数$m \ge 0$，使得
$$ |\langle u, \varphi \rangle| \le C \, p_m(\varphi) \qquad (\varphi \in \mathcal{D}_K) . $$ {#eq:lcvx-distribution-bound}
这里$\langle u, \varphi \rangle$是$u$在$\varphi$处的值，而$p_m$是@eq:lcvx-pm的范数。在$\Omega$上的分布构成向量空间$\mathcal{D}'(\Omega)$。
:::

::: lean def:lcvx-distribution
:::

由@prop:lcvx-continuity可知，该界说明$u$在每个弗雷歇空间$\mathcal{D}_K$上连续。等价地，对$\mathcal{D}(\Omega)$中的每个序列$\varphi_j \to \varphi$，$\langle u, \varphi_j \rangle \to \langle u, \varphi \rangle$。事实上，若该界在$K$上不成立，则存在$\varphi_m \in \mathcal{D}_K$满足$|\langle u, \varphi_m \rangle| > m \, p_m(\varphi_m)$。那么$\theta_m = \varphi_m / (m \, p_m(\varphi_m))$对$k \le m$满足$p_k(\theta_m) \le 1/m$，所以$\theta_m \to 0$，而$|\langle u, \theta_m \rangle| > 1$。

## 函数与测度

设 $g \in L^1_{\mathrm{loc}}(\Omega)$，也就是 $g$ 在$\Omega$的每个紧子集上可积。那么
$$ \langle u_g, \varphi \rangle = \int_\Omega g(x) \, \varphi(x) \, dx $$
它定义了一个分布，并且在$\mathcal{D}_K$上有$|\langle u_g, \varphi \rangle| \le \big( \int_K |g| \big) \, p_0(\varphi)$。由下一个命题，$u_g$决定了$g$，因此我们用$g$表示$u_g$。设$K_j$如@thm:lcvx-mollifier-density的证明中所述。

::: proposition prop:lcvx-function-determined (一个分布决定一个函数)
设 $g \in L^1_{\mathrm{loc}}(\Omega)$，对每个 $\varphi \in C_c^\infty(\Omega)$ 都有 $\int g \varphi \, dx = 0$。那么 $g = 0$ 几乎处处成立。因此，$u_{g_1} = u_{g_2}$ 当且仅当 $g_1 = g_2$ 几乎处处成立。
:::

::: proof
固定$j$，令$G = g \, \mathbf{1}_{K_{j+1}}$，在零值之外的位置将其延拓为 $0$，并令$0 < \varepsilon \le 1/(j (j + 1))$。对于$x \in K_j$，球$B(x, \varepsilon)$位于$K_{j+1}$内，且$y \mapsto \rho_\varepsilon(x - y)$是$\Omega$上的检验函数。因此
$$ G * \rho_\varepsilon(x) = \int g(y) \, \rho_\varepsilon(x - y) \, dy = 0 . $$
由@prop:ldiff-approximate-identity，对几乎每个$x \in K_j$有$G * \rho_\varepsilon(x) \to G(x) = g(x)$。所以$g = 0$在$K_j$上几乎处处成立，并且在$K_j$的并集$\Omega$上也成立。
:::

::: lean prop:lcvx-function-determined
:::

对于$a \in \Omega$，**狄拉克δ分布**$\delta_a$是
$$ \langle \delta_a , \varphi \rangle = \varphi(a) , $$
其中$|\langle \delta_a, \varphi \rangle| \le p_0(\varphi)$。我们用$\delta$表示$\delta_0$。它是 N6 中作用于检验函数的狄拉克测度，而不是一个函数。如果$g \in L^1_{\mathrm{loc}}(\mathbb{R}^n)$对所有$\varphi$都满足$\int g \varphi \, dx = \varphi(0)$，那么@prop:lcvx-function-determined在$\mathbb{R}^n \setminus \{0\}$上会给出$g = 0$几乎处处成立，进而得到$\psi(0) = 0$，这是错误的。

在$\Omega$上的 Radon 测度$\mu$（@def:rmk-radon）给出$\langle \mu, \varphi \rangle = \int \varphi \, d\mu$，且$|\langle \mu, \varphi \rangle| \le \mu(K) \, p_0(\varphi)$。由@thm:lcvx-mollifier-density的第 3 部分，$C_c(\Omega)$上一致的两个 Radon 测度具有相同的分布，因此由@thm:rmk-riesz可知它们相等。

## 1/x 的主值

函数$1/x$在$0$附近不可积，但它的奇对称性给出一个分布。

::: proposition prop:lcvx-principal-value (1/x 的主值)
设 $\varphi \in C_c^\infty(\mathbb{R})$ 的支撑在$[-R, R]$内。极限
$$ \Big\langle \operatorname{pv} \frac{1}{x} , \varphi \Big\rangle = \lim_{\varepsilon \to 0} \int_{|x| \ge \varepsilon} \frac{\varphi(x)}{x} \, dx $$ {#eq:lcvx-pv}
存在，它等于$\int_0^\infty \frac{\varphi(x) - \varphi(-x)}{x} \, dx$，其绝对值至多为$2 R \sup |\varphi'|$。因此@eq:lcvx-pv在$\mathbb{R}$上定义了一个分布。
:::

::: proof
在$(-\infty, -\varepsilon]$上作变量代换$x \mapsto -x$得到
$$ \int_{|x| \ge \varepsilon} \frac{\varphi(x)}{x} \, dx = \int_\varepsilon^R \frac{\varphi(x) - \varphi(-x)}{x} \, dx . $$
由中值定理，$|\varphi(x) - \varphi(-x)| \le 2 x \sup |\varphi'|$。因此被积函数以$2 \sup |\varphi'|$为界，极限存在且满足所述上界；该上界即@eq:lcvx-distribution-bound，其中$C = 2 R$，$m = 1$。
:::

::: lean prop:lcvx-principal-value
:::

这个分布称为 **1/x 的主值**。@fig:lcvx-principal-value展示了其思想：在间隙附近，两侧的大数值几乎相互抵消。

::: figure fig:lcvx-principal-value {fig=n7-lcvx-principal-value width=0.95}
左图：去掉区间$(-\varepsilon, \varepsilon)$后$1/x$的图像，其中$\varepsilon = 0.2$。右图：检验函数$\varphi$与另一个函数的乘积$\varphi(x)/x$，其中$\varphi(0) \ne 0$。缺口两侧的阴影区域符号相反。
:::

## 分布的阶

在@eq:lcvx-distribution-bound中，整数$m$可能依赖于$K$。如果该界在每个$K$上以这个$m$成立（其中$C$依赖于$K$），则称该分布的阶至多为$m$。**分布的阶**是这样的$m$中的最小者，若不存在则记为$\infty$。$1/x$的主值的阶至多为$1$。

对于紧集$K \subseteq \Omega$和$s > 0$，若$K_{2 s} \subseteq \Omega$，则由@thm:lcvx-mollifier-density第一部分可知，函数$\chi = \mathbf{1}_{K_s} * \rho_s$是检验函数，满足$0 \le \chi \le 1$、在$K$上$\chi = 1$，且支撑在$K_{2 s}$内。我们称它为截断函数。

::: proposition prop:lcvx-order (零阶分布与无穷阶分布)
1. 函数 $L^1_{\mathrm{loc}}(\Omega)$、Radon 测度或 delta$\delta_a$ 所给出的分布，其阶为$0$。
2. 在$\mathbb{R}$上的分布$\langle u, \varphi \rangle = \sum_{k \ge 1} \varphi^{(k)}(k)$具有无穷阶。
:::

::: proof
第一部分是上面的界。在第二部分中，若$K \subseteq [-N, N]$，则$|\langle u, \varphi \rangle| \le N \, p_N(\varphi)$在$\mathcal{D}_K$上成立。假设$u$的阶至多为$m$，常数$C$在$[k - 1, k + 1]$上对$k = m + 1$成立。令$\theta(x) = \chi(x) \, x^k / k!$，其中截断函数$\chi$在$0$附近满足$\chi = 1$，且支撑在$(-1, 1)$内。对于$0 < r \le 1$，检验函数$\varphi_r(x) = r^k \theta((x - k)/r)$的支撑在$(k - 1, k + 1)$内，因此$\langle u, \varphi_r \rangle = \theta^{(k)}(0) = 1$。它的$j \le m$阶导数为$r^{k - j} \theta^{(j)}((x - k)/r)$，因此$p_m(\varphi_r) \le r \, p_m(\theta)$。于是对所有$r$有$1 \le C r \, p_m(\theta)$，这不可能。
:::

::: lean prop:lcvx-order
:::

## 分布的支撑集

若对每个支撑在$V$内的$\varphi$都有$\langle u, \varphi \rangle = 0$，则称分布$u$在开集$V \subseteq \Omega$上为零。**分布$u$的支撑**，记为$\operatorname{supp} u$，是$\Omega$中所有不具有使其$u$为零的开邻域的点构成的闭集。

::: lemma lem:lcvx-local (为零性是局部的)
若$u \in \mathcal{D}'(\Omega)$在一族开集中的每个集合上都为零，则它在其并集上也为零。特别地，$u$在$\Omega \setminus \operatorname{supp} u$上为零。
:::

::: proof
设$\varphi$的支撑$K$在上述并集中。每个$x \in K$都有一个球$B(x, 2 r)$包含在该族的某个集合内，且有限多个球$B(x_l, r_l)$覆盖$K$。检验函数$\eta_l(y) = \psi((y - x_l)/r_l)$的支撑位于该族的集合内，且$\eta = \sum_l \eta_l$在球的并集$U$上为正。令$\varphi_l = \varphi \, \eta_l / \eta$在$U$上取该值，$\varphi_l = 0$在$\Omega \setminus K$上取该值。这些公式在$U \setminus K$上一致，所以$\varphi_l$是光滑的。于是$\varphi = \sum_l \varphi_l$，且$\langle u, \varphi_l \rangle = 0$。
:::

::: lean lem:lcvx-local
:::

对于连续的 $g$，@prop:lcvx-function-determined 表明：$u_g$ 在 $V$ 上消失，当且仅当 $g = 0$ 在 $V$ 上成立。所以 $\operatorname{supp} u_g = \operatorname{supp} g$。

::: proposition prop:lcvx-point-support (支撑集中在一个点的分布) {lean="none: the proof needs the Taylor formula in several variables with bounds for all the derivatives of the remainder, which Mathlib does not have"}
设 $u \in \mathcal{D}'(\mathbb{R}^n)$，且 $\operatorname{supp} u \subseteq \{0\}$。则存在一个 $m$ 及常数 $c_\alpha$，使得
$$ \langle u, \varphi \rangle = \sum_{|\alpha| \le m} c_\alpha \, \partial^\alpha \varphi(0) \qquad (\varphi \in C_c^\infty(\mathbb{R}^n)) . $$
:::

::: proof
设$C$和$m$为@eq:lcvx-distribution-bound中关于$K = \overline{B}(0, 1)$的常数。取截断函数$\chi$，它在$B(0, \frac12)$上满足$\chi = 1$，支撑在$K$内，且 $\chi_r(x) = \chi(x/r)$，其中 $0 < r \le 1$。

首先，对所有的 $|\alpha| \le m$，令 $\partial^\alpha \varphi(0) = 0$。由@lem:lcvx-local，得$\langle u, (1 - \chi_r) \varphi \rangle = 0$。因此有$|\langle u, \varphi \rangle| = |\langle u, \chi_r \varphi \rangle| \le C \, p_m(\chi_r \varphi)$。对于$|\beta| \le m$，莱布尼茨法则将$\partial^\beta (\chi_r \varphi)$写为若干项$\partial^{\beta - \gamma} \chi_r \, \partial^\gamma \varphi$的和；当 $|x| > r$ 时，这些项为零。这里 $|\partial^{\beta - \gamma} \chi_r| \le r^{-|\beta - \gamma|} p_m(\chi)$。$\partial^\gamma \varphi$ 的阶数不超过 $m - |\gamma|$ 的导数在 $0$ 处为零。对实部和虚部应用阶数为 $m - |\gamma|$ 的泰勒公式（@thm:taylor-higher-order-rn）；当 $|\gamma| = m$ 时，也可用微分中值定理。由此得到：当 $|x| \le 1$ 时，$|\partial^\gamma \varphi(x)| \le A |x|^{m + 1 - |\gamma|}$，其中 $A$ 依赖于 $n$、$m$ 和 $p_{m+1}(\varphi)$。所以每一项都不超过一个常数乘以 $r^{m + 1 - |\beta|} \le r$。因此，当 $r \to 0$ 时，$p_m(\chi_r \varphi) \to 0$，并且 $\langle u, \varphi \rangle = 0$。

对于一般的$\varphi$，对$\varphi - \chi \sum_{|\alpha| \le m} \partial^\alpha \varphi(0) \, x^\alpha / \alpha!$应用上述结果。于是 $\langle u, \varphi \rangle = \sum_{|\alpha| \le m} c_\alpha \, \partial^\alpha \varphi(0)$，其中 $c_\alpha = \langle u, \chi x^\alpha \rangle / \alpha!$。
:::

## 在计算机上做配对

在计算机上，我们用数值积分来做配对。对于主值，我们使用@prop:lcvx-principal-value的对称形式；这个形式没有奇点。

::: algorithm alg:lcvx-pairing (将一个分布与一个测试函数配对)
1. 给定测试函数$\varphi$，其支撑在$[-R, R]$内；给定子区间数$N$和一个分布：密度$g$、点质量$c \, \delta_a$，或$\operatorname{pv} \frac{1}{x}$
2. 对于质点，返回 $c \, \varphi(a)$
3. 对于一个密度，设$h = 2 R / N$和$x_i = -R + (i + \frac12) h$，并返回$h \sum_{i < N} g(x_i) \varphi(x_i)$
4. 对于主值，令$h = R/N$和$x_i = (i + \frac12) h$，并返回$h \sum_{i < N} (\varphi(x_i) - \varphi(-x_i)) / x_i$
:::

```go file=examples/N7/distrib/distrib.go region=pairing
switch d.Kind {
case Point:
    return d.C * phi(d.A)
case Density:
    h := 2 * r / float64(n)
    s := 0.0
    for i := range n {
        x := -r + (float64(i)+0.5)*h
        s += d.G(x) * phi(x)
    }
    return h * s
default:
    h := r / float64(n)
    s := 0.0
    for i := range n {
        x := (float64(i) + 0.5) * h
        s += (phi(x) - phi(-x)) / x
    }
    return h * s
}
```

在第4步中，中点都是正数，因此不会在 $x = 0$ 处取商。

::: check chk:lcvx-distributions
1. $\varphi \mapsto \varphi'(0)^2$是一个分布吗？$\varphi \mapsto \int_0^1 \varphi'(x) \, dx$呢？
2. 求分布 $\varphi \mapsto \int_0^1 \varphi(x) \, dx + \varphi(3)$的支撑集。
3. 计算$\langle \operatorname{pv} \frac1x, \varphi \rangle$，其中测试函数$\varphi$为偶函数。
:::
