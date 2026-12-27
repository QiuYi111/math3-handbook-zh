---
title: 答案与解法
---

## 自我检测

::: answer chk:nlm-model
1. $\hat{\sigma}^2 = \frac{24}{12} = 2$ 和 $s^2 = \frac{24}{8} = 3$。
2. 由@eq:nlm-split可知，对于每个固定的$\sigma^2$，当$\lVert\mathbf{y} - X\mathbf{b}\rVert^2$最小时似然值最大，且该点不涉及$\sigma^2$。
3. 残差 $\mathbf{y} - X\hat{\boldsymbol{\beta}}$ 与 $X$ 的列空间正交，且 $X(\hat{\boldsymbol{\beta}} - \mathbf{b})$ 位于其中。
:::

::: answer chk:nlm-linear-unbiased
1. 是的，权重$\frac14, \frac12, \frac14$相加等于1。方差是$\sigma^2(\frac1{16} + \frac14 + \frac1{16}) = 0.375\sigma^2$，相对于$\frac13\sigma^2$的均值。
2. $\sum_i c_i = \frac{-1 - 1 + 1 + 1}{6} = 0$ 和 $\sum_i c_ix_i = \frac{-1 - 2 + 4 + 5}{6} = 1$。
3. 是的：$(2, 1, 1) = (1, 1, 0) + (1, 0, 1)$位于行空间中。它是两个组均值的和。
:::

::: answer chk:nlm-gauss-markov
1. 用$\mathbf{a} = (1, 3)$，端点估计量得到$\sigma^2(1.325 - 2.25 + 1.125) = 0.2\sigma^2$，最小二乘法得到$\sigma^2(1.1 - 1.8 + 0.9) = 0.2\sigma^2$。两者均等于$\operatorname{Var}\bar Y$。
2. 无偏性：岭估计量的期望是$(X^{\mathsf T}X + \lambda I)^{-1}X^{\mathsf T}X\boldsymbol{\beta} \ne \boldsymbol{\beta}$。
3. 公式$\operatorname{Var}\mathbf{c}^{\mathsf T}\mathbf{Y} = \sigma^2\lVert\mathbf{c}\rVert^2$需要它。另一个协方差下，方差由另一个二次型度量，正交分解不再给出最小值。
:::

::: answer chk:nlm-gls
1. 权重与$1, \frac14, \frac14$成正比，因此它们是$\frac23, \frac16, \frac16$。
2. $\operatorname{Cov}V^{-1/2}\boldsymbol{\varepsilon} = V^{-1/2}(\sigma^2V)V^{-1/2} = \sigma^2 I_n$.
3. 加权斜率，以$0.247\sigma^2$对$0.3\sigma^2$。普通斜率的方差是$1.22$倍大。
:::

::: answer chk:nlm-quadratic-forms
1. 不对。矩阵$\begin{pmatrix} 1 & 0.5 \\ 0.5 & 1 \end{pmatrix}$的特征值是$1.5$和$0.5$，不是0和1。
2. 平均数是 $4 + 6 = 10$，方差是 $8 + 24 = 32$。
3. $\bar Z = \mathbf{b}^{\mathsf T}\mathbf{Z}$与$\mathbf{b} = \frac1n\mathbf{1}$，以及$\sum_i(Z_i - \bar Z)^2 = \mathbf{Z}^{\mathsf T}A\mathbf{Z}$与$A = I - \frac1n\mathbf{1}\mathbf{1}^{\mathsf T}$。由于$A\mathbf{b} = \mathbf{0}$，该命题成立。
:::

::: answer chk:nlm-cochran
1. $\chi^2(1)$、$\chi^2(4)$和$\chi^2(15)$相互独立。
2. 它们可以加到$I_5$，例如$\operatorname{diag}(1, 1, 0, 0, 0)$、$\operatorname{diag}(0, 0, 1, \frac12, 0)$和$\operatorname{diag}(0, 0, 0, \frac12, 1)$。它们不能都是投影算子，因为根据逆命题，它们的秩之和将变为5，而不是6。
3. $1$，$3$和$20$。
:::

::: answer chk:nlm-f-test
1. $F = \frac{12/2}{50/25} = 3$，自由度为2和25。
2. $\operatorname{RSS}_0$是满足$C\mathbf{b} = \mathbf{0}$的较小向量集合$\mathbf{b}$上的最小值。
3. $\lambda = \frac{1}{\sigma^2}\sum_i n_i(\mu_i - \bar\mu)^2$在均值固定时，关于群体规模是线性的。
:::

