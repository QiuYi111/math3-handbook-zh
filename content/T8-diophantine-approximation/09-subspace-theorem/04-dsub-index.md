---
title: 辅助多项式
---

以下始终有：$L_1, \dots, L_n$是具有实代数系数的独立形式，$K$是这些系数的域，$d = [K : \mathbb{Q}]$，$c \in \mathbb{R}^n$满足$\sum c_i = 0$和$\lvert c_i\rvert \leq 1$，且$0 < \delta \leq 1$。

## 沿超平面的指数

设$X_h = (X_{h1}, \dots, X_{hn})$，其中$h = 1, \dots, m$，并设$P$是关于全部$mn$个变量的多项式。如果它在每个块$X_h$中关于$r_h$都是齐次的，就称它是*次数为$r = (r_1, \dots, r_m)$的多齐次多项式*。设$S_h \subset \mathbb{R}^n$是过$0$的超平面，且$w_h \notin S_h$。展开
$$ P(s_1 + t_1w_1, \dots, s_m + t_mw_m) = \sum_jF_j(s)\,t_1^{j_1}\cdots t_m^{j_m} \qquad (s_h \in S_h) . $$ {#eq:dsub-expansion}

::: definition def:dsub-index-planes (沿超平面的指数) {lean="none: Mathlib has no index of a polynomial"}
$P \neq 0$沿$S = S_1 \times \dots \times S_m$的*指数*，是满足$F_j \neq 0$在$S$上的$j$中最小的权重$j_1/r_1 + \dots + j_m/r_m$。
:::

指数不依赖于$w_h$：把$w_h$换成$aw_h + s'_h$，其中$a \neq 0$且$s'_h \in S_h$，展开式就变为$F_j(s + ts')\,(at)^j$这些项。当$n = 2$时，超平面是直线，这个指数就是第8章中有理点（@def:drot-index）处的指数。

## 计数

我们用$P$这些形式来写。乘积$\prod_h\prod_iL_i(X_h)^{j_{hi}}$（其中$\sum_ij_{hi} = r_h$）构成了次数为$r$的多齐次多项式的一组基，所以
$$ P = \sum_Ja_J\prod_{h=1}^m\prod_{i=1}^nL_i(X_h)^{j_{hi}} , \qquad J = (j_{hi}) . $$ {#eq:dsub-in-forms}
设 $Q_1, \dots, Q_m \geq 1$, $E_h = r_h\log Q_h$, $\Lambda = \min_hE_h$, 且对所有 $h$有 $\beta_h = E_h/\Lambda \leq \rho$。设 $\beta = \sum\beta_h$, 所以 $\beta \geq m$, 和
$$ T_i(J) = \sum_{h=1}^m\beta_h\Bigl(\frac{j_{hi}}{r_h} - \frac1n\Bigr) . $$
若$\lvert L_i(x_h)\rvert \leq Q_h^{c_i}$对所有$h$和$i$成立，则项$J$在$(x_1, \dots, x_m)$处的值至多为$\prod_hQ_h^{\sum_ic_ij_{hi}} = \exp(\Lambda\sum_ic_iT_i(J))$，因为$\sum_ic_i = 0$。少数$J$具有较大的$\lvert T_i(J)\rvert$，切比雪夫不等式足以证明这一点。

任取$J$，在所有$J$上均匀分布，使得各个块相互独立。对于固定的$i$，$j_{hi}$的均值由对称性为$r_h/n$，因此$Y_h = \beta_h(j_{hi}/r_h - \frac1n)$的均值为$0$。其取值位于长度为$\beta_h$的区间内，最多偏离中心$\beta_h/2$，故其方差至多为$\beta_h^2/4$。由于$T_i = \sum_hY_h$，$T_i$的方差至多为$\frac14\sum\beta_h^2 \leq \frac14\rho\beta$。结合$\beta \geq m$，可得每种形式的$L_i$。
$$ \operatorname{P}(\lvert T_i(J)\rvert > \varepsilon\beta) \leq \frac{\rho\beta}{4\varepsilon^2\beta^2} \leq \frac\rho{4\varepsilon^2m} . $$ {#eq:dsub-count}
Hoeffding 不等式 [@hoeffding1963] 是@lem:drot-counting中界的一般情形。它给出指数级小的份额，但我们不需要它。

## 多项式

::: proposition prop:dsub-polynomial (辅助的多项式) {lean="none: Mathlib has no Siegel lemma over a number field"}
设 $\varepsilon > 0$ 和 $nd\rho \leq 2\varepsilon^2m$。存在一个仅依赖于形式的数 $C \geq 1$，以及一个具有整数系数、多齐次次数为 $r$ 的多项式 $P \neq 0$，使得

1. 对每个$J$，若存在某个$i$使$\lvert T_i(J)\rvert > \varepsilon\beta$，则$a_J = 0$；
2. $H(P) \leq C^{r_1 + \dots + r_m}$ 和 $\lvert a_J\rvert \leq C^{r_1 + \dots + r_m}$ 对所有 $J$ 成立。
:::

::: proof
未知数是$P$的系数，每个单项式一个。它们的个数是$N = \prod_h\binom{r_h + n - 1}{n - 1}$，也就是$J$的个数，和$N \leq 2^{n(r_1 + \dots + r_m)}$相同。条件是$a_J = 0$针对那些坏的$J$。由@eq:dsub-count可知，对每种$n$形式，这样的数量最多为$\rho N/(4\varepsilon^2m)$，因此总共最多为$N/(2d)$。

设$\mu_{ki}$为$M^{-1}$的元素，$b \geq 1$为一个整数，使得所有$b\mu_{ki}$均为代数整数。系数$a_J$是$\prod Y_{hi}^{j_{hi}}$在$P$中于$X_{hk} = \sum_i\mu_{ki}Y_{hi}$处的系数。$P$的一个单项式变为$\sum r_h$个$n$项的和的乘积。因此，$b^{\sum r_h}a_J$是$P$的系数的线性形式，其系数位于$K$的整数环中，且其共轭值至多为$A^{\sum r_h}$，其中$A = nb\max\lvert\sigma(\mu_{ki})\rvert$遍历所有共轭$\sigma$。

该方程组有$N$个未知数和$M' \leq N/(2d)$个方程，所以$dM' \leq N/2$且$dM'/(N - dM') \leq 1$。在$K$上的 Siegel 引理（@cor:dgsc-siegel-number-field）给出不全为$0$的整数系数，并满足$H(P) \leq c_KNA^{\sum r_h} \leq (c_K2^nA)^{\sum r_h}$。同样的展开也给出每个$\lvert a_J\rvert$的界$N\,(n\max\lvert\mu_{ki}\rvert)^{\sum r_h}H(P)$。取两个常数中较大的一个作为$C$。
:::

## 在平面上为零

::: lemma lem:dsub-vanishing (这个多项式在平面上为零。) {lean="none: Mathlib has no index of a polynomial"}
设$\varepsilon = \delta/(4n)$，设$P$如@prop:dsub-polynomial所述，且$\theta = \delta m/(8\rho)$。对每个$h$，设$\lambda_{n-1}(Q_h) \leq Q_h^{-\delta}$为体$\Pi_c(Q_h)$的对应值，并设$S_h$是由取到前$n - 1$个极小值的向量$v_{h1}, \dots, v_{h,n-1}$张成的空间。存在一个数$C'$，它只依赖于这些形式和$\delta$，使得若对所有$h$都有$C' < Q_1 \leq Q_h$，则$P$沿$S_1 \times \dots \times S_m$的指数至少为$\theta$。
:::

::: proof
对于每一个$h$，选取一个标准基向量$w_h \notin S_h$。将$X_h = \sum_ky_{hk}v_{hk} + t_hw_h$放入@eq:dsub-expansion中。结果$G(y, t)$的系数均为整数，且在坐标$y$中，$t^j$的系数为$F_j$。我们证明了$G$在$t^j$处、权重低于$\theta$的所有系数均小于$1$，因此它是$0$。

写出$L_i(X_h) = Q_h^{c_i}(\sum_ky_{hk}u_{hik} + t_hz_{hi})$。然后由$v_{hk}$的选择得到$\lvert u_{hik}\rvert \leq Q_h^{-\delta}$，且$\lvert z_{hi}\rvert \leq A'Q_h$成立，其中$A'$为常数，因为$\lvert c_i\rvert \leq 1$。将$J$在@eq:dsub-in-forms中的展开项展开。其在$y^\mu t^j$上的系数至多为
$$ (nA')^{\sum r_h}\exp\Bigl(\Lambda\sum_ic_iT_i(J)\Bigr)\prod_hQ_h^{-\delta r_h}\prod_hQ_h^{2j_h} . $$
第一个因子之后的三个因子分别至多为$e^{\Lambda n\varepsilon\beta}$、$e^{-\Lambda\delta\beta}$和$e^{2\Lambda\rho\theta}$，因为$a_J \neq 0$只对好的$J$成立，$\sum_hE_h = \Lambda\beta$，且$\sum_hj_hE_h/r_h \leq \rho\Lambda\sum j_h/r_h < \rho\Lambda\theta$。这里$n\varepsilon\beta = \frac{\delta\beta}4$和$2\rho\theta = \frac{\delta m}4 \leq \frac{\delta\beta}4$。因此乘积至多为$e^{-\Lambda\delta\beta/2} = \prod_hQ_h^{-\delta r_h/2}$。

共有$N \leq 2^{n\sum r_h}$项，且$\lvert a_J\rvert \leq C^{\sum r_h}$。因此$G$的系数至多为$(2^nCnA')^{\sum r_h}\,Q_1^{-\delta\sum r_h/2}$。当$Q_1 > C' = (2^nCnA')^{2/\delta}$时，它小于$1$。
:::

::: check chk:dsub-index
1. 对于$n = 2$、$m = 1$和$L_1 = x_1$，$L_2 = x_2$，哪些$J$对$\varepsilon = \frac14$和$r_1 = 8$是不好的？
2. 为什么$G$的系数可以用$Q_1$的幂来界定，而不涉及其他$Q_h$？
3. 兰兰的@lem:dsub-vanishing的证明中，哪里用到了$\lambda_{n-1}(Q_h) \leq Q_h^{-\delta}$，而不只是$\lambda_1(Q_h) \leq Q_h^{-\delta}$？
:::
