---
title: 检验函数
---

分布作用在紧支集外为零的光滑函数上。本节构造这类函数，并证明它们可以逼近可积函数和连续函数。

## 隆起函数

一个在区间上为零的解析函数处处为零，所以非零的紧支集光滑函数不是解析函数。函数$e^{-1/t}$就是一个例子。

::: proposition prop:lcvx-bump (隆起函数)
令$h(t) = e^{-1/t}$（$t > 0$），且对$t \le 0$令$h(t) = 0$。

1. 函数$h$在$\mathbb{R}$上具有各阶导数。当$t > 0$时，$h^{(k)}(t) = P_k(1/t) \, e^{-1/t}$，其中$P_k$是次数为$2 k$的多项式；当$t \le 0$时，$h^{(k)}(t) = 0$。
2. 函数$\psi(x) = h(1 - |x|^2)$在$\mathbb{R}^n$上具有各阶导数。当$|x| < 1$时它为正；当$|x| \ge 1$时它等于$0$；并且$\psi(0) = 1/e$。
:::

::: proof
第一部分：设$P_0 = 1$，并设$P_{k+1}(s) = s^2 \big( P_k(s) - P_k'(s) \big)$。令$s = 1/t$，由$ds/dt = -s^2$，函数$P_k(s) e^{-s}$的导数是$-s^2 (P_k'(s) - P_k(s)) e^{-s} = P_{k+1}(s) e^{-s}$。所以由归纳法，该公式在$t > 0$上成立。在$t = 0$处，假设$h^{(k)}(0) = 0$。右差商为$h^{(k)}(t)/t = s P_k(s) e^{-s} \to 0$，当$s \to \infty$时它趋于 0；左差商为$0$。所以$h^{(k+1)}(0) = 0$。

第二部分可由链式法则推出；并由$h(t) > 0$恰好得到$t > 0$。
:::

::: lean prop:lcvx-bump
:::

在$\mathbb{R}$上，$\psi(x) = e^{-1/(1 - x^2)}$，当$|x| < 1$时。在$0$附近，$\psi(x) = e^{-1} e^{-x^2 - x^4 - \cdots}$，所以$\psi'(0) = 0$，且$\psi''(0) = -2/e$。@fig:lcvx-bump展示了$\psi$及其前两个导数。

::: figure fig:lcvx-bump {fig=n7-lcvx-bump width=0.95}
函数$\psi$在$\mathbb{R}$上的图像（隆起函数），以及它的一阶、二阶导数，均在区间$[-1.2, 1.2]$上画出。这三者在$[-1, 1]$之外都为零。
:::

函数$\psi((x - a)/r)$恰好在球$B(a, r)$的内部为正。

## 检验函数空间

连续函数 $f$ 在 $\Omega$ 上的支撑集 $\operatorname{supp} f$ 是 $\Omega$ 中集合的闭包，该集合由 $f \ne 0$ 构成，如 G1 所示。

