---
title: 补充阅读
---

## 历史

P. Erdős 于 1938 年第一次遇到这类问题[@erdos1938a]。他问：从不超过 $n$ 的整数中最多能选出多少个数，使任意两个数的乘积都不同。为此，他给出了不含 $C_4$ 的图的边数上界。K. Zarankiewicz 于 1951 年提出关于矩阵的问题。T. Kővári、V. T. Sós 和 P. Turán 于 1954 年用 @sec:zara-matrix 的界回答了这个问题[@kovari1954]，I. Reiman 于 1958 年求出了 $s = t = 2$ 的等号情形[@reiman1958]。

W. G. Brown 于 1966 年用有限域上空间中的球找到了 $K_{3,3}$ 的正确阶[@brown1966]。三十年后，J. Kollár、L. Rónyai 和 T. Szabó 定义了范数图，它对每个 $s$ 都适用[@kollar1996]，N. Alon、Rónyai 和 Szabó 于 1999 年改进了它[@alonronyai1999]。

J. A. Bondy 和 M. Simonovits 于 1974 年发表了偶圈的界，他们的论文中有 @lem:zara-ab-paths[@bondysimonovits1974]。本章 @sec:zara-even-cycles 中证明的形式与 J. Verstraëte 的相近[@verstraete2000]。C. T. Benson 的图来自 1966 年[@benson1966]，@sec:zara-wenger 的构造出自 R. Wenger 1991 年的论文[@wenger1991]。

## 后续章节

不含 $C_4$ 的图会在第 12 章再次出现。第 12 章计算这类图在 $n$ 个标号顶点上的总数，而 @sec:zara-reiman 中的最大图给出了答案的量级。组合几何卷（D23）讨论单位距离以及相关的“直线上点的计数”。设计与有限几何卷（D19）讨论射影平面。B. Bukh 和 D. Conlon 的随机多项式方程方法把 D4 的删除法与代数几何结合起来[@bukhconlon2018]。

## 其他参考书

Z. Füredi 和 M. Simonovits 的综述[@furedisimonovits2013]是整个主题的标准参考资料，包含许多未解决的问题和历史。Y. Zhao [@zhao2023，第 1 章]证明了 Kővári–Sós–Turán 界，构造了 $K_{2,2}$、$K_{3,3}$ 和 $K_{s,t}$ 的图，也讨论了偶圈，其中包括 Wenger 的点和线构造。

Mathlib 在 `Mathlib/Combinatorics/SimpleGraph/Extremal`[@mathlib2026] 的 `Zarankiewicz.lean` 文件中定义了函数 `zarankiewicz`。该定义针对二部图，并禁止每一个 $K_{s,t}$。所以当 $s \ne t$ 时，它的值可能小于我们的，正如 @pit:zara-order 所解释；当 $s = t$ 时，两个函数相等。定理 `two_mul_extremalNumber_le_zarankiewicz_symm` 和 `zarankiewicz_le_extremalNumber` 是函数 @prop:zara-graphs 的两部分。我们使用的版本没有 Kővári–Sós–Turán 界，没有范数图，也没有偶圈的界。@exr:zara-lean 用笔算证明了 @thm:zara-reiman 的最小有趣情形。
