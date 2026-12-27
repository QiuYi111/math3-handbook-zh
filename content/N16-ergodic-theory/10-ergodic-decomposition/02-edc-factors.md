---
title: 因子与不变σ-代数
---

本章中$\mathcal{Y}$是一个σ-代数，且$\mathcal{Y} \subseteq \mathcal{B}$。对两个这样的σ-代数，$\mathcal{Y} = \mathcal{Z}$*模零测集*是指：对其中一个的每个集合，另一个都有一个集合，使两者的对称差的测度为$0$。此时对每个可积函数$f$，$\mathbb{E}[f \mid \mathcal{Y}] = \mathbb{E}[f \mid \mathcal{Z}]$几乎处处成立。

设$T^{-1}\mathcal{Y} = \{ T^{-1}A : A \in \mathcal{Y} \}$。若$\mathcal{Y}$满足$T^{-1}\mathcal{Y} = \mathcal{Y}$模零测集，就称它为*不变的*。这是遍布整个族的性质，不是其中单个集合的性质：对每个可逆系统，$\mathcal{B}$都是不变的。

设$\pi : X \to Y$是到系统$(Y, \mathcal{C}, \nu, S)$的因子映射。本章全文中$\pi$、$Y$、$\mathcal{C}$、$\nu$和$S$都是这个意思。该因子给出σ-代数$\pi^{-1}\mathcal{C} = \{ \pi^{-1}C : C \in \mathcal{C} \}$。对环面的第一个坐标，$\pi^{-1}\mathcal{C}$由集合$C \times \mathbb{T}$组成。对可逆的标准系统，在零测集意义下，可逆因子与不变σ-代数是一回事。

::: theorem thm:edc-factors (因子与不变σ-代数)
设系统$(X, \mathcal{B}, \mu, T)$是可逆的。

1. 若$\pi$是到可逆系统的因子映射，则$\pi^{-1}\mathcal{C}$是不变的。
2. 设该系统是标准的，且$\mathcal{Y}$是不变的。那么存在紧度量空间$Y$、$Y$上的同胚$S$、被$S$保持的测度$\nu$，以及到$(Y, \nu, S)$的因子映射$\pi$，使$\pi^{-1}\mathcal{C} = \mathcal{Y}$模零测集成立。
:::

::: proof
*第一部分。* 设$\pi$在定义域$X_0$之外为常数。在零测集之外有$T^{-1}\pi^{-1}C = \pi^{-1}S^{-1}C$，所以模零测集有$T^{-1}\pi^{-1}\mathcal{C} \subseteq \pi^{-1}\mathcal{C}$。由于$S$可逆，对某个$C' \in \mathcal{C}$，每个$C \in \mathcal{C}$都在零测集之外等于$S^{-1}C'$。因此，在零测集之外有$\pi^{-1}C = T^{-1}\pi^{-1}C'$。

