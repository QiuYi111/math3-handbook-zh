---
title: 本章小结
---

- 终端对象从每个对象恰好有一个态射，初始对象到每个对象也恰好有一个态射。两个终端对象之间恰好有一个同构（@prop:lim-terminal-unique）。
- $X$和$Y$的积是一个带有两个投影的对象，每一对态射都经由它唯一地分解；余积是它的对偶（@def:lim-product）。积分别是集合、群、环和空间的直积。余积分别是不交并、阿贝尔群的直和以及群的自由积（@ex:lim-coproducts）。
- $f, g \colon X \to Y$的等化子是满足$f \circ e = g \circ e$的泛态射$e$，余等化子是它的对偶（@def:lim-equalizer）。同态的核是等化子（@prop:lim-kernel-equalizer），而商集、商群和商空间都是余等化子（@ex:lim-coequalizers）。
- 拉回方块使纤维积$X \times_Z Y$具有泛性，推出方块把两个对象沿第三个对象粘合（@def:lim-pullback）。拉回方块可以拼接（@prop:lim-pasting），单态的拉回仍是单态（@prop:lim-mono-pullback）。楔和、附着空间和融合自由积都是推出（@ex:lim-pushouts）。
- 图是一个从小范畴出发的函子$D \colon J \to \mathcal{C}$（@def:lim-diagram）。它的锥是一族与$D$可交换的态射（@def:lim-cone），极限是终端锥（@def:lim-limit）。极限在唯一同构的意义下唯一（@thm:lim-unique）。在$\mathsf{Set}$中，极限是相容族的集合，余极限是不交并的商（@prop:lim-set）。$p$进整数是环$\mathbb{Z}/p^n$的极限。
- 每个极限都是两个积之间两个态射的等化子（@thm:lim-products-equalizers）。所以$\mathsf{Set}$、$\mathsf{Grp}$、$\mathsf{Ab}$、$\mathsf{Mod}_R$、$\mathsf{Ring}$和$\mathsf{Top}$都是完备的，而$\mathsf{Top}$赋予初始拓扑和最终拓扑（@thm:lim-top）。偏序集完备当且仅当它是完备格（@prop:lim-complete-lattice）。域的范畴中不存在$\mathbb{F}_2$和$\mathbb{F}_3$的积（@prop:lim-fields）。
- 函子可以保持、反射或创造极限（@def:lim-preserves）。Hom-函子保持极限（@thm:lim-hom-preserves）。遗忘函子$\mathsf{Grp} \to \mathsf{Set}$创造极限（@prop:lim-grp-creates），但不保持余积。遗忘函子$\mathsf{Top} \to \mathsf{Set}$保持极限和余极限，但既不创造极限也不创造余极限。函子范畴中的极限在每个对象处计算（@thm:lim-pointwise），并且极限与极限可交换（@cor:lim-commute）。
- 滤过范畴对对象和平行态射都有上界（@def:lim-filtered）。在集合的滤过余极限中，两个元素相等当且仅当它们在某个后续阶段变得相等（@prop:lim-filtered-set）。有理数和普鲁弗群都是滤过余极限。集合的滤过余极限与有限极限可交换（@thm:lim-filtered-commute），而这些假设是必要的。
- 包`finlim`把有限集合的有限图的极限作为相容族来计算，用并查集计算余极限，并通过检验给定顶点的所有锥来验证锥的泛性质。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\langle f, g \rangle$ | 从到积的态射，其分量为$f$和$g$ | @sec:lim-products |
| $[f, g]$ | 从具有成分$f$和$g$的余积出发的态射 | @sec:lim-products |
| $X \times_Z Y$ | 两个从 $X$ 到 $Z$ 和从 $Y$ 到 $Z$ 的映射 $f$ 与 $g$ 的纤维积，即一个拉回方块的顶点 | @sec:lim-pullbacks |
| $B \sqcup_A C$ | 两个从 $A$ 到 $B$ 和从 $A$ 到 $C$ 的映射 $f$ 与 $g$ 的推出，沿 $A$ 将 $B$ 和 $C$ 粘合 | @sec:lim-pullbacks |
| $\lim D$ | 图表的极限 $D$ | @sec:lim-general |
| $\operatorname{colim} D$ | 一个图的余极限 $D$ | @sec:lim-general |
