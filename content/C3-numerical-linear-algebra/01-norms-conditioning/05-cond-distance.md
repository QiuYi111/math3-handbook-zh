---
title: 到奇点的距离
---

开篇矩阵接近一个奇异矩阵：把它的最后一个元素改成$10^{-10}$后，两行就相等了。它条件数很大并非偶然。条件数衡量的正是一个矩阵离奇异矩阵有多近。

## 加斯尼尔和卡汉定理

对于可逆矩阵$A$和一种算子范数，矩阵$A$的**到奇异矩阵的距离**是
$$ \operatorname{dist}(A) = \min \{ \lVert \Delta A \rVert : A + \Delta A \text{ is singular} \} , $$ {#eq:cond-distance}
而$\operatorname{dist}(A)/\lVert A \rVert$是相对距离。最小值存在，因为奇异矩阵构成一个闭集，满足$\lVert \Delta A \rVert \le \lVert A \rVert$的矩阵构成一个有界闭集，而且这个集合包含$\Delta A = -A$。

::: theorem thm:cond-gastinel-kahan (加斯尼尔和卡汉)
设$A$可逆。在每一种算子范数下，
$$ \operatorname{dist}(A) = \frac{1}{\lVert A^{-1} \rVert} , \qquad \frac{\operatorname{dist}(A)}{\lVert A \rVert} = \frac{1}{\kappa(A)} . $$ {#eq:cond-gastinel-kahan}
一个最接近的奇异矩阵是$A + \Delta A$，其中$\Delta A = -w y^* / \lVert A^{-1} \rVert$，$\lVert w \rVert = 1$，$\lVert A^{-1} w \rVert = \lVert A^{-1} \rVert$，而$y$是$A^{-1} w$的对偶向量。
:::

::: proof
若$\lVert \Delta A \rVert < 1/\lVert A^{-1} \rVert$，则$\lVert A^{-1} \rVert \, \lVert \Delta A \rVert < 1$，且由@lem:man-near-invertible可知$A + \Delta A$可逆。因此$\operatorname{dist}(A) \ge 1/\lVert A^{-1} \rVert$。

对于另一个不等式，设$w$、$x = A^{-1} w$和$y$如命题所述，从而有$\lVert x \rVert = \lVert A^{-1} \rVert$、$y^* x = \lVert x \rVert$和$\lVert y \rVert_D = 1$。向量$w$存在，因为@eq:cond-operator-norm中的最大值可以取到；由@prop:cond-dual-dual可知$y$存在。取$\Delta A = -w y^* / \lVert x \rVert$，则
$$ (A + \Delta A) x = w - w \, \frac{y^* x}{\lVert x \rVert} = 0 , $$
并且$x \ne 0$，所以$A + \Delta A$是奇异矩阵。由@lem:cond-rank-one得$\lVert \Delta A \rVert = \lVert w \rVert \, \lVert y \rVert_D / \lVert x \rVert = 1/\lVert A^{-1} \rVert$。
:::

所以，满足$\kappa(A) = 10^{10}$的矩阵，只要做$10^{-10}$的相对变化就会变成奇异矩阵，而任何更小的变化都做不到。若$\kappa(A) u \ge 1$，则把$A$的元素舍入到双精度，就可能得到一个奇异矩阵。这样的矩阵在工作精度下就是奇异的，任何方法都无法把它和奇异矩阵区分开。

例：对于$A$，在$\infty$-范数下，设两行为$(1, 2)$和$(3, 4)$，$\lVert A^{-1} \rVert_\infty = 3$。如同@sec:cond-problems中那样，取$w = (-1, 1)$、$x = (3, -2)$和$y = (1, 0)$。则$\Delta A = -\frac13 w y^{\mathsf T}$的两行为$(\frac13, 0)$和$(-\frac13, 0)$，$A + \Delta A$的两行为$(\frac43, 2)$和$(\frac83, 4)$。其行列式为$\frac{16}{3} - \frac{16}{3} = 0$，并且$\lVert \Delta A \rVert_\infty = \frac13$。

## 2-范数

在 2-范数下，由@eq:svd-inverse得$\lVert A^{-1} \rVert_2 = 1/\sigma_n$，因此$\operatorname{dist}_2(A) = \sigma_n$。证明中的构造给出了 A1 的最接近奇异矩阵。取$w = u_n$，即最后一个左奇异向量。则$x = A^{-1} u_n = v_n / \sigma_n$，其对偶向量为$y = v_n$，且$\Delta A = -\sigma_n u_n v_n^*$。这就是 Eckart–Young 定理（@thm:eckart-young）在秩为$n - 1$时的矩阵。删去奇异值分解的最后一项，就得到 2-范数和 Frobenius 范数下的最接近奇异矩阵。

对于具有$\delta = 10^{-10}$的开篇矩阵，其奇异值为$\sigma_1 \approx 2$和$\sigma_2 \approx 5 \cdot 10^{-11}$。所以$\kappa_2(A) \approx 4 \cdot 10^{10}$，最接近的奇异矩阵的 2-范数距离为$5 \cdot 10^{-11}$，相对距离为$2.5 \cdot 10^{-11}$。norms 包`norms`中的测试`TestDistance`检验这个矩阵是否满足$\sigma_2 = 1/\lVert A^{-1} \rVert_2$，两边都用`SingularValues`的 Jacobi 方法计算。

@fig:cond-distance在$2 \times 2$矩阵的平面中展示了这个定理。该平面经过$A = \operatorname{diag}(2, 0.5)$，平面上的点是$A + s E_1 + t E_2$，其中$E_1$和$E_2$关于 Frobenius 内积正交归一。由于$\det(A + s E_1 + t E_2) = 2(0.5 + s) - t^2/2$，该平面中的奇异矩阵构成一条抛物线。

::: figure fig:cond-distance {fig=c3-cond-distance width=0.7}
由矩阵$A + s E_1 + t E_2$构成的平面经过$A = \operatorname{diag}(2, 0.5)$，其中$E_1 = e_2 e_2^{\mathsf T}$，$E_2 = (e_1 e_2^{\mathsf T} + e_2 e_1^{\mathsf T})/\sqrt2$。该平面中的奇异矩阵构成抛物线$s = t^2/4 - 0.5$。以$A$为圆心、半径为$\sigma_2 = 0.5$的圆盘只在顶点——矩阵$A - \sigma_2 u_2 v_2^{\mathsf T} = \operatorname{diag}(2, 0)$——处与它相切。
:::

第六章以同样的方式把特征值的条件数与距离联系起来：一个条件数很大的特征值，所在的矩阵接近一个具有二重特征值的矩阵。

::: check chk:cond-distance
1. 求$\operatorname{diag}(3, 0.01)$到奇异矩阵的 2-范数距离，并求一个最接近的奇异矩阵。
2. 求 $\operatorname{dist}_\infty(A)$ 的 $A$，使用行 $(1, 1)$ 和 $(1, 2)$。
3. 若$\kappa_\infty(A) = 10^{20}$，一个双精度程序能否判断$A$是否奇异？解释。
:::
