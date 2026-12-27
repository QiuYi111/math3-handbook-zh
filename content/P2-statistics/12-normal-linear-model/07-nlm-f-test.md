---
title: 线性假设的F检验
---

本章开头的每个问题形式都相同：某些系数的线性组合为零。本节把这类问题写成一个假设，用科克伦定理求出$F$统计量的精确分布，并说明$F$检验是似然比检验。

## 线性假设

::: definition def:nlm-linear-hypothesis (一般线性假设)
在正态线性模型中，设$C$为已知的$q \times p$矩阵，秩为$q$，且$1 \le q \le p$。假设$H_0 : C\boldsymbol{\beta} = \mathbf{0}$称为含$q$个约束的**一般线性假设**。
:::

::: lean def:nlm-linear-hypothesis
:::

三种情况涵盖大多数应用。假设$\beta_j = 0$对应$q = 1$和$C = \mathbf{e}_j^{\mathsf T}$。所有系数除截距外均为零的假设对应$q = p - 1$。各组均值相等$k$的假设$\mu_1 = \mu_2 = \dots = \mu_k$，有$q = k - 1$个约束$\mu_1 - \mu_i = 0$。形如$C\boldsymbol{\beta} = \mathbf{d}$且$\mathbf{d} \ne \mathbf{0}$的假设可化为这种形式：选$\boldsymbol{\beta}_0$使$C\boldsymbol{\beta}_0 = \mathbf{d}$，并用$\mathbf{Y} - X\boldsymbol{\beta}_0$替换$\mathbf{Y}$。

在 $H_0$ 下，均值 $X\boldsymbol{\beta}$ 位于 $X$ 的列空间 $L$ 的子空间 $L_0 = \{X\mathbf{b} : C\mathbf{b} = \mathbf{0}\}$ 中。$C$ 的零空间维数为 $p - q$，且 $X$ 是单射，所以 $\dim L_0 = p - q$。约简模型仍是线性模型，其设计矩阵的 $p - q$ 列张成 $L_0$。令 $\operatorname{RSS}_0$ 为其残差平方和，即 $\lVert\mathbf{y} - X\mathbf{b}\rVert^2$ 在满足 $C\mathbf{b} = \mathbf{0}$ 的所有向量 $\mathbf{b}$ 上的最小值。

## 定理

记$G = (X^{\mathsf T}X)^{-1}$，$M = CGC^{\mathsf T}$，这是一个$q \times q$正定矩阵（@exr:nlm-m-positive）。

::: theorem thm:nlm-f-test (线性假设的F检验)
在正态线性模型中，设$H_0 : C\boldsymbol{\beta} = \mathbf{0}$是含$q$个约束的一般线性假设。

