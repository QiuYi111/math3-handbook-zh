---
title: 一个估计的三种形式
---

## 扩展算子

一个算子的估计等价于其伴随算子的估计。限制算子的伴随算子用曲面上的函数，构造出$\mathbb{R}^n$上的函数。

::: definition def:hrs-extension (限制与延拓算子) {lean="none: Mathlib has the Fourier integral of a function against a measure, but no extension operator of a surface"}
设$\mu$是$\mathbb{R}^n$上的有限Borel测度。对$f \in L^1(\mathbb{R}^n)$，令$Rf$为$\hat f$在$\mu$的支集上的限制。对$g \in L^1(\mu)$，令
$$ Eg(x) = \int e^{2\pi i x \cdot \xi} \, g(\xi) \, d\mu(\xi) \qquad (x \in \mathbb{R}^n) . $$ {#eq:hrs-extension}
若 $\mu = \psi\sigma$ 与光滑超曲面 $S$ 的表面测度 $\sigma$，则 $E$ 是**表面的扩展算子**。
:::

函数$Eg$有界且连续。在单位球面上，它是平面波$e^{2\pi i x \cdot \xi}$的和，其中$|\xi| = 1$。每个平面波都满足$\Delta u = -4\pi^2 u$，$Eg$也满足。

设$f \in L^1(\mathbb{R}^n)$和$g \in L^1(\mu)$。由Fubini定理可得
$$ \int_{\mathbb{R}^n} f \, \overline{Eg} \, dx = \int \hat f \, \overline{g} \, d\mu , \qquad E(Rf) = f * \check\mu , \qquad \check\mu(x) = \int e^{2\pi i x \cdot \xi} \, d\mu(\xi) . $$ {#eq:hrs-duality}
第一个公式说明$E$是$R$的伴随算子。对于第二个公式，我们写出$E(Rf)(x) = \int \int e^{2\pi i (x - y) \cdot \xi} f(y) \, dy \, d\mu(\xi)$并交换积分次序。

设$1 \le p, q \le \infty$和$A \ge 0$。两个界限
$$ \lVert \hat f \rVert_{L^q(\mu)} \le A \, \lVert f \rVert_p \quad (f \in \mathcal{S}(\mathbb{R}^n)) , \qquad \lVert Eg \rVert_{p'} \le A \, \lVert g \rVert_{L^{q'}(\mu)} \quad (g \in L^{q'}(\mu)) $$ {#eq:hrs-dual-bounds}
等价。首先假设$E$的估计成立，至少对函数$g$有界的情形成立。那么对所有简单函数$g$，有$\big| \int \hat f \, \overline g \, d\mu \big| = \big| \int f \, \overline{Eg} \, dx \big| \le A \lVert f \rVert_p \lVert g \rVert_{L^{q'}(\mu)}$。Hölder不等式的逆（@lem:hip-converse）给出$\hat f$的估计。

现在假设$\hat f$的估计成立。那么同样的不等式对$f \in \mathcal{S}(\mathbb{R}^n)$和$g \in L^{q'}(\mu)$也成立。设$f$是一个简单函数，它在某个有限测度集外为$0$。我们在一个大球外把$f$截断，再与光滑化核作卷积。这样得到$f_k \in \mathcal{S}(\mathbb{R}^n)$，其中$f_k \to f$在$L^1$中，且$\lVert f_k \rVert_p \le \lVert f \rVert_p$。函数$Eg$有界，所以该不等式对$f$也成立，而@lem:hip-converse给出$Eg$的估计。

## 方法

当$q = 2$时还有第三种形式，它只包含核$\check\mu$。

::: lemma lem:hrs-tt-star ($TT^*$引理) {lean="none: Mathlib has the identity of the norms of T and TT* for bounded operators, but not this form with p and p'"}
设$\mu$是$\mathbb{R}^n$上的有限Borel测度，$1 \le p < \infty$，$A \ge 0$。下列条件等价。

1. $\lVert \hat f \rVert_{L^2(\mu)} \le A \lVert f \rVert_p$ 对所有 $f \in \mathcal{S}(\mathbb{R}^n)$。
2. $\lVert Eg \rVert_{p'} \le A \lVert g \rVert_{L^2(\mu)}$ 对所有 $g \in L^2(\mu)$。
3. $\lVert f * \check\mu \rVert_{p'} \le A^2 \lVert f \rVert_p$ 对所有 $f \in \mathcal{S}(\mathbb{R}^n)$。
:::

证明是@exr:hrs-tt-star。从条件3推出条件1只需一行：
$$ \lVert \hat f \rVert_{L^2(\mu)}^2 = \int \hat f \, \overline{Rf} \, d\mu = \int f \, \overline{E(Rf)} \, dx \le \lVert f \rVert_p \, \lVert f * \check\mu \rVert_{p'} . $$ {#eq:hrs-tt-star}

这就是**$TT^*$方法**：要估计从$L^p$到$L^{p'}$的$TT^*$，先估计从希尔伯特空间到$L^{p'}$的$T$。这里$T = E$，$T^* = R$，星号表示伴随算子。希尔伯特空间$L^2(\mu)$不再出现，可以在任意位置上振荡的函数$g$也随之消失。只剩与一个已知函数的卷积。关于它，有两个现成的事实：

- 若曲面有曲率，则$|\check\mu(x)|$在$|x|$很大时很小（@thm:hos-surface-decay）；
- $\check\mu$的变换是测度$\mu$，因此$\check\mu$的各个部分的变换仅在$S$附近较大。

::: example ex:hrs-young (核的大小决定了什么)
设$\sigma$为$S^{n-1}$的曲面测度。由@thm:hos-surface-decay得$|\check\sigma(x)| \le C (1 + |x|)^{-(n-1)/2}$。所以当$r > \frac{2n}{n-1}$时，$\check\sigma \in L^r$。当$\frac{1}{p'} + 1 = \frac1p + \frac1r$成立时，即$r = \frac{p'}{2}$时，Young不等式（@cor:hip-young）给出与$\check\sigma$的卷积从$L^p$到$L^{p'}$的估计。这样，当$p' > \frac{4n}{n-1}$时得到@eq:hrs-restriction，其中$q = 2$。从而当$p < \frac{4n}{3n+1}$时也成立。当$n = 3$时，这就是$p < \frac65$。
:::

这个例子只用到了第一个事实。第11.4节同时用到这两个事实，得到当$n = 3$时$p \le \frac43$的结果。

::: check chk:hrs-tt-star
1. 记$Eg$为测度$\mu$，它在$\xi_1, \dots, \xi_m$处各有一个质量为$1$的点质量。它与@fig:hrs-opening中的三个鼓包是什么关系？
2. 为什么在@lem:hrs-tt-star中$p = 1$总是允许的？最好的$A$是什么？
3. @eq:hrs-tt-star的证明中，哪里用到了$\mu$上的指数为$2$？
:::
