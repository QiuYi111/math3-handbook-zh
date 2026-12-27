---
title: 两个因子
---

明测试了两种灌溉方案和三种水稻品种，在十二块田地上进行。每种方案与品种的组合都有两块试验田。他希望得到三个答案：灌溉方案是否有影响，水稻品种是否有影响，以及最佳品种是否依赖于灌溉方案？

## 模型

::: definition def:anova-two-way-model (双向模型)
因子$A$有$a$个水平，因子$B$有$b$个水平。单元格$(i, j)$包含$n$个单位，其响应为
$$ Y_{ijl} = \mu + \alpha_i + \beta_j + \gamma_{ij} + \varepsilon_{ijl} , \qquad l = 1, \ldots, n , $$
其中，$\varepsilon_{ijl}$是相互独立的$\mathcal{N}(0, \sigma^2)$和$\sum_i \alpha_i = \sum_j \beta_j = 0$，对每一个$j$成立$\sum_i \gamma_{ij} = 0$，对每一个$i$成立$\sum_j \gamma_{ij} = 0$。该模型的分析是**两因素方差分析**。每单元格中的单位数量相同的实验设计称为**平衡设计**。
:::

::: lean def:anova-two-way-model
:::

$\alpha_i$和$\beta_j$是主效应。单元均值是$\mu_{ij} = \mu + \alpha_i + \beta_j + \gamma_{ij}$。

::: definition def:anova-interaction (交互作用)
单元格$(i, j)$的**交互作用**为$\gamma_{ij} = \mu_{ij} - \overline{\mu}_{i\cdot} - \overline{\mu}_{\cdot j} + \overline{\mu}_{\cdot\cdot}$，其中圆点表示对该下标的平均。当存在某个$\gamma_{ij} \ne 0$时，称两因素有交互作用。
:::

::: lean def:anova-interaction
:::

无交互作用时，各处理方案下品种变化的影响相同，单元均值对$j$的线条平行（@fig:anova-interaction）。

::: figure fig:anova-interaction {fig=p2-anova-interaction width=1}
两因素设计中，以$B$的水平为横轴，每个$A$水平画一条线。左图：无交互作用，各线平行。右图：有交互作用，线与线之间的间距随$B$变化。
:::

## 分解

写出$\overline{Y}_{ij\cdot}$表示单元格均值，$\overline{Y}_{i\cdot\cdot}$和$\overline{Y}_{\cdot j\cdot}$分别表示行均值和列均值，$\overline{Y}$表示总均值。定义
$$ \operatorname{SSA} = bn\sum_i (\overline{Y}_{i\cdot\cdot} - \overline{Y})^2 , \qquad \operatorname{SSB} = an\sum_j (\overline{Y}_{\cdot j\cdot} - \overline{Y})^2 , $$
$$ \operatorname{SSAB} = n\sum_{i,j} (\overline{Y}_{ij\cdot} - \overline{Y}_{i\cdot\cdot} - \overline{Y}_{\cdot j\cdot} + \overline{Y})^2 , \qquad \operatorname{SSE} = \sum_{i,j,l} (Y_{ijl} - \overline{Y}_{ij\cdot})^2 . $$

::: theorem thm:anova-two-way-decomposition (两因素分解)
在平衡设计中，$\operatorname{SST} = \operatorname{SSA} + \operatorname{SSB} + \operatorname{SSAB} + \operatorname{SSE}$。如果所有$\alpha_i$均为0，则$\frac{\operatorname{SSA}/(a - 1)}{\operatorname{SSE}/(ab(n - 1))} \sim F(a - 1, ab(n - 1))$。对$B$在$b - 1$为0时同样成立；交互作用项在$(a - 1)(b - 1)$个自由度下也成立。
:::

::: proof
将$Y_{ijl} - \overline{Y} = r_i + c_j + g_{ij} + e_{ijl}$写为$r_i = \overline{Y}_{i\cdot\cdot} - \overline{Y}$、$c_j = \overline{Y}_{\cdot j\cdot} - \overline{Y}$、$g_{ij} = \overline{Y}_{ij\cdot} - \overline{Y}_{i\cdot\cdot} - \overline{Y}_{\cdot j\cdot} + \overline{Y}$和$e_{ijl} = Y_{ijl} - \overline{Y}_{ij\cdot}$之和。作为$\mathbb{R}^{abn}$中的向量，这四个部分两两正交。例如，$\sum_{i,j,l} r_ic_j = n(\sum_i r_i)(\sum_j c_j) = 0$，因为设计是平衡的且$\sum_i r_i = 0$。又如，$\sum_{i,j,l} r_ig_{ij} = n\sum_i r_i\sum_j g_{ij} = 0$，因为$g$的每一行之和为0。部分$e$在每个单元格内之和为0，而其他三个部分在每个单元格内为常数。它们的长度平方就是四个平方和，由勾股定理得到总和。

这四个部分是$\mathbf{Y}$在四个正交子空间上的投影。它们的维数分别是$a - 1$、$b - 1$、$(a - 1)(b - 1)$和$ab(n - 1)$，由各求和条件下的自由取值个数决定。如果所有$\alpha_i = 0$成立，则均值向量在行空间上的投影为零。于是对$\frac{\mathbf{Y} - \mathbb{E}\mathbf{Y}}{\sigma}$应用@thm:sdist-projection-chi-squared，可知$\frac{\operatorname{SSA}}{\sigma^2}$和$\frac{\operatorname{SSE}}{\sigma^2}$相互独立，分别服从$\chi^2(a - 1)$和$\chi^2(ab(n - 1))$。该比值服从@def:sdist-f分布。$B$的情况和交互作用的情况相同。
:::

