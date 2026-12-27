---
title: 指数族
---

此处指数族的参数是以其自然形式出现的向量。

::: definition def:smod-exponential (自然形式的指数族)
设 $\mu$ 是定义在 $\mathcal{X}$ 上的 σ-有限测度，设 $T \colon \mathcal{X} \to \mathbb{R}^k$ 和 $h \colon \mathcal{X} \to [0, \infty)$ 为可测函数，设 $\int h \, d\mu > 0$。**自然参数空间**是
$$ \Xi = \Big\{ \eta \in \mathbb{R}^k : \int e^{\langle \eta, T \rangle} h \, d\mu < \infty \Big\} , \qquad A(\eta) = \ln \int e^{\langle \eta, T \rangle} h \, d\mu . $$ {#eq:smod-natural}
对于$\eta \in \Xi$，设$P_\eta$为具有密度$p_\eta(x) = \exp(\langle \eta, T(x) \rangle - A(\eta)) \, h(x)$的分布律。指数族是具有$\emptyset \ne \Xi_0 \subseteq \Xi$的模型$\{P_\eta : \eta \in \Xi_0\}$。

1. 如果$\Xi_0$有一个内点，且不存在$\langle a, T \rangle$（其中$a \ne 0$）几乎必然为常数，则其为**满秩指数族**。
2. 若$\Xi_0$是维度小于$k$的光滑曲线或曲面，且不在任何仿射超平面内，则称为**弯曲指数族**。
:::

由@thm:smod-factorization，$T$是充分的。所有$P_\eta$具有相同的零测集：$N$为零测集当且仅当$\int_N h \, d\mu = 0$。因此，“几乎必然”与$\eta$无关。对于样本量为$n$的情况，密度相乘，样本的密度为$\exp\big( \langle \eta, \sum_i T(x_i) \rangle - n A(\eta) \big) \prod_i h(x_i)$。这仍是指数族，具有相同的$\Xi$，统计量$\sum_i T(x_i)$以及对数归一化因子$n A$。

| 族 | $\eta$ | $T(x)$ | $A(\eta)$ | $\Xi$ |
|---|---|---|---|---|
| 二项式，$n$已知 | $\ln \frac{p}{1 - p}$ | $x$ | $n \ln(1 + e^\eta)$ | $\mathbb{R}$ |
| 泊松 | $\ln \lambda$ | $x$ | $e^\eta$ | $\mathbb{R}$ |
| 指数分布，速率 $b$ | $-b$ | $x$ | $-\ln(-\eta)$ | $(-\infty, 0)$ |
| $N(m, \sigma^2)$ | $\big( \frac{m}{\sigma^2}, -\frac{1}{2\sigma^2} \big)$ | $(x, x^2)$ | $-\frac{\eta_1^2}{4\eta_2} - \frac12 \ln(-2\eta_2)$ | $\mathbb{R} \times (-\infty, 0)$ |
| $N_k(m, \Sigma)$, $\Sigma$已知 | $\Sigma^{-1} m$ | $x$ | $\frac12 \langle \eta, \Sigma \eta \rangle$ | $\mathbb{R}^k$ |
| $k + 1$ 个格子，概率 $p_j$ | $\big( \ln \frac{p_j}{p_0} \big)_{j \le k}$ | $(\mathbf{1}\{x = j\})_{j \le k}$ | $\ln\big( 1 + \sum_j e^{\eta_j} \big)$ | $\mathbb{R}^k$ |
| 伽玛分布，形状 $a$，速率 $b$ | $(a, -b)$ | $(\ln x, x)$ | $\ln \Gamma(\eta_1) - \eta_1 \ln(-\eta_2)$ | $(0, \infty) \times (-\infty, 0)$ |

因子$h(x)$是二项分布的$\binom nx$，是泊松分布的$1/x!$，是$N(m, \sigma^2)$的$1/\sqrt{2\pi}$，是$N_k(m, \Sigma)$的$N_k(0, \Sigma)$的密度，是伽玛分布的$1/x$，是其余两种分布的$1$。

## 自然参数空间是凸的

::: proposition prop:smod-natural-space (凸性) {lean="none: Mathlib has ProbabilityTheory.convex_integrableExpSet only for one real parameter"}
集合$\Xi$及定义在其上的函数$A$是凸的。设$\eta \ne \eta'$在$\Xi$中且$0 < s < 1$。则$A(s \eta + (1 - s) \eta') = s A(\eta) + (1 - s) A(\eta')$成立当且仅当$\langle \eta - \eta', T \rangle$几乎必然为常数，而这一点成立当且仅当$P_\eta = P_{\eta'}$。
:::

::: proof
设 $u = e^{\langle \eta, T \rangle} h$ 和 $v = e^{\langle \eta', T \rangle} h$。用指数为 $\frac1s$ 和 $\frac{1}{1 - s}$ 的霍尔德不等式（@thm:lsp-holder）可得
$$ \int e^{\langle s\eta + (1 - s)\eta', T \rangle} h \, d\mu = \int u^s v^{1 - s} \, d\mu \le \Big( \int u \, d\mu \Big)^s \Big( \int v \, d\mu \Big)^{1 - s} < \infty . $$ {#eq:smod-holder}
取对数。当且仅当存在常数$c > 0$使$u = c v$几乎处处成立时取等号。在$h > 0$处，这表示$\langle \eta - \eta', T \rangle = \ln c$，同时也说明归一化密度$p_\eta$和$p_{\eta'}$一致。
:::

@fig:smod-natural-space展示了这样的空间。$N(\theta, \theta^2)$这一族（@ex:smod-normal-curve）具有$\eta = \big( \frac1\theta, -\frac{1}{2\theta^2} \big)$，因此其参数填满曲线$\eta_2 = -\frac12 \eta_1^2$上满足$\eta_1 > 0$的部分。它是一个弯曲族。

::: figure fig:smod-natural-space {fig=p7-smod-natural-space width=0.9 panels=2}
(a) 伽玛族的空间$\Xi$是开象限。其中的点是速率为$1$的指数分布（$\eta = (1, -1)$），以及形状为$3$、速率为$2$的伽玛分布。(b) 正态族的空间$\Xi$是开下半平面。曲线上是分布$N(\theta, \theta^2)$，其中有点位于$\theta = 1$和$\theta = \frac12$处。
:::

## 由对数归一化量求均值和协方差

::: theorem thm:smod-cumulants (对数归一化因子) {lean="none: Mathlib has ProbabilityTheory.analyticAt_cgf only for one real parameter"}
设$\Xi$具有非空内部$\Xi^\circ$。

1. 在$\Xi^\circ$上，函数$A$的所有阶偏导数都连续。在$P_\eta$下，当$\eta \in \Xi^\circ$时，$T$的所有矩都是有限的，且
$$ \nabla A(\eta) = E_\eta T , \qquad \nabla^2 A(\eta) = \operatorname{Cov}_\eta T . $$ {#eq:smod-cumulants}
2. 函数$A$在$\Xi$上严格凸，当且仅当不存在$\langle a, T \rangle$满足$a \ne 0$且几乎必然为常数。
3. 在这种情况下，**均值图** $\eta \mapsto E_\eta T$在 $\Xi^\circ$上是一对一的，其像集是开集，且其反函数是连续可微的。
:::

::: proof
1. 设 $F(\eta) = \int e^{\langle \eta, T \rangle} h \, d\mu$。固定 $\eta_0 \in \Xi^\circ$ 和 $\varepsilon > 0$，使得对每个由 $2^k$ 个符号组成的向量 $\sigma$，都有 $\eta_0 + 2\varepsilon\sigma \in \Xi$。设 $T^\beta = T_1^{\beta_1} \cdots T_k^{\beta_k}$，设 $\lVert t \rVert_1 = \sum_i \lvert t_i \rvert$，且向量 $\eta - \eta_0$ 的任一坐标大小不超过 $\varepsilon$。则 $\langle \eta - \eta_0, T \rangle \le \varepsilon \lVert T \rVert_1$。以常数 $C_\beta$
$$ \lvert T^\beta \rvert \, e^{\langle \eta, T \rangle} \le C_\beta \, e^{\langle \eta_0, T \rangle + 2\varepsilon \lVert T \rVert_1} \le C_\beta \sum_\sigma e^{\langle \eta_0 + 2\varepsilon\sigma, T \rangle} . $$ {#eq:smod-envelope}
右边乘以$h$是可积的，且与$\eta$无关。由@thm:mct-parameter-derivative，逐次对$\partial^\beta F(\eta) = \int T^\beta e^{\langle \eta, T \rangle} h \, d\mu$在$\eta_0$附近求偏导数。由控制收敛定理，其在$\eta$处连续。现在$A = \ln F$和$F > 0$。所以$\partial_i A = \partial_i F / F = E_\eta T_i$，并且
$$ \partial_i \partial_j A = \frac{\partial_i \partial_j F}{F} - \frac{\partial_i F}{F} \cdot \frac{\partial_j F}{F} = E_\eta (T_i T_j) - E_\eta T_i \, E_\eta T_j . $$

2. 如果$\langle a, T \rangle$不是常数，则@prop:smod-natural-space排除了$\Xi$中任意两点之间的相等关系。如果$\langle a, T \rangle$是常数，取$\eta \in \Xi^\circ$和$\eta' = \eta + \varepsilon a \in \Xi$。则$A$在从$\eta$到$\eta'$的线段上是仿射的。

3. 设$\eta \ne \eta'$在$\Xi^\circ$中。函数$g(s) = A(\eta' + s(\eta - \eta'))$在$[0, 1]$上可导且严格凸，因此$g'(1) > g'(0)$。这表示
$$ \langle \eta - \eta', \, \nabla A(\eta) - \nabla A(\eta') \rangle > 0 , $$
均值映射是一一对应的。它的导数是$\operatorname{Cov}_\eta T$。对于$a \ne 0$，我们有$\langle a, (\operatorname{Cov}_\eta T) a \rangle = \operatorname{Var}_\eta \langle a, T \rangle > 0$，因此矩阵是可逆的。由@thm:inverse-function可知，像集在每一点附近都包含一个球，且反函数属于$C^1$类。
:::

::: example ex:smod-gamma (伽马族)
从表$A(\eta) = \ln \Gamma(\eta_1) - \eta_1 \ln(-\eta_2)$可知。所以
$$ E X = \partial_2 A = -\frac{\eta_1}{\eta_2} = \frac{a}{b} , \quad \operatorname{Var} X = \partial_2^2 A = \frac{\eta_1}{\eta_2^2} = \frac{a}{b^2} , \quad \operatorname{Cov}(\ln X, X) = \partial_1 \partial_2 A = -\frac{1}{\eta_2} = \frac1b . $$
:::

::: example ex:smod-truncated (泊松分布不含取值0的情况)
一个探测器只记录至少有一个粒子的秒，其计数满足$P(x) = \frac{1}{e^\lambda - 1} \frac{\lambda^x}{x!}$，其中$x \ge 1$。取$\eta = \ln \lambda$时，这是指数族，具有$T(x) = x$、$\Xi = \mathbb{R}$ 和
$$ A(\eta) = \ln\big( e^{e^\eta} - 1 \big) , \qquad A'(\eta) = \frac{\lambda}{1 - e^{-\lambda}} , \qquad A''(\eta) = A'(\eta) \, \big( 1 + \lambda - A'(\eta) \big) . $$ {#eq:smod-truncated}
@fig:smod-mean-map展示了$A$以及均值映射。均值映射的像为$(1, \infty)$。
:::

::: figure fig:smod-mean-map {fig=p7-smod-mean-map width=0.9 panels=2}
没有取值$0$的泊松族。（a）函数$A$及其在$\eta = 0.8027$处的切线。切线的斜率为$2.5$。（b）均值映射$A'$从$1$增加到$\infty$，因此每个大于$1$的均值都属于唯一的$\eta$。虚线读出均值$2.5$对应的$\eta$值。
:::

::: check chk:smod-exponential
1. 从表中查出二项分布的$\operatorname{Var} X$。
2. 写出分布$N(\theta, 1)$，其中$\theta \in \mathbb{R}$，并取$T(x) = (x, 2x)$。这种形式是满秩的吗？映射$\eta \mapsto P_\eta$会怎样？
3. 为何@thm:smod-cumulants的第3部分提到$\Xi^\circ$而非$\Xi$？
:::
