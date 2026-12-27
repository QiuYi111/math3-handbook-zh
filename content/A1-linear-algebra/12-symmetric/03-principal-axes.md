---
title: 二次型与主轴
---

像$5x^2 + 4xy + 2y^2$这样的表达式只含二次项。它是一个对称矩阵的乘积$\mathbf{x}^{\mathsf T}A\mathbf{x}$：
$$ \begin{bmatrix} x & y \end{bmatrix} \begin{bmatrix} 5 & 2 \\ 2 & 2 \end{bmatrix} \begin{bmatrix} x \\ y \end{bmatrix} = 5x^2 + 2xy + 2yx + 2y^2 = 5x^2 + 4xy + 2y^2 . $$
在$xy$中，系数 4 被分成两半，一半放在位置$(1, 2)$，另一半放在位置$(2, 1)$。

::: definition def:quadratic-form (二次型)
$\mathbb{R}^n$上的**二次型**是一个函数
$$ q(\mathbf{x}) = \mathbf{x}^{\mathsf T}A\mathbf{x} = \sum_{i=1}^n \sum_{j=1}^n a_{ij}x_ix_j $$
设对称矩阵$n \times n$为$A$，即该二次型的矩阵。
:::

每一个只含二次项的多项式$x_1, \dots, x_n$，都可以用唯一的方式写成一个二次型。$x_i^2$的系数是$a_{ii}$；当$i \neq j$时，$x_ix_j$的系数平均分给$a_{ij}$和$a_{ji}$。非对称矩阵也能给出一个二次型，但$\mathbf{x}^{\mathsf T}B\mathbf{x} = \mathbf{x}^{\mathsf T}\tfrac12(B + B^{\mathsf T})\mathbf{x}$，所以只有$B$的对称部分起作用。这就是定义要求矩阵对称的原因。

在物理中，$\tfrac12\mathbf{x}^{\mathsf T}A\mathbf{x}$常常是某种能量，例如当质量沿$\mathbf{x}$移动时弹簧所储存的能量。在本书中，我们称$\mathbf{x}^{\mathsf T}A\mathbf{x}$为$\mathbf{x}$的[能量]{.idx}，即使在物理之外也是如此。@fig:quadratic-surfaces在平面上绘制了三个二次型的图像，而@fig:level-sets绘制了它们取固定值的曲线。

::: figure fig:quadratic-surfaces {fig=a1-quadratic-surfaces width=0.95}
图形$z = \mathbf{x}^{\mathsf T}A\mathbf{x}$在正方形$-1 \le x, y \le 1$上的表现如下：(a) $2x^2 + 2xy + 2y^2$，特征值为3和1：一个碗状图形。(b) $x^2 - y^2$，特征值为1和$-1$：一个鞍点。(c) $(x + y)^2$，特征值为2和0：一个凹槽，沿直线$y = -x$平坦。
:::

::: figure fig:level-sets {fig=a1-level-sets width=0.95}
@fig:quadratic-surfaces中三个二次型的等值线$\mathbf{x}^{\mathsf T}A\mathbf{x} = c$。(a) $c = 1, 2, 4, 8$时为椭圆。(b) $c = 1, 4$（实线）和$c = -1, -4$（虚线）时为双曲线，它们围绕二次型取值为 0 的两条直线。(c) $c = 1, 4$时为成对的平行线，它们围绕二次型取值为 0 的直线。
:::

## 主轴

交叉项$4xy$隐藏了曲线$5x^2 + 4xy + 2y^2 = 6$的形状。谱定理通过坐标旋转消去它。

