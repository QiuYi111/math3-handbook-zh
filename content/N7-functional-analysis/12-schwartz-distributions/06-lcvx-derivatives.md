---
title: 导数与收敛
---

分部积分把导数移到测试函数上，并带一个符号。对分布来说，这就是导数的定义。

::: definition def:lcvx-derivative (分布的导数)
设 $u \in \mathcal{D}'(\Omega)$，并设 $\alpha$ 为多重指标。分布 $u$ 的 $\alpha$ 阶**导数**定义为
$$ \langle \partial^\alpha u , \varphi \rangle = (-1)^{|\alpha|} \langle u , \partial^\alpha \varphi \rangle \qquad (\varphi \in C_c^\infty(\Omega)) . $$ {#eq:lcvx-derivative}
:::

::: lean def:lcvx-derivative
:::

若$|\langle u, \varphi \rangle| \le C p_m(\varphi)$在$\mathcal{D}_K$上成立，则$|\langle \partial^\alpha u, \varphi \rangle| \le C p_{m + |\alpha|}(\varphi)$也在那里成立。因此，每个分布都有各阶导数，且$\partial^\alpha \partial^\beta u = \partial^{\alpha + \beta} u$。若$g \in C^k(\Omega)$且$|\alpha| \le k$，则由分部积分与富比尼定理得$\partial^\alpha u_g = u_{\partial^\alpha g}$。

在$\mathbb{R}$上，$\langle \delta', \varphi \rangle = - \varphi'(0)$；一般地，$\langle \partial^\alpha \delta, \varphi \rangle = (-1)^{|\alpha|} \partial^\alpha \varphi(0)$。因此由@prop:lcvx-point-support，支撑在$0$处的分布是有限和$\sum_{|\alpha| \le m} (-1)^{|\alpha|} c_\alpha \, \partial^\alpha \delta$。

## 跳跃、角点与对数

设$H = \mathbf{1}_{(0, \infty)}$为定义在$\mathbb{R}$上的Heaviside函数。

::: proposition prop:lcvx-heaviside (直线上的三个导数)
1. $H' = \delta$.
2. $\big( \frac12 |x| \big)' = \frac12 \operatorname{sign} x$ 和 $\big( \frac12 |x| \big)'' = \delta$。
3. $(\log |x|)' = \operatorname{pv} \frac{1}{x}$.
:::

::: proof
第1部分。$\langle H', \varphi \rangle = - \int_0^\infty \varphi'(x) \, dx = \varphi(0)$。

第2部分。在每条半直线上分部积分。边界项在 $0$ 处消失，因为那里有因子 $x$：
$$ - \int_0^\infty \frac{x}{2} \varphi'(x) \, dx = \int_0^\infty \frac12 \varphi(x) \, dx , \qquad - \int_{-\infty}^0 \frac{-x}{2} \varphi'(x) \, dx = - \int_{-\infty}^0 \frac12 \varphi(x) \, dx . $$
所以 $(\frac12 |x|)' = \frac12 \operatorname{sign} x = H - \frac12$，再由第1部分得 $(\frac12 |x|)'' = H' = \delta$。

第3部分。函数 $\log |x|$ 是局部可积的，因此由控制收敛定理
$$ \langle (\log |x|)', \varphi \rangle = - \int \log |x| \, \varphi'(x) \, dx = - \lim_{\varepsilon \to 0} \int_{|x| \ge \varepsilon} \log |x| \, \varphi'(x) \, dx . $$
在$[\varepsilon, \infty)$上和$(-\infty, -\varepsilon]$上分部积分，得到
$$ - \int_{|x| \ge \varepsilon} \log |x| \, \varphi'(x) \, dx = \log \varepsilon \, \big( \varphi(\varepsilon) - \varphi(-\varepsilon) \big) + \int_{|x| \ge \varepsilon} \frac{\varphi(x)}{x} \, dx . $$
第一项不超过 $2 \varepsilon |\log \varepsilon| \sup |\varphi'|$，它趋于 $0$。第二项趋于 $\langle \operatorname{pv} \frac1x, \varphi \rangle$。
:::

::: lean prop:lcvx-heaviside
:::

第2部分又是@eq:lcvx-corner。导数把跳跃看作δ函数，把角点看作导数的跳跃（@exr:lcvx-jump）。

## 光滑函数的乘法

设$a \in C^\infty(\Omega)$和$u \in \mathcal{D}'(\Omega)$。积为
$$ \langle a u , \varphi \rangle = \langle u , a \varphi \rangle . $$
它是一个分布，因为由莱布尼茨法则，$p_m(a \varphi) \le c \, p_m(\varphi)$在$\mathcal{D}_K$上成立。对于$u = u_g$，它就是$a g$。莱布尼茨法则成立：
$$ \langle \partial_j (a u), \varphi \rangle = - \langle u, a \, \partial_j \varphi \rangle = - \langle u, \partial_j (a \varphi) - (\partial_j a) \varphi \rangle = \langle a \, \partial_j u + (\partial_j a) u , \varphi \rangle . $$
对于 δ 函数，$a \delta = a(0) \delta$。两个分布一般没有乘积：$(n \mathbf{1}_{[0, 1/n]})^2$没有极限。

## 分布的收敛

若对每个测试函数$\varphi$，都有$\langle u_j, \varphi \rangle \to \langle u, \varphi \rangle$，则称序列$u_j \in \mathcal{D}'(\Omega)$收敛于$u$。这称为**分布的收敛**。有两条性质使它用起来很方便。

1. 若$u_j \to u$，则对每个$\alpha$有$\partial^\alpha u_j \to \partial^\alpha u$，由@eq:lcvx-derivative将$\varphi$换成$\partial^\alpha \varphi$可得。
2. 若$\langle u_j, \varphi \rangle$对每个$\varphi$都收敛，则这些极限定义一个分布：在每个弗雷歇空间$\mathcal{D}_K$上，由@thm:lcvx-frechet-baire的第2部分，取$Y = \mathbb{C}$即可。

因此，收敛的分布级数可以逐项求导，不需要一致收敛的条件。

::: proposition prop:lcvx-limits (两个极限)
在$\mathbb{R}$上，如$n \to \infty$：

1. $\sin(n x) \to 0$在$\mathcal{D}'(\mathbb{R})$中；
2. $n \mathbf{1}_{[0, 1/n]} \to \delta$在$\mathcal{D}'(\mathbb{R})$中。
:::

::: proof
第1部分。分部积分给出
$$ \Big| \int \sin(n x) \, \varphi(x) \, dx \Big| = \Big| \frac1n \int \cos(n x) \, \varphi'(x) \, dx \Big| \le \frac1n \int |\varphi'| \, dx , $$
趋于 $0$。

第2部分。由于 $n \int_0^{1/n} dx = 1$，
$$ \Big| n \int_0^{1/n} \varphi(x) \, dx - \varphi(0) \Big| \le n \int_0^{1/n} |\varphi(x) - \varphi(0)| \, dx \le \sup_{0 \le x \le 1/n} |\varphi(x) - \varphi(0)| , $$
它趋于 $0$，因为 $\varphi$ 是连续的。
:::

::: lean prop:lcvx-limits
:::

@fig:lcvx-delta展示了第2部分和宽度越来越小的高斯函数（@exr:lcvx-approx-identity）。@fig:lcvx-sin展示了第1部分：$\sin(n x)$只在 $\pi$ 的整数倍处收敛，但配对趋于 $0$。

::: figure fig:lcvx-delta {fig=n7-lcvx-delta width=0.95}
左图：$n \mathbf{1}_{[0, 1/n]}$ 在 $n = 1$、$4$、$16$ 时的函数，每个图形的面积都是 $1$。右图：高斯函数 $e^{-x^2/(2 s^2)} / (s \sqrt{2 \pi})$ 在 $s = 1$、$0.3$、$0.1$ 时的图形。
:::

::: figure fig:lcvx-sin {fig=n7-lcvx-sin width=0.95}
左图：乘积 $\sin(20 x) \, \varphi(x)$，其中测试函数为 $\varphi$，虚线为包络 $\pm \varphi$。右图：当 $n = 1, \dots, 30$ 时，配对 $\int \sin(n x) \, \varphi(x) \, dx$ 的取值。
:::

## 狄拉克梳

在点 $2 \pi k$（$k \in \mathbb{Z}$）处的 δ 函数相加，构成一个分布 $\sum_k \delta_{2 \pi k}$，因为测试函数只与其中有限多个点相交。它是三角多项式的极限：
$$ \frac{1}{2 \pi} \sum_{|k| \le N} e^{i k x} \to \sum_{k \in \mathbb{Z}} \delta_{2 \pi k} \qquad \text{in } \mathcal{D}'(\mathbb{R}) \text{ as } N \to \infty . $$ {#eq:lcvx-comb}
我们不加证明地陈述这一点。与$\varphi$配对，就得到泊松求和公式$\sum_k \varphi(2 \pi k) = \frac{1}{2 \pi} \sum_k \int \varphi(x) e^{i k x} \, dx$，N8 给出了它的证明。@fig:lcvx-comb展示了部分和。它们在点 $2 \pi k$ 处变大，在点与点之间振荡。

::: figure fig:lcvx-comb {fig=n7-lcvx-comb width=0.95}
$\frac{1}{2 \pi} \sum_{|k| \le N} e^{i k x}$ 的部分和，分别取 $N = 3$ 和 $N = 10$，在 $[-8, 8]$ 上。$0$ 和 $\pm 2 \pi$ 处的峰值高度为 $(2 N + 1)/(2 \pi)$。
:::

::: check chk:lcvx-derivatives
1. 计算 $\langle \delta'', \varphi \rangle$ 和 $\langle x \delta'', \varphi \rangle$。将 $x \delta''$ 用 $\delta'$ 表示。
2. 求 $|x|$ 在 $\mathbb{R}$ 上作为分布的二阶导数。
3. $\cos(n x)$在$\mathcal{D}'(\mathbb{R})$中是否收敛？$n \cos(n x)$呢？
:::
