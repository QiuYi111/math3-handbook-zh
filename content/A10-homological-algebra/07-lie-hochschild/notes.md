---
title: 补充阅读
---

## 历史

J. H. C. 怀特海于1936年[@whitehead1936]和1937年[@whitehead1937]研究了半单李代数中的方程。@sec:lieh-whitehead中的两个引理以他的名字命名。切瓦利和艾伦伯格于1948年用@eq:lieh-ce定义了李代数的上同调，其论文从李群出发[@chevalleyeilenberg1948]。根基的分裂更早：E. E. 列维的论文发表于1905年[@levi1905]，韦德伯恩关于代数的论文发表于1908年[@wedderburn1908]。

Hochschild 于1945年引入了他的群 [@hochschild1945]。格斯坦哈伯于1964年将它们与环的变形联系起来 [@gerstenhaber1964]。微分形式定理源于1962年 [@hochschildkostantrosenberg1962]。另见 [@weibel1999]。

## 它去了哪里

第十章有关于正规子群的谱序列，对于李代数的理想也有形式相同的谱序列。对于紧连通李群，其李代数的实上同调等于该空间的上同调，这解释了群 $H^3(\mathfrak{sl}_2, k)$。代数簇和复流形的变形遵循相同的模式，一阶变形属于一个群，而障碍则属于下一个群。Hochschild 同调是循环同调的起点 [@loday1998]。

Mathlib [@mathlib2026] 有`UniversalEnvelopingAlgebra`，`LieAlgebra.Extension`中有李代数的扩张，以及域上的可分离代数`Algebra.IsSeparable`。`LieModule.Cohomology`有低阶上链。我们没有找到 Hochschild 上同调。

## 其他书籍 {#sec:lieh-other-books}

韦贝尔在@weibel1994的第7章和第9章中提出了这两种理论。雅各布森在@jacobson1962中证明了关于李代数的定理，并给出了显式的上同调态射。洛迪在@loday1998中是关于霍奇斯同调的权威参考。先比较@eq:lieh-ce中的符号。
