---
title: 区组
---

兰兰的二十个试验点分布在田地的五个带状区域中，且每条带的土壤不同。如果四种肥料在各带间分布不均，土壤会增加组内变异，从而导致比较结果产生偏差。她可以做得更好：让每种肥料在每个带中各使用一次，并将它们随机分配到该带的四个试验点上。

## 设计

::: definition def:anova-block-design (随机区组设计)
在**随机区组设计**中，单位被分成$b$个区组，每个区组有$k$个相似的单位。每种处理各分配到每个区组中的一个单位，处理在每个区组内的分配顺序是随机的。每种处理逐一分配，共$k$种处理。模型为
$$ Y_{ij} = \mu + \tau_i + \beta_j + \varepsilon_{ij} , \qquad \textstyle\sum_i \tau_i = \sum_j \beta_j = 0 , $$
其中误差$\varepsilon_{ij} \sim \mathcal{N}(0, \sigma^2)$相互独立，下标$i$表示处理，下标$j$表示区组。
:::

::: lean def:anova-block-design
:::

这是$n = 1$且无交互作用的两因素模型。处理平方和和区组平方和分别为$\operatorname{SS}_{\text{tr}} = b\sum_i (\overline{Y}_{i\cdot} - \overline{Y})^2$和$\operatorname{SS}_{\text{bl}} = k\sum_j (\overline{Y}_{\cdot j} - \overline{Y})^2$。误差部分就是原来交互作用的那一部分：
$$ \operatorname{SSE} = \sum_{i,j} (Y_{ij} - \overline{Y}_{i\cdot} - \overline{Y}_{\cdot j} + \overline{Y})^2 , $$
其自由度为$(k - 1)(b - 1)$。对@thm:anova-two-way-decomposition的证明取$n = 1$，可得$\operatorname{SST} = \operatorname{SS}_{\text{tr}} + \operatorname{SS}_{\text{bl}} + \operatorname{SSE}$。在该模型中，均值向量在交互空间上没有分量，所以$\frac{\operatorname{SSE}}{\sigma^2} \sim \chi^2((k - 1)(b - 1))$。如果所有$\tau_i = 0$，则$F = \frac{\operatorname{SS}_{\text{tr}}/(k - 1)}{\operatorname{SSE}/((k - 1)(b - 1))} \sim F(k - 1, (k - 1)(b - 1))$。

```go file=examples/P2/anova/anova.go region=blocks
var sstr, ssbl, sse, sst float64
for i := range y {
    sstr += float64(b) * (tr[i] - grand) * (tr[i] - grand)
    for j, v := range y[i] {
        e := v - tr[i] - bl[j] + grand
        sse += e * e
        sst += (v - grand) * (v - grand)
    }
}
for j := range bl {
    ssbl += float64(k) * (bl[j] - grand) * (bl[j] - grand)
}
```

区组效应从误差中分离出去了。对同一数据做单因素分析时，组内平方和中含有$\operatorname{SS}_{\text{bl}} + \operatorname{SSE}$。如果各区组之间有差异，$\operatorname{MSE}$会小得多，检验功效也更高。代价是误差的自由度少了$b - 1$。

::: example ex:anova-lan-strips (兰兰的分条田块)
下一季，兰兰采用区组设计，把五条带作为区组。为了比较两种分析，假设她得到的二十个产量和原来一样。按条带统计，肥料A的产量为21、20、23、19、22，肥料B为26、23、27、24、25，肥料C为24、21、23、20、22，肥料D为29、27、26、24、24。各条带的均值分别为25、22.75、24.75、21.75和23.25。

| 来源 | 组间平方和 | 自由度 | 均方 | F值 | p值 |
|---|---|---|---|---|---|
| 肥料 | 85 | 3 | 28.33 | 18.89 | 0.0001 |
| 条带 | 30 | 4 | 7.5 | 5.00 | 0.013 |
| 错误 | 18 | 12 | 1.5 | | |
| 总计 | 133 | 19 | | | |

肥料平方和与@ex:anova-lan-table相同，都是85，因为它只取决于组均值。单因素方差分析的组内平方和48分为两部分：条带部分30，误差部分18。误差均方从3降到1.5，$F$翻倍，从9.44增至18.89。5%临界值从$F_{3,16,0.05} = 3.24$升至$F_{3,12,0.05} = 3.49$，代价不大。
:::

## 配对是两个元素组成的块。

