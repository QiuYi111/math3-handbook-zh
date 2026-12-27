---
title: 良好分数处的小值
---

计划的第2步比较$P$在有理点处导数的两个界。上界来自在$(\alpha, \dots, \alpha)$处的指数和好的分数，下界来自分母。Liouville 的证明是最小情形：$m = 1$和$P = f$。

## 度数的平衡

一个泰勒项包含因子$\lvert\alpha - p_h/q_h\rvert^{j_h} < q_h^{-(2+\varepsilon)j_h}$。如果所有$q_h^{d_h}$都近似等于某个数$Q$，那么权重为$w$的项约等于$Q^{-(2+\varepsilon)w}$，该值的分母是$\prod_hq_h^{d_h}$，约为$Q^m$。因此必须选择适当的度数以使
$$ d_1\log q_1 \approx d_2\log q_2 \approx \dots \approx d_m\log q_m . $$ {#eq:drot-balance}
@fig:drot-degrees将这些乘积画成面积大致相等的矩形。

::: figure fig:drot-degrees {fig=t8-drot-degrees width=0.85}
宽为$\log q_h$、高为$d_h$的矩形，对应$m = 4$。面积$d_h\log q_h$相差一个因子$1 + \eta$。虚线矩形的面积为$(1 + \eta)d_1\log q_1$。
:::

## 该命题

我们如前所述固定$\alpha$，其中$c = 4(1 + H(f))$来自@prop:drot-polynomial，并设定$C_1 = 16c\max(1, \lvert\alpha\rvert)$。这个数仅依赖于$\alpha$。

::: proposition prop:drot-index-at-fractions (好分数处的指标) {lean="none: for this chapter only"}
设$P \in \mathbb{Z}[x_1, \dots, x_m]$在$x_h$中的次数不超过$d_h$，满足$H(P) \leq c^{d_1+\dots+d_m}$，且在点$(\alpha, \dots, \alpha)$处的指标至少为$t$。设$\varepsilon > 0$和$\eta > 0$。设$p_1/q_1, \dots, p_m/q_m$为一组分数，其中整数$p_h$和整数$q_h \geq 1$满足

1. 对每个$h$，都有$\lvert\alpha - p_h/q_h\rvert < q_h^{-2-\varepsilon}$；
2. 对每个$h$，都有$q_h \geq q_1$和$q_1^{d_1} \leq q_h^{d_h} \leq q_1^{(1+\eta)d_1}$；
3. $q_1^\eta \geq C_1$.

那么在相同权重下，$P$在$r = (p_1/q_1, \dots, p_m/q_m)$处的指标至少为$t - \frac{m(1 + \eta)^2}{2 + \varepsilon}$。
:::

::: proof
设$Q = q_1^{d_1}$，$D = d_1 + \dots + d_m$。由假设3得$q_1 \geq C_1 > 1$，所以$Q > 1$。设$J$的权重为$w \leq t - \frac{m(1 + \eta)^2}{2 + \varepsilon}$。我们证明$\partial_JP(r) = 0$。那么，在$r$处每个非零泰勒系数的权重都更大，结论成立。设$R = \partial_JP$。

*次数。* 根据假设2，$d_h\log q_h \leq (1 + \eta)d_1\log q_1$和$q_h \geq q_1$，所以$d_h \leq (1 + \eta)d_1$和$D \leq m(1 + \eta)d_1$。再结合假设3，
$$ C_1^D \leq C_1^{m(1+\eta)d_1} \leq q_1^{\eta m(1+\eta)d_1} = Q^{\eta m(1+\eta)} . $$ {#eq:drot-c-power}

*上界。* 将 $R$ 在 $a = (\alpha, \dots, \alpha)$ 处按 @eq:drot-taylor 展开：
$$ R(r) = \sum_I\partial_IR(a)\,\prod_{h=1}^m\Bigl(\frac{p_h}{q_h} - \alpha\Bigr)^{i_h} . $$
求和遍历盒子中的点$I$，这样的点至多有$N \leq 2^D$个。根据@prop:drot-index-rules的规则3，$\operatorname{ind}R \geq t - w$，所以只有权重至少为$t - w$的$I$才给出非零项。对于这些项，由假设1和假设2，
$$ \prod_h\Bigl\lvert\frac{p_h}{q_h} - \alpha\Bigr\rvert^{i_h} < \prod_hq_h^{-(2+\varepsilon)i_h} \leq \prod_hQ^{-(2+\varepsilon)i_h/d_h} \leq Q^{-(2+\varepsilon)(t-w)} , $$
由于$q_h \geq Q^{1/d_h}$和$t - w \geq 0$。多项式$\partial_IR = \partial_I\partial_JP$最多有$2^D$个单项式，其系数至多为$4^DH(P) \leq (4c)^D$，由@eq:drot-divided-monomial的第二个结论两次使用可得。每个单项式在$a$处的值至多为$\max(1, \lvert\alpha\rvert)^D$。所以
$$ \lvert R(r)\rvert \leq 2^D \cdot 2^D(4c)^D\max(1, \lvert\alpha\rvert)^D\,Q^{-(2+\varepsilon)(t-w)} = C_1^DQ^{-(2+\varepsilon)(t-w)} . $$

*下界。* 多项式 $R$ 的系数为整数，且在 $x_h$ 中的次数至多为 $d_h$。因此 $q_1^{d_1}\cdots q_m^{d_m}R(r)$ 是一个整数。若 $R(r) \neq 0$，则由假设2得 $\lvert R(r)\rvert \geq \prod_hq_h^{-d_h} \geq Q^{-m(1+\eta)}$。

*比较。* 如果 $R(r) \neq 0$，则泰勒级数中的至少一项不是 $0$，因此上界是严格的。两个边界与 @eq:drot-c-power 给出 $Q^{-m(1+\eta)} < Q^{\eta m(1+\eta) - (2+\varepsilon)(t-w)}$。由于 $Q > 1$，这说明了 $(2 + \varepsilon)(t - w) < m(1 + \eta) + \eta m(1 + \eta) = m(1 + \eta)^2$，与 $w$ 的选择相矛盾。所以 $R(r) = 0$。
:::

## 该命题给出了什么

将辅助多项式代入其中。若$t = (\frac12 - \eta)m$，则$r$处的索引至少为
$$ m\Bigl(\frac12 - \eta - \frac{(1 + \eta)^2}{2 + \varepsilon}\Bigr) . $$ {#eq:drot-gamma}
当$\eta$很小时，括号约为$\frac12 - \frac1{2+\varepsilon} = \frac\varepsilon{2(2 + \varepsilon)} > 0$。所以有理点处的指标至少为$m$的一个固定正倍数。指数$2$是括号改变符号的地方。取指数$\tau$的分数时，每单位指标对应一个因子$Q^{-\tau}$；此时在$(\alpha, \dots, \alpha)$处的指标约为$\frac m2$，分母消耗$Q^m$。两者在$\tau\frac m2 = m$处相等，解得$\tau = 2$。

::: check chk:drot-small-value
1. 取 $m = 1$ 和 $P = f$。为什么得到 $f(p/q) \neq 0$？证明的下界说明了什么？
2. 设 $m = 3$, $q_1 = 10$, $d_1 = 12$。哪些 $d_2$ 和 $d_3$ 满足假设 2，以 $\eta = \frac16$ 为条件，对 $q_2 = 10^4$ 和 $q_3 = 10^{12}$ 成立？
3. 求 @eq:drot-gamma 对 $\varepsilon = 1$ 和 $\eta = \frac1{12}$ 的括号。
:::
