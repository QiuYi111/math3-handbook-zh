---
title: 自助区间
---

P1利用中心极限定理为均值构造了置信区间（@def:confidence-interval），第5章则利用枢轴量为正态样本构造了精确区间，例如t区间（@thm:cint-t-interval）。自助法利用重复值的分位数，为任何统计量给出区间。有几种做法，当自助分布偏斜时它们有所不同。本节给出其中四种，并比较它们的覆盖概率。

下文始终用$\hat\theta_1^*, \dots, \hat\theta_B^*$表示重复值，用$1 - \alpha$表示水平，用$q_p^*$表示重复值的$p$阶样本分位数（@def:desc-sample-quantile），即按递增顺序的第$\lceil pB \rceil$个重复值。

## 四个区间

正态区间只用标准误：$\hat\theta \pm z_{\alpha/2} \, \widehat{\operatorname{se}}_{\mathrm{boot}}$，其中$z_{0.025} = 1.96$。它假设$\hat\theta$接近正态分布，并且忽略自助分布的形状。

::: definition def:boot-percentile (百分位区间)
置信水平为$1 - \alpha$的**自助百分位区间**是$\big[ q_{\alpha/2}^*, \; q_{1 - \alpha/2}^* \big]$。
:::

::: lean def:boot-percentile
:::

百分位区间直接从直方图上读出答案。基本区间则从误差出发。自助法用$\hat\theta^* - \hat\theta$的分布来近似$\hat\theta - \theta$的分布，前者的分位数为$q_p^* - \hat\theta$。于是
$$ P\big( q_{\alpha/2}^* - \hat\theta \le \hat\theta - \theta \le q_{1-\alpha/2}^* - \hat\theta \big) \approx 1 - \alpha , $$
解出$\theta$，得到基本区间$\big[ 2\hat\theta - q_{1-\alpha/2}^*, \; 2\hat\theta - q_{\alpha/2}^* \big]$。它是百分位区间关于$\hat\theta$的反射。当自助分布有长右尾时，基本区间就有长左臂。

第四种做法对学生化误差做自助，这与 Student 为正态均值所做的做法相同。它需要一个能从每个样本算出的标准误$\widehat{\operatorname{se}}$，例如均值情形下的$\frac{s}{\sqrt n}$。

::: definition def:boot-bootstrap-t (Bootstrap-t 区间)
设$\widehat{\operatorname{se}}$是由数据算出的标准误，$\widehat{\operatorname{se}}_b^*$是将同一公式用于第$b$个重采样得到的结果。设$t_p^*$是下列值的$p$阶样本分位数：
$$ Z_b^* = \frac{\hat\theta_b^* - \hat\theta}{\widehat{\operatorname{se}}_b^*} , \qquad b = 1, \dots, B . $$
置信水平为$1 - \alpha$的**自助t区间**是$\big[ \hat\theta - t_{1-\alpha/2}^* \, \widehat{\operatorname{se}}, \; \hat\theta - t_{\alpha/2}^* \, \widehat{\operatorname{se}} \big]$。
:::

::: lean def:boot-bootstrap-t
:::

对于均值，$Z^*$是学生化均值的自助版本（@cor:sdist-studentized-mean）。自助t区间用由数据算出的分位数替代 Student t 分布的分位数。

::: algorithm alg:boot-percentile (百分位区间)
输入：数据$x$，统计量$s$，重采样次数$B$，水平$1 - \alpha$，以及一个带种子的生成器。输出：百分位区间。

1. 对$b = 1, \dots, B$，抽取一个大小为$x$的重采样$x^{*b}$，并设$\hat\theta_b^* = s(x^{*b})$。
2. 按递增顺序返回第$\lceil \frac{\alpha}{2} B \rceil$个和第$\lceil (1 - \frac\alpha2) B \rceil$个重复值。
:::

```go file=examples/P2/bootstrap/bootstrap.go region=percentile
t := Replicates(rng, x, stat, B)
return Quantile(t, alpha/2), Quantile(t, 1-alpha/2)
```

::: algorithm alg:boot-t (Bootstrap-t 区间)
输入：数据$x$，统计量$s$，标准误公式$\widehat{\operatorname{se}}$，次数$B$，水平$1 - \alpha$，以及一个带种子的生成器。输出：自助t区间。

1. 计算 $\hat\theta = s(x)$ 和 $\widehat{\operatorname{se}}(x)$。
2. 对$b = 1, \dots, B$，抽取重采样$x^{*b}$。若$\widehat{\operatorname{se}}(x^{*b}) > 0$，记录$Z_b^* = \frac{s(x^{*b}) - \hat\theta}{\widehat{\operatorname{se}}(x^{*b})}$。
3. 返回$\hat\theta - t_{1-\alpha/2}^* \widehat{\operatorname{se}}(x)$和$\hat\theta - t_{\alpha/2}^* \widehat{\operatorname{se}}(x)$，其中分位数取自记录的$Z_b^*$。
:::

```go file=examples/P2/bootstrap/bootstrap.go region=bootstrap-t
theta, s := stat(x), se(x)
z := make([]float64, 0, B)
for range B {
    xs := Resample(rng, x)
    if sb := se(xs); sb > 0 {
        z = append(z, (stat(xs)-theta)/sb)
    }
}
return theta - Quantile(z, 1-alpha/2)*s, theta - Quantile(z, alpha/2)*s
```

