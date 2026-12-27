---
title: 由正态分布导出的定律
---

兰兰向一块板的中心投掷飞镖。水平和垂直方向的误差相互独立，且服从某个单位下的标准正态分布。到中心的距离是$R = \sqrt{X^2 + Y^2}$。它的分布是什么？本节研究卡方分布、柯西分布和对数正态分布。

## 卡方分布

设$Z \sim \mathcal{N}(0, 1)$。其平方$Z^2$非负，其密度为
$$ f_{Z^2}(y) = \frac{1}{\sqrt{2\pi y}} \, e^{-y/2} , \qquad y > 0 , $$
由@ex:rv-square推出（证明见@exr:cl-normal-square）。忽略常数因子，这就是$y^{1/2 - 1} e^{-y/2}$，即形状参数为$\frac12$、速率参数为$\frac12$的伽马密度。由于$\Gamma(\frac12) = \sqrt\pi$（@ex:tech-gamma-half），常数也一致。这样的平方和引出下一个分布族。

::: definition def:cl-chi-squared (卡方分布)
设$k \ge 1$为整数。具有$k$个自由度的**卡方分布**是$\operatorname{Gamma}(\frac{k}{2}, \frac12)$，其密度为
$$ f(x) = \frac{1}{2^{k/2} \, \Gamma(k/2)} \, x^{k/2 - 1} e^{-x/2} , \qquad x > 0 , $$
且当$x \le 0$时$f(x) = 0$。记作$\chi^2(k)$。
:::

::: lean def:cl-chi-squared
:::

由@thm:gamma-mean-variance，$\chi^2(k)$的均值为$\frac{k/2}{1/2} = k$，方差为$\frac{k/2}{1/4} = 2k$。分布$\chi^2(2)$是$\operatorname{Gamma}(1, \frac12) = \operatorname{Exp}(\frac12)$。@fig:cl-chi-squared给出了$k$取几个值时的密度。第七章证明：若干个速率相同的独立伽马变量之和仍为伽马分布，形状参数相加。取@exr:cl-normal-square即得以下事实，本文只在例题中使用它。

若$Z_1, \ldots, Z_k$相互独立且服从标准正态分布，则$Z_1^2 + \cdots + Z_k^2 \sim \chi^2(k)$。

@fig:cl-chi-squared的(b)部分通过模拟验证了$k = 3$。卡尔·皮尔逊于1900年发现了卡方分布，这是他用观测计数与预测计数之间的吻合程度得出的定律[@pearson1900]。该度量是$\sum (\text{observed} - \text{predicted})^2 / \text{predicted}$之和，即@sec:dl-rare-events。

::: figure fig:cl-chi-squared {fig=p1-chi-squared width=1}
(a) 自由度为$k = 1$、2、3 和 6 时的卡方密度。$\chi^2(1)$的密度在 0 处无界，$\chi^2(2)$是指数分布，当$k \ge 3$时，峰值在$k - 2$。(b) 20000 个模拟的$Z_1^2 + Z_2^2 + Z_3^2$（其中$Z_i$相互独立且服从标准正态分布）的直方图，总面积缩放为 1。$\chi^2(3)$的密度叠加其上。
:::

::: example ex:cl-dart (一个实例：飞镖)
飞镖的误差$X$和$Y$相互独立，且都服从$\mathcal{N}(0, 1)$，单位为厘米。求飞镖落在距中心超过 2 厘米处的概率，以及距离的中位数。

距离的平方是$R^2 = X^2 + Y^2 \sim \chi^2(2) = \operatorname{Exp}(\frac12)$。所以$\mathbb{P}(R > 2) = \mathbb{P}(R^2 > 4) = e^{-4/2} = e^{-2} \approx 0.135$。距离$R$的中位数$m$满足$\mathbb{P}(R^2 > m^2) = e^{-m^2/2} = \frac12$，所以$m = \sqrt{2 \ln 2} \approx 1.18$厘米。
:::

反例：若$X \sim \mathcal{N}(1, 1)$，则$X^2$不服从卡方分布。它的均值是$\mathbb{E}[X^2] = 1 + 1 = 2$，而$\chi^2(1)$的均值为 1。卡方分布需要标准正态变量，即均值为 0、方差为 1。

## 柯西分布

灯塔位于一条直岸的$\gamma$距离处，正对岸上的点$x_0$。灯旋转，在某一随机时刻，方向与垂线成$\Theta$角发出一束光，该方向在$(-\frac\pi2, \frac\pi2)$上均匀分布。这束光照到岸上的点$x_0 + \gamma \tan \Theta$。第四章已介绍过$\tan\Theta$的分布，即标准柯西分布（@ex:exp-cauchy）。

::: definition def:cauchy-law (柯西分布)
设$x_0 \in \mathbb{R}$和$\gamma > 0$。随机变量$X$具有以$x_0$为中心、以$\gamma$为尺度的**柯西分布**，若其概率密度函数为
$$ f(x) = \frac{\gamma}{\pi \big( \gamma^2 + (x - x_0)^2 \big)} , \qquad x \in \mathbb{R} . $$
记作$X \sim \operatorname{Cauchy}(x_0, \gamma)$。分布$\operatorname{Cauchy}(0, 1)$是标准柯西分布。
:::

