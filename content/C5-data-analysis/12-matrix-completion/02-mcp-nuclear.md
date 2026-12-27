---
title: 核范数
---

对角矩阵 $\operatorname{diag}(x)$ 的秩等于其 $x$ 中非零项的个数。第四章的 lasso 将此计数替换为 1-范数 $\sum_i |x_i|$，该范数是凸函数。对于一般矩阵，相同的步骤将非零奇异值的个数替换为其和。

## 定义

写出$\langle A, B \rangle = \operatorname{tr}(A^{\mathsf T} B)$表示实$m \times n$矩阵的内积，使得$\langle A, A \rangle = \lVert A \rVert_F^2$。设$\nu = \min(m, n)$。

::: definition def:mcp-nuclear (核范数)
设$A \in \mathbb{R}^{m \times n}$的奇异值为$\sigma_1 \ge \dots \ge \sigma_\nu \ge 0$。$A$的**核范数**（也称**迹范数**）是
$$ \lVert A \rVert_* = \sum_{i=1}^\nu \sigma_i . $$
:::

::: lean def:mcp-nuclear
:::

它是@def:cond-schatten的 Schatten 1-范数，因此是酉不变范数，@cor:eym-nuclear给出了它的最佳低秩近似。对满足$\lVert B \rVert_2 \le 1$的$B$，迹不等式@eq:cond-trace-inequality给出$|\langle B, A \rangle| \le \sum_i \sigma_i(A) \sigma_i(B) \le \lVert A \rVert_*$。若$A = U \Sigma V^{\mathsf T}$，矩阵$B = U V^{\mathsf T}$能达到这个上界。因此，与 C3 中的对偶情形一样，
$$ \lVert A \rVert_* = \max \{ \langle B, A \rangle : \lVert B \rVert_2 \le 1 \} , $$ {#eq:mcp-dual}
并且核范数是谱范数的对偶范数（@def:cond-dual-norm）。半正定矩阵的特征值就是它的奇异值，因此它的核范数等于它的迹（@exr:mcp-psd-trace）。这解释了它的第二个名称。

下一个结果说明：在谱单位球上，任何不超过秩函数的凸函数都不大于核范数。我们陈述这个结果，但不加证明。

::: proposition prop:mcp-fazel (秩的凸包) {lean="none: Mathlib has no singular value decomposition of a rectangular matrix, so no nuclear norm and no spectral norm"}
设 $\mathcal{B} = \{ A \in \mathbb{R}^{m \times n} : \lVert A \rVert_2 \le 1 \}$。若 $g \colon \mathcal{B} \to \mathbb{R}$是凸函数且 $g(A) \le \operatorname{rank} A$对所有 $A \in \mathcal{B}$成立，则 $g(A) \le \lVert A \rVert_*$对所有 $A \in \mathcal{B}$[@fazel2002]成立。
:::

核范数本身就是一个这样的$g$：在$\mathcal{B}$上，总有$\sigma_i(A) \le 1$，所以$\lVert A \rVert_* = \sum_{i \le \operatorname{rank} A} \sigma_i(A) \le \operatorname{rank} A$。因此它是$\mathcal{B}$上不超过秩函数的最大凸函数，也就是秩函数的凸包。

@fig:mcp-balls比较对称$2 \times 2$矩阵上的单位球。在对角矩阵上，核范数球是平方$|x| + |z| \le 1$，其四个顶点位于坐标轴上，这些顶点对应秩为一的矩阵。一个与一般位置直线相交的小球，首先在顶点处接触该直线，因此选取一个秩为一的矩阵。

::: figure fig:mcp-balls {fig=c5-mcp-balls width=0.95}
核范数（阴影部分）、Frobenius 范数和谱范数（虚线）在对称$2 \times 2$矩阵上的单位球。(a) 对角矩阵$\operatorname{diag}(x, z)$。(b) 迹为$\frac12$的矩阵，在所选坐标下，这些单位球是半径分别为$\frac12$、$\frac{\sqrt 7}{4}$和$\frac34$的圆盘，而秩为一的矩阵构成半径为$\frac14$的圆。圆内较暗的圆盘包含半正定矩阵，在圆内，核范数等于迹$\frac12$。
:::

## 次梯度

核范数在低秩矩阵处不可导，如同$|x|$在0处一样。其次微分（@def:cvxf-subgradient）是一个集合。

::: theorem thm:mcp-subdifferential (核范数的次微分) {lean="none: Mathlib has no singular value decomposition of a rectangular matrix, so no nuclear and spectral norms, from which the subdifferential is built"}
设$A \in \mathbb{R}^{m \times n}$的秩为$r$，其紧奇异值分解为$A = U_r \Sigma_r V_r^{\mathsf T}$，其中$U_r \in \mathbb{R}^{m \times r}$，$V_r \in \mathbb{R}^{n \times r}$。则
$$ \partial \lVert A \rVert_* = \{ G : \lVert G \rVert_2 \le 1 , \ \langle G, A \rangle = \lVert A \rVert_* \} = \{ U_r V_r^{\mathsf T} + W : U_r^{\mathsf T} W = 0 , \ W V_r = 0 , \ \lVert W \rVert_2 \le 1 \} . $$
:::

::: proof
*第一组。* $G$是次梯度，当且仅当$\lVert B \rVert_* \ge \lVert A \rVert_* + \langle G, B - A \rangle$对所有$B$成立。若$\lVert G \rVert_2 \le 1$且$\langle G, A \rangle = \lVert A \rVert_*$，则由@eq:mcp-dual可知右边为$\langle G, B \rangle \le \lVert B \rVert_*$。反过来，$B = 0$推出$\langle G, A \rangle \ge \lVert A \rVert_*$，$B = 2A$推出$\langle G, A \rangle \le \lVert A \rVert_*$。于是不等式变成$\langle G, B \rangle \le \lVert B \rVert_*$，而$B = x y^{\mathsf T}$取单位向量$x, y$，得到$x^{\mathsf T} G y \le 1$，所以$\lVert G \rVert_2 \le 1$。

*第二组。* 设$G$属于第一组，其列分别为$u_i$的$U_r$和$v_i$的$V_r$。则$\sum_{i \le r} \sigma_i \, u_i^{\mathsf T} G v_i = \langle G, A \rangle = \sum_{i \le r} \sigma_i$，每一个$u_i^{\mathsf T} G v_i \le 1$，以及每一个$\sigma_i > 0$。因此$u_i^{\mathsf T} G v_i = 1$。由于$\lVert G v_i \rVert \le 1$，Cauchy-Schwarz 不等式取等时有$G v_i = u_i$，同样地有$G^{\mathsf T} u_i = v_i$。令$W = G - U_r V_r^{\mathsf T}$。则$W V_r = U_r - U_r = 0$和$U_r^{\mathsf T} W = V_r^{\mathsf T} - V_r^{\mathsf T} = 0$。在$P = V_r V_r^{\mathsf T}$下，有$W = W(I - P) = G(I - P)$，所以$\lVert W \rVert_2 \le 1$。

反过来，设$G = U_r V_r^{\mathsf T} + W$，如第二组中那样。则$\langle W, A \rangle = \operatorname{tr}(W^{\mathsf T} U_r \Sigma_r V_r^{\mathsf T}) = 0$且$\langle U_r V_r^{\mathsf T}, A \rangle = \operatorname{tr} \Sigma_r = \lVert A \rVert_*$。把一个向量写成$x = V_r a + y$，其中$V_r^{\mathsf T} y = 0$。则$G x = U_r a + W y$，且两项正交，因为$U_r^{\mathsf T} W = 0$。所以$\lVert G x \rVert^2 = \lVert a \rVert^2 + \lVert W y \rVert^2 \le \lVert a \rVert^2 + \lVert y \rVert^2 = \lVert x \rVert^2$。
:::

在$A = 0$处，次微分是谱单位球。若$A$的秩为满秩$\nu$，则$U_r$或$V_r$是方阵且正交，因此$W = 0$，核范数的梯度为$U_r V_r^{\mathsf T}$。

## 变分形式

秩至多为$k$的矩阵是乘积$U V^{\mathsf T}$，其中每个因子有$k$列。核范数是这种乘积的最小代价。

::: theorem thm:mcp-variational (核范数的变分形式) {lean="none: Mathlib has no singular value decomposition of a rectangular matrix, so no nuclear norm"}
设 $Z \in \mathbb{R}^{m \times n}$ 和 $k \ge \operatorname{rank} Z$。则
$$ \lVert Z \rVert_* = \min \Big\{ \tfrac12 \big( \lVert U \rVert_F^2 + \lVert V \rVert_F^2 \big) : U \in \mathbb{R}^{m \times k} , \ V \in \mathbb{R}^{n \times k} , \ U V^{\mathsf T} = Z \Big\} . $$ {#eq:mcp-variational}
:::

::: proof
设$Z = U_z \Sigma V_z^{\mathsf T}$为秩为$r$的紧奇异值分解。若$U V^{\mathsf T} = Z$，则
$$ \lVert Z \rVert_* = \operatorname{tr}(U_z^{\mathsf T} Z V_z) = \langle U^{\mathsf T} U_z , V^{\mathsf T} V_z \rangle \le \lVert U^{\mathsf T} U_z \rVert_F \, \lVert V^{\mathsf T} V_z \rVert_F \le \lVert U \rVert_F \, \lVert V \rVert_F \le \tfrac12 \big( \lVert U \rVert_F^2 + \lVert V \rVert_F^2 \big) , $$
由柯西-施瓦茨不等式可知，因为$U_z$和$V_z$的列向量正交归一，且由$2st \le s^2 + t^2$。取$U = [U_z \Sigma^{1/2}, 0]$和$V = [V_z \Sigma^{1/2}, 0]$，其中$k - r$为零列。则$U V^{\mathsf T} = Z$和$\lVert U \rVert_F^2 = \lVert V \rVert_F^2 = \operatorname{tr} \Sigma = \lVert Z \rVert_*$，因此最小值被达到。
:::

该定理将核范数的惩罚转化为对两个因子的岭型惩罚。@sec:mcp-als中使用了它。

::: check chk:mcp-nuclear
1. 求$\operatorname{diag}(3, -4)$的核范数，以及所有元素均为1的$2 \times 2$矩阵的核范数。
2. 给出$\lVert \cdot \rVert_*$在$e_1 e_1^{\mathsf T} \in \mathbb{R}^{2 \times 2}$处除$e_1 e_1^{\mathsf T}$以外的一个次梯度。
3. 对于$Z$，其行分别为$(1, 2)$和$(2, 4)$，求出$U$和$V$，它们各为一列，使@eq:mcp-variational达到最小值。
:::
