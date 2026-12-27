---
title: 最小二乘法
---

A1 在最小二乘意义下（@def:least-squares-solution）求解方程数多于未知数的方程组$A\mathbf{x} = \mathbf{b}$：最小二乘解使误差$\lVert A\mathbf{x} - \mathbf{b} \rVert$尽可能小。A1 用正交投影求出了它，并得到正规方程$A^{\mathsf T}A\hat{\mathbf{x}} = A^{\mathsf T}\mathbf{b}$（@thm:normal-equations）。这里，微积分把正规方程再次求出，把它看作$n$元函数的临界点。

## 误差作为函数

设$A$为一个$m \times n$矩阵，且$\mathbf{b} \in \mathbb{R}^m$。平方误差是
$$ E(\mathbf{x}) = \lVert A\mathbf{x} - \mathbf{b} \rVert^2 = \sum_{i=1}^{m} \big( (A\mathbf{x})_i - b_i \big)^2 , \qquad \mathbf{x} \in \mathbb{R}^n . $$
这是一个关于$\mathbf{x}$坐标变量的二次多项式。对于每一个$\mathbf{x}$和$\mathbf{h}$，向量$A(\mathbf{x} + \mathbf{h}) - \mathbf{b}$是$A\mathbf{x} - \mathbf{b}$与$A\mathbf{h}$的和，所以
$$ E(\mathbf{x} + \mathbf{h}) = E(\mathbf{x}) + 2 \, \mathbf{h}^{\mathsf T} A^{\mathsf T} (A\mathbf{x} - \mathbf{b}) + \lVert A\mathbf{h} \rVert^2 . $$ {#eq:ext-lsq-expansion}
中间项关于$\mathbf{h}$是一次的，最后一项最多为$\lVert A \rVert_F^2 \lVert \mathbf{h} \rVert^2$，由@eq:rn-frobenius-bound得证。因此中间项是导数，最后一项是二阶项：
$$ \nabla E(\mathbf{x}) = 2 A^{\mathsf T} (A\mathbf{x} - \mathbf{b}), \qquad H_E(\mathbf{x}) = 2 A^{\mathsf T} A . $$ {#eq:ext-lsq-gradient}
$E$的临界点是$A^{\mathsf T}A\mathbf{x} = A^{\mathsf T}\mathbf{b}$，即正规方程的解。

::: proposition prop:least-squares-minimum (最小二乘法作为最小值问题)
设$A$为一个$m \times n$矩阵，设$\mathbf{b} \in \mathbb{R}^m$，且设$E(\mathbf{x}) = \lVert A\mathbf{x} - \mathbf{b} \rVert^2$。

1. 一个点 $\hat{\mathbf{x}}$ 是函数 $E$ 的全局最小值点，当且仅当 $A^{\mathsf T}A\hat{\mathbf{x}} = A^{\mathsf T}\mathbf{b}$。
2. 如果$A$的列向量线性无关，则$A^{\mathsf T}A$是正定矩阵，且$\hat{\mathbf{x}} = (A^{\mathsf T}A)^{-1} A^{\mathsf T}\mathbf{b}$是$E$的唯一极小点。
:::

::: proof
1. 设 $A^{\mathsf T}A\hat{\mathbf{x}} = A^{\mathsf T}\mathbf{b}$。则 @eq:ext-lsq-expansion 在 $\hat{\mathbf{x}}$ 处的中间项为零，且
$$ E(\hat{\mathbf{x}} + \mathbf{h}) = E(\hat{\mathbf{x}}) + \lVert A\mathbf{h} \rVert^2 \ge E(\hat{\mathbf{x}}) \qquad \text{for all } \mathbf{h} . $$
所以$\hat{\mathbf{x}}$是一个全局最小点。反之，$E$在$\mathbb{R}^n$上的全局最小点由@thm:fermat-rn是临界点，因此$\nabla E(\hat{\mathbf{x}}) = \mathbf{0}$，这是由@eq:ext-lsq-gradient得到的正规方程。
2. 如果$A$的列向量线性无关，则$A\mathbf{h} \ne \mathbf{0}$成立于$\mathbf{h} \ne \mathbf{0}$。因此$\mathbf{h}^{\mathsf T}A^{\mathsf T}A\mathbf{h} = \lVert A\mathbf{h} \rVert^2 > 0$成立，且$A^{\mathsf T}A$是正定矩阵。它可逆（@thm:ata-invertible），正规方程有唯一解。由第1部分的显示可知，$E(\hat{\mathbf{x}} + \mathbf{h}) > E(\hat{\mathbf{x}})$成立于$\mathbf{h} \ne \mathbf{0}$，因此没有其他点能取得最小值。
:::

::: lean prop:least-squares-minimum
:::

该证明未使用二阶导数判别法：对于二次多项式，泰勒公式是精确的，@eq:ext-lsq-expansion直接展现了整个函数。由于$2A^{\mathsf T}A$是半正定的，$E$是凸函数，而@sec:ext-convex说明了每个临界点都是全局最小值。

## 拟合一个平面

::: example ex:ext-lsq-plane (过九个点的最佳平面)
九个测量值$z_i$是在网格$\{0, 1, 2\}^2$中的各点$(x_i, y_i)$处测得的：

| $(x, y)$ | $(0,0)$ | $(1,0)$ | $(2,0)$ | $(0,1)$ | $(1,1)$ | $(2,1)$ | $(0,2)$ | $(1,2)$ | $(2,2)$ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $z$ | 1 | 2 | 4 | 2 | 3 | 5 | 4 | 5 | 7 |

我们寻找一个平面$z = c_0 + c_1 x + c_2 y$，使垂直误差的平方和
$$ E(c_0, c_1, c_2) = \sum_{i=1}^{9} (c_0 + c_1 x_i + c_2 y_i - z_i)^2 $$
达到最小。矩阵$A$的各行是$(1, x_i, y_i)$。在网格上，$x$和$y$各自三次取到值$0, 1, 2$，因此$\sum x_i = \sum y_i = 9$、$\sum x_i^2 = \sum y_i^2 = 15$和$\sum x_i y_i = 3 \cdot 3 = 9$。这些数据给出$\sum z_i = 33$和$\sum x_i z_i = \sum y_i z_i = 42$。正规方程为
$$ \begin{bmatrix} 9 & 9 & 9 \\ 9 & 15 & 9 \\ 9 & 9 & 15 \end{bmatrix} \begin{bmatrix} c_0 \\ c_1 \\ c_2 \end{bmatrix} = \begin{bmatrix} 33 \\ 42 \\ 42 \end{bmatrix} . $$
从第二行和第三行中分别减去第一行，得$6c_1 = 9$和$6c_2 = 9$，所以$c_1 = c_2 = \tfrac32$。再由$9c_0 = 33 - 27$得$c_0 = \tfrac23$。最佳平面是
$$ z = \tfrac23 + \tfrac32 x + \tfrac32 y . $$
误差$z_i - (\tfrac23 + \tfrac32 x_i + \tfrac32 y_i)$在四个角处为$\tfrac13$，在四条边的中点处为$-\tfrac16$，在中心处为$-\tfrac23$。这些误差之和为 0，最小值为$E = 4 \cdot \tfrac19 + 4 \cdot \tfrac{1}{36} + \tfrac49 = 1$。$A^{\mathsf T}A$的各阶顺序主子式为$9$、$54$和$324$，因此它是正定的，且该平面是唯一的最佳平面。@fig:ext-least-squares-plane展示了这些点和该平面。
:::

::: figure fig:ext-least-squares-plane {fig=n2-least-squares-plane width=0.7}
九个数据点和最佳平面 $z = \tfrac23 + \tfrac32 x + \tfrac32 y$。垂直线段是误差。四个角上的点位于平面$\tfrac13$上方，其余五个点位于平面下方，显示为空心点。平方误差之和为1，这是平面的最小可能值。
:::

A1 用同样的方法为点$(t_i, y_i)$拟合一条直线（@prop:regression-line），@exr:ext-least-squares-line要求你用微积分求出它。

::: check chk:ext-least-squares
设$y_1, \dots, y_m$为数值。哪个数$c$使$E(c) = \sum_{i=1}^{m} (c - y_i)^2$最小？这个问题的矩阵$A$和向量$\mathbf{b}$是什么？
:::
