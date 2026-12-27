---
title: 诺特环
---

希尔伯特基定理（A4，@thm:noeth-hilbert-basis）使代数与几何中的大多数环成为诺特环。下一个命题收集了从已有诺特环构造新诺特环的各种方法。

::: proposition prop:nart-stability (由旧的诺特环构造新的诺特环)
设$A$是一个诺特环。

1. 对于每一个理想$I$，环$A/I$是诺特环。
2. 对于每一个乘法集$S$，环$S^{-1}A$是诺特环。
3. 每个有限生成的 $A$-代数 $B = A[b_1, \dots, b_n]$ 都是诺特环。
4. 如果$A'$是诺特环，那么$A \times A'$也是诺特环。
:::

::: proof
第 1 部分是 A4，@prop:noeth-quotient，第 2 部分是 @prop:lclz-noetherian。对于第 3 部分，映射 $A[x_1, \dots, x_n] \to B$（$x_i \mapsto b_i$）是满射。多项式环由 A4，@cor:noeth-polynomials 可知是诺特环，所以由第 1 部分，$B$ 是诺特环。对于第 4 部分，$A \times A'$ 的每个理想都具有形式 $I \times I'$，因为它包含 $(1, 0)(a, a') = (a, 0)$，且其中每个元素都是 $(a, a')$。上升链 $I_n \times I'_n$ 在链 $I_n$ 和 $I'_n$ 都终止时终止。
:::

::: lean prop:nart-stability
:::

所以$\mathbb{Z}[i]$、$k[x, y]/(xy)$、$\mathbb{Z}[\tfrac12]$和$\mathbb{Z}[x]_{(2, x)}$都是诺特环。诺特环的子环不一定也是诺特环（A4，@pit:noeth-subring）。

## 诺特归纳法

链条件的极大形式给出了一种一次证明所有理想的相关命题的方法。

::: definition def:nart-noetherian-induction (诺特归纳法)
设$A$为一个环，$P$为$A$的理想的一个性质。用**诺特归纳法**证明$P$对每个理想成立，即是证明一步：若对每一个严格包含$I$的理想，$P$成立，则$I$也成立。
:::

::: lean def:nart-noetherian-induction
:::

这一步包含情形 $I = A$，此时没有理想严格包含 $I$，所以必须直接证明 $P(A)$。这类似于从最大理想开始向下进行的强归纳法，相当于对 $\mathbb{N}$ 的强归纳法。通常这一步只对真理想陈述，而 $P(A)$ 单独验证。

::: proposition prop:nart-noetherian-induction (诺特归纳法成立)
设$A$为诺特环。若@def:nart-noetherian-induction的步骤对$P$成立，则$P$对$A$的每一个理想成立。
:::

::: proof
假设不含 $P$ 的理想之集 $\Sigma$ 非空。由于 $A$ 是诺特环，$\Sigma$ 有极大元 $I$。每个严格包含 $I$ 的理想都在 $\Sigma$ 之外，因此具有 $P$。由这一步骤，$I$ 具有 $P$，矛盾。
:::

::: lean prop:nart-noetherian-induction
:::

同样的论证适用于具有极小元的诺特空间的闭集。这正是 @thm:prsp-components 证明中的存在性部分。@exr:nart-product-primes 给出另一个用途：在诺特环中，每个真理想都包含其某个素理想的乘积。

## 根式及其幂

在一般环中，$I$ 的根可能离 $I$ 很远。在诺特环中，根的某个固定次幂包含于 $I$。

::: proposition prop:nart-radical-power (根的幂)
设 $A$ 为诺特环，$I$ 为一个理想。则对某个 $N \ge 1$，有 $\operatorname{rad}(I)^N \subseteq I$。特别地，幂零根 $\operatorname{nil}(A)$ 是幂零的。
:::

::: lean prop:nart-radical-power
:::

证明见 @exr:nart-radical-power。理想 $\operatorname{rad}(I)$ 有限生成，每个生成元的某个幂属于 $I$，而该理想的一个高次幂是若干乘积之和，其中某个生成元出现许多次。情形 $I = 0$ 给出第二个结论，因为 $\operatorname{rad}(0) = \operatorname{nil}(A)$。

::: example ex:nart-staircase (平面上的一个阶梯)
设$I = (x^2, xy, y^3)$在$k[x, y]$中。由于$x^2$和$y^3$都属于$I$，故$\operatorname{rad}(I) = (x, y)$。次数为$3$的四个单项式$x^3$、$x^2 y$、$x y^2$、$y^3$都属于$I$，因此$(x, y)^3 \subseteq I$。但$y^2 \notin I$，所以$(x, y)^2 \not\subseteq I$，而最小的$N$是$3$。@fig:nart-staircase画出了$I$的单项式，以及它外面的四个单项式$1, x, y, y^2$。
:::

::: figure fig:nart-staircase {fig=a7-nart-staircase width=0.6}
单项式$x^a y^b$位于$(a, b)$。空心点都属于$I = (x^2, xy, y^3)$，带圈的点是它的生成元。四个实心点是$I$以外的单项式。次数为$3$的虚线完全位于空心部分。
:::

诺特条件是必需的。在$A = k[x_1, x_2, \dots]/(x_1^2, x_2^2, \dots)$中，每个$x_i$都是幂零元，而且$\operatorname{nil}(A) = (x_1, x_2, \dots)$，因为对这个理想取商得到$k$。然而对每个$n$，$x_1 x_2 \cdots x_n \neq 0$都属于$\operatorname{nil}(A)^n$。所以幂零根不是幂零的。

::: check chk:nart-noetherian
1. 证明$\mathbb{Z}[\sqrt{2}, \tfrac13]$是诺特环。
2. 求在$\mathbb{Z}$中，对于$I = (72)$，满足$\operatorname{rad}(I)^N \subseteq I$的最小$N$。
3. 为什么$x_1 x_2 \cdots x_n$在$k[x_1, x_2, \dots]/(x_1^2, x_2^2, \dots)$中不等于$0$？
:::
