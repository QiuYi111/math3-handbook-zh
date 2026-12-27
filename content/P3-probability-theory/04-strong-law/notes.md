---
title: 补充阅读
---

## 历史

埃米尔·博雷尔于 1909 年证明了公平硬币的强大数律，其形式是：几乎每个数中每个二进制数字的频率为$\frac12$[@borel1909]。弗朗切斯科·保罗·坎泰利于 1917 年将其推广到四阶矩有界的独立变量 [@cantelli1917]。亚历山大·辛钦于 1924 年求出了抛硬币随机游走摆动的精确大小，这是第一个迭代对数律 [@khinchin1924]。

辛钦和安德烈·柯尔莫哥洛夫于 1925 年证明：方差可和的独立中心化变量级数几乎必然收敛 [@khinchinkolmogorov1925]。柯尔莫哥洛夫于 1928 年证明了他的最大不等式和三系列定理 [@kolmogorov1928]，并在 1930 年的一篇笔记中证明了对具有$\sum_n \operatorname{Var}(X_n) / n^2 < \infty$的变量的强大数律 [@kolmogorov1930]。他在同一篇笔记中宣布了均值有限的独立同分布变量的强大数律，并在1933年的《概率论基本概念》中证明了该定律及其逆命题 [@kolmogorov1933]。菲利普·哈特曼和奥雷尔·温特纳于 1941 年将迭代对数律推广到所有方差有限的独立同分布序列 [@hartmanwintner1941]。

瓦列里·格利文科于1933年证明，来自连续分布的样本的经验分布函数一致收敛，坎特利同年去掉了连续性条件[@glivenko1933；@cantelli1933]。克劳德·香农于1948年定义了信源的熵，并利用典型序列说明，该熵是信源编码的速率[@shannon1948]。纳斯鲁拉·埃特马迪于1981年给出了仅需两两独立性的强大数定律的简短证明[@etemadi1981]。

## 它去了哪里

第七章证明了林德伯格-费勒中心极限定理，它给出了固定$n$时$S_n$的大小$\sqrt{n}$。本章则给出了沿整条路径的$S_n / n$的大小。第十章用同样的首次离开论证，将@thm:slaw-maximal的最大不等式推广到鞅的多布不等式。第十一章证明了在$L^2$中有界的鞅几乎必然收敛。这包含了@thm:slaw-variance-series，因为独立同分布的中心项的部分和构成鞅。第十一章中的反向鞅给出了强大数定律的第三个证明。P4讨论了超出@prop:slaw-renewal速率的更新理论，并通过布朗运动证明了重对数定律。

## 进一步阅读

里克·杜雷特（2019）证明了强大数定律、三系列定理、克罗内克引理以及计数过程的更新定理[@durrett2019，第2.4节和第2.5节]。他的第2.5节还包含关于@exr:slaw-marcinkiewicz的马尔钦凯维奇-齐格蒙德定律。大卫·威廉姆斯（1991）通过鞅给出了级数定理[@williams1991，第12章]。帕特里克·比灵斯利（1995）论述了柯尔莫哥洛夫不等式、三系列定理和重对数定律[@billingsley1995，第9节和第22节]，并在第20节证明了格里文科-坎特利定理。

## Lean 中的形式化

在 Mathlib 中，强大数定律是`Mathlib.Probability.StrongLaw`中的`ProbabilityTheory.strong_law_ae`。它是 Etemadi 的形式，适用于取值在 Banach 空间中的两两独立、同分布且可积的随机变量，而`ProbabilityTheory.strong_law_ae_real`是实值情形。`ProbabilityTheory.strong_law_Lp`给出了$L^p$中的收敛性。@thm:slaw-maximal的最大不等式是子鞅的 Doob 不等式`MeasureTheory.maximal_ineq`的一个特例。Kronecker 引理、三系列定理以及@thm:slaw-converse的逆命题在 Mathlib 中尚未找到。@exr:slaw-lean利用`iIndepFun.comp`、`iIndepFun.indepFun`和`IdentDistrib.comp`，把强大数定律从$X_n$推广到$X_n^2$。
