---
title: 线性系统的扰动
---

计算机以接近$10^{-16}$的相对误差存储$A$和$b$，并在每一步舍入。因此，计算得到的$Ax = b$的解，最多只是附近某个系统的精确解。本节回答两个问题。附近系统的解与$x$相差多远？给定的$y$精确求解的是哪个附近的系统？A1 在@eq:condition-bound中仅限制了$b$变化的影响。而这里$A$也会变化，且范数可以是任意算子范数。

对于可逆的$A$和一个算子范数，条件数为$\kappa(A) = \lVert A \rVert \, \lVert A^{-1} \rVert$。对2-范数，它是$\sigma_1 / \sigma_n$，即@def:condition-number的个数；当范数重要时，我们写作$\kappa_1$、$\kappa_2$和$\kappa_\infty$。总有$\kappa(A) \ge 1$，因为$1 = \lVert I \rVert \le \lVert A \rVert \, \lVert A^{-1} \rVert$。

::: lemma lem:man-near-invertible (接近可逆矩阵的矩阵)
设$A$可逆，且在算子范数下$\lVert A^{-1} \rVert \, \lVert E \rVert < 1$成立。则$A + E$可逆，且
$$ \lVert (A + E)^{-1} \rVert \le \frac{\lVert A^{-1} \rVert}{1 - \lVert A^{-1} \rVert \, \lVert E \rVert} . $$
:::

::: proof
$A + E = A (I + A^{-1} E)$。由于$\lVert -A^{-1} E \rVert \le \lVert A^{-1} \rVert \, \lVert E \rVert < 1$，由@prop:man-neumann可知$I + A^{-1} E$可逆，其逆的范数至多为$1 / (1 - \lVert A^{-1} \rVert \, \lVert E \rVert)$。则$(A + E)^{-1} = (I + A^{-1} E)^{-1} A^{-1}$。
:::

::: lean lem:man-near-invertible
:::

所以，每个满足$\lVert E \rVert / \lVert A \rVert < 1 / \kappa(A)$的矩阵$A + E$都可逆：$1 / \kappa(A)$是$A$到奇异矩阵的相对距离的下界。对2-范数，这就是那个距离，正如 A1 用 Eckart–Young 定理得到的那样。

