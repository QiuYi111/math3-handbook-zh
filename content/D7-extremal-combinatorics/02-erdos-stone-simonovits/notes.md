---
title: 补充阅读
---

## 历史

帕尔·图兰于1941年证明了他的定理，并在同一篇论文中提出：求不含完全部分的超图最多能有多少条边@turan1941。帕尔·埃尔德什与A. H. 斯通于1946年证明了他们的定理@erdosstone1946，其中各部分的大小随$n$缓慢增长。二十年后，埃尔德什与M. 西蒙诺维茨注意到，该定理给出了所有图的密度@erdossimonovits1966。他们于1971年找到了八面体的精确极值图@erdossimonovits1971。

B. 博洛巴什与埃尔德什于1973年证明了各部分的大小可以达到$\log n$[@bollobaserdos1973]。V. 赫瓦塔尔与E. 塞迈雷迪找到了大小与额外密度$\varepsilon$[@chvatalszemeredi1981]之间的关系。V. 尼基福罗夫于2008年证明了大量团就足够了@nikiforov2008，而@lem:esst-covered以简单形式使用了他的想法。

埃尔德什于1964年证明了关于完全$k$-部超图的定理@erdos1964a。超图超饱和问题的系统研究始于埃尔德什与西蒙诺维茨1983年的论文@erdossimonovits1983。D. de Caen于1983年给出了关于完全超图的界@decaen1983。P. Frankl与V. Rödl于1984年证明了超图并非处处出现跳跃@franklrodl1984，这回答了埃尔德什的一个问题。R. Baber与J. Talbot于2011年发现了超过$\frac{2}{9}$的跳跃现象@babertalbot2011。A. V. Kostochka发现了许多与Turán构造一样好的超图@kostochka1982。

## 它去了哪里

第三章研究二部图的$\operatorname{ex}(n, H)$，其Turán密度为0，对阶数没有说明。第五章由正则性引理给出了Erdős和Stone定理的第二个证明，并展示了移除引理。第十章介绍了旗代数，它将@sec:esst-density的平均值转化为一种可以用计算机处理的方法。小于$0.57$的$K_4^{(3)}$的界来自该方法。

## 其他书籍

兰兰[@keevash2011]对超图的Turán问题的调查是标准资料，@sec:esst-density、@sec:esst-blowup和@sec:esst-tetrahedron仅涉及其中一小部分。小金[@zhao2023，第一章]采用相同方法证明了埃尔多斯与斯通定理，该方法包含超饱和性以及关于$k$部超图的界。迪斯特尔[@diestel2017，第七章]使用正则性引理。

Mathlib 中包含图的 Turán 密度及其极限存在的证明，位于`Mathlib/Combinatorics/SimpleGraph/Extremal`的`TuranDensity.lean`和`ErdosStoneSimonovits.lean`文件中@mathlib2026。我们使用的版本包含了带有最小度界的 Erdős 与 Stone 定理。@exr:esst-lean-density显示了按边数表述的形式还缺少什么。本章关于超图的结果不在该版本中。
