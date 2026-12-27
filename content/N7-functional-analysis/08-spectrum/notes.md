---
title: 补充阅读
---

## 历史

希尔伯特于1906年研究了无穷多个变量的二次型，见关于积分方程的第四篇通讯[@hilbert1906]。他把二次型的谱分为点谱和连续谱，即第8.3节中乘法算子$M$所展示的情形。里斯研究了紧算子$K$的方程$x - K x = y$，以及算子的范数[@riesz1918]。

托普利茨于1918年定义了矩阵的数值域，并证明其边界是凸的[@toeplitz1918]。豪斯多夫于1919年完成了数值域是凸集的证明[@hausdorff1919]。冯·诺依曼于1930年给出了抽象希尔伯特空间的公理，并在此基础上建立了自伴算子的谱理论，其中也包括无界算子[@vonneumann1930]。

盖尔凡德于1941年证明：复赋范环中每个元素的谱都非空，且谱半径是$\lVert a^n \rVert^{1/n}$的极限[@gelfand1941]。里克特于1958年给出了谱非空的初等证明，不依赖复分析[@rickart1958]。博灵于1949年刻画了哈代空间上移位算子的不变子空间[@beurling1949]。

## 后续章节

第9章证明：紧算子的谱是可数的，除$0$外没有极限点，且除$0$外的每一点都是特征值。第10章利用@thm:sptr-self-adjoint和@prop:sptr-numerical-norm证明$\lVert T \rVert$或$- \lVert T \rVert$是紧自伴算子$T$的特征值，这是谱定理的第一步。第11章在巴拿赫代数中重新证明第8.4节与第8.5节的结论；在此基础上建立的盖尔凡德理论证明了关于傅里叶级数的维纳引理。

## 其他书籍

[@brezis2011，第6章]讨论了有界算子的谱、自伴算子的谱（位于其二次型值的下确界与上确界之间），以及紧自伴算子的谱定理。

在Mathlib中，希尔伯特空间之间有界算子的伴随算子为`ContinuousLinearMap.adjoint`[@mathlib2026]。代数中元素的谱记为`spectrum`，并配有`resolventSet`和`resolvent`。由`spectrum.isCompact`可知它是紧集；由`spectrum.subset_closedBall_norm`可知它位于半径为$\lVert a \rVert$的闭圆球内。预解式的导数为`spectrum.hasDerivAt_resolvent_const_left`。在复巴拿赫代数中，谱的非空性由`spectrum.nonempty`给出，其证明借助刘维尔定理，与第8.7节相同。谱半径是`spectralRadius`，盖尔凡德公式为`spectrum.pow_nnNorm_pow_one_div_tendsto_nhds_spectralRadius`。对于C*-代数中的自伴元素（如希尔伯特空间上的自伴算子），`IsSelfAdjoint.mem_spectrum_eq_re`说明谱中的点都是实数。