::: proposition prop:anova-paired-as-block (配对t检验是一种区块分析。)
对于$k = 2$个处理在$b$个区组中的设计，设$d_j = Y_{1j} - Y_{2j}$，其均值为$\overline{d}$，方差为$s_d^2$。则区组$F$统计量是@prop:cint-paired的配对$t$统计量的平方：
$$ F = \Big(\frac{\overline{d}}{s_d/\sqrt b}\Big)^2 . $$
:::

::: proof
对于$k = 2$、$\overline{Y}_{1\cdot} - \overline{Y} = \frac{\overline{d}}{2}$和$\overline{Y}_{2\cdot} - \overline{Y} = -\frac{\overline{d}}{2}$，所以$\operatorname{SS}_{\text{tr}} = 2b\frac{\overline{d}^2}{4} = \frac{b\overline{d}^2}{2}$。单位$(1, j)$的残差是
$$ Y_{1j} - \tfrac12(Y_{1j} + Y_{2j}) - \overline{Y}_{1\cdot} + \overline{Y} = \tfrac12 d_j - \tfrac12\overline{d} , $$
$(2, j)$的残差为其相反数。因此，$\operatorname{SSE} = \frac12\sum_j (d_j - \overline{d})^2 = \frac{(b - 1)s_d^2}{2}$具有$b - 1$个自由度。然后是$F = \frac{b\overline{d}^2/2}{s_d^2/2} = \frac{b\overline{d}^2}{s_d^2}$。
:::

::: lean prop:anova-paired-as-block
:::

::: example ex:anova-sleep-blocks (学生睡眠数据)
@ex:desc-sleep-pairs的十名患者每人服用了两种药物。每位患者构成一个两人的区块。

| 来源 | 平方和 | 自由度 | 均方 | F值 | p值 |
|---|---|---|---|---|---|
| 药物 | 12.48 | 1 | 12.48 | 16.50 | 0.003 |
| 患者 | 58.08 | 9 | 6.45 | 8.53 | |
| 误差 | 6.81 | 9 | 0.76 | | |
| 总计 | 77.37 | 19 | | | |

$F = 16.50 = 4.062^2$是配对$t$的平方。忽略患者因素的单因素方差分析，其组内平方和为$58.08 + 6.81 = 64.89$，自由度为18，得到$F = 3.46$和$p = 0.079$。患者间的差异远大于药物间的差异，区组设计消除了这种变异（@fig:anova-blocks）。
:::

::: figure fig:anova-blocks {fig=p2-anova-blocks width=0.9}
学生睡眠数据。左图：两种药物作用下两组患者的额外睡眠时间，两组数据有重叠；右图：每位患者两个数值用线连接，十条线中有九条上升，一条保持水平。
:::

## 费舍尔的三个原则

费舍尔在罗特汉斯特设计田间试验时遵循三个原则[@fisher1935; @krishnan1997]。重复：每种处理用于多个单位，以便估计$\sigma^2$。随机化：随机地把处理分配给单位，使没有隐藏原因跟随某种处理，独立误差模型是合理的描述。局部控制（区组）：把相似的单位分到一组，使它们之间的差异进入误差。随机区组设计同时采用这三个原则。

## 两个变异来源

在一块田里，变异可能沿两个方向发生：从北到南，从东到西。拉丁方同时控制这两个方向。有$k$种处理时，把田分成$k$行$k$列，每种处理在每行和每列中各出现一次。兰兰的四种肥料的一个拉丁方是

| | 第1列 | 第2列 | 第3列 | 第4列 |
|---|---|---|---|---|
| 第1行 | A | B | C | D |
| 第2行 | B | C | D | A |
| 第3行 | C | D | A | B |
| 第4行 | D | A | B | C |

随机化从所有4阶拉丁方中随机选一个，再把字母随机分配给肥料。模型在处理效应之外加上行效应和列效应，没有交互作用。表中列出处理、行、列和误差，自由度分别为$k - 1$、$k - 1$、$k - 1$和$(k - 1)(k - 2)$。当$k = 4$时，总自由度的15分解为$3 + 3 + 3 + 6$。每个平方和都由它自己的均值计算，如@alg:anova-two-way所示，因为设计对每对因素都是平衡的。

::: check chk:anova-blocks
1. 一个设计有$k = 3$种处理，在$b = 6$个区组中。告诉处理、区组和误差的自由度。
2. 对睡眠数据，用$b = 10$、$\overline{d} = 1.58$和$s_d^2 = 1.513$计算$\frac{b\overline{d}^2}{s_d^2}$。
3. 在什么情况下，区组设计在相同规模下会输给单因素设计？
:::