::: theorem thm:man-perturbation (线性系统的扰动) {lean="none: the proof needs the Neumann series bound for the inverse of A plus E in an operator norm, and it is long"}
设$A$可逆，$Ax = b$，且$b \ne 0$；又设$(A + E) y = b + e$，在算子范数下满足$\kappa(A) \lVert E \rVert / \lVert A \rVert < 1$。则
$$ \frac{\lVert y - x \rVert}{\lVert x \rVert} \le \frac{\kappa(A)}{1 - \kappa(A) \lVert E \rVert / \lVert A \rVert} \left( \frac{\lVert E \rVert}{\lVert A \rVert} + \frac{\lVert e \rVert}{\lVert b \rVert} \right) . $$ {#eq:man-perturbation}
:::

::: proof
将$Ax = b$从$(A + E) y = b + e$中减去，得到$(A + E)(y - x) = e - E x$。由@lem:man-near-invertible可知，
$$ \lVert y - x \rVert \le \frac{\lVert A^{-1} \rVert}{1 - \lVert A^{-1} \rVert \, \lVert E \rVert} \left( \lVert e \rVert + \lVert E \rVert \, \lVert x \rVert \right) . $$
除以$\lVert x \rVert$，并用$\lVert e \rVert / \lVert x \rVert \le \lVert A \rVert \, \lVert e \rVert / \lVert b \rVert$的形式使用$\lVert b \rVert \le \lVert A \rVert \, \lVert x \rVert$。然后写出$\lVert A^{-1} \rVert = \kappa(A) / \lVert A \rVert$。
:::

当数据的相对变化较小时，前面的因子接近$\kappa(A)$。因此，解的相对误差至多约为数据相对误差的$\kappa(A)$倍。@fig:man-perturbed-solutions展示了该界限的实际应用。解扩散的方向，正是$A$收缩最多的方向。

::: figure fig:man-perturbed-solutions {fig=a2-man-perturbed-solutions width=0.95}
$(A + E) y = b$的解$y$，其中$E$为 400 个随机矩阵，满足$\lVert E \rVert_2 = 0.01$和$b = A(1, 1)$，因此$x = (1, 1)$。（a）$A = \begin{bmatrix} 1 & 0.2 \\ 0.2 & 1 \end{bmatrix}$，$\kappa_2 = 1.5$：一小团圆形点云。（b）$A = \begin{bmatrix} 1 & 0.9 \\ 0.9 & 1 \end{bmatrix}$，$\kappa_2 = 19$：沿$(1, -1)$的细长点云，约长八倍。每个$y$都满足@eq:man-perturbation。
:::

## 残差与后向误差

设$y$为一个计算出的解。误差$y - x$未知，但@def:residual的残差$r = b - Ay$仅需一次乘法运算。由于$A(x - y) = r$，可得$\lVert x - y \rVert \le \lVert A^{-1} \rVert \, \lVert r \rVert$，结合$\lVert b \rVert \le \lVert A \rVert \, \lVert x \rVert$，
$$ \frac{\lVert y - x \rVert}{\lVert x \rVert} \le \kappa(A) \frac{\lVert r \rVert}{\lVert b \rVert} . $$ {#eq:man-residual-bound}
当$\kappa(A)$较大时，残差小并不意味着误差小。残差衡量的是另一回事：后向误差。

::: proposition prop:man-backward-error (解的后向误差) {lean="none: this library has not stated it yet: the proof is a computation with the rank one matrix r times y star"}
设$y \ne 0$且$r = b - Ay$。矩阵$E = r y^* / \lVert y \rVert_2^2$满足$(A + E) y = b$和$\lVert E \rVert_2 = \lVert r \rVert_2 / \lVert y \rVert_2$，且每个满足$(A + E') y = b$的$E'$都有$\lVert E' \rVert_2 \ge \lVert r \rVert_2 / \lVert y \rVert_2$。
:::

::: proof
$E y = r \, (y^* y) / \lVert y \rVert_2^2 = r$，所以$(A + E) y = Ay + r = b$。对于单位向量$z$，$\lVert E z \rVert_2 = |y^* z| \, \lVert r \rVert_2 / \lVert y \rVert_2^2$，由柯西不等式可知，它在$z = y / \lVert y \rVert_2$处最大。若$(A + E') y = b$，则$E' y = r$且$\lVert r \rVert_2 \le \lVert E' \rVert_2 \, \lVert y \rVert_2$。
:::

所以$y$精确求解的是一个系统，其矩阵与$A$相差$\lVert r \rVert_2 / (\lVert A \rVert_2 \lVert y \rVert_2)$（相对量）。若一种方法总能让这个数达到单位舍入误差$u = 2^{-53} \approx 1.1 \times 10^{-16}$的量级，那它就与数据允许的一样好。第14章称这种方法为后向稳定的。由@thm:man-perturbation知，此时误差约为$\kappa(A) u$，而@fig:man-error-bound对部分主元高斯消去法展示了这一点。

::: figure fig:man-error-bound {fig=a2-man-error-bound width=0.95}
在`float64`中，对41个阶数为12的矩阵用部分主元高斯消去法，$\kappa_2$从1到$10^{12}$。相对残差（圆圈）对每个矩阵都接近$u$。相对误差（点）随$\kappa_2$增大，沿直线$u \kappa_2$（虚线），并满足@eq:man-residual-bound。
:::

## 估算条件数

界限需要$\kappa(A)$，而$\lVert A^{-1} \rVert$似乎需要$A^{-1}$，其成本高于解本身。W. Hager 为 1-范数找到了一种绕开这一困难的方法[@hager1984]。函数$x \mapsto \lVert A^{-1} x \rVert_1$是凸函数，它在球$\lVert x \rVert_1 \le 1$上的最大值是$\lVert A^{-1} \rVert_1$，该最大值在角点$e_j$处取得，由@eq:man-norm-formulas给出。Hager 的方法从一个角点爬到另一个角点，每一步通过$A$和$A^{\mathsf T}$求解。一旦知道 A1 的 LU 分解，每一步只需约$n^2$次运算，几步就够了。对`examples/A2/cond`，函数`Cond1Estimate`就是做这件事的。在 A1 的希尔伯特矩阵$H_2, \dots, H_{10}$上，它对每个矩阵都找到了精确的$\kappa_1$，从 27 到$3.5 \times 10^{13}$。在 200 个随机矩阵上，它准确了 177 次，且结果从未低于真值的 0.58 倍。这足以判断丢失的有效数字。

::: check chk:man-perturbation
1. 求 $\kappa_\infty(A)$ 对 $A = \begin{bmatrix} 1 & 1 \\ 1 & 1.01 \end{bmatrix}$ 的导数。
2. 设$\kappa(A) = 10^8$，且计算解满足$\lVert r \rVert / \lVert b \rVert = 10^{-15}$。求相对误差的界。
3. 设$A = I$，$b = (1, 1)$。在满足$(A + E) y = b$的$y = (1, 0)$中，求 2-范数最小的$E$。
:::
