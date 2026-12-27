---
title: 练习
---

::: exercise exr:lsq-normal-small {level=1}
写出正规方程，求出最小二乘解 $\hat{\mathbf{x}}$，计算残差 $\mathbf{r}$，并验证 $A^{\mathsf T}\mathbf{r} = \mathbf{0}$。

1. $A = \begin{bmatrix} 1 & 0 \\ 0 & 1 \\ 1 & 1 \end{bmatrix}$ 和 $\mathbf{b} = (1, 2, 4)$。
2. $A = \begin{bmatrix} 1 & 2 \\ 1 & 0 \\ 1 & 1 \\ 1 & 3 \end{bmatrix}$ 和 $\mathbf{b} = (3, 1, 2, 5)$。
3. $A$只有一列：$(1, 2, 2)$，且$\mathbf{b} = (3, 0, 3)$。
:::

::: exercise exr:lsq-regression-points {level=1}
求这些点的回归直线$y = \hat c + \hat d\,t$，公式见@eq:lsq-regression-line，并求残差平方和。

1. $(1, 1)$，$(2, 3)$和$(3, 4)$。
2. $(-1, 0)$，$(0, 1)$，$(1, 3)$和$(2, 4)$。
3. $(0, 5)$，$(1, 3)$，$(2, 2)$，$(3, 0)$和$(4, 0)$。
:::

::: exercise exr:lsq-is-solution {level=1}
设$A$的两列为$(1, 1, 1)$和$(0, 1, 2)$，并设$\mathbf{b} = (0, 3, 3)$。不解正规方程，用检验$A^{\mathsf T}(\mathbf{b} - A\mathbf{x}) = \mathbf{0}$判断$\mathbf{x} = (1, 1)$、$\mathbf{x} = (\tfrac12, \tfrac32)$和$\mathbf{x} = (0, 2)$中哪个是最小二乘解。
:::

::: exercise exr:lsq-through-origin {level=1}
胡克定律说，弹簧在不受重物时，超出其静止长度的伸长量为0，因此重物$t$对应的伸长量是$y = d\,t$。用@ex:lsq-through-origin把该模型拟合到数据$(1, 0.9)$、$(2, 2.1)$、$(3, 2.9)$和$(4, 4.2)$。再把$y = c + d\,t$也拟合上，比较两个残差平方和。哪一个更小？为什么它必然更小？
:::

::: exercise exr:lsq-parabola {level=2}
用抛物线$y = c_0 + c_1 t + c_2 t^2$拟合点$(-1, 2)$、$(0, 0)$、$(1, 1)$和$(2, 4)$。写出$A$、$A^{\mathsf T}A$和$A^{\mathsf T}\mathbf{y}$，解正规方程，并求残差平方和。为什么它比同样这些点的回归直线残差平方和更小？
:::

::: exercise exr:lsq-projection-matrix {level=2}
设$A$的列向量为$(1, 1, 1)$和$(0, 1, 2)$。

1. 计算$P = A(A^{\mathsf T}A)^{-1}A^{\mathsf T}$，并验证$P^2 = P$和$P^{\mathsf T} = P$。
2. 计算$I - P$，说明它是到过$(1, -2, 1)$的直线上的投影矩阵。为什么这条直线是$C(A)^{\perp}$？
3. 用$P$求$\mathbf{b} = (0, 3, 3)$的拟合值$A\hat{\mathbf{x}}$和残差。
:::

::: exercise exr:lsq-weighted {level=2}
在加权最小二乘法中，第$i$个方程的权重为$w_i > 0$，而$\hat{\mathbf{x}}$使$\sum_i w_i r_i^2$最小。设$W$是权重构成的对角矩阵。

1. 把第$i$个方程乘以$\sqrt{w_i}$，说明新方程组的普通最小二乘解使$\sum w_i r_i^2$最小。由此推出加权正规方程$A^{\mathsf T}WA\hat{\mathbf{x}} = A^{\mathsf T}W\mathbf{b}$。
2. 已知$x = 5.1$、$x = 4.9$、$x = 5.3$，权分别为$1$、$1$、$2$，求加权最小二乘解。
3. 用权重解释@pit:lsq-scaling的结果：方程$2x = 6$给$x = 3$赋予什么权重？
:::

