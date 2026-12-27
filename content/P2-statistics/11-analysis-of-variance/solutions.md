---
title: 答案与解法
---

## 自我检测

::: answer chk:anova-one-way
1. $N = 20$，且该模型有四个参数$\mu_1$、$\mu_2$、$\mu_3$和$\sigma^2$。
2. $\hat\mu = \frac{40 + 72 + 150}{20} = 13.1$ 和 $\hat\alpha = (-3.1, -1.1, 1.9)$。验证：$4(-3.1) + 6(-1.1) + 10(1.9) = 0$。
3. 没有它，$\mu + c$和$\alpha_i - c$对每一个$c$都给出相同的组均值，因此参数无法由数据的规律确定。
:::

::: answer chk:anova-sums-of-squares
1. 总体均值是7，$\operatorname{SSB} = 4(4 + 0 + 4) = 32$和$\operatorname{SSW} = 3(2 + 3 + 1) = 18$。然后$F = \frac{32/2}{18/9} = 8$。
2. 组间为3，组内为26，总计29。
3. 在备择假设下，$\operatorname{MSB}$往往大于$\sigma^2$，因此较大的$F$是反对$H_0$的证据。较小的$F$与$H_0$相符。
:::

::: answer chk:anova-expected
1. $\mathbb{E}[\operatorname{MSW}] = 9$ 和 $\mathbb{E}[\operatorname{MSB}] = 9 + \frac{6 \cdot 8}{2} = 33$。
2. $f = \frac{\sqrt{8/3}}{3} = 0.54$.
3. 关于均方期望的定理只需误差互不相关、均值为0且方差为$\sigma^2$。而$F$的零假设分布律需要误差服从正态分布。
:::

::: answer chk:anova-contrasts
1. 是的，因为$1 + 1 - 2 = 0$。是的，因为$1 \cdot 1 + 1 \cdot (-1) + (-2) \cdot 0 = 0$。
2. $s\sqrt{\frac14 + \frac14} = \sqrt{2 \cdot \frac12} = 1$.
3. 在六对比较中，谢费的$3.117$大于Bonferroni的$3.008$。
:::

::: answer chk:anova-two-way
1. $A$：2，$B$：3，$AB$：6，误差：$12(2 - 1) = 12$，总计：23。
2. 总体均值是6.5，行均值是6和7，列均值是5.5和7.5。所以 $\gamma_{11} = 5 - 6 - 5.5 + 6.5 = 0$：无交互作用。
3. 随着$n = 1$，误差具有$ab(n - 1) = 0$个自由度，因此除了交互作用本身外，没有任何东西估计$\sigma^2$。
:::

::: answer chk:anova-blocks
1. 处理 2，区组 5，误差 10。
2. $\frac{10 \cdot 1.58^2}{1.513} = 16.50$.
3. 当各区组没有差异时。此时该设计损失$b - 1$个误差自由度，却不会有任何收益。
:::

::: answer chk:anova-assumptions
1. 过于宽松：小组的方差较大，因此$\operatorname{MSW}$过小。
2. 在$H_0$下，各单位可交换，因此在给定数据时，每种重新标记都等可能。该检验利用的是这一分布律，而不是误差模型。
3. 各试验单位之间存在相关性，例如同一组的试验小区共享同一原因。
:::

::: answer chk:anova-regression
1. $p_0 = 1$，$p_1 = 5$，$F$的自由度为$4$和$25$。
2. $\mu_2 - \mu_1$，即与基线组1的差异。
3. $F = \frac{10/2}{40/20} = 2.5$.
:::

## 练习题

::: solution exr:anova-table-from-summaries
总均值为$\frac{496 + 700 + 792}{30} = 66.27$。由此得2个自由度上的$\operatorname{SSB} = 8(4.27)^2 + 10(3.73)^2 + 12(0.27)^2 = 285.9$和27个自由度上的$\operatorname{SSW} = 7 \cdot 50 + 9 \cdot 40 + 11 \cdot 45 = 1205$。均方为$142.9$和$44.63$，因此$F = 3.20$。总计为29个自由度上的$1490.9$。
:::

::: solution exr:anova-f-point
$F_{3,16,0.05} = 3.239$和$F_{2,27,0.01} = 5.488$。由于$F_{2,27,0.05} = 3.354 > 3.20$，该检验在0.05水平上不拒绝（$p = 0.056$）。
:::

::: solution exr:anova-two-way-df
$A$：3，$B$：2，$AB$：6，误差：$12 \cdot 2 = 24$，总计：35。确为$3 + 2 + 6 + 24 = 35 = 36 - 1$。
:::

