---
title: 证明一致性的两种方法
---

具有空类型$\bot$ 的类型论是一致的，当没有闭项具有类型$\bot$。通过 Curry-Howard 对应，这样的项是假的证明。本节给出证明一致性的两种方法，并说明每种方法为何需要更强的理论。

## 相对一致性

哥德尔第二定理限制了一切一致性证明。对公理集合可判定的理论$T$，F2 用$\mathrm{Con}_T$表示算术中的那个句子，它声称$T$ 推不出$0 = 1$。

若皮亚诺算术证明$\mathrm{Con}_S \to \mathrm{Con}_T$，则理论$T$ 相对于理论$S$ **相对一致**，或称相对于$S$ 一致。此时$T$ 中的矛盾会经一次计算导出$S$ 中的矛盾。**一致性强度**用这一关系给理论排序。若$T$ 相对于$S$ 一致，则$S$ 至少和$T$ 一样强；若两者相互相对一致，则二者等强。若$S$ 证明$\mathrm{Con}_T$，则$S$ 比$T$ 强。

::: proposition prop:tstr-second-incompleteness (一致性证明还需要更多) {lean="none: Mathlib does not have the second incompleteness theorem"}
设$T$ 是一致理论，公理集合可判定，并能解释皮亚诺算术。若理论$S$ 证明$\mathrm{Con}_T$，则$T$ 不能证明$S$ 所证明的全部算术句子。特别地，$T$ 不能证明$\mathrm{Con}_T$。
:::

::: proof
如果$T$证明了$S$所证明的所有算术语句，那么$T$将证明$\mathrm{Con}_T$。这与@thm:inc-second矛盾。至于第6章的$\mathsf{PA}_2$，该定理通过它对算术的解释适用于$T$，因为可导出条件对每个这样的$T$都成立。
:::

## 归一化与模型

@fig:tstr-two-ways展示了这两种方法。

::: figure fig:tstr-two-ways {fig=f7-tstr-two-ways width=1.0}
证明不存在类型为$\bot$的闭项的两种方法。左：用归一化方法。闭项会归约为一个类型为$\bot$的闭正规项，而闭正规项的形状排除了它。右：用模型方法。该闭项会在解释$\bot$的集合中取一个值，而这个集合是空的。每种方法下方各附一例，以及书写其证明所依据的理论。
:::

第一种方法用正规形。第3章证明了简单类型演算中没有类型为$\bot$的闭项（@prop:cuho-consistency），第6章证明了系统F中也没有（@thm:girsn-consistency）。下面的定理是这些证明的共同形式。

::: theorem thm:tstr-normalization-consistency (由归一化得出的一致性)
设$T$是一个类型论，它有一种没有构造子的归纳类型$\bot$。假设：

1. 每个有类型的闭项都归约到正规形；
2. 归约保持类型（主语归约）；
3. 一个类型为归纳类型的闭正规项，其头部是一个构造子。

那么不存在类型为$\bot$的闭项。
:::

::: proof
设$t$是类型为$\bot$的闭项。由条件1，$t$归约为正规形$t'$，且$t'$是闭的，因为归约不引入自由变量。由条件2，$t'$的类型是$\bot$。由条件3，$t'$的头部是$\bot$的构造子。这样的构造子不存在，所以这样的$t$也不存在。
:::

::: lean thm:tstr-normalization-consistency
:::

第二种方法用模型。它把每种类型解释为一个集合，把每个闭项解释为其类型的集合中的一个元素，使各条规则成立。它把$\bot$解释为空集。那么类型为$\bot$的闭项就会是$\emptyset$的一个元素。@sec:tstr-set-model构造这样的模型。

## 每种方法的代价

由@prop:tstr-second-incompleteness，每种方法都需要一个理论$S$，它证明的内容比$T$更多。用归一化，代价在条件1。皮亚诺算术不能证明系统T的所有项都归一化，因为系统T恰好定义了它的可证全函数（@thm:indt-system-t-pa）。二阶算术不能证明系统F的所有项都归一化（@thm:girsn-unprovable）。用模型，代价在宇宙所需的集合上。@sec:tstr-strength表明，Lean的集合模型需要不可达基数，而ZFC无法证明它们存在。

::: check chk:tstr-ways
1. 为什么类型论$T$不能就是书写@thm:tstr-normalization-consistency的证明的理论$S$？
2. 理论$S$证明了$\mathrm{Con}_T$。$T$相对于$S$一定一致吗？
:::
