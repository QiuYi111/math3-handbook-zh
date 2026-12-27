---
title: 难以逼近的组
---

是否存在矩阵，使狄利克雷误差$|q|_\infty^{-m/n}$达到最好？本节找出只有一行的这类矩阵。原因在于本卷的第一个工具：不等于$0$的整数，其绝对值至少为$1$。

::: definition def:dgeo-bad (难以逼近的组) {lean="none: Mathlib has no badly approximable matrices"}
$n \times m$实矩阵$A$称为*难以逼近*的，如果存在数$c > 0$，使得
$$ |Aq - p|_\infty \geq c\,|q|_\infty^{-m/n} \quad \text{for all } q \in \mathbb{Z}^m, \ q \neq 0, \text{ and all } p \in \mathbb{Z}^n . $$ {#eq:dgeo-bad}
点$\alpha \in \mathbb{R}^n$称为**难以逼近向量**，如果列向量$\alpha$是难以逼近的。这意味着对所有整数$q \geq 1$，都有$\max_i\lVert q\alpha_i \rVert \geq cq^{-1/n}$。
:::

如果列$\alpha$是难以逼近的，那么$\lambda(\alpha) = \frac1n$。如果行$\alpha$是，那么$\omega(\alpha) = n$。当$m = n = 1$时，条件是$q\lVert q\alpha \rVert \geq c$。对于无理数，这成立当且仅当它的部分商有界（T1，@thm:cfr-error）。对于更多的数，我们可以从数域得到例子。

::: theorem thm:dgeo-perron (实代数数域的基) {lean="none: Mathlib has no such lower bound for a linear form"}
设$F \subset \mathbb{R}$为次数为$n + 1 \geq 2$的数域，$1, \alpha_1, \dots, \alpha_n$为$F$关于$\mathbb{Q}$的一组基。存在一个数$c > 0$，使得
$$ |q_1\alpha_1 + \dots + q_n\alpha_n - p| \geq \frac{c}{|q|_\infty^n} $$ {#eq:dgeo-perron}
对所有满足$q \neq 0$的$q \in \mathbb{Z}^n$，以及所有$p \in \mathbb{Z}$。所以行$(\alpha_1, \dots, \alpha_n)$是难以逼近的。
:::

计划：$\beta = q \cdot \alpha - p$的范数是一个非零有理数，其分母有界。它是$\beta$与其$n$个共轭项的乘积，这些共轭项的大小至多为$|q|_\infty$。因此，$\beta$不可能小于约$|q|_\infty^{-n}$。

::: proof
设$\sigma_0, \sigma_1, \dots, \sigma_n$为$F$在$\mathbb{C}$中的嵌入，其中$\sigma_0$是包含映射$F \subset \mathbb{R}$。选取一个整数$d \geq 1$，使得所有$d\alpha_i$都是代数整数（T2，@prop:nfld-fractions）。设
$$ C = 1 + \sum_{i=1}^{n} \max_j|\sigma_j(\alpha_i) - \alpha_i| , \qquad c = d^{-(n+1)}C^{-n} . $$ {#eq:dgeo-perron-constant}
则$C \geq 1$，$0 < c \leq 1$。设$\beta = q \cdot \alpha - p$，其中$q \neq 0$。由于$1, \alpha_1, \dots, \alpha_n$是一组基，故$\beta \neq 0$。若$|\beta| \geq 1$，则@eq:dgeo-perron成立。设$|\beta| < 1$。由于$\sigma_j(\beta) - \beta$是各个$q_i(\sigma_j(\alpha_i) - \alpha_i)$的和，故对所有$j$都有$|\sigma_j(\beta)| \leq C\,|q|_\infty$。数$d\beta$是$F$中的一个代数整数，且不为$0$。它的范数是整数，不为$0$，且它是各个$\sigma_j(d\beta)$的乘积（T2，@prop:nfld-embeddings）。所以$1 \leq \prod_j|\sigma_j(d\beta)| \leq d^{n+1}\,|\beta|\,(C\,|q|_\infty)^n$，而这正是@eq:dgeo-perron。
:::

常数$c$只依赖于基，且可以由共轭算出。对每个$n$，都有这样的域：多项式$x^{n+1} - 2$不可约（A4，@cor:irrt-x-n-minus-p），所以$\mathbb{Q}(\sqrt[n+1]{2})$的次数为$n + 1$。珀隆在1921年使用了它的幂[@perron1921]。所以，对每个$n$，狄利克雷定理中关于一个线性形式的指数$n$都是最优的。

::: example ex:dgeo-cubic (这些数字 $\sqrt[3]2$ 和 $\sqrt[3]4$)
设 $\alpha = (\sqrt[3]2, \sqrt[3]4)$，因此 $n = 2$。这些数是代数整数，所以 $d = 1$。一个共轭将 $\sqrt[3]2$ 乘以单位立方根 $\zeta \neq 1$，并将 $\sqrt[3]4$ 乘以 $\zeta^2$。由于 $|\zeta - 1| = |\zeta^2 - 1| = \sqrt3$，得到 $C = 1 + \sqrt3(\sqrt[3]2 + \sqrt[3]4) = 5.93\ldots$。因此 $|q|_\infty^2 \, \lVert q \cdot \alpha \rVert \geq C^{-2} = 0.0284\ldots$ 对所有 $q \neq 0$ 成立。在 $|q|_\infty \leq 300$ 上搜索，发现最小值为 $0.0759\ldots$，出现在 $q = (5, 8)$。
:::

::: pitfall pit:dgeo-degree (这些数必须是该域的一组基。)
$1, \sqrt2, \sqrt3$这些数不是某个域的基。它们属于$\mathbb{Q}(\sqrt2, \sqrt3)$，其基为$1, \sqrt2, \sqrt3, \sqrt6$。具有$q_3 = 0$的定理给出$\lVert q_1\sqrt2 + q_2\sqrt3 \rVert \geq c\,|q|_\infty^{-3}$，指数为$3$，而非$2$。第九章将其降为$2 + \varepsilon$，但常数无具体值。
:::

@sec:dgeo-transference将矩阵的性质传递到其转置上，因此@thm:dgeo-perron也得到一个列向量。这一步使用了以下形式的定义。

::: lemma lem:dgeo-bad-box (用盒子难以逼近) {lean="none: Mathlib has no badly approximable matrices"}
设$A$是实的$n \times m$矩阵。则$A$难以逼近，当且仅当存在一个数$\delta > 0$，使得对每个实数$T \geq 1$以及所有满足$(q, p) \neq (0, 0)$的$(q, p) \in \mathbb{Z}^m \times \mathbb{Z}^n$都成立。
$$ \max\bigl(T^{-n}|q|_\infty, \ T^m|Aq - p|_\infty\bigr) \geq \delta . $$ {#eq:dgeo-bad-box}
:::

::: proof
设$A$满足@eq:dgeo-bad，常数为$c \leq 1$，并设$X$和$Y$是最大值中的两个数。若$q = 0$，则$p \neq 0$且$Y \geq T^m \geq 1$。若$q \neq 0$，则$\max(X, Y)^{m+n} \geq X^mY^n = |q|_\infty^m \, |Aq - p|_\infty^n \geq c^n$。所以两种情况下$\delta = c^{n/(m+n)}$都成立。

反过来，设$\delta$给定。可以假设$\delta \leq 1$。设$q \neq 0$和$p$给定。选取$T$，使$T^n = 2|q|_\infty/\delta$，于是$T \geq 1$。@eq:dgeo-bad-box中的第一个数是$\frac\delta2 < \delta$，所以第二个数至少为$\delta$。因此$|Aq - p|_\infty \geq \delta T^{-m} = \delta\,(\delta/2)^{m/n}\,|q|_\infty^{-m/n}$。这就是@eq:dgeo-bad，其中的常数只依赖于$\delta$、$m$和$n$。
:::

::: check chk:dgeo-bad
1. 证明难以逼近的点$\alpha \in \mathbb{R}^n$至少有一个无理坐标。
2. 求行$(\sqrt2)$由@eq:dgeo-perron-constant所给的常数$c$。
3. $(\sqrt2, 1 - \sqrt2)$作为一行，是难以近似的吗？
:::
