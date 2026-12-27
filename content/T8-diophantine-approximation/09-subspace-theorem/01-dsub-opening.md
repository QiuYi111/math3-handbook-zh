---
title: 无穷多解，但只在少数平面内
---

罗特定理（@thm:drot-roth）指出$\lvert q\alpha - p\rvert\cdot\lvert q\rvert < \lvert q\rvert^{-\delta}$只有有限多个解。左边是两个关于$(q, p)$的线性形式的乘积。本章讨论$n$个变量中$n$个形式的乘积。

## 三个形式

设$L_1$、$L_2$和$L_3$分别是形式$x + \sqrt2\,y + \sqrt3\,z$、$x + \sqrt2\,y - \sqrt3\,z$和$x - \sqrt2\,y - \sqrt3\,z$。它们的行列式为$-4\sqrt6$，所以它们线性无关。对整数点$u = (x, y, z)$，记$\lvert u\rvert = \max(\lvert x\rvert, \lvert y\rvert, \lvert z\rvert)$。

::: example ex:dsub-three-forms (三个乘积很小的平面)
在平面$z = 0$上，乘积是$L_1L_2L_3 = (x + \sqrt2\,y)^2(x - \sqrt2\,y) = (x^2 - 2y^2)(x + \sqrt2\,y)$。满足$x^2 - 2y^2 = 1$和$y < 0$的解给出$x + \sqrt2\,y = 1/(x - \sqrt2\,y) \approx 1/(2x)$。

| 点 $u$ | $L_1L_2L_3(u)$ | $\lvert u\rvert\,L_1L_2L_3(u)$ |
| --- | --- | --- |
| $(3, -2, 0)$ | $0.17157\ldots$ | $0.51471\ldots$ |
| $(17, -12, 0)$ | $0.029437\ldots$ | $0.50043\ldots$ |
| $(2, 0, 1)$ | $0.26794\ldots$ | $0.53589\ldots$ |
| $(0, 11, -9)$ | $-0.032108\ldots$ | $-0.35318\ldots$ |

在$y = 0$上，乘积是$(x^2 - 3z^2)(x - \sqrt3\,z)$，在$x = 0$上，它是$-(2y^2 - 3z^2)(\sqrt2\,y + \sqrt3\,z)$。方程$x^2 - 3z^2 = 1$和$2y^2 - 3z^2 = -1$的解以相同方式给出较小的值。
:::

所以每个坐标平面都包含无穷多个满足$\lvert L_1L_2L_3(u)\rvert < c/\lvert u\rvert$的点（@fig:dsub-planes）。

图中四个不在坐标平面上的点是$\pm(1, -35, 28)$和$\pm(1, 35, -28)$。本章的定理说，总存在有限多个真子空间包含所有解。

## 定理

*真子空间*是$\mathbb{Q}^n$的一个子空间$V \neq \mathbb{Q}^n$。若一个向量属于$V$，则称这个整数点位于$V$中。对向量$x \in \mathbb{R}^n$，记$\lvert x\rvert = \lvert x\rvert_\infty$为其坐标绝对值的最大值，$\lvert x\rvert_2$为其欧几里得长度。

