---
title: 中心化、标准化与相关性
---

企鹅数据的四列单位各不相同。在@sec:dmx-opening中，体重的方差是643131 g²，喙深的方差是3.90 mm²。这两个数没法直接比较，所以像主成分分析那样把它们相加的方法，结果会取决于所用的单位。

## 标准化数据

设$s_j = \sqrt{s_{jj}}$为$j$列的标准差，且设$D_s = \operatorname{diag}(s_1, \ldots, s_p)$。

::: definition def:dmx-standardized (标准化数据)
设$X \in \mathbb{R}^{n \times p}$的均值为$\bar{x}$，各列标准差为$s_1, \ldots, s_p$，且都为正数。**标准化数据**是矩阵
$$ Z = X_c D_s^{-1} , \qquad z_{ij} = \frac{x_{ij} - \bar{x}_j}{s_j} . $$
$z_{ij}$是变量$j$中项目$i$的z分数。
:::

::: lean def:dmx-standardized
:::

每列的$Z$均值为0，方差为1，且无单位。文件中的第一只企鹅的鳍足长度为181毫米，质量为3750克，因此其z分数为$(181 - 200.92)/14.06 = -1.42$和$(3750 - 4201.75)/801.95 = -0.56$。

::: definition def:dmx-correlation-matrix (样本相关矩阵)
设$S$是$X$的样本协方差矩阵，其对角元都为正。**样本相关矩阵**定义为$X$的样本相关矩阵，为
$$ R = D_s^{-1} S D_s^{-1} , \qquad r_{jk} = \frac{s_{jk}}{s_j s_k} . $$
:::

::: lean def:dmx-correlation-matrix
:::

元素$r_{jk}$是P1相关系数的样本值；由$X_c$各列的柯西-施瓦茨不等式可知，它落在$[-1, 1]$内。$R$的对角线元素全是1。对于企鹅数据，各列依次是喙长、喙深、鳍足长度和体重：
$$ R = \begin{bmatrix} 1 & -0.235 & 0.656 & 0.595 \\ -0.235 & 1 & -0.584 & -0.472 \\ 0.656 & -0.584 & 1 & 0.871 \\ 0.595 & -0.472 & 0.871 & 1 \end{bmatrix} . $$
相关性最强的一对是鳍和体重，其值为$r_{34} = 0.871$。

::: proposition prop:dmx-correlation-scaling (相关性不关注单位。)
设$X \in \mathbb{R}^{n \times p}$的列标准差为正。

1. $Z$的样本协方差矩阵是$R$的样本相关矩阵$X$。
2. 设$A$为对角矩阵，其对角线元素全为正；设$c \in \mathbb{R}^p$，并设$Y = XA + \mathbf{1} c^{\mathsf T}$。那么$S_Y = A S_X A$，且$R_Y = R_X$。
:::

::: proof
$Z$的列均值为0，因此$Z$是其自身的中心化矩阵。它的协方差是
$$ \frac{1}{n - 1} Z^{\mathsf T} Z = D_s^{-1} \Big( \frac{1}{n - 1} X_c^{\mathsf T} X_c \Big) D_s^{-1} = D_s^{-1} S D_s^{-1} = R . $$
第二部分中，$Y$的均值是$A \bar{x} + c$，所以$Y_c = Y - \mathbf{1}(A\bar{x} + c)^{\mathsf T} = X_c A$，因为$A$是对称的。于是$S_Y = \frac{1}{n - 1} A X_c^{\mathsf T} X_c A = A S_X A$。$S_Y$的对角线是$a_j^2 s_{jj}$，所以$Y$的标准差分别为$a_j s_j$和$D_{s,Y} = A D_s$。对角矩阵可以相乘交换顺序，所以
$$ R_Y = (A D_s)^{-1} A S_X A (A D_s)^{-1} = D_s^{-1} A^{-1} A S_X A A^{-1} D_s^{-1} = R_X . $$
:::

::: lean prop:dmx-correlation-scaling
:::

该命题需要$A$为正。一个负的$a_j$会改变行和列$j$的$R$，且一个非对角线的矩阵$A$会混合变量。@exr:dmx-rescaled-copy考察符号。

## 缩放会改变主成分。

协方差确实带有单位，由其特征向量推导出来的一切也都带有单位。A1 曾提醒过这一点（@pit:pca-units）。@fig:dmx-scaling画出了原始数据和标准化数据的第一主方向。

::: figure fig:dmx-scaling {fig=c5-dmx-scaling width=0.85}
企鹅数据的第一主方向的四个分量。左图来自原始数据的协方差，其中体重（克）占了方差的99.99%。右图来自标准化数据的协方差，即相关矩阵，其中四个测量量都参与，第一主成分占方差的68.84%。
:::

