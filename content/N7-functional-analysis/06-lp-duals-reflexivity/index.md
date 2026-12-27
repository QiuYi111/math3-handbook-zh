---
title: $L^p$空间的对偶与自反性
---

设$f(t) = 1 - 2t$在$[0, 1]$上，将其看作$L^3[0, 1]$中的向量。在满足$\lVert g \rVert_{3/2} \le 1$的函数$g$中，哪一个使$\int_0^1 f g$最大？Hölder不等式给出该积分的上界$\lVert f \rVert_3 = 4^{-1/3} \approx 0.630$。取$g = \operatorname{sgn} f$得$\int |f| = \frac12$，取$g = (\frac52)^{2/3} f$得约$0.614$。函数$g = 4^{2/3} (1 - 2t) |1 - 2t|$达到这个界。@fig:refl-opening展示了这一点。

::: figure fig:refl-opening {fig=n7-refl-opening width=0.95}
左：函数$f(t) = 1 - 2t$，达到Hölder不等式上界的函数$g = 4^{2/3} f |f|$，以及以虚线表示的$f$的符号函数。右：乘积$f g$和$f \operatorname{sgn} f = |f|$。它们的积分分别为$4^{-1/3} \approx 0.630$和$\frac12$。
:::

因此，对每个$f \ne 0$，在$L^3$中都有范数为$1$的泛函$h \mapsto \int h g$，它在$f / \lVert f \rVert_3$处达到范数。本章证明其逆命题：每个$L^p$上的有界泛函，若满足$1 < p < \infty$，都具有$h \mapsto \int h g$的形式，其中$g \in L^q$。对$p = 1$和$\sigma$-有限测度，同样的结论成立；但$p = \infty$时不成立。于是，当$1 < p < \infty$时，$L^p$空间是自反的：其到双对偶空间的典范嵌入是满射。本章后半部分研究自反空间。一致凸性蕴含自反性；在自反空间中，每个泛函都达到其范数。

## 目标

学完本章后，你可以：

- 找出使范数达到$L^p$中向量范数的$L^q$中的函数，并计算$L^p$上泛函的范数；
- 证明对$1 < p < \infty$，由Radon-Nikodym定理可知，$L^p$的对偶是$L^q$；对$\sigma$-有限测度，$L^1$的对偶是$L^\infty$。
- 证明$L^\infty[0, 1]$的对偶大于$L^1[0, 1]$。
- 决定哪些经典空间是反射的，并证明$\ell^1$、$c_0$、$\ell^\infty$、$L^1[0, 1]$和$C[0, 1]$不是反射的。
- 证明一个一致凸空间是反射的，并计算平面中$\ell^p$的凸模；
- 将反射性传递到闭子空间、商空间、对偶空间和同构空间；
- 寻找不取得范数的泛函，以及一个没有最近点的闭子空间。

## 先决条件

从N6你需要知道$L^p(\mu)$（@def:lsp-space）的空间，霍尔德不等式及其等号成立的情况（@thm:lsp-holder），@thm:lsp-dense类的稠密性，以及雷东-尼科迪姆定理（@thm:radn-radon-nikodym）。从第一章你需要知道一致凸性与克兰斯顿定理（@def:bsp-uniformly-convex，@prop:bsp-clarkson），商空间（@def:bsp-quotient-norm）和同构（@def:bsp-isomorphism）。从第三章你需要知道对偶空间，以及$c_0$、$\ell^1$和$\ell^p$的对偶空间（@def:bop-dual、@thm:bop-dual-ell1、@thm:bop-dual-ellp）。从第四章你需要知道范数化泛函（@thm:hahn-norming）、二重对偶空间（@def:hahn-bidual）和巴拿赫极限（@def:hahn-banach-limit）。

标量是实数。一个测度$\mu$定义在可测空间$(\Omega, \mathcal{A})$上，且$p$与$q$为共轭指数，满足$\frac1p + \frac1q = 1$，其中$q = \infty$对$p = 1$成立。
