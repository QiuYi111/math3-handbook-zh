---
title: 补充阅读
---

## 历史

Szemerédi于1975年证明，每个上密度为正的正整数集都包含任意长度的等差数列 [@szemeredi1975]。该证明中关于二部图的一个引理，是正则性引理的最初形式。适用于所有图并给出不规则对数量的形式，出现在1978年一篇题为《图的正则划分》的短文中。

伪随机图来自A. Thomason，他称它们为混乱图，并给出了误差明确的界 [@thomason1987]；也来自F. Chung、R. Graham和R. Wilson，他们发现了一长串等价性质 [@chunggrahamwilson1989]。@thm:szrl-quasirandom是他们列表中的一部分。N. Alon、R. Duke、H. Lefmann、V. Rödl和R. Yuster把正则性引理变成了算法，其中在@sec:szrl-computing中使用了共同邻居检验 [@alonduke1994]。

A. Frieze和R. Kannan于1999年发表了弱形式，并用它做快速近似算法，例如稠密图的最大割 [@friezekannan1999]。@rem:szrl-lower-bounds中的下界来自1997年和2017年，G. Moshkovitz和A. Shapira给出了一个塔型下界的简短证明 [@moshkovitzshapira2016]。

## 它通向哪里

第五章证明移除引理、Ruzsa–Szemerédi定理以及关于长度为3的等差数列的Roth定理。第十一章从另一个角度看这个引理：图的极限空间是紧的，弱正则性引理是证明中的一个步骤。数$\hom(H, G)$在那里以及第十章中作为密度再次出现。D8卷《加法组合学》给出了该引理对群的子集的形式，其中各部分由子群或特征给出。

## 其他书籍

Zhao讨论了正则性引理和伪随机图，有许多应用，他的证明与我们的相近 [@zhao2023，第2章和第3章]。Diestel证明了带例外集的形式：把一小部分顶点放在一边，其余所有部分大小完全相同 [@diestel2017，第7章]。Lovász从图极限的角度解释了这两种形式 [@lovasz2012，第9章]。

Mathlib中有一个正则性引理的证明，即`szemeredi_regularity` [@mathlib2026]。它给出一个均衡划分，其中至多有$\varepsilon k(k-1)$个不同部分的有序对不是均匀的。一个均匀对`SimpleGraph.IsUniform`就是我们的正则对，满足严格不等式$< \varepsilon$。能量`Finpartition.energy`把每对不同部分按权重$\frac{1}{k^2}$计数，`Finpartition.energy_le_one`是它的上界。就我们所知，弱引理和伪随机图定理不在Mathlib中。