1. $\operatorname{RSS}_0 - \operatorname{RSS} = (C\hat{\boldsymbol{\beta}})^{\mathsf T}M^{-1}(C\hat{\boldsymbol{\beta}})$.
2. 检验统计量
$$ F = \frac{(\operatorname{RSS}_0 - \operatorname{RSS})/q}{\operatorname{RSS}/(n - p)} $$ {#eq:nlm-f}
服从分布$F(q, n - p, \lambda)$，非中心参数为$\lambda = \frac{1}{\sigma^2}(C\boldsymbol{\beta})^{\mathsf T}M^{-1}(C\boldsymbol{\beta})$。
3. 在$H_0$下，$\lambda = 0$且$F \sim F(q, n - p)$。当$F > F_{q, n-p, \alpha}$时拒绝$H_0$的检验，水平为$\alpha$，功效为$\mathbb{P}(F(q, n - p, \lambda) > F_{q, n-p, \alpha})$。
:::

::: proof
1. 由@eq:nlm-split，$\lVert\mathbf{y} - X\mathbf{b}\rVert^2 = \operatorname{RSS} + (\hat{\boldsymbol{\beta}} - \mathbf{b})^{\mathsf T}G^{-1}(\hat{\boldsymbol{\beta}} - \mathbf{b})$，所以要在$C\mathbf{b} = \mathbf{0}$的约束下最小化最后一项。令$\tilde{\boldsymbol{\beta}} = \hat{\boldsymbol{\beta}} - GC^{\mathsf T}M^{-1}C\hat{\boldsymbol{\beta}}$。则$C\tilde{\boldsymbol{\beta}} = C\hat{\boldsymbol{\beta}} - MM^{-1}C\hat{\boldsymbol{\beta}} = \mathbf{0}$。对任意满足$C\mathbf{b} = \mathbf{0}$的$\mathbf{b}$，写成$\hat{\boldsymbol{\beta}} - \mathbf{b} = (\hat{\boldsymbol{\beta}} - \tilde{\boldsymbol{\beta}}) + (\tilde{\boldsymbol{\beta}} - \mathbf{b})$。交叉项为
$$ (\tilde{\boldsymbol{\beta}} - \mathbf{b})^{\mathsf T}G^{-1}GC^{\mathsf T}M^{-1}C\hat{\boldsymbol{\beta}} = \big(C(\tilde{\boldsymbol{\beta}} - \mathbf{b})\big)^{\mathsf T}M^{-1}C\hat{\boldsymbol{\beta}} = 0 , $$
所以最小值出现在$\mathbf{b} = \tilde{\boldsymbol{\beta}}$，其值为$(\hat{\boldsymbol{\beta}} - \tilde{\boldsymbol{\beta}})^{\mathsf T}G^{-1}(\hat{\boldsymbol{\beta}} - \tilde{\boldsymbol{\beta}}) = (C\hat{\boldsymbol{\beta}})^{\mathsf T}M^{-1}CGG^{-1}GC^{\mathsf T}M^{-1}C\hat{\boldsymbol{\beta}} = (C\hat{\boldsymbol{\beta}})^{\mathsf T}M^{-1}C\hat{\boldsymbol{\beta}}$。
2. 设$P_0$和$H$分别为到$L_0$和$L$上的投影矩阵。则$\operatorname{RSS} = \mathbf{Y}^{\mathsf T}(I - H)\mathbf{Y}$，$\operatorname{RSS}_0 - \operatorname{RSS} = \mathbf{Y}^{\mathsf T}(H - P_0)\mathbf{Y}$。拆分@eq:nlm-three-pieces的三个秩为$p - q$、$q$和$n - p$，其和为$n$。由@eq:nlm-cochran-noncentral，两个形式各除以$\sigma^2$后相互独立；$\frac{\operatorname{RSS}}{\sigma^2}$服从$\chi^2(n - p)$，因为$(I - H)X\boldsymbol{\beta} = \mathbf{0}$；而$\frac{\operatorname{RSS}_0 - \operatorname{RSS}}{\sigma^2} \sim \chi^2(q, \lambda)$成立，其中$\lambda = \frac{1}{\sigma^2}\lVert(H - P_0)X\boldsymbol{\beta}\rVert^2$。由@def:nlm-noncentral-chi-squared，$F \sim F(q, n - p, \lambda)$。最后，$\lVert(H - P_0)X\boldsymbol{\beta}\rVert^2 = \lVert X\boldsymbol{\beta} - P_0X\boldsymbol{\beta}\rVert^2$是数据$\mathbf{y} = X\boldsymbol{\beta}$在第一部分中的值，而这组数据满足$\hat{\boldsymbol{\beta}} = \boldsymbol{\beta}$和$\operatorname{RSS} = 0$。所以它等于$(C\boldsymbol{\beta})^{\mathsf T}M^{-1}C\boldsymbol{\beta}$。
3. 在$H_0$下，$C\boldsymbol{\beta} = \mathbf{0}$，所以$\lambda = 0$。其余由第2部分推出。
:::

::: lean thm:nlm-f-test
:::

第1部分只用一次拟合就算出检验：分子以$\sigma^2 M$为度量，衡量$C\hat{\boldsymbol{\beta}}$离$\mathbf{0}$有多远。这种形式是瓦尔德统计量。第2部分把同一个数写成两次拟合之差。在@fig:nlm-opening的图中，分子是直角边$\lVert\hat{\mathbf{y}} - \hat{\mathbf{y}}_0\rVert^2$的平方，分母来自残差$\lVert\mathbf{y} - \hat{\mathbf{y}}\rVert^2$的平方。

## 三个特殊情形

::: corollary cor:nlm-t-test (一个系数)
当$H_0 : \beta_j = 0$时，统计量@eq:nlm-f等于$T_j^2$，其中$T_j = \frac{\hat\beta_j}{\operatorname{se}_j}$是@thm:ols-normal-inference中的$t$统计量。$H_0$的$F$检验与$H_0$的双侧$t$检验在同样的数据上拒绝。
:::

::: proof
当$C = \mathbf{e}_j^{\mathsf T}$且$M = c_{jj}$时，$(j, j)$是$G$的对角元。由@thm:nlm-f-test的第1部分，$\operatorname{RSS}_0 - \operatorname{RSS} = \frac{\hat\beta_j^2}{c_{jj}}$，所以$F = \frac{\hat\beta_j^2}{s^2c_{jj}} = T_j^2$。由于$F_{1, n-p, \alpha} = t_{n-p, \alpha/2}^2$（@prop:sdist-t-squared-f），拒绝域相同。
:::

::: lean cor:nlm-t-test
:::

::: corollary cor:nlm-anova-f (整体F检验与单因素布局)
1. 如果$X$的第一列是$\mathbf{1}$，则$\beta_2 = \dots = \beta_p = 0$的检验有$\operatorname{RSS}_0 = \operatorname{TSS}$，并且
$$ F = \frac{(\operatorname{TSS} - \operatorname{RSS})/(p - 1)}{\operatorname{RSS}/(n - p)} = \frac{R^2/(p - 1)}{(1 - R^2)/(n - p)} \sim F(p - 1, n - p) \text{ under } H_0 . $$
2. 在@ex:nlm-one-way-cochran的单因素布局中，检验各组均值相等时用
$$ F = \frac{\sum_i n_i(\bar{Y}_i - \bar{Y})^2/(k - 1)}{\sum_{i,j}(Y_{ij} - \bar{Y}_i)^2/(n - k)} \sim F(k - 1, n - k, \lambda) , \qquad \lambda = \frac{1}{\sigma^2}\sum_i n_i(\mu_i - \bar\mu)^2 . $$
:::

::: proof
1. 约化模型只有一列$\mathbf{1}$，拟合值为$\bar y\mathbf{1}$，残差平方和为$\operatorname{TSS}$。把分子和分母都除以$\operatorname{TSS}$，再用$R^2 = 1 - \frac{\operatorname{RSS}}{\operatorname{TSS}}$。
2. 约化模型是$L_0 = \operatorname{span}\{\mathbf{1}\}$，完整模型是组指示量张成的空间，所以$p = k$，$q = k - 1$。平方和非中心参数就是@ex:nlm-one-way-cochran中的那些。
:::

::: lean cor:nlm-anova-f
:::

第2部分是第11章的方差分析F检验（@thm:anova-f-null），现在给出了它在每个备择假设下的分布。@fig:nlm-cochran给出了它的三个部分。

::: example ex:nlm-hooke (弹簧是否遵循胡克定律？)
胡克定律指出，伸长量与载荷成正比，因此直线经过原点：$H_0 : \beta_0 = 0$。@ex:nlm-spring-mle的完整拟合具有$\operatorname{RSS} = 1.9$。简化模型$y = \beta_1 x$的估计为$\frac{\sum x_iy_i}{\sum x_i^2} = \frac{69}{55}$和$\operatorname{RSS}_0 = \sum y_i^2 - \frac{69^2}{55} = 90 - 86.564 = 3.436$。在$q = 1$和$n - p = 3$的基础上，
$$ F = \frac{3.436 - 1.9}{1.9/3} = 2.426 , $$
并且$\sqrt{2.426} = 1.558 = \frac{1.3}{0.835}$是截距的$t$统计量，正如@cor:nlm-t-test所述。$p$值为$\mathbb{P}(F(1, 3) > 2.426) = 0.217$，且$F_{1, 3, 0.05} = 10.13$。数据符合胡克定律。对$\beta_1 = 0$的整体检验得到$F = \frac{(10 - 1.9)/1}{1.9/3} = 12.79$，其$p$值为$0.037$。
:::

## 幂

@thm:nlm-f-test的第二部分在取任何数据之前，根据设计以及对$\boldsymbol{\beta}$和$\sigma$的猜测，给出检验的效力。函数`FPower`（属于`linmodel`）通过@prop:nlm-noncentral-mean的泊松级数计算$\mathbb{P}(F(q, m, \lambda) > F_{q, m, \alpha})$。

::: example ex:nlm-power (规划三个组的比较)
一项研究将比较三种治疗方法，每组5名受试者。计划者预计各组均值为$0$、$1.5$和$3$，误差标准差为$\sigma = 2$。根据@cor:nlm-anova-f、$\lambda = \frac{5(1.5^2 + 0^2 + 1.5^2)}{4} = 5.625$，水平为$0.05$的检验在$F > F_{2, 12, 0.05} = 3.885$时拒绝原假设。效力为$\mathbb{P}(F(2, 12, 5.625) > 3.885) = 0.449$。当每组有10名受试者时，$\lambda = 11.25$，效力为$0.817$。当每组有20名受试者时，$\lambda = 22.5$，效力为$0.990$。
:::

一项效力为$0.449$的检验，漏掉真实差异比发现它更常见。@fig:nlm-f-power说明了原因：非中心分布向右移动，但大部分仍低于临界值。

::: figure fig:nlm-f-power {fig=p2-nlm-f-power width=1}
@ex:nlm-power的设计中$F(2, 12)$和$F(2, 12, 5.625)$的密度。阴影区域$F > 3.885$在第一种分布下的概率为$0.05$，在第二种分布下的概率为$0.449$。
:::

## F 检验是似然比检验。

::: proposition prop:nlm-f-lrt (F 检验是似然比检验。)
在正态线性模型中，$H_0 : C\boldsymbol{\beta} = \mathbf{0}$（@def:hyt-lrt）的似然比$\Lambda$满足
$$ \Lambda = \Big(\frac{\operatorname{RSS}}{\operatorname{RSS}_0}\Big)^{n/2} , \qquad F = \frac{n - p}{q}\big(\Lambda^{-2/n} - 1\big) . $$
所以$F$是$\Lambda$的递减函数，水平为$\alpha$的$F$检验是水平为$\alpha$的似然比检验。
:::

::: proof
由@prop:nlm-mle可知，全模型的最大对数似然为$-\frac n2(\ln(2\pi\frac{\operatorname{RSS}}{n}) + 1)$。简化模型是设计矩阵为$L_0$的正态线性模型，因此其最大对数似然表达式与$\operatorname{RSS}_0$相同。两者之差为$\ln\Lambda = -\frac n2\ln\frac{\operatorname{RSS}_0}{\operatorname{RSS}}$。然后$\Lambda^{-2/n} = \frac{\operatorname{RSS}_0}{\operatorname{RSS}}$，并由@eq:nlm-f得$F = \frac{n - p}{q}(\frac{\operatorname{RSS}_0}{\operatorname{RSS}} - 1)$。
:::

::: lean prop:nlm-f-lrt
:::

第6章使用Wilks定理，得出似然比检验的近似卡方分布。在正态线性模型中，该分布是精确的。当$n$较大时，$-2\ln\Lambda = n\ln(1 + \frac{qF}{n - p})$接近$qF$，$qF(q, n - p)$接近$\chi^2(q)$，因此两个结果一致。

## 计算

`linmodel`中的函数`FTest`用@alg:ols-qr拟合两个模型，并计算@eq:nlm-f，其中$p$值由不完整 beta 函数得出。

函数`WaldF`由定理第一部分通过一个拟合计算相同的统计量，其中$M^{-1}$用$M$的Cholesky因子替代。检验确认两者一致，弹簧满足$F = T_0^2$，并且在$H_0$下$F$的4000个模拟值符合$F(2, 12)$，误差在柯尔莫哥洛夫-斯米尔诺夫界限内。

::: check chk:nlm-f-test
1. 一个包含$n = 30$和$p = 5$的模型具有$\operatorname{RSS} = 50$，而去掉最后两列的模型具有$\operatorname{RSS}_0 = 62$。求$F$及其自由度。
2. 为什么$\operatorname{RSS}_0 \ge \operatorname{RSS}$总是如此？
3. 在@ex:nlm-power中，为何组样本量加倍会使$\lambda$也加倍？
:::
