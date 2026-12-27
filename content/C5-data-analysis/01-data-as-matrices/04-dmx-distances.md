---
title: 距离与相似性
---

本卷中的许多方法都询问两个项目之间的接近程度。这些方法都需要行间距离$X$，而距离的选择是模型的一部分。

## 三个距离

设$x$和$y$是$X$的两行，看成$\mathbb{R}^p$中的向量。欧几里得距离就是欧几里得范数$\lVert x - y \rVert_2$，曼哈顿距离是$\lVert x - y \rVert_1 = \sum_j \lvert x_j - y_j \rvert$。当$x$和$y$不为零时，**余弦相似度**是
$$ \cos(x, y) = \frac{x^{\mathsf T} y}{\lVert x \rVert_2 \lVert y \rVert_2} . $$
它是两个向量间夹角的余弦，因此取值在$[-1, 1]$内，且当我们将$x$或$y$乘以一个正数时，其值不变。

文件中的前两只企鹅是$x = (39.1, 18.7, 181, 3750)$和$y = (39.5, 17.4, 186, 3800)$。它们的欧几里得距离是50.27，曼哈顿距离是56.7，这两种距离几乎都由那50 g的体重差贡献。它们的余弦相似度是$0.9999997$，因为两个向量都几乎沿着体重轴，所有企鹅都是这样。标准化之后，欧几里得距离是0.754，四个测量量都有贡献。

## 马哈拉诺比斯距离

标准化将每一列除以其离散程度，但忽略了相关性。两个相关的列部分地测量了相同的内容，而距离若同时包含这两列，则会重复计算这部分内容。解决方案是使用整个协方差矩阵。

::: definition def:dmx-mahalanobis (马哈拉诺比斯距离)
设$S \in \mathbb{R}^{p \times p}$为对称正定矩阵。对于$S$，$x, y \in \mathbb{R}^p$的**马氏距离**定义为
$$ d_M(x, y) = \sqrt{(x - y)^{\mathsf T} S^{-1} (x - y)} . $$
当$S$是$X$的样本协方差矩阵时，我们称$d_M$为数据的马氏距离。
:::

::: lean def:dmx-mahalanobis
:::

如果$S$是样本协方差，并只取其对角元素$D_s^2$，那么$d_M$就是标准化数据的欧几里得距离；如果$S = I$，它就是原始数据的欧几里得距离。满足$d_M(x, \bar{x}) = r$的点集$x$是一个以均值为中心的椭球，其轴沿$S$的特征向量，半轴为$r \sqrt{\lambda_k}$。对于协方差为$S$的多元正态分布数据，这些椭球就是密度函数的等高线（@prop:sdist-mvn-density）。

老忠实间歇泉的221次喷发有记录的持续时间，给出了一个$221 \times 2$矩阵，其中两列分别是喷发前的等待时间和喷发持续时间，单位均为分钟。均值为$\bar{x} = (72.16, 3.49)$，且
$$ S = \begin{bmatrix} 211.51 & -12.19 \\ -12.19 & 1.489 \end{bmatrix} , \qquad r_{12} = -0.687 . $$
@fig:dmx-mahalanobis将数据以z分数形式绘制出来，在均值周围画出欧几里得距离为1和2的圆，以及马氏距离为1和2的椭圆。

::: figure fig:dmx-mahalanobis {fig=c5-dmx-mahalanobis width=0.85}
老忠实间歇泉的221次观测喷发的等待时间与持续时间，以z分数表示。虚线圆到均值的欧几里得距离为1和2，椭圆到均值的马氏距离为1和2。点A和点B到均值的欧几里得距离均为2。点A违背相关性方向，马氏距离为3.57；点B顺着相关性方向，马氏距离为1.54。
:::

