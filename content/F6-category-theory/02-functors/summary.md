---
title: 本章小结
---

- 一个函子$F \colon \mathcal{C} \to \mathcal{D}$把对象映为对象，把态射映为态射，并保持源、目标、恒等态射和复合（@def:fnt-functor）。遗忘函子、自由函子、阿贝尔化、路径连通分支$\pi_0$、幂集与单调映射都是函子。函子把同构映为同构（@prop:fnt-preserves-iso），这是检验两个对象不同构的一种方法。
- 反变函子把箭头反向；它是从$\mathcal{C}^{\mathrm{op}}$出发的函子（@def:fnt-contravariant）。对偶空间$V^{*}$及对偶映射$T'$、子集的逆像、空间的开集以及环$C(X, \mathbb{R})$都是反变的。每个对象都给出一个共变 hom 函子和一个反变 hom 函子（@def:fnt-hom-functors）。
- 若一个函子在每个态射集合上都是单射，则称它是忠实的；若每个态射集合上都是满射，则称它是满的；两者兼具则称它是完全忠实的（@def:fnt-full-faithful）。一个具体范畴有一个到$\mathsf{Set}$的忠实函子（@def:fnt-concrete）。函子$\mathrm{Mat}_K \to \mathsf{Vect}_K$是完全忠实的（@prop:fnt-mat-vect）。
- 一个函子 $\mathsf{B}G \to \mathsf{Set}$ 是一个 $G$ 在集合 (@prop:fnt-actions) 上的作用，一个函子到 $\mathsf{Vect}_K$ 是一个表示。从一个小范畴出发的函子是该形状的图示 (@ex:fnt-diagrams)。
- 自然变换$\alpha \colon F \Rightarrow G$是一组态射$\alpha_X \colon F(X) \to G(X)$，其方块可交换（@def:fnt-natural）。商映射$G \to G/G'$、映射$V \to V^{**}$（@thm:fnt-double-dual）以及行列式（@prop:fnt-determinant）都是自然的。在$\mathbb{Q}$上，不存在一组同构$V \to V^{*}$是自然的（@thm:fnt-no-natural-dual）。
- 一个自然变换是自然同构，当且仅当它的每个分量都是同构（@thm:fnt-componentwise-iso）。
- 对于局部小范畴$\mathcal{D}$，从一个小范畴$\mathcal{C}$到$\mathcal{D}$的函子与它们之间的自然变换构成函子范畴$[\mathcal{C}, \mathcal{D}]$（@def:fnt-functor-category）。$G$-集是$[\mathsf{B}G, \mathsf{Set}]$。
- 自然变换也可以水平复合$\beta \ast \alpha$（@def:fnt-horizontal），且两种复合满足交换律（@thm:fnt-interchange）。
- 小范畴和函子构成范畴$\mathsf{Cat}$。二元函子是乘积范畴上的函子；当它的部分函子彼此可交换时，它就由这些部分函子确定（@thm:fnt-bifunctor）。态射集合构成函子$\mathcal{C}^{\mathrm{op}} \times \mathcal{C} \to \mathsf{Set}$（@ex:fnt-hom-bifunctor）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\pi_0(X)$ | 一个空间的路径连通分支集合 $X$ | @sec:fnt-functors |
| $\mathcal{P}(X)$ | 一个集合的幂集，即其所有子集构成的集合 | @sec:fnt-functors |
| $V^{*}$ | 向量空间的对偶空间 | @sec:fnt-contravariant |
| $T'$ | 一个线性映射的对偶映射 | @sec:fnt-contravariant |
| $C(X, \mathbb{R})$ | 实数连续函数在空间上的环 $X$ | @sec:fnt-contravariant |
| $F \Rightarrow G$ | 一个从函子 $F$ 到函子 $G$ 的自然变换 | @sec:fnt-natural |
| $[\mathcal{C}, \mathcal{D}]$ | 两个范畴$\mathcal{C}$和$\mathcal{D}$的函子范畴，以从$\mathcal{C}$到$\mathcal{D}$的函子为对象 | @sec:fnt-functor-categories |
| $\beta \ast \alpha$ | 两个自然变换的水平复合 | @sec:fnt-functor-categories |
| $\mathsf{Cat}$ | 小范畴的范畴和函子的范畴 | @sec:fnt-cat |
