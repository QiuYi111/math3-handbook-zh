---
title: 随机符号
---

我们需要在一个具体的测度空间上定义一系列独立的符号。设$d_j(t) \in \{0, 1\}$为$t \in [0, 1)$的二进制数字，因此$t = \sum_{j \ge 1} d_j(t) 2^{-j}$具有无穷多个数字$0$。

::: definition def:hlp-rademacher (拉德马赫函数) {lean="none: Mathlib has independent signs in probability but not these functions"}
**Rademacher函数**是$r_j(t) = (-1)^{d_j(t)}$用于$0 \le t < 1$和$j \ge 1$。
:::

所以$r_j$在每个长度为$2^{1-j}$的二进制区间的第一半上等于$1$，在第二半上等于$-1$。@fig:hlp-rademacher展示了前四项。由@thm:fub-binary-digits可知，它们相互独立，且每一项取值$1$和$-1$的测度均为$\frac12$。因此对于$j_1 < \dots < j_m$、$m \ge 1$，$r_{j_1} \cdots r_{j_m}$的积分是各积分的乘积，即$0$。特别地，$r_j$在$L^2(0, 1)$中是正交归一的。

::: figure fig:hlp-rademacher {fig=n13-hlp-rademacher width=0.95}
拉德马赫函数$r_1, r_2, r_3, r_4$定义在$[0, 1)$上。函数$r_{j+1}$在$r_j$为常数的每个区间的中点处改变符号。
:::

