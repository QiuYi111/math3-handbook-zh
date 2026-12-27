---
title: 标准误与偏倚
---

估计的标准误是其抽样分布的标准差。这是读者在估计值旁最想看到的第一个数。本节用自助法计算中位数和相关系数的标准误，因为第2章的公式需要假设或未知量。本节还估计偏倚，并回答要抽多少重抽样样本这一实际问题。

## 自助标准误

::: definition def:boot-standard-error (自助标准误与偏差)
$\hat\theta$的理想**自助标准误**为$\operatorname{se}_{\mathrm{boot}} = \big(\operatorname{Var}^* \hat\theta^*\big)^{1/2}$，即自助分布的标准差。由$B$个复制值得到的蒙特卡洛估计为
$$ \widehat{\operatorname{se}}_{\mathrm{boot}} = \Big( \frac{1}{B - 1} \sum_{b=1}^B \big(\hat\theta_b^* - \bar\theta^*\big)^2 \Big)^{1/2} , \qquad \bar\theta^* = \frac1B \sum_{b=1}^B \hat\theta_b^* . $$
$\hat\theta$的偏倚的自助估计为$E^* \hat\theta^* - \hat\theta$，用$\bar\theta^* - \hat\theta$来估计。
:::

::: lean def:boot-standard-error
:::

偏倚估计再次运用代入原理。偏倚$E_F\, s(X) - T(F)$是$F$的泛函，其代入值为$E^* s(X^*) - T(F_n)$，当$\hat\theta$为代入估计时，有$T(F_n) = \hat\theta$。对均值，@ex:boot-three-points给出$\operatorname{se}_{\mathrm{boot}} = \frac{\hat\sigma}{\sqrt n}$，偏倚估计为0。对睡眠数据，该值为$\frac{1.167}{\sqrt{10}} = 0.369$，略低于通常的$\frac{s}{\sqrt n} = 0.389$，因为$\hat\sigma^2 = \frac{n-1}{n} s^2$。

## 睡眠数据的中位数

对于十个数值，全部92378个不同的重采样都可以列出，它们的概率由@eq:boot-multinomial给出。将中位数相同的重采样概率相加，就得到中位数的精确自助分布律，见@fig:boot-median。它只取35个值，因为重采样的中位数要么是一个数据值，要么是两个数据值的平均值。

::: figure fig:boot-median {fig=p2-boot-median width=0.68}
睡眠数据中位数的精确自助分布律，来自全部92378个不同的重采样。位于1.3的原子质量为0.308，位于1.25和1.35的原子质量各为0.133。
:::

::: example ex:boot-sleep-median (中位数的标准误差)
分布律@fig:boot-median的均值为1.3288，标准差为0.2286。因此，中位数的理想自助标准误为$\operatorname{se}_{\mathrm{boot}} = 0.229$，偏差估计为$1.329 - 1.3 = 0.029$。用$B = 200$次重采样时，固定种子运行一次得到$\widehat{\operatorname{se}}_{\mathrm{boot}} = 0.220$；用$B = 2000$次重采样时得到0.239。两者都接近精确值，它们之间的差异是蒙特卡洛误差。
:::

偏差估计为0.029，而标准误为0.229，这说明此处偏差无关紧要。偏差校正后的估计值$\hat\theta - (\bar\theta^* - \hat\theta) = 2\hat\theta - \bar\theta^*$将是$1.271$。它自身的估计值$\bar\theta^*$带有蒙特卡洛误差，而且校正会增加方差。由@thm:pest-bias-variance可知，只有当偏差与标准误相比很大时，校正才能降低均方误差。

## 15对数据的相关

统计量的配对自助法会重新抽样配对，使得每个$x_i$始终与它的$y_i$保持在一起。若将$x$和$y$的值分开进行重采样，就会破坏相关性所衡量的依赖关系。

::: example ex:boot-correlation (相关系数的标准误)
从$\mathbb{R}^2$上的正态分布模拟出15对数据，相关系数为0.6（种子15）。它们的样本相关系数为$r = 0.569$。对成对数据做$B = 2000$次重采样，得到$\widehat{\operatorname{se}}_{\mathrm{boot}} = 0.202$。对于正态成对数据，第2章的delta方法（@prop:sdist-delta-method）给出近似$\frac{1 - \rho^2}{\sqrt n}$，其代入估计值后的值为$\frac{1 - 0.569^2}{\sqrt{15}} = 0.175$。自助法不假设成对数据服从正态分布。@fig:boot-correlation展示了这些数据对和重采样结果。
:::

::: figure fig:boot-correlation {fig=p2-boot-correlation width=0.82}
(a) 15对模拟数据，样本相关系数为$r = 0.569$。(b) 对成对数据做2000次自助抽样得到的$r^*$的直方图。该分布向左偏斜：$r^*$不能超过1，少数重采样给出的值低于0。
:::

@fig:boot-correlation的直方图远非正态。一个标准差无法描述这种形状。第4节利用整个自助分布来构造区间。

## 多少次重采样

由@prop:boot-mc-error可知，蒙特卡洛误差大致按$\frac{1}{\sqrt B}$的速度减小。对于标准误，有一个简单的近似。若自助分布的标准差为$\sigma$，四阶中心矩为$\mu_4$，则当$B$较大时，delta方法给出
$$ \operatorname{sd}\big(\widehat{\operatorname{se}}_{\mathrm{boot}} \mid \text{data}\big) \approx \frac{\sqrt{\mu_4 - \sigma^4}}{2\sigma\sqrt B} , $$ {#eq:boot-se-mc}
对于正态分布，这个量为$\frac{\sigma}{\sqrt{2B}}$（@exr:boot-mc-se）。@fig:boot-b展示了睡眠数据中位数的三次运行结果。

::: figure fig:boot-b {fig=p2-boot-b width=0.68}
兰兰。这是睡眠数据中位数的自助标准误随重采样次数$B$变化的图，展示三次运行，采用对数刻度呈现。虚线表示精确值0.229。灰色曲线是0.229加减由@eq:boot-se-mc给出的两倍蒙特卡洛标准差。
:::

@fig:boot-b的带状区域在$B = 200$处的半宽为0.072，在$B = 2000$处为0.023。统计误差要大得多：由十次观测得到的标准误本身就有相当大的不确定性。Efron 和 Hastie 建议取$B = 200$通常就足以估计标准误，而下节中的区间取1000或2000，因为这些区间要用到分布的尾部[@efron2016, 第10.2节]。

::: check chk:boot-standard-error
1. 2、4、3、5、6 是$B = 5$次重采样得到的$\hat\theta^*$的值，其中$\hat\theta = 3.5$。计算$\widehat{\operatorname{se}}_{\mathrm{boot}}$和偏差估计。
2. 为什么相关性的自助法必须重采样配对而不是单个值？
3. 对于$\sigma = 0.2$的正态自助分布，$B$必须多大，才能使$\widehat{\operatorname{se}}_{\mathrm{boot}}$的蒙特卡洛标准差不超过0.005？
:::
