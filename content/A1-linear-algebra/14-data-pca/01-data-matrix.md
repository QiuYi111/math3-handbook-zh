---
title: 数据作为矩阵
---

本章中的数据集是一个表格。每一行描述一个对象，即一个[样本]{.idx}；每一列给出一种测量量，即一个[特征]{.idx}。以下是鸢尾花表格中的三行，分别是每种物种的第一朵花：

| 花朵 | 花萼长度 | 花萼宽度 | 花瓣长度 | 花瓣宽度 | 种类 |
| --- | --- | --- | --- | --- | --- |
| 1 | 5.1 | 3.5 | 1.4 | 0.2 | 山鸢尾 |
| 51 | 7.0 | 3.2 | 4.7 | 1.4 | 花瓣种类：versicolor |
| 101 | 6.3 | 3.3 | 6.0 | 2.5 | 兰兰 |

一行的四个数组成$\mathbb{R}^4$中的向量$\mathbf{x}_i$，即四维空间中的一个点。150个点形成一团点云，@fig:pca-opening显示它在两个特征平面上的投影。物种是标签，不是数字，PCA不使用它。

有$N$个样本和$d$个特征时，**数据矩阵**是$N \times d$矩阵$X$，其第$i$行是$\mathbf{x}_i^{\mathsf T}$。因此，元素$x_{ij}$是第$i$个样本的第$j$个特征。对鸢尾花数据，$N = 150$且$d = 4$。在PCA的应用中，$N$常远大于$d$，但并非总是如此：一组100张$64 \times 64$像素的图片有$N = 100$和$d = 4096$。

## 居中

数据的[均值]{.idx}是点$\mathbf{m} = (\mathbf{x}_1 + \dots + \mathbf{x}_N)/N$，它的第$m_j$个分量是第$j$列的平均值。对鸢尾花数据，
$$ \mathbf{m} = (5.843,\ 3.057,\ 3.758,\ 1.199) . $$
PCA研究点如何围绕均值分布，而不是均值在哪里。因此，第一步是把均值移到原点。

::: definition def:centred-data (中心化数据)
设$X$是$N \times d$数据矩阵，其各行为$\mathbf{x}_1^{\mathsf T}, \dots, \mathbf{x}_N^{\mathsf T}$，均值为$\mathbf{m}$。**中心化数据**是$N \times d$矩阵$X_c$，其第$i$行是$(\mathbf{x}_i - \mathbf{m})^{\mathsf T}$。用矩阵形式表示，
$$ X_c = X - \mathbf{1}\mathbf{m}^{\mathsf T} , $$ {#eq:pca-centre}
其中$\mathbf{1}$是$\mathbb{R}^N$中的所有分量均为1的向量。
:::

::: lean def:centred-data
:::

$X_c$每一列的和为0，因为各项与平均值的偏差之和为0。用符号表示，$\mathbf{1}^{\mathsf T}X_c = \mathbf{0}^{\mathsf T}$。

::: example ex:pca-five-points (五个点)
我们全章都使用平面上的五个点$(1, 2)$、$(3, 4)$、$(4, 5)$、$(5, 8)$、$(7, 6)$。它们的平均值是$\mathbf{m} = (20/5, 25/5) = (4, 5)$，且
$$ X = \begin{bmatrix} 1 & 2 \\ 3 & 4 \\ 4 & 5 \\ 5 & 8 \\ 7 & 6 \end{bmatrix}, \qquad X_c = \begin{bmatrix} -3 & -3 \\ -1 & -1 \\ 0 & 0 \\ 1 & 3 \\ 3 & 1 \end{bmatrix} . $$
$X_c$每一列的和为0。第三个点是均值，因此它移动到原点。
:::

@fig:centring显示两个特征平面上鸢尾花数据的中心化。点云平移了，但形状没有变。

::: figure fig:centring {fig=a1-centring width=0.95}
(a) 150朵花的花瓣长度和花萼长度（单位：厘米），空心点是它们的均值点$(3.758, 5.843)$。(b) 同样的花中心化后：均值在原点，点云形状不变。
:::

中心化是一种投影。矩阵$X$的每一列$\mathbf{c}$减去它的均值乘以$\mathbf{1}$，而$\mathbf{c}$的均值变为$(\mathbf{1} \cdot \mathbf{c})/N$。所以新列是$\mathbf{c} - \frac{\mathbf{1} \cdot \mathbf{c}}{\mathbf{1} \cdot \mathbf{1}}\mathbf{1}$，即$\mathbf{c}$垂直于$\mathbf{1}$的部分。由@prop:orth-projection-matrix中的投影矩阵，
$$ X_c = \Bigl(I - \tfrac1N\mathbf{1}\mathbf{1}^{\mathsf T}\Bigr)X . $$
括号中的矩阵是[中心化矩阵]{.idx}。它将$\mathbb{R}^N$投影到各分量和为0的子空间上，因此两次中心化的结果与一次中心化相同。

在Go中，`examples/A1/pca`包的函数`Centre`分两遍遍历各行，计算均值和中心化数据：

```go file=examples/A1/pca/pca.go region=centre
n, d := len(x), len(x[0])
mean = make([]float64, d)
for _, row := range x {
    for j, v := range row {
        mean[j] += v
    }
}
for j := range mean {
    mean[j] /= float64(n)
}
xc = make(Matrix, n)
for i, row := range x {
    xc[i] = make([]float64, d)
    for j, v := range row {
        xc[i][j] = v - mean[j]
    }
}
return mean, xc
```

## 分散与缩放

一个特征的分散程度用它的方差表示。第$j$列的[方差]{.idx}是
$$ s_j^2 = \frac{1}{N - 1}\sum_{i=1}^{N} (x_{ij} - m_j)^2 = \frac{\lVert \text{column } j \text{ of } X_c \rVert^2}{N - 1} , $$ {#eq:pca-variance}
其平方根$s_j$是[标准差]{.idx}。对五个点，$X_c$两列的平方长度都是$9 + 1 + 0 + 1 + 9 = 20$，所以$s_1^2 = s_2^2 = 20/4 = 5$。鸢尾花四个特征的标准差分别为$0.828$、$0.436$、$1.765$、 $0.762$ cm。花瓣长度变化最大。

除以$N - 1$而不除以$N$，在统计学中有其原因。偏差$x_{ij} - m_j$是从同一组数据的均值量起的，而这个均值比总体的真实中心离这些点稍近。除以$N - 1$在平均意义上修正了这一点。在线性代数中，这个因子无关紧要：它把所有方差乘以同一个数，不改变任何方向。

方差取决于单位。以毫米计的长度是以厘米计的同一长度的 10 倍，方差则是 100 倍。当特征具有不同的单位，或单位的大小不同时，我们通常会对数据进行[标准化]{.idx}：将$X_c$的每一列都除以其标准差。标准化后，数据的每一列均值都为 0，方差都为 1，而且没有单位。@sec:iris展示了这一选择对 PCA 结果的影响有多大。

::: pitfall pit:pca-units
PCA的结果取决于特征的单位。如果一列以克为单位，另一列以千克为单位，则前者的方差是后者的$10^6$倍，PCA会报告第一个特征最重要。运行PCA之前，先判断单位是否可比。如果不可比，就进行标准化。
:::

::: check chk:pca-data-matrix
1. 将数据$(2, 0)$、$(4, 1)$、$(6, 5)$居中，并检查$X_c$的每一列之和是否为0。
2. 求这三个点的两个特征的方差。
3. 一个特征的方差是$4\ \text{cm}^2$。换算成平方毫米后，它的方差是多少？
:::
