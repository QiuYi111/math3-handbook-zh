---
title: 特征值的条件
---

本章的每一种方法都会计算邻近矩阵$A + E$的特征值，其中$\lVert E \rVert$是$u \lVert A \rVert$的不大的倍数。所以第一个问题是：矩阵$A + E$的特征值能离矩阵$A$的特征值多远？A2 给出过一个答案。根据 Bauer–Fike 定理（@prop:man-bauer-fike），若$A = V \Lambda V^{-1}$，则矩阵$A + E$的每个特征值都在某个矩阵$A$的特征值的$\kappa_2(V) \lVert E \rVert_2$之内。这个界对所有特征值一视同仁，而且需要一整套特征向量。现在逐一考察单个特征值。

## 条件数

$A$的属于特征值$\lambda$的左特征向量是满足$y^{*} A = \lambda y^{*}$的非零$y$，也就是$A^{*}$的属于$\bar\lambda$的特征向量。[simple]{.idx}：若特征值是特征多项式的单根。

::: definition def:evc-eigenvalue-condition (特征值的条件数)
设$\lambda$是$A$的一个单特征值，右特征向量为$x$，左特征向量为$y$。$\lambda$的**特征值条件数**为
$$ \kappa(\lambda) = \frac{\lVert y \rVert_2 \, \lVert x \rVert_2}{\lvert y^{*} x \rvert} . $$ {#eq:evc-condition}
:::

::: lean def:evc-eigenvalue-condition
:::

这个数在缩放$x$或$y$时不变，由柯西–施瓦茨不等式有$\kappa(\lambda) \ge 1$。分母不为零。由于$\lambda$是单特征值，$\mathbb{C}^{n}$是$x$所在直线与$A - \lambda I$的值域的直和。行$y^{*}$在该值域上为零，因为$y^{*}(A - \lambda I) = 0$。如果还有$y^{*} x = 0$，则$y^{*}$在整个$\mathbb{C}^{n}$上为零，从而$y = 0$。

例：对于$A = \begin{pmatrix} 1 & a \\ 0 & 2 \end{pmatrix}$和$\lambda = 1$，$x = (1, 0)$和$y = (1, -a)$，所以$y^{*} x = 1$和$\kappa(1) = \sqrt{1 + a^{2}}$。对于$a = 50$，特征值1比各个元素大约敏感50倍。

::: proposition prop:evc-condition-first-order (特征值的一阶变化) {lean="none: the proof needs the implicit function theorem for a simple root of the characteristic polynomial, and it is long"}
设$\lambda$是$A$的单特征值，右、左特征向量分别为$x$和$y$，并设$E$是一个矩阵。当$\lvert t \rvert$很小时，$A + tE$有一个特征值$\lambda(t)$，它光滑地依赖于$t$，且满足$\lambda(0) = \lambda$和
$$ \lambda'(0) = \frac{y^{*} E x}{y^{*} x} , \qquad \lvert \lambda(t) - \lambda \rvert \le \kappa(\lambda) \, \lVert E \rVert_2 \, \lvert t \rvert + O(t^{2}) . $$ {#eq:evc-first-order}
:::

::: proof
特征多项式$p(t, z) = \det(A + tE - zI)$是$t$和$z$的多项式，并且$\partial p / \partial z \ne 0$在$(0, \lambda)$处成立，因为$\lambda$是单根。由隐函数定理，存在光滑的$\lambda(t)$，满足$p(t, \lambda(t)) = 0$和$\lambda(0) = \lambda$。矩阵$A + tE - \lambda(t) I$在接近$t = 0$时秩为$n - 1$，因此其伴随矩阵的一列是光滑特征向量$x(t)$，适当缩放后满足$x(0) = x$。在$t = 0$处对$(A + tE) x(t) = \lambda(t) x(t)$求导：
$$ E x + A x'(0) = \lambda'(0) x + \lambda x'(0) . $$
从左边乘以$y^{*}$。项$y^{*} A x'(0)$与$\lambda y^{*} x'(0)$相等，因此$y^{*} E x = \lambda'(0) \, y^{*} x$。最后，由$\lvert y^{*} E x \rvert \le \lVert y \rVert_2 \lVert E \rVert_2 \lVert x \rVert_2$和泰勒公式得到该界。
:::

这个界在一阶上可以取到：取$E = y x^{*} / (\lVert y \rVert_2 \lVert x \rVert_2)$得到$\lVert E \rVert_2 = 1$和$\lvert y^{*} E x \rvert = \lVert y \rVert_2 \lVert x \rVert_2$。在浮点运算中$\lVert E \rVert_2 \approx u \lVert A \rVert_2$，所以向后稳定的方法算出$\lambda$时误差约为$\kappa(\lambda) \, u \lVert A \rVert_2$。对@fig:evc-opening的三角矩阵，条件数从$2 \cdot 10^{6}$到$2.7 \cdot 10^{7}$，观察到的移动约为该界的$0.6$倍。

## 正规矩阵

对于正规矩阵，特征向量可以取为标准正交的，这时$\lambda$的左特征向量就是右特征向量：$A^{*} x = \bar\lambda x$。所以对每个单特征值都有$y = x$和$\kappa(\lambda) = 1$。这与 Bauer–Fike 的结论一致，因为$V$是酉矩阵。对于 Hermite 矩阵，有精确的结论，不只是一阶的：由 Weyl（@cor:man-weyl），对每个$k$都有$\lvert \lambda_k(A + E) - \lambda_k(A) \rvert \le \lVert E \rVert_2$，重特征值的情形也不更差。对称矩阵的特征值总是良态的，本章大量用到这一点。

## Jordan 块

没有完整特征向量集的重特征值，表现要差得多。A2 证明了（@prop:jor-perturbation），约当块$J_n(0)$中角落$(n, 1)$处的$\varepsilon$会把该特征值移到$n$个点$\varepsilon^{1/n} e^{2\pi i k/n}$。当$n = 6$且$\varepsilon = 10^{-6}$时，这是大小为$0.1$的移动。下面结果表明，任何小改动都不会更差。

::: proposition prop:evc-jordan-perturbation (任意小改动下的 Jordan 块) {lean="none: the proof needs a bound of the determinant of a perturbed Jordan block, and it is long"}
设$J = J_n(\lambda)$是 Jordan 块，并设$\lVert E \rVert_2 = \varepsilon \le 1/n$。则$J + E$的每个特征值$\mu$都满足$\lvert \mu - \lambda \rvert \le (n \varepsilon)^{1/n}$。
:::

::: proof
写成$J = \lambda I + N$，其中$N$是上移矩阵，即对角线上方的元素为 1，所以对$k < n$有$N^{n} = 0$和$\lVert N^{k} \rVert_2 = 1$。令$\delta = \lvert \mu - \lambda \rvert > 0$。则$J - \mu I = -(\mu - \lambda)(I - N/(\mu - \lambda))$，由有限几何级数得
$$ (J - \mu I)^{-1} = -\sum_{k = 0}^{n - 1} \frac{N^{k}}{(\mu - \lambda)^{k + 1}} , \qquad \lVert (J - \mu I)^{-1} \rVert_2 \le \sum_{k = 1}^{n} \delta^{-k} . $$
由于$J + E - \mu I = (J - \mu I)(I + (J - \mu I)^{-1} E)$是奇异的，$\lVert (J - \mu I)^{-1} E \rVert_2 \ge 1$。若$\delta > 1$，则和至多为$n/\delta$，从而$1 \le n\varepsilon/\delta < n \varepsilon \le 1$，矛盾。所以$\delta \le 1$，和至多为$n \delta^{-n}$，从而$1 \le n \delta^{-n} \varepsilon$。
:::

@fig:evc-jordan把角落处的改动与同样大小的随机改动作比较。随机改动在角落处权重较小，特征值移动也稍小，但量级$\varepsilon^{1/n}$相同。

::: figure fig:evc-jordan {fig=c1-evc-jordan width=0.5}
$J_6(0) + E$（$\lVert E \rVert_2 = 10^{-6}$）的特征值。强调色：$E = 10^{-6} e_6 e_1^{\mathsf T}$，即半径为$\varepsilon^{1/6} = 0.1$的圆上的六个点。灰色：30 个随机$E$。
:::

接近 Jordan 块的矩阵，例如@fig:evc-opening中的三角矩阵，特征值都是单的，但条件数极大。这时一阶界只对很小的改动成立；超过之后，@prop:evc-jordan-perturbation的行为起主导作用。

::: pitfall pit:evc-small-residual
小残差不代表特征值精确。若$\lVert A x - \mu x \rVert_2 = r$且$\lVert x \rVert_2 = 1$，则$\mu$是$A - r_{\mathrm{vec}} x^{*}$的精确特征值，其中$r_{\mathrm{vec}} = A x - \mu x$，即范数为$r$的改动。$\mu$中的误差仍可能为$\kappa(\lambda) r$。只有对正规矩阵，残差才是误差的界。
:::

::: check chk:evc-conditioning
1. 求$\kappa(\lambda)$，针对$\begin{pmatrix} 1 & 10 \\ 0 & 1.1 \end{pmatrix}$的两个特征值。
2. 为什么对实对称矩阵的每个单特征值都有$\kappa(\lambda) = 1$？
3. 对$J_4(0)$作大小为$10^{-12}$的改动。它的特征值最多能移动多远？
:::
