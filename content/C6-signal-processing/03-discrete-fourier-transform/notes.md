---
title: 补充阅读
---

## 历史

Cooley 和 Tukey 于 1965 年发表了长度为若干因子乘积时的变换 [@cooley1965]。这一思想出现得更早。Heideman、Johnson 和 Burrus 指出，大约 1805 年高斯的一篇生前未发表的笔记中已有这种方法 [@heideman1984]。Stockham 于 1966 年将快速变换用于长卷积 [@stockham1966]。Rader 于 1968 年处理了素数长度 [@rader1968]，Bluestein 于 1970 年处理了任意长度 [@bluestein1970]。Duhamel 和 Hollmann 于 1984 年描述了分裂基算法 [@duhamelhollmann1984]。Harris 1978 年的一篇论文用常用指标比较了多种窗函数，并使用了在其中检验强音旁弱音的方法 [@harris1978]。

Schuster 于 1898 年引入周期图，用来检验天气中假想的 26 天周期 [@schuster1898]。他当时已经提出：偶然情况下纵坐标能达到多大？Fisher 于 1929 年得出了最大纵坐标与所有纵坐标之和的比值的精确分布 [@fisher1929]。Welch 于 1967 年引入对重叠段的平均 [@welch1967]。

Strang 于 1986 年提出循环预条件子 [@strang1986]。Chan 和 Strang 于 1989 年证明了特征值聚集在 1 附近 [@chanstrang1989]。

## 后续内容

第 4 章设计滤波器，@alg:fftp-overlap-add把它们用于长信号。它还讨论非白噪声。第 10 章只测量稀疏信号的少数几个数，其中一些是它变换的项。

对于采样时间不均匀的快速变换（@sec:smpl-irregular），参见Plonka、Potts、Steidl和Tasche的著作[@plonka2023]。

## 其他书籍

[@oppenheimschafer2010，第 8 到 10 章] 讨论了变换、其算法以及用窗函数分析信号，并给出许多来自工程的例子。[@golubvanloan2013，第 4 章] 介绍了 Toeplitz 系统的直接方法，并进一步讨论了循环矩阵。@thm:fftp-rounding的证明沿用了 [@higham2002，第 24 章] 的思路，在那里你还能找到带舍入误差的循环矩阵方程组。

Mathlib 在 $\mathbb{Z}/N\mathbb{Z}$上有变换 `ZMod.dft`，求和见`ZMod.dft_apply`，双重变换见`ZMod.dft_dft`[@mathlib2026]。循环矩阵是 `Matrix.circulant`，而`Matrix.circulant_mul`说明它们的乘积仍是循环矩阵。欧几里得空间上的标准正态分布是`ProbabilityTheory.stdGaussian`。我们在 Mathlib 中没有找到快速变换、形如@thm:fftp-bluestein的陈述，也没有找到周期图。本章的 Lean 模块可能是`Math3/C6/Ch03DiscreteFourier.lean`。
