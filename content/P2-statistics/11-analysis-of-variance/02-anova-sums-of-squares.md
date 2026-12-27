---
title: 平方和与F检验
---

一个响应值偏离总均值可分为两部分：其组均值偏离总均值的部分，以及该响应值偏离其组均值的部分。@fig:anova-opening在一张图中标出了这两部分。对每个单位把这两部分平方后相加，再对所有单位求和，得到三个平方和，并且它们满足加法关系。

## 平方和分解

::: definition def:anova-sums-of-squares (平方和)
对于单向布局的数据，总平方和、组间平方和以及组内平方和为
$$ \operatorname{SST} = \sum_{i,j} (Y_{ij} - \overline{Y}_{\cdot\cdot})^2 , \qquad \operatorname{SSB} = \sum_i n_i (\overline{Y}_{i\cdot} - \overline{Y}_{\cdot\cdot})^2 , \qquad \operatorname{SSW} = \sum_{i,j} (Y_{ij} - \overline{Y}_{i\cdot})^2 . $$
:::

::: lean def:anova-sums-of-squares
:::

$\operatorname{SSB}$是**组间平方和**：各组均值相差越大，它越大。$\operatorname{SSW}$是**组内平方和**：它衡量组内的离散程度。而$\frac{\operatorname{SSW}}{N - k}$是$k$个样本方差的合并，权重为$n_i - 1$。

::: theorem thm:anova-decomposition (平方和的分解)
对任意数$y_{ij}$，有$\operatorname{SST} = \operatorname{SSB} + \operatorname{SSW}$。
:::

::: proof
写出$y_{ij} - \overline{y}_{\cdot\cdot} = (\overline{y}_{i\cdot} - \overline{y}_{\cdot\cdot}) + (y_{ij} - \overline{y}_{i\cdot})$，然后平方：
$$ \operatorname{SST} = \sum_{i,j}(\overline{y}_{i\cdot} - \overline{y}_{\cdot\cdot})^2 + \sum_{i,j}(y_{ij} - \overline{y}_{i\cdot})^2 + 2\sum_i (\overline{y}_{i\cdot} - \overline{y}_{\cdot\cdot}) \sum_j (y_{ij} - \overline{y}_{i\cdot}) . $$
第一个和是$\operatorname{SSB}$，因为它的项与$j$无关。第二个和是$\operatorname{SSW}$。在最后一项中，内层和对每个$i$都等于$n_i\overline{y}_{i\cdot} - n_i\overline{y}_{i\cdot} = 0$。
:::

::: lean thm:anova-decomposition
:::

@fig:anova-decomposition展示了兰兰的二十个地块各自的分解。下部各部分的平方和为$\operatorname{SSB} = 85$，上部各部分的平方和为$\operatorname{SSW} = 48$。

::: figure fig:anova-decomposition {fig=p2-anova-decomposition width=1}
兰兰的二十个地块各自的偏差$y_{ij} - \overline{y}_{\cdot\cdot}$，画成从总均值出发的条形。条形分成两部分：从0到圆点的部分$\overline{y}_{i\cdot} - \overline{y}_{\cdot\cdot}$是组间部分，从圆点到条形末端的部分$y_{ij} - \overline{y}_{i\cdot}$是组内部分。同一组的五个地块，组间部分相同。
:::

这个恒等式有几何意义。把$N$个响应排成向量$\mathbf{y}$，它属于$\mathbb{R}^N$。令$\mathbf{m}$为在各组$i$的位置上重复该组均值$\overline{y}_{i\cdot}$所得的向量，$\overline{y}_{\cdot\cdot}\mathbf{1}$为总均值向量。则$\mathbf{y} - \overline{y}_{\cdot\cdot}\mathbf{1} = (\mathbf{m} - \overline{y}_{\cdot\cdot}\mathbf{1}) + (\mathbf{y} - \mathbf{m})$，两个部分正交，而该定理就是勾股定理（@fig:anova-geometry）。

::: figure fig:anova-geometry {fig=p2-anova-geometry width=0.7}
中心化数据向量$\mathbf{y} - \overline{y}_{\cdot\cdot}\mathbf{1}$，其在处理空间中的投影$\mathbf{m} - \overline{y}_{\cdot\cdot}\mathbf{1}$（以平面形式绘制），以及残差$\mathbf{y} - \mathbf{m}$（垂直于投影）。平方长度分别为$\operatorname{SST}$、$\operatorname{SSB}$和$\operatorname{SSW}$。
:::

## 方差分析表与F检验

::: definition def:anova-mean-square (均方与F统计量)
组间的**均方**为$\operatorname{MSB} = \frac{\operatorname{SSB}}{k - 1}$，组内的均方为$\operatorname{MSW} = \frac{\operatorname{SSW}}{N - k}$。$F$统计量为$F = \frac{\operatorname{MSB}}{\operatorname{MSW}}$。
:::

::: lean def:anova-mean-square
:::

