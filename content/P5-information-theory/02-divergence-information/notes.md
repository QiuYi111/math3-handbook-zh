---
title: 补充阅读
---

## 历史

Solomon Kullback 和 Richard Leibler 于1951年引入了散度，作为样本中区分两个假设所需的平均信息量 [@kullback1951]。一年后，Herman Chernoff 找到了两种错误中较大者的指数@chernoff1952。引理@sec:mutu-testing以 Charles Stein 的名字命名。

Edwin Jaynes 于1957年提出：当仅知道某些均值时，应选择熵最大的分布；他由此推导出物理学中的吉布斯分布@jaynes1957。Imre Csiszár 于1975年研究了凸集中的最近分布，并为不等式@eq:mutu-pythagoras确立了地位@csiszar1975。

Rudolf Ahlswede 和 Peter Gács 于1976年研究了信道以何种倍数收缩散度@ahlswedegacs1976。威廉·埃文斯与莱昂纳德·舒尔曼于1999年将此类倍数用于含有噪声部分的电路@evansschulman1999。

## 后续章节

第三章用链式法则证明组合数学中的不等式。第七章取$I(p, W)$关于$p$的最大值，这就是信道的容量。第八章用数据处理证明信道的下界。第十一章对仅有有限个错误的数据副本，取$I(p, W)$关于$W$的最小值。在 P3 中，Sanov 定理（第八章）给出样本的相对数量落入某个分布集合的概率，其指数是最小散度。

## 其他参考书

托马斯·库弗和乔伊·托马斯涵盖了本章除收缩外的所有主题@coverthomas2006，见第二、十一和十二章。尤里·波利安斯基和吴义宏一起讨论了多种散度，并专设一章讲强数据处理@polyanskiywu2025，见第二、三、七和三十三章。Imre Csiszár 和 János Körner 给出了有限集合上的精确形式@csiszarkorner2011，见第一和第三章。

## 兰兰

Mathlib 中两个有限测度的散度定义为 `InformationTheory.klDiv`，以自然数为索引，值域为 $[0, \infty]$ [@mathlib2026]。它证明了相等情形、链式法则以及对映射与核的资料处理性质。互信息、噪声下的收缩、Stein 引理以及最大熵定律在其中未被发现。
