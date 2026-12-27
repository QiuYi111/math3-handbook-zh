---
title: 补充阅读
---

## 历史

斯通于1930年公布了该定理[@stone1930]，并于1932年发表了证明[@stone1932b]。他同年的著作阐述了证明所需的无界自伴算子理论[@stone1932]。在同一卷《年刊》中，冯·诺依曼证明了：可分空间上的弱可测酉群已经是强连续的，因此可测性足以使定理成立[@vonneumann1932c]。博赫纳关于正定函数的定理也于1932年发表[@bochner1932]，而@exr:ston-stone-announcement由此推导出该定理。

维纳在关于傅里叶积分的书中证明了原子定理，作为关于测度的傅里叶-斯蒂尔切斯变换的一个命题[@wiener1933]。鲁埃尔用它根据运动来刻画束缚态和散射态，适用于具有@exr:ston-ruelle中所见紧性性质的哈密顿量[@ruelle1969]。阿姆雷因和乔治斯库给出了对紧算子$K$的时间平均形式[@amreingeorgescu1973]，恩斯则把该定理变成了散射理论的工具，用于证明短程势的渐近完备性[@enss1978]。里德和西蒙以这四位作者的名字命名了该定理。

对矩阵而言，乘积公式可追溯到李。特罗特证明了巴拿赫空间上强连续收缩半群的情形，其生成元之和生成一个半群[@trotter1959]。后来，加藤证明了@sec:ston-trotter中所述的二次型和的版本[@kato1978]。斯特朗分析了对称分裂[@strang1968]。库珀证明了，每个强连续等距半群都是酉群与@exr:ston-half-line的平移的若干副本之并[@cooper1947]。

## 后续去向

第6章用二次型构造自伴算子，并研究热半群$e^{-tA}$，其中@prop:ston-euler和@eq:ston-fractional是最主要的工具。第7章证明加藤-雷利希定理，使@thm:ston-trotter能用于无界$V$时的$-\Delta + V$。第10章用@prop:ston-dilation的伸缩群证明维里定理，第12章以 RAGE 定理为基础建立散射理论。

## 其他书籍

[@reedsimon1972第 VIII.4 节和 VIII.8 节]用光滑化向量$\int f(t) U(t) x \, dt$证明斯通定理，并按@thm:ston-trotter的方式证明特罗特乘积公式。[@reedsimon1979第 XI.17 节]介绍恩斯的方法，并把 RAGE 定理作为定理 XI.115 证明。[@teschl2014第5章]把斯通定理、RAGE 定理和特罗特公式放在一起讲，顺序与本章相近。[@schmudgen2012第6章]讲酉群与收缩半群，以及用不变定义域判定核心的准则。

Mathlib 在巴拿赫代数中有指数`NormedSpace.exp`，而`selfAdjoint.expUnitary`把 C*-代数中的自伴元素映成酉元$e^{ia}$，对可交换元素有群律`Commute.expUnitary_add`；@exr:ston-exp-unitary用到了这两者。这些只涵盖有界生成元。Mathlib 没有无界生成元的强连续酉群，也没有斯通定理[@mathlib2026]。