所有值都相等的重采样有$\widehat{\operatorname{se}}^* = 0$。在有十个不同值时，其概率为$10 \cdot 10^{-10}$，代码会跳过它。

::: example ex:boot-sleep-intervals (睡眠数据的五个区间)
对于睡眠数据的均值，$B = 2000$次重采样（种子为2026）得到$\widehat{\operatorname{se}}_{\mathrm{boot}} = 0.371$、$q_{0.025}^* = 0.96$和$q_{0.975}^* = 2.42$。95%的置信区间为：

| 区间 | 下界 | 上界 |
| --- | --- | --- |
| 正态，$1.58 \pm 1.96 \cdot 0.371$ | 0.85 | 2.31 |
| 百分位 | 0.96 | 2.42 |
| 基本，$3.16 - 2.42$和$3.16 - 0.96$ | 0.74 | 2.20 |
| 自助t | 0.93 | 3.05 |
| 学生，$1.58 \pm 2.262 \cdot 0.389$ | 0.70 | 2.46 |

自助t分位数为$t_{0.025}^* = -3.78$和$t_{0.975}^* = 1.67$，与 Student 的$\pm 2.262$相差很远。漏掉数值4.6的重采样均值小，$s^*$也小，因此其$Z^*$是很大的负数。这把区间向右拉长。@fig:boot-intervals在重复值的直方图上画出了这五个区间。
:::

::: figure fig:boot-intervals {fig=p2-boot-intervals width=0.68}
睡眠数据2000个自助均值的直方图，以及均值的五个95%置信区间：正态、百分位、基本和自助t区间，以及灰色显示的 Student t 区间。虚线是$\bar x = 1.58$。
:::

## 参数的变换

我们可以报告尺度参数或其对数，也可以报告相关系数或其 Fisher 变换。区间方法不应依赖于这种选择。百分位区间具有这一性质。

::: proposition prop:boot-percentile-invariance (百分位区间保持单调变换)
设$m$是严格递增函数，用$m(\hat\theta)$估计$\varphi = m(\theta)$。若$\varphi$的百分位区间使用同一次重采样的重复值$m(\hat\theta_1^*), \dots, m(\hat\theta_B^*)$，则该区间为$\big[ m(q_{\alpha/2}^*), \; m(q_{1-\alpha/2}^*) \big]$。
:::

::: proof
由于$m$是严格递增的，$\hat\theta_a^* < \hat\theta_b^*$当且仅当$m(\hat\theta_a^*) < m(\hat\theta_b^*)$。因此，将值$m(\hat\theta_b^*)$排序后，它们按$\hat\theta_b^*$的顺序排列，新顺序中的第$k$个值是旧顺序中第$k$个值的$m$。取$k = \lceil \frac\alpha2 B \rceil$和$k = \lceil (1 - \frac\alpha2) B \rceil$。
:::

::: lean prop:boot-percentile-invariance
:::

正态区间和基本区间不具备这一性质，因为除非$m$是仿射变换，否则$m(2\hat\theta - q) \ne 2m(\hat\theta) - m(q)$。bootstrap-t 区间也不具备这一性质（[@efron2016, 第11.2节]）。这一性质解释了百分位区间何时有效。假设某个严格递增的$m$使$m(\hat\theta) - m(\theta)$及其 bootstrap 复制$m(\hat\theta^*) - m(\hat\theta)$都服从均值为0、方差相同的正态分布，那么$m(\theta)$的百分位区间是正确的，$\theta$的对应区间也是正确的。我们无需知道$m$。

## 覆盖

一个 bootstrap 区间（@def:cint-coverage）的覆盖概率只是近似等于其置信水平。一个模拟展示了这种近似有多好。@fig:boot-coverage从均值为 1 的指数分布（这是一种偏态分布）中抽取样本，并统计每个 95% 区间包含 1 的比例。

::: figure fig:boot-coverage {fig=p2-boot-coverage width=0.68}
三种指数分布均值的 95% bootstrap 区间，其覆盖情况随样本量$n$变化；每个样本量下抽取 1000 个样本，且每个样本重抽样$n$和$B = 1000$次。每个点的蒙特卡洛标准误差约为0.007。
:::

当$n = 5$时，百分位区间覆盖了78%的样本，基本区间覆盖了76%。bootstrap-t 区间覆盖了93%，并且对每一个$n$都保持在95%附近。三种方法都随着$n$的增大而改善。Efron和Hastie描述了一种对百分位区间的改进，即 BCa 区间（“bias-corrected and accelerated”，偏倚校正与加速）。它用两个从数据中估计出的常数来平移和拉伸百分位水平，覆盖误差的阶为$\frac1n$，而不是$\frac{1}{\sqrt n}$[@efron2016，第11.4节]。

::: pitfall pit:boot-small-n (小样本的 bootstrap 区间)
由五个或十个观测值得到的 bootstrap 区间，其覆盖概率可能远低于名义水平。bootstrap 分布描述数据，而偏态分布的小样本很少包含其长尾部分。报告所用方法、$B$和样本量，不要将十个点的百分位区间当作95%的结论来读。
:::

::: check chk:boot-intervals
1. 当$B = 1000$和$\alpha = 0.1$时，按递增顺序排列的重抽样值中，哪些给出百分位区间？
2. 标准差的百分位区间是 $[2, 5]$。从相同的重采样中，方差的百分位区间是什么？
3. 对于$\hat\theta = 10$、$q_{0.025}^* = 8$和$q_{0.975}^* = 15$，求基本区间。
:::
