---
title: 补充阅读
---

## 历史

Prony 在1795年一篇关于气体和蒸气膨胀的论文中发表了他的方法 [@prony1795]。Donoho 和 Stark 在1989年证明，稀疏信号可以从残缺的频率中恢复 [@donohostark1989]。这个领域在2005年前后的几篇论文中形成了现在的样子。Candès、Romberg 和 Tao 从随机频率中恢复了信号 [@candesrombergtao2006]，Candès 和 Tao 引入了受限等距常数 [@candestao2005]，Donoho 为这个领域取了名字 [@donoho2006]。Cohen、Dahmen 和 DeVore 研究了一般情况下的零空间性质 [@cohendahmendevore2009】。@sec:cpsr-stable中的简短证明来自 Candès 2008年的笔记 [@candes2008]。用网证明随机矩阵的证明来自 Baraniuk、Davenport、DeVore 和 Wakin [@baraniuk2008]。Achlioptas 在2003年证明了随机符号的界，用于随机投影 [@achlioptas2003]。

Rudelson 和 Vershynin 研究了傅里叶矩阵的随机行 [@rudelsonvershynin2008]。Blumensath 和 Davies 分析了迭代硬阈值法 [@blumensathdavies2009]。Donoho 和 Tanner 把实验中的边界与随机多面体的几何做了比较 [@donohotanner2009]。Lustig、Donoho 和 Pauly 把这种方法带到了磁共振扫描仪上 [@lustig2007]。

## 延伸阅读

零空间性质和等距常数也有小秩矩阵、非零元成块的向量、以及只保留乘积符号的数据的版本。在这些情形中，都是随机测量与一个凸问题配合起作用。拓展部分介绍了第一种情形。

## 其他书籍

@foucartrauhut2013详尽地论述了该主题，并附有完整证明。其第四章讨论零空间性质，第六章讨论等距常数，第九章讨论随机矩阵，第十章讨论下界，第十二章讨论随机频率。

Mathlib 有一些工具 [@mathlib2026】。网是`Metric.IsCover`，球的体积是`EuclideanSpace.volume_ball`。正态变量的矩母函数是`ProbabilityTheory.mgf_gaussianReal`。和的尾界在`ProbabilityTheory.HasSubgaussianMGF.measure_sum_ge_le_of_iIndepFun`中，而`Nat.choose_le_pow_div`是我们对$\binom Ns$的界的证明的第一步。我们在 Mathlib 中没有找到零空间性质，也没有找到受限等距常数。