::: definition def:lcvx-test-function (检验函数)
$\Omega$ 上的**紧支集光滑函数**是指这样的函数$\varphi \in C^\infty(\Omega)$：它的支撑集是$\Omega$的紧子集。这些函数构成空间$C_c^\infty(\Omega)$。对紧集$K \subseteq \Omega$，$\mathcal{D}_K$是由满足$\operatorname{supp} \varphi \subseteq K$的那些$\varphi$构成的子空间，配备范数
$$ p_m(\varphi) = \max_{|\alpha| \le m} \sup_{x \in \Omega} |\partial^\alpha \varphi(x)| \qquad (m = 0, 1, 2, \ldots) . $$ {#eq:lcvx-pm}
**检验函数空间**$\mathcal{D}(\Omega)$就是$C_c^\infty(\Omega)$，其收敛性定义如下。序列$\varphi_j \to \varphi$属于$\mathcal{D}(\Omega)$，如果存在一个紧集$K \subseteq \Omega$，使得对所有$j$都有$\operatorname{supp} \varphi_j \subseteq K$，并且对每个多重指标$\alpha$，都有$\partial^\alpha \varphi_j \to \partial^\alpha \varphi$一致成立。
:::

::: lean def:lcvx-test-function
:::

因此，$\varphi_j \to \varphi$在$\mathcal{D}(\Omega)$中成立，当且仅当所有$\varphi_j$和$\varphi$都包含在同一个$\mathcal{D}_K$中，并在其拓扑下收敛。由@exr:lcvx-smooth-complete的证明（改用偏导数），每个$\mathcal{D}_K$都是弗雷歇空间。

例如，$\frac1j \psi \to 0$在$\mathcal{D}(\mathbb{R})$中成立。函数$\theta_j(x) = \psi(x - j)$在每个$x$处趋于$0$，但它们在$\mathcal{D}(\mathbb{R})$中不收敛，因为支撑集$[j - 1, j + 1]$不包含于任何紧集。

## 没有范数能给出这种收敛性

第二个例子说明了为什么$\mathcal{D}(\Omega)$不能由范数刻画。设$\lVert \cdot \rVert$是$C_c^\infty(\Omega)$上的任意范数。选取离开$\Omega$的每个紧子集的点$x_k \in \Omega$，以及半径$r_k > 0$，满足$\overline{B}(x_k, r_k) \subseteq \Omega$。令$\psi_k(x) = \psi((x - x_k)/r_k)$，并令
$$ \theta_k = \frac{1}{k \, \lVert \psi_k \rVert} \, \psi_k . $$
那么$\lVert \theta_k \rVert = 1/k \to 0$。但$\theta_k(x_k) > 0$，所以$\theta_k$的支撑集不包含于$\Omega$的任何紧子集，从而$\theta_k$在$\mathcal{D}(\Omega)$中不收敛于$0$。所以$\mathcal{D}(\Omega)$中的收敛不是由任何范数给出的。

Schwartz 给了$\mathcal{D}(\Omega)$一个局部凸拓扑，其收敛序列恰好是@def:lcvx-test-function中的收敛序列，而这个拓扑不能由任何度量给出[@rudin1991]。本章只用到序列。

## 磨光函数

设$\rho = \psi / \int \psi$在$\mathbb{R}^n$上，且$\rho_\varepsilon(x) = \varepsilon^{-n} \rho(x/\varepsilon)$。则$\rho_\varepsilon \ge 0$，当$|x| \ge \varepsilon$时$\rho_\varepsilon = 0$，且$\int \rho_\varepsilon = 1$。这就是 N6（@def:lsp-mollifier）中的磨光函数；因为$\varphi$是检验函数，这里把它记为$\rho_\varepsilon$。对集合$A$，令$A_\varepsilon$为与$A$的距离不超过$\varepsilon$的所有点组成的集合。

::: theorem thm:lcvx-mollifier-density (磨光函数与稠密性)
1. 设$g$在$\mathbb{R}^n$的每个紧子集上可积。则$g * \rho_\varepsilon \in C^\infty(\mathbb{R}^n)$，且$\partial^\alpha (g * \rho_\varepsilon) = g * \partial^\alpha \rho_\varepsilon$。如果$g = 0$在集合$A$之外几乎处处成立，那么$g * \rho_\varepsilon = 0$在$A_\varepsilon$之外成立。
2. 设$\varphi$在$\mathbb{R}^n$上连续且具有紧支集。则当$\varepsilon \to 0$时，$\varphi * \rho_\varepsilon \to \varphi$一致成立。若$\varphi \in C_c^\infty(\mathbb{R}^n)$，则对每个$\alpha$，$\partial^\alpha (\varphi * \rho_\varepsilon) \to \partial^\alpha \varphi$一致成立，所以$\varphi * \rho_\varepsilon \to \varphi$在$\mathcal{D}(\mathbb{R}^n)$中成立。
3. 设$1 \le p < \infty$。则$C_c^\infty(\Omega)$在$L^p(\Omega)$中稠密。每个在$\Omega$上具有紧支集的连续函数，都是$C_c^\infty(\Omega)$中函数的极限，且一致收敛，这些函数的支撑集都包含在$\Omega$的同一个紧子集里。
:::

::: proof
第一部分：在积分号下对$\int g(y) \, \rho_\varepsilon(x - y) \, dy$求导（@thm:mct-parameter-derivative），做法与@prop:lsp-mollify之后相同。在$x_0$附近，在$|y - x_0| \le \varepsilon + 1$上有界$|g(y)| \sup |\partial_j \rho_\varepsilon|$。若$x \notin A_\varepsilon$，则对$y \in A$有$\rho_\varepsilon(x - y) = 0$。

第二部分：由于 $\int \rho_\varepsilon = 1$，
$$ |\varphi * \rho_\varepsilon(x) - \varphi(x)| \le \int |\varphi(x - y) - \varphi(x)| \, \rho_\varepsilon(y) \, dy \le \sup_{|y| \le \varepsilon, \ z \in \mathbb{R}^n} |\varphi(z - y) - \varphi(z)| , $$
这趋近于$0$，因为$\varphi$是均匀连续的。对于光滑的$\varphi$，对$\int \varphi(x - y) \, \rho_\varepsilon(y) \, dy$求导得到$\partial^\alpha (\varphi * \rho_\varepsilon) = (\partial^\alpha \varphi) * \rho_\varepsilon \to \partial^\alpha \varphi$，且该结果是均匀成立的。对于$\varepsilon \le 1$，所有支撑集都位于$(\operatorname{supp} \varphi)_1$内。

第三部分。N6 证明了$\Omega = \mathbb{R}^n$在@thm:lsp-dense下的稠密性。对于一般的$\Omega$，令$K_j$为满足$|x| \le j$且到$\mathbb{R}^n \setminus \Omega$的距离至少为$1/j$的$x \in \Omega$的集合；当$\Omega = \mathbb{R}^n$时，$K_j$即为球$|x| \le j$。这些$K_j$是紧的，它们递增，且并集为$\Omega$。令$f \in L^p(\Omega)$和$\eta > 0$。由控制收敛定理，$g = f \mathbf{1}_{K_j}$对某个$j$满足$\lVert f - g \rVert_p < \eta$。由第一部分和@prop:lsp-mollify，对于较小的$\varepsilon < 1/(2 j)$，函数$g * \rho_\varepsilon$是光滑的，支撑在$(K_j)_\varepsilon \subseteq \Omega$内，且$\lVert g * \rho_\varepsilon - g \rVert_p < \eta$。对于紧支撑$K \subseteq \Omega$的连续$\varphi$，取$\varepsilon$小于$K$到$\mathbb{R}^n \setminus \Omega$距离的一半（若$\Omega = \mathbb{R}^n$，任取$\varepsilon$），并使用第二部分。
:::

::: lean thm:lcvx-mollifier-density
:::

@fig:lcvx-mollifier展示了带三个跳跃的阶梯函数的第一部分。每个光滑化后的函数仅在跳跃点的$\varepsilon$范围内与原阶梯函数不同。

::: figure fig:lcvx-mollifier {fig=n7-lcvx-mollifier width=0.95}
这个阶梯函数在$[-1, 0)$上取$1$，在$[0, 1)$上取$2$，其余部分取$0$；以及它的光滑化版本$g * \rho_\varepsilon$，分别对应$\varepsilon = 0.5$、$0.2$和$0.05$。
:::

在计算机上，函数是网格上一组采样点的列表，而光滑化核变成一组权重之和为$1$的权重列表。

::: algorithm alg:lcvx-mollify (对采样函数进行光滑化)
1. 给定函数在点 $a + i h$（其中$0 \le i < N$）处的样本 $g_i$，以及宽度$\varepsilon \ge h$
2. 令 $M = \lfloor \varepsilon / h \rfloor$，并对 $|m| \le M$ 设定 $w_m = \psi(m h / \varepsilon)$
3. 将每个$w_m$除以$\sum_m w_m$，使这些权重之和为$1$
4. 对每个$i$，令 $s_i = \sum_{|m| \le M} w_m \, g_{i - m}$，其中在网格之外令 $g_{i - m} = 0$
5. 返回样本$s_i$
:::

```go file=examples/N7/distrib/distrib.go region=mollify
m := int(eps / h)
w := make([]float64, 2*m+1)
sum := 0.0
for k := -m; k <= m; k++ {
    w[k+m] = Bump(float64(k) * h / eps)
    sum += w[k+m]
}
s := make([]float64, len(g))
for i := range g {
    for k := -m; k <= m; k++ {
        if j := i - k; j >= 0 && j < len(g) {
            s[i] += w[k+m] / sum * g[j]
        }
    }
}
return s
```

第三步是$\int \rho_\varepsilon = 1$的离散形式。

::: check chk:lcvx-test-functions
1. 计算@prop:lcvx-bump中的$P_1$和$P_2$。
2. $\varphi_j(x) = \psi(x) \sin(j x)/j$在$\mathcal{D}(\mathbb{R})$中是否收敛？$\varphi_j(x) = \psi(x) \sin(j x)/j^5$呢？
3. 给出一个在$\mathbb{R}$上为正、且仅在$(0, 1) \cup (2, 3)$上为正的检验函数。
:::