::: exercise exr:lsq-qr-hand {level=2}
设$A$的两列为$(1, 2, 2)$和$(3, 0, 3)$，并设$\mathbf{b} = (1, 1, 1)$。

1. 用Gram-Schmidt方法求$A = QR$。
2. 解$R\hat{\mathbf{x}} = Q^{\mathsf T}\mathbf{b}$，并用正规方程检验答案。
3. 求最小误差平方和$\lVert \mathbf{b} \rVert^2 - \lVert Q^{\mathsf T}\mathbf{b} \rVert^2$，并用@eq:lsq-qr-split解释这个公式。
:::

::: exercise exr:lsq-exponential {level=2}
某个量的增长规律为$y = C e^{kt}$。数据为$(0, 2)$、$(1, 3)$和$(2, 7)$。

1. 取对数，得到线性模型$\ln y = \ln C + k\,t$，并用回归直线拟合。给出$C$和$k$，保留三位有效数字。
2. 第1部分的拟合使$\ln y$的误差小，而不是$y$的误差小。请解释：为什么它比直接拟合$y$本身更重视$y$的小值。
:::

::: exercise exr:lsq-fourier-small {level=2}
取$N = 6$，以及在$t_k = k\pi/3$处的样本$\mathbf{f} = (3, 1, 1, 1, 1, 1)$。

1. 求离散傅里叶系数$a_0$、$a_1$、$b_1$、$a_2$和$b_2$。
2. 在条件@thm:lsq-best-trigonometric下，求次数为1和次数为2的最佳三角多项式各自的误差平方和。
3. $\mathbf{f}$中二次以上的剩余部分是$\mathbf{c}_3 = (1, -1, 1, -1, 1, -1)$的倍数。求出这个倍数，并用@pit:lsq-aliasing解释为什么$\mathbf{c}_3$的系数是$\frac{1}{N}\mathbf{f} \cdot \mathbf{c}_3$而不是$\frac{2}{N}\mathbf{f} \cdot \mathbf{c}_3$。
:::

::: exercise exr:lsq-gram-volume {level=2}
求平行六面体在$\mathbb{R}^4$中的三维体积，其边为$(1, 0, 0, 1)$、$(0, 1, 0, 1)$和$(0, 0, 1, 1)$，方法为@prop:lsq-gram-determinant。然后求出由前两条边构成的面的面积，并用公式$\lVert \mathbf{a}_1 \rVert^2\lVert \mathbf{a}_2 \rVert^2 - (\mathbf{a}_1 \cdot \mathbf{a}_2)^2$验证之。
:::

::: exercise exr:lsq-condition-diagonal {level=2}
设$A$的列向量为$(2, 0, 0)$和$(0, \tfrac12, 0)$。

1. 求$\sigma_{\max}$、$\sigma_{\min}$和$\kappa(A)$。
2. 对于$\mathbf{b} = (2, 0, 1)$，求$\hat{\mathbf{x}}$和$\mathbf{p}$。对于$\delta\mathbf{b} = (0, 0.01, 0)$，求$\delta\hat{\mathbf{x}}$，并证明@eq:lsq-sensitivity成立时取等号。
3. 证明：列向量两两正交且长度都相同的矩阵满足$\kappa(A) = 1$。
:::

::: exercise exr:lsq-normal-proof {level=3 lean=true}
证明@thm:normal-equations不依赖于@prop:lsq-projection。设$\mathbf{r} = \mathbf{b} - A\hat{\mathbf{x}}$，并展开$\lVert \mathbf{b} - A(\hat{\mathbf{x}} + \mathbf{y}) \rVert^2$中的每一项$\mathbf{y}$在$\mathbb{R}^n$中。表明$\hat{\mathbf{x}}$是最小二乘解当且仅当$A^{\mathsf T}\mathbf{r} = \mathbf{0}$。
:::

