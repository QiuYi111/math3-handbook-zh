---
title: 补充阅读
---

## 历史

Riemann于1857年计算了使曲面单连通的切割数@riemann1857。对于闭可定向曲面，这个连通阶是亏格的两倍。Möbius于1863年证明，空间中的每个闭可定向曲面都与一个带柄的球面相关@mobius1863。Listing和Möbius几乎同时发现了单侧带，Listing还把Euler公式$V - E + F = 2$推广到了空间中的复形@listing1862。

兰兰和海格霍德于1907年为克莱因的百科全书撰写了关于“分析位置”的论文@dehn1907。他们用胞腔构建复形，把曲面的多边形粘合起来，再通过切割与粘贴，把该曲面的字化为标准形式，如@sec:cw-classification所示。布拉纳于1921年首次给出这一化简过程的完整证明@brahana1921，并以贝蒂数和扭系数作为不变量。这些不变量就是@prop:cw-surface-groups中阿贝尔化的秩和扭部分。凯雷克贾托1923年的著作@kerekjarto1923是第一本拓扑学专著，并对开曲面作了分类。拉多于1925年证明每个曲面都有三角剖分@rado1925，从而补上了所有闭曲面分类中的最后一处空白。

怀特海于1949年定义了CW复形@whitehead1949。C表示“闭包有限”：每个闭胞只与有限多个胞腔相交。W表示@def:cw-complex中条件3的弱拓扑。他证明了：CW复形之间的映射若在所有同伦群上都诱导同构，就是同伦等价。CW复形由此成为同伦论中的标准空间。

## 它去了哪里

第六章从单纯形出发构建同调，第一个例子是把环面、$\mathbb{R}P^2$和@sec:cw-surfaces中的克莱因瓶分割成三角形。第六章还证明$H_1$是$\pi_1$的阿贝尔化，因此@prop:cw-surface-groups可以算出每个闭曲面的$H_1$。第八章从CW复形的胞腔出发计算同调，每个胞腔对应一个自由生成元。在那里，胞腔的个数成为任意有限CW复形的欧拉示性数，$\mathbb{R}P^n$、$\mathbb{C}P^n$和闭曲面是主要例子。第十一章证明闭流形上的庞加莱对偶定理，@thm:cw-classification中的曲面是其最初的检验。

在Mathlib@mathlib2026中，拓扑空间中的CW复形是`Topology.CWComplex`，是相对概念`Topology.RelCWComplex`的特例。骨架是`RelCWComplex.skeleton`和`skeletonLT`，子复形是`RelCWComplex.Subcomplex`。有限复形是`RelCWComplex.Finite`，并由`finite_iff_finite_cells`刻画。事实`isCompact_closedCell`就是@exr:cw-lean-closed-cell。空间的范畴有其自身的抽象版本`TopCat.CWComplex`。@thm:cw-hep的同伦延拓性质和曲面分类尚未收录于Mathlib。

## 其他书籍

马瑟@massey1991第一章】用切割与粘贴证明分类，与本章做法相同，也讨论了带边界的曲面。哈彻@hatcher2002第0章】用大量图片介绍CW复形，附录证明了它们的拓扑性质，包括豪斯多夫性和局部可缩性。斯蒂尔威尔@stillwell1993用多边形和曲面群的语言讲述了这门学科的历史。
