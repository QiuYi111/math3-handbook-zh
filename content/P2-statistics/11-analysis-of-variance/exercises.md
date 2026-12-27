---
title: 练习
---

::: exercise exr:anova-table-from-summaries {level=1}
三个班级参加同一场考试。人数分别是8、10和12，平均分分别是62、70和66，样本方差分别是50、40和45。填写方差分析表，求$F$统计量。
:::

::: exercise exr:anova-f-point {level=1}
查表（@sec:p2-tables）求$F_{3,16,0.05}$和$F_{2,27,0.01}$。$F$检验是否在0.05的水平上拒绝@exr:anova-table-from-summaries？
:::

::: exercise exr:anova-two-way-df {level=1}
一个$4 \times 3$设计，每个单元有$n = 3$个单位。写出$A$、$B$、$AB$、误差和总和的自由度，并检查它们相加是否正确。
:::

::: exercise exr:anova-decomposition-hand {level=2}
两组数据分别是$1, 3$和$4, 6, 8$。按定义计算$\operatorname{SST}$、$\operatorname{SSB}$和$\operatorname{SSW}$，并验证@thm:anova-decomposition。
:::

::: exercise exr:anova-f-equals-t2 {level=2}
对@exr:anova-decomposition-hand的数据，计算合并两样本的$t$统计量和$F$统计量，并验证$F = t^2$。
:::

::: exercise exr:anova-ems {level=2}
四组数据，每组$n = 6$，处理效应为$\alpha = (-2, 0, 0, 2)$，$\sigma = 3$。求$\mathbb{E}[\operatorname{MSB}]$、$\mathbb{E}[\operatorname{MSW}]$及其比值。
:::

::: exercise exr:anova-contrast-interval {level=2}
对兰兰的数据，用@prop:anova-contrast-interval求对比$\mu_D - \frac13(\mu_A + \mu_B + \mu_C)$的95%置信区间，再用Scheffé方法求一次。
:::

::: exercise exr:anova-paired-block {level=2}
五名学生在上课前和上课后各做一次测验，前后得分分别是$(12, 15)$、$(10, 14)$、$(14, 15)$、$(9, 13)$和$(11, 12)$。计算配对$t$统计量，再填区组分析表，并验证@prop:anova-paired-as-block。
:::

::: exercise exr:anova-unbalanced {level=2}
一个$2 \times 2$设计在第1行的单元格数据为$(2, 2, 2)$、$(4)$，在第2行的单元格数据为$(4)$、$(6, 6, 6)$。证明$\operatorname{SSA} + \operatorname{SSB} + \operatorname{SSAB} + \operatorname{SSE}$，其公式为@sec:anova-two-way，并非$\operatorname{SST}$。
:::

::: exercise exr:anova-f-null-direct {level=3}
证明@thm:anova-f-null无需使用投影。显示向量$\big(\frac{\sqrt{n_i}(\overline{Y}_{i\cdot} - \mu)}{\sigma}\big)_i$在$H_0$下的投影为$\mathcal{N}(\mathbf{0}, I_k)$，$\frac{\operatorname{SSB}}{\sigma^2}$是它到一条直线的平方距离，并在每组中使用@thm:sdist-normal-sample求得$\operatorname{SSW}$。
:::

::: exercise exr:anova-scheffe-f {level=3}
由@thm:anova-scheffe的证明可知，在显著性水平$\alpha$下，$F$检验拒绝$H_0$当且仅当某个对比的Scheffé区间不包含0。这是哪一个对比？
:::

::: exercise exr:anova-two-way-proof {level=3}
完成@thm:anova-two-way-decomposition的证明。验证这四个部分之间的全部六个正交关系，并求出四个子空间的维数。
:::

::: exercise exr:anova-contrast-f {level=3}
设$c^{(1)}, \ldots, c^{(k-1)}$为成对正交的对比。在$H_0$条件下，$\frac{\operatorname{SS}_l}{\sigma^2}$相互独立$\chi^2(1)$，且$\frac{\operatorname{SS}_l}{\operatorname{MSW}} \sim F(1, N - k)$。给出适用于$k = 3$个大小相等组的此类对比集合。
:::

::: exercise exr:anova-fisher-z {level=4 source=fisher1925}
1925年费舍尔的表中，列出的是统计量$z = \frac12\ln F$，而不是$F$。证明$z$的上$\alpha$分位点等于$\frac12\ln F_{m,n,\alpha}$。用兰兰的数据计算$z$，并求$(3, 16)$和$\alpha = 0.05$时$z$的值。费舍尔为什么可能更愿意在印刷表中使用$z$？
:::

::: exercise exr:anova-scheffe-tukey {level=4 source=scheffe1953}
谢菲比较了他的方法和图基方法在两两差值上的结果。对于$k = 2$，说明两种方法给出的区间都等于两样本$t$区间。对于$k = 4$、$\nu = 16$和$\alpha = 0.05$，比较两均值之差的半宽$\frac{q}{\sqrt2}$和$\sqrt{3F}$，已知$q_{4,16,0.05} = 4.046$。
:::

::: exercise exr:anova-tukey-gaps {level=4 source=tukey1949}
1949年，图基按相邻均值之间的差距，把有序均值分成若干组。把兰兰的均值排序，求出相邻差距。有没有哪个差距大于@ex:anova-lan-pairs的图基半宽$3.13$？哪些均值对之差超过$3.13$？哪些肥料之间测不出差异？
:::

::: exercise exr:anova-compute {level=2 compute=true}
用`examples/P2/anova`中的`PowerSim`，在每种情形运行4000次，估计5%显著性水平$F$检验的功效：共$k = 4$组，效应量$f = 0.25$，每组$n = 10, 20, 30, 50$。从这些$n$值中找出功效至少为0.8的最小者，并与@fig:anova-power比较。
:::

## 讨论

- 一篇论文报告了二十组饮食配对之间的$t$次测试，发现其中一组具有$p = 0.03$。你会问作者什么？
- @ex:anova-minh中的交互作用检验有$p = 0.098$。是否可以舍去交互作用，改用加性模型检验主效应？
- 兰兰无法随机化：旧肥料必须放在靠近道路的地块上。方差分析还能说什么？
