---
title: 链接：宇宙的大小
---

本节涉及 F3；F3 从集合角度构建了累积层级，并从集合一侧处理 Lean 的宇宙。本节把每个宇宙读成一个集合，并问它有多大。后续章节不依赖本节。

## 宇宙的大小 {#sec:univ-link-f3 link=F3}

F3 已经讲过 Lean 的宇宙，也就是 @def:stl-universe-level 的宇宙层级：`Type u : Type (u + 1)`。一个对 `Type u` 作量化的类型，位于更高一层。本章补充了第 0 层的 `Prop`、含 `imax` 的层级表达式，以及 `Prop` 是非直谓的这一规则。F3 还定义了不可达基数（@def:cum-inaccessible）：一个不可数的正则强极限 $\kappa$。若 $\kappa$ 不可达，则累积层级的阶段 $V_\kappa$ 是 ZFC 的一个模型（@thm:cum-inaccessible-model）。

Lean 的集合模型把类型读作集合，把项读作元素，把 Π-类型读作依赖函数的集合。命题被读作至多有一个元素的集合，所以 `Prop` 被读作两个真值构成的集合 $\{\emptyset, \{\emptyset\}\}$。于是同一命题的所有证明取值相同，这验证了定义性证明无关性（@prop:univ-irrelevance）。以 `Prop` 为余域的 Π-类型是命题，所以模型也把它读作一个真值：若每个因子都非空，就读作 $\{\emptyset\}$；否则读作 $\emptyset$，@sec:tstr-set-model 对此有说明。

`Type u` 被读作 $V_{\kappa_u}$，其中 $\kappa_0 < \kappa_1 < \kappa_2 < \dots$ 是不可达基数。这个宇宙必须对其元素上的 Π-类型封闭。少于 $\kappa$ 个集合的乘积，若每个集合的元素少于 $\kappa$ 个，则当 $\kappa$ 是正则强极限时，这个乘积的元素少于 $\kappa$ 个——不可达性正用在这里。宇宙 `Type u` 是 `Type (u + 1)` 的元素，所以 $V_{\kappa_u} \in V_{\kappa_{u+1}}$，基数必须递增。Carneiro 在带不可达基数的 ZFC 中为 Lean 的类型论构建了这样的模型，每个宇宙对应一个不可达基数 [@carneiro2019]。图 @fig:univ-sizes 画出了这一图景。

::: figure fig:univ-sizes {fig=f7-univ-sizes width=1.0}
集合模型中的 Lean 宇宙。`Prop` 是两个真值构成的集合。`Type`、`Type 1` 和 `Type 2` 是累积层级在不可达基数处的阶段 $V_{\kappa_0} \in V_{\kappa_1} \in V_{\kappa_2}$。每个宇宙都是下一个宇宙的元素，并且对自身元素上的 Π-类型封闭。
:::

Mathlib 在 Lean 内部表述了“小”。对 `α : Type v` 而言，命题 `Small.{u} α` 说的是：`α` 等价于某个 `Type u` 中的类型。在集合模型中，`Small.{u} α` 说的是：`α` 所对应的集合的元素少于 $\kappa_u$ 个。定理 `not_small_type : ¬Small.{u} (Type (max u v))` 说的是：`Type u` 在 `Type u` 中没有副本，这与 $|V_{\kappa_u}| = \kappa_u$ 一致。它是 ZFC 中“所有集合构成的类不是集合”这一规则的类型论形式，而 @thm:univ-hurkens 的 Lean 形式给出了同类的证明。

该模型表明：若带这些不可达基数的 ZFC 一致，则 Lean 一致。这需要 ZFC 之外的强度。Lean 的宇宙中存在 ZFC 的模型（Mathlib 中的 `ZFSet`）。所以在 ZFC 内证明 Lean 一致，就会在 ZFC 内证明 ZFC 一致，这与哥德尔第二定理（@thm:inc-second）矛盾。第 13 章比较 Lean 与集合论的强度。

::: check chk:univ-sizes
1. 在集合模型中，集合`∀ α : Type, Nonempty α → Nonempty α`有多少个成员？
2. 为什么 `Type 0` 不能被读作 $V_\omega$，即遗传有限集构成的集合？
:::
