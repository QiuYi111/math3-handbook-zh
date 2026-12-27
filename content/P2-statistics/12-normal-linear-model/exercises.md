---
title: 练习
---

::: exercise exr:nlm-blue-mean {level=1}
三件仪器测量同一长度 $\mu$。读数分别为 $10.2$、$9.8$ 和 $10.6$，误差方差分别为 $\sigma^2$、$\sigma^2$ 和 $4\sigma^2$，且误差相互独立。

1. 以@sec:nlm-gls的形式写出模型，包含$X = \mathbf{1}$和一个对角矩阵$V$。
2. 求$\mu$的最佳线性无偏估计量的权重及其取值。
3. 将其方差与三个读数简单平均值的方差进行比较。
:::

::: exercise exr:nlm-one-coefficient {level=1}
带有$n = 24$个观测值和$p = 4$个系数的回归得到$\hat\beta_3 = 1.5$，标准误为$0.6$，且$\operatorname{RSS} = 40$。

1. 求$H_0 : \beta_3 = 0$的$F$统计量及其自由度。
2. 与$F_{1, 20, 0.05} = 4.351$比较。在$0.05$水平上是否拒绝$H_0$？
3. 求模型中去掉第三列后的$\operatorname{RSS}_0$。
:::

::: exercise exr:nlm-cochran-df {level=1}
一个单向布局有五个组，观测数分别为 4、4、6、6 和 10。

1. 给出$n$以及三枚@ex:nlm-one-way-cochran棋子的等级。
2. $F$检验组间均值相等的自由度。
3. 证明第一次切割后的两部分秩之和为$n - 1$，并说明理由。
:::

::: exercise exr:nlm-mle-bias {level=2}
在正态线性模型中，设$m = n - p$，考虑$\sigma^2$的估计量$\frac{\operatorname{RSS}}{c}$，其中$c > 0$。

1. 使用$\frac{\operatorname{RSS}}{\sigma^2} \sim \chi^2(m)$证明均方误差为$\sigma^4\big(\frac{2m}{c^2} + (\frac{m}{c} - 1)^2\big)$。
2. 证明$c = m + 2$能得到最小的均方误差。
3. 对于$n = 10$和$p = 3$，比较$c = 7$、$c = 9$和$c = 10$。哪一个是最大似然估计量？
:::

::: exercise exr:nlm-projection-form {level=2}
设$\mathbf{Z}$在$\mathbb{R}^3$中服从标准正态分布；$J$为$3 \times 3$的全 1 矩阵；$A = I - \frac13J$，$B = \frac13J$。

1. 证明$A$和$B$是对称的，且分别满足$A^2 = A$和$B^2 = B$，并求它们的秩。
2. 求出$\mathbf{Z}^{\mathsf T}A\mathbf{Z}$和$\mathbf{Z}^{\mathsf T}B\mathbf{Z}$的规律，并证明它们是相互独立的。
3. 用$\bar Z$和$Z_i - \bar Z$表示这两种形式。
:::

::: exercise exr:nlm-noncentral-direct {level=2}
设$\mathbf{Y} \sim \mathcal{N}_r(\boldsymbol{\mu}, I_r)$，不引入@prop:nlm-noncentral-mean的生成函数。

1. 证明 $E\,Y_i^2 = 1 + \mu_i^2$，并推导出 $E\lVert\mathbf{Y}\rVert^2 = r + \lVert\boldsymbol{\mu}\rVert^2$。
2. 用$Z_i$（标准正态）表示$Y_i^2 = \mu_i^2 + 2\mu_iZ_i + Z_i^2$，并证明$\operatorname{Var}Y_i^2 = 2 + 4\mu_i^2$。
3. 推导$\chi^2(r, \lambda)$的方差。
:::

::: exercise exr:nlm-two-rss {level=2}
一个模型有$n = 40$和$p = 6$，其$\operatorname{RSS} = 120$。去掉三列后，$\operatorname{RSS}_0 = 150$。

1. 求 $F$ 及其自由度。
2. 简化模型在$0.05$水平上是否被拒绝，其中$F_{3, 34, 0.05} = 2.883$？
3. 当两个模型都含截距项时，用两个模型的$R^2$和$R_0^2$表示$F$。
:::

::: exercise exr:nlm-wh-anscombe {level=2}
安斯康姆的第一组数据为$n = 11$、$\bar x = 9$、$S_{xx} = 110$，直线为$\hat y = 3.0001 + 0.5001x$和$s = 1.2366$（@ex:ols-anscombe-bands）。使用$F_{2, 9, 0.05} = 4.2565$和$t_{9, 0.025} = 2.2622$。

1. 求 Working-Hotelling 带的倍数因子。
2. 求带状区间及点态区间的半宽在$x = 9$和$x = 14$处的值。
3. 为什么$x = 4$和$x = 14$处的半宽相等？
:::

::: exercise exr:nlm-m-positive {level=2}
设$G$为$p \times p$正定矩阵，$C$为$q \times p$矩阵，秩为$q$。证明$M = CGC^{\mathsf T}$正定。证明中在哪里用到了$C$的秩？
:::

::: exercise exr:nlm-ellipsoid-order {level=3}
设$\Sigma_1$和$\Sigma_2$为$p \times p$正定矩阵，且$\Sigma_2 - \Sigma_1$半正定。对某个$k > 0$，设$E_i = \{\mathbf{u} : \mathbf{u}^{\mathsf T}\Sigma_i^{-1}\mathbf{u} \le k\}$。

