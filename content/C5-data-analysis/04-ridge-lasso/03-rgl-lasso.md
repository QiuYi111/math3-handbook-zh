---
title: 套索
---

套索回归永远不会将一个系数设为0，因为每一个收缩因子都是正数。为了剔除某些测量值，C4中的套索将$b$的平方长度替换为其1范数。本节说明何时一个向量满足套索条件，并展示为何1范数会生成零值。

## 问题

设 $\lambda > 0$。在本章中，lasso 实现最小化
$$ F(b) = \frac{1}{2n} \lVert y - Xb \rVert^2 + \lambda \lVert b \rVert_1 . $$ {#eq:rgl-lasso}
这是矩阵$X/\sqrt{n}$和向量$y/\sqrt{n}$的@eq:prox-lasso。因子$1/n$使$\lambda$的尺度与行数无关。因此，在@eq:rgl-ridge中，套索回归和岭回归的权重处于不同的尺度上。

函数$F$是凸且连续的，且$F(b) \ge \lambda \lVert b \rVert_1$。因此，$F(b) \le F(0)$的定义域是闭且有界的，且$F$存在极小值点。若$X$的秩为$p$，则二次部分是严格凸的，且极小值点是唯一的。葡萄酒的秩为11。从现在起，$\hat\beta_\lambda$表示@eq:rgl-lasso的极小值点，而$\hat\beta$去掉$\lambda$仍为最小二乘问题。

## 最优性条件

::: theorem thm:rgl-lasso-kkt (lasso的最优性条件)
向量$\hat b$在残差$r = y - X \hat b$下最小化@eq:rgl-lasso，当且仅当对每个$j$满足以下条件。
$$ \frac{1}{n} x_j^{\mathsf T} r = \lambda \operatorname{sign}(\hat b_j) \ \text{ if } \hat b_j \ne 0 , \qquad \Big\lvert \frac{1}{n} x_j^{\mathsf T} r \Big\rvert \le \lambda \ \text{ if } \hat b_j = 0 . $$ {#eq:rgl-kkt}
:::

::: proof
函数$F$是凸函数，所以根据@prop:cvxf-optimality-subgradient，点$\hat b$在它处取最小值当且仅当$0 \in \partial F(\hat b)$。二次部分可微，其梯度为$-X^{\mathsf T}(y - Xb)/n$，它的次微分就是这个梯度。根据@prop:cvxf-subdifferential-rules中的规则1和规则2，
$$ \partial F(\hat b) = -\frac{1}{n} X^{\mathsf T} r + \lambda \, \partial \lVert \cdot \rVert_1 (\hat b) . $$
由@eq:cvxf-l1-subdifferential可知，$\partial \lVert \cdot \rVert_1(\hat b)$是满足$g_j = \operatorname{sign}(\hat b_j)$的向量$g$的集合，其中$\hat b_j \ne 0$且$g_j \in [-1, 1]$，其中$\hat b_j = 0$。因此，$0 \in \partial F(\hat b)$对这样的$g$意味着$X^{\mathsf T} r / n = \lambda g$。逐项来看，这表示@eq:rgl-kkt。
:::

::: lean thm:rgl-lasso-kkt
:::

$x_j^{\mathsf T} r / n$是列$j$与残差的协方差。在解处，模型中每一列与残差的协方差均为$\pm\lambda$，其符号与对应系数一致。模型外的任何列，其绝对值的协方差都不超过此值。最小二乘法使所有这些协方差为0。套索（lasso）在拟合改善不再抵消每单位1-范数付出的代价$\lambda$时，停止每个系数的增大。

## 球的顶点

与岭回归相同，惩罚项可以替换为一个球。设 $t = \lVert \hat\beta_\lambda \rVert_1$。则 $\hat\beta_\lambda$在球 $\lVert b \rVert_1 \le t$上最小化 $\lVert y - Xb \rVert^2$，依据@prop:rgl-ridge-prior第1部分的论证。1-范数球在坐标轴上有角点，@fig:rgl-balls展示了这一点。

::: figure fig:rgl-balls {fig=c5-rgl-balls width=0.9}
二次型 $\lVert y - Xb \rVert^2$ 在两个变量的等高线是围绕最小二乘点 $(1.6, 0.4)$ 的椭圆，且最小的一个与半径为 1 的球相切。左图：2-范数球，在约 $(0.92, 0.39)$ 处相切；右图：1-范数球，在角点 $(1, 0)$ 处相切。
:::

椭圆从最小二乘点开始扩展，直到触及球。圆形球体被触及的点上一般没有坐标为0。1-范数球在一整段椭圆位置范围内都在角点处被触及，而在角点处有一个坐标为0。在$p$维情况下，1-范数球具有角点、边和面，在这些角点、边和面上许多坐标为0，因此lasso的许多系数为0。

## 正交列向量

当列向量正交时，这三个估计量很容易进行比较。此时每个系数都是一个最小二乘系数的函数。

::: theorem thm:rgl-orthonormal (正交列向量)
设 $X^{\mathsf T} X = n I$，设 $z = X^{\mathsf T} y / n$为最小二乘系数。对每个 $j$：

1. lasso @eq:rgl-lasso 有唯一解 $\hat\beta_{\lambda, j} = S_\lambda(z_j)$，即在 $\lambda$ 处的软阈值化（@def:prox-soft-thresholding）；
2. 权重为$\lambda$的岭回归@eq:rgl-ridge给出$n z_j / (n + \lambda)$；
3. $\frac{1}{2n} \lVert y - Xb \rVert^2$加上$\frac{\lambda^2}{2}$乘以$b$的非零元素个数所得函数的最小值点，在$\lvert z_j \rvert > \lambda$时第$z_j$个分量为该分量，在$\lvert z_j \rvert < \lambda$时为0，即硬阈值化。
:::

::: proof
展开带有$X^{\mathsf T} X = n I$和$X^{\mathsf T} y = n z$的平方：
$$ \frac{1}{2n} \lVert y - Xb \rVert^2 = \frac{1}{2n} \lVert y \rVert^2 - z^{\mathsf T} b + \frac12 \lVert b \rVert^2 = \frac12 \lVert b - z \rVert^2 + \frac{1}{2n} \lVert y \rVert^2 - \frac12 \lVert z \rVert^2 . $$ {#eq:rgl-orthonormal}
后两项与$b$无关。因此，这三个问题各自都是单变量问题的和。

1. lasso 对每个$j$最小化$\frac12 (b_j - z_j)^2 + \lambda \lvert b_j \rvert$。由@prop:prox-soft-thresholding可知，其唯一最小值点是$\operatorname{prox}_{\lambda \lvert \cdot \rvert}(z_j) = S_\lambda(z_j)$。
2. 将@eq:rgl-orthonormal乘以$2n$：岭回归对每个$j$最小化$n (b_j - z_j)^2 + \lambda b_j^2$。导数$2n(b_j - z_j) + 2\lambda b_j$在$b_j = n z_j / (n + \lambda)$处为零。
3. 对每个$j$，选$b_j \ne 0$至少付出$\frac{\lambda^2}{2}$，在$b_j = z_j$处代价最小。选$b_j = 0$付出$\frac12 z_j^2$。前者更小当且仅当$\lvert z_j \rvert > \lambda$。
:::

::: lean thm:rgl-orthonormal
:::

@fig:rgl-soft画出了三种函数的图像：lasso 和硬阈值化取$\lambda = 1$，岭回归取$\lambda = n$。软阈值化是连续的，但它把每个大系数都向0移动$\lambda$，这一偏差不会消失。硬阈值化把大系数原样保留，但在$\pm\lambda$处跳跃，所以数据的微小变化就可能增加或去掉一个变量。岭回归从不给出0。第3部分的惩罚项统计变量个数；对一般的$X$，其最小值点是在权重所选大小下的最优子集，这需要在$2^p$个子集中搜索。lasso 是它的凸版本。

::: figure fig:rgl-soft {fig=c5-rgl-soft width=0.6}
三个估计量的系数关于最小二乘系数$z$的图像，列向量正交：lasso 的软阈值化$S_1(z)$（实线）、在1处的硬阈值化（虚线），以及取$\lambda = n$的岭回归$z/2$（点线）。浅色线是$z$本身。
:::

::: check chk:rgl-lasso
1. 对最小二乘系数$(3, -0.5, 1)$在 1 处施加软阈值化。
2. 在取$\lambda = 0.1$的 lasso 解处，有一列满足$x_j^{\mathsf T} r / n = 0.07$。它的系数是多少？
3. 为什么在相同 $\lambda$ 的情况下，比较具有不同行数的拟合时，@eq:rgl-lasso 缺少 $1/n$ 因子会成为一个问题？
:::
