---
title: 本章小结
---

- 一个温和分布是$\mathcal{S}(\mathbb{R}^n)$上的线性泛函，且受一个$q_N$（@def:tdis-tempered）的界控制。具有多项式界的函数、测度和$\operatorname{pv} \frac1x$都是例子（@prop:tdis-examples），而$e^x$不是。
- 导数、乘积和平移作用于测试函数（@prop:tdis-operations），而$T * \varphi$是一个温和增长的函数（@prop:tdis-convolution-smooth）。
- 变换$\hat T(\varphi) = T(\hat \varphi)$与$L^1$和$L^2$上的变换一致（@prop:tdis-agreement）。它是$\mathcal{S}'(\mathbb{R}^n)$上的弱*同胚（@thm:tdis-isomorphism），也是$L^2$上的酉变换（@thm:tdis-l2-restriction）。
- $\hat \delta_a = e^{-2\pi i a \cdot \xi}$ 和 $\hat 1 = \delta$（@prop:tdis-delta-transform），以及 $\widehat{\operatorname{sgn}} = \frac{1}{\pi i} \operatorname{pv} \frac1\xi$（@prop:tdis-principal-value）。
- 梳状函数$L$的变换为$\frac{1}{\operatorname{vol}(L)} \delta_{L^*}$（@thm:tdis-comb）。周期分布是具有多项式增长系数的傅里叶级数（@prop:tdis-periodic）。
- $H^s(\mathbb{R}^n)$由权重$(1 + |\xi|^2)^s$定义。它恰好当$s < -\frac n2$时包含$\delta$（@prop:tdis-delta-sobolev），而其元素恰为满足$s > \frac n2 + k$的$C^k$（@thm:tdis-sobolev-embedding）。
- 除以$P(\xi)$可得基本解，例如$\frac{e^{-|x|}}{4\pi|x|}$是$1 - \Delta$在$\mathbb{R}^3$上的基本解（@prop:tdis-helmholtz）。每个温和分布都是某个多项式增长的连续函数的导数（@thm:tdis-structure）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\mathcal{S}'(\mathbb{R}^n)$ | 温和分布的空间 | @sec:tdis-definition |
| $q_N$ | 到$N$为止的施瓦茨半范数之和 | @sec:tdis-definition |
| $T * \varphi$ | 与一个施瓦茨函数的卷积 | @sec:tdis-operations |
| $\hat T$ | $T$的傅里叶变换 | @sec:tdis-fourier |
| $\delta_L$ | 格$L$的狄拉克梳状函数 | @sec:tdis-comb |
| $c_n(T)$ | 周期分布的傅里叶系数 | @sec:tdis-comb |
| $H^s(\mathbb{R}^n)$ | $s$阶索伯列夫空间 | @sec:tdis-sobolev |
