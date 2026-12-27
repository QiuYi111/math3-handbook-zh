---
title: 补充阅读
---

## 历史

凯莱在1878年画出了有限群的图，对每个生成元用一种线[@cayley1878]。德恩把这种图用于无限群。1911年，他提出了由生成元和关系给出的群的单词问题[@dehn1911]。诺维科夫在1955年、布恩在1959年给出了单词问题不可解的有限呈现[@novikov1955；@boone1959]。萨比杜西在1958年通过对称性识别了凯莱图[@sabidussi1958]。

马尔采夫于1940年证明，有限生成矩阵群是残余有限的，且是霍普夫型的[@malcev1940]。他的论证给出了@thm:wmet-malcev。霍夫曾提出一个问题：是否存在有限生成但不是霍普夫型的群？最早的例子由B. H. 诺伊曼和希格曼在大约1950年给出。1962年，鲍姆斯拉格与索利塔尔找到了只有一个关系式的例子[@baumslagsolitar1962]。在@thm:wmet-mckinsey中提出的双重搜索方法，通常归功于麦金西，他在1943年将其用于代数类[@mckinsey1943]。对于群，迪森与莫斯托沃斯基在20世纪60年代将其明确写出。林顿与尼伯格-布罗达讲述了这段历史及其来源[@lintonnybergbrodda2025, 第一章]。

## 它去了哪里

第2章用准等距替代了两个词度量的有界比值。第3章研究$b(n)$的增长，第4章研究德恩函数为线性的群。第6章证明$L_2$不是有限呈现的，并为所有$BS(m, n)$群求出正规形式。在第11章中，凯莱复形的盘面变成了立方体。F5为@thm:wmet-word-problem提供了可计算函数理论作为背景，G12则讨论实元素的海森堡群。

## 其他书籍

兰兰在第2、3和5章中介绍了生成元、凯莱图和准等距，并配有大量习题[@loh2017]。杜鲁特和卡波维奇讨论了有限呈现、面积和残余有限性，然后研究了扭曲[@drutukapovich2018]，第7和8章。布里德森和海费尔格利用凯莱复形和德恩函数来研究作用于空间的群[@bridsonhaefliger1999]，第一卷第八章。

在 Mathlib [@mathlib2026] 中，简单 Cayley 图是`SimpleGraph.mulCayley`。有限展示群是`Group.IsFinitelyPresented`，剩余有限群是`Group.ResiduallyFinite`。@thm:wmet-finite-index的第 1 部分是`Subgroup.fg_of_index_ne_zero`。关系`Subgroup.Commensurable`比较一个群的两个子群，因此比@def:wmet-commensurable更窄。字长是`Group.Generators.wordLength`，`Group.Generators.normedGroup`给出字度量。我们没有在那里找到 Cayley 复形、Dehn 函数或 Hopfian 群。
