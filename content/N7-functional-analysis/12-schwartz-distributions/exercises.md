---
title: 练习
---

::: exercise exr:lcvx-seminorm-examples {level=1}
下列哪些是$C^1[0, 1]$上的半范数？哪些半范数是范数？

1. $|f(0)| + |f'(0)|$.
2. $\sup |f'|$.
3. $|f(0)|^2$.
4. $\big| \int_0^1 f(x) \, dx \big|$.
:::

::: exercise exr:lcvx-jump {level=1}
设$a_1 < \dots < a_k$，其中$a_0 = -\infty$和$a_{k+1} = \infty$。设$g$是$\mathbb{R}$上的函数，它在每个开区间$(a_i, a_{i+1})$上的限制都可延拓为$C^1$函数，定义在其闭包上（两端的闭包是闭半直线）。设$\{ g' \}$是逐点导数，对$x \ne a_i$有定义。证明
$$ g' = \{ g' \} + \sum_{i = 1}^k \big( g(a_i +) - g(a_i -) \big) \, \delta_{a_i} . $$
求$g(x) = (x + 1) \, \mathbf{1}_{[0, 1]}(x)$的导数。
:::

::: exercise exr:lcvx-max {level=1}
求$\max(x, 0)$在$\mathbb{R}$上作为分布的一阶、二阶和三阶导数。
:::

::: exercise exr:lcvx-delta-support {level=1}
1. 求$\delta_a$、$\delta'$和$H$的支集。
2. 证明$x \delta' = - \delta$。因此，一个在$u$的支集上为零的光滑函数，不一定使$a u = 0$成立。
:::

::: exercise exr:lcvx-pv-derivative {level=2}
证明对每个测试函数$\varphi$在$\mathbb{R}$上，
$$ \Big\langle \Big( \operatorname{pv} \frac1x \Big)' , \varphi \Big\rangle = - \lim_{\varepsilon \to 0} \Big( \int_{|x| \ge \varepsilon} \frac{\varphi(x)}{x^2} \, dx - \frac{2 \varphi(0)}{\varepsilon} \Big) = - \int_0^\infty \frac{\varphi(x) + \varphi(-x) - 2 \varphi(0)}{x^2} \, dx . $$
:::

::: exercise exr:lcvx-x-pv {level=2}
证明$x \operatorname{pv} \frac1x = 1$。证明对每个常数$c$，$u = \operatorname{pv} \frac1x + c \, \delta$也满足$x u = 1$。
:::

::: exercise exr:lcvx-delta-prime-order {level=2}
证明$\delta'$的阶恰好是$1$。
:::

::: exercise exr:lcvx-approx-identity {level=2}
1. 设 $g \in L^1(\mathbb{R})$满足$\int g = 1$，且$g_\varepsilon(x) = g(x/\varepsilon)/\varepsilon$。证明当$\varepsilon \to 0$时$g_\varepsilon \to \delta$。推导@fig:lcvx-delta的高斯函数的极限。
2. 证明$n^2 \big( \mathbf{1}_{[-1/n, 0]} - \mathbf{1}_{[0, 1/n]} \big) \to \delta'$。
:::

::: exercise exr:lcvx-smooth-no-norm {level=2}
证明不存在一个范数能赋予$C^\infty[0, 1]$以第12.1节中范数$q_k$所定义的拓扑。
:::

::: exercise exr:lcvx-constant {level=2}
设 $u \in \mathcal{D}'(\mathbb{R})$ 与 $u' = 0$。证明 $u$ 是一个常值函数。提示：固定一个满足 $\int \theta = 1$ 的测试函数 $\theta$，并证明积分等于 $0$ 的测试函数是某个测试函数的导数。
:::

::: exercise exr:lcvx-smooth-complete {level=3}
证明 $C^\infty[0, 1]$ 以范数 $q_k$ 为完备，因此是一个弗雷歇空间。
:::

