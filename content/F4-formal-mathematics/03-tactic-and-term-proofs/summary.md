---
title: 本章小结
---

- 策略状态是一组目标。每个目标由一组假设和一个目标类型组成（@def:tac-tactic-state）。策略作用于第一个目标：可以关闭它、改变它，或把它拆成几个目标。
- 每个目标都是项中尚未填上的一个空缺。策略证明填补这些空缺；当没有目标时，这个项就是证明项（@def:tac-proof-term，@def:tac-tactic-proof）。`#print`展示了这一点。
- 每个基本策略都写出一小段项。`intro`写一个`fun`，`apply`写一个应用，`constructor`和`use`写一个构造子。`obtain`写消去规则，`left`和`right`写`∨`的引入规则，`exfalso`写`False`的消去规则。`by_contra`写反证法，`induction`写递归子。
- 项证明直接写出项：使用匿名构造子、`fun`、带模式的`match`，以及`▸`、`have`和`show ... from`（@def:tac-term-proof）。`by`块可以填补项的一部分，`exact`和`refine`把项放入策略证明中。
- `show_term`打印策略块构建的项，`exact?`和`apply?`在库中搜索能关闭目标的引理。
- 相等是归纳类型`Eq`，只有一个构造子`Eq.refl`。重写把目标抽象为一个动机，其项是`Eq.mpr (congrArg P h)`作用于新目标的证明（@prop:tac-rw-is-eq-rec）。`funext`、`ext`、`congr`和`calc`是处理等式的其他工具。
- 长证明借助`have`和`suffices`来组织结构，借助聚焦点`case`、`all_goals`和`<;>`来组织，并给后续用到的假设起名字。
- 解释将源文本转化为一个项，并运行战术（@def:tac-elaboration）。内核检查该项，并将其类型与命题进行比较（@def:tac-proof-kernel）。因此，战术无需信任：这就是德布鲁因准则（@rem:tac-de-bruijn）。@alg:tac-goal-engine的引擎以Go语言展示了这一过程。
- Lean信任三个公理：`propext`、`Quot.sound`和`Classical.choice`（@def:tac-standard-axioms）。排中律是它们的一个定理（@prop:tac-em-from-choice）。`#print axioms`列出定理用到的公理，而用`native_decide`的证明会添加一个信任编译器的公理。
