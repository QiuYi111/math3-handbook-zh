---
title: 补充阅读
---

## 历史

博雷尔是第一个要求对集合给出可数可加测度的人。在 1898 年的讲座中，他对由区间出发、经可数个不相交集合的并和差得到的$[0, 1]$中的集合进行测度 [@borel1898]。并取各部分测度之和，差取各部分测度之差。这些集合就是@sec:salg-generated的博雷尔集，而@exr:salg-borel-1898表明他的两种运算已经能得到所有这些集合。博雷尔没有完全证明集合的值与构造方式无关。勒贝格在 1902 年用外测度解决了这一点，第 3 章沿着他的路线展开。

莫里斯·弗雷歇于1915年[@frechet1915]迈出了从直线到任意集合的一步。他考虑了一个抽象集合的一族子集，该子集族对可数并和差运算封闭，并考虑了其上的一个可数可加集函数以及关于该函数的积分。这篇论文使测度不再与长度绑定。安德雷·柯尔莫哥洛夫于1933年以相同的概念建立概率论：概率是事件σ-代数上总质量为$1$的测度，随机变量是可测函数[@kolmogorov1933]。

π-λ定理有两个来源。瓦茨瓦夫·谢尔宾斯基于1928年证明了一个关于在特定运算下封闭的集合族的通用定理@sierpinski1928，其中已包含@thm:salg-pi-lambda的论证。尤金·金斯金在其马尔可夫过程专著中将该定理发展成概率论中的标准工具@dynkin1961，而@def:salg-dynkin这类集合族以他的名字命名。@exr:salg-monotone-class的单调类定理是同一思想的更早形式。

## 它在本章中的位置

第三章在$\mathcal{B}(\mathbb{R})$和其完备化基础上构建勒贝格测度，并由此建立单调函数的测度，其唯一性为@cor:salg-line。第四章定义可测函数，且$\sigma(\mathcal{C})$是包含$\mathcal{C}$的最小σ-代数，这将可测性的检验简化为生成元的检验。第七章构建两个测度的乘积，并利用π-λ定理证明其唯一性。第十二章表明，若一个测度是拉东测度，则它由连续函数的积分所确定。在概率论中，P3基于相同的工具构建条件期望与独立的σ-代数。

## 其他书籍

比林斯利的书为概率论发展了本章的内容，从第一章起就引入了π系统和 Dynkin 系统 [@billingsley1995, 第一章]。福兰的书以单调类定理的形式证明了π-λ定理，并通过分布函数给出了实线上的博雷尔测度 [@folland1999, 第一章]。在 Mathlib 中，一个类型上的σ-代数是类`MeasurableSpace`，其成员满足`MeasurableSet`，生成的σ-代数是`MeasurableSpace.generateFrom`，博雷尔σ-代数是`borel`。测度是`MeasureTheory.Measure`，有`Measure.count`和`Measure.dirac`。@sec:salg-pi-lambda的集合族是`IsPiSystem`和`MeasurableSpace.DynkinSystem`，π-λ定理是`MeasurableSpace.induction_on_inter`，而@thm:salg-uniqueness是`MeasureTheory.ext_of_generate_finite`[@mathlib2026]。
