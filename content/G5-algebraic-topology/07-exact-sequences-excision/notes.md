---
title: 补充阅读
---

## 历史

乔丹（Jordan）于1887年指出，平面上没有自交的闭曲线将平面分成两部分 [@jordan1887]。他的证明对多边形处理得细致，但对一般情形不够严谨。维布伦于1905年给出了第一个被公认为完整的证明 [@veblen1905]。布劳威尔于1911年和1912年分别证明了第7.4节和第7.6节的定理，用到了映射的度与单纯逼近，但没有使用同调群。他证明了 $\mathbb{R}^m$ 和 $\mathbb{R}^n$ 在 $m \ne n$ 时不同胚 [@brouwer1911b]，证明了任意维数的分离定理 [@brouwer1911c]，并证明了域不变性 [@brouwer1912]。亚历山大于1922年用同调方法再次证明了分离定理 [@alexander1922]。他通过@prop:exc-complements的方法，由球面上的集合算出其补集的同调，这就是亚历山大对偶。

迈耶于1929年发现了两个复形、它们的并集与交集的贝蒂数之间的关系[@mayer1929]。维托里斯于1930年将此结果推广到同调群[@vietoris1930]。两人都只写出了数与群之间的等式，没有写出正合序列。对的长正合序列出现在20世纪40年代，凯利和皮彻于1947年将这类序列命名为正合序列。艾伦伯格与斯滕罗德随后于1952年把同伦不变性、对的正合序列和切除公理化[@eilenbergsteenrod1952]。他们证明，这些公理再加上一点的同调，就确定了每个有限复形的同调（@exr:exc-eilenberg-steenrod）。麦科德于1966年证明有限空间具有多面体的同调[@mccord1966]。

## 后续内容

第8章利用CW复形骨架的对 $(X^k, X^{k-1})$，如@thm:shom-simplicial-singular的证明中那样，来构建胞腔同调。它还利用第7.4节的生成元定义映射 $S^n \to S^n$ 的度。第9章把长正合序列、切除和Mayer-Vietoris序列对偶化，得到上同调。第11章利用局部同调定义流形的定向，并用Mayer-Vietoris序列对开集作归纳，证明庞加莱对偶。G4 第1.2节用到@cor:exc-invariance-dimension，G4 第1.7节用到@cor:exc-boundary，G4 第2.6节用到@thm:exc-invariance-domain。N3 第6章曾预告了维数不变性，它由@cor:exc-invariance-dimension证明。

在 Mathlib 中，复形短正合序列的连接同态是 @mathlib2026，长正合序列的精确性是 `ShortComplex.ShortExact.δ`，由 `HomologicalComplex.HomologySequence`、`homology_exact₁`、`homology_exact₂` 和 `homology_exact₃` 保证。五项引理是 `CategoryTheory.Abelian.isIso_of_epi_of_isIso_of_isIso_of_mono`，蛇形引理是 `ShortComplex.SnakeInput.snake_lemma`。Eilenberg 和 Steenrod 的公理是 `TopPair.HomologyPretheory` 和 `IsEilenbergSteenrod`。奇异同调的割补性、球面的同调、Mayer-Vietoris 序列、Jordan-Brouwer 定理以及域不变性均不在 Mathlib 中。

## 其他书籍

哈彻[@hatcher2002, 第2.1节和第2.2节]用同样的方法，即重心细分，证明切除定理，并画了许多正合序列的图。他的第2.B节用@prop:exc-complements证明了Jordan-Brouwer定理和域不变性。梅西[@massey1991]先发展Mayer-Vietoris序列，再由它推出许多计算。埃伦伯格与斯滕罗德的著作[@eilenbergsteenrod1952]仍是关于公理和正合序列作用的权威来源。