::: solution exr:anova-decomposition-hand
总均值是4.4，各组均值分别是2和6。$\operatorname{SST} = 3.4^2 + 1.4^2 + 0.4^2 + 1.6^2 + 3.6^2 = 29.2$、$\operatorname{SSB} = 2 \cdot 2.4^2 + 3 \cdot 1.6^2 = 19.2$和$\operatorname{SSW} = 2 + 8 = 10$。确为$19.2 + 10 = 29.2$。
:::

::: solution exr:anova-f-equals-t2
$s_p^2 = \frac{10}{3}$，且差值的标准误为$\sqrt{\frac{10}{3}(\frac12 + \frac13)} = \frac53$。所以$t = \frac{4}{5/3} = 2.4$。另外$F = \frac{19.2/1}{10/3} = 5.76 = 2.4^2$。
:::

::: solution exr:anova-ems
$\mathbb{E}[\operatorname{MSW}] = 9$ 和 $\mathbb{E}[\operatorname{MSB}] = 9 + \frac{6 \cdot 8}{3} = 25$。比值是 2.78。
:::

::: solution exr:anova-contrast-interval
$\hat\psi = 26 - \frac{68}{3} = 3.33$和$\sum_i \frac{c_i^2}{n_i} = \frac{3 \cdot \frac19 + 1}{5} = \frac{4}{15}$，因此标准误是$\sqrt{3 \cdot \frac{4}{15}} = 0.894$。$t$区间是$3.33 \pm 2.120 \cdot 0.894 = (1.44, 5.23)$。Scheffé的区间是$3.33 \pm 3.117 \cdot 0.894 = (0.54, 6.12)$。
:::

::: solution exr:anova-paired-block
各差值为$3, 4, 1, 4, 1$，有$\overline{d} = 2.6$和$s_d^2 = 2.3$。因此$t = \frac{2.6}{\sqrt{2.3/5}} = 3.83$和$t^2 = 14.70$。区组表有$\operatorname{SS}_{\text{tr}} = 16.9$、$\operatorname{SS}_{\text{bl}} = 17.0$和4个自由度上的$\operatorname{SSE} = 4.6$，以及$\operatorname{SST} = 38.5$。于是$F = \frac{16.9}{4.6/4} = 14.70$。
:::

::: solution exr:anova-unbalanced
总体均值是 4，行均值和列均值分别是 2.5 和 5.5，单元格均值是 2、4、4、6。$\operatorname{SST} = 6 \cdot 4 = 24$。$\operatorname{SSA} = \operatorname{SSB} = 8 \cdot 1.5^2 = 18$。交互作用为 1、0、0、$-1$，因此$\operatorname{SSAB} = 3 + 3 = 6$，且$\operatorname{SSE} = 0$。各部分之和为$42 \ne 24$。第一行主要包含第一列的单位，因此行部分与列部分不正交。
:::

::: solution exr:anova-f-null-direct
在$H_0$下，所有组均值都满足$\mu_i = \mu$。各组均值相互独立，因此 $W_i = \frac{\sqrt{n_i}(\overline{Y}_{i\cdot} - \mu)}{\sigma}$ 也是相互独立的 $\mathcal{N}(0, 1)$。设 $\mathbf{u} = (\sqrt{n_i/N})_i$ 为单位向量。由于$\overline{Y} - \mu = \frac1N\sum_j n_j(\overline{Y}_{j\cdot} - \mu)$，可得$\frac{\sqrt{n_i}(\overline{Y} - \mu)}{\sigma} = u_i(\mathbf{u}^{\mathsf T}\mathbf{W})$。因此$\frac{\operatorname{SSB}}{\sigma^2} = \lVert\mathbf{W} - (\mathbf{u}^{\mathsf T}\mathbf{W})\mathbf{u}\rVert^2$，即$\mathbf{W}$ 到$\mathbf{u}$ 所在直线的平方距离，由@thm:sdist-projection-chi-squared可知它服从$\chi^2(k - 1)$。在第$i$组中，@thm:sdist-normal-sample 使得$\frac{(n_i - 1)S_i^2}{\sigma^2}$ 成为一个$\chi^2(n_i - 1)$，并且与$\overline{Y}_{i\cdot}$相互独立。各组相互独立，因此$\frac{\operatorname{SSW}}{\sigma^2}$ 服从$\chi^2(N - k)$，并且与所有组均值独立，因而也与$\operatorname{SSB}$独立。该比值为$F(k - 1, N - k)$。
:::

::: solution exr:anova-scheffe-f
把证明中柯西-施瓦茨不等式那一步里的$\overline{Y}_{i\cdot} - \mu_i$换成$D_i = \overline{Y}_{i\cdot}$，得到接下来这一步。
$$ \max_c \frac{\hat\psi_c^2}{s^2\sum_i c_i^2/n_i} = \frac{\operatorname{SSB}}{\operatorname{MSW}} = (k - 1)F . $$
$c$的舍费区间恰好不包含 0 当且仅当$\hat\psi_c^2 > S^2 s^2\sum_i c_i^2/n_i$。因此，存在一个区间不包含 0，当且仅当$(k - 1)F > (k - 1)F_{k-1,N-k,\alpha}$，这正是$F$检验拒绝原假设的情形。使区间不包含 0 的对比就是取最大值时的$c_i = n_i(\overline{Y}_{i\cdot} - \overline{Y})$。
:::