::: answer chk:nlm-ellipsoids
1. $\sqrt{3 \cdot 3.10} = 3.05$，约为 $1.46$ 倍 $t_{20, 0.025}$。
2. $X^{\mathsf T}X$具有较小的特征值$0.845$，因为载荷均为正，且列向量$\mathbf{1}$和$\mathbf{x}$方向相似。
3. 更宽。这个置信带用$\sqrt{2F_{2, n-2, \alpha}}$它比$t_{n-2, \alpha/2}$大，因此可以同时覆盖所有$x$。
:::

::: answer chk:nlm-robustness
1. 不需要正态性的结果：估计量$\hat{\boldsymbol{\beta}}$和$s^2$的无偏性、方差$\sigma^2(X^{\mathsf T}X)^{-1}$，以及高斯、马尔可夫和艾肯定理。精确的$t$分布、卡方分布和$F$分布，以及相应的精确显著水平和覆盖概率，需要正态性。
2. 不对。最大的帽子值不会趋于0，因此$F$的定律依赖于该点误差的定律。
3. $(1 - 0.6)\sigma^2 = 0.4\sigma^2$.
:::

## 练习题

::: solution exr:nlm-blue-mean
1. $\mathbf{Y} = \mathbf{1}\mu + \boldsymbol{\varepsilon}$与$\operatorname{Cov}\boldsymbol{\varepsilon} = \sigma^2\operatorname{diag}(1, 1, 4)$。
2. 权重与$1, 1, \frac14$成正比，因此它们是$\frac49, \frac49, \frac19$，估计值为$\frac{4 \cdot 10.2 + 4 \cdot 9.8 + 10.6}{9} = 10.067$。
3. 方差是 $\sigma^2(\frac{16}{81} + \frac{16}{81} + \frac{4}{81}) = \frac{4}{9}\sigma^2 = 0.444\sigma^2$。简单平均值有 $\frac{1 + 1 + 4}{9}\sigma^2 = 0.667\sigma^2$。
:::

::: solution exr:nlm-one-coefficient
1. $T = \frac{1.5}{0.6} = 2.5$，因此 $F = 6.25$，自由度为 1 和 20。
2. $6.25 > 4.351$，所以$H_0$被拒绝。$p$值是$0.021$。
3. $s^2 = \frac{40}{20} = 2$，而@thm:nlm-f-test的第一部分给出$\operatorname{RSS}_0 - \operatorname{RSS} = qFs^2 = 12.5$，所以$\operatorname{RSS}_0 = 52.5$。
:::

::: solution exr:nlm-cochran-df
1. $n = 30$，秩分别为 1、4 和 25。
2. 4 和 25。
3. $4 + 25 = 29 = n - 1$。这两部分划分了与$\mathbf{1}$正交的子空间，其维数为$n - 1$；两个平方和的总计是$\sum_{i,j}(Y_{ij} - \bar Y)^2$。
:::

::: solution exr:nlm-mle-bias
1. $E\frac{\operatorname{RSS}}{c} = \frac{m\sigma^2}{c}$和$\operatorname{Var}\frac{\operatorname{RSS}}{c} = \frac{2m\sigma^4}{c^2}$。均方误差是方差加上平方偏差（@thm:pest-bias-variance）。
2. 用$u = \frac1c$使$2mu^2 + (mu - 1)^2$最小化。导数$4mu + 2m(mu - 1)$在$u = \frac{1}{m + 2}$处为零。
3. $m = 7$ 的值是 $\frac27\sigma^4 = 0.286\sigma^4$ 对应 $c = 7$，$0.222\sigma^4$ 对应 $c = 9$，$0.230\sigma^4$ 对应 $c = 10$。最大似然估计量具有 $c = n = 10$，且优于无偏的 $s^2$。
:::

::: solution exr:nlm-projection-form
1. $J^2 = 3J$，所以$A^2 = I - \frac23J + \frac19J^2 = A$和$B^2 = \frac19J^2 = B$。秩等于迹，为2和1。
2. 由@thm:nlm-idempotent-chi-squared得$\chi^2(2)$和$\chi^2(1)$。$AB = \frac13J - \frac19J^2 = 0$，因此根据@prop:nlm-craig，它们相互独立。
3. $\mathbf{Z}^{\mathsf T}B\mathbf{Z} = \frac13(Z_1 + Z_2 + Z_3)^2 = 3\bar Z^2$ 和 $\mathbf{Z}^{\mathsf T}A\mathbf{Z} = \sum_i Z_i^2 - 3\bar Z^2 = \sum_i(Z_i - \bar Z)^2$。
:::

