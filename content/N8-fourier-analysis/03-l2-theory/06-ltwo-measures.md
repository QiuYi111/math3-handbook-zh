---
title: 测度与正定序列
---

傅里叶系数是$e^{-in\theta}$的积分，这个积分也可以对测度取，而不必对$f(\theta) \, d\theta / 2\pi$取。圆$\mathbb{T}$是紧度量空间，因此其上每个有限Borel测度都是Radon测度（@thm:rmk-regular）。$\mathbb{T}$上的复测度是在Borel集上由@def:radn-signed中$\nu_1, \nu_2$个带符号测度构成的$\mu = \nu_1 + i \nu_2$，且$\int f \, d\mu = \int f \, d\nu_1 + i \int f \, d\nu_2$。

::: definition def:ltwo-fourier-stieltjes (傅里叶-斯蒂尔杰斯系数) {lean="none: Mathlib has no Fourier-Stieltjes coefficients of complex measures on the circle"}
设$\mu$是定义在$\mathbb{T}$上的复测度。其**傅里叶-斯蒂尔杰斯系数**为
$$ \hat\mu(n) = \int_{\mathbb{T}} e^{-in\theta} \, d\mu(\theta) , \qquad n \in \mathbb{Z} . $$
:::

没有因子$\frac{1}{2\pi}$。若$d\mu = f(\theta) \, d\theta / 2\pi$且$f \in L^1(\mathbb{T})$，则$\hat\mu(n) = \hat f(n)$。系数有界，满足$|\hat\mu(n)| \le |\nu_1|(\mathbb{T}) + |\nu_2|(\mathbb{T})$，且对正测度$\mu$有$|\hat\mu(n)| \le \mu(\mathbb{T}) = \hat\mu(0)$。它们不必趋于$0$。Dirac测度$\delta_a$有$\hat\delta_a(n) = e^{-ina}$，对每个$n$，其模为$1$，因此黎曼-勒贝格引理（@thm:fser-riemann-lebesgue）对测度不成立。@fig:ltwo-measure展示了含两个原子的测度。

::: figure fig:ltwo-measure {fig=n8-ltwo-measure width=0.95}
(a) 测度$\mu = \delta_0 + \delta_{\pi/2}$，含两个质量为$1$的原子。(b) $|n| \le 12$的模$|\hat\mu(n)| = |1 + (-i)^n|$。数值$2, \sqrt 2, 0, \sqrt 2$以周期$4$重复，且不衰减。
:::

系数决定了测度，因为它们决定了一个可积函数（@thm:fser-uniqueness）。

::: proposition prop:ltwo-measure-unique (测度的唯一性) {lean="none: Mathlib has no Fourier-Stieltjes coefficients of complex measures"}
若$\mu$是定义在$\mathbb{T}$上的复测度，且对任意$n$有$\hat\mu(n) = 0$，则$\mu = 0$。
:::

::: proof
由线性性，对每个三角多项式$p$有$\int p \, d\mu = 0$。设$f$在$\mathbb{T}$上连续。由@thm:fejr-fejer的第1部分，其Fejér平均$\sigma_N f$一致收敛于$f$，且
$$ \Big| \int f \, d\mu \Big| = \Big| \int (f - \sigma_N f) \, d\mu \Big| \le \lVert f - \sigma_N f \rVert_\infty \big( |\nu_1|(\mathbb{T}) + |\nu_2|(\mathbb{T}) \big) \to 0 . $$
对于实数$f$，实部与虚部得到$\int f \, d\nu_1 = \int f \, d\nu_2 = 0$。由@thm:rmk-dual中的唯一性，得$\nu_1 = \nu_2 = 0$。
:::

由@thm:rmk-dual作用于实部与虚部，可得$C(\mathbb{T})$上有界线性泛函是映射$f \mapsto \int f \, d\mu$。因此，复测度构成$C(\mathbb{T})$的对偶空间，且$\hat\mu(n)$是泛函在$e_{-n}$处的取值。哪些序列是正测度的系数？答案是有限矩阵上的一个正性条件。

::: definition def:ltwo-positive-definite (正定序列)
一个复数序列 $(c_n)_{n \in \mathbb{Z}}$ 是一个**正定序列**，如果
$$ \sum_{j, k = 0}^{N} c_{j-k} \, z_j \, \overline{z_k} \ge 0 \qquad \text{for every } N \ge 0 \text{ and all } z_0, \dots, z_N \in \mathbb{C} . $$
:::

::: lean def:ltwo-positive-definite
:::

所以每个托普利茨矩阵$(c_{j-k})_{j,k=0}^{N}$都是半正定的。由$N = 0$可得$c_0 \ge 0$。由于该形式是实数形式，矩阵是厄米特矩阵，因此$c_{-m} = \overline{c_m}$。索引矩阵$0$和$m$的$2 \times 2$矩阵的行列式为$c_0^2 - |c_m|^2 \ge 0$，所以$|c_m| \le c_0$。

