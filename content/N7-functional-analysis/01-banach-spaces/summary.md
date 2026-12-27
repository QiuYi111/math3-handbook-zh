---
title: 本章小结
---

- 首先介绍的空间是$C[0, 1]$（上确界范数）、序列空间$\ell^p$（$1 \le p \le \infty$），以及$\ell^\infty$的子空间$c$、$c_0$和$c_{00}$（@sec:bsp-examples）。当$p < q$时，$\ell^p \subseteq \ell^q$，且每个包含关系都是严格的（@ex:bsp-inclusions）。在$\ell^p$中计算有限序列的范数时，先用最大项缩放（@alg:bsp-pnorm）。
- 赋范空间完备，当且仅当每个绝对收敛级数都收敛。用这个判别法可知，$\ell^p$是完备的，且$c_0$和$c$是$\ell^\infty$（@thm:bsp-ellp-complete）中的闭集。每个赋范空间都有完备化，且在等距同构意义下唯一（@thm:bsp-completion）。多项式空间在上确界范数下的完备化是$C[0, 1]$。
- 在有限维空间中，所有范数都等价，每个线性映射都有界。在无限维空间中，由Riesz引理，单位球不是紧的；并且巴拿赫空间没有可数的哈默尔基（@sec:bsp-finite-dim）。
- $x + M$的商范数是$x$到闭子空间$M$的距离（@def:bsp-quotient-norm）。如果$X$是巴拿赫空间，那么$X/M$也是（@thm:bsp-quotient-banach）。有限余维的闭子空间有补空间（@def:bsp-complemented，@prop:bsp-finite-codim）。@alg:bsp-quotient在$\mathbb{R}^n$中求模一条直线的商范数。
- 在严格凸空间中，单位球面不含线段；在一致凸空间中，相距较远的两点的中点深在球内（@def:bsp-uniformly-convex）。$\ell^1$、$\ell^\infty$、$c_0$、$C[0, 1]$和$L^1[0, 1]$都不是严格凸的（@prop:bsp-not-strictly-convex）。由克拉克森不等式，当$1 < p < \infty$时，$L^p$是一致凸的（@prop:bsp-clarkson）。在一致凸的巴拿赫空间中，每个点在闭凸集内都有唯一的最近点（@thm:bsp-nearest-point）。
- 当$p < \infty$时，$\ell^p$、$c_0$和$C[0, 1]$是可分的，而$\ell^\infty$和$L^\infty[0, 1]$不是（@prop:bsp-ellinfty-nonseparable）。Faber-Schauder系的帽函数构成$C[0, 1]$的Schauder基，其系数来自二进点处的取值（@thm:bsp-faber-schauder，@alg:bsp-faber）。有Schauder基的空间是可分的（@thm:bsp-basis-separable）。Enflo 的空间表明逆命题不成立。
- 范数空间的同构是双向有界的线性双射（@def:bsp-isomorphism）。空间$c$和$c_0$是同构的，但不是等距的：$c$的单位球有极值点，而$c_0$的单位球没有（@prop:bsp-c-c0）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $c$ | 收敛实数列的空间，配备上确界范数 | @sec:bsp-examples |
| $c_0$ | 趋于0的实数序列空间，配备上确界范数 | @sec:bsp-examples |
| $c_{00}$ | 只有有限多个非零项的实数列空间 | @sec:bsp-examples |
| $X/M$ | 一个赋范空间$X$对一个闭子空间$M$的商空间，配备商范数 | @sec:bsp-quotient |
| $L_n f$ | 连接点 $(m/2^n, f(m/2^n))$ 的折线，$f$ 的费伯-沙乌德插值函数第 $n$ 层 | @sec:bsp-bases |
