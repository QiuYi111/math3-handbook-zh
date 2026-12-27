---
title: 协方差矩阵
---

特征@eq:pca-variance的方差描述了一个特征。两个特征也可能一起变化：在鸢尾数据中，花瓣长的花往往萼片也长，如@fig:pca-opening所示。$j$和$k$这两个特征的[协方差]{.idx}衡量了这种共同变化。它是
$$ s_{jk} = \frac{1}{N - 1}\sum_{i=1}^{N} (x_{ij} - m_j)(x_{ik} - m_k) , $$ {#eq:pca-covariance-entry}
即$X_c$的第$j$列与第$k$列的点积除以$N - 1$。若样本位于两个均值的同侧，则和中的一项为正；若样本位于两个均值的异侧，则该项为负。所以，当两个特征都倾向于偏大时，$s_{jk} > 0$；当其中一个特征倾向于偏大而另一个倾向于偏小时，$s_{jk} < 0$。当$j = k$时，协方差就是方差$s_j^2$。

$X_c$各列之间的点积是矩阵乘积$X_c^{\mathsf T}X_c$中的元素。

::: definition def:sample-covariance (样本协方差矩阵)
设$X$为一个$N \times d$数据矩阵，且$N \ge 2$，令$X_c$为其中心化后的数据。$X$的**样本协方差矩阵**是$d \times d$矩阵
$$ S = \frac{1}{N - 1}X_c^{\mathsf T}X_c . $$ {#eq:pca-covariance}
它的元素$(j, k)$是协方差$s_{jk}$，对角线元素是方差$s_1^2, \dots, s_d^2$。
:::

::: example ex:pca-five-covariance
对于@ex:pca-five-points中的五个点，
$$ X_c^{\mathsf T}X_c = \begin{bmatrix} -3 & -1 & 0 & 1 & 3 \\ -3 & -1 & 0 & 3 & 1 \end{bmatrix}\begin{bmatrix} -3 & -3 \\ -1 & -1 \\ 0 & 0 \\ 1 & 3 \\ 3 & 1 \end{bmatrix} = \begin{bmatrix} 20 & 16 \\ 16 & 20 \end{bmatrix} , \qquad S = \begin{bmatrix} 5 & 4 \\ 4 & 5 \end{bmatrix} . $$
协方差$4$为正：点从左到右上升。
:::

对于鸢尾数据，特征按如下顺序排列：萼片长度、萼片宽度、花瓣长度、花瓣宽度。
$$ S = \begin{bmatrix} 0.686 & -0.042 & 1.274 & 0.516 \\ -0.042 & 0.190 & -0.330 & -0.122 \\ 1.274 & -0.330 & 3.116 & 1.296 \\ 0.516 & -0.122 & 1.296 & 0.581 \end{bmatrix} . $$ {#eq:pca-iris-covariance}
萼片长度、花瓣长度和花瓣宽度彼此之间具有正协方差。萼片宽度与这三个特征之间的协方差较小且为负。

函数`Covariance`逐项由$X_c$计算$S$，如@eq:pca-covariance-entry所示：

```go file=examples/A1/pca/pca.go region=covariance
n, d := len(xc), len(xc[0])
s := make(Matrix, d)
for j := range s {
    s[j] = make([]float64, d)
    for k := range s[j] {
        for i := 0; i < n; i++ {
            s[j][k] += xc[i][j] * xc[i][k]
        }
        s[j][k] /= float64(n - 1)
    }
}
return s
```

大约需要$Nd^2$次乘法。其中一半是不必要的，因为$s_{kj} = s_{jk}$；更快的程序只计算满足$j \le k$的项。

## 相关性

协方差的大小取决于单位，方差也是如此。除以两个标准差即可消去单位。所得结果就是[相关系数]{.idx}
$$ r_{jk} = \frac{s_{jk}}{s_js_k} = \frac{\mathbf{c}_j \cdot \mathbf{c}_k}{\lVert \mathbf{c}_j \rVert\,\lVert \mathbf{c}_k \rVert} , $$
其中$\mathbf{c}_j$和$\mathbf{c}_k$是$X_c$的列。它是$\mathbb{R}^N$中两个中心化列向量之间夹角的余弦。根据柯西-施瓦茨不等式（@thm:orth-cauchy-schwarz），它介于$-1$与$1$之间。只有当其中一个中心化列向量是另一个的倍数时，它才等于$\pm1$，也就是点$(x_{ij}, x_{ik})$共线时。五个点有$r_{12} = 4/(\sqrt5\sqrt5) = 0.8$。鸢尾数据的相关系数见@sec:iris。

标准化数据的协方差矩阵是所有相关系数的矩阵。它对角线上的元素为1。

## 半正定

协方差矩阵是对称的，因为$(X_c^{\mathsf T}X_c)^{\mathsf T} = X_c^{\mathsf T}X_c$。它还有一个性质，本章的其余部分都依赖于这个性质。

::: theorem thm:covariance-psd (协方差矩阵是半正定的)
样本协方差矩阵$S$对应的数据矩阵为$N \times d$。该矩阵是对称半正定的。它正定当且仅当$X_c$的列线性无关，而这需要$N \ge d + 1$。
:::

::: proof
对于每一个$\mathbf{w}$在$\mathbb{R}^d$中，
$$ \mathbf{w}^{\mathsf T}S\mathbf{w} = \frac{1}{N - 1}(X_c\mathbf{w})^{\mathsf T}(X_c\mathbf{w}) = \frac{\lVert X_c\mathbf{w} \rVert^2}{N - 1} \ge 0 . $$
所以$S$是半正定的。它的值恰好为0当且仅当$X_c\mathbf{w} = \mathbf{0}$。所以，$\mathbf{w}^{\mathsf T}S\mathbf{w} > 0$对所有$\mathbf{w} \ne \mathbf{0}$成立，当且仅当$X_c$的零空间是$\{\mathbf{0}\}$，也就是当且仅当$X_c$的列线性无关。这些列位于$\mathbb{R}^N$中所有分量之和为0的向量构成的子空间内，该子空间的维数为$N - 1$。所以，$d$个线性无关的列需要$d \le N - 1$。
:::

::: lean thm:covariance-psd
:::

该定理是第12章中关于矩阵$X_c/\sqrt{N - 1}$的@exr:sym-ata。证明还说明了更多：数$\lVert X_c\mathbf{w} \rVert^2/(N - 1)$有其自身的含义，@sec:principal-components用到了它。

正定矩阵$S$有一幅图。根据@cor:principal-axes，满足$\mathbf{x}^{\mathsf T}S^{-1}\mathbf{x} = 1$的$\mathbf{x}$的集合是一个椭圆（更高维时是椭球）。它的轴沿着$S$的特征向量方向，轴的半长是$S$的特征值的平方根。我们称它为[协方差椭圆]{.idx}。@fig:covariance-ellipse画出了五个点的协方差椭圆。@sec:principal-components说明了为什么它的轴能描述点云的分布。

::: figure fig:covariance-ellipse {fig=a1-covariance-ellipse width=0.6}
五个中心点和对应$S = \begin{bmatrix} 5 & 4 \\ 4 & 5 \end{bmatrix}$的椭圆$\mathbf{x}^{\mathsf T}S^{-1}\mathbf{x} = 1$。它的长轴沿$(1, 1)$方向，半长为$\sqrt9 = 3$；短轴沿$(-1, 1)$方向，半长为$\sqrt1 = 1$。
:::

所有特征方差之和是**总方差**。它等于$S$的迹：
$$ \operatorname{tr} S = s_1^2 + \dots + s_d^2 = \frac{1}{N - 1}\sum_{i,j} (x_{ij} - m_j)^2 = \frac{\lVert X_c \rVert_F^2}{N - 1} . $$ {#eq:pca-total-variance}
它是各点到其均值的平方距离的平均值，其中分母用$N - 1$代替$N$。五个点有$\operatorname{tr} S = 10$，鸢尾数据有$\operatorname{tr} S = 4.573$。

::: pitfall pit:pca-n-or-n-minus-one
不同程序所用的因子并不相同。函数`numpy.cov`默认除以$N - 1$，而`numpy.var`除以$N$，许多机器学习教材用$N$作为协方差矩阵。PCA的方向不变。方差相差因子$N/(N - 1)$，这对小$N$很重要。比较两个程序的数值前，请先检查因子。
:::

::: check chk:pca-covariance
1. 求@chk:pca-data-matrix中三点$(2, 0)$、$(4, 1)$、$(6, 5)$的协方差矩阵及其相关系数。
2. 一个数据集有$N = 3$个样本和$d = 3$个特征。它的协方差矩阵可以是正定的吗？
3. 两个特征的方差分别为 4 和 9。它们的协方差的最大值和最小值分别是多少？
:::