::: solution exr:nlm-noncentral-direct
1. $E\,Y_i^2 = \operatorname{Var}Y_i + (EY_i)^2 = 1 + \mu_i^2$。对$i$求和。
2. $\operatorname{Var}(2\mu_iZ_i + Z_i^2) = 4\mu_i^2 + 2 + 4\mu_i\operatorname{Cov}(Z_i, Z_i^2)$，和 $\operatorname{Cov}(Z_i, Z_i^2) = EZ_i^3 = 0$。
3. $Y_i^2$是相互独立的，所以方差是$\sum_i(2 + 4\mu_i^2) = 2r + 4\lambda$。
:::

::: solution exr:nlm-two-rss
1. $F = \frac{30/3}{120/34} = 2.833$，自由度为3和34。
2. 否：$2.833 < 2.883$。$p$值为$0.053$。
3. $\operatorname{RSS} = \operatorname{TSS}(1 - R^2)$ 和 $\operatorname{RSS}_0 = \operatorname{TSS}(1 - R_0^2)$，所以 $F = \frac{(R^2 - R_0^2)/q}{(1 - R^2)/(n - p)}$。
:::

::: solution exr:nlm-wh-anscombe
1. $\sqrt{2 \cdot 4.2565} = 2.918$.
2. 在$x = 9$、$q = \frac1{11}$处，带状区间的宽度为$2.918 \cdot 1.2366 \cdot 0.3015 = 1.088$，点态区间的宽度为$0.843$。在$x = 14$、$q = \frac1{11} + \frac{25}{110} = 0.318$处，它们分别为$2.035$和$1.578$。
3. $q(x)$依赖于$(x - \bar x)^2$，且这两个点都距离$\bar x = 9$有5个单位。
:::

::: solution exr:nlm-m-positive
$M$是对称的，且$\mathbf{u}^{\mathsf T}M\mathbf{u} = (C^{\mathsf T}\mathbf{u})^{\mathsf T}G(C^{\mathsf T}\mathbf{u}) \ge 0$仅在$C^{\mathsf T}\mathbf{u} = \mathbf{0}$时取等。$q$行的$C$是线性无关的，因为$C$的秩为$q$，所以$C^{\mathsf T}\mathbf{u} = \mathbf{0}$迫使$\mathbf{u} = \mathbf{0}$成立。若没有秩的条件，$M$仅是半正定的。
:::

::: solution exr:nlm-ellipsoid-order
1. 在内积$\mathbf{v}^{\mathsf T}\Sigma_i^{-1}\mathbf{w}$中，柯西-施瓦茨不等式给出$|\mathbf{a}^{\mathsf T}\mathbf{u}| \le \sqrt{\mathbf{a}^{\mathsf T}\Sigma_i\mathbf{a}}\sqrt{\mathbf{u}^{\mathsf T}\Sigma_i^{-1}\mathbf{u}}$，因此$\mathbf{u} \in E_i$蕴含该界。反之，取$\mathbf{a} = \Sigma_i^{-1}\mathbf{u}$和$Q = \mathbf{u}^{\mathsf T}\Sigma_i^{-1}\mathbf{u}$：该界表示为$Q \le \sqrt{kQ}$，所以$Q \le k$。
2. 如果 $\mathbf{u} \in E_1$，则 $|\mathbf{a}^{\mathsf T}\mathbf{u}| \le \sqrt{k\,\mathbf{a}^{\mathsf T}\Sigma_1\mathbf{a}} \le \sqrt{k\,\mathbf{a}^{\mathsf T}\Sigma_2\mathbf{a}}$对每一个 $\mathbf{a}$成立，因此 $\mathbf{u} \in E_2$。
3. 取$\Sigma_1 = \operatorname{Cov}\hat{\boldsymbol{\beta}}$和$\Sigma_2 = \operatorname{Cov}\tilde{\boldsymbol{\beta}}$。对于$\mathbf{a} = (1, 3)$，$\Sigma_2\mathbf{a} = \Sigma_1\mathbf{a}$，所以两个椭圆有相同的两条切线，法向量为$\mathbf{a}$，切点也相同，为$\pm\frac{\sqrt k\,\Sigma_1\mathbf{a}}{\sqrt{\mathbf{a}^{\mathsf T}\Sigma_1\mathbf{a}}}$。
:::

