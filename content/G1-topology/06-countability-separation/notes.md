---
title: 补充阅读
---

## 历史简介

Ernst Lindelöf于1903年证明，欧几里得空间的每个开集族都有一个可数子族，其并集相同[@lindelof1903]。这就是$\mathbb{R}^n$的Lindelöf性质，@thm:sax-second-countable从可数基出发证明了它。Felix Hausdorff在其1914年的书中提出了第一和第二可数性公理[@hausdorff1914]。他对空间的公理也包含两点的分离，所以他的空间就是@def:tcpt-hausdorff所说的Hausdorff空间。更弱和更强的分离公理在随后的十年中出现，那时拓扑学家开始研究没有度量的空间。

F. Burton Jones于1937年证明了他的引理[@jones1937]。他证明了在假设$2^{\aleph_1} > 2^{\aleph_0}$下，可分的正规摩尔空间是可度量的，由此他开始了关于“每个正规摩尔空间是否都可度量”这一问题的长期研究。这个问题后来被发现超出了通常集合论公理的范围。Robert Sorgenfrey在1947年的一篇短文中给出了他的直线及其平方[@sorgenfrey1947]。Jean Dieudonné曾问：两个仿紧空间的乘积是否仍仿紧？这一性质介于紧致与正规之间，而Sorgenfrey平面给出了否定的答案。

## 后续内容

第7章把正规性转化为连续函数：Urysohn引理给出一个分离两个不相交闭集的连续函数，Tietze定理把连续函数从闭集上延拓。第8章用网代替序列，因此检验闭包和连续性不再需要第一可数公理。第10章证明正则的第二可数空间可度量化，即Urysohn度量化定理，从而说明第二可数性在@thm:sax-second-countable中的作用。

## 其他书籍

@munkres2000的第4章讨论可数性与分离公理、正规空间和索根弗雷平面。@engelking1989的第1章讨论分离公理，并给出许多例子；第3章讨论林德勒夫空间。@steen1978是本章许多例子的出处，并附有143个空间的性质表。在 Mathlib 中，可数性公理是`FirstCountableTopology`、`SecondCountableTopology`、`SeparableSpace`和`LindelofSpace`，而`SecondCountableTopology.to_separableSpace`是@thm:sax-second-countable的一部分。分离公理是`T0Space`、`T1Space`、`T2Space`、`RegularSpace`和`NormalSpace`。正如@sec:sax-t-axioms所说，`RegularSpace`和`NormalSpace`不包含$T_1$；我们的正则空间和正规空间分别是`T3Space`和`T4Space`。在$T_1$空间中，点由`isClosed_singleton`可知是闭集，序列由`mem_closure_iff_seq_limit`检验闭包，而@thm:sax-compact-normal和@thm:sax-lindelof-normal分别是`NormalSpace.of_compactSpace_r1Space`和`NormalSpace.of_regularSpace_lindelofSpace`@mathlib2026。
