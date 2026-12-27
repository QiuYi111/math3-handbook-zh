---
title: 从矩阵群导出李代数
---

本节使第1.1节的图景变得精确。过单位元的曲线$e^{tX}$具有切向量$X$，这些切向量构成第1.3节的经典李代数。

## 矩阵群中的曲线

我们使用可逆矩阵$GL_n(\mathbb{R})$、行列式为$1$的矩阵$SL_n(\mathbb{R})$、满足$g^{\mathsf T} g = I$的正交矩阵$O_n$，以及$O_3$中的旋转$SO(3)$。我们还使用A2的辛群$Sp_{2n}(\mathbb{R})$，满足$g^{\mathsf T} J_n g = J_n$。

矩阵指数@def:matrix-exponential在这些群中给出曲线。$e^{tX}$的元素是关于$t$的幂级数，对所有$t$收敛。$e^{tX}$的导数是$X e^{tX}$，且$e^{tX} e^{-tX} = I$（@thm:linear-ode）。所以，$t \mapsto e^{tX}$是$GL_n(\mathbb{R})$中的曲线，在$t = 0$处取值为$I$，切向量为$X$。此外，$(e^{X})^{\mathsf T} = e^{X^{\mathsf T}}$。

若$X \in \mathfrak{so}_n$，则$X^{\mathsf T} = -X$，且$(e^{tX})^{\mathsf T} = e^{-tX} = (e^{tX})^{-1}$。所以$e^{tX} \in O_n$。若$X \in \mathfrak{sp}_{2n}$，则$X^{\mathsf T} J_n = J_n(-X)$。由归纳法得$(X^{\mathsf T})^k J_n = J_n (-X)^k$，再把级数相加，得$e^{tX^{\mathsf T}} J_n = J_n e^{-tX}$。所以$(e^{tX})^{\mathsf T} J_n e^{tX} = J_n e^{-tX} e^{tX} = J_n$，且$e^{tX} \in Sp_{2n}(\mathbb{R})$。

::: proposition prop:lalg-det-exp (矩阵指数的行列式) {lean="none: the proof triangularizes the matrix over ℂ and takes the exponential of a triangular matrix; the proof is long"}
对于每个实或复$n \times n$矩阵$X$，都有$\det e^{X} = e^{\operatorname{tr} X}$。
:::

::: proof
在$\mathbb{C}$上应用@thm:inv-triangularization，得$X = PTP^{-1}$，其中$T$是上三角矩阵，对角线上的特征值为$\lambda_1, \dots, \lambda_n$。在@thm:exp-diagonal的论证中，用$T$代替对角矩阵，得到$e^{X} = Pe^{T}P^{-1}$。因为$T^k$是上三角矩阵，对角线元素为$\lambda_i^k$，所以$e^{T}$是上三角矩阵，对角线元素为$e^{\lambda_i}$。由@prop:triangular-det得$\det e^{X} = \det e^{T} = e^{\lambda_1 + \dots + \lambda_n} = e^{\operatorname{tr} X}$，因为相似矩阵有相同的行列式和相同的迹。
:::

所以 $\det e^{tX} = e^{t \operatorname{tr} X}$，满足$X \in \mathfrak{sl}_n$的曲线$e^{tX}$始终留在$SL_n(\mathbb{R})$中。

::: example ex:lalg-exp-sl2 ($SL_2$中的曲线)
对于@eq:lalg-efh的基，$e^2 = 0$给出$e^{te} = I + te$，即行为$(1, t)$和$(0, 1)$的剪切。对角矩阵$h$给出$e^{th} = \operatorname{diag}(e^{t}, e^{-t})$。两者的行列式都是$1$。对于迹不等于$0$的矩阵，取$X$，其行为$(1, 1)$和$(0, 2)$。它的特征值是$1$和$2$，$e^{X}$的行是$(e, e^2 - e)$和$(0, e^2)$，其中元素里的$e$是欧拉数。它的行列式是$e^3 = e^{\operatorname{tr} X}$。
:::

## 单位元处的切向量

反过来，设$g(t)$是可微的矩阵曲线，满足$g(0) = I$，并令$X = g'(0)$。矩阵函数的乘积法则成立，但必须保持因子的顺序。

1. 若$g(t) \in O_n$对所有$t$成立，则$g(t)^{\mathsf T} g(t) = I$在$t = 0$处的导数为$X^{\mathsf T} + X = 0$。因此$X \in \mathfrak{so}_n$。
2. 若$g(t) \in Sp_{2n}(\mathbb{R})$对所有$t$成立，则$g(t)^{\mathsf T} J_n g(t) = J_n$在$t = 0$处的导数为$X^{\mathsf T} J_n + J_n X = 0$。因此$X \in \mathfrak{sp}_{2n}$。
3. 若$g(t) \in SL_n(\mathbb{R})$对所有$t$成立，就把$\det g(t)$写成对排列$\sigma$求和的$\operatorname{sgn}(\sigma) \prod_i g_{i\sigma(i)}(t)$。对于$\sigma \ne \mathrm{id}$，乘积中有两个因子在$t = 0$处为零，所以它在那里的导数为$0$。对角项乘积在$0$处的导数是$\operatorname{tr} X$。所以$0 = (\det g)'(0) = \operatorname{tr} X$，且$X \in \mathfrak{sl}_n$。

