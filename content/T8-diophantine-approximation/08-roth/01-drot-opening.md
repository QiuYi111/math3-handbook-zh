---
title: 最佳指数
---

连分数$\sqrt[3]2 = 1.259921\ldots$从$[1; 3, 1, 5, 1, 1, 4, 1, 1, 8, 1, 14, 1, 10, 2, \dots]$开始。对于一个分数$p/q$带有$q \geq 2$，我们称带有$\lvert\sqrt[3]2 - p/q\rvert = q^{-e}$的数$e$为该分数的*指数*。

::: example ex:drot-convergents (二的立方根的首几个幂)
连分数的近似值$\frac43$、$\frac54$、$\frac{29}{23}$、$\frac{34}{27}$和$\frac{63}{50}$的指数分别为$2.3772\ldots$、$3.3276\ldots$、$2.2199\ldots$、$2.2211\ldots$和$2.4147\ldots$。之后，这些指数逐渐趋近于$2$。具有$q_{12} = 76504$的近似值有$2.2155\ldots$，具有$q_{34} = 57348453460122131$的近似值有$2.1627\ldots$，因为下一个部分商是$a_{35} = 534$。
:::

由@thm:cfr-error可知，$\xi$的$n \geq 1$满足$\lvert\xi - p_n/q_n\rvert < 1/(q_nq_{n+1}) < 1/(a_{n+1}q_n^2)$。因此其指数高于$2$，当下一个连分数项与$q_n$相比较大时，该值就很大。$\frac54$的指数$3.33$来自$a_3 = 5$与$q_2 = 4$。

@fig:drot-convergents将指数与第7章中关于次数为$3$（@ex:dsie-five-exponents）的定理进行比较。

## 罗特定理

一个随机选取的数也具有这种性质。设$\nu > 2$。满足$\xi \in [0, 1]$且对某个$p$和给定的$q$有$\lvert\xi - p/q\rvert < q^{-\nu}$的数，其测度至多为$2(q + 1)q^{-\nu}$。对所有$q \geq Q$求和随着$Q \to \infty$趋于$0$，因此具有无穷多个此类分数的$\xi$的测度为$0$。对于@prop:cfr-dirichlet，几乎所有实数的无理指数为$2$（@def:dcfr-irrationality-exponent）。罗特证明了每一个代数无理数也具有这一性质[@roth1955]。