::: corollary cor:principal-axes (主轴)
设$A = Q\Lambda Q^{\mathsf T}$为对称矩阵$A$的谱分解，将每个$\mathbf{x}$变换到新坐标$\mathbf{y} = Q^{\mathsf T}\mathbf{x}$，即$y_k = \mathbf{q}_k \cdot \mathbf{x}$。然后
$$ \mathbf{x}^{\mathsf T}A\mathbf{x} = \lambda_1y_1^2 + \lambda_2y_2^2 + \dots + \lambda_ny_n^2 . $$ {#eq:principal-axes}
$\mathbf{q}_1, \dots, \mathbf{q}_n$的直线是该二次型的**主轴**。
:::

::: proof
因为$QQ^{\mathsf T} = I$，$\mathbf{x} = Q\mathbf{y}$。那么$\mathbf{x}^{\mathsf T}A\mathbf{x} = \mathbf{y}^{\mathsf T}Q^{\mathsf T}Q\Lambda Q^{\mathsf T}Q\mathbf{y} = \mathbf{y}^{\mathsf T}\Lambda\mathbf{y} = \sum_k \lambda_ky_k^2$。
:::

::: lean cor:principal-axes
:::

$y_1, \dots, y_n$是$\mathbf{x}$在正交基$\mathbf{q}_1, \dots, \mathbf{q}_n$中的坐标。从$\mathbf{x}$到$\mathbf{y}$的变换保持长度和角度，因此曲线在新坐标下保持其形状和大小。

::: example ex:sym-ellipse (一个椭圆)
$5x^2 + 4xy + 2y^2$的矩阵是$A = \begin{bmatrix} 5 & 2 \\ 2 & 2 \end{bmatrix}$，它的特征多项式是$\lambda^2 - 7\lambda + 6 = (\lambda - 6)(\lambda - 1)$。当$\lambda = 6$时，$A - 6I = \begin{bmatrix} -1 & 2 \\ 2 & -4 \end{bmatrix}$给出$\mathbf{q}_1 = (2, 1)/\sqrt5$。当$\lambda = 1$时，$\mathbf{q}_2 = (-1, 2)/\sqrt5$。取$u = (2x + y)/\sqrt5$和$v = (-x + 2y)/\sqrt5$，
$$ 5x^2 + 4xy + 2y^2 = 6u^2 + v^2 . $$
所以曲线$5x^2 + 4xy + 2y^2 = 6$是椭圆$u^2 + v^2/6 = 1$：其半轴沿$\mathbf{q}_1$为1，沿$\mathbf{q}_2$为$\sqrt6$。图@fig:principal-axes展示了它在两个坐标系中的情形。验证一个点：$u = 1$，$v = 0$是点$\mathbf{x} = \mathbf{q}_1 = (2, 1)/\sqrt5$，且$5 \cdot \tfrac45 + 4 \cdot \tfrac25 + 2 \cdot \tfrac15 = \tfrac{30}{5} = 6$。
:::

::: figure fig:principal-axes {fig=a1-principal-axes width=0.95}
曲线 $5x^2 + 4xy + 2y^2 = 6$。 (a) 在 $x, y$ 平面上，它是一个倾斜的椭圆，其轴线是特征向量 $\mathbf{q}_1$ 和 $\mathbf{q}_2$ 所在的直线，即 $u$ 和 $v$ 轴。 (b) 在坐标 $u$、$v$ 下，方程为 $6u^2 + v^2 = 6$，此时椭圆的轴线是坐标轴。
:::

大特征值对应短半轴。一般地，当$\lambda_1$、$\lambda_2$为正时，曲线$\lambda_1u^2 + \lambda_2v^2 = 1$的半轴长是$1/\sqrt{\lambda_1}$和$1/\sqrt{\lambda_2}$。与@fig:symmetric-opening比较：那里椭圆是单位圆的像$S\mathbf{x}$，大特征值对应长轴。两个椭圆之间有联系：$\mathbf{y} = S\mathbf{x}$满足$\|\mathbf{x}\| = 1$时，意味着$\mathbf{y}^{\mathsf T}S^{-2}\mathbf{y} = 1$，它是$S^{-2}$对应的二次型的等值线，其特征值为$1/\lambda_k^2$。

## 圆锥曲线

在平面中，两个特征值的符号决定了曲线 $\mathbf{x}^{\mathsf T}A\mathbf{x} = 1$：

- 都为正：椭圆，当$\lambda_1 = \lambda_2$时为圆。
- 一正一负：双曲线；
- 一个正数和一个零：两条平行线；
- 没有正数：完全没有点。

特征值的乘积是$\det A$（由乘积法则，$\det A = \det Q \det\Lambda \det Q^{\mathsf T} = \det\Lambda$，因为$\det Q \det Q^{\mathsf T} = \det(QQ^{\mathsf T}) = 1$），它们的和是迹$a_{11} + a_{22}$，也就是特征多项式$\lambda^2 - (a_{11} + a_{22})\lambda + \det A$中 λ 的系数。所以对$A = \begin{bmatrix} a & b \\ b & c \end{bmatrix}$，不用求出特征值就能判断符号：$ac - b^2 > 0$且$a > 0$时是椭圆，$ac - b^2 < 0$时是双曲线。

::: example ex:sym-hyperbola (双曲线)
曲线$x^2 + 4xy + y^2 = 1$的矩阵为$\begin{bmatrix} 1 & 2 \\ 2 & 1 \end{bmatrix}$，具有$\det = -3 < 0$。其特征值为3和$-1$，对应的特征向量分别为$(1, 1)/\sqrt2$和$(-1, 1)/\sqrt2$。在这些坐标下，曲线为$3u^2 - v^2 = 1$，是一条双曲线，与$u$轴相交于$u = \pm 1/\sqrt3$，但不与$v$轴相交。其渐近线为直线$v = \pm\sqrt3\, u$。
:::

@fig:conic-classification修正了$b = 1$，并一次性展示了所有形式$ax^2 + 2xy + cy^2$，每种形式对应平面中的一个点$(a, c)$。双曲线$ac = 1$将该平面划分为上述列表中的各个区域。

::: figure fig:conic-classification {fig=a1-conic-classification width=0.75}
曲线$ax^2 + 2xy + cy^2 = 1$对应每个点$(a, c)$。在$ac = 1$右支上方，特征值均为正，曲线为椭圆；两支之间，特征值符号相反，曲线为双曲线；左支下方，两个特征值均为负，无点满足方程。在支线上，一个特征值为0。点$(2, 2)$是@fig:quadratic-surfaces的碗状部分，点$(1, 1)$是其凹陷处。
:::

在空间中，同样的推理将表面分类为$\mathbf{x}^{\mathsf T}A\mathbf{x} = 1$。三个正特征值对应一个[椭球]{.idx}，其半轴$1/\sqrt{\lambda_k}$沿特征向量方向。两个正特征值和一个负特征值对应单叶双曲面，一个正特征值和两个负特征值对应双叶双曲面。在力学中，刚体的惯性是一个对称$3 \times 3$矩阵，其主轴是物体绕其旋转而不摇摆的轴。

::: check chk:sym-principal
1. 将$3x^2 - 2xy + 3y^2$写成$\mathbf{x}^{\mathsf T}A\mathbf{x}$，求出其主轴，并命名该曲线为$3x^2 - 2xy + 3y^2 = 1$。
2. 不计算特征值，说出曲线$x^2 + 6xy + 2y^2 = 1$和$2x^2 + 2xy + 2y^2 = 1$的名称。
3. 将二次型$x_1^2 + 2x_2^2 - x_3^2 + 4x_1x_3 - 2x_2x_3$写成$\mathbf{x}^{\mathsf T}A\mathbf{x}$。
:::
