---
title: 本章小结
---

- 自由群、多项式环、空间积和上确界的泛性质具有同一种形式：给定一些态射，再存在一个且只存在一个额外的态射（@sec:cat-opening）。
- 范畴有对象、态射的hom-集$\mathcal{C}(X, Y)$、结合的复合运算和恒等态射$1_X$（@def:cat-category）。两个复合之间的等式画成交换图（@def:cat-commutative-diagram）。一个对象的恒等态射是唯一的（@prop:cat-identity-unique）。
- 集合、群、阿贝尔群、环、向量空间、模、拓扑空间、偏序集和幺半群连同它们的映射，构成范畴$\mathsf{Set}$、$\mathsf{Grp}$、$\mathsf{Ab}$、$\mathsf{Ring}$、$\mathsf{Vect}_K$、$\mathsf{Mod}_R$、$\mathsf{Top}$、$\mathsf{Pos}$和$\mathsf{Mon}$。态射带有它的源和目标。
- 幺半群是只有一个对象的范畴$\mathsf{B}M$，预序是任意两个对象之间至多有一个态射的范畴（@prop:cat-thin）。$12$的因数给出$6$个对象和$18$个态射。$K$上的矩阵构成$\mathrm{Mat}_K$，以数$n$为对象。范畴$\mathsf{1}$、$\mathsf{2}$、$\mathsf{3}$和平行对分别有$1$、$3$、$6$和$4$个态射。
- 同构是有逆的态射，且逆是唯一的（@def:cat-isomorphism，@prop:cat-inverse-unique）。在$\mathsf{Top}$和$\mathsf{Pos}$中，双射态射不一定是同构。在偏序中，唯一的同构是恒等态射（@prop:cat-poset-iso）。群胚是每个态射都是同构的范畴。
- 单态射可以在左边消去，满态射可以在右边消去（@def:cat-mono-epi）。在有结构的集合范畴中，单态射就是单射态射（@thm:cat-mono-concrete）。$\mathsf{Set}$和$\mathsf{Grp}$的满态射就是满射态射（@thm:cat-epi-grp），但$\mathbb{Z} \to \mathbb{Q}$在$\mathsf{Ring}$中是单态射和满态射，却不是同构（@thm:cat-epi-ring）；像是稠密的映射在$\mathsf{Haus}$中是满态射。
- 分裂单态射有收缩，分裂满态射有截面（@def:cat-split）。在$\mathsf{Set}$中，每个满射都分裂，当且仅当选择公理成立（@prop:cat-split-choice）。既是单态射又是分裂满射的态射是同构（@thm:cat-split-iso）。
- 反范畴$\mathcal{C}^{\mathrm{op}}$反转每个箭头。在所有范畴中都成立的命题有一个对偶命题，也在所有范畴中成立（@thm:cat-duality）。所以单态射和满态射、收缩和截面可以一起证明。
- 积范畴$\mathcal{C} \times \mathcal{D}$、以$X$为底的切片范畴$\mathcal{C}/X$，以及诸如$\mathsf{Grp}$的子范畴$\mathsf{Ab}$和$\mathsf{Top}$的子范畴$\mathsf{Haus}$，都是由旧范畴构造出的新范畴。一个态射是单态射、满态射还是同构，取决于所在的范畴。
- $\mathsf{Set}$的对象构成一个真类（@prop:cat-no-set-of-sets）。小范畴有一组对象，而本书中的每个范畴都是局部小的（@def:cat-small）。由不可达基数得到的宇宙，以及 Lean 中的宇宙层级，使大小变得精确。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\operatorname{ob} \mathcal{C}$ | 范畴$\mathcal{C}$的对象类 | @sec:cat-definition |
| $\mathcal{C}(X, Y)$ | 范畴$\mathcal{C}$的hom-集，即从$X$到$Y$的态射集合 | @sec:cat-definition |
| $\operatorname{Hom}(X, Y)$ | 一个范畴中两个对象的hom-集，即从$X$到$Y$的态射集合 | @sec:cat-definition |
| $g \circ f$ | 一个范畴中两个态射的复合，先进行右边的，再进行左边的 | @sec:cat-definition |
| $1_X$ | 对象$X$的恒等态射 | @sec:cat-definition |
| $\mathsf{Set}$ | 集合与函数的范畴 | @sec:cat-definition |
| $\mathsf{Grp}$ | 群与群同态的范畴 | @sec:cat-definition |
| $\mathsf{Ab}$ | 阿贝尔群与群同态的范畴 | @sec:cat-definition |
| $\mathsf{Ring}$ | 环与环同态的范畴 | @sec:cat-definition |
| $\mathsf{CRing}$ | 交换环及其环同态的范畴 | @sec:cat-definition |
| $\mathsf{Vect}_K$ | 域$K$上向量空间与线性映射的范畴 | @sec:cat-definition |
| $\mathsf{Mod}_R$ | 环$R$上的模与模同态的范畴 | @sec:cat-definition |
| $\mathsf{Top}$ | 拓扑空间与连续映射的范畴 | @sec:cat-definition |
| $\mathsf{Pos}$ | 偏序集与单调映射的范畴 | @sec:cat-definition |
| $\mathsf{Mon}$ | 幺半群与幺半群同态的范畴 | @sec:cat-definition |
| $\mathsf{B}M$ | 由幺半群$M$得到、只有一个对象的范畴 | @sec:cat-small |
| $\mathrm{Mat}_K$ | 矩阵域上的范畴 $K$ | @sec:cat-small |
| $\mathsf{1}$ | 一个对象和一个态射的范畴 | @sec:cat-small |
| $\mathsf{2}$ | 有两个对象 0 和 1，以及从 0 到 1 的一个态射，再加上恒等态射的范畴 | @sec:cat-small |
| $\mathsf{3}$ | 订单$0 < 1 < 2$的范畴，包含六个态射 | @sec:cat-small |
| $X \cong Y$ | 一个范畴中的两个对象是同构的 | @sec:cat-isomorphisms |
| $\mathsf{Haus}$ | 霍尔德空间的范畴和连续映射 | @sec:cat-mono-epi |
| $\mathcal{C}^{\mathrm{op}}$ | 兰兰的反范畴 $\mathcal{C}$ | @sec:cat-constructions |
| $\mathcal{C}/X$ | 子类范畴 $\mathcal{C}$ 关于一个对象 $X$ | @sec:cat-constructions |
| $\mathsf{FinSet}$ | 有限集合与函数的范畴 | @sec:cat-constructions |