::: theorem thm:drot-roth (罗特) {lean="none: Mathlib has Liouville.transcendental and LiouvilleWith, but no theorem beyond Liouville's"}
设$\alpha$为一个非有理的实代数数，且设$\varepsilon > 0$。则仅有有限个形如$p/q$的分数，其中$p$与$q \geq 1$为整数，满足
$$ \left\lvert\alpha - \frac pq\right\rvert < \frac1{q^{2+\varepsilon}} . $$ {#eq:drot-roth}
:::

这是**罗特逼近定理**。这里“有限个分数”指有限个有理数。“有限对”$(p, q)$意思相同。如果$kp'/kq'$满足@eq:drot-roth，那么$p'/q'$在最简形式下也满足，且对于固定的$p'/q'$，不等式$\lvert\alpha - p'/q'\rvert < (kq')^{-2-\varepsilon}$在大的$k$时不再成立。

指数$2$是最优的：每个无理数$\xi$都有无穷多个分数满足$\lvert\xi - p/q\rvert < q^{-2}$（@prop:cfr-dirichlet）。因此罗特定理给出$\mu(\alpha) = 2$，并且指数中的$\varepsilon$不能去掉（@exr:drot-epsilon-zero）。对于二次数，刘维尔不等式更强（@exr:drot-quadratic）。

对于$\alpha$的辗转相除法商，该定理说明，对每个$\varepsilon > 0$，当$n$充分大时（即@thm:dcfr-exponent满足$\mu(\alpha) = 2$），都有$a_{n+1} \leq q_n^\varepsilon$。

::: remark rem:drot-bounded (有界部分商)
二次无理数具有周期连分数（@thm:cfr-lagrange-periodic），因此其部分商有界。对于次数至少为$3$的实代数数，至今尚无定论。在我们所知的经同行评审的文献中，截至2026年12月24日，尚无这样的数被证明具有有界的部分商，也尚无被证明具有无界的部分商。根据@exr:drot-almost-all的第一条陈述及第十一章可知，几乎每一个实数都具有无界的部分商。
:::

## 代数整数

证明在$\alpha$是代数整数时更简单。设$f(x) = a_nx^n + \dots + a_0$是$\alpha$在$\mathbb{Z}[x]$中的本原最小多项式，且满足$a = a_n \geq 1$。则$a\alpha$是某个根。
$$ a^{n-1}f\Bigl(\frac xa\Bigr) = x^n + a_{n-1}x^{n-1} + a_{n-2}a\,x^{n-2} + \dots + a_0a^{n-1} , $$
这是一个首一、具有整数系数且不可约的多项式。因此$a\alpha$是一个次数为$n$的代数整数。

::: lemma lem:drot-integer (化为代数整数) {lean="none: for this chapter only"}
若@thm:drot-roth对所有次数至少为$2$的实代数整数成立，则它对所有实代数无理数也成立。
:::

::: proof
设$\alpha$和$a$如上所述，且假设@eq:drot-roth对某个$\varepsilon > 0$有无穷多组解$p/q$。对于每组解
$$ \left\lvert a\alpha - \frac{ap}q\right\rvert < \frac a{q^{2+\varepsilon}} \leq \frac1{q^{2+\varepsilon/2}} \qquad\text{once } q^{\varepsilon/2} \geq a . $$
只有有限个解满足$q < a^{2/\varepsilon}$，因为对于每一个$q$，至多有两个分数$p/q$落在长度为$2q^{-2}$的开区间内。因此，有无穷多个有理数$ap/q$满足@eq:drot-roth，其中代入$\varepsilon$代替$\frac\varepsilon2$的代数整数$a\alpha$。不同的数$p/q$对应不同的数$ap/q$。这与$a\alpha$的定理相矛盾。
:::

从现在开始，直到第8.7节，$\alpha$是一个次数为$n \geq 2$的实代数整数，其首一最小多项式为$f \in \mathbb{Z}[x]$。

## 计划

证明分为四个步骤，@fig:drot-plan展示了这些步骤的选择顺序。

1. 一个多项式。用小系数和在$(\alpha, \dots, \alpha)$处较大指数构建$P \in \mathbb{Z}[x_1, \dots, x_m]$（第8.2至8.4节）。
2. 小值。在$m$处，好的分数$P$的索引也很大，因为非零值会小于其分母所允许的大小（第8.5节）。
3. 罗特引理。若一个整数多项式的次数迅速下降（第8.6节），则它在分母较大的点处的索引不会很大。
4. 选择。选取$m$、分数和各次数，使第2步和第3步相互矛盾（第8.7节）。

::: figure fig:drot-plan {fig=t8-drot-plan width=0.95}
证明的思路。选择从左到右进行：$\varepsilon$和次数$n$确定$m$，接着是分数部分，最后是次数。指数的两个上界在右侧相遇。
:::

第三步是罗特的新想法。图、西格尔使用了两个变量，其中行列式完成了第三步的工作（@lem:dsie-nonvanishing）。

::: check chk:drot-opening
1. 求收敛项$\frac{29}{23}$中$\sqrt[3]2$的指数，保留两位小数，并大致与界$2 + \log a_4/\log q_3$比较。
2. 求$a$关于@lem:drot-integer在$\alpha = \frac{\sqrt2}3$处的值，以及$a\alpha$的首一最小多项式。
3. @thm:drot-roth是否涉及分母为$q^{2+\varepsilon}\lvert\alpha - p/q\rvert < 10$的分数？
:::
