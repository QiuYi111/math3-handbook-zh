---
title: 左特征向量和右特征向量
---

本章中，$A$是复$n \times n$矩阵，$x^{*}$是共轭转置，$\lVert \cdot \rVert$是 2-范数。

## 左特征向量

::: definition def:ept-left-eigenvector (左特征向量)
$A$对应于特征值$\lambda$的**左特征向量**是一个非零向量$y \in \mathbb{C}^n$，满足$y^{*} A = \lambda y^{*}$。等价地，$A^{*} y = \bar{\lambda} y$。
:::

普通的特征向量此时称为右特征向量。每个特征值都有左特征向量，因为$A^{*}$的特征值是共轭的。

不同特征值的左、右特征向量互相正交：若$y^{*} A = \lambda y^{*}$且$A x = \mu x$，则$\lambda y^{*} x = y^{*} A x = \mu y^{*} x$。对于$A = V \Lambda V^{-1}$，$V^{-1}$的行向量是左特征向量，对应的特征值为$y_i^{*} x_i = 1$。

对于一个单特征值，$y^{*} x \ne 0$。为说明这一点，取单位右特征向量$x$和酉矩阵$Q = [x, Q_2]$。于是
$$ Q^{*} A Q = \begin{pmatrix} \lambda & w^{*} \\ 0 & B \end{pmatrix} , \qquad w^{*} = x^{*} A Q_2 , \quad B = Q_2^{*} A Q_2 . $$ {#eq:ept-block}
当$\lambda$为单特征值时，$\lambda I - B$可逆，且$(1, w^{*} (\lambda I - B)^{-1})$是块矩阵的左特征向量。回到原基下，
$$ y = x + Q_2 (\lambda I - B)^{-*} w , \qquad y^{*} x = 1 . $$ {#eq:ept-left-formula}
对于具有单个若尔当块的多重特征值，$y^{*} x = 0$代替（@exr:ept-kappa-2x2）。

## 单特征值的条件数

C1 将单特征值的条件数定义为$\kappa(\lambda) = \lVert y \rVert \lVert x \rVert / \lvert y^{*} x \rvert$（@def:evc-eigenvalue-condition）。它证明了$A + tE$有特征值$\lambda(t)$，且满足$\lambda'(0) = y^{*} E x / y^{*} x$（@prop:evc-condition-first-order）。对$(A + t E) x(t) = \lambda(t) x(t)$求导（在单根处它是光滑的），得到
$$ E x + A x'(0) = \lambda'(0) x + \lambda x'(0) . $$
乘以$y^{*}$可消去含有$x'(0)$的项，留下$y^{*} E x = \lambda'(0) \, y^{*} x$。

不等式$\lvert \lambda'(0) \rvert \le \kappa(\lambda) \lVert E \rVert$中的等号可由$E = y x^{*} / (\lVert y \rVert \lVert x \rVert)$达到。当$y$是$x$的倍数时，不等式取到最小值 1；正规矩阵的每个特征值都是这样。

对于行向量为$(1, c)$和$(0, 2)$的矩阵，特征值1具有$x = e_1$和$y = (1, -c)$，所以
$$ \kappa(1) = \sqrt{1 + c^{2}} . $$ {#eq:ept-kappa-2x2}
特征值2具有相同的条件数。

在@fig:ept-random-perturbations中，面板 (b) 的上三角矩阵$T$的特征值，其条件数依次为 15.8、76.7、177.8、195.9 和 79.8。它们的移动幅度可达$0.105$，约为一阶估计$195.9 \cdot 10^{-3}$的一半。

::: figure fig:ept-random-perturbations {fig=c3-ept-random-perturbations width=0.9}
$A + E$的特征值对于100个随机复数$E$，其中$\lVert E \rVert = 10^{-3}$（灰色）和$A$（黑色）。(a) $A = \operatorname{diag}(1, 2, 3, 4, 5)$：云团的半径最多为$10^{-3}$。(b) $A = T$，上三角矩阵，对角线元素相同，且所有上三角部分的元素均为5。云团随$\kappa(\lambda_i)$增大而扩展，最大移动量为$0.105$。
:::

若$V$的各列$x_i$都是单位向量，则$V^{-1}$的各行$y_i^{*}$给出$\kappa(\lambda_i) = \lVert y_i \rVert \le \kappa(V)$。因此$\kappa(V)$同时控制所有特征值的条件数。

## 较大的条件数意味着一个附近的双重特征值

$\kappa(\lambda)$很大，意味着$A$接近某个有重特征值的矩阵。威尔金森证明 [@wilkinson1972]：若$\kappa(\lambda) > 1$，则存在$E$，使
$$ \lVert E \rVert \le \frac{\lVert A \rVert}{\sqrt{\kappa(\lambda)^{2} - 1}} $$ {#eq:ept-wilkinson}
得$A + E$有重特征值。对于@eq:ept-kappa-2x2中$c$很大的矩阵，这个界约为$\lVert A \rVert / c \approx 1$，但只设角元$-1 / (4 c)$就够了（@exr:ept-wilkinson）。

## 特征向量的条件

当一个特征向量与其他特征值对应的特征向量接近时，它是敏感的。在@eq:ept-block对应的基下，写出$Q^{*} E Q$，它的分块为$e_{11}$、$e_{12}^{*}$、$e_{21}$和$E_{22}$。扰动后的特征向量形如$Q (1, p(t))$，其中$p(0) = 0$。特征值方程的第二块行是
$$ t e_{21} + (B + t E_{22}) p(t) = \lambda(t) p(t) . $$
在$t = 0$处求导，得$(\lambda I - B) p'(0) = e_{21}$，所以
$$ \lVert p'(0) \rVert \le \frac{\lVert E \rVert}{\sigma_{\min}(B - \lambda I)} . $$ {#eq:ept-eigenvector-condition}
$x$与扰动后的特征向量之间的夹角，正切为$\lVert p(t) \rVert$。当$A$为厄米矩阵时，$\sigma_{\min}(B - \lambda I)$是$\lambda$到其他特征值的距离。两个接近的特征值使两个特征向量都敏感，但它们张成的平面不敏感（@sec:ept-subspaces）。

`examples/C3/pspec/`中的`EigenCondition`在计算得到的特征值$\mu$处计算$\kappa(\lambda)$。

::: algorithm alg:ept-eigencondition (特征值的条件数)
1. 用部分主元法分解$A - \mu I = P L U$，把小于$\varepsilon_{\mathrm{mach}} \lVert A \rVert_F$的主元替换为该值
2. $x \leftarrow$一个单位起始向量；重复三次：解$(A - \mu I) z = x$，并令$x \leftarrow z / \lVert z \rVert$
3. 用同样方式分解$A^{*} - \bar{\mu} I$，并通过三次相同的迭代求出单位向量$y$
4. 返回$\kappa = 1 / \lvert y^{*} x \rvert$，同时输出向量$x$和$y$
:::

这些测试检查@eq:ept-kappa-2x2，并对@sec:ept-pseudospectra的 Grcar 矩阵得到 16 到$1.5 \cdot 10^{4}$之间的条件数。

::: check chk:ept-left-right
1. 求各行分别为$(1, c)$和$(0, 2)$的矩阵中特征值 2 的左特征向量，并验证它的条件数为$\sqrt{1 + c^{2}}$。
2. 为什么对于厄米矩阵的每个特征值都有$\kappa(\lambda) = 1$？
3. 对于特征值为 1、1.001 和 5 的厄米矩阵，当 $\lVert E \rVert = 10^{-6}$时，特征值为 1 的特征向量的第一阶角最大可以多大？
:::
