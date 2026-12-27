---
title: 补充阅读
---

## 历史

庞加莱于1895年定义了基本群 [@poincare1895]，并计算了一些由多面体粘合而成的空间的群，其生成元来自边，关系来自面，如 @sec:svk-cells 中那样。德恩用由生成元与关系给出的群来研究曲面和结，并于1911年提出了这类群的词问题 [@dehn1911]。尼尔森于1921年证明了自由群的有限生成子群都是自由群 [@nielsen1921]。施赖埃尔于1927年把这推广到所有子群，并构造了带合并子群的自由积 [@schreier1927]。尼尔森-施赖埃尔定理的拓扑证明（用覆盖图）见第四章。

塞弗特于1931年[@seifert1931]证明了@sec:svk-theorem关于单纯复形的定理。他利用这个定理计算了他通过粘合构造出的、@exr:svk-seifert中那类维数为$3$的空间的群。范坎彭于1933年[@vankampen1933]独立证明了该定理，适用于两个复形的并集，且交集不必连通。现在大多数教科书中的开集形式及其正方形网格证明，都是这种形式。布朗于1967年[@brown1967]证明了上一节中关于群胚的版本。斯蒂尔威尔的书[@stillwell1993]讲述了这段历史，并给出了许多原始例子，其中包括德恩的纽结群。

## 后续内容

第四章构造八字图和曲面的覆盖空间，并从中读出它们基本群的子群。@fig:svk-cayley-tree的凯莱树是$S^1 \vee S^1$的万有覆盖。第4.6节用花束和@thm:svk-graph-free的覆盖图，给出了A3（@thm:pres-nielsen-schreier）中尼尔森—施赖尔定理的一个拓扑证明。第五章从胞腔出发构造CW复形，如@sec:svk-cells所示；第5.6节证明每个闭曲面都是$S^2$、$M_g$或$N_h$，其词式由@prop:svk-surfaces给出。第6.6节证明一阶同调群是基本群的交换化，因此@cor:svk-abelianization-distinguishes也是同调群的一种计算。第八章根据@sec:svk-surfaces的词式计算曲面的同调群。在A3中，第3、8、11章分别给出了本章用到的交换化、史密斯标准形和自由群。塞尔关于树的著作[@serre1980]通过群在树上的作用，研究并合积和图群，并证明了@ex:svk-modular中关于$\mathrm{SL}(2, \mathbb{Z})$和$\mathrm{PSL}(2, \mathbb{Z})$的断言。

在Mathlib[@mathlib2026]中，自由群是`FreeGroup α`，字母用`FreeGroup.of`表示，`FreeGroup.lift`用于@thm:pres-universal。`FreeGroup.reduce`是字母表的自由约化，`FreeGroup.toWord`给出一个元素的约化词，并有`FreeGroup.toWord_injective`。由此得到@exr:svk-lean-commutator所用的可判定相等。两个幺半群或群的自由积是`Monoid.Coprod`，其泛性质为`Monoid.Coprod.lift`；一族幺半群或群的自由积是`Monoid.CoprodI`，有`Monoid.CoprodI.lift`。一族群关于一个群的并合积是`Monoid.PushoutI`。呈示群是`PresentedGroup`，它给出代数方面的@thm:svk-every-group；交换化是`Abelianization`。Mathlib没有@thm:svk-van-kampen、@thm:svk-graph-free或@thm:svk-attach-cell。文件`CategoryTheory/Limits/VanKampen.lean`讨论范畴中的van Kampen余极限，那是另一个概念，只是名称相同。

## 其他书籍

哈彻[@hatcher2002, 第1.2节]用同样的网格论证证明了该定理，并计算了图的群、胞腔复形、曲面和环面纽结的群。他的第1.A节讨论图，并证明了每棵树都是可缩的，如@exr:svk-tree-contractible所示。斯蒂尔威尔[@stillwell1993]先从群讲起，结合历史讨论了自由积、并合和词问题。要了解并合与树，可以读塞尔[@serre1980]。
