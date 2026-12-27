---
title: 带限函数的空间
---

麦克风的电压包含高于$\frac F2$的频率成分，采样会把它们折叠进频带。是在采样前把这些成分去掉好，还是让它们折叠、祈祷结果好？希尔伯特空间的几何给出了确切答案。

## 一个正交归一系

设$\mathcal{B}_F$是所有在$[-\frac F2, \frac F2]$范围内带限的$f \in L^2(\mathbb{R})$的集合。我们总取它们的连续形式。由普朗歇尔定理，$\mathcal{B}_F$变成$L^2(\mathbb{R})$中所有在$J = [-\frac F2, \frac F2]$之外为$0$的函数构成的空间。这个空间是闭的，所以$\mathcal{B}_F$是$L^2(\mathbb{R})$的闭子空间。

::: theorem thm:smpl-orthonormal (平移后的sinc函数构成的正交归一系) {lean="none: Mathlib has no Paley-Wiener space B_F of band-limited functions, so the complete orthonormal system of moved sinc functions has no statement there"}
函数$\varphi_n(t) = \sqrt F \operatorname{sinc}(Ft - n)$（$n \in \mathbb{Z}$）构成$\mathcal{B}_F$的一个完备正交归一系。对$f \in \mathcal{B}_F$，系数就是样本：
$$ \langle \varphi_n, f \rangle = \frac{1}{\sqrt F}\, f(n/F) . $$ {#eq:smpl-coefficient}
:::

::: proof
$\varphi_n$的反变换是$F^{-1/2}\, e^{-2\pi i n\xi/F}\, \mathbf{1}_J(\xi)$，由指数函数在$J$上的积分得到。所以这个函数是$\hat\varphi_n$。令$\xi = \frac{F\omega}{2\pi}$，函数$\hat\varphi_n$就变成$[-\pi, \pi]$上的系统$e^{-in\omega}$，只差因子$F^{-1/2}$，而$d\xi$变成$\frac{F}{2\pi} d\omega$。这个系统对测度$\frac{1}{2\pi} d\omega$（@thm:hilb-trig-complete）是完备正交归一的。所以$\hat\varphi_n$是$L^2(J)$的完备正交归一系。由@thm:plch-plancherel，变换保持内积，并把$\mathcal{B}_F$映到$L^2(J)$上，所以$\varphi_n$是$\mathcal{B}_F$的完备正交归一系之一。系数$\langle \varphi_n, f \rangle$为$F^{-1/2} \int_J \hat f(\xi)\, e^{2\pi i n \xi/F} \, d\xi$，由@eq:psum-band-inverse，它就是$F^{-1/2} f(\frac nF)$。
:::

所以样本是$f$在一组正交归一系中的坐标。它们彼此独立：每个平方和有限的序列，都恰好是$\mathcal{B}_F$中一个函数的样本序列。

## 理想滤波器

::: definition def:smpl-prefilter (采样前的理想滤波器) {lean="none: Mathlib has the Fourier transform on L^2 as an isometry, but the band projection P_F needs a cut off by an indicator inside L^2 between two transforms, which the Lean files do not define"}
设$P_F$是把$f \in L^2(\mathbb{R})$映到变换为$\hat f(\xi)\, \mathbf{1}_{[-F/2, F/2]}(\xi)$的函数的映射。在采样率$F$下采样前使用、用来去掉或减弱高于$\frac F2$的频率的滤波器叫**抗混叠滤波器**，$P_F$是其中的理想滤波器。
:::

::: proposition prop:smpl-prefilter (最佳逼近，以及折叠的代价) {lean="none: the best approximation and the folding error need the band projection P_F of def:smpl-prefilter with the Plancherel theorem on L^2, which the Lean files do not state"}
设 $f \in L^2(\mathbb{R})$。

1. 对每个$g \in \mathcal{B}_F$，有$\lVert f - g \rVert^2 = \lVert f - P_F f \rVert^2 + \lVert P_F f - g \rVert^2$。所以$P_F f$是$\mathcal{B}_F$中离$f$最近的唯一函数。它的误差平方为$\int_{|\xi| > F/2} |\hat f(\xi)|^2 \, d\xi$，即带外的能量。
2. 又设$f$连续，且$\sum_n |f(\frac nF)|^2 < \infty$。则级数$Sf(t) = \sum_n f(\frac nF) \operatorname{sinc}(Ft - n)$在$L^2(\mathbb{R})$中收敛到$\mathcal{B}_F$中的一个函数，它与$f$有相同的样本，并且
$$ \lVert f - Sf \rVert^2 = \lVert f - P_F f \rVert^2 + \frac1F \sum_n \Big| f(n/F) - P_F f(n/F) \Big|^2 . $$ {#eq:smpl-alias-cost}
:::

::: proof
第一部分中，$f - P_F f$的变换在$J$上为$0$，$P_F f - g$的变换在$J$之外为$0$。所以这两个函数正交，勾股定理给出该等式。误差公式来自普朗歇尔定理。

第二部分，$Sf = \sum_n F^{-1/2} f(\frac nF)\, \varphi_n$。由@thm:smpl-orthonormal，该级数收敛到$\mathcal{B}_F$中的一个函数，而@eq:smpl-coefficient表明它的样本是$f(\frac nF)$。对$g = Sf$用第一部分。函数$P_F f - Sf$属于$\mathcal{B}_F$，它的样本是$P_F f(\frac nF) - f(\frac nF)$。由@eq:psum-sampling-energy，$\lVert P_F f - Sf \rVert^2$等于它们大小平方和的$\frac1F$倍。
:::

所以不用理想滤波器时，采样在$L^2$中的表现不会更好。只有当被去掉部分的样本$f - P_F f$全为$0$时，两者才一样好。式@eq:smpl-alias-cost中的第二项就是折叠的代价。

::: example ex:smpl-prefilter (一个慢波和一个快波)
设$f = p + h$，其中$p(t) = e^{-\pi t^2/9} \cos(0.6 \pi t)$，$h(t) = \frac12 e^{-\pi t^2/9} \cos(3.2 \pi t)$。第一部分频率在$0.3$附近，第二部分在$1.6$附近。采样率取$F = 2$时，滤波器保留$p$、去掉$h$，误差低于$0.0001$，所以最佳误差为$\lVert h \rVert$。

不加滤波器时，$h$从$1.6$处折叠到$2 - 1.6 = 0.4$处。折叠部分的能量和$h$一样大，且与它正交。所以误差平方为$2 \lVert h \rVert^2$。在@fig:smpl-prefilter中，虚线经过$f$的所有样本，是较差的那条。
:::

::: figure fig:smpl-prefilter {fig=c6-smpl-prefilter width=0.95}
(a) @ex:smpl-prefilter的函数$f$（细线），经理想滤波后的函数$P_F f$（实线），以及由$f$的样点构造的函数$Sf$（虚线）。(b) 误差$f - P_F f$（实线）和$f - Sf$（虚线）。
:::

没有实际器件恰好在$\frac F2$处切断。真实滤波器在一段频带宽度内，增益从$1$降到一个小值。音频CD的采样率为$\frac F2 = 22050$赫兹，人耳大约能听到$20000$赫兹。两者之间$2050$赫兹的余量正是用于这种渐变。

::: check chk:smpl-space
1. 计算 $\int \operatorname{sinc}(t) \operatorname{sinc}(t - 3) \, dt$ 和 $\int \operatorname{sinc}(2t)^2 \, dt$。
2. 设$f \in L^2(\mathbb{R})$连续，在$[-\frac F2, \frac F2]$上满足$\hat f = 0$，且所有样本都为$0$。$P_F f$和$Sf$各是什么？
:::
