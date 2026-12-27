---
title: 正定函数
---

在@ex:pont-decay中，变换为正数，因此$f$是带有正权重的特征的和或积分。本节描述这类函数而不使用变换。

::: definition def:pont-positive-definite (正定函数)
设$G$是一个阿贝尔群。函数$\varphi \colon G \to \mathbb{C}$是**正定函数**，如果
$$ \sum_{j, k = 1}^{m} \varphi(x_j - x_k) \, z_j \, \overline{z_k} \ge 0 \qquad \text{for all } m \ge 1 , \; x_1, \dots, x_m \in G , \; z_1, \dots, z_m \in \mathbb{C} . $$ {#eq:pont-positive-definite}
:::

::: lean def:pont-positive-definite
:::

对$m = 1$，这给出$\varphi(0) \ge 0$。在点$x, 0$处的矩阵是 Hermite 矩阵且行列式至少为$0$，所以
$$ \varphi(-x) = \overline{\varphi(x)} , \qquad |\varphi(x)| \le \varphi(0) . $$ {#eq:pont-positive-bound}
每个字符都是正定的，因为和式为$\big| \sum_j z_j \chi(x_j) \big|^2$。正定函数的和与正倍数仍是正定的，逐点极限也是如此。对$f \in C_c(G)$，函数$f * f^*$是正定的，因为
$$ \sum_{j, k} (f * f^*)(x_j - x_k) \, z_j \overline{z_k} = \int_G \Big| \sum_j z_j f(x_j + y) \Big|^2 dy . $$ {#eq:pont-square}

::: proposition prop:pont-positive-measure (正测度的变换) {lean="none: Mathlib has no Fourier-Stieltjes transform of measures on a group"}
设$G$为 LCA 群，$\nu$是$\hat G$上的有限正 Radon 测度。则
$$ \varphi(x) = \int_{\hat G} \chi(x) \, d\nu(\chi) $$ {#eq:pont-measure}
在$G$上是一个连续的正定函数，具有$\varphi(0) = \nu(\hat G)$。
:::

::: proof
@eq:pont-positive-definite中的和等于$\int_{\hat G} \big| \sum_j z_j \chi(x_j) \big|^2 d\nu(\chi) \ge 0$。为证在$x$处连续，设$\varepsilon > 0$，并取紧集$C \subseteq \hat G$使$\nu(\hat G \setminus C) < \varepsilon$。由@thm:fsp-evaluation，函数$(\chi, y) \mapsto \chi(y)$在$\hat G \times G$上连续。由管状引理，$x$有邻域$U$，使对$\chi \in C$和$y \in U$有$|\chi(y) - \chi(x)| < \varepsilon$。因此$|\varphi(y) - \varphi(x)| \le \varepsilon \nu(\hat G) + 2\varepsilon$在$U$上成立。
:::

::: example ex:pont-positive (直线上的函数)
1. 函数$\cos 2\pi a x$是正定的，来自测度$\frac12(\delta_a + \delta_{-a})$。函数$e^{-|x|}$也是正定的：由@ex:pont-decay中的密度$\frac{2}{1 + 4\pi^2\xi^2}$，经反演可得。
2. “帐篷”函数$\max(0, 1 - |x|)$在$[0, 1]$上等于$f * f^*$（其中$f = 1$），在别处等于$0$，所以由计算@eq:pont-square它是正定的。它的变换是$\big( \frac{\sin \pi \xi}{\pi \xi} \big)^2 \ge 0$。
3. 函数$\varphi$满足：当$|x| \le 1$时$\varphi(x) = 1$，其余地方为$0$。它不是正定函数。对于点$0, 1, 2$，矩阵为$\begin{pmatrix} 1 & 1 & 0 \\ 1 & 1 & 1 \\ 0 & 1 & 1 \end{pmatrix}$，其行列式为$-1$。
:::

@fig:pont-positive-definite比较项目2和项目3。

::: figure fig:pont-positive-definite {fig=n8-pont-positive-definite width=0.95}
上图：帐篷函数$\max(0, 1 - |x|)$及其变换$\big( \frac{\sin \pi\xi}{\pi\xi} \big)^2$，后者处处非负。下图：半宽为$1$的矩形函数及其变换$\frac{\sin 2\pi\xi}{\pi\xi}$。小于零的部分用阴影标出。最小值为$-0.4345$。
:::

## 博chner定理

对于$G = \mathbb{Z}$，@prop:pont-positive-measure的逆命题是赫尔格罗茨定理（@thm:ltwo-herglotz）。那里$c_n = \int_{\mathbb{T}} e^{-in\theta} d\mu(\theta)$，所以$\nu$是$\mu$在$\theta \mapsto -\theta$下的像。对于$\mathbb{R}^n$，其逆命题归功于博chner@bochner1932。

::: theorem thm:pont-bochner (博chner定理) {lean="none: Mathlib has no Bochner theorem"}
设$\varphi$是在$\mathbb{R}^n$上的连续函数。则$\varphi$是正定的，当且仅当存在一个有限的正的勒贝格测度$\nu$，定义在$\mathbb{R}^n$上，且满足
$$ \varphi(x) = \int_{\mathbb{R}^n} e^{2\pi i x \cdot \xi} \, d\nu(\xi) \qquad \text{for all } x \in \mathbb{R}^n . $$ {#eq:pont-bochner}
该测度是唯一的，并且$\nu(\mathbb{R}^n) = \varphi(0)$。
:::

::: proof
我们先把$\varphi$乘以一个高斯函数，再取逆变换，取弱星极限，并验证没有质量丢失。没有标注积分范围的积分都是在$\mathbb{R}^n$上取的。$\mathcal{S}$、$C_0$、$C_c$都是$\mathbb{R}^n$上的函数空间。其中一个方向是@prop:pont-positive-measure。设$\varphi$是连续且正定的。若$\varphi(0) = 0$，则$\varphi = 0$，因此可以假设$\varphi(0) = 1$。对$\varepsilon > 0$，令$\varphi_\varepsilon(x) = \varphi(x) e^{-\pi \varepsilon |x|^2}$。这个函数连续且可积。

第1步：$\varphi_\varepsilon$是正定的。由@thm:ftr-gaussian可知，$e^{-\pi\varepsilon|x|^2} = \int g(\xi) e^{2\pi i x \cdot \xi} \, d\xi$，其中函数$g > 0$。因此，关于$\varphi_\varepsilon$的@eq:pont-positive-definite中的和，等于$\xi$上$g(\xi)$与关于$\varphi$的和（其中的数为$z_j e^{2\pi i x_j \cdot \xi}$）之积的积分。这些和都至少为$0$。

第2步：$\hat \varphi_\varepsilon \ge 0$。令$Q = [0, R]^n$。二重积分
$$ \frac{1}{R^n} \int_Q \int_Q \varphi_\varepsilon(x - y) \, e^{-2\pi i (x - y) \cdot \xi} \, dx \, dy = \int \varphi_\varepsilon(t) \, e^{-2\pi i t \cdot \xi} \prod_{j=1}^n \max\Big( 0, 1 - \frac{|t_j|}{R} \Big) \, dt $$
是黎曼和$\sum_{j,k} \varphi_\varepsilon(x_j - x_k) z_j \overline{z_k}$（其中取$z_j = c \, e^{-2\pi i x_j \cdot \xi}$）的极限，因此至少为$0$。当$R \to \infty$时，由控制收敛定理，右边趋于$\hat \varphi_\varepsilon(\xi)$。

第3步：$\hat\varphi_\varepsilon$可积，并且$\int \hat\varphi_\varepsilon = 1$。由乘法公式（@thm:ftr-multiplication）和@thm:ftr-gaussian，对$\delta > 0$，
$$ \int \hat\varphi_\varepsilon(\xi) \, e^{-\pi \delta |\xi|^2} \, d\xi = \int \varphi_\varepsilon(x) \, \delta^{-n/2} e^{-\pi |x|^2 / \delta} \, dx \le 1 , $$
因为$|\varphi_\varepsilon| \le 1$。令$\delta \to 0$。由单调收敛定理得$\int \hat\varphi_\varepsilon \le 1$。因此，反演公式（@thm:ftr-inversion）适用于连续函数$\varphi_\varepsilon$，且
$$ \varphi_\varepsilon(x) = \int e^{2\pi i x \cdot \xi} \, d\nu_\varepsilon(\xi) , \qquad d\nu_\varepsilon = \hat\varphi_\varepsilon(\xi) \, d\xi . $$ {#eq:pont-regularized}
在$x = 0$处得$\nu_\varepsilon(\mathbb{R}^n) = 1$。

第4步：测度的极限。泛函$g \mapsto \int g \, d\nu_{1/j}$（$j \ge 1$）位于$C_0$的对偶空间的单位球中，该单位球是弱星紧的（@thm:wtop-alaoglu）。由@thm:tcpt-fip可知，集合$\{\nu_{1/i} : i \ge j\}$的闭包有公共点$\Lambda$。因此，对有限多个$g \in C_0$，存在任意大的$j$，使得每个$\Lambda g$都可任意接近$\int g \, d\nu_{1/j}$。特别地，当$g \ge 0$时，$\Lambda g \ge 0$。由里斯表示定理（@thm:rmk-riesz）可知，存在一个正测度$\nu$，使得对所有$g \in C_c$都有$\Lambda g = \int g \, d\nu$。我们有$\nu(\mathbb{R}^n) \le 1$，因此该公式在$C_0$上成立。

第5步：$\nu$表示$\varphi$。设$f \in \mathcal{S}$和$\check f(\xi) = \int f(x) e^{2\pi i x \cdot \xi} \, dx$，是关于$C_0$的函数。由@eq:pont-regularized及菲比定理得$\int f \varphi_{1/j} = \int \check f \, d\nu_{1/j}$。左边趋近于$\int f \varphi$，右边对任意大的$j$可以任意接近$\int \check f \, d\nu$。因此
$$ \int f(x) \varphi(x) \, dx = \int \check f \, d\nu = \int f(x) \, \psi(x) \, dx , \qquad \psi(x) = \int e^{2\pi i x \cdot \xi} \, d\nu(\xi) . $$ {#eq:pont-test}
这对所有$f \in \mathcal{S}$都成立，因此$\varphi = \psi$几乎处处成立。

第6步：质量不会逃逸。第4步仅给出$\nu(\mathbb{R}^n) \le 1$。但$\varphi$是连续的，而$\psi$由@prop:pont-positive-measure可知也是连续的。因此$\varphi = \psi$处处成立，在$x = 0$处得到$\nu(\mathbb{R}^n) = \psi(0) = \varphi(0) = 1$。

如果两个测度都表示$\varphi$，则由@eq:pont-test可知，对每个$f \in \mathcal{S}$，它们给$\check f$相同的积分。这些函数都属于$\mathcal{S}$，并且在$C_0$中稠密。因此，由@thm:rmk-riesz可知这两个测度相同。
:::

连续性是必需的。设$\varphi(0) = 1$，并且当$x \ne 0$时$\varphi(x) = 0$。对于不同的点，@eq:pont-positive-definite中的矩阵是单位矩阵，因此$\varphi$是正定的。它不连续，所以由@prop:pont-positive-measure可知，没有测度能表示它。

该定理对每个局部紧阿贝尔群$G$都成立。连续函数是正定的，当且仅当它具有形式@eq:pont-measure，其中$\nu$是$\hat G$上的有限正 Radon 测度，且$\nu$唯一。Weil 在 [@weil1940] 中证明了这一点，我们不作证明。

## 一个有限群的测试

在$\mathbb{Z}/N\mathbb{Z}$上，该定理变成了一个计算。令$Z(l) = \sum_j z_j e^{2\pi i jl/N}$。由反演公式@eq:fagr-inversion得到
$$ \sum_{j, k} f(j - k) \, z_j \overline{z_k} = \frac1N \sum_{l=0}^{N-1} \hat f(l) \, |Z(l)|^2 , \qquad \hat f(l) = \sum_j f(j) e^{-2\pi i jl/N} . $$ {#eq:pont-finite-positive}
由于$z \mapsto Z$是$\mathbb{C}^N$上的双射，所以$f$是正定的，当且仅当对每个$l$都有$\hat f(l) \ge 0$。

::: algorithm alg:pont-positive (在$\mathbb{Z}/N\mathbb{Z}$上检验正定性)
1. 输入：函数值$f(0), \dots, f(N - 1)$和容差$\eta \ge 0$。
2. 对$l = 0, \dots, N - 1$计算$\hat f(l)$。如果$|\operatorname{Im} \hat f(l)| > \eta$或$\operatorname{Re} \hat f(l) < -\eta$，返回 false。
3. 输出：true。
:::

```go file=examples/N8/lca/lca.go region=positive
for l := range f {
    c := at(f, l)
    if math.Abs(imag(c)) > tol || real(c) < -tol {
        return false
    }
}
return true
```

对于$\mathbb{Z}/64\mathbb{Z}$上的$f(j) = e^{-|j|}$，其中$|j|$是到$0$的距离，$\hat f$的最小值为$0.4621$，测试返回 true。对于盒子$f(j) = 1$：当$|j| \le 8$时取 1，其余地方取$0$。它的最小值为$-3.5300$，测试返回 false。

::: check chk:pont-positive-definite
1. 证明一个正定函数若满足$\varphi(0) = 0$，则处处为零。
2. $\sin 2\pi x$在$\mathbb{R}$上是否正定？
3. 哪个测度属于在$\mathbb{R}$上的正定函数$\varphi = 1$？
:::
