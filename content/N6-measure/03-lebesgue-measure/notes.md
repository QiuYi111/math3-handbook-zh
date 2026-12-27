---
title: 补充阅读
---

## 历史

若尔当于1892年用有限多个方块的外和与内和来度量平面上的有界集 [@jordan1892]。这就是 N2 的内容，而@prop:omeas-jordan表明勒贝格测度与它一致。有限覆盖无法测度有理数集，亨利·史密斯此前已发现一些不含区间的闭集，有限的少数覆盖测不到它们 [@smith1875]。乔治·康托尔在1883年构造的集合 [@cantor1883] 成了一个测度为$0$但不可数的标准例子。

埃米尔·博雷尔在1898年的讲座中迈出了走向可数覆盖的一步 [@borel1898]。他为由区间经过可数并和取补得到的集合（即博雷尔集）给出一个测度，并要求它具有可数可加性。他没有证明这样的测度存在。亨利·勒贝格在1902年的论文中完成了这一证明 [@lebesgue1902]。他定义了@def:omeas-lebesgue-outer的外测度和内测度，并把有界集称为可测的，若两者相等，即@eq:omeas-lebesgue-original。朱塞佩·维塔利在1905年证明有些集合不满足这一点 [@vitali1905]。

托马斯·约安内斯·斯蒂尔杰斯在1894年的一篇关于连分数的论文中，引入了关于递增函数的积分，并把该函数看作一条直线上的质量分布 [@stieltjes1894]。约翰·拉东在1913年构造了$\mathbb{R}^n$的博雷尔集上由这种质量分布给出的测度，以及关于这些测度的积分 [@radon1913]。$\mu_F$中的@sec:omeas-stieltjes就是现在所说的拉东测度的例子。

康斯坦丁·卡拉泰奥多里在1914年给出了外测度的公理和@def:omeas-caratheodory检验 [@caratheodory1914]。他想求空间曲线的长度，而那里没有内测度，于是构造了@exr:omeas-caratheodory-linear的线性测度。他1918年的书 [@caratheodory1918] 从这一检验出发展开测度和积分，并确定了本章的顺序：先外测度，后可测集。

## 它通向哪里

第四章研究可测函数，第五章把它们对任意测度积分，所以关于$m$和$\mu_F$的积分立刻得到。$F$的@fig:omeas-stieltjes这类测度密度成为第九章和第十章中的拉东-尼科迪姆导数。这两章还把测度$\mu_F$分解为它的原子、它有密度的部分和类似康托测度的部分。第七章建立乘积测度，并证明$m_n$是$n$个$m$的乘积；第十一章证明线性映射$T$把勒贝格测度乘以$|\det T|$。第十三章把卡拉泰奥多里检验用于@exr:omeas-caratheodory-linear以直径的幂为大小的覆盖，得到豪斯多夫测度。在概率论中，@sec:omeas-link-p1为 P1 和后面几卷概率论提供了均匀分布及其在直线上的分布。

## 其他书籍

[@folland1999, Chapter 1] 的讲解顺序与本章相同，从外测度和卡拉泰奥多里检验讲到预测度、它们的延拓和勒贝格-斯蒂尔杰斯测度。[@steinshakarchi2005, Chapter 1] 从$\mathbb{R}^n$中方块的外测度直接构造勒贝格测度。[@steinshakarchi2005, Chapter 6] 讨论一般的卡拉泰奥多里检验、度量外测度和延拓定理。[@tao2011, Chapter 1] 从初等测度和若尔当测度出发（如@sec:omeas-rn），经由外测度得到勒贝格测度。

在 Mathlib 中，外测度是 `MeasureTheory.OuterMeasure`，其可测集是 `MeasureTheory.OuterMeasure.caratheodory`，而 `MeasureTheory.OuterMeasure.toMeasure` 是 @thm:omeas-caratheodory。勒贝格测度在 $\mathbb{R}$ 上是 `volume`，对区间有 `Real.volume_Icc`，且 `StieltjesFunction.measure` 是测度 $\mu_F$ [@mathlib2026]。