::: exercise exr:lsq-ata-proof {level=3 lean=true}
详细证明@thm:ata-invertible。

1. 证明$N(A^{\mathsf T}A) = N(A)$。
2. 由@thm:rank-nullity推导出$\operatorname{rank}(A^{\mathsf T}A) = \operatorname{rank} A$。
3. 证明$C(A^{\mathsf T}A) = C(A^{\mathsf T})$，因此$A^{\mathsf T}\mathbf{b}$总在$A^{\mathsf T}A$的列空间中。解释为什么这给出了正规方程总有解的第二种证明。
:::

::: exercise exr:lsq-mean-minimizes {level=3}
设$b_1, \dots, b_m$为一些数，它们的平均值为$\bar b$。

1. 证明：对每个数$x$，$\sum_i (b_i - x)^2 = \sum_i (b_i - \bar b)^2 + m(x - \bar b)^2$成立；并推出平均值是$x = b_1, \dots, x = b_m$的唯一最小二乘解。
2. 证明这是过$\mathbf{1} = (1, \dots, 1)$的直线在$\mathbb{R}^m$中的最佳逼近@thm:best-approximation。
3. 证明当$\bar t = 0$时，@def:regression-line的回归线满足$\hat c = \bar y$；并解释为什么把$t$平移，使$\bar t = 0$，就能让$A$的列向量正交。
:::

::: exercise exr:lsq-residual-fit {level=3}
设$\hat{\mathbf{x}}$为$A\mathbf{x} = \mathbf{b}$的最小二乘解，拟合值为$\mathbf{p} = A\hat{\mathbf{x}}$，残差为$\mathbf{r}$。

1. 证明$\mathbf{r} \cdot \mathbf{p} = 0$和$\lVert \mathbf{b} \rVert^2 = \lVert \mathbf{p} \rVert^2 + \lVert \mathbf{r} \rVert^2$。
2. 证明：只要$\mathbf{1}$在$C(A)$中，残差之和就为 0；例如模型含常数项时。
3. 举一个拟合$y = d\,t$的例子，使残差之和不等于 0。
:::

::: exercise exr:lsq-history {level=4 source=stigler1981}
阅读关于@stigler1981发现最小二乘法的记载。

1. 勒让德和高斯对这个方法给出了不同的理由。请用几句话分别说明两个理由，能用到本章语言的尽量用。
2. 高斯从这样的假设出发：某一量的多次测量的平均值是最可能的值。说明@ex:lsq-mean如何融入这一论证中。
3. 说明斯蒂格勒为“高斯在1805年前就用了这个方法”这一说法权衡了哪些证据，以及他得出了什么结论。
:::

::: exercise exr:lsq-outlier {level=4 compute=true source=huber1981}
取点$t_i = 0, 1, \dots, 9$和$y_i = 1 + 2t_i$，给每个$y_i$加一个小误差。再把$20$加到$y_9$上，造成一个错误读数。

1. 分别在有和没有这个错误读数时拟合回归线，看看它移动了多少。
2. 用最小绝对偏差拟合一条直线，使$\sum |r_i|$最小。利用某些最佳直线经过两个数据点这一事实：试遍所有点对。与第1部分比较。
3. 用@ex:lsq-other-measures说明区别：一个点能让每种拟合移动多少？@huber1981称之为对异常值的敏感性，并在两者之间构造估计。
:::

## 谈谈它

- 向朋友解释：为什么多次测量的平均值在最小二乘法中是最好的单一数值。使用@fig:residuals-squares中残差上的正方形的图示。
- 与同伴讨论：何时残差平方和较小的拟合反而是一个更差的模型？使用@fig:polyfit-degrees，并思考对新点的预测。
- 解释为什么把误差平方而不是取绝对值，会得到求最佳拟合的线性方程。
- 一个小项目：收集十组你认为有关联的数值，例如白昼时长与日期，或者你认识的人的身高与臂展。用@alg:polyfit拟合一条直线，画出残差，并判断直线是否是好的模型。