每个均方都是平方和除以它的自由度。共有$k$个组均值，它们通过一个线性关系与总均值相联系，因此$\operatorname{SSB}$有$k - 1$个自由度。每组$n_i$个偏差之和为0，因此$\operatorname{SSW}$有$\sum_i (n_i - 1) = N - k$个自由度。自由度像平方和一样相加：$(k - 1) + (N - k) = N - 1$。**方差分析表**对每一种变异来源列出平方和、自由度、均方和$F$统计量。

::: theorem thm:anova-f-null (F统计量的规律)
假设@def:anova-one-way-model的模型成立，且$1 < k < N$。则

1. $\frac{\operatorname{SSW}}{\sigma^2} \sim \chi^2(N - k)$，并且$\operatorname{SSW}$与组均值$\overline{Y}_{1\cdot}, \ldots, \overline{Y}_{k\cdot}$相互独立；
2. 在$H_0$下，$\frac{\operatorname{SSB}}{\sigma^2} \sim \chi^2(k - 1)$，且$F \sim F(k - 1, N - k)$。
:::

::: proof
设$\mathbf{Y}$为响应向量，$\boldsymbol{\mu}$为其均值，$\mathbf{Z} = \frac{1}{\sigma}(\mathbf{Y} - \boldsymbol{\mu})$是$\mathbb{R}^N$维标准正态向量。设$V_T$为由$k$个组的指示向量张成的处理空间，维数为$k$。设$V_0$为沿$\mathbf{1}$方向的直线，它位于$V_T$中。设$P_T$和$P_0$分别为到$V_T$和$V_0$的投影矩阵。

$\mathbf{y}$在$V_T$上的投影是各组的均值向量$\mathbf{m}$，因为$\mathbf{y} - \mathbf{m}$与每个指示变量正交：其每组内的分量之和为0。同样地，$P_0\mathbf{y} = \overline{y}_{\cdot\cdot}\mathbf{1}$。因此$\operatorname{SSW} = \lVert (I - P_T)\mathbf{Y} \rVert^2$和$\operatorname{SSB} = \lVert (P_T - P_0)\mathbf{Y} \rVert^2$。矩阵$P_T - P_0$是$L = V_T \cap V_0^\perp$上的正交投影矩阵，维数为$k - 1$。

1. 均值$\boldsymbol{\mu}$位于$V_T$中，因此$(I - P_T)\mathbf{Y} = \sigma(I - P_T)\mathbf{Z}$。对$P = P_T$应用定理@thm:sdist-projection-chi-squared，得到$\frac{\operatorname{SSW}}{\sigma^2} = \lVert (I - P_T)\mathbf{Z} \rVert^2 \sim \chi^2(N - k)$，且它与$P_T\mathbf{Z}$独立。各组均值是$P_T\mathbf{Y} = \boldsymbol{\mu} + \sigma P_T\mathbf{Z}$的元素。
2. 在$H_0$下，$\boldsymbol{\mu} = \mu\mathbf{1}$位于$V_0$中，因此$(P_T - P_0)\mathbf{Y} = \sigma(P_T - P_0)\mathbf{Z}$。对投影到$L$上的情形应用同一定理，得到$\frac{\operatorname{SSB}}{\sigma^2} \sim \chi^2(k - 1)$。它只由各组均值决定，因此由第1部分可知，它与$\operatorname{SSW}$独立。于是$F = \frac{(\operatorname{SSB}/\sigma^2)/(k - 1)}{(\operatorname{SSW}/\sigma^2)/(N - k)}$是@def:sdist-f之比，其中$\sigma$被约去。
:::

::: lean thm:anova-f-null
:::