::: theorem thm:dsub-subspace (施密特子空间定理) {lean="none: Mathlib has no approximation theorem for algebraic numbers beyond Liouville's"}
设$n \geq 2$，设$L_1, \dots, L_n$为$n$个变量中的线性形式，且具有代数系数，设$\delta > 0$。则点$x \in \mathbb{Z}^n$、$x \neq 0$，
$$ \lvert L_1(x)\cdots L_n(x)\rvert < \lvert x\rvert^{-\delta} $$ {#eq:dsub-subspace}
位于$\mathbb{Q}^n$的有限多个真子空间的并集中。
:::

这就是**施密特子空间定理**。施密特在1972年证明了它[@schmidt1972]。我们对$n = 2$（@prop:dsub-two）和$n = 3$（@thm:dsub-three）给出了证明。对于$n \geq 4$，我们只陈述定理，其证明见施密特的著作[@schmidt1980，第六章]和邦贝里与古布勒的著作[@bombierigubler2006，第七章]。本章后面的每个结果都会说明它依赖上述哪种情况。

有三点说明如下。

1. 这些子空间不能用有限多个点代替，见@ex:dsub-three-forms。本章的证明没有给出找到它们的方法。后来的版本给出了它们的个数的上界，但仍然不能找到它们（见注释）。
2. 对于$n = 1$，唯一的真子空间是$0$，正确的说法是解只有有限多个（@exr:dsub-one）。
3. 两个条件都是必要的：形式线性相关（@exr:dsub-independent），以及有些形式的系数是超越数（@exr:dsub-algebraic），都会得到不在任何有限个子空间并集中的解。

下一个注记把复系数化为实系数。从现在起，所有形式的系数都是实代数数。

::: remark rem:dsub-complex (复系数)
设$\bar L$为与$L$系数共轭的形式。对实数$x$，有$\lvert\bar L(x)\rvert = \lvert L(x)\rvert$，且$\operatorname{Re}L$和$\operatorname{Im}L$的系数是实代数数。如果$L$和$\bar L \neq L$都在这些形式中，就用$\operatorname{Re}L$和$\operatorname{Im}L$代替它们：张成的空间不变，且$\lvert\operatorname{Re}L(x)\operatorname{Im}L(x)\rvert \leq \lvert L(x)\bar L(x)\rvert$。否则，用$\operatorname{Re}L$或$\operatorname{Im}L$代替$L$，选与其余形式线性无关的那个。满足@eq:dsub-subspace的每个解也是新形式的解。
:::

## 两个变量

对于$n = 2$，该定理是另一种形式的罗特定理。@fig:dsub-region展示了这样一个区域。

::: figure fig:dsub-region {fig=t8-dsub-region width=0.8}
图中的区域$\lvert xy(x + y)\rvert < 6$，以及其中的整数点。区域远离$0$时，靠近三条直线$x = 0$、$y = 0$和$x + y = 0$。对于两个斜率是代数无理数的形式，若满足界$\lvert x\rvert^{-\delta}$，该区域只包含有限多个整数点。
:::

::: proposition prop:dsub-two (两个变量的情形) {lean="none: rests on Roth's theorem, which is not in Mathlib"}
@thm:dsub-subspace对$n = 2$成立。
:::

::: proof
设$L_1, L_2$为互相独立的实线性型，且$z = (z_1, z_2) \in \mathbb{Z}^2$、$z \neq 0$满足@eq:dsub-subspace。由于这些线性型互相独立，存在$c > 0$，使得对所有实数$z$都有$\max(\lvert L_1(z)\rvert, \lvert L_2(z)\rvert) \geq c\lvert z\rvert$。因此，其中一个线性型，比如$L = az_1 + bz_2$，满足$\lvert L(z)\rvert < c^{-1}\lvert z\rvert^{-1-\delta}$。我们逐个处理每个线性型。

若$b = 0$，则对大的$\lvert z\rvert$有$z_1 = 0$。若$b \neq 0$，令$\alpha = -a/b$，则$\lvert z_2 - \alpha z_1\rvert < C\lvert z\rvert^{-1-\delta}$，其中$C = 1/(c\lvert b\rvert)$。

如果$\alpha = u/v$是有理数，那么当$\lvert z\rvert$很大时，整数$vz_2 - uz_1$等于$0$，并且这些点共线。

若$\alpha$是无理数，则对大的$\lvert z\rvert$有$z_1 \neq 0$，因为$z_1 = 0$推出$\lvert z_2\rvert < 1$。此外$\lvert z\rvert \geq \lvert z_1\rvert$。将$z = tz'$写成整数$t \neq 0$与一个原始点$z' = (q, p)$的组合，即$q > 0$。则
$$ \left\lvert\alpha - \frac pq\right\rvert = \frac{\lvert z_2 - \alpha z_1\rvert}{\lvert z_1\rvert} < \frac C{\lvert z_1\rvert^{2+\delta}} \leq \frac C{q^{2+\delta}} . $$
对于$q^{\delta/2} > C$，右边小于$q^{-2-\delta/2}$，Roth定理结合$\varepsilon = \frac\delta2$得出仅有有限个分数$p/q$。存在有限个$q$满足$q^{\delta/2} \leq C$，且每个都只有有限个$p$，因为$\lvert\alpha - p/q\rvert < C$。每个分数对应一条直线$\mathbb{Q}z'$。

具有小$\lvert z\rvert$的点是有限个，且每个点都在一条直线上。因此所有解都位于有限条直线上。
:::

反之，$n = 2$的情形给出了罗特定理（@exr:dsub-roth-back）。

## 本章计划

第9.2节讨论逼近方面的推论。$n = 3$的证明参照Schmidt的著作@schmidt1980第VI章。由$m$组变量构成的辅助多项式沿这些线性型具有高阶零点，并且在前$n - 1$个极小值对应的平面上为零（第9.4节）。关于高度较大的平面的罗特引理给出了消失阶的上界（第9.5节和第9.6节）。除非这样的平面只有有限多个，否则这两个上界互相矛盾（第9.7节）。

@fig:dsub-plan显示了各步骤的先后顺序。

::: figure fig:dsub-plan {fig=t8-dsub-plan width=0.95}
用图表示证明。实线框中的结果本章给出证明，虚线框中的结果只作陈述。箭头从一个结果指向用到它的结果。
:::

::: check chk:dsub-opening
1. 计算$L_1L_2L_3$在$(577, -408, 0)$处的值，保留三位数字，并与$1/(2\lvert u\rvert)$比较。
2. 为什么对$n = 1$而言，在含子空间形式的形式下，线性型$L(x) = x/10$会使@thm:dsub-subspace不成立？
3. 在证明@prop:dsub-two的过程中，哪一步使用了$\alpha$是代数数这一事实？
:::