::: solution exr:nlm-restricted
1. 将$\lVert\mathbf{y} - X\mathbf{b}\rVert^2 + 2\boldsymbol{\mu}^{\mathsf T}C\mathbf{b}$的梯度设为零：$X^{\mathsf T}X\mathbf{b} = X^{\mathsf T}\mathbf{y} - C^{\mathsf T}\boldsymbol{\mu}$，因此得$\mathbf{b} = \hat{\boldsymbol{\beta}} - GC^{\mathsf T}\boldsymbol{\mu}$。约束条件给出$M\boldsymbol{\mu} = C\hat{\boldsymbol{\beta}}$。
2. $\tilde{\boldsymbol{\beta}} = K\hat{\boldsymbol{\beta}}$与$K = I - GC^{\mathsf T}M^{-1}C$相乘，得$\operatorname{Cov}\tilde{\boldsymbol{\beta}} = \sigma^2KGK^{\mathsf T}$。展开并用$CGC^{\mathsf T} = M$：两项交叉项与最后一项相消，剩下$\sigma^2(G - GC^{\mathsf T}M^{-1}CG)$。
3. 当$C\boldsymbol{\beta} = \mathbf{0}$时，$E\tilde{\boldsymbol{\beta}} = K\boldsymbol{\beta} = \boldsymbol{\beta} - GC^{\mathsf T}M^{-1}C\boldsymbol{\beta} = \boldsymbol{\beta}$，而协方差之差为$\sigma^2GC^{\mathsf T}M^{-1}CG$，是正定的。该定理比较的是对每个$\boldsymbol{\beta}$都无偏的估计量，而$\tilde{\boldsymbol{\beta}}$仅在$H_0$下才无偏。在约化模型中，它是最小二乘估计量。
:::

::: solution exr:nlm-three-tests
1. 对于$x > 0$，$x - 1 \ge \ln x \ge 1 - \frac1x$。将此方法应用于$x = \rho$，并乘以$n$。
2. $\rho = 1 + \frac{qF}{n - p}$在$F$上是递增的，每个统计量都在$\rho$上是递增的。
3. 每个检验在$F$超过一个常数时拒绝，精确水平将该常数确定为$F_{q, n-p, \alpha}$。在公共点$\chi^2_{q, \alpha}$处，第1部分的不等式使$W$最常拒绝，而$\mathrm{LM}$最少拒绝。
:::

::: solution exr:nlm-independence-converse
1. 由@eq:nlm-weighted-sum可知，方差为$2\sum_j\lambda_j^2 = 2\operatorname{tr}S^2$。
2. 独立性给出$\operatorname{Var}(Q_A + Q_B) = 2\operatorname{tr}A^2 + 2\operatorname{tr}B^2$。第一部分给出$2\operatorname{tr}(A + B)^2 = 2\operatorname{tr}A^2 + 2\operatorname{tr}B^2 + 4\operatorname{tr}(AB)$。所以$\operatorname{tr}(AB) = 0$。
3. $\operatorname{tr}((BA)^{\mathsf T}BA) = \operatorname{tr}(AB^2A) = \operatorname{tr}(ABA) = \operatorname{tr}(A^2B) = \operatorname{tr}(AB)$。左边是 $BA$ 各元素平方之和，所以 $BA = 0$ 且 $AB = (BA)^{\mathsf T} = 0$。
:::

::: hint exr:nlm-cochran-1934
找出使各二次型之和等于总平方和的秩条件，并与@thm:nlm-cochran中$\sum_i r_i = n$的条件作比较。对于协方差分析，找出他加上了哪些二次型，以及每个二次型有多少自由度。
:::

::: hint exr:nlm-aitken-1936
求残差在平方和中的权矩阵；它相当于$V^{-1}$。他的证明将任意无偏线性组合的方差与他的估计量的方差进行比较，如同@thm:nlm-gauss-markov的第一部分所示。
:::

::: hint exr:nlm-plackett-1950
第一部分，将右边乘以$A + \mathbf{x}\mathbf{x}^{\mathsf T}$并化简。第二部分，将新估计值写为$(A + \mathbf{x}\mathbf{x}^{\mathsf T})^{-1}(X^{\mathsf T}\mathbf{y} + \mathbf{x}y)$，并使用第一部分的结果；向量$\mathbf{k}$收集各项。
:::

::: solution exr:nlm-compute
1. 该界限为$\frac{1.36}{\sqrt{4000}} = 0.0215$，大约95%的种子距离应低于此值。测试`TestSimulatedFUnderNull`使用$\sigma = 2$和种子12进行相同检查。
2. 这里$\lambda = 5.625$，$F_{2, 12, 0.05} = 3.885$以上的比例与$0.449$的差应在$0.02$左右。
3. 每组$n$个，$\lambda = 1.125n$和自由度分别为2和$3n - 3$。功效为$0.891$（对应$n = 12$），为$0.917$（对应$n = 13$），因此每组需要13个。
:::