::: example ex:hlp-fourth-moment (四阶矩)
对于实数 $a_1, \dots, a_N$ 设 $F = \sum_j a_j r_j$ 和 $\sigma^2 = \sum_j a_j^2$。由 @exr:hlp-fourth-moment
$$ \int_0^1 F^4 \, dt = 3 \sigma^4 - 2 \sum_{j=1}^N a_j^4 . $$ {#eq:hlp-fourth-moment}
一项时为$a_1^4$。对于$N$个相等项与$\sigma = 1$，其结果为$3 - \frac2N$，趋近于正态分布的四阶矩$3$。
:::

由@eq:hlp-fourth-moment、$\sigma \le \lVert F \rVert_4 \le 3^{1/4} \sigma$可知，无论$N$为何值。

::: theorem thm:hlp-khinchin (辛钦不等式) {lean="none: new; Mathlib has sub-Gaussian variables but not this inequality"}
设 $0 < p < \infty$。存在常数 $A_p, B_p > 0$，使得对所有 $N$ 和所有复数 $a_1, \dots, a_N$
$$ A_p \Big( \sum_{j=1}^N |a_j|^2 \Big)^{1/2} \le \Big( \int_0^1 \Big| \sum_{j=1}^N a_j r_j(t) \Big|^p dt \Big)^{1/p} \le B_p \Big( \sum_{j=1}^N |a_j|^2 \Big)^{1/2} . $$ {#eq:hlp-khinchin}
我们可以取$B_p = 1$代$p \le 2$，$B_p = \big( p \, 2^{p/2} \, \Gamma(\tfrac p2) \big)^{1/p}$代$p > 2$，$A_p = 1$代$p \ge 2$，$A_p = B_{4-p}^{-(4-p)/p}$代$p < 2$。
:::

这是**辛钦不等式**。独立性使$e^{\lambda F}$的积分变为乘积，因此$|F|$仅在很小的集合上较大，且由$\lVert F \rVert_2$已知可得下界。

::: proof
我们可以假设 $\sigma^2 = \sum |a_j|^2 = 1$。设 $F = \sum a_j r_j$。对于 $p = 2$，正交性给出 $\lVert F \rVert_2 = 1$。由于 $\lVert F \rVert_p$在测度为 $1$的空间上随 $p$增加，我们得到 $\lVert F \rVert_p \le 1$对 $p \le 2$成立，且 $\lVert F \rVert_p \ge 1$对 $p \ge 2$成立。

实数$a_j$和$p > 2$的上界。设$\lambda > 0$。函数$e^{\lambda a_j r_j}$相互独立，且$\cosh s \le e^{s^2/2}$，如同幂级数的比较所示。
$$ \int_0^1 e^{\lambda F} \, dt = \prod_{j=1}^N \cosh(\lambda a_j) \le e^{\lambda^2 / 2} . $$
由马尔可夫不等式$|\{F > \alpha\}| \le e^{-\lambda \alpha + \lambda^2/2}$，且对$\lambda = \alpha$而言，这即是$e^{-\alpha^2/2}$。对$-F$也成立。因此
$$ |\{t : |F(t)| > \alpha\}| \le 2 e^{-\alpha^2/2} \qquad (\alpha > 0) . $$ {#eq:hlp-gauss-tail}
由@eq:hmx-power，代入$u = \frac{\alpha^2}{2}$，
$$ \int_0^1 |F|^p \, dt \le 2p \int_0^\infty \alpha^{p-1} e^{-\alpha^2/2} \, d\alpha = p \, 2^{p/2} \, \Gamma(\tfrac p2) = B_p^p . $$

*复数 $a_j$.* 设 $F = F_1 + i F_2$，其实部与虚部的和分别为，且设 $p > 2$。由 $L^{p/2}$中的闵可夫斯基不等式得，$\lVert F \rVert_p^2 = \lVert F_1^2 + F_2^2 \rVert_{p/2} \le \lVert F_1 \rVert_p^2 + \lVert F_2 \rVert_p^2 \le B_p^2 \sum |a_j|^2$。

$p < 2$的下界。则$4 - p > 2$，并由柯西-施瓦茨不等式及上界
$$ 1 = \int_0^1 |F|^{p/2} \, |F|^{(4 - p)/2} \, dt \le \lVert F \rVert_p^{p/2} \, \lVert F \rVert_{4-p}^{(4-p)/2} \le \lVert F \rVert_p^{p/2} \, B_{4-p}^{(4-p)/2} . $$
所以 $\lVert F \rVert_p \ge B_{4-p}^{-(4-p)/p}$。
:::

若$\sum |a_j|^2 < \infty$，则@eq:hlp-khinchin表明$\sum a_j r_j$的部分和在每一个满足$1 \le p < \infty$的$L^p(0, 1)$中构成一个柯西序列。因此，该不等式也适用于级数的和。@fig:hlp-khinchin将界@eq:hlp-gauss-tail与两个精确分布进行比较。

::: figure fig:hlp-khinchin {fig=n13-hlp-khinchin width=0.95}
集合$|\sum a_j r_j| > \alpha$的测度（取$12$项，$\sigma = 1$），以及上界$2 e^{-\alpha^2/2}$（虚线）。左图：系数相等，四阶矩为$2.8333$。右图：$a_j$与$\frac1j$成正比，四阶矩为$2.1163$。
:::

该定理的常数并非最优。对于$p = 1$，最优常数是$A_1 = \frac{1}{\sqrt2}$，而@exr:hlp-best-constant对此给出了实系数和复系数的情形的证明。

## 由一个函数到多个函数

有界算子$T$在$L^p$上作用于一列函数$(f_j)$中的每一个。整个列表的大小$\big( \sum_j |Tf_j|^2 \big)^{1/2}$是否有界，而且项数再多也不损失？对于奇异积分，@ex:hcz-many-functions给出了这样的界。对于任何线性算子，随机符号都能给出：由@eq:hlp-khinchin把平方和化为单个函数范数的平均，而每一个函数$\sum_j r_j(t) f_j$上$T$都是有界的。

::: proposition prop:hlp-marcinkiewicz-zygmund (函数列表) {lean="none: new; Mathlib has no Khinchin inequality"}
设$\mu$和$\nu$为$\sigma$-有限，设$1 \le p < \infty$，且设$T$是从$L^p(\mu)$到$L^p(\nu)$的线性映射，具有$\lVert Tf \rVert_p \le M \lVert f \rVert_p$。那么对$L^p(\mu)$中的所有序列$(f_j)$有
$$ \Big\lVert \Big( \sum_j |T f_j|^2 \Big)^{1/2} \Big\rVert_{L^p(\nu)} \le \frac{B_p}{A_p} \, M \, \Big\lVert \Big( \sum_j |f_j|^2 \Big)^{1/2} \Big\rVert_{L^p(\mu)} . $$ {#eq:hlp-marcinkiewicz-zygmund}
:::

@exr:hlp-marcinkiewicz-zygmund给出了证明。

::: pitfall
该算子必须是线性的。对于最大函数，$M \big( \sum_j r_j(t) f_j \big)$不等于$\sum_j r_j(t) M f_j$，我们需要其他工具（@sec:hlp-vector-maximal）。
:::

::: check chk:hlp-khinchin
1. 计算 $\int_0^1 |3 r_1 + 4 r_2| \, dt$，并与 $\frac{5}{\sqrt2}$ 比较。
2. 对于哪些实数 $a_1, \dots, a_N$ 成立 $\lVert \sum a_j r_j \rVert_4 = \big( \sum a_j^2 \big)^{1/2}$？
3. @eq:hlp-khinchin中是否有常数$B_\infty$？
:::