在z-score中，两个点$A = (\sqrt 2, \sqrt 2)$和$B = (\sqrt 2, -\sqrt 2)$到均值的欧几里得距离均为2。数据中长时间等待后出现长时间喷发是罕见的，而长时间等待后出现短时间喷发则是常见的。马哈拉诺比斯距离能察觉这一点：$d_M(A, \bar{x}) = 3.57$和$d_M(B, \bar{x}) = 1.54$。在$d_M$中，离均值最远的喷发是等待94分钟、持续时间为4.42分钟，位于$d_M = 2.89$。

在221次喷发中，有47次位于马哈拉诺比斯距离1内的均值附近，205次位于距离2内。对于平面内的正态数据，距离$r$内的比例为$1 - e^{-r^2/2}$，对应39%和86%。实际数据的比例分别为21%和93%。这些喷发形成两个聚类，很少有喷发位于两聚类之间的均值附近。第八章将两个正态分布的混合模型拟合到这些数据上。

::: theorem thm:dmx-mahalanobis-invariance (马哈拉诺比斯距离的仿射不变性)
设$X \in \mathbb{R}^{n \times p}$的样本协方差矩阵$S_X$为正定矩阵。设$A \in \mathbb{R}^{p \times p}$可逆，设$b \in \mathbb{R}^p$，且设$Y$的行向量为$y_i = A x_i + b$。则$S_Y = A S_X A^{\mathsf T}$为正定矩阵，对所有$x, x' \in \mathbb{R}^p$成立。
$$ d_{M,Y}(A x + b, A x' + b) = d_{M,X}(x, x') . $$
:::

::: proof
$Y$的平均值是$A \bar{x} + b$，所以$y_i - \bar{y} = A (x_i - \bar{x})$和
$$ S_Y = \frac{1}{n - 1} \sum_i A (x_i - \bar{x})(x_i - \bar{x})^{\mathsf T} A^{\mathsf T} = A S_X A^{\mathsf T} . $$
对于$v \ne 0$，有$v^{\mathsf T} S_Y v = (A^{\mathsf T} v)^{\mathsf T} S_X (A^{\mathsf T} v) > 0$，因为$A^{\mathsf T} v \ne 0$。所以$S_Y$正定且可逆，并且$S_Y^{-1} = A^{-\mathsf T} S_X^{-1} A^{-1}$。令$u = x - x'$。两个像的差为$A u$，且
$$ (A u)^{\mathsf T} S_Y^{-1} (A u) = u^{\mathsf T} A^{\mathsf T} A^{-\mathsf T} S_X^{-1} A^{-1} A u = u^{\mathsf T} S_X^{-1} u . $$
取平方根。
:::

::: lean thm:dmx-mahalanobis-invariance
:::

该定理涵盖了单位变换的情形，其中$A$为对角阵，也包括变量的旋转及混合。欧氏距离仅在正交$A$变换下保持不变，标准化数据的距离仅在对角$A$矩阵和排列变换下保持不变。

## 白化

Cholesky 分解 $S = L L^{\mathsf T}$ 将马氏距离转化为欧氏距离（@thm:cholesky）。

::: proposition prop:dmx-whitening (白化)
设$X$的均值为$\bar{x}$，样本协方差矩阵$S = L L^{\mathsf T}$为正定矩阵，且$L$为下三角矩阵。设$w_i = L^{-1}(x_i - \bar{x})$，并设$W$的各行为$w_i^{\mathsf T}$。则$W$的均值为0，样本协方差为$I$，且
$$ d_M(x_i, x_j) = \lVert w_i - w_j \rVert_2 \quad \text{for all } i, j . $$
对于每一个正交矩阵$Q$，各行$Q w_i$都具有相同的两个性质。
:::

::: lean prop:dmx-whitening
:::

