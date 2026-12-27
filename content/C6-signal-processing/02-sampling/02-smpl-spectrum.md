---
title: 样品的光谱
---

一个单音折合成一个单音。声音是由许多音调组成的混合体，由其傅里叶变换$\hat f(\xi) = \int f(t)\, e^{-2\pi i t \xi} \, dt$描述，其中$t$以秒为单位，$\xi$以赫兹为单位。样本保留了$\hat f$的哪些信息？

设$f(t) = e^{-\pi t^2}$，它等于自身的变换。以每秒取两个样本，因此$x[n] = e^{-\pi n^2/4}$。所有样本的总和为$1 + 2(e^{-\pi/4} + e^{-\pi} + e^{-9\pi/4} + \cdots) = 2.0000139$。这近似于$2 \hat f(0) = 2$。其余部分为$2(\hat f(2) + \hat f(-2)) = 4 e^{-4\pi} = 0.0000139$。因此，样本会将$\hat f(0)$与速率的其他倍数处的$\hat f$值混合。

## 光谱的副本

对于信号$x$，我们写作$\hat x(\omega) = \sum_n x[n]\, e^{-in\omega}$，它是周期为$2\pi$的函数。数字$x[n]$属于时间$\frac nF$，因此波形$e^{2\pi i \xi t}$有采样$e^{in\omega}$，其采样间隔为$\omega = \frac{2\pi \xi}{F}$。折叠频率$\xi = \frac F2$属于$\omega = \pi$。

::: theorem thm:smpl-spectrum (样本的谱) {lean="none: Mathlib has the Poisson summation formula, but not the version for the samples of f with the given decay of f and its transform, nor the second part for band-limited functions"}
设 $F > 0$ 和 $x[n] = f(\frac nF)$。

1. 设$f$连续，且$|f(t)|$与$|\hat f(t)|$在某个$C, \eta > 0$及所有实数$t$处均不超过$C(1 + |t|)^{-1-\eta}$。则对每一个实数$\omega$
$$ \hat x(\omega) = F \sum_k \hat f\Big( \frac{F\omega}{2\pi} + kF \Big) , $$ {#eq:smpl-spectrum}
且两个级数都绝对收敛。
2. 设$f$在$[-\frac W2, \frac W2]$内带限，且满足$W \le F$，并取$f$为连续函数。则$\sum_n |x[n]|^2$为有限值，级数$\hat x$在$L^2$的一个周期内收敛，且@eq:smpl-spectrum对几乎每一个$\omega$成立。对几乎每一个$\omega \in [-\pi, \pi]$，其表达式为$\hat x(\omega) = F \hat f(\frac{F\omega}{2\pi})$。
:::

::: proof
第1部分的衰减是假设@thm:psum-poisson。因此，@cor:psum-aliasing适用，其中速率$F$代替$W$。将$\xi = \frac{F\omega}{2\pi}$代入其方程@eq:psum-folding，并乘以$F$。

第二部分中，$f$也受限于$[-\frac F2, \frac F2]$。方程@eq:psum-sampling-energy和@eq:psum-band-series，其中将$F$代入$W$，说明了$\sum_n |x[n]|^2 = F \int |f|^2$以及在$L^2[-\frac F2, \frac F2]$中的$\hat f(\xi) = \frac1F \sum_n x[n]\, e^{-2\pi i n\xi/F}$。这是最后一个结论。对于这个区间内的几乎每一个$\xi$，每一个满足$k \ne 0$的$\hat f(\xi + kF)$都是$0$。因此，对于几乎每一个$\omega \in [-\pi, \pi]$，@eq:smpl-spectrum成立，且其两边都具有周期$2\pi$。
:::

将$\hat f$的图像进行平移，得到所有$F$的倍数的平移副本，并将这些副本相加。@fig:smpl-copies显示了一个频谱的两种速率。

::: figure fig:smpl-copies {fig=c6-smpl-copies width=0.95}
一个谱的副本是$0$用于$|\xi| \ge 1$。（a）在速率$2.6$时，这些副本彼此分离，位于虚线之间的带状区域$\pm\frac F2$内仅包含阴影部分，且无其他内容。（b）在速率$1.5$时，这些副本发生重叠。样本只能感知到叠加后的总和，以虚线表示。
:::

(a) 图展示了采样定理的基本思想。如果$f$的带宽限制在$[-\frac W2, \frac W2]$和$F \ge W$之间，则这些副本不会重叠。用一个矩形框截取中间的副本，该矩形框在$[-\frac F2, \frac F2]$和$0$之外为$\frac1F$。该矩形框是$\operatorname{sinc}(Ft)$经$\operatorname{sinc}(u) = \frac{\sin \pi u}{\pi u}$变换得到的，从而得到$f(t) = \sum_n x[n] \operatorname{sinc}(Ft - n)$的@thm:psum-sampling级数。最小可能的$W$即为$f$的奈奎斯特速率。

在（b）图中，盒子截取了错误的谱。该级数给出了一个具有相同采样点的另一函数。对于第1部分中的$f$，@cor:psum-aliasing在每一个$t$上通过$2 \int_{|\xi| > F/2} |\hat f(\xi)| \, d\xi$来限制其与$f$的距离。

::: remark rem:smpl-l2
一个在$L^2(\mathbb{R})$中的函数只在零测集上确定，因此谈它的样本没有意义。连续函数有样本，但样本值可能过大。在每个整数$n$处放一个高为$1$、宽为$2^{-|n|}$的三角形。所得级数连续，属于$L^2(\mathbb{R})$，且以速率$1$采样时所有样本都是$1$。因此级数$\hat x$对任何$\omega$都不收敛。第二部分排除了这类函数。
:::

::: check chk:smpl-spectrum
1. 一个谱在$[-3000, 3000]$赫兹之外为$0$。采样率为$5000$赫兹。在频带$[-2500, 2500]$的哪一部分，各个副本之和可能出错？
2. 对$f(t) = e^{-\pi t^2}$使用@thm:smpl-spectrum，取$\omega = \pi$和$F = 1$。你得到哪个恒等式？共同值四舍五入到小数点后四位是多少？
:::
