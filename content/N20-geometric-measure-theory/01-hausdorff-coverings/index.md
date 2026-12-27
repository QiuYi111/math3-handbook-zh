---
title: 豪斯多夫测度与覆盖定理
---

把一张纸剪成任意形状的小块。测量每块的直径，即这块中两点间的最大距离，再把这些数的平方相加。这个和取决于小块的形状。用什么形状能使它最小？

::: figure fig:hcov-opening {fig=n20-hcov-opening width=0.95}
一个面积为$1$的圆盘，用三种方式覆盖。用正方形时，随正方形变小，直径平方之和趋于$2$；用正六边形时趋于$1.540$。右边的圆盘留有缝隙。如果用越来越小的圆盘把缝隙填到至多剩下一个零测集，那么和为$1.273$。
:::

这就是豪斯多夫测度背后的问题：它用小集合的最省覆盖来度量集合。它与体积有什么关系？N6 留下了这个空白。一个关于给定直径集合的最大体积的定理填补了它。

本章后半部分比较测度。如果半径为$r$的小球其质量约为$c \, r^s$，这能说明测度所集中的集合有什么性质？所用的工具是一个从不放大球的覆盖定理。

## 目标

学完本章后，你可以：

- 用以把豪斯多夫测度换算成长度、面积和体积的常数进行计算；
- 对一个集合做对称化，并用它证明等直径不等式；
- 用互不相交的球填满开集中的 Lebesgue 测度，以及用互不相交的球填满任意 Radon 测度下的开集；
- 求一个 Radon 测度对另一个 Radon 测度的导数，并分出奇异部分；
- 用密度把测度与豪斯多夫测度作比较；
- 取向量测度的弱*极限，并说明可能丢失什么。

## 预备知识

从N6：外测度及其Borel集（@thm:haus-metric-borel），Hausdorff测度（@def:haus-measure，@thm:haus-properties），以及Vitali覆盖引理（@thm:ldiff-vitali-lemma）。也包括Radon测度（@def:rmk-radon，@thm:rmk-regular），表示定理（@thm:rmk-riesz），以及Radon与Nikodym定理（@thm:radn-radon-nikodym）和Lebesgue定理（@thm:radn-lebesgue-decomposition）。从N7：弱*收敛（@def:wtop-weak-star，@prop:wtop-sequential）。

$B(x, r)$ 是 $\mathbb{R}^n$ 中的开球，$\overline{B}(x, r)$ 是其中的闭球，半径为 $r > 0$。所有覆盖都是可数的，可以是有限的，也可以是无限的。$|A|$ 是 $A \subset \mathbb{R}^n$ 的 Lebesgue 测度；若 $A$ 不可测，则是外测度。开集 $\Omega \subset \mathbb{R}^n$ 上的 *Radon 测度* 是紧集上有限的 Borel 测度。由 @thm:rmk-regular，这样的测度是正则的。对任意集合 $A \subset \Omega$，记 $\mu(A)$ 为 $\mu(U)$ 在满足 $A \subset U \subset \Omega$ 的开集 $U$ 上的下确界。这是一个外测度。它在 Borel 集上取原来的值，且对每个 $A$ 和每个 Borel 集 $B$ 有 $\mu(A) = \mu(A \cap B) + \mu(A \setminus B)$。
