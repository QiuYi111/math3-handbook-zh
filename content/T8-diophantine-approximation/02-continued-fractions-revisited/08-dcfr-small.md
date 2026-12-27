---
title: 小的部分商
---

大的部分商意味着有分数异常接近。有时我们要的正好相反。扎雷姆巴研究了点$\bigl(\frac kq, \{\frac{ka}{q}\}\bigr)$、$0 \leq k < q$上的和，用来计算二重积分 [@zaremba1972]。如果$a/q$的部分商较小，这些点在正方形内均匀分布。因此，对于给定的$q$，他需要一个好的分子$a$。

对于$q \geq 2$，设$z(q)$为最小的数$b$，使得存在一个最简分数$\frac aq = [0; a_1, \dots, a_n]$，其分子为$a_n \geq 2$，且所有分母为$a_i \leq b$。对于$q = 7$，我们有$\frac27 = [0; 3, 2]$、$\frac37 = [0; 2, 3]$和$\frac57 = [0; 1, 2, 2]$，因此$z(7) = 2$。对于$q = 6$，只有$\frac16$和$\frac56 = [0; 1, 5]$是最简分数，因此$z(6) = 5$。更多值在@fig:dcfr-zaremba中。

::: figure fig:dcfr-zaremba {fig=t8-dcfr-zaremba width=1.0}
$z(q)$的取值，其中$2 \leq q \leq 200$。值$5$只在$q = 6, 54, 150$处出现，值$4$在八个$q$处出现。
:::

在图中$199$个值中，有$97$个2和$91$个3。当$q = 400$时，没有值大于$5$，也没有别的$q$需要$5$。**扎雷姆巴猜想**指出：$z(q) \leq 5$对每一个$q$成立。截至2026-12-24，该猜想仍未解决。目前最好的普遍结果是对几乎所有的$q$成立的。

::: theorem thm:dcfr-bourgain-kontorovich (应由 Bourgain 和 Kontorovich 陈述) {lean="none: the proof uses exponential sums, far from Mathlib"}
存在一个绝对常数$A$，使得$z(q) \leq A$几乎对所有$q$成立。这意味着当$X \to \infty$时，满足$z(q) \leq A$的$q \leq X$的数量除以$X$趋近于$1$。
:::

这在[@bourgainkontorovich2014]中已证明。他们的论文中取$A = 50$，黄证明了取$A = 5$就够了[@huang2015]。例外集的密度为$0$，但该定理没有说明给定的$q$一定不在例外集中。

## 两个这样的数的和

部分商从$a_0$之后起都不超过$4$的数构成一个小集合。由@cor:dcfr-bounded可知，它们都满足$k(\xi) > 0$。对几乎所有实数而言，部分商是无界的，本卷第11章证明了这一点。所以该集合的长度为$0$。但它的两份可以填满整条直线。

::: theorem thm:dcfr-hall (应由 Hall 陈述) {lean="none: Mathlib has no sums of sets of continued fractions"}
设$F$为具有无穷多个部分商且所有部分商均不超过$4$的数$[0; a_1, a_2, \dots]$的集合。和$\alpha + \beta$（其中$\alpha, \beta \in F$）填满区间$[\sqrt2 - 1,\ 4\sqrt2 - 4]$。因此，每一个实数均可表示为一个整数与两个属于$F$的数之和。
:::

证明见@hall1947。第二句话由第一句话推出，因为该区间长度为$3\sqrt2 - 3 = 1.24\ldots > 1$。端点是$F$中最小元素和最大元素的两倍。

::: remark rem:dcfr-hall-ray (Hall 射线)
Hall 定理有一个关于拉格朗日谱的推论：它包含每个$\lambda \geq 6$。令$a = \lfloor\lambda - (\sqrt2 - 1)\rfloor \geq 5$。则$\lambda - a$落在该定理的区间内，所以$\lambda = a + \alpha + \beta$，其中$\alpha = [0; b_1, b_2, \dots]$、$\beta = [0; c_1, c_2, \dots]$在$F$中。令$\xi$的部分商依次为块$c_n, \dots, c_1, a, b_1, \dots, b_n$，对$n = 1, 2, 3, \dots$。在$a$的位置，@prop:dcfr-constant的和趋于$\lambda$。在其他所有位置，它们都小于$4 + 1 + 1 = 6$。所以$1/k(\xi) = \lambda$。谱的这一部分称为 Hall 射线，它从$6$以下开始[@cusickflahive1989，第4章]。
:::

此结果基于一个已陈述的定理，我们仅在@fig:dcfr-spectrum中使用它。

::: check chk:dcfr-small
1. 计算 $z(8)$ 和 $z(10)$。
2. 证明：斐波那契数$F_n$满足$z(F_n) \leq 2$，其中$n \geq 3$。
3. 求$F$的最小元素和最大元素。
:::