::: lean thm:anova-two-way-decomposition
:::

::: algorithm alg:anova-two-way (两因素表)
1. 计算每个单元格、行、列以及总均值。
2. 按上面的方法计算$\operatorname{SSA}$、$\operatorname{SSB}$、$\operatorname{SSAB}$和$\operatorname{SSE}$，并计算$\operatorname{SST}$作检验。
3. 将每一项除以其自由度，得到均方。
4. 将$A$、$B$和$AB$的均方分别除以$\operatorname{MSE}$，求$F$分布的上尾。
:::

```go file=examples/P2/anova/anova.go region=twoway
var ssa, ssb, ssab, sse, sst float64
for i := range y {
    ssa += float64(b*n) * (row[i] - grand) * (row[i] - grand)
    for j := range y[i] {
        g := cell[i][j] - row[i] - col[j] + grand
        ssab += float64(n) * g * g
        for _, v := range y[i][j] {
            sse += (v - cell[i][j]) * (v - cell[i][j])
            sst += (v - grand) * (v - grand)
        }
    }
}
for j := range col {
    ssb += float64(a*n) * (col[j] - grand) * (col[j] - grand)
}
```

::: example ex:anova-minh (灌溉与品种)
明的产量（单位：吨/公顷）为：方案1下，品种1、2、3分别为$(6, 8)$、$(9, 11)$、$(7, 9)$；方案2下分别为$(10, 12)$、$(14, 12)$、$(15, 17)$。单元格均值为$7, 10, 8$和$11, 13, 16$。方案均值为8.33和13.33，品种均值为9、11.5和12，且$\overline{Y} = 10.83$。

| 来源 | 组间平方和 | 自由度 | 均方 | F值 | p值 |
|---|---|---|---|---|---|
| 计划 | 75 | 1 | 75 | 37.5 | 0.0009 |
| 品种 | 20.67 | 2 | 10.33 | 5.17 | 0.050 |
| 交互作用 | 14 | 2 | 7 | 3.5 | 0.098 |
| 错误 | 12 | 6 | 2 | | |
| 总计 | 121.67 | 11 | | | |

方案2比方案1高5吨。交互作用估计值为$\pm 0.5$、$\pm 1$和$\mp 1.5$：品种3在方案1下最差，在方案2下最好。每单元格只有两块地时，交互作用的$F$检验功效很低，$p = 0.098$不能说明各线平行。
:::

@fig:anova-two-way-table给出了一个更大的表，其中交互作用是每个单元格均值中行和列都不能解释的部分。

::: figure fig:anova-two-way-table {fig=p2-anova-two-way-table width=0.8}
一个$3 \times 4$表，把单元格均值分解为总均值、行效应、列效应和交互作用四部分。每个单元格均值就是该位置上这四个部分之和。交互作用在每一行、每一列上的和都为0。
:::

有交互作用时，主效应是对另一因素各水平的平均，可能掩盖方向相反的作用。此时应比较单元格均值，或在另一因素的每个水平下比较某一因素各水平。

::: example ex:anova-minh-simple (分品种比较两种方案)
对明来说，在每个品种内比较两个方案。两个单元格均值之差的标准误为$\sqrt{2\operatorname{MSE}/n} = \sqrt{2 \cdot 2/2} = 1.41$，自由度为6，且$t_{6,0.025} = 2.447$。方案2减方案1的差为4、3和8吨，对应的t值分别为$t = 2.83$、$2.12$和$5.66$。品种3中方案2好得多；品种2中，数据在5%水平下显示不出差异。5吨的主效应是4、3和8的平均，掩盖了它们的分散程度。同时做三个这样的检验，需要作@sec:anova-contrasts中所述的校正。
:::

::: pitfall pit:anova-unbalanced (不平衡设计)
证明需要各单元格的样本量相等。样本量不等时，部分$r$和$c$不正交，且$\operatorname{SSA}$取决于是否先拟合$B$。这时软件会输出顺序平方和或调整平方和，它们相加不等于$\operatorname{SST}$。应使用@sec:anova-regression中嵌套模型的比较。
:::

## 更多因素

同样的方法也适用于平衡设计中的三个或更多因素。设有因素$A$、$B$和$C$，水平数分别为$a$、$b$和$c$，每单元格有$n$个单位。总平方和分成七部分和误差：三个主效应、三个两因素交互作用和一个三因素交互作用。每部分的自由度是其各因素$(\text{levels} - 1)$的乘积，例如$ABC$的自由度为$(a - 1)(b - 1)(c - 1)$。每部分是其自身子空间上投影长度的平方，如@thm:anova-two-way-decomposition所示；每个$F$是其均方除以$\operatorname{MSE}$。例如，三个因素各取两个水平、每单元格$n = 2$时，共有16个单位：七部分的自由度各为1，误差自由度为8。三个或更多因素的交互作用通常难以解释；交互作用很大时，应检查单元格均值。

::: check chk:anova-two-way
1. 一个$3 \times 4$设计每单元有$n = 2$个单位。给出四个平方和的自由度。
2. 一个$2 \times 2$表的单元格均值为$\mu_{11} = 5$、$\mu_{12} = 7$、$\mu_{21} = 6$、$\mu_{22} = 8$。求$\gamma_{11}$。
3. 为何当$n = 1$时无法检验交互作用？
:::
