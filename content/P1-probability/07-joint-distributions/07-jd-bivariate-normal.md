---
title: 二元正态分布
---

1886年，弗朗西斯·高尔顿发表了一张表格，列出了928名成年子女及其父母的身高@galton1886。他画出穿过表中计数相同格子的线，这些线是同心椭圆。身高较高的父母，其子女平均也较高，但比父母本人矮。这类表格背后的联合分布是二元正态分布。它的边缘分布都是正态分布，而一个相关系数就确定了其依赖关系。

## 密度

先做一项简单计算。对于$-1 < \rho < 1$，在$y$中配方法得
$$ x^2 - 2\rho xy + y^2 = (1 - \rho^2) x^2 + (y - \rho x)^2 . $$ {#eq:jd-complete-square}

::: definition def:bivariate-normal (二元正态分布)
设 $-1 < \rho < 1$。若随机向量 $(X, Y)$ 的联合密度为以下形式，则称它具有相关系数为 $\rho$ 的标准**二元正态分布**：
$$ f_\rho(x, y) = \frac{1}{2\pi\sqrt{1 - \rho^2}} \exp\Big( -\frac{x^2 - 2\rho xy + y^2}{2(1 - \rho^2)} \Big) . $$
更一般地，对于$\mu_1, \mu_2 \in \mathbb{R}$和$\sigma_1, \sigma_2 > 0$，向量$(\mu_1 + \sigma_1 X, \ \mu_2 + \sigma_2 Y)$服从双变量正态分布，均值为$\mu_1, \mu_2$，标准差为$\sigma_1, \sigma_2$，相关系数为$\rho$。
:::

::: lean def:bivariate-normal
:::

当$\rho = 0$时，密度为$\varphi(x) \varphi(y)$，其中标准正态密度为$\varphi(t) = e^{-t^2/2} / \sqrt{2\pi}$：这正是@fig:jd-joint-density-surface中的飞镖。

::: proposition prop:jd-bivariate-normal (二元正态分布的性质)
设 $-1 < \rho < 1$ 和 $s = \sqrt{1 - \rho^2}$。

1. $f_\rho(x, y) = \varphi(x) \cdot \frac1s \varphi\big(\frac{y - \rho x}{s}\big)$，以及$f_\rho$是联合密度。
2. 若$(X, Y)$的密度为$f_\rho$，则$X$和$Y$服从标准正态分布，且$\operatorname{Cov}(X, Y) = \rho(X, Y) = \rho$。
3. 如果$Z_1$和$Z_2$相互独立且服从标准正态分布，则$(Z_1, \ \rho Z_1 + s Z_2)$的密度为$f_\rho$。
:::

::: proof
1. 将@eq:jd-complete-square除以$2s^2 = 2(1 - \rho^2)$：$f_\rho$的指数是$-\frac{x^2}{2} - \frac{(y - \rho x)^2}{2s^2}$。常数$\frac{1}{2\pi s}$等于$\frac{1}{\sqrt{2\pi}} \cdot \frac{1}{s\sqrt{2\pi}}$。这就得到了乘积。对于固定的$x$，作代换$w = (y - \rho x)/s$可得$\int \frac1s \varphi(\frac{y - \rho x}{s}) \, dy = \int \varphi(w) \, dw = 1$。

3. 设$Y' = \rho Z_1 + s Z_2$。对固定的$z$和$\mathbb{P}(\rho z + s Z_2 \le y) = \int_{-\infty}^{(y - \rho z)/s} \varphi(w) \, dw = \int_{-\infty}^{y} \frac1s \varphi(\frac{v - \rho z}{s}) \, dv$，有$w = (v - \rho z)/s$。对$Z_1$的取值$z \le x$积分，它与$Z_2$无关，且具有密度$\varphi$：
$$ \mathbb{P}(Z_1 \le x, \ Y' \le y) = \int_{-\infty}^{x} \varphi(z) \int_{-\infty}^{y} \frac1s \varphi\Big(\frac{v - \rho z}{s}\Big) dv \, dz = \int_{-\infty}^{x} \int_{-\infty}^{y} f_\rho(z, v) \, dv \, dz , $$
由第1部分，$f_\rho$是$(Z_1, Y')$的联合密度。因此，第1部分就完整了。

2. 由第1部分和@prop:jd-marginal-density，得$f_X(x) = \varphi(x) \int \frac1s \varphi(\frac{y - \rho x}{s}) \, dy = \varphi(x)$。该密度关于$x$和$y$对称，因此$f_Y = \varphi$也成立。由第3部分和@thm:jd-joint-cdf-determines，$(X, Y)$的分布与$(Z_1, \rho Z_1 + s Z_2)$相同，而协方差只取决于联合分布。所以由@prop:jd-covariance-rules得$\operatorname{Cov}(X, Y) = \rho \operatorname{Var}(Z_1) + s \operatorname{Cov}(Z_1, Z_2) = \rho$。两个方差都是1，所以相关系数也是$\rho$。
:::

::: lean prop:jd-bivariate-normal
:::

由第2部分和协方差的运算规则可知，一般情形下@def:bivariate-normal的边缘分布为$\mathcal{N}(\mu_1, \sigma_1^2)$和$\mathcal{N}(\mu_2, \sigma_2^2)$，相关系数为$\rho$。

## 不相关意味着独立

对大多数随机向量，$\rho = 0$并不意味着独立（@fig:jd-zero-correlation-dependent）。对二元正态分布来说，它确实意味着独立。

::: theorem thm:jd-bivariate-normal-independence (二元正态分布中的独立性)
设$(X, Y)$服从双变量正态分布，相关系数为$\rho$。则$X$与$Y$相互独立当且仅当$\rho = 0$。
:::

::: proof
如果$X$和$Y$相互独立，则由@prop:jd-covariance-rules可知它们不相关，因此$\rho = 0$。反之，对于$\rho = 0$，标准密度为$\varphi(x) \varphi(y)$，是乘积形式，所以标准对由@thm:independence-product-density可知是相互独立的。一般对$(\mu_1 + \sigma_1 X, \mu_2 + \sigma_2 Y)$则由@prop:jd-functions-independent可知是相互独立的。
:::

::: lean thm:jd-bivariate-normal-independence
:::

该命题的第三部分还表明，标准双变量正态对的每一个线性组合$aX + bY$都是正态分布的。确实$aX + bY$服从$(a + b\rho) Z_1 + b s Z_2$的分布，即两个相互独立的正态变量之和，根据@ex:jd-normal-sum可知其为正态分布。其方差为$(a + b\rho)^2 + b^2 s^2 = a^2 + 2ab\rho + b^2$，正如@thm:variance-of-sum所预测的那样。

::: example ex:jd-heights (例如：父母与子女的身高)
将父亲的身高$X$与成年儿子的身高$Y$建模为一个双变量正态分布对，其均值为$\mu_1 = \mu_2 = 175$，标准差为$\sigma_1 = \sigma_2 = 7$，相关系数为$\rho = 0.5$。这些数值仅为示例。儿子比父亲高的概率是多少？身高差$Y - X$是这对变量的线性组合，因此服从正态分布。其均值为0，方差为
$$ \operatorname{Var}(Y - X) = 49 + 49 - 2 \cdot 0.5 \cdot 49 = 49 . $$
所以 $Y - X \sim \mathcal{N}(0, 49)$，以及 $\mathbb{P}(Y > X) = \frac12$。儿子身高超过 7 厘米的概率是 $\mathbb{P}(Y - X > 7) = 1 - \Phi(1) \approx 0.16$。若以 $\rho = 0.9$，方差将是 $9.8$，此时该概率 $1 - \Phi(2.24) \approx 0.013$。
:::

## 等值线

密度$f_\rho$在曲线$x^2 - 2\rho xy + y^2 = c$上为常数。在旋转了角度$\pi/4$的坐标系中，$u = (x + y)/\sqrt2$和$v = (y - x)/\sqrt2$，经简单计算可得
$$ x^2 - 2\rho xy + y^2 = (1 - \rho) u^2 + (1 + \rho) v^2 . $$
所以，等值线是椭圆，其各轴位于对角线$y = x$和$y = -x$上：沿$y = x$的半轴长为$\sqrt{c / (1 - \rho)}$，沿$y = -x$的半轴长为$\sqrt{c / (1 + \rho)}$。当$\rho > 0$时，椭圆沿$y = x$方向拉长；当$\rho < 0$时，沿$y = -x$方向拉长；当$\rho = 0$时，椭圆是圆。这些就是高尔顿椭圆。@fig:jd-bivariate-normal-contours展示了三种情况。

::: figure fig:jd-bivariate-normal-contours {fig=p1-bivariate-normal-contours width=1}
标准双变量正态密度函数的等高线图，对应$\rho = -0.6$、$\rho = 0$和$\rho = 0.8$。这些曲线围成的概率分别为$0.25$、$0.5$、$0.75$和$0.95$。虚线是直线$y = \rho x$，它经过椭圆具有竖直切线的点。
:::

椭圆内部的概率$x^2 - 2\rho xy + y^2 \le (1 - \rho^2) c$为$1 - e^{-c/2}$，对每个$\rho$都相同。@exr:jd-ellipse-probability利用极坐标证明了这一点。例如，概率$0.5$为$c = 2 \log 2 \approx 1.39$。

虚线是高尔顿回归线。在@prop:jd-bivariate-normal第1部分的因子$\frac1s \varphi(\frac{y - \rho x}{s})$中，给定$x$时，$Y$的取值以$\rho x$为中心。第8章表明，给定$X = x$时，$\rho x$是对$Y$的最佳预测。当$0 < \rho < 1$时，它比$x$更接近均值：这就是高尔顿所说的“回归均值”。

::: pitfall pit:jd-normal-marginals (只凭边缘分布是正态分布还不够)
两个正态变量不一定构成双变量正态对。设$X$服从标准正态分布，$S = \pm 1$以各为$\frac12$的概率取±1，且与$X$相互独立，并令$Y = SX$。则$Y$服从标准正态分布，且$\operatorname{Cov}(X, Y) = \mathbb{E}[S] \, \mathbb{E}[X^2] = 0$。但$|Y| = |X|$，所以$X$和$Y$不独立；而$X + Y$以概率$\frac12$等于0，因此它不是正态变量。@thm:jd-bivariate-normal-independence需要联合分布是双变量正态分布，只靠两个边缘分布是不够的。
:::

::: check chk:jd-bivariate-normal
1. 设$(X, Y)$为标准双变量正态分布，且$\rho = 0.6$。利用$\Phi$表求$\operatorname{Var}(X + Y)$和$\mathbb{P}(X + Y > 2)$。
2. 对于哪个$a$值，$X$和$Y - aX$不相关？此时它们是否相互独立？
3. $\rho = -0.3$的等高椭圆指向哪个方向？它们半轴的比值是多少？
:::