从$X$到$W$的映射称为**白化**，因为结果的协方差与白噪声相同。该证明是@thm:dmx-mahalanobis-invariance在$A = L^{-1}$时的特例，@exr:dmx-whitening要求我们证明它。对于老忠实喷泉，
$$ L = \begin{bmatrix} 14.543 & 0 \\ -0.838 & 0.887 \end{bmatrix} . $$
第一个白化坐标是等待时间的z分数。第二个是持续时间的剩余部分，即去掉等待时间能预测的部分之后剩下的部分，再缩放使其方差为1。@fig:dmx-whitening展示处理前后的数据。

::: figure fig:dmx-whitening {fig=c5-dmx-whitening width=0.85}
左图是老忠实间歇泉测得的喷发数据（单位：分钟），并画出了马氏距离为2的椭圆。右图是同一批喷发经$S$的Cholesky因子白化后的结果。椭圆变为半径为2的圆，样本协方差变为单位矩阵。
:::

白化不唯一，因为任何$Q w_i$也同样可行。选择$Q = I$并使用Cholesky因子计算成本低。PCA白化使用$S = V \Lambda V^{\mathsf T}$，把$x_i - \bar{x}$映射到$\Lambda^{-1/2} V^{\mathsf T}(x_i - \bar{x})$，得到方差为1的主成分得分。

::: algorithm alg:dmx-mahalanobis (基于Cholesky分解的马哈拉诺比斯距离)
**输入：** 一个对称正定矩阵 $S \in \mathbb{R}^{p \times p}$ 和一些点 $x, y \in \mathbb{R}^p$。

1. 用Cholesky分解将$S = L L^{\mathsf T}$分解。若某个主元非正，则停止：$S$不是正定的。
2. 用前向代入法解$L u = x - y$。
3. 返回 $\lVert u \rVert_2$。

**输出：** $d_M(x, y)$。因式分解一次性花费$O(p^3)$，之后每次计算距离花费$O(p^2)$。
:::

该算法永远不会形成$S^{-1}$。由于$u^{\mathsf T} u = (x - y)^{\mathsf T} L^{-\mathsf T} L^{-1} (x - y) = (x - y)^{\mathsf T} S^{-1} (x - y)$，$u$的范数是距离。

```go file=examples/C5/describe/describe.go region=mahalanobis
d := make([]float64, len(x))
for j := range x {
    d[j] = x[j] - y[j]
}
z := forward(L, d) // L z = x - y, so z^T z = (x - y)^T S^-1 (x - y)
s := 0.0
for _, v := range z {
    s += v * v
}
return math.Sqrt(s)
```

## Gram矩阵与距离矩阵

有些方法只使用各项之间的内积或距离，从不用坐标。

::: definition def:dmx-gram (Gram 矩阵和平方距离矩阵)
设$X \in \mathbb{R}^{n \times p}$有行$x_1^{\mathsf T}, \ldots, x_n^{\mathsf T}$。行的格拉姆矩阵是$G = X X^{\mathsf T} \in \mathbb{R}^{n \times n}$，其具有$g_{ij} = x_i^{\mathsf T} x_j$。平方距离矩阵是$D \in \mathbb{R}^{n \times n}$，其具有$d_{ij} = \lVert x_i - x_j \rVert_2^2$。更一般地，一个对称矩阵，其元素非负且对角线元素为零，称为**差异矩阵**。
:::

::: lean def:dmx-gram
:::

Gram矩阵是半正定的，因为$v^{\mathsf T} G v = \lVert X^{\mathsf T} v \rVert_2^2 \ge 0$。一个距离矩阵可以来自任何地方：城市之间的旅行时间，或是俱乐部成员之间在友谊图中的步数。第三章探讨这样的矩阵何时包含点的平方距离。