对原始数据来说，第一主方向是$(0.0040, -0.0012, 0.0153, 0.9999)$。它几乎就是体重轴，其特征值占$S$迹的99.99%。如果改用千克来计量体重，第一主方向就变成$(0.265, -0.078, 0.960, 0.048)$，占方差的91.97%。这时鳍足长度占主导，因为在新$S$中，它197.7 mm²的方差是最大的数。

标准化数据的协方差是$R$。其特征值为2.7538、0.7725、0.3652和0.1085，它们的和是4。各主成分所占的比例分别是68.84%、19.31%、9.13%和2.71%。第一主方向是$(0.455, -0.400, 0.576, 0.548)$：大鸟的喙长、鳍足长、体重重，喙较浅。根据@prop:dmx-correlation-scaling，这个答案不会因为改用英寸或磅而改变。

标准化是一种选择，不是规则。如果所有列单位相同，且取值范围有意义，比如数字图像的64个像素强度，那么把方差小的列缩放到方差为1会放大噪声。在1797张数字图像中，角落里的像素56除一张图外全是0。标准化之后，这一个亮点就和笔画上的像素有同样的权重；还有另外三个像素在所有图像里都是0，所以下面的算法遇到它们会停住。

## 标准化算法

::: algorithm alg:dmx-standardize (标准化列)
**输入：** 一个矩阵$X \in \mathbb{R}^{n \times p}$，满足$n \ge 2$。

1. 对每一列$j$，计算平均值$\bar{x}_j$。
2. 对每一列$j$，先算出$s_j$，取$\frac{1}{n - 1} \sum_i (x_{ij} - \bar{x}_j)^2$的算术平方根。如果$s_j = 0$，就停止：这一列是常数。
3. 返回$z_{ij} = (x_{ij} - \bar{x}_j)/s_j$，同时返回$\bar{x}$和$s$。

**输出：** $Z$、$\bar{x}$和$s$。计算代价是$O(np)$。
:::

这个 Go 函数分两遍算：第二遍再计算与均值的偏差。它不用一趟算完的公式$\sum x^2 - n \bar{x}^2$，因为当均值相对波动很大时，这个公式会丢失有效数字。

```go file=examples/C5/describe/describe.go region=standardize
n, p := len(X), len(X[0])
m = Mean(X)
s = make([]float64, p)
for _, x := range X {
    for j := range x {
        s[j] += (x[j] - m[j]) * (x[j] - m[j])
    }
}
for j := range s {
    s[j] = math.Sqrt(s[j] / float64(n-1)) // the sample standard deviation
    if s[j] == 0 {
        return nil, nil, nil, errors.New("describe: a constant column")
    }
}
Z = make([][]float64, n)
for i, x := range X {
    Z[i] = make([]float64, p)
    for j := range x {
        Z[i][j] = (x[j] - m[j]) / s[j]
    }
}
```

该程序保留$\bar{x}$和$s$，因为新项目必须依据训练数据的数值进行缩放，而不是依据其自身数值。

## 稳健缩放

均值和标准差会被一个坏值带偏。假设第一只企鹅的体重被误录成37500 g，而不是3750 g。体重的标准差就从802 g升到1971 g，鳍足长度和体重的相关性从0.871降到0.283。

P2 的中位数绝对偏差（@def:desc-mad）能顶住这类异常值。稳健缩放用第$j$列的中位数$m_j$代替均值，用$1.4826 \cdot \operatorname{MAD}_j$代替标准差：
$$ z_{ij} = \frac{x_{ij} - m_j}{1.4826 \cdot \operatorname{MAD}_j} . $$
这个因子让$1.4826 \cdot \operatorname{MAD}$对正态数据成为$\sigma$的估计。在企鹅数据中，中位数分别是44.45 mm、17.3 mm、197 mm和4050 g，MAD 分别是4.75 mm、1.5 mm、11 mm和600 g。体重用$1.4826 \cdot 600 = 889.6$ g来缩放，接近标准差802 g。录错之后，体重的中位数和 MAD 完全不变。那个坏值的稳健 z 分数是37.6，普通 z 分数只有16.8，所以它更容易被找出来。

::: check chk:dmx-scaling
1. 一列数据的均值为10，标准差为4。值2和16的z分数分别是多少？
2. 为什么相关矩阵的迹等于$p$？
3. 我们以厘米而非毫米来测量鳍足。$S$、$R$以及$S$的第一个主方向中，哪一个会发生变化？
:::
