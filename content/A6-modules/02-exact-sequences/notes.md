---
title: 补充阅读
---

## 历史

正合序列源于拓扑学。20世纪40年代初，胡雷维茨在拓扑学中使用了同调群与同伦群的序列，其中每个像都是下一个核。1947年，凯利与皮彻把这些序列命名为“正合”。埃伦伯格与斯廷罗德在1952年的书中把对的长正合序列列为同调的公理之一。五项引理和追图成为代数拓扑的日常工具。随后，卡坦与埃伦伯格建立了任意环上模的同调代数[@cartaneilenberg1956]。他们的书给出了连接同态、@thm:exsq-long-exact的长正合序列，以及A10发展的导出函子理论。

扩张这一概念出现得更早。巴尔于1934年研究了群的扩张，并定义了两类阿贝尔群扩张之和，这一概念如今以他的名字命名[@baer1934]。麦克莱恩的《同调》[@maclane1963]给出了模的扩张类群，并证明该群就是第一 Ext 群。书中还以适用于任意阿贝尔范畴的形式陈述了本章的引理，其中包括@exr:exsq-three-by-three提出的$3 \times 3$引理。

## 它去了哪里

第三章用分裂引理来描述投射模，第五章和第六章则探讨哪些正合序列在取张量积之后或在$\operatorname{Hom}$之后仍保持正合。第九章用短正合序列来定义模的长度：它沿短正合序列相加，就像@lem:exsq-alternating-product中模的阶沿短正合序列相乘那样。A10把@prop:exsq-zp-extensions的类构成群$\operatorname{Ext}^1$，G5计算带有@alg:exsq-homology的空间的同调。

在 Mathlib [@mathlib2026] 中，`Function.Exact f g` 表明 `f` 的像就是 `g` 的核，而 `LinearMap.exact_iff` 把它变成对线性映射成立的 `LinearMap.ker g = LinearMap.range f`。`LinearMap.exact_subtype_mkQ` 是正合序列 $0 \to N \to M \to M/N \to 0$。蛇引理是 `CategoryTheory.ShortComplex.SnakeInput`，其连接映射为 `SnakeInput.δ`，对任意阿贝尔范畴都成立。五引理是 `CategoryTheory.Abelian.isIso_of_epi_of_isIso_of_isIso_of_mono`，四引理的前一半是 `CategoryTheory.Abelian.mono_of_epi_of_mono_of_mono`。Mathlib 没有 @def:exsq-index 意义上的映射指数。

## 其他书籍

@maclane1963第一章至第三章论述正合序列、扩张和巴尔和，并给出完整证明。@cartaneilenberg1956第三章至第五章给出连接同态和长正合序列，适用于任意环上的模。