::: solution exr:anova-two-way-proof
每个$r$、$c$、$g$在单元格内为常数，而$e$在每个单元格内和为 0，因此$e$与其他三个正交。接下来，由于$g$的行和与列和都为 0，所以$r \cdot c = n(\sum_i r_i)(\sum_j c_j) = 0$、$r \cdot g = n\sum_i r_i\sum_j g_{ij} = 0$和$c \cdot g = n\sum_j c_j\sum_i g_{ij} = 0$。行空间由行和为 0、在各行上保持不变的向量组成：维度为$a - 1$。列空间的维度为$b - 1$。交互空间由行和与列和都为 0 的$a \times b$数组组成：维度为$(a - 1)(b - 1)$。内部空间由每个单元格内和为 0 的向量组成：维度为$ab(n - 1)$。这四个空间两两正交，并且都与$\mathbf{1}$正交，它们的维数之和为$abn - 1$。因此它们张成$\mathbf{1}^{\perp}$，而$\mathbf{Y} - \overline{Y}\mathbf{1}$的每一部分都是它在相应空间上的投影。
:::

::: solution exr:anova-contrast-f
在@prop:anova-orthogonal-contrasts的证明中，$\operatorname{SS}_l$是$\mathbf{Y}$在$\mathbf{v}_l$所在直线上的投影的平方长度，这些直线彼此正交，并且都位于$L \subset V_T$中。在$H_0$下，均值向量是$\mathbf{1}$的倍数，与这些直线垂直，也与$V_T^{\perp}$垂直。取$\mathbf{Z} = \frac{\mathbf{Y} - \boldsymbol\mu}{\sigma}$后，@thm:sdist-projection-chi-squared使$\frac{\operatorname{SS}_l}{\sigma^2}$成为独立的$\chi^2(1)$，并且与$\frac{\operatorname{SSW}}{\sigma^2} \sim \chi^2(N - k)$独立。因此$\frac{\operatorname{SS}_l}{\operatorname{MSW}} \sim F(1, N - k)$。当$k = 3$时：$(1, -1, 0)$和$(1, 1, -2)$。
:::

::: solution exr:anova-fisher-z
映射 $F \mapsto \frac12\ln F$ 是递增的，因此$\mathbb{P}(z > \frac12\ln F_{m,n,\alpha}) = \mathbb{P}(F > F_{m,n,\alpha}) = \alpha$。对于 Lan，$z = \frac12\ln 9.44 = 1.12$，该点为$\frac12\ln 3.239 = 0.59$。$z$ 的分布比$F$ 更接近正态分布，并且它表中的点随自由度变化得很慢，因此一张简短的表格配合插值就可用于许多情形 [@fisher1925]。
:::

::: solution exr:anova-scheffe-tukey
对于$k = 2$，$\max - \min = |Z_1 - Z_2| = \sqrt2|Z|$，其中$Z \sim \mathcal{N}(0, 1)$，因此$\frac{q_{2,\nu,\alpha}}{\sqrt2} = t_{\nu,\alpha/2}$。另外$\sqrt{F_{1,\nu,\alpha}} = t_{\nu,\alpha/2}$，因为$F(1, \nu)$是$T^2$的分布。对于$k = 4$：$\frac{4.046}{\sqrt2} = 2.861$与$\sqrt{3 \cdot 3.239} = 3.117$相比较，所以 Tukey 区间缩短了 8% [@scheffe1953]。
:::

::: solution exr:anova-tukey-gaps
有序均值为：A 21，C 22，B 25，D 26，相邻间隔为 1、3、1。没有一个间隔超过 3.13。A 与 B、A 与 D、C 与 D 的差都大于 3.13。所以 A 与 C 没有差异，C 与 B 没有差异，B 与 D 也没有差异：这些集合相互重叠，间隔并没有把均值分成彼此分离的组 [@tukey1949]。
:::

::: hint exr:anova-compute
选择效应，使$\sqrt{\frac1k\sum_i \alpha_i^2} = 0.25\sigma$成立，例如$\sigma = 1$和$0.25\frac{(-1.5, -0.5, 0.5, 1.5)}{\sqrt{1.25}}$。预期功效约为 0.21、0.42、0.61 和 0.84，因此$n = 50$是第一个。前两个效应落在@fig:anova-power中$f = 0.2$和$f = 0.3$两点之间的范围内。
:::
