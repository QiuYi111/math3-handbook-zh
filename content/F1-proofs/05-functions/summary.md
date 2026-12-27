---
title: 本章小结
---

- 函数$f \colon A \to B$把定义域$A$中的每个元素$a$都对应到陪域$B$中唯一的一个值$f(a)$（@def:function）。它的图象$\Gamma_f$是由各对$(a, f(a))$组成的集合，它是$A \times B$的子集，每个$a$对应一对（@def:graph-of-function）。两个定义域和陪域相同的函数，如果它们的值处处相等，就称它们相等（@prop:fun-equal-functions）。值域$f(A)$是所有函数值组成的集合。
- 集合$f(S)$的像，是$S$中各元素对应的函数值组成的集合。原像$f^{-1}(T)$是由$f$映到$T$的所有元素组成的集合。每个函数都有原像。原像保持并、交和补（@prop:preimage-laws）。像保持并，但不一定保持交。
- 复合$g \circ f$先应用$f$，再应用$g$（@def:composition）。复合是结合的，但不满足交换律，恒等函数$\operatorname{id}_A$不会改变任何内容。
- 一个函数若是$f(a) = f(a')$则蕴含$a = a'$，称为单射；若每个陪域中的元素都是该函数的值，则称为满射；若同时满足单射和满射，则称为双射。复合函数保持每种性质（@prop:comp-injective，@prop:comp-surjective）。答案取决于定义域和陪域。
- 一个函数存在反函数$f^{-1}$，当且仅当它具有$f^{-1} \circ f = \operatorname{id}_A$和$f \circ f^{-1} = \operatorname{id}_B$，即它是双射（@thm:bijective-iff-inverse）。反函数是唯一的，其图像关于$y = x$对称，且$(g \circ f)^{-1} = f^{-1} \circ g^{-1}$。
- 左逆使函数为单射，右逆使函数为满射（@prop:left-inverse-injective）。每个非空集合上的单射都有左逆，每个满射由选择公理保证有右逆。
- 一个序列$(a_n)$是定义在$\mathbb{N}$上的函数，一个长度为$n$的列表是定义在$\{1, \dots, n\}$上的函数，一个带索引的家族是定义在其索引集上的函数。从一个包含$m$个元素的集合到一个包含$n$个元素的集合的函数共有$n^m$个。
- 在Lean中，从`α`到`β`的函数构成类型`α → β`，Mathlib中的`Function.Injective`和`Function.Surjective`是本章的定义。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $f \colon A \to B$ | 一个从定义域 $A$ 到值域 $B$ 的函数 $f$ | @sec:rules-and-graphs |
| $f(a)$ | 在$a$处的$f$的值，或一个集合的像 | @sec:rules-and-graphs |
| $x \mapsto x^2$ | 将$x$映射到$x^2$的函数 | @sec:rules-and-graphs |
| $\Gamma_f$ | 函数 $f$ 的图像 | @sec:rules-and-graphs |
| $f^{-1}(T)$ | 一个集合$T$在$f$下的原像 | @sec:image-preimage |
| $g \circ f$ | $g$与$f$的复合，先$f$再$g$ | @sec:composition |
| $\operatorname{id}_A$ | 一个集合的恒等函数 $A$ | @sec:composition |
| $f^{-1}$ | 一个双射的反函数 $f$ | @sec:inverse-functions |
| $(a_n)$ | 一个具有项 $a_n$ | @sec:sequences-families |
