---
title: 补充阅读
---

## 历史

博赫纳1932年的书把多项式增长函数的广义变换定义为普通函数的形式导数[@bochner1932]。习题@exr:tdis-bochner沿用他的做法。索博列夫于1938年证明了嵌入定理，其中所用的是定义域上广义导数属于$L^p$的函数[@sobolev1938]。本章的空间$H^s$就是$p = 2$在$\mathbb{R}^n$上的情形，推广到所有实数阶。施瓦茨在20世纪40年代建立了分布理论。他1951年的第二卷著作定义了缓增分布及其傅里叶变换，并证明了结构定理[@schwartz1950，第七章]。狄拉克的$\delta$早于这一理论，物理学家在它还没有定义之前就已经成功地使用了它。

## 后续发展

第9、10章把变换推广到群上，其中对偶群代替了频率。第N13卷证明了乘子和奇异积分的$L^p$界，其中$\operatorname{pv} \frac1x$是第一个例子。索博列夫空间和基本解是偏微分方程的主要工具，而梳状函数（狄拉克梳）将在数论中随 θ 函数再次出现。

## 其他书籍

[@folland1999，第9章]在一章中涵盖了分布、缓增分布和索博列夫空间。[@hormander1983，第七章]以完全一般的说法证明了本章的结果，包括泊松求和公式和基本解，并进一步讨论分析方面的问题。

Mathlib 定义了空间`TemperedDistribution`及其弱*拓扑，并用`TemperedDistribution.fourier_apply`定义其上的变换，即@eq:tdis-fourier[@mathlib2026]。delta 是`TemperedDistribution.delta`，满足`TemperedDistribution.fourier_delta_zero`，其中$\hat \delta = 1$。定理`MeasureTheory.Lp.fourier_toTemperedDistribution_eq`是@prop:tdis-agreement的第2部分。索博列夫空间由谓词`TemperedDistribution.MemSobolev`给出。