1. 利用@prop:nlm-scheffe-shadows的证明，说明：对每个$\mathbf{a}$，$\mathbf{u} \in E_i$当且仅当$|\mathbf{a}^{\mathsf T}\mathbf{u}| \le \sqrt{k\,\mathbf{a}^{\mathsf T}\Sigma_i\mathbf{a}}$。
2. 推导出 $E_1 \subseteq E_2$。
3. 将此方法用于@ex:nlm-endpoint中的估计量，并解释@fig:nlm-gauss-markov中的两个接触点。
:::

::: exercise exr:nlm-restricted {level=3}
设$\tilde{\boldsymbol{\beta}} = \hat{\boldsymbol{\beta}} - GC^{\mathsf T}M^{-1}C\hat{\boldsymbol{\beta}}$为@thm:nlm-f-test的证明中的约束估计量。

1. 用拉格朗日乘数法，对约束$C\mathbf{b} = \mathbf{0}$重新推导$\tilde{\boldsymbol{\beta}}$。
2. 证明 $\operatorname{Cov}\tilde{\boldsymbol{\beta}} = \sigma^2(G - GC^{\mathsf T}M^{-1}CG)$。
3. 证明：在$H_0$下，$\tilde{\boldsymbol{\beta}}$无偏，且在半正定矩阵的意义下，其协方差不超过$\hat{\boldsymbol{\beta}}$的协方差。为何这与@thm:nlm-gauss-markov不矛盾？
:::

::: exercise exr:nlm-three-tests {level=3}
在@thm:nlm-f-test的设定下，设$\rho = \frac{\operatorname{RSS}_0}{\operatorname{RSS}}$。三个大样本统计量是 Wald 统计量$W = n(\rho - 1)$、似然比统计量$\mathrm{LR} = n\ln\rho$和得分统计量$\mathrm{LM} = n(1 - \frac1\rho)$。

1. 证明 $W \ge \mathrm{LR} \ge \mathrm{LM}$。
2. 证明它们都是$F$的增函数。
3. 说明为什么三个检验各自使用精确临界值时给出相同结论，而各自使用$\chi^2_{q, \alpha}$时给出不同结论。
:::

::: exercise exr:nlm-independence-converse {level=3}
设$\mathbf{Z}$在$\mathbb{R}^n$中服从标准正态分布，$A$和$B$为投影矩阵，且$\mathbf{Z}^{\mathsf T}A\mathbf{Z}$与$\mathbf{Z}^{\mathsf T}B\mathbf{Z}$独立。

1. 证明对每一个对称的$S$，都有$\operatorname{Var}\mathbf{Z}^{\mathsf T}S\mathbf{Z} = 2\operatorname{tr}S^2$。
2. 将此方法应用于$S = A + B$，并推导出$\operatorname{tr}(AB) = 0$。
3. 证明$\operatorname{tr}(AB) = \operatorname{tr}\big((BA)^{\mathsf T}BA\big)$，并得出$AB = 0$。
:::

::: exercise exr:nlm-cochran-1934 {level=4 source=cochran1934}
阅读 Cochran 1934 年论文的第一部分 [@cochran1934]。用@thm:nlm-cochran的记号表述他关于二次型的定理。他假设了哪些条件？他的证明与本章用直和的证明有何不同？然后找出他关于协方差分析的应用，并说明它使用了$\mathbb{R}^n$的哪种分解。
:::

::: exercise exr:nlm-aitken-1936 {level=4 source=aitken1936}
阅读 Aitken 1936 年的论文 [@aitken1936]。找出他为相关观测提出的估计量，并写成@eq:nlm-gls的形式。然后按他的证明说明该估计量方差最小，并与@thm:nlm-aitken的白化证明比较。
:::

::: exercise exr:nlm-plackett-1950 {level=4 source=plackett1950}
Plackett 1950 年的论文给出了关于最小二乘的定理 [@plackett1950]，其中包括新增一个观测值时更新估计的方法。设$A = X^{\mathsf T}X$，并添加一行$\mathbf{x}$，响应为$y$。

1. 证明 $(A + \mathbf{x}\mathbf{x}^{\mathsf T})^{-1} = A^{-1} - \frac{A^{-1}\mathbf{x}\mathbf{x}^{\mathsf T}A^{-1}}{1 + \mathbf{x}^{\mathsf T}A^{-1}\mathbf{x}}$。
2. 证明新估计量为$\hat{\boldsymbol{\beta}} + \mathbf{k}(y - \mathbf{x}^{\mathsf T}\hat{\boldsymbol{\beta}})$，其中$\mathbf{k} = \frac{A^{-1}\mathbf{x}}{1 + \mathbf{x}^{\mathsf T}A^{-1}\mathbf{x}}$。
3. 把你的公式与论文中的公式比较。
:::

::: exercise exr:nlm-compute {level=2 compute=true}
使用包 `examples/P2/linmodel` 和 `examples/P2/dist`。

1. 用`OneWay`构建三组数据，每组 5 个观测。用$\sigma = 1$和`SimulateF`模拟 4000 个$F$值，各组均值相等，计算它们到$F(2, 12)$的距离`KS`，并与$\frac{1.36}{\sqrt{4000}}$比较。
2. 用组均值$0$、$1.5$和$3$以及$\sigma = 2$重新模拟，找出大于$F_{2, 12, 0.05}$的数值所占比例，并与`FPower(0.05, 2, 12, 5.625)`比较。
3. 求使这些均值达到功效$0.9$的最小公共组大小。
:::

## 谈谈它

- 最小二乘估计量是最佳线性无偏估计量。为什么许多统计学家在某些数据下仍更愿意使用有偏或非线性的估计量？
- 一项研究报告了显著的总体$F$检验结果，随后选择组均值中最大的差异作为标题。作者应使用哪些@sec:nlm-ellipsoids区间，以及原因是什么？
- 经济学家即使只有15个观测值，也总是报告三明治标准误。你会如何回应他们？
