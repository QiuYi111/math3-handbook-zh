---
title: 单射模与平坦模，以及局部化
---

第三章研究了投射模$P$，对于这些模，$\operatorname{Hom}_R(P, -)$是正合的。第五章和第六章表明，$\operatorname{Hom}_R(-, N)$和$- \otimes_R N$在某一端失去正合性。本章研究保持正合性的模。模$E$是单射的，当且仅当$\operatorname{Hom}_R(-, E)$是正合的；模$N$是平坦的，当且仅当$- \otimes_R N$是正合的。在$\mathbb{Z}$上，群$\mathbb{Q}$既是单射的又是平坦的，$\mathbb{Z}$是平坦的但不是单射的，$\mathbb{Q}/\mathbb{Z}$是单射的但不是平坦的，而$\mathbb{Z}/6$两者都不是。Baer 判别法把单射性归约为理想上的映射。在$\mathbb{Z}$上，它说一个群是单射的，当且仅当它的每个元素都能被每个$n \geq 1$整除。局部化$S^{-1}R$是平坦的，借助局部化，我们可以逐个素数地研究模。@fig:injf-opening展示了定义单射模的性质。

::: figure fig:injf-opening {fig=a6-injf-opening width=0.95}
把映射扩张到模中。 (a) $E$是单射模，当且仅当对每个单射映射$i: A \to B$，每个映射$f: A \to E$都能扩张为映射$g: B \to E$，满足$gi = f$。 (b) 包含映射$2\mathbb{Z} \subset \mathbb{Z}$和映射$f$，满足$f(2) = 1$。扩张到$\mathbb{Q}$中时，$f$由$g(1) = 1/2$给出。扩张到$\mathbb{Z}$中时则不能扩张，因为不存在整数$g(1)$使得$2g(1) = 1$成立。
:::

## 目标

学完本章后，你可以：

- 判断一个模是否是单射模，可用扩张性质、Baer 判别法，以及主理想整环上的可除性；
- 在$\mathbb{Q}/\mathbb{Z}$中和在 Prüfer 群$\mathbb{Z}(p^\infty)$中计算，并把每个模嵌入一个单射模；
- 判断一个模是否是平坦的，并且在主理想整环上，平坦意味着无挠。
- 构造局部化$S^{-1}M$，计算有限阿贝尔群的局部化，并将$S^{-1}M$与$S^{-1}R \otimes_R M$等同起来；
- 通过在每一个极大理想处检验，来证明一个模是零模，或一个映射是单射或满射。

## 先决条件

从第6章你需要 Hom 的左正合性和张量-Hom 伴随（@thm:hadj-left-exact, @thm:hadj-adjunction）。从第5章你需要模的张量积及其性质（@def:tnsm-tensor-product, @thm:tnsm-universal, @prop:tnsm-unit, @prop:tnsm-direct-sums, @thm:tnsm-right-exact）。从第3章你需要投射模（@def:proj-projective, @thm:proj-equivalent），从第2章你需要短正合序列（@ex:exsq-two）。从A4你需要乘法集和分式环（@def:idom-multiplicative-set, @def:idom-ring-of-fractions, @prop:idom-local）、挠元（@def:modh-torsion）、极大理想（@prop:rquo-maximal-exists）、直和项（@prop:modh-summand），以及@prop:snf-crt-split和@cor:snf-torsion-free。从A2你需要佐恩引理（@thm:fld-zorn）。
