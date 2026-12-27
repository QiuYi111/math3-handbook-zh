---
title: 在$H^1$与$L^2$之间
---

设线性算子在$L^2$上有界，并从$H^1$映射到$L^1$。它在$L^p$上对于$1 < p < 2$是否有界？第二章的定理并未说明这一点，因为这些定理需要在整个$L^1$上有界。

::: theorem thm:hhs-interpolation ($H^1$与$L^2$之间的插值) {lean="none: new; Mathlib has no Hardy spaces of functions on the space"}
设$T$是$L^2(\mathbb{R}^n)$上的线性算子，对$f \in L^2$有$\lVert Tf \rVert_2 \le A_2 \lVert f \rVert_2$，对$f \in L^2 \cap H^1$有$\lVert Tf \rVert_1 \le A_1 \lVert f \rVert_{H^1}$，其中$A_1, A_2 > 0$。则对$1 < p < 2$，
$$ \lVert Tf \rVert_p \le C \, A_1^{2/p - 1} \, A_2^{2 - 2/p} \, \lVert f \rVert_p \qquad (f \in L^2 \cap L^p) $$ {#eq:hhs-interpolation}
其中$C$只依赖于$n$和$p$。因此，$T$在$L^p(\mathbb{R}^n)$上恰有一个连续延拓。
:::

如第4章一样，我们在每个高度$\alpha$处把$f$分成均值均为$0$的两部分$g$和$b$，但这里估计的是$b$在$H^1$中的范数。如果我们按$|f|^q$的均值选取立方体，那么$b$的各部分是$L^q$原子的倍数，并满足$q > 1$。

::: proof
设$q = \frac{1 + p}{2}$，于是$1 < q < p$，设$Nf = (M_d (|f|^q))^{1/q}$，其中$M_d$是二进制极大函数。由于$|f|^q \in L^{p/q}$，由@eq:hmx-dyadic-lp可得$\lVert Nf \rVert_p \le C \lVert f \rVert_p$。设$\beta > 0$；我们最后再选取它。

*高度$\alpha$处的部分。* 设$Q_1, Q_2, \dots$是满足$|f|^q$在其中的均值大于$(\beta \alpha)^q$的极大二进制立方体。由霍尔德不等式，$Q$上的均值至多为$|Q|^{-q/p} \lVert f \rVert_p^q$，所以这类立方体的边长有界，极大立方体存在。它们互不相交，其并集为$\{Nf > \beta \alpha\}$。$Q_k$的父立方体上的均值至多为$(\beta \alpha)^q$，所以$Q_k$上的均值至多为$2^n (\beta \alpha)^q$。设$b_k = (f - f_{Q_k}) \, 1_{Q_k}$，$b = \sum_k b_k$，$g = f - b$。则$\int b_k = 0$，且$\big( \frac{1}{|Q_k|} \int |b_k|^q \big)^{1/q} \le 2 \cdot 2^{n/q} \beta \alpha$。因此，$b_k$是$Q_k$上的一个$L^q$原子的$2^{n+1} \beta \alpha |Q_k|$倍，并且由@prop:hhs-l2-atoms
$$ \lVert b \rVert_{H^1} \le C \beta \alpha \sum_k |Q_k| = C \beta \alpha \, |\{Nf > \beta \alpha\}| . $$ {#eq:hhs-bad-norm}
我们也有 $\lVert b \rVert_2 \le 2 \lVert f \rVert_2$，所以 $b$ 和 $g$ 在 $L^2$ 中。在 $\{Nf > \beta \alpha\}$ 上有 $|g| \le 2^n \beta \alpha$，其他地方 $g = f$ 和 $|f| \le Nf \le \beta \alpha$ 几乎处处成立。

*对全部高度求和。* 由于$\{|Tf| > \alpha\}$包含于$\{|Tg| > \frac\alpha2\} \cup \{|Tb| > \frac\alpha2\}$，由马尔可夫不等式和两个假设可得
$$ |\{|Tf| > \alpha\}| \le \frac{4 A_2^2}{\alpha^2} \int_{\{Nf \le \beta \alpha\}} |f|^2 \, dx + C \big( A_2^2 \beta^2 + A_1 \beta \big) \, |\{Nf > \beta \alpha\}| . $$
乘以$p \alpha^{p-1}$并在$\alpha$上积分（@eq:hmx-layer-cake）。在第一项中，由托内利定理得到$\alpha \ge Nf / \beta$上的积分，由于$p < 2$，该积分收敛：
$$ \int |f|^2 \int_{Nf / \beta}^\infty p \alpha^{p-3} \, d\alpha \, dx = \frac{p}{2 - p} \, \beta^{2-p} \int |f|^2 (Nf)^{p-2} \, dx \le \frac{p}{2 - p} \, \beta^{2-p} \, \lVert Nf \rVert_p^p . $$
$p \alpha^{p-1} |\{Nf > \beta \alpha\}|$的积分是$\beta^{-p} \lVert Nf \rVert_p^p$。合起来得$\lVert Tf \rVert_p^p \le C (A_2^2 \, \beta^{2-p} + A_1 \, \beta^{1-p}) \lVert f \rVert_p^p$。当$\beta = A_1 / A_2^2$时，两项都是$A_1^{2-p} A_2^{2p-2}$。取$p$次方根。
:::

在@fig:hhs-chart中，$H^1$代替了$L^1$，正如在@thm:hbm-interpolation中 BMO 代替了$L^\infty$。

::: figure fig:hhs-chart {fig=n13-hhs-chart width=0.95}
坐标轴上的各空格以$\frac1p$标记：BMO 在$0$，当$0 < \frac1p < 1$时为$L^p$，$H^1$在$1$，以及$H^p$在右边，且有$p < 1$。轴下的数字表示，当$n = 1$时，其原子必须具有$0$个矩。
:::

## 小于1的指数

当$0 < p < 1$时，用分布定义$H^p(\mathbb{R}^n)$。它由满足$M_\Phi f \in L^p$的$f \in \mathcal{S}'(\mathbb{R}^n)$构成，其中$\Phi$是满足$\int \Phi = 1$的一个施瓦茨函数。所有$\Phi$都给出同一个空间[@feffermanstein1972]。在$Q$上的一个$H^p$原子，在$Q$之外为$0$，并满足
$$ |a| \le |Q|^{-1/p} , \qquad \int x^\gamma \, a(x) \, dx = 0 \quad \text{for } |\gamma| \le n \Big( \frac1p - 1 \Big) . $$ {#eq:hhs-p-atoms}
每一个$f \in H^p$都是分布意义下的原子之和$\sum_j c_j a_j$，$\big( \sum_j |c_j|^p \big)^{1/p}$的下确界等价于$\lVert M_\Phi f \rVert_p$[@coifman1974; @latter1978]。

若$a$直到$m$阶的矩为$0$，则由泰勒公式，当$|x|$较大时，$M_\Phi a(x) \le C |x|^{-n-m-1}$成立；若$m + 1 > n(\frac1p - 1)$，则该界在无穷远处属于$L^p$。

::: check chk:hhs-interpolation
1. 为什么证明中用$|f|^q$且$q > 1$，而不用$|f|$？
2. 在直线上，一个$H^{1/2}$原子有多少个矩为$0$？在平面上，一个$H^{1/2}$原子又有多少个？
3. @eq:hhs-interpolation为$T = I$提供了怎样的界？
:::