用曲线$e^{tX}$来看，$O_n$、$SL_n(\mathbb{R})$和$Sp_{2n}(\mathbb{R})$在$I$处的切向量恰好分别是$\mathfrak{so}_n$、$\mathfrak{sl}_n(\mathbb{R})$和$\mathfrak{sp}_{2n}(\mathbb{R})$，而$GL_n(\mathbb{R})$的切向量是$\mathfrak{gl}_n(\mathbb{R})$的全部元素。对于$X \in \mathfrak{so}_3$，有$\det e^{tX} = e^{t \operatorname{tr} X} = 1$，所以$SO(3)$的切向量与$O_3$相同（@fig:lalg-tangent）。

::: figure fig:lalg-tangent {fig=a9-lalg-tangent width=0.8}
$SL_2(\mathbb{R})$中行为$(1 + a, b)$和$(b, 1 + d)$的对称矩阵构成曲面$(1 + a)(1 + d) - b^2 = 1$。它在原点$I$处的切平面是$a + d = 0$。曲线$e^{th}$位于该曲面上，并与$h$的直线相切。
:::

## 群交换子

::: proposition prop:lalg-group-commutator (群交换子) {lean="none: an expansion of exponentials to second order; the analysis of the error terms is long"}
设$X$和$Y$为实$n \times n$矩阵，并定义$C(t) = e^{tX} e^{tY} e^{-tX} e^{-tY}$。则
$$ C(t) = I + t^2 [X, Y] + t^3 R(t) , $$ {#eq:lalg-group-commutator}
其中，$R(t)$的每个元素是关于$t$的幂级数，对所有$t$收敛。特别地，$R(t)$在$|t| \le 1$上有界。
:::

::: proof
四个因子的每个元素都是关于$t$的幂级数，对所有$t$收敛，由@prop:ps-product可知，乘积的每个元素也收敛。所以，对某些矩阵$C_k$，有$C(t) = \sum_{k \ge 0} t^k C_k$。把四个因子写成$I + tA_m + \frac12 t^2 A_m^2 + \dots$，其中$m = 1, 2, 3, 4$，且$A_1 = X$、$A_2 = Y$、$A_3 = -X$和$A_4 = -Y$。则$C_0 = I$，$C_1 = A_1 + A_2 + A_3 + A_4 = 0$。次数为$2$的项可以取一个因子的$t^2$部分，或按顺序$m < m'$取两个因子的$t$部分：
$$ C_2 = \tfrac12 \sum_m A_m^2 + \sum_{m < m'} A_m A_{m'} = (X^2 + Y^2) + (XY - X^2 - XY - YX - Y^2 + XY) = XY - YX . $$
令$R(t) = \sum_{k \ge 3} t^{k - 3} C_k$。它的元素对所有$t$收敛，$C(t)$的元素也是如此，所以它们在$[-1, 1]$上连续且有界。
:::

$X$、$Y$、$-X$ 和 $-Y$ 四个步骤无法闭合。缺口在 $t^2 [X, Y]$ 到 $t^3$（@fig:lalg-group-commutator）阶项。若 $X$ 和 $Y$ 是某组 $G$ 上的切向量，则 $C(t) \in G$，且曲线 $s \mapsto C(\sqrt{s})$、$s \ge 0$ 在 $s = 0$ 处具有单侧导数 $[X, Y]$。上述计算仅需单侧导数。因此，两个切向量的括号仍是一个切向量。

::: figure fig:lalg-group-commutator {fig=a9-lalg-group-commutator width=0.85}
点$\mathbf{e}_1$依次经$e^{-tY}$、$e^{-tX}$、$e^{tY}$和$e^{tX}$移动，对于$X = L_1$、$Y = L_2$和$t = 0.5$，从正$x$轴观察。最终到达$C(t)\mathbf{e}_1 = (0.972, 0.226, 0.065)$，与预测值$t^2 L_3 \mathbf{e}_1 = 0.25\,\mathbf{e}_2$相差$0.237$。
:::

::: check chk:lalg-matrix-groups
1. 计算 $e^{tL_3}$，并验证其位于 $SO(3)$之中。
2. 使用@prop:lalg-det-exp证明对于每一个方阵$X$，$e^{X}$都是可逆的。
3. 对于$\mathfrak{sl}_2$中的$X = e$和$Y = f$，$C(t)$的$t^2$项是什么？
:::
