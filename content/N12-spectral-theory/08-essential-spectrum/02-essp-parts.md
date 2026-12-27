---
title: 离散谱与本质谱
---

本节中$A$在$\mathcal{H}$上是自伴的，其投影值测度为$E$，且$\lambda$为实数。

::: definition def:essp-discrete (离散谱)
**离散谱** $\sigma_d(A)$是$\sigma(A)$中孤立点且为有限重特征值的集合。
:::

::: definition def:essp-essential (本质谱)
$A$ 的**本质谱**是 $\sigma_{ess}(A) = \sigma(A) \setminus \sigma_d(A)$。
:::

因此 $\lambda \in \sigma_{ess}(A)$ 的条件是：$\lambda$ 是谱中其他点的极限点，或者是无限重数的孤立特征值。谱投影决定是哪种情形。

::: proposition prop:essp-characterization (本质谱与谱投影)
1. $\lambda \in \sigma_d(A)$ 当且仅当 $\lambda \in \sigma(A)$，且对某个 $\varepsilon > 0$，$E((\lambda - \varepsilon, \lambda + \varepsilon))$ 的秩有限。
2. $\lambda \in \sigma_{ess}(A)$ 当且仅当对每一个 $\varepsilon > 0$，$E((\lambda - \varepsilon, \lambda + \varepsilon))$ 的秩为无穷。
3. $\sigma_{ess}(A)$是闭集，且$\sigma_d(A)$的每一个极限点都在$\sigma_{ess}(A)$中。
:::

证明是@exr:essp-characterization。它用到 @prop:spub-spectrum-support 的第1部分：该部分说明 $\lambda \notin \sigma(A)$ 当且仅当对某个 $\varepsilon > 0$ 有 $E((\lambda - \varepsilon, \lambda + \varepsilon)) = 0$；还用到第2部分：该部分说明 $E(\{\lambda\})$ 是到 $\ker(A - \lambda)$ 上的投影。该命题的第2部分表明：若 $\dim \mathcal{H} < \infty$，则 $\sigma_{ess}(A) = \emptyset$；并且单位等价的算子有相同的本质谱。

::: example ex:essp-parts (三种谱)
*对角算子。* 设 $A e_n = \lambda_n e_n$，其中 $(e_n)$ 是 $\ell^2$ 的标准正交基，$(\lambda_n)$ 是有界实数列。则 $E(\Omega)$ 是到由满足 $\lambda_n \in \Omega$ 的 $e_n$ 张成的子空间上的投影（@ex:spub-diagonal）。当 $\lambda_n = 1/n$ 时，任意包含 $0$ 的区间都包含无穷多个 $\lambda_n$，而区间 $(\frac1n - \varepsilon, \frac1n + \varepsilon)$（其中 $\varepsilon < \frac1n - \frac{1}{n + 1}$）只包含一个 $\lambda_n$。所以 $\sigma_d(A) = \{ 1/n : n \ge 1 \}$ 和 $\sigma_{ess}(A) = \{0\}$，尽管 $0$ 不是特征值。

拉普拉斯算子$\sigma(H_0) = [0, \infty)$没有孤立点，因此$\sigma_{ess}(H_0) = [0, \infty)$和$\sigma_d(H_0) = \emptyset$。

*简谐振子。*$-\frac{d^2}{dx^2} + x^2$具有简单特征值$2n + 1$，没有其他谱（@ex:sadj-oscillator）。这些特征值是孤立的，所以$\sigma_d$就是整个谱，并且$\sigma_{ess} = \emptyset$。
:::

@fig:essp-parts展示了一个包含所有情况的谱。位于谱区间内的特征值属于$\sigma_{ess}$，即使它是单特征值也不例外。

::: figure fig:essp-parts {fig=n12-essp-parts width=0.95}
$A = A_1 \oplus A_2 \oplus A_3$在实轴上的谱。$A_1$可对角化，特征值为$-3$、$-2$和$-\frac1n$，分别对应$n \ge 2$；$A_2 = M_x$作用在$L^2(1, 2)$上；$A_3$是$3 I$倍恒等算子，作用在$\ell^2$上。点标出了$\sigma_d(A)$，即$-3$、$-2$和$-\frac1n$这三个点。粗线标出了$\sigma_{ess}(A) = \{0\} \cup [1, 2] \cup \{3\}$：一个极限点、一个区间，以及一个无穷重特征值。
:::

::: check chk:essp-parts
1. 求当特征值$-2$的重数为$5$时，$A_1$的$\sigma_d$和$\sigma_{ess}$。
2. 设$A$具有紧预解式，且$\dim \mathcal{H} = \infty$。用@thm:spub-compact-resolvent证明$\sigma_{ess}(A) = \emptyset$。
:::