::: exercise exr:lcvx-density-c1 {level=3}
设 $C^1_0(\mathbb{R})$ 是所有满足 $g(x) \to 0$ 和 $g'(x) \to 0$ 且以 $|x| \to \infty$ 为条件的 $C^1$ 函数 $g$ 构成的空间，其范数为 $\sup |g| + \sup |g'|$。证明 $C_c^\infty(\mathbb{R})$ 在 $C^1_0(\mathbb{R})$ 中是稠密的。
:::

::: exercise exr:lcvx-heat {level=3}
在$\mathbb{R}^2$上取点$(t, x)$，令$E(t, x) = H(t) \, (4 \pi t)^{-1/2} e^{-x^2/(4 t)}$。证明$E$局部可积，且$(\partial_t - \partial_x^2) E = \delta$。
:::

::: exercise exr:lcvx-x-power {level=3}
设 $k \ge 1$。证明 $u \in \mathcal{D}'(\mathbb{R})$ 满足 $x^k u = 0$ 当且仅当存在某些常数 $c_j$ 使 $u = \sum_{j < k} c_j \, \delta^{(j)}$ 成立。
:::

::: exercise exr:lcvx-schwartz1950 {level=4 source=schwartz1950}
设 $u \in \mathcal{D}'(\mathbb{R})$，设 $I$为有界开区间。证明存在定义在 $\mathbb{R}$上的连续函数 $G$以及整数 $N$，使得 $u = G^{(N)}$在 $I$上成立，即对每个 $\varphi$，其支撑集包含于 $I$时，有 $\langle u, \varphi \rangle = (-1)^N \int G \varphi^{(N)} \, dx$。提示：将 $p_m(\varphi)$有界地控制在 $\int |\varphi^{(m+1)}|$之内，并使用Hahn-Banach定理及 $L^1$的对偶空间。
:::

::: exercise exr:lcvx-malgrange1956 {level=4 source=malgrange1956}
设 $P(z) = z^k + a_{k-1} z^{k-1} + \dots + a_0$，其中系数 $a_j$ 为复数，且设 $D = d/dx$。

1. 对于$\lambda \in \mathbb{C}$，证明$(D - \lambda)(H e^{\lambda x}) = \delta$。
2. 设$y$是满足$P(D) y = 0$的解，且满足$y(0) = \dots = y^{(k-2)}(0) = 0$和$y^{(k-1)}(0) = 1$。证明$P(D)(H y) = \delta$。
3. 若$P$有互异的根$\lambda_1, \dots, \lambda_k$，则$y = \sum_j e^{\lambda_j x} / P'(\lambda_j)$。
4. 求$D^2 + 1$的一个基本解。
:::

::: exercise exr:lcvx-rates {level=2 compute=true}
设$\psi$是$\mathbb{R}$上的隆起函数，$a_n = n \int_0^{1/n} \psi(x) \, dx$，且$b_n = \int x \psi(x) \sin(n x) \, dx$。

1. 计算 $a_n - 1/e$ 对 $n = 10$、$100$ 和 $1000$ 的值。证明 $n^2 (a_n - 1/e)$ 接近一个常数，利用泰勒公式求出该常数，并求出 $\log |a_n - 1/e|$ 对 $\log n$ 的斜率。
2. 为什么在$b_n$中使用$x \psi(x)$而不是$\psi$？计算$b_n$在$n = 20, 40, \dots, 640$处的值，以及数值$k_n = \log_2 |b_n / b_{2n}|$。解释为什么当$n = 20 \cdot 2^i$、$i \ge 0$时，$k_n$无界。
:::

::: exercise exr:lcvx-lean {level=1 lean=true}
在Lean中使用Mathlib，设`p : Seminorm ℝ E`是实向量空间`E`上的对象。用`map_add_le_add p x y`证明`p (x + y) ≤ p x + p y`，并证明`p 0 = 0`。
:::