当$F > F_{k-1,N-k,\alpha}$时，**F 检验**在显著性水平$\alpha$下拒绝$H_0$，其 p 值为$\mathbb{P}(F' \ge F)$，其中$F' \sim F(k - 1, N - k)$。该检验是单侧的：均值之间的差异会使$\operatorname{SSB}$变大，没有什么会使它变小。@fig:anova-f-null把$F$的模拟值与密度曲线作比较。

::: figure fig:anova-f-null {fig=p2-anova-f-null width=0.8}
取四组、每组5个均值相同的正态观测值，用固定随机种子模拟出20000个$F$的值；该直方图和$F(3, 16)$的密度曲线如下所示。在$F_{3,16,0.05} = 3.239$以外的阴影尾部包含5.0%的模拟值。
:::

::: example ex:anova-lan-table (兰兰的方差分析表)
对于兰兰的数据，$\operatorname{SSB} = 5\big((-2.5)^2 + 1.5^2 + (-1.5)^2 + 2.5^2\big) = 85$。四个组的离差平方和分别为10、10、10和18，所以$\operatorname{SSW} = 48$，并且$\operatorname{SST} = 133$。

| 来源 | SS | 自由度 | MS | $F$ |
| --- | --- | --- | --- | --- |
| 组间 | 85 | 3 | 28.33 | 9.44 |
| 组内 | 48 | 16 | 3.00 | |
| 总计 | 133 | 19 | | |

$F = 9.44$远高于$F_{3,16,0.05} = 3.239$，p值为0.0008。各肥料的效果不同。$\sigma$的估计值为$s = \sqrt{\operatorname{MSW}} = 1.73$千克。
:::

这张表由一个小算法输出。与公式$\operatorname{SST} = \sum y_{ij}^2 - N\overline{y}_{\cdot\cdot}^2$相比，对数据做两遍计算更稳妥：当均值相对于数据的离散程度很大时，该公式会丢失有效数字。

::: example ex:anova-cancellation (丢失有效数字)
给兰兰的二十个数值各加上$10^8$，就好像某个计数器从很大的起点开始计数。离差不改变，所以$\operatorname{SST} = 133$。在双精度下，按顺序累加时，公式$\sum y_{ij}^2 - N\overline{y}_{\cdot\cdot}^2$给出128。平方和约为$2 \cdot 10^{17}$，而该处相邻两个双精度数之差为32。若用$10^9$代替$10^8$，该公式给出0。两遍算法在两种情况下都得到133，因为它对较小的离差求平方。
:::

::: algorithm alg:anova-one-way (单因素方差分析)
输入：组$y_{i1}, \ldots, y_{in_i}$（$i = 1, \ldots, k$），以及显著性水平$\alpha$。

1. 计算$N$、组均值$\overline{y}_{i\cdot}$和总均值$\overline{y}_{\cdot\cdot}$。
2. 第二遍扫描时，把$n_i(\overline{y}_{i\cdot} - \overline{y}_{\cdot\cdot})^2$加到$\operatorname{SSB}$上，并把每个$(y_{ij} - \overline{y}_{i\cdot})^2$加到$\operatorname{SSW}$上。
3. 计算 $\operatorname{MSB}$、$\operatorname{MSW}$ 和 $F$。
4. 返回方差分析表和 p 值$\mathbb{P}(F' \ge F)$，其中用到由@alg:sdist-incomplete-beta给出的$F$的分布函数。
:::

```go file=examples/P2/anova/anova.go region=oneway
// OneWay returns the one-way ANOVA table of k groups, which may differ in
// size: the rows "between", "within" and "total".
func OneWay(groups [][]float64) Table {
    k, n, sum := len(groups), 0, 0.0
    for _, g := range groups {
        n += len(g)
        for _, v := range g {
            sum += v
        }
    }
    grand := sum / float64(n)
    ssb, ssw, sst := 0.0, 0.0, 0.0
    for _, g := range groups {
        m := mean(g)
        ssb += float64(len(g)) * (m - grand) * (m - grand)
        for _, v := range g {
            ssw += (v - m) * (v - m)
            sst += (v - grand) * (v - grand)
        }
    }
    t := Table{{Source: "between", SS: ssb, DF: k - 1}, {Source: "within", SS: ssw, DF: n - k}}
    return finish(t, sst, n-1)
}
```

## 两组

只有两组时，方差分析就是两样本$t$检验。

::: proposition prop:anova-f-two-groups (F 等于 t 的平方)
当$k = 2$时，$F = T^2$，其中$T$是由@prop:hyt-two-sample给出的两样本合并$t$统计量。$F$检验与双侧$t$检验给出相同的 p 值。
:::

::: proof
当$k = 2$时，$\overline{y}_{\cdot\cdot} = \frac{n_1\overline{y}_{1\cdot} + n_2\overline{y}_{2\cdot}}{n_1 + n_2}$，所以$\overline{y}_{1\cdot} - \overline{y}_{\cdot\cdot} = \frac{n_2}{N}(\overline{y}_{1\cdot} - \overline{y}_{2\cdot})$和$\overline{y}_{2\cdot} - \overline{y}_{\cdot\cdot} = -\frac{n_1}{N}(\overline{y}_{1\cdot} - \overline{y}_{2\cdot})$。于是
$$ \operatorname{SSB} = \frac{n_1n_2^2 + n_2n_1^2}{N^2}(\overline{y}_{1\cdot} - \overline{y}_{2\cdot})^2 = \frac{(\overline{y}_{1\cdot} - \overline{y}_{2\cdot})^2}{\frac{1}{n_1} + \frac{1}{n_2}} . $$
$\operatorname{MSB} = \operatorname{SSB}$，并且$\operatorname{MSW}$是自由度为$N - 2$的合并方差$s_p^2$。所以$F = \frac{(\overline{y}_{1\cdot} - \overline{y}_{2\cdot})^2}{s_p^2(1/n_1 + 1/n_2)} = T^2$。如果$T \sim t(N - 2)$，则$T^2 \sim F(1, N - 2)$，并且$\mathbb{P}(T^2 \ge t^2) = \mathbb{P}(|T| \ge |t|)$。
:::

::: lean prop:anova-f-two-groups
:::

::: check chk:anova-sums-of-squares
1. 三组各有4个数据，均值分别为5、7和9，样本方差分别为2、3和1。求$\operatorname{SSB}$、$\operatorname{SSW}$和$F$。
2. 一项研究有$k = 4$组，共$N = 30$个观测单位。求其方差分析表三行的自由度。
3. 为什么$F$检验仅在$F$取较大值时拒绝？
:::