*第二部分，映射。* 空间$L^2(\mu)$是可分的：$X$是紧度量空间$K$的子集，空间$C(K)$是可分的（@cor:sw-separable），且在$L^2(\mu)$中稠密（@thm:rmk-cc-dense）。可分度量空间的子集也可分。所以$\mathcal{Y}$中有集合$A_1, A_2, \dots$，使得对每个$A \in \mathcal{Y}$和$\varepsilon > 0$，都有某个$i$满足$\mu(A \mathbin{\triangle} A_i) < \varepsilon$。设$T$是从$X_0$到$\mu(X_0) = 1$的双射，且逆映射可测。对$x \in X_0$，令
$$ \pi(x) = \big( 1_{A_i}(T^n x) \big)_{i \in \mathbb{N}, \, n \in \mathbb{Z}} \in Y = \{0, 1\}^{\mathbb{N} \times \mathbb{Z}} . $$ {#eq:edc-factor-map}
空间$Y$是可数个紧度量空间的乘积，所以是紧致度量空间。映射$S$（$(S\omega)_{i,n} = \omega_{i,n+1}$）是$Y$的同胚。$\pi$的每个坐标都可测，所以$\pi$可测。由$\pi T = S \pi$在$X_0$上的定义，$\nu = \pi_* \mu$在$S$下不变。

*第二部分，σ-代数。* $Y$的博雷尔集由集合$\{ \omega : \omega_{i,n} = 1 \}$生成，它们的原像是集合$T^{-n}A_i$。又有$T^{-1}\mathcal{Y} = \mathcal{Y}$模零测集，且$T$和$T^{-1}$都把零测集映为零测集。所以对每个$T^{-n}A_i$，只要$n \in \mathbb{Z}$，它与$\mathcal{Y}$中某个集合只差一个零测集。具有这个性质的集合构成σ-代数，因此模零测集有$\pi^{-1}\mathcal{C} \subseteq \mathcal{Y}$。

为证另一包含关系，令$A \in \mathcal{Y}$。选取$i_k$，使$\mu(A \mathbin{\triangle} A_{i_k}) < 2^{-k}$。由Borel–Cantelli引理，几乎所有$x$只属于其中有限多个差集。因此在零测集之外有$A = \limsup_k A_{i_k}$，且这个集合属于$\pi^{-1}\mathcal{C}$。
:::

::: proposition prop:edc-equivariance (条件期望与映射)
设$(X, \mathcal{B}, \mu, T)$是系统，可逆与否均可，且$f$可积。则
$$ \mathbb{E}[f \mid \mathcal{Y}] \circ T = \mathbb{E}[f \circ T \mid T^{-1}\mathcal{Y}] \quad \text{almost everywhere.} $$ {#eq:edc-pull}
若$\mathcal{Y}$不变，则$\mathbb{E}[f \mid \mathcal{Y}] \circ T = \mathbb{E}[f \circ T \mid \mathcal{Y}]$几乎处处成立。
:::

::: proof
设 $g = \mathbb{E}[f \mid \mathcal{Y}]$。函数 $g \circ T$在 $T^{-1}\mathcal{Y}$上可测。对于 $A \in \mathcal{Y}$，函数 $g \circ T$在 $T^{-1}A$上的积分是 $\int_A g \, d\mu = \int_A f \, d\mu$，这等于函数 $f \circ T$在 $T^{-1}A$上的积分。所以 $g \circ T$具有 $\mathbb{E}[f \circ T \mid T^{-1}\mathcal{Y}]$的两个性质。
:::

对于柯普曼算子 $U = U_T$，第二点结论是说：$U$与$L^2(\mu)$在$\mathcal{Y}$的函数上的投影可交换。@fig:edc-expectation 展示了这样的投影。

::: figure fig:edc-expectation {fig=n16-edc-expectation width=0.95 panels=2}
左图：单位正方形上的函数$f(x, y)$，沿五条竖直线展示。右图：它关于第一个坐标的σ-代数$\mathcal{Y}$的条件期望。在每条线上它只取一个值，即函数$f$在该线上的平均值。
:::

::: example ex:edc-one-side (包含关系并不足够)
设 $T$ 是以公平硬币测度定义在 $\{0, 1\}^{\mathbb{Z}}$ 上的平移，且 $\mathcal{Y}$ 由符号 $x_0, x_1, x_2, \dots$ 生成。则 $T^{-1}\mathcal{Y}$ 由更小的 σ-代数 $x_1, x_2, \dots$ 生成。$\mathcal{Y}$ 的因子是一侧平移，不可逆。考虑 $f(x) = x_{-1}$。该符号与 $\mathcal{Y}$ 独立，因此 $\mathbb{E}[f \mid \mathcal{Y}] \circ T = \frac12$。但 $f(Tx) = x_0$ 是 $\mathcal{Y}$ 可测的。因此 $\mathbb{E}[f \circ T \mid \mathcal{Y}] = x_0$，且 @prop:edc-equivariance 的第二项结论不成立。第一项结论成立：在已知 $x_1, x_2, \dots$ 的条件下，$x_0$ 的均值为 $\frac12$。
:::

::: check chk:edc-factors
1. 可逆标准系统的哪个因子属于$\mathcal{Y} = \{\emptyset, X\}$，哪个属于$\mathcal{Y} = \mathcal{B}$？
2. 对于倍增映射，$\mathcal{B}$是否在这个节的意义下是不变量？
3. 设$\mathcal{Y}$为$F(x, y) = (x + \alpha, y + x)$的第一个坐标的σ-代数。对$f(x, y) = \cos^2 2\pi y$，计算$\mathbb{E}[f \mid \mathcal{Y}] \circ F = \mathbb{E}[f \circ F \mid \mathcal{Y}]$两边的值。
:::
