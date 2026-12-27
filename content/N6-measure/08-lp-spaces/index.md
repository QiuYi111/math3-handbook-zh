---
title: $L^p$空间
---

一个函数有多大？画出$f = 2$在$[0, \frac14]$上，以及$f = 1$在$(\frac14, 1]$上，如@fig:lsp-opening所示。$|f|$下方的面积是$\frac54$。$f^2$下方的面积是$\frac74$，这是能量的一种度量，其平方根是$\sqrt{7/4} \approx 1.32$。$f$的高度是$2$。每个数值以各自的方式衡量$f$的大小，并给出两个函数之间的距离。

::: figure fig:lsp-opening {fig=n6-lsp-opening width=0.95}
一个函数$f$在$[0, 1]$上的三种大小。左图：$|f|$下方的面积是$\lVert f \rVert_1 = 1.25$。中图：$f^2$下方的面积是$\frac74$，且$\lVert f \rVert_2 = \sqrt{7/4} \approx 1.32$。右图：高度是$\lVert f \rVert_\infty = 2$。
:::

本章研究函数空间$L^p$，其中每一类都有有限的大小。大小$\lVert f \rVert_p$对$1 \le p \le \infty$有定义（@sec:lsp-norms）。Young、Hölder 和 Minkowski 不等式使它成为范数（@sec:lsp-holder）。有了这个范数，每个$L^p$都是完备的（@sec:lsp-complete）；对$p < \infty$，简单函数在其中稠密，而阶梯函数和连续函数在$L^p(\mathbb{R}^n)$中稠密（@sec:lsp-dense）。函数有多种收敛方式，@sec:lsp-modes比较了它们。与狭窄的凸起作卷积可以平滑函数，并且在$L^p$中改变很小（@sec:lsp-convolution）。空间$L^2$有内积，其中每个点在任意闭凸集里都有最近点（@sec:lsp-hilbert）。@sec:lsp-compact说明了$L^p$的哪些集合是紧的，最后一节用 P1 的语言解读本章（@sec:lsp-link-p1）。

## 目标

学完本章后，你可以：

- 求函数的$L^p$范数，判断它对哪些$p$属于$L^p$，并比较不同$p$下的空间$L^p$；
- 证明 Young 不等式、Hölder 不等式、Minkowski 不等式和 Jensen 不等式，并用它们估计积分；
- 证明$L^p$是完备的，当$p < \infty$时简单函数在其中稠密，并且阶梯函数和连续函数在$L^p(\mathbb{R}^n)$中稠密；
- 几乎处处收敛、依测度收敛和在$L^p$中收敛互不蕴含，每种收敛类型对另一种都存在反例。
- 用磨光子对函数进行光滑化，并求闭凸集$L^2$的最近点；
- 用柯尔莫哥洛夫–里斯定理检验$L^p(\mathbb{R}^n)$中集合的紧性。

## 预备知识

从第2章到第4章，你需要测度、正则性和阶梯函数（@def:salg-measure、@thm:salg-continuity、@thm:omeas-regularity、@thm:mfn-simple-approx）。从第5章，你需要积分及其法则（@def:lint-integrable、@prop:lint-zero-ae、@prop:lint-finite-ae、@prop:lint-markov、@prop:lint-translation）。从第6章，你需要收敛定理（@thm:mct-monotone、@thm:mct-dominated、@prop:mct-borel-cantelli）；从第7章，你需要托内利定理和卷积（@thm:fub-tonelli、@def:fub-convolution）。从N3，你需要赋范空间、完备性和紧致性（@def:nsp-normed-space、@def:nsp-banach-space、@cor:cpt-closed-totally-bounded、@thm:asc-arzela-ascoli）。从A1，你需要内积（@def:inner-product-space）。
