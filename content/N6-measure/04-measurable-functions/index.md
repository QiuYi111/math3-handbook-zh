---
title: 可测函数
---

第一章中勒贝格的想法是切割函数的值域，而不是定义域。把$f \ge 0$的高度切成高为$2^{-n}$的薄层，再把$f$的每个值向下取整到所在薄层的底部。所得结果是一个位于$f$图像下方的阶梯函数$\varphi_n$，如@fig:mfn-opening所示，它在形如$\{a \le f < b\}$的集合上取同一个值。要给这个阶梯函数赋予面积，我们必须测量这些集合。若对函数而言，集合$\{f > t\}$都可测，则称该函数为可测函数，本章讨论的就是这类函数。

::: figure fig:mfn-opening {fig=n6-mfn-opening width=0.95}
函数$f(x) = 1 + \sin(3x)/2 + x/4$定义在$[0, 3]$上；从左到右，其图像下方依次是阶梯函数$\varphi_1$、$\varphi_2$和$\varphi_3$。阶梯函数$\varphi_n$把$f$的每个值向下取整到$2^{-n}$的倍数。阶梯函数$\varphi_n$的每一级对应一个集合$\{k 2^{-n} \le f < (k + 1) 2^{-n}\}$，这个集合可以是若干区间的并。
:::

可测映射把可测集的原像映为可测集；对实值函数，只需检验集合$\{f > t\}$（@sec:mfn-measurable）就够了。可测函数的和、积以及逐点极限都可测，所以取极限不会离开可测函数类（@sec:mfn-operations）。每个可测函数$f \ge 0$都是递增简单函数序列的极限，即图中的阶梯函数（@sec:mfn-simple）。在零测集上作修改不影响可测性，完备测度使这一点很容易成立（@sec:mfn-ae）。接着两个定理表明，可测函数几乎和最好的函数一样好：逐点收敛几乎一致（@sec:mfn-egorov），可测函数几乎连续（@sec:mfn-lusin）。最后，可测映射把测度变成新测度，即像测度（@sec:mfn-image）。在概率论中，这就是随机变量的分布（@sec:mfn-link-p1）。

## 目标

学完本章后，你可以：

- 用集合$\{f > t\}$检验函数是否可测，并证明连续函数和单调函数是博雷尔可测的；
- 证明可测函数的和、积、上确界以及逐点极限仍是可测函数。
- 把简单函数写成标准形式，并为可测函数$f \ge 0$构造递增的阶梯函数；
- 说明在测度完备时，为什么在零测集上作修改后函数仍可测；
- 叙述并证明叶戈罗夫定理和卢津定理，并给出假设不成立的例子；
- 计算一个测度在映射下的像，以及分布函数 $t \mapsto \mu\{|f| > t\}$。

## 预备知识

从第 2 章你需要：σ-代数（@def:salg-sigma-algebra）、生成的 σ-代数（@def:salg-generated）、博雷尔集及其生成元（@def:salg-borel、@prop:salg-borel-generators）、测度及其连续性（@def:salg-measure、@thm:salg-continuity）、零测集与完备测度（@def:salg-null-set、@def:salg-complete）。从第 3 章你需要：勒贝格测度（@def:omeas-lebesgue-measure）及其正则性（@thm:omeas-regularity、@cor:omeas-borel-modulo-null）。从 N1 你需要：一致收敛（@def:uniform-convergence）和序列的上极限（@def:limsup）。从 G1 你需要：蒂策延拓定理（@thm:ury-tietze-unbounded）。