::: theorem thm:dmx-gram-distance (Gram矩阵的距离)
设$G = X X^{\mathsf T}$，设$g \in \mathbb{R}^n$为$G$的对角线，设$D$为$X$各行的平方距离矩阵。则
$$ D = g \mathbf{1}^{\mathsf T} + \mathbf{1} g^{\mathsf T} - 2 G . $$ {#eq:dmx-gram-distance}
:::

::: proof
展开平方：$d_{ij} = (x_i - x_j)^{\mathsf T}(x_i - x_j) = x_i^{\mathsf T} x_i + x_j^{\mathsf T} x_j - 2 x_i^{\mathsf T} x_j = g_i + g_j - 2 g_{ij}$。矩阵 $g \mathbf{1}^{\mathsf T}$ 的第 $i$ 行第 $j$ 列的元素是 $g_i$，而 $\mathbf{1} g^{\mathsf T}$ 的元素是 $g_j$。
:::

::: lean thm:dmx-gram-distance
:::

这个方程也可以反向理解。设$J = I - \frac1n \mathbf{1} \mathbf{1}^{\mathsf T}$，即中心化一个向量的矩阵。则$-\frac12 J D J = X_c X_c^{\mathsf T}$为中心化行的Gram矩阵（@exr:dmx-gram-distance）。因此，距离决定了中心化点之间的内积，从而在正交变换（旋转或反射）和平移的意义下唯一确定这些点。

::: algorithm alg:dmx-gram-distance (通过Gram矩阵求平方距离)
**输入：** 一个矩阵 $X \in \mathbb{R}^{n \times p}$。

1. 计算$G = X X^{\mathsf T}$，只填$j \le i$的元素，再沿对角线对称复制。
2. 对所有$i, j$设定$d_{ij} = g_{ii} + g_{jj} - 2 g_{ij}$。
3. 置$d_{ii} = 0$。

**输出：**矩阵$D$。代价为$O(n^2 p)$，第 1 步只需一次矩阵乘法。
:::

```go file=examples/C5/describe/describe.go region=gram
n := len(X)
G := make([][]float64, n)
for i := range G {
    G[i] = make([]float64, n)
    for j := 0; j <= i; j++ {
        for k := range X[i] {
            G[i][j] += X[i][k] * X[j][k]
        }
        G[j][i] = G[i][j]
    }
}
D := make([][]float64, n)
for i := range D {
    D[i] = make([]float64, n)
    for j := range D[i] {
        D[i][j] = G[i][i] + G[j][j] - 2*G[i][j]
    }
    D[i][i] = 0 // exact on the diagonal
}
```

乘积$X X^{\mathsf T}$在现代计算机上运行很快，所以各函数库用这种方式计算距离。代价是相减时的抵消误差。如果点离原点很远，那么$g_{ii}$、$g_{jj}$和$2 g_{ij}$都很大，它们的差却很小。先对$X$中心化，可以消除大部分精度损失。在鸢尾花数据集上，测试将结果与直接求和$\sum_k (x_{ik} - x_{jk})^2$比较，最大差异为$5.5 \times 10^{-14}$。

## 没有对应点的相异度矩阵

取一个中心和三个叶节点的星形图，两个顶点之间的不相似性定义为它们之间路径上的边数。中心到每个叶节点的距离为1，两个叶节点之间的距离为2。这是一个度量，但欧几里得空间中不存在四个点具有这些距离。@exr:dmx-star通过三角不等式证明了这一点。另一种检验方法使用平方值：对于路径长度的平方构成的矩阵$D$，其矩阵$-\frac12 J D J$的特征值为$2$、$2$、$0$和$-\frac14$。Gram矩阵不能有负特征值，因此$D$不是某点集间平方距离的矩阵。Schoenberg定理说明这个检验是精确的（@exr:dmx-schoenberg）。第三章证明了该定理，并利用它根据城市间的距离绘制出20个城市的布局。

::: check chk:dmx-distances
1. 求$x = (1, 2, 2)$和$y = (2, 0, 1)$的欧几里得距离、曼哈顿距离和余弦相似度值。
2. 对于$S = \operatorname{diag}(4, 9)$，$d_M((2, 3), (0, 0))$是什么？
3. 三个点具有$g = (1, 1, 2)$和$g_{12} = 0$。$d_{12}$是什么？
:::
