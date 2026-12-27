---
title: 为何需要条件化
---

设 $\delta > 0$，并设 $A$ 是两行分别为 $(1, 1)$ 和 $(1, 1 + \delta)$ 的矩阵。它的行列式是 $\delta$，并且
$$ A^{-1} = \frac{1}{\delta} \begin{bmatrix} 1 + \delta & -1 \\ -1 & 1 \end{bmatrix} . $$ {#eq:cond-opening-inverse}
$|A|$的最大行和是$2 + \delta$，$|A^{-1}|$的最大行和是$(2 + \delta)/\delta$。所以由@prop:man-norm-formulas
$$ \kappa_\infty(A) = \lVert A \rVert_\infty \, \lVert A^{-1} \rVert_\infty = \frac{(2 + \delta)^2}{\delta} . $$ {#eq:cond-opening-kappa}
当 $\delta = 10^{-10}$ 时，这个值就是 $4.0000000004 \cdot 10^{10}$。包 `norms` 中的测试 `TestOpening` 能精确算出它。

## 条件数说明了什么

$Ax = b$的解是$x_2 = (b_2 - b_1)/\delta$和$x_1 = b_1 - x_2$。对于$b = (2, 2 + \delta)$，解是$(1, 1)$；对于$b = (2, 2 + 2\delta)$，解是$(0, 2)$。数据改变了$\lVert \Delta b \rVert_\infty / \lVert b \rVert_\infty = \delta/(2 + \delta) \approx 5 \cdot 10^{-11}$，解改变了$\lVert \Delta x \rVert_\infty / \lVert x \rVert_\infty = 1$。这个比值约为$2 \cdot 10^{10}$，是$\kappa_\infty(A)$的一半。

电脑甚至无法精确存储这个问题。在双精度下，$1 + 10^{-10}$会被四舍五入，相对误差最高达$u = 2^{-53} \approx 1.1 \cdot 10^{-16}$。根据A2（@thm:man-perturbation）中的扰动定理，这种舍入本身会使$x$发生接近$\kappa_\infty(A) \, u \approx 4.4 \cdot 10^{-6}$的相对变化。因此，对于这个方程组，没有任何方法能保证超过五或六位正确的数字。能够给出五位正确数字的方法已经完成了它的任务。若得不到任何正确数字，则说明该方法失败了，而条件数可以区分这两种情况。

这是本卷中条件化的最主要用途。每一章后续的证明都表明，一个算法是向后稳定的：它计算的是原始问题数据被若干个$u$单位改变后的问题的精确解。然后，条件数将向后误差转化为对答案误差的界限：
$$ \text{forward error} \lesssim \text{condition number} \times \text{backward error} . $$ {#eq:cond-rule-of-thumb}
C1 对一元函数给出了这条规则（@def:flp-condition-number）。在这里，我们将其明确地应用于线性系统、乘积以及逆矩阵的情况。第六章将对特征值做同样的处理。

## 体积的计划

这本书分为五部分。第1章和第2章讲条件数和舍入，第3章到第5章讲矩阵分解，第6章和第7章讲特征值，第8章和第9章讲稀疏矩阵和经典迭代法，第10章到第13章讲Krylov子空间方法。

本卷的里程碑在第12章。C1证明了共轭梯度法每$k$步至少把能量范数中的误差缩小为原来的$2\sigma^k$分之一，其中$\sigma = (\sqrt\kappa - 1)/(\sqrt\kappa + 1)$。在第12章中，我们找出次数为$k$的多项式$p$，它满足$p(0) = 1$，并且在区间$[a, b]$上（其中$0 < a$）取到最小值。这是一个缩放后的切比雪夫多项式。它给出的界限与C1相同，且常数最佳，这个常数由本章的条件数$\kappa = b/a$决定。

::: check chk:cond-opening
1. 求 $\kappa_\infty(A)$ 关于 $\delta = 1$ 的表达式，解 $Ax = b$ 关于 $b = (2, 3)$ 和 $b = (2, 4)$。
2. 在什么条件下$\delta > 0$，能保证$\kappa_\infty(A) \le 10$？
3. 该系统具有$\kappa_\infty(A) = 10^{12}$，其数据以双精度存储。该方法能保证多少位正确数字？
:::
