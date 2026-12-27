---
title: Lean的力量
---

Lean的集合模型需要为每个宇宙指定一个集合。本节说明这些集合为什么需要不可达基数，并比较Lean与集合论。

## 宇宙需要不可达基数

一个集合模型的宇宙必须是一个在Lean规则下封闭的集合$U$。如果对每个$a \in A$都有$A \in U$和$B(a) \in U$，则有$\prod_{a \in A} B(a) \in U$。此外，$U$包含$\mathbb{N}$以及其成员上的W型。Carneiro指出，这样的集合是一个格罗滕迪克宇宙，当$\lambda$是一个不可及基数时，累积层次的某个阶段$V_\lambda$具有这些性质[@carneiro2019]。@fig:tstr-universes展示了这些阶段。

::: figure fig:tstr-universes {fig=f7-tstr-universes width=1.0}
Lean的各个宇宙是累积层级的各个阶段。`Prop`是两个真值的集合。`Type 0`是$V_{\kappa_0}$，而`Type 1`是$V_{\kappa_1}$，其中$\kappa_0 < \kappa_1$是不可达基数。少于$\kappa_0$个来自$V_{\kappa_0}$的成员的乘积仍在$V_{\kappa_0}$中，因此`Type 0`对Π封闭。有限集所在的阶段$V_\omega$不够，因为它不包含$\mathbb{N}$。
:::

不可达基数无法回避。Lean能证明$\mathrm{Con}_{\mathsf{ZFC}}$，如下文@prop:tstr-lean-zfc所述。如果ZFC能证明Lean有一个可靠的集合模型，那么ZFC就能证明Lean所证的每一条算术语句都是真的。于是ZFC就能证明$\mathrm{Con}_{\mathsf{ZFC}}$；如果ZFC是一致的，这与@thm:inc-second矛盾。所以Lean的集合模型需要一条超出ZFC的公理。

## 维尔纳定理

用$\mathsf{ZFC}_n$表示ZFC再加上“有$n$个不可达基数”这条公理。维尔纳把宇宙从$\mathrm{Type}_1$开始编号，使$\mathrm{Prop} : \mathrm{Type}_1$成立，因此他的$\mathrm{Type}_1$就是Lean的`Type 0`。用$\mathrm{CIC}_n$表示带有$n$个万有类型$\mathrm{Type}_1, \ldots, \mathrm{Type}_n$的归纳构造演算。维尔纳比较了这两个层级体系的两个方向，其中加入了排中律和两条类型论公理：描述公理（TTDA）和选择公理（TTCA）[@werner1997]。

::: theorem thm:tstr-werner (类型中的集合，集合中的类型：维尔纳的方法) {lean="none: the statement needs models of CIC in ZFC with inaccessible cardinals, which are not defined in Lean"}
1. 如果$\mathsf{ZFC}_{n-1}$一致，那么对于$n \ge 1$，$\mathrm{CIC}_n$加上排中律、TTDA和TTCA也一致。
2. ZFC 可以用$\mathrm{CIC}_3$加上排中律、TTDA 和 TTCA 编码。
:::

该定理未给出证明。第一部分是一个集合模型，如@sec:tstr-set-model所示，其中的宇宙被看作不可达基数处的阶段$V_{\kappa}$（维尔纳定理16）。第二部分按阿克泽尔的方法（@sec:tstr-weak）把一个集合编码为良基树，维尔纳已在Coq中验证过（定理19）。维尔纳指出，这个编码只用两个宇宙，所以带这些公理的$\mathrm{CIC}_2$就足以推出ZFC。对于$n$个不可达基数，维尔纳把编码复制到一个更低的宇宙中，并指出$\mathsf{ZFC}_n$可以在$\mathrm{CIC}_{n+2}$中用排中律和TTDA编码（定理20）。这个结果是预料之中的：证明复制后的对象是不可达基数的论证尚未在Coq中完成。@fig:tstr-werner展示了两个方向。

::: figure fig:tstr-werner {fig=f7-tstr-werner width=1.0}
@thm:tstr-werner的两个方向：左边是集合论$\mathsf{ZFC}_0, \mathsf{ZFC}_1, \mathsf{ZFC}_2$，右边是类型论$\mathrm{CIC}_1$到$\mathrm{CIC}_4$。从$\mathsf{ZFC}_n$指向$\mathrm{CIC}_{n+1}$的箭头表示一个集合模型。从$\mathrm{CIC}_{n+2}$指向$\mathsf{ZFC}_n$的箭头表示一个编码，维尔纳预见了$n \ge 1$情形下的这种编码。如果这些预见的箭头都成立，两条阶梯就交错排列，因此它们的并集是等一致的。
:::

## 卡内罗的Lean模型

卡内罗写出了Lean 3的类型理论，并为其构建了集合模型[@carneiro2019]。

::: theorem thm:tstr-carneiro (Lean的集合模型：卡内罗的方法) {lean="none: the set model of Lean with strong limit cardinals is not defined in Lean"}
设$\kappa_0 < \kappa_1 < \cdots$为强极限基数，其中足够多的是不可达基数。把`Prop`读作$\{\emptyset, \{\emptyset\}\}$，把`Type u`读作$V_{\kappa_u}$，就得到Lean 3类型理论（带三条公理）中每个推导的可靠模型。因此，如果带有“对每个$n$，存在$n$个不可达基数”这条公理的ZFC是一致的，那么Lean也一致（推论6.8）。
:::

该定理未给出证明，它就是@thm:lkern-carneiro的第一部分。证明$\bot$只用到有限多个宇宙，所以有限多个不可达基数就够了。卡内罗没有确定不可达基数的确切个数。

::: proposition prop:tstr-lean-zfc (Lean比ZFC更强) {lean="none: this library has only the facts on an inaccessible cardinal, not the statement that ZFC is consistent"}
Lean能证明ZFC的一致性。更确切地说，带$n + 2$个宇宙的Lean能证明$\mathrm{Con}_{\mathsf{ZFC}_n}$。
:::

该命题未给出证明。卡内罗之所以这样断言，是因为维尔纳的集合论编码只需稍作改动就已在Lean中重现[@carneiro2019]。借助@thm:tstr-carneiro，Lean就位于@fig:tstr-opening的阶梯上。

## Mathlib库

Mathlib在Lean内部构建集合模型。类型`PSet.{u}`是一个带构造子`PSet.mk`的结构，该构造子接受一个类型`α : Type u`和一个函数`α → PSet.{u}`。它是树的W类型，而`ZFSet.{u}`是它关于外延相等的商类型。定理`Cardinal.IsInaccessible.univ`说明基数`Cardinal.univ.{u, v}`不可达。这个基数是从更高宇宙的视角所见的`Type u`的基数个数。在集合模型中，它就是不可达基数$\kappa_u$。@exr:tstr-lean-zfset给出了这两个名称及其宇宙层级。

::: check chk:tstr-strength
1. 为什么`ZFSet.{0}`位于`Type 1`中，而不在`Type 0`中？
2. 根据@thm:tstr-werner，一个$\mathrm{CIC}_3$的集合模型使用哪些不可达基数？
:::
