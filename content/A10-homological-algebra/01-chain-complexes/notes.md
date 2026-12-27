---
title: 补充阅读
---

## 历史

直到20世纪20年代，拓扑学家还用数字来描述空间：即关联矩阵的秩和挠系数。1925年，Emmy Noether 指出，这些数字描述的其实是一个群@noether1925。1929年，Mayer 把链复形连同其循环和同调群，引入为纯粹的代数对象@mayer1929。1947年，Kelley 和 Pitcher 给正合序列起了这个名字，并研究了链复形的序列@kelley1947。Eilenberg 和 Steenrod 允许把任意整数作为次数，并借助@eq:chcx-index把余链复形看作链复形。他们的书还陈述了五引理@eilenbergsteenrod1952。蛇引理出现在 Cartan 和 Eilenberg 的书中@cartaneilenberg1956。

Buchsbaum@buchsbaum1955和 Grothendieck@grothendieck1957随后给出了使这一切都能成立的范畴的公理。他们的工作提出了一个问题：如何不用元素来证明图引理。嵌入定理是一个答案，@sec:chcx-covers是另一个。Weibel 的文章@weibel1999详细讲述了这段历史，本书即以此为据。

## 全书结构（本章的位置）

第2章用@thm:chcx-snake把三个复形的上同调连成一条长正合序列。第3章把一个对象替换为投射对象或内射对象的复形，第4章对其应用函子。@cor:chcx-rows-qis是比较两种替换的工具，它使第5章中的 Tor 和 Ext 对称。第9章把@thm:chcx-acyclic-rows推广到谱序列。第11章和第12章由$\mathsf{K}(\mathcal{A})$构建导出范畴。

Mathlib@mathlib2026按这里的做法定义了`CochainComplex`、`Homotopy`、`HomotopyCategory`和`QuasiIso`，适用于任意合适范畴中的复形。@prop:chcx-covers是`CategoryTheory.epi_iff_surjective_up_to_refinements`，@prop:chcx-exact-covers是`CategoryTheory.ShortComplex.exact_iff_exact_up_to_refinements`。该文件把这一方法归功于 George Bergman 未发表的笔记。`CochainComplex.HomComplex`的微分采用@eq:chcx-hom-complex中的符号。

## 其他书籍

@weibel1994的第1章用链复形讲相同的主题。@gelfandmanin2003第III章从复形直接讲到导出范畴。@kashiwaraschapira2006第11章讨论加法范畴中的复形，包括平移和双复形。@maclane1963第XII章用子对象和商对象的追图代替元素的追图。
