---
title: 不确定性原理
---

高斯函数$e^{-\pi a x^2}$的变换是$a^{-1/2} e^{-\pi \xi^2 / a}$。当$a = 4$时，函数窄，变换宽。当$a = \frac14$时，函数宽，变换窄（@fig:uncp-opening）。函数在半高处的宽度是$2 \sqrt{\ln 2 / (\pi a)}$，变换的半高宽度是$2 \sqrt{a \ln 2 / \pi}$。对每个$a$，乘积都是$\frac{4 \ln 2}{\pi} = 0.8825$。

::: figure fig:uncp-opening {fig=n8-uncp-opening width=0.95}
左：当$a = \frac14, 1, 4$时的高斯函数$e^{-\pi a x^2}$。右：它们的变换，高度为$2, 1, \frac12$。圆点标出各高度的一半。
:::

本章说明没有任何函数能逃脱这种交换关系。其结果是不确定性原理，每种原理都有自己的宽度度量标准。海森堡不等式使用方差，哈代定理使用高斯界，帕莱-维纳定理使用支撑集。在有限循环群上，我们统计函数在哪些点上不等于$0$。最后一节描述了一个同时在时域和频域中的函数，采用滑动窗口方式。

## 目标

学完本章后，你可以：

- 计算函数及其变换的分散度，并将它们的乘积与$\frac{1}{4\pi}$比较；
- 证明在$L^2(\mathbb{R})$上的海森堡不等式，并找出所有等号成立的函数。
- 将不等式解释为谐振子的最低本征值；
- 用扇形区域上的最大原理证明哈代定理。
- 通过其延拓到$\mathbb{C}$的增长性来识别带限函数；
- 限定函数在$\mathbb{Z}/N\mathbb{Z}$上的支撑及其变换的支撑。
- 计算短时傅里叶变换并读取频谱图。

## 先决条件

从第5章你需要高斯函数的变换（@thm:ftr-gaussian）、平移与缩放的规则（@prop:ftr-rules）和反演（@thm:ftr-inversion）。从第6章你需要普朗歇尔定理（@thm:plch-plancherel）和埃尔米特函数（@def:plch-hermite）。11.5节延续7.6节关于带限函数的内容（@def:psum-band-limited）。从N5你需要整函数（@def:hol-entire）、恒等定理（@thm:cif-identity）、刘维尔定理（@thm:cif-liouville）和最大模原理（@cor:cif-maximum-boundary）。从N6你需要控制收敛定理（@thm:mct-dominated）、富比尼定理（@thm:fub-fubini）和绝对连续函数（@def:ldiff-absolutely-continuous）。11.6节使用$\mathbb{Z}/N\mathbb{Z}$上的变换（@def:fagr-fourier），并对此加以回顾。

如前所述，$\hat f(\xi) = \int f(x) e^{-2\pi i x \xi} \, dx$和$\langle f, g \rangle = \int \overline{f} g$。对于$f \in L^2(\mathbb{R})$，我们也写$\hat f$表示其傅里叶-普朗歇尔变换$\mathcal{F} f$（@def:plch-transform-l2）。$L^2(\mathbb{R})$的范数为$\lVert \cdot \rVert$，无下标。对于不在$L^2(\mathbb{R})$中的函数$g$，我们记为$\lVert g \rVert = \infty$。我们把函数$x \mapsto x f(x)$和$\xi \mapsto \xi \hat f(\xi)$记作$xf$和$\xi \hat f$。
