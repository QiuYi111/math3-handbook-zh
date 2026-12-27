---
title: 补充阅读
---

## 历史

弗雷歇（Fréchet）1906年的论文通过若干性质为抽象集合定义距离，函数空间是其最早的例子之一[@frechet1906]。巴拿赫（Banach）1932年的著作研究了完备的度量向量空间，称之为(F)型空间，与赋范空间并列[@banach1932]。

兰兰在1950年和1951年的两卷著作中建立了分布理论[@schwartz1950]。他为检验函数空间赋予了拓扑结构，通过@eq:lcvx-derivative定义了导数，并证明了@exr:lcvx-schwartz1950的局部结构定理。马尔格朗日与埃伦布雷希独立地证明了每个常系数算子都有基本解[@malgrange1956；@ehrenpreis1954]。

## 后续章节

N8 第7章证明了公式@eq:lcvx-comb背后的泊松求和公式。N8 第8章用快速衰减函数构成的施瓦茨空间替换测试函数，其对偶空间是缓增分布空间，并将傅里叶变换延拓到该空间。N9《偏微分方程》和 N11《椭圆型方程》建立在基本解以及 N8 中的 Sobolev 空间之上。

## 其他书籍

Mathlib 中的半范数是`Seminorm`，带有`map_add_le_add`；半范数族是`SeminormFamily`；一族的拓扑是`WithSeminorms`[@mathlib2026]。局部凸空间是`LocallyConvexSpace`。Mathlib 没有弗雷歇空间的类。第12.4节的隆起函数是`ContDiffBump`。测试函数是`TestFunction`，其导数是`TestFunction.fderivCLM`。分布是`Distribution`，对于函数，其分布是`Distribution.ofFun`，有`Distribution.delta`和导数`Distribution.lineDerivCLM`。N8 中的施瓦茨空间和缓增分布分别是`SchwartzMap`和`TemperedDistribution`。蒙特尔空间是`MontelSpace`。桶空间，即满足某种形式的巴拿赫-斯坦豪斯定理的局部凸空间，是`BarrelledSpace`，每个弗雷歇空间都是桶空间。
