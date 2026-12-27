---
title: 本章小结
---

- 单向模型把第$i$组中单位$j$的响应写成$\mu + \alpha_i + \varepsilon_{ij}$，误差服从方差相同的正态分布。做许多$t$检验来比较各组的两两均值，会使族错误率（@def:anova-one-way-model，@pit:anova-many-t-tests）增大。
- 总平方和根据正交性分解为组间部分和组内部分（@thm:anova-decomposition）。
- 在$H_0$下，由两个正交投影可知，比值$F = \frac{\operatorname{MSB}}{\operatorname{MSW}}$服从分布$F(k - 1, N - k)$。当只有两组时，$F = t^2$（@thm:anova-f-null，@prop:anova-f-two-groups）。
- $\mathbb{E}[\operatorname{MSB}] = \sigma^2 + \frac{1}{k - 1}\sum_i n_i\alpha_i^2$，这解释了检验的效力。一个未拒绝的检验并不能说明均值相等（@thm:anova-expected-mean-squares，@pit:anova-no-difference）。
- 一个对比具有$t$区间。正交对比把$\operatorname{SSB}$分成相互独立的部分。Bonferroni、Tukey 和 Scheffé 方法都给出同时区间，其中只有 Scheffé 方法允许从数据中选取对比（@prop:anova-contrast-interval，@prop:anova-orthogonal-contrasts，@prop:anova-tukey，@thm:anova-scheffe）。
- 一个平衡的双向布局可分解为主效应、交互作用和误差，每部分都有其自身的$F$检验（@thm:anova-two-way-decomposition）。不平衡的布局需要进行模型比较（@pit:anova-unbalanced）。
- 区组把相似单位之间的变异从误差中除去。配对$t$检验就是只有两个处理的区组分析（@def:anova-block-design，@prop:anova-paired-as-block）。
- 方差不等且各组大小不等时，$F$检验的显著性水平会偏离设定值。Kruskal-Wallis 检验和置换$F$检验对@sec:anova-assumptions的要求较少。
- 本章的每一个$F$检验都在比较两个嵌套的线性模型（@prop:anova-nested-models）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\overline{Y}_{i\cdot}$ | 第$i$组中响应的均值 | @sec:anova-one-way |
| $\alpha_i$ | 第$i$组的处理效应 | @sec:anova-one-way |
| $\operatorname{SST}$ | 关于总均值的总平方和 | @sec:anova-sums-of-squares |
| $\operatorname{SSB}$ | 组间平方和 | @sec:anova-sums-of-squares |
| $\operatorname{SSW}$ | 各组内平方和 | @sec:anova-sums-of-squares |
| $\operatorname{MSB}$ | 组间均方，$\operatorname{SSB}/(k - 1)$ | @sec:anova-sums-of-squares |
| $\operatorname{MSW}$ | 组内均方，$\operatorname{SSW}/(N - k)$ | @sec:anova-sums-of-squares |
| $\psi$ | 各组均值的对比，即$\sum_i c_i\mu_i$与$\sum_i c_i = 0$结合的线性组合 | @sec:anova-contrasts |
| $q_{k,\nu,\alpha}$ | 学生化极差分布的上$\alpha$分位点 | @sec:anova-contrasts |
| $\gamma_{ij}$ | 双向布局中单元格$(i, j)$的交互作用 | @sec:anova-two-way |
