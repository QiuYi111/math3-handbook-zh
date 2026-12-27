---
title: 方差分析作为回归
---

单因素模型就是第10章的线性模型。这种观点把$F$检验解释为两个模型的比较，也能处理前面各节公式处理不了的设计。

## 指示列

将$N$个响应值按$\mathbf{Y}$排列后堆叠起来。对每一组$i$，令$\mathbf{x}_i$为指示列：组$i$的单位处取1，其他位置取0。模型$\mathbb{E}\mathbf{Y} = \sum_i \mu_i\mathbf{x}_i$的设计矩阵为$X = [\mathbf{x}_1 \cdots \mathbf{x}_k]$，秩为$k$。各列相互正交，满足$\mathbf{x}_i^{\mathsf T}\mathbf{x}_i = n_i$，所以$X^{\mathsf T}X$是对角阵，$\mu_i$的最小二乘估计为$\overline{Y}_{i\cdot}$。拟合值是各组的均值，残差平方和为$\operatorname{SSW}$，$s^2 = \frac{\operatorname{SSW}}{N - k}$是@prop:ols-rss-expectation的估计量。

软件常使用截距和$k - 1$指标，以一组作为基准组。列空间相同，因此拟合结果相同，但每个系数则表示相对于基准组的差异。

::: example ex:anova-lan-coding (兰兰的数据带基线)
以A为基准组：各列是$\mathbf{1}$以及B、C、D的指示列。最小二乘系数为$21$、$4$、$1$和$5$，分别是A的均值以及B、C、D与A的差值。每个系数的标准误都是$\sqrt{3 \cdot \frac25} = 1.10$，$t$统计量分别为3.65、0.91和4.56，自由度为16。这是六组@ex:anova-lan-pairs中的三组，未做多重比较校正。
:::

## 嵌套模型

::: proposition prop:anova-nested-models (嵌套模型的F检验)
设$\mathbf{Y} \sim \mathcal{N}(\boldsymbol\mu, \sigma^2 I_N)$，设$V_0 \subset V_1$是$\mathbb{R}^N$的子空间，维数为$p_0 < p_1 < N$。设$\operatorname{RSS}_0$和$\operatorname{RSS}_1$分别为在$V_0$和$V_1$中最小二乘拟合的残差平方和。若$\boldsymbol\mu \in V_0$，则
$$ F = \frac{(\operatorname{RSS}_0 - \operatorname{RSS}_1)/(p_1 - p_0)}{\operatorname{RSS}_1/(N - p_1)} \sim F(p_1 - p_0, N - p_1) . $$
:::

::: proof
设$P_0$和$P_1$分别为投影到$V_0$和$V_1$的正交投影，即两个拟合的帽子矩阵。由于$V_0 \subset V_1$，$P_1 - P_0$是投影到$L = V_1 \cap V_0^{\perp}$的正交投影，其维数为$p_1 - p_0$。由勾股定理，
$$ \operatorname{RSS}_0 = \lVert(I - P_0)\mathbf{Y}\rVert^2 = \lVert(P_1 - P_0)\mathbf{Y}\rVert^2 + \lVert(I - P_1)\mathbf{Y}\rVert^2 = \lVert(P_1 - P_0)\mathbf{Y}\rVert^2 + \operatorname{RSS}_1 . $$
令$\mathbf{Z} = \frac{\mathbf{Y} - \boldsymbol\mu}{\sigma}$。由于$\boldsymbol\mu \in V_0 \subset V_1$，两个投影都把$\boldsymbol\mu$映射为0，所以$\operatorname{RSS}_0 - \operatorname{RSS}_1 = \sigma^2\lVert(P_1 - P_0)\mathbf{Z}\rVert^2$，且$\operatorname{RSS}_1 = \sigma^2\lVert(I - P_1)\mathbf{Z}\rVert^2$。空间$L$与$V_1^{\perp}$正交。由@thm:sdist-projection-chi-squared，这两个平方长度分别服从$\chi^2(p_1 - p_0)$和$\chi^2(N - p_1)$分布，且相互独立；因此$F$服从@def:sdist-f的分布。
:::

::: lean prop:anova-nested-models
:::

对单向模型，$V_1$是这组指示列的生成空间，$V_0$是$\mathbf{1}$张成的直线，也就是$H_0$对应的模型。于是$\operatorname{RSS}_1 = \operatorname{SSW}$，$\operatorname{RSS}_0 = \operatorname{SST}$，统计量是@thm:anova-f-null的$F$。比值$\frac{\operatorname{SSB}}{\operatorname{SST}}$就是$R^2$的@prop:ols-r2-decomposition：对兰兰的数据，$\frac{85}{133} = 0.64$。

::: example ex:anova-minh-nested (交互作用作为模型比较)
对于明的$2 \times 3$设计，单元均值模型有六个指示列，$\operatorname{RSS}_1 = 12$，具有$12 - 6 = 6$个自由度。加法模型$\mu + \alpha_i + \beta_j$的设计矩阵秩为$1 + 1 + 2 = 4$，且$\operatorname{RSS}_0 = 26$。然后
$$ F = \frac{(26 - 12)/2}{12/6} = 3.5 , $$
交互作用的$F$统计量@ex:anova-minh。Go 测试把两个残差平方和都与回归拟合作比较。
:::

这种比较不需要平衡设计。单元大小不等时，检验一个因子，就是比较含该因子的模型和不含该因子的模型。正如@pit:anova-unbalanced所提醒的，答案可能取决于两个模型中共同含有的其他项。

## 通向第12章的桥梁

本章的每个检验都比较两个有正态误差的嵌套线性模型。第12章对任意线性假设$C\boldsymbol\beta = 0$给出了这一结论。它给出当假设不成立时$F$的分布，即非中心$F$分布，并证明了科克伦定理：一个平方和可以拆成相互独立的部分。于是，@fig:anova-power的功效曲线有现成的公式。

::: check chk:anova-regression
1. 单向设计有$k = 5$组、$N = 30$个单位。写出$p_0$、$p_1$和$F$的自由度。
2. 用截距和$k - 1$个指示列时，第2组系数的估计值是什么？
3. 两个嵌套模型给出$\operatorname{RSS}_0 = 50$和$\operatorname{RSS}_1 = 40$，相应的$p_1 - p_0 = 2$和$N - p_1 = 20$。求$F$。
:::
