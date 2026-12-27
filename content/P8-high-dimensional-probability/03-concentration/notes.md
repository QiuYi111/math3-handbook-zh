---
title: 补充阅读
---

## 历史

保罗·莱维看到了球面上等周定理的一个推论。在高维空间中，一个$1$-Lipschitz函数几乎为常数，除了一个测度很小的集合[@levy1951]。埃哈德·施密特证明了球面上的等周定理在任意维度成立[@schmidt1948]。

阿列赫·德沃雷茨基证明了，每个高维凸体都有接近椭球的截面@dvoretzky1961b。维塔利·米尔曼于1971年给出了一个新证明@milman1971。他取了一个随机截面，并利用莱维的观察结果表明，该截面上的范数几乎为常数。

克里斯特尔·博雷尔，以及独立地，维克托·苏达科夫与博里斯·茨里尔松，证明了高斯空间中的等周不等式 [@borell1975; @sudakovtsirelson1974]。由伯纳德·莫瑞和吉勒·皮塞尔提出的通过旋转两个独立副本来证明@thm:cms-gauss的方法，见于皮塞尔的讲义 [@pisier1986]。高斯空间中等周定理@exr:cms-two-point的证明遵循约亚夫·本雅明尼的工作 [@benyamini1984]。

William Johnson 和 Joram Lindenstrauss 为一个关于 Lipschitz 函数延拓的问题需要 @cor:cms-few-dimensions [@johnson1984]。他们的映射是随机投影，其证明使用了球面上的集中性。

## 后续内容

第四章讨论了以欧几里得距离定义在立方体上的凸函数。第五章证明了高斯不等式，并给出了最佳指数$\frac{t^2}{2L^2}$。

## 其他书籍

Michel Ledoux 的书也讨论了正曲率空间及乘积空间@ledoux2001，第1章和第2章。Roman Vershynin 的书先讨论球面，再讨论高斯空间，均通过等周性来处理@vershynin2018，第5章。

## Lean 形式化

Mathlib 中将 Fernique 的定理记为 `ProbabilityTheory.IsGaussian.exists_integrable_exp_sq`[@mathlib2026]。该定理指出 $e^{a\lvert g \rvert^2}$对某个 $a > 0$是可积的，但其上界依赖于分布。我们在 Mathlib 中未找到关于 Lipschitz 函数的集中不等式，也未找到等周定理。我们计划在 `Math3/P8/Ch03Concentration.lean`中证明 @prop:cms-equivalence和 @lem:cms-median-mean。@exr:cms-lean-direction证明了关于方向的 @thm:cms-sphere步骤。