::: lean def:cauchy-law
:::

::: proposition prop:cl-cauchy-tangent (灯塔)
设$\Theta \sim \operatorname{Unif}(-\frac\pi2, \frac\pi2)$、$x_0 \in \mathbb{R}$和$\gamma > 0$。则$x_0 + \gamma \tan\Theta \sim \operatorname{Cauchy}(x_0, \gamma)$。分布$\operatorname{Cauchy}(x_0, \gamma)$的分布函数是
$$ F(x) = \frac12 + \frac1\pi \arctan\Big( \frac{x - x_0}{\gamma} \Big) . $$
:::

::: proof
由@thm:density-transform，取$I = (-\frac\pi2, \frac\pi2)$，用$\frac1\pi$作为$\Theta$在$I$上的密度，并取$g(\theta) = x_0 + \gamma \tan\theta$。则$g'(\theta) = \gamma / \cos^2\theta > 0$，$J = \mathbb{R}$，其逆函数为$h(x) = \arctan\big( (x - x_0)/\gamma \big)$，且
$$ h'(x) = \frac{1}{\gamma} \cdot \frac{1}{1 + (x - x_0)^2 / \gamma^2} = \frac{\gamma}{\gamma^2 + (x - x_0)^2} . $$
所以$g(\Theta)$的密度是$\frac1\pi h'(x)$，这正是柯西密度。由于$h$递增，$\mathbb{P}(g(\Theta) \le x) = \mathbb{P}(\Theta \le h(x)) = \big( h(x) + \frac\pi2 \big) / \pi$，这就是$F$的公式。
:::

::: lean prop:cl-cauchy-tangent
:::

柯西分布的密度函数形如正态分布：它对称，有一个峰值（@fig:cl-cauchy-normal）。但它的尾部重得多。对于标准柯西分布，$\mathbb{P}(\lvert X \rvert > x) = 1 - \frac2\pi \arctan x$，当$x$很大时，它的行为类似$\frac{2}{\pi x}$。在$x = 3$处，这个值是0.205，而标准正态分布是0.0027。正是这样的尾部使得柯西分布没有均值（@ex:exp-cauchy）。它的中位数$x_0$和四分位数$x_0 \pm \gamma$却存在，并且用它们来描述这个分布，而不是用均值和标准差。

::: figure fig:cl-cauchy-normal {fig=p1-cauchy-normal width=1}
标准柯西分布与标准正态分布。（a）密度函数：柯西分布的峰值较低，$\frac1\pi \approx 0.32$对比$0.40$，其尾部更高。（b）在对数尺度上，尾部$\mathbb{P}(\lvert X \rvert > x)$。正态分布的尾部比任何幂次的$x$衰减得更快，而柯西分布的尾部仅按$\frac{2}{\pi x}$衰减。
:::

柯西定律也源自正态变量。若$Z_1$和$Z_2$相互独立且为标准正态分布，则$Z_1 / Z_2$服从标准柯西分布，第七章证明了这一点。第七章还表明，$n$个独立的标准柯西变量的平均值仍服从标准柯西分布。

## 对数正态分布，以及t分布和F分布

许多正数量是多个因素的乘积：收入、多次破碎后粒子的尺寸、多次交易日后股票价格。它们的对数是和，因此常常接近正态分布。若$X \sim \mathcal{N}(\mu, \sigma^2)$，则$Y = e^X$服从对数正态分布。由@thm:density-transform结合$g = \exp$与$h = \ln$，其密度为
$$ f_Y(y) = \frac{1}{y \sigma \sqrt{2\pi}} \exp\Big( -\frac{(\ln y - \mu)^2}{2\sigma^2} \Big) , \qquad y > 0 . $$
它的中位数是$e^\mu$，平均数是$e^{\mu + \sigma^2/2}$，平均数更大（@exr:cl-lognormal）。向右的长尾将平均数拉高，如同收入分布的情况。

学生t分布和F分布也由正态分布和卡方分布构造而成，并在统计检验中被使用。威廉·戈塞特于1908年发现t分布，并以“学生”之名发表[@student1908]。

::: pitfall pit:cl-chi-squared-conditions (当平方和不是卡方分布时)
$\chi^2(k)$是$k$个相互独立的标准正态变量平方和的分布。如果这些变量有不同的均值或方差，或者彼此相关，平方和就服从别的分布。例如，$(2Z)^2 = 4Z^2$的均值是4，而不是1。相关性也有影响：$Z^2 + Z^2 = 2Z^2$的方差是8，而$\chi^2(2)$的方差是4。
:::

::: check chk:cl-normal-functions
1. 设 $V \sim \chi^2(4)$。求 $\mathbb{E}[V]$、$\operatorname{Var}(V)$ 和 $\mathbb{P}(V > 4)$。使用 $\Gamma(2) = 1$。
2. 求$\operatorname{Cauchy}(1, 2)$的四分位数，以及它的概率$\mathbb{P}(X > 3)$。
3. 设$Y$为对数正态分布，其参数为$\mu = 0$和$\sigma = 1$。求$\mathbb{P}(Y \le 1)$和$\mathbb{P}(Y > e^2)$。
:::
