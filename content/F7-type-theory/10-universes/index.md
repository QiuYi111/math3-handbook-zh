---
title: 宇宙、非直谓性与证明无关性
---

F4 把 Lean 的宇宙看作一叠：先是 `Prop`，再是 `Type`，再是 `Type 1`，每一个都是下一个的项。F4 指出，带有包含所有类型的那个类型的类型论是不一致的，并把证明留给本卷（@prop:typ-no-type-in-type）。本章给出这个证明，并解释 Lean 用什么规则代替“包含所有类型的类型”（@fig:univ-opening）。

::: figure fig:univ-opening {fig=f7-univ-opening width=1.0}
Lean 的宇宙及其部分类型。`Prop`包含陈述，其中`∀ p : Prop, p → p`对`Prop`进行量化，并在其中保持。`Type`包含`ℕ`、`ℕ → Prop`和`Bool`。`Type 1`包含`Type`和`∀ α : Type, α → α`，其中`Type`进行量化，并向上提升一个层级。每个宇宙都是其上一层次宇宙的一个项。
:::

Go 包 `examples/F7/univ` 判定层级表达式的不等式，并对归纳声明运行大消去测试。它还在第 7 章的检查器里、带一个包含所有类型的类型，检查 Hurkens 的项，该在此处永远归约而不到头。Lean 4.36.0 检查本章的宇宙，还检查一个证明：若每个类型都有代码的宇宙，则给出 `False`。

## 目标

学完本章后，你可以：

- 能区分作为类型的宇宙与作为代码的宇宙，并说明累积性带来了什么、`ULift` 在其中起了什么作用；
- 在 Lean 中用 `imax` 计算 Π-类型的宇宙，并判定层级表达式之间的不等式；
- 解释为什么以 `Prop` 为余域的 Π-类型是命题，以及这样做给出了什么、付出了什么代价；
- 逐项跟随 Hurkens 对 Girard 悖论项的表述，并说明为什么那个项没有正规形；
- 陈述定义性证明无关性，并判定哪些归纳命题可以消去到 `Type`；
- 把一个宇宙读作大小不可达的集合。

## 先决条件

从 F4 出发，需要 Lean 的宇宙（@def:typ-universe）、证明无关性（@prop:typ-proof-irrelevance）和归纳类型。从第 5 章出发，需要系统 F 中数据和联结词的编码（@def:sysf-encoding、@prop:sysf-connectives）。从第 7 章出发，需要纯类型系统（@def:dept-pts）、它们的性质（@lem:dept-pts-basic、@thm:dept-subject-reduction）以及构造演算（@def:dept-coc）。从第 8 章出发，需要归纳声明和递归子（@def:indt-declaration、@def:indt-recursor）。
