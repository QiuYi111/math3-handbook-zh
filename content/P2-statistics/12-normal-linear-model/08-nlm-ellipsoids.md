---
title: 置信椭球体
---

每个系数的置信区间一次只回答一个问题。我们常常想同时说明几个系数：哪些对$(\beta_0, \beta_1)$与数据相符，或者哪些直线可能是真实的直线。把$F$检验反过来就得到$\mathbb{R}^p$中的区域，用于整个向量$\boldsymbol{\beta}$。这个区域是椭球，它在直线上的投影给出同时对所有线性组合都成立的区间。

## 椭球体

写成$G = (X^{\mathsf T}X)^{-1}$，如同@sec:nlm-f-test所述。

::: definition def:nlm-confidence-ellipsoid (置信椭球)
在正态线性模型中，$\boldsymbol{\beta}$的水平为$1 - \alpha$的**置信椭球**是以下集合
$$ E_\alpha = \big\{\mathbf{b} \in \mathbb{R}^p : (\hat{\boldsymbol{\beta}} - \mathbf{b})^{\mathsf T}X^{\mathsf T}X(\hat{\boldsymbol{\beta}} - \mathbf{b}) \le p\,s^2F_{p, n-p, \alpha}\big\} . $$ {#eq:nlm-ellipsoid}
对于$q$个独立组合$C\boldsymbol{\beta}$，椭球是$\{\mathbf{d} \in \mathbb{R}^q : (C\hat{\boldsymbol{\beta}} - \mathbf{d})^{\mathsf T}M^{-1}(C\hat{\boldsymbol{\beta}} - \mathbf{d}) \le q\,s^2F_{q, n-p, \alpha}\}$，具有$M = CGC^{\mathsf T}$。
:::

::: lean def:nlm-confidence-ellipsoid
:::

::: proposition prop:nlm-ellipsoid (椭球具有正确的覆盖)
在正态线性模型中，对每个$\boldsymbol{\beta}$和$\sigma^2$，都有$\mathbb{P}(\boldsymbol{\beta} \in E_\alpha) = 1 - \alpha$。对$C\boldsymbol{\beta}$的椭球也成立同样的结论。
:::

::: proof
由@thm:ols-normal-inference可知，$\hat{\boldsymbol{\beta}} - \boldsymbol{\beta} \sim \mathcal{N}_p(\mathbf{0}, \sigma^2G)$。所以$\frac{1}{\sigma^2}(\hat{\boldsymbol{\beta}} - \boldsymbol{\beta})^{\mathsf T}G^{-1}(\hat{\boldsymbol{\beta}} - \boldsymbol{\beta}) = \lVert\sigma^{-1}G^{-1/2}(\hat{\boldsymbol{\beta}} - \boldsymbol{\beta})\rVert^2 \sim \chi^2(p)$，因为括号内的向量是标准正态分布。它是$\hat{\boldsymbol{\beta}}$的函数，因此与$\frac{\operatorname{RSS}}{\sigma^2} \sim \chi^2(n - p)$独立。下面的比值
$$ \frac{(\hat{\boldsymbol{\beta}} - \boldsymbol{\beta})^{\mathsf T}X^{\mathsf T}X(\hat{\boldsymbol{\beta}} - \boldsymbol{\beta})/p}{s^2} $$
因此服从分布$F(p, n - p)$，并且当且仅当它不超过$F_{p, n-p, \alpha}$时，$\boldsymbol{\beta} \in E_\alpha$成立。对于$C\boldsymbol{\beta}$，按同样方式使用$C\hat{\boldsymbol{\beta}} - C\boldsymbol{\beta} \sim \mathcal{N}_q(\mathbf{0}, \sigma^2M)$。
:::

::: lean prop:nlm-ellipsoid
:::

椭球是使$H_0 : \boldsymbol{\beta} = \mathbf{b}$的$F$检验不拒绝的$\mathbf{b}$的取值集合，正如检验与置信集的对偶关系（@thm:hyt-duality）所示。根据@eq:nlm-split，它也是满足$\lVert\mathbf{y} - X\mathbf{b}\rVert^2 \le \operatorname{RSS}(1 + \frac{p}{n - p}F_{p, n-p, \alpha})$的$\mathbf{b}$的集合：即拟合效果不比最优拟合差很多的系数向量。

其形状来源于$X^{\mathsf T}X$。设$\mathbf{u}_1, \dots, \mathbf{u}_p$为$X^{\mathsf T}X$的正交归一特征向量，对应的特征值为$\lambda_1, \dots, \lambda_p$（@cor:principal-axes）。$E_\alpha$的轴线沿$\mathbf{u}_j$方向，轴$j$的半长为$\sqrt{p\,s^2F_{p, n-p, \alpha}/\lambda_j}$。较小的特征值对应较长的轴：数据无法区分在$\mathbf{u}_j$方向上不同的向量$\mathbf{b}$。

::: example ex:nlm-spring-ellipse (弹簧的椭圆)
对于弹簧，$X^{\mathsf T}X = \begin{pmatrix} 5 & 15 \\ 15 & 55 \end{pmatrix}$的特征值为$0.845$和$59.155$。取$s^2 = 0.633$和$F_{2, 3, 0.05} = 9.552$，上界为$2 \cdot 0.633 \cdot 9.552 = 12.10$。半轴为$\sqrt{12.10/0.845} = 3.78$和$\sqrt{12.10/59.155} = 0.452$。长轴沿$(-0.964, 0.267)$方向：较大的截距配上较小的斜率，拟合效果几乎一样好，因为所有载荷都是正的。
:::

## 所有组合的区间

::: proposition prop:nlm-scheffe-shadows (舍夫区间)
在正态线性模型中，以概率$1 - \alpha$，每个$\mathbf{a} \in \mathbb{R}^p$都满足
$$ \big|\mathbf{a}^{\mathsf T}\hat{\boldsymbol{\beta}} - \mathbf{a}^{\mathsf T}\boldsymbol{\beta}\big| \le \sqrt{p\,F_{p, n-p, \alpha}}\;s\sqrt{\mathbf{a}^{\mathsf T}G\mathbf{a}} . $$ {#eq:nlm-scheffe}
区间$\{\mathbf{a}^{\mathsf T}\mathbf{b} : \mathbf{b} \in E_\alpha\}$是椭球在方向$\mathbf{a}$上的投影，也是区间@eq:nlm-scheffe。
:::

::: proof
设$k = p\,s^2F_{p, n-p, \alpha}$和$\mathbf{u} = \mathbf{b} - \hat{\boldsymbol{\beta}}$。在$\mathbb{R}^p$上，$\langle\mathbf{v}, \mathbf{w}\rangle = \mathbf{v}^{\mathsf T}G^{-1}\mathbf{w}$是内积，因为$G^{-1} = X^{\mathsf T}X$是正定的。其中，$\mathbf{a}^{\mathsf T}\mathbf{u} = \langle G\mathbf{a}, \mathbf{u}\rangle$和$\langle G\mathbf{a}, G\mathbf{a}\rangle = \mathbf{a}^{\mathsf T}G\mathbf{a}$。由柯西-施瓦茨不等式（@thm:cauchy-schwarz），
$$ |\mathbf{a}^{\mathsf T}\mathbf{u}| \le \sqrt{\mathbf{a}^{\mathsf T}G\mathbf{a}}\,\sqrt{\mathbf{u}^{\mathsf T}G^{-1}\mathbf{u}} , $$
当$\mathbf{u}$是$G\mathbf{a}$的倍数时取等号。因此，$\mathbf{a}^{\mathsf T}\mathbf{u}$除以$\mathbf{u}^{\mathsf T}G^{-1}\mathbf{u} \le k$的最大值为$\sqrt{k\,\mathbf{a}^{\mathsf T}G\mathbf{a}}$，这证明了影子上的结论。若$\boldsymbol{\beta} \in E_\alpha$，则$\mathbf{a}^{\mathsf T}\boldsymbol{\beta}$包含在每一个影子中，所以@eq:nlm-scheffe对所有$\mathbf{a}$成立。反之，若@eq:nlm-scheffe对所有$\mathbf{a}$成立，取$\mathbf{a} = G^{-1}(\hat{\boldsymbol{\beta}} - \boldsymbol{\beta})$：则$\mathbf{a}^{\mathsf T}G\mathbf{a} = Q$且$|\mathbf{a}^{\mathsf T}(\hat{\boldsymbol{\beta}} - \boldsymbol{\beta})| = Q$，其中$Q = (\hat{\boldsymbol{\beta}} - \boldsymbol{\beta})^{\mathsf T}G^{-1}(\hat{\boldsymbol{\beta}} - \boldsymbol{\beta})$，所以$Q \le \sqrt{kQ}$且$Q \le k$。这两个事件相等，且第一个事件的概率为$1 - \alpha$，由@prop:nlm-ellipsoid得出。
:::

::: lean prop:nlm-scheffe-shadows
:::

这些区间对所有$\mathbf{a}$都成立，包括看过数据后才选出的那些。代价是乘数$\sqrt{p\,F_{p, n-p, \alpha}}$代替$t_{n-p, \alpha/2}$。如果感兴趣的组合位于维数为$d$的子空间中，例如$k$组均值的对比构成的$k - 1$维空间，那么相同的证明给出乘数$\sqrt{d\,F_{d, n-p, \alpha}}$。亨利·谢费于1953年发表了用于方差分析中所有对比的方法[@scheffe1953]，第11章将其称为谢费法（@thm:anova-scheffe）。

::: example ex:nlm-three-intervals (弹簧的三种区间)
对于弹簧，$n - p = 3$。单个95%置信区间使用$t_{3, 0.025} = 3.182$。经Bonferroni校正的两个系数的区间使用$t_{3, 0.0125} = 4.177$。Scheffé的区间使用$\sqrt{2 \cdot 9.552} = 4.371$。使用标准误差$0.835$和$0.252$：

| 方法 | 乘数 | $\beta_0$ | $\beta_1$ |
| --- | --- | --- | --- |
| 单个 $t$ | 3.182 | $[-1.36, 3.96]$ | $[0.10, 1.70]$ |
| 兰兰 | 4.177 | $[-2.19, 4.79]$ | $[-0.15, 1.95]$ |
| 兰兰 | 4.371 | $[-2.35, 4.95]$ | $[-0.20, 2.00]$ |

对于两个固定系数，Bonferroni区间比Scheffé区间短。Scheffé区间覆盖所有可能的组合$\mathbf{a}^{\mathsf T}\boldsymbol{\beta}$，而Bonferroni区间仅覆盖事先选定的两个组合。
:::

::: pitfall pit:nlm-separate-intervals (分开的区间不是联合区域)
两个独立的95%置信区间合成一个矩形，这个矩形的覆盖概率并不是95%，最低可能只有90%。它的形状也不对。当$\hat\beta_0$和$\hat\beta_1$相关时（例如@fig:nlm-ellipsoid），矩形有两个角上的点对与数据拟合得很差。矩形还漏掉了长轴两端附近拟合良好的点对。要作联合陈述，应使用椭圆。
:::

::: figure fig:nlm-ellipsoid {fig=p2-nlm-ellipsoid width=1}
弹簧数据中$(\beta_0, \beta_1)$的95%置信椭圆，中心位于$(1.3, 0.9)$。虚线矩形由Scheffé区间构成，是椭圆在两个坐标轴上的投影，并且与椭圆四条边都相切。点线矩形由Bonferroni区间构成。它的两个角远远落在椭圆之外：这两个值对得不到任何接近数据的直线的支持。
:::

## Working-Hotelling带

对于直线，当$p = 2$时，对所有实数$x$的$\beta_0 + \beta_1x$构成真实直线的取值。这些组合的Scheffé区间构成一个带状区域，同时覆盖整条直线。

::: proposition prop:nlm-working-hotelling (Working-Hotelling带)
在正态模型$Y_i = \beta_0 + \beta_1x_i + \varepsilon_i$中，若$q(x) = \frac1n + \frac{(x - \bar x)^2}{S_{xx}}$，则下式的概率
$$ \beta_0 + \beta_1x \in \hat\beta_0 + \hat\beta_1x \pm \sqrt{2F_{2, n-2, \alpha}}\;s\sqrt{q(x)} \quad\text{for every } x \in \mathbb{R} $$
至少为$1 - \alpha$。
:::

::: proof
在@prop:nlm-scheffe-shadows中取$\mathbf{a} = (1, x)$，并令$p = 2$。那么由@prop:ols-mean-response，$\mathbf{a}^{\mathsf T}G\mathbf{a} = q(x)$。事件@prop:nlm-scheffe-shadows的概率为$1 - \alpha$，并且它意味着带事件。
:::

::: lean prop:nlm-working-hotelling
:::

所有始终位于带内的直线合在一起，正是椭圆内所有具有$(\beta_0, \beta_1)$的直线，如弹簧数据所示（见@fig:nlm-working-hotelling）。**Working-Hotelling带**是霍尔布鲁克·沃金（Holbrook Working）和哈罗德·霍特林（Harold Hotelling）于1929年提出的[@working1929]。

::: figure fig:nlm-working-hotelling {fig=p2-nlm-working-hotelling width=1}
弹簧数据、最小二乘线、均值响应的逐点95%置信带（内带）和95% Working-Hotelling带（外带）。两个带都在$\bar x = 3$处最窄。细线从置信椭圆边界上的点引出，每条细线都位于外带内。
:::

在$x = 3$处，$q = 0.2$，逐点区间的半宽为$3.182 \cdot 0.796 \cdot \sqrt{0.2} = 1.133$，带宽为$4.371 \cdot 0.796 \cdot \sqrt{0.2} = 1.556$。在$x = 0$和$x = 6$处，$q = 1.1$，它们的半宽分别为$2.656$和$3.648$。在每个$x$处，带比逐点区间宽$\frac{4.371}{3.182} = 1.37$倍。

## 计算

函数`Ellipse`（在`linmodel`中）画出$(\beta_i, \beta_j)$的椭圆边界。设$S$为$s^2G$中对应这两个系数的$2 \times 2$块，$L$为其Cholesky因子，且令$r = \sqrt{2F_{2, n-p, \alpha}}$。映射$\mathbf{w} \mapsto L\mathbf{w}$把半径为$r$的圆映到椭圆$\mathbf{u}^{\mathsf T}S^{-1}\mathbf{u} = r^2$上，因为$(L\mathbf{w})^{\mathsf T}(LL^{\mathsf T})^{-1}L\mathbf{w} = \lVert\mathbf{w}\rVert^2$。

函数`Scheffe`和`WorkingHotelling`计算@eq:nlm-scheffe和带。一个检验检查椭圆上所有点处$\beta_1$的最大值是否等于$\beta_1$的Scheffé区间上界。

::: check chk:nlm-ellipsoids
1. 某模型有$p = 3$、$n = 23$和$F_{3, 20, 0.05} = 3.10$。求Scheffé乘数，并与$t_{20, 0.025} = 2.086$比较。
2. 为什么@ex:nlm-spring-ellipse的置信椭圆是又长又细的？
3. 在单个固定的$x$处，Working-Hotelling带比逐点区间更宽还是更窄？
:::