::: theorem thm:ltwo-herglotz (赫尔格洛茨定理) {lean="none: Mathlib has no positive definite sequences and no Herglotz theorem"}
一个序列$(c_n)_{n \in \mathbb{Z}}$是正定的，当且仅当存在一个有限的正的博雷尔测度$\mu$定义在$\mathbb{T}$上，且对每一个$n$都有$\hat\mu(n) = c_n$。该测度是唯一的，且$\mu(\mathbb{T}) = c_0$。
:::

这是**赫尔格罗茨定理**[@herglotz1911]。其中一个方向是计算。另一个方向是将测度构造为下述正密度$p_N$的极限，这些正密度是形式级数$\sum c_n e_n$的费耶平均。该极限是一个作用在$C(\mathbb{T})$上的正泛函，而@thm:rmk-riesz将其转化为一个测度。

::: proof
设$\mu$为有限正测度，且满足$\hat\mu = c$。由于$e^{-i(j-k)\theta} = e^{-ij\theta} \, \overline{e^{-ik\theta}}$，
$$ \sum_{j,k=0}^{N} c_{j-k} \, z_j \, \overline{z_k} = \int_{\mathbb{T}} \Big| \sum_{j=0}^{N} z_j e^{-ij\theta} \Big|^2 d\mu(\theta) \ge 0 . $$
此方向无需使用费耶尔平均值。

反之，设$c$为正定矩阵。取$z_j = e^{ij\theta}$并除以$N + 1$。每个$n$与$|n| \le N$出现为$j - k$的$N + 1 - |n|$对。
$$ p_N(\theta) = \frac{1}{N+1} \sum_{j,k=0}^{N} c_{j-k} \, e^{i(j-k)\theta} = \sum_{|n| \le N} \Big( 1 - \frac{|n|}{N+1} \Big) c_n e^{in\theta} \ge 0 . $$
这些是 @prop:fejr-fejer-formula 中第二部分的费耶核的权重。对于 $f \in C(\mathbb{T})$，令 $\Lambda_N f = \frac{1}{2\pi} \int_{-\pi}^{\pi} f p_N$。那么 $\Lambda_N$ 为正，$\Lambda_N 1 = c_0$，和 $|\Lambda_N f| \le c_0 \lVert f \rVert_\infty$。对于每个 $n$，$\Lambda_N e_{-n} = (1 - \frac{|n|}{N+1}) c_n \to c_n$，因此 $\Lambda_N p$ 对每个三角多项式 $p$ 都收敛。

现在考虑弱*极限。设 $f \in C(\mathbb{T})$ 和 $\varepsilon > 0$。由 @thm:fejr-fejer的第一部分可知，存在一个三角多项式 $p$，满足 $\lVert f - p \rVert_\infty < \varepsilon$。然后
$$ |\Lambda_N f - \Lambda_M f| \le 2 c_0 \varepsilon + |\Lambda_N p - \Lambda_M p| , $$
这在 $N$ 和 $M$ 充分大时小于 $(2 c_0 + 1) \varepsilon$。因此 $\Lambda f = \lim_N \Lambda_N f$ 存在，且 $\Lambda_N \to \Lambda$ 在 $C(\mathbb{T})$（@def:wtop-weak-star）的对偶空间的弱星拓扑中成立。极限 $\Lambda$ 是线性的且为正，$\Lambda e_{-n} = c_n$。

在实连续函数上，$\Lambda$是一个正线性泛函，且$\mathbb{T}$是紧的。由@thm:rmk-riesz可知，存在一个 Radon 测度$\mu$，使得对实值$f$有$\Lambda f = \int f \, d\mu$，因此由线性性质，对复值$f$也成立。于是$\mu(\mathbb{T}) = \Lambda 1 = c_0$且$\hat\mu(n) = \Lambda e_{-n} = c_n$。若两个有限正测度具有相同的系数$c_n$，则它们的差的所有系数为零，而@prop:ltwo-measure-unique表明这两个测度相等。
:::

序列$c_n = (1 - \frac{|n|}{4})^{+}$，在$|n| \ge 4$处等于$0$，具有$\sum_n c_n e^{in\theta} = F_3(\theta)$，即@def:fejr-fejer-kernel的费耶核。由于$F_3 \ge 0$，该序列是正定的，满足$d\mu = F_3(\theta) \, d\theta / 2\pi$（@fig:ltwo-herglotz）。类似地，泊松核的系数$r^{|n|}$也构成一个正定序列（@exr:ltwo-poisson-positive）。

::: figure fig:ltwo-herglotz {fig=n8-ltwo-herglotz width=0.95}
(a) 正定序列 $c_n = (1 - |n|/4)^{+}$ 对应于 $|n| \le 6$。 (b) 其测度具有密度 $F_3 \ge 0$，具有 $F_3(0) = 4$ 且在 $\pm \pi/2$ 和 $\pi$ 处为零。
:::

::: check chk:ltwo-measures
1. 计算 $\hat\delta_\pi(n)$。数列 $((-1)^n)$是否正定？
2. 设$c_0 = c_1 = c_{-1} = 1$，否则设$c_n = 0$。用$N = 2$和$z = (1, -1, 1)$求出@def:ltwo-positive-definite的形式。$c$是否为正测度的系数序列？
3. 哪个测度对每一个$n$都有$\hat\mu(n) = 1$？
:::
