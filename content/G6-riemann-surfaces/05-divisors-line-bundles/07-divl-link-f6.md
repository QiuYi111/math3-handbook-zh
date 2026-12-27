---
title: 链接：除子与层
---

F6 介绍了层、茎和正合列。本节用这套语言重新表述$L(D)$。后续章节不依赖本节。

## 除子的层 {#sec:divl-link-sheaf link=F6}

设$D$是紧曲面$X$上的除子。对开集$U \subseteq X$，令$\mathcal{O}(D)(U)$为$U$上亚纯函数$f$构成的向量空间，这些函数对每个$p \in U$都满足$\operatorname{ord}_p f \geq - D(p)$，其中在$p$附近为$0$的函数在该处为$\infty$阶。这个条件是局部的，所以这些空间连同限制映射构成一个层（@def:shv-sheaf）。由@thm:divl-bundle-divisor，它是线丛$O(D)$的全纯截面层。当$D = 0$时，它就是全纯函数层$\mathcal{O}$。它在整个$X$上的截面是$L(D)$。

若$D \leq E$，则$\mathcal{O}(D)$是$\mathcal{O}(E)$的子层。对于$E = D + p$，@thm:divl-dimension-bound的证明中的映射$c$把函数映到它在$z^{-D(p) - 1}$处的系数。它给出一个层的正合列
$$ 0 \to \mathcal{O}(D) \to \mathcal{O}(D + p) \to S_p \to 0 , $$ {#eq:divl-sheaf-sequence}
其中$S_p$是在$p$处取值于群$\mathbb{C}$的摩天大厦层（@def:shv-skyscraper）。序列在$S_p$处正合，因为在$p$附近，函数$z^{-D(p) - 1}$的系数为$1$。在$X$上的截面上，最后一个映射未必满射。在满足$D = 0$的环面上，$L([0]) = L(0)$，所以没有整体函数具有系数$1$。同样的现象也出现在@prop:shv-exponential中：在$\mathbb{C} \setminus \{ 0 \}$上处处不为零的连续函数，在每一点附近都有连续对数，但未必有整体连续对数。缺失的部分由一个上同调群来度量。在第 6 章中，空间$H^1(D)$起这个作用，它的构造不使用层。

线丛的过渡函数是$\mathcal{O}^*$层（无零点全纯函数层）在集合$U_i \cap U_j$上的截面，而@eq:divl-cocycle和@eq:divl-isomorphic说明哪些族算作相同。用层上同调的语言说，线丛的至同构类正是$\mathcal{O}^*$的第一上同调群的元素。
