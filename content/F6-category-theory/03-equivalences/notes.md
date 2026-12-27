---
title: 补充阅读
---

## 历史

1945年艾伦伯格与麦克莱恩发表的第一篇关于范畴的论文中，已经有@def:eqv-isomorphism的范畴同构[@eilenbergmaclane1945]。他们关于自然同构的例子，例如一个空间与其双对偶，已隐含了@sec:eqv-duality中的对偶，只是还没有用“对偶”这个词。随着同调代数和层范畴的发展，在随后的几年里开始使用等价的概念：函子只在自然同构意义下互为逆。麦克莱恩的书[@maclane1998]以现代形式给出了@thm:eqv-criterion中的判据和骨架。

对偶性比范畴更早出现。斯通在1936年证明，每个布尔代数都是集合代数，并把布尔代数当作环来研究，如@exr:eqv-stone[@stone1936]所示。1937年，他描述了对应的表示空间，即具有既开又闭的集构成的基的紧豪斯多夫空间[@stone1937]。格尔凡德关于函数代数的对偶和庞特里亚金关于阿贝尔群的对偶出现在同一时期。用本章的语言说，这些结果都是对偶等价。森田在1958年证明，两个环可以不同构，却有等价的模范畴，如@exr:eqv-morita所示。

## 后续内容

从现在起，等价的两个范畴视为相同；若等价保持一个构造，这个构造就是好的。第4章证明了Yoneda引理，它给出从每个范畴到一个函子范畴的忠实满函子，因此每个范畴都等价于一个函子范畴的满子范畴。第5章定义了极限，且@prop:eqv-preserves推广到极限上。第6章定义了伴随函子，而等价是伴随的一种特殊情况。第13章讲解本章概念在Mathlib中的名称。

该包`equiv`把有限范畴的对象分成等价类，构造骨架，并判断一个函子是否满足@thm:eqv-criterion的两个条件。有了它，@thm:eqv-criterion的判据就变成了有限计算。

在Mathlib [@mathlib2026] 中，等价是结构`CategoryTheory.Equivalence`，记作`C ≌ D`。它包含函子、逆函子，以及自然同构`unitIso : 𝟭 C ≅ functor ⋙ inverse`和`counitIso`，它们分别是@def:eqv-equivalence的$\eta$和$\varepsilon$。它还包含把它们联系起来的三角律，因此Mathlib中的等价是伴随等价；伴随这个概念来自第6章。经过一次$\varepsilon$的变换，每个等价都会变成伴随等价，所以没有损失。逆等价是`Equivalence.symm`，复合是`Equivalence.trans`，如@prop:eqv-inverse和@prop:eqv-compose所示。类`Functor.IsEquivalence`表示一个函子是忠实的、满的，并且每个对象都与它的像同构；`Functor.asEquivalence`由它构造出这个结构，如@thm:eqv-criterion所示。第二个条件是`Functor.EssSurj`。骨架范畴是`CategoryTheory.Skeletal`，骨架是`CategoryTheory.Skeleton`，附有`skeletonEquivalence : Skeleton C ≌ C`，而预序的骨架是`ThinSkeleton`。对偶范畴@ex:eqv-isomorphisms的同构是`opOpEquivalence : Cᵒᵖᵒᵖ ≌ C`。

## 其他参考书

[@maclane1998，第IV.4节] 定义了等价，证明了判别准则，并讨论了骨架。[@riehl2016，第1章] 结合许多例子讲解等价，其中包括矩阵与空间的等价。[@leinster2014，第1章] 用初等的方式讲解，并配有习题。@andersonfuller1992是@exr:eqv-morita的Morita理论的标准参考书。
