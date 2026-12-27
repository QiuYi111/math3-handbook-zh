---
title: 补充阅读
---

## 历史

E. Sperner 于 1928 年证明了他的定理[@sperner1928]。这个定理背后的不等式曾多次被发现：K. Yamamoto 于 1954 年[@yamamoto1954]，L. D. Meshalkin 于 1963 年[@meshalkin1963]，D. Lubell 于 1966 年[@lubell1966]；Lubell 的链计数方法与我们相同。B. Bollobás 于 1965 年给出了关于集合对的更一般不等式[@bollobas1965]，@sec:sset-sperner用它作为第二种证明。

N. G. de Bruijn、C. van Ebbenhorst Tengbergen 和 D. Kruyswijk 于 1951 年发现了对称链，最初是用于一个数的因数[@debruijntengbergen1951]。C. Greene 和 D. J. Kleitman 给出了一种带括号的规则，可以直接找出一个集合所属的链[@greenekleitman1976]。Erdős 于 1945 年把斯珀纳定理用于利特尔伍德和奥福德的问题[@erdos1945]。Kleitman 于 1970 年对任意维数的向量证明了该定理[@kleitman1970]。

P. Erdős、Chao Ko 和 R. Rado 的论文发表于 1961 年[@ekr1961]，文中引入了移位法。用圆的证明出自 1972 年[@katona1972]。A. J. W. Hilton 和 E. C. Milner 于 1967 年找出了不含公共元素的最优集合族[@hiltonmilner1967]，我们的证明沿用 P. Frankl 和 Z. Füredi 的简短证明[@franklfuredi1986]。R. M. Wilson 用特征值确定了公共$t$元集最优的范围[@wilson1984]。R. Ahlswede 和 L. H. Khachatrian 解决了所有$n$、$k$和$t$的情形[@ahlswedekhachatrian1997]。

影子定理归功于 J. B. Kruskal [@kruskal1963] 和 G. O. H. Katona [@katona1968]。文献@sec:sset-kruskal-katona中的证明依据 Frankl 1984 年的一篇短文 [@frankl1984]。D. E. Daykin 于 1974 年由该定理推出 Erdős-Ko-Rado 定理 [@daykin1974]。等号情形的集合族由 M. Mörs [@mors1985]、Füredi 和 J. R. Griggs [@furedigriggs1986] 研究过。

关于打散集的定理在 1970 年前后被独立发现了三次：N. Sauer [@sauer1972]、S. Shelah 在模型论中 [@shelah1972]，以及 V. N. Vapnik 和 A. Ya. Chervonenkis 在概率论中 [@vapnik1971]。L. H. Harper 于 1964 年为立方体中一组顶点内部的边数给出了上界 [@harper1964]，S. Hart 后来给出了另一种证明 [@hart1976]。顶点数的界见 Harper 的第二篇论文 [@harper1966]。

## 拓展方向

第 7 章研究向日葵，并将其用于任意两个成员至少有$t$个公共元素的集合族。第 8 章用向量空间和多项式，为交集大小给定的集合族给出上界。只考虑一种序关系（包含）的集合族研究，是一般有序集理论的一部分，D2 会讲到。打散集是概率论和学习理论中的基本概念。P8 第 9 章给出了 Sauer-Shelah 引理的另一种证明，并将其用于大数定律的一致形式。在学习理论中，如果一类函数按@sec:sset-traces意义下的维数有限，就能从样本中学习它。

## 其他书籍

Bollobás 的书[@bollobas1986]涵盖本章大部分内容，并作了进一步讨论。S. Jukna 在[@jukna2011]的第 7、8、10 章中讨论了相交集合族、链和打散集，并给出了许多应用。M. Aigner 和 G. M. Ziegler 在[@aigner2018]的第 30 章中介绍了斯珀纳定理和卡托纳圆。K. Engel 的书[@engel1997]讲述一般有序集中的斯珀纳定理。

Mathlib 中包含了文件夹 `Mathlib/Combinatorics/SetFamily`[@mathlib2026] 中的大部分结果。那里你可以找到 `lubell_yamamoto_meshalkin_inequality_sum_card_div_choose` 和 `IsAntichain.sperner`，定理 `kruskal_katona` 及其形式 `kruskal_katona_lovasz_form`，以及 `erdos_ko_rado`，它在不包含等号情形的情况下给出了界限。定理 @thm:sset-sauer-shelah 的第一个陈述是 `card_le_card_shatterer`。@exr:sset-lean-sperner 使用了其中第二个定理。
