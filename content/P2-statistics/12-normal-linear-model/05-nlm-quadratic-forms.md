---
title: 正态向量中的二次型
---

统计中的平方和是数据的二次型$\mathbf{Y}^{\mathsf T}A\mathbf{Y}$。残差平方和对应$A = I - H$，拟合模型的平方和对应$A = H$，$F$统计量的分子对应$A = H - P_0$。这里$P_0$是较小模型的帽子矩阵。第2章已经得出投影$P$（@thm:sdist-projection-chi-squared）的分布$\mathbf{Z}^{\mathsf T}P\mathbf{Z}$。本节说明：投影是唯一能产生卡方分布的矩阵；两个二次型何时独立；均值不为0时服从什么分布。

## 哪些二次型服从卡方分布

设$\mathbf{Z}$是$\mathbb{R}^n$中的标准正态向量，$A$是$n \times n$对称矩阵。由谱定理（@thm:spectral-real），有$A = U\Lambda U^{\mathsf T}$，其中$U$是正交矩阵，$\Lambda = \operatorname{diag}(\lambda_1, \dots, \lambda_n)$。向量$\mathbf{W} = U^{\mathsf T}\mathbf{Z}$服从标准正态分布（@prop:sdist-orthogonal-invariance），所以
$$ \mathbf{Z}^{\mathsf T}A\mathbf{Z} = \mathbf{W}^{\mathsf T}\Lambda\mathbf{W} = \sum_{j=1}^n \lambda_j W_j^2 . $$ {#eq:nlm-weighted-sum}
标准正态向量的每个二次型都是相互独立的$\chi^2(1)$变量的加权和，权重是$A$的特征值。其均值为$\sum_j \lambda_j = \operatorname{tr} A$，方差为$2\sum_j \lambda_j^2$。$W_j^2$的矩母函数为$(1 - 2t)^{-1/2}$，对$t < \frac12$（@prop:sdist-chi-squared-mgf）成立，所以当$t$接近0时，
$$ E\,e^{t\mathbf{Z}^{\mathsf T}A\mathbf{Z}} = \prod_{j=1}^n (1 - 2\lambda_j t)^{-1/2} . $$ {#eq:nlm-qf-mgf}

::: theorem thm:nlm-idempotent-chi-squared (服从卡方分布的二次型)
设$\mathbf{Z}$是$\mathbb{R}^n$中的标准正态向量，$A$是对称的$n \times n$矩阵。则$\mathbf{Z}^{\mathsf T}A\mathbf{Z} \sim \chi^2(r)$当且仅当$A^2 = A$且$\operatorname{rank} A = r$。
:::

::: proof
假设$A^2 = A$，且秩为$r$。每个特征值满足$\lambda^2 = \lambda$，所以它只能是0或1；等于1的特征值个数就是秩$r$。由@eq:nlm-weighted-sum，$\mathbf{Z}^{\mathsf T}A\mathbf{Z}$是$r$个相互独立的$\chi^2(1)$变量之和，服从分布$\chi^2(r)$。

反之，假设$\mathbf{Z}^{\mathsf T}A\mathbf{Z} \sim \chi^2(r)$。两个矩母函数在0附近相等，因此由@eq:nlm-qf-mgf，平方并取倒数后得到
$$ \prod_{j=1}^n (1 - 2\lambda_j t) = (1 - 2t)^r $$
对0附近区间内的所有$t$成立。两边都是$t$的多项式，而两个多项式在一个区间上相等，就完全相同。右边的单根是$t = \frac12$，重数为$r$，次数为$r$。左边对每个$\lambda_j \ne 0$都有根$\frac{1}{2\lambda_j}$，次数等于非零$\lambda_j$的个数。所以恰好有$r$个非零特征值，且每个都等于1。于是$\Lambda^2 = \Lambda$，从而$A^2 = U\Lambda^2U^{\mathsf T} = A$，且$\operatorname{rank} A = r$。
:::

::: lean thm:nlm-idempotent-chi-squared
:::

对称矩阵若满足$A^2 = A$，就是正交投影矩阵（@prop:orth-projection-matrix），所以该定理说明：标准正态向量的二次型服从卡方分布，当且仅当其矩阵是投影矩阵。此时自由度等于秩，也就是迹。

@fig:nlm-quadratic-form用模拟展示了该定理。仅凭均值$\operatorname{tr} A$不能确定分布。一个迹正确、但特征值不是0和1的矩阵，会给出不同的分布形状。

::: figure fig:nlm-quadratic-form {fig=p2-nlm-quadratic-form width=1}
对$\mathbb{R}^6$中 20000 个标准正态向量$\mathbf{Z}$（种子 5）的$\mathbf{Z}^{\mathsf T}A\mathbf{Z}$直方图，叠加$\chi^2(3)$密度曲线。图 (a)：$A$是到 3 维随机子空间上的投影，直方图与密度吻合。图 (b)：$A = \operatorname{diag}(2, 0.5, 0.5, 0, 0, 0)$的迹同样为 3，因此均值相同，但方差是$2(4 + 0.25 + 0.25) = 9$而非 6，直方图的尾部更长。
:::

## 独立形式

::: proposition prop:nlm-craig (独立二次型)
设$\mathbf{Z}$是$\mathbb{R}^n$中的标准正态向量，设$A$和$B$是具有$AB = 0$的对称$n \times n$矩阵，则$\mathbf{Z}^{\mathsf T}A\mathbf{Z}$与$\mathbf{Z}^{\mathsf T}B\mathbf{Z}$相互独立。若$\mathbf{b} \in \mathbb{R}^n$满足$A\mathbf{b} = \mathbf{0}$，则$\mathbf{b}^{\mathsf T}\mathbf{Z}$与$\mathbf{Z}^{\mathsf T}A\mathbf{Z}$相互独立。
:::

::: proof
设$L_A$和$L_B$分别为$A$和$B$的列空间，$P_A$和$P_B$是它们的投影。由于$A$是对称矩阵，其零空间是$L_A$的正交补空间。条件$AB = 0$说明$B$的每一列都在$A$的零空间中，因此$L_B$与$L_A$正交。同时$A = P_AAP_A$，因为$AP_A = A$（$A$的列位于$L_A$中）且$P_AA = (AP_A)^{\mathsf T} = A$。
$$ \mathbf{Z}^{\mathsf T}A\mathbf{Z} = (P_A\mathbf{Z})^{\mathsf T}A(P_A\mathbf{Z}) , \qquad \mathbf{Z}^{\mathsf T}B\mathbf{Z} = (P_B\mathbf{Z})^{\mathsf T}B(P_B\mathbf{Z}) . $$
第一个是$P_A\mathbf{Z}$的函数，第二个是$P_B\mathbf{Z}$的函数。这两个向量由@cor:sdist-independent-projections可知相互独立，因此两个形式也相互独立。对于第二句话，$A\mathbf{b} = \mathbf{0}$将$\mathbf{b}$置于$L_A$的正交补空间中，且$\mathbf{b}^{\mathsf T}\mathbf{Z} = \mathbf{b}^{\mathsf T}P\mathbf{Z}$，其中$P$是$\mathbf{b}$所在直线上的投影。同样的论证也适用。
:::

::: lean prop:nlm-craig
:::

对于线性模型，取$A = I - H$和$B = H$。则$AB = H - H^2 = 0$，命题再次给出残差平方和与拟合值平方和的独立性。

## 非中心卡方分布

在备择假设下，进入检验统计量的向量均值非零。设$\mathbf{Y} \sim \mathcal{N}_r(\boldsymbol{\mu}, I_r)$。选取正交矩阵$Q$，使$Q\boldsymbol{\mu} = \lVert\boldsymbol{\mu}\rVert\mathbf{e}_1$。则由@prop:sdist-orthogonal-invariance得$Q\mathbf{Y} \sim \mathcal{N}_r(\lVert\boldsymbol{\mu}\rVert\mathbf{e}_1, I_r)$，且$\lVert Q\mathbf{Y} \rVert = \lVert \mathbf{Y} \rVert$。因此，$\lVert\mathbf{Y}\rVert^2$的分布只通过$\lVert\boldsymbol{\mu}\rVert^2$依赖于$\boldsymbol{\mu}$。

::: definition def:nlm-noncentral-chi-squared (非中心卡方分布与非中心 F 分布)
设$\mathbf{Y} \sim \mathcal{N}_r(\boldsymbol{\mu}, I_r)$和$\lambda = \lVert\boldsymbol{\mu}\rVert^2$。$\lVert\mathbf{Y}\rVert^2$的分布称为**非中心卡方分布**，自由度为$r$，非中心参数为$\lambda$，记作$\chi^2(r, \lambda)$。若$U \sim \chi^2(q, \lambda)$和$W \sim \chi^2(m)$相互独立，则$\frac{U/q}{W/m}$的分布称为**非中心 F 分布**，记作$F(q, m, \lambda)$。
:::

::: lean def:nlm-noncentral-chi-squared
:::

当$\lambda = 0$时，它们就是第 2 章中的分布$\chi^2(r)$和$F(q, m)$。

::: proposition prop:nlm-noncentral-mean (非中心卡方分布的性质)
设 $U \sim \chi^2(r, \lambda)$。

1. $E\,U = r + \lambda$ 和 $\operatorname{Var}U = 2r + 4\lambda$。
2. 对$t < \frac12$，有$E\,e^{tU} = (1 - 2t)^{-r/2}\exp\big(\frac{\lambda t}{1 - 2t}\big)$。
3. $U$服从泊松混合分布：若$J \sim \operatorname{Poisson}(\frac{\lambda}{2})$，且在给定$J = j$时$U' \sim \chi^2(r + 2j)$，则$U'$与$U$服从相同的分布。
4. 若$\mathbf{Y} \sim \mathcal{N}_n(\boldsymbol{\mu}, I_n)$，$A$是对称矩阵，且满足$A^2 = A$、秩为$r$，则$\mathbf{Y}^{\mathsf T}A\mathbf{Y} \sim \chi^2(r, \boldsymbol{\mu}^{\mathsf T}A\boldsymbol{\mu})$。
:::

::: proof
2. 取$\boldsymbol{\mu} = \sqrt\lambda\,\mathbf{e}_1$。则$U = (\sqrt\lambda + Z_1)^2 + Z_2^2 + \dots + Z_r^2$，其中$Z_j$是相互独立的标准正态变量。在积分中配方，得到对$t < \frac12$：
$$ E\,e^{t(a + Z)^2} = \int_{-\infty}^{\infty} \frac{1}{\sqrt{2\pi}} e^{t(a + z)^2 - z^2/2}\,dz = (1 - 2t)^{-1/2}\exp\Big(\frac{a^2t}{1 - 2t}\Big) . $$
乘以$(1 - 2t)^{-(r-1)/2}$以处理其他的$r - 1$项。
1. 第 2 部分中函数的对数是$K(t) = -\frac r2\ln(1 - 2t) + \frac{\lambda t}{1 - 2t}$。于是$K'(0) = r + \lambda$和$K''(0) = 2r + 4\lambda$，它们分别是均值和方差（@thm:mgf-moments）。
3. 该混合分布的概率母函数为
$$ \sum_{j=0}^\infty e^{-\lambda/2}\frac{(\lambda/2)^j}{j!}(1 - 2t)^{-r/2 - j} = (1 - 2t)^{-r/2}\exp\Big(-\frac\lambda2 + \frac{\lambda/2}{1 - 2t}\Big) , $$
且$-\frac\lambda2 + \frac{\lambda/2}{1 - 2t} = \frac{\lambda t}{1 - 2t}$。两个函数在$t < \frac12$上相等，所以由@thm:mgf-uniqueness可知分布相同。
4. 由@thm:spectral-real，用标准正交向量$\mathbf{u}_j$把$A = \sum_{j=1}^r \mathbf{u}_j\mathbf{u}_j^{\mathsf T}$写成展开式。然后$\mathbf{Y}^{\mathsf T}A\mathbf{Y} = \sum_{j=1}^r (\mathbf{u}_j^{\mathsf T}\mathbf{Y})^2$。向量$(\mathbf{u}_1^{\mathsf T}\mathbf{Y}, \dots, \mathbf{u}_r^{\mathsf T}\mathbf{Y})$服从正态分布，协方差为$I_r$，均值为$(\mathbf{u}_j^{\mathsf T}\boldsymbol{\mu})_j$，其长度的平方为$\sum_j (\mathbf{u}_j^{\mathsf T}\boldsymbol{\mu})^2 = \boldsymbol{\mu}^{\mathsf T}A\boldsymbol{\mu}$。
:::

::: lean prop:nlm-noncentral-mean
:::

第 3 部分给出了一种计算方法。$\chi^2(r, \lambda)$的分布函数是各中心卡方分布函数的泊松加权平均，函数`NoncentralChiSquaredCDF`（属于`linmodel`）会对该级数求和。第 1 部分表明，非中心性使均值向右移动$\lambda$，并使分布展宽。

::: example ex:nlm-chi-squared-power (卡方检验的检验功效)
三台仪器测量同一组量，误差方差均为 1，读数均值为$\boldsymbol{\mu} \in \mathbb{R}^3$。对$\boldsymbol{\mu} = \mathbf{0}$的检验，显著性水平为$0.05$，当$\lVert\mathbf{Y}\rVert^2 > \chi^2_{3, 0.05} = 7.815$时拒绝原假设。在备择假设下，$\lVert\mathbf{Y}\rVert^2 \sim \chi^2(3, \lVert\boldsymbol{\mu}\rVert^2)$，由@fig:nlm-noncentral得到检验功效：当$\lVert\boldsymbol{\mu}\rVert^2 = 2$时为$0.192$，当它为 5 时为$0.441$，当它为 10 时为$0.761$。检验功效只通过$\boldsymbol{\mu}$的长度依赖于它。
:::

::: figure fig:nlm-noncentral {fig=p2-nlm-noncentral width=1}
$\chi^2(3, \lambda)$的密度图，其中$\lambda = 0, 2, 5, 10$，均值$3 + \lambda$标在横轴上。虚线是$\chi^2(3)$的上 5% 分位点$7.815$。其右侧的面积为$0.05$、$0.192$、$0.441$和$0.761$。
:::

::: pitfall pit:nlm-noncentrality (非中心性的三种约定)
本书采用$\lambda = \lVert\boldsymbol{\mu}\rVert^2$，因此均值为$r + \lambda$。有些书和程序把$\frac{\lambda}{2}$称为非中心参数，它是第 3 部分中泊松变量$J$的均值；另一些则把$\sqrt\lambda = \lVert\boldsymbol{\mu}\rVert$称为非中心参数。用错误的约定计算出的功效会差得很远。在使用表或库函数之前，先用均值$r + \lambda$核对。
:::

::: check chk:nlm-quadratic-forms
1. $Z_1^2 + Z_1Z_2 + Z_2^2$是否服从标准正态向量$(Z_1, Z_2)$的卡方分布？利用其矩阵的特征值来判断。
2. 求$\chi^2(4, 6)$的期望与方差。
3. 设$\mathbf{Z}$是$\mathbb{R}^n$中的标准正态向量。根据@prop:nlm-craig，为什么$\bar Z$和$\sum_i (Z_i - \bar Z)^2$相互独立？
:::
