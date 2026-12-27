---
title: 非直谓的 Prop
---

由@prop:univ-imax-prop，以`Prop`为余域的Π型无论定义域是什么都是命题。因此`Prop`打破了塔的规则：对宇宙作量化会上升一层。本节陈述这条规则，说明它带来了什么，并指出其代价：大多数命题不能拆开来得到数据。

## 一个包含自身量词的宇宙

如果对任意宇宙中的任意类型$A$，当在$x : A$下且$B : U$时，总有$\Pi x{:}A.\,B : U$，那么宇宙$U$就称为**非直谓宇宙**。构造演算的宇宙$*$由规则$(\square, *)$（@def:dept-coc）而是非直谓的；在 Lean 中，由`Prop`取代它的位置。

::: proposition prop:univ-prop-impredicative (Prop 是非直谓的)
如果$\Gamma \vdash A : \mathrm{Sort}\,u$且$\Gamma, x : A \vdash B : \mathrm{Prop}$，那么对任意层级$u$，都有$\Gamma \vdash \Pi x{:}A.\,B : \mathrm{Prop}$。特别地，`∀ p : Prop, p → p`是一个命题，下面这个也是：
```lean
def PAnd (a b : Prop) : Prop := ∀ c : Prop, (a → b → c) → c
```
对所有命题`a`和`b`，`PAnd a b ↔ a ∧ b`成立。
:::

::: proof
由@def:univ-imax，该Π型位于`Sort (imax u 0)`，而$\mathrm{imax}\,u\,0 = 0$，所以它位于`Prop`。`PAnd`的主体是以`c : Prop`为变量的命题上的Π型，所以它是一个命题，尽管`Prop : Type`。对于等价性，`PAnd a b`的证明`h`给出`h (a ∧ b) And.intro : a ∧ b`。反过来，由`x : a`和`y : b`，项`fun c k => k x y`证明了`PAnd a b`。
:::

::: lean prop:univ-prop-impredicative
:::

@fig:univ-prop把两类量词放在一起对比。

::: figure fig:univ-prop {fig=f7-univ-prop width=1.0}
Π型落在哪里。左边，`∀ α : Type, α → α`对`Type`量化，落在`Type 1`，即上升一层，用沿塔向上的箭头表示。右边，`∀ α : Type, Nonempty α → Nonempty α`的变量取自`Type`，落在`Prop`，箭头向下；而`∀ p : Prop, p → p`的变量取自`Prop`，停留原地，画成一个环。
:::

## 收获

第五章的编码在`Prop`中都能进行。@prop:sysf-connectives中的联结词，连同$A \wedge B = \forall X.\,(A \to B \to X) \to X$和$\bot = \forall X.\,X$，成为 Lean 中的命题`PAnd a b`和`∀ c : Prop, c`，而且证明相同。系统 F 就是立方体中的系统 λ2，而 λ2 包含在构造演算中，所以系统 F 的每个类型都是`Prop`中的一个命题。

这条规则还允许一个命题对所有命题作量化。排中律`∀ p : Prop, p ∨ ¬p`是一个命题，因此可以像其他命题一样，作为公理或假设。

## 代价

雷诺兹证明了，系统 F 的类型没有这样的模型：其中每个类型都是它全部值的集合（@thm:sysf-reynolds）。对于`Prop`，Lean 避开了这个问题：证明不携带信息，模型可以把每个命题读成一个至多有一个元素的集合。这样的集合之积也至多有一个元素，所以非直谓规则在这里没有危害。这种解读禁止了一件事：一个把命题的证明变成数据、并能分辨两个不同证明的函数。

归纳类型的递归子把它的项映射到一个动机。对于`Prop`中的一个类型，一个映到`Sort u`并带有$u \ge 1$的动机，会把证明映射为数据。把归纳命题消去到`Prop`以外的宇宙，称为**大消去**。Lean 只允许对@sec:univ-irrelevance中的命题做大消去。对其余命题，递归子的动机必须落在`Prop`中：Lean 打印出的`@Or.rec`的类型以`∀ {a b : Prop} {motive : a ∨ b → Prop}`开头。

::: theorem thm:univ-no-large-or (Or 没有大消去)
为 Lean 添加一个`Or`的递归子，它的动机可以落在任意类型中，并附上它的两条 ι 规则。于是`true ≡ false`在`Bool`中，每个类型都有一个项。
:::

::: proof
设`f : True ∨ True → Bool`是动机为`fun _ => Bool`、两个分支为`fun _ => true`和`fun _ => false`的递归子。由 ι 规则，`f (Or.inl trivial) ≡ true`，`f (Or.inr trivial) ≡ false`。`Or.inl trivial`和`Or.inr trivial`这两个证明具有相同的类型，而该类型是命题，所以由证明无关性（@sec:univ-irrelevance），它们定义相等。因此`true ≡ f (Or.inl trivial) ≡ f (Or.inr trivial) ≡ false`。于是`rfl : true = false`，而动机为`fun _ => Prop`的函数`Bool.rec False True : Bool → Prop`把`true`映到`True`，把`false`映到`False`，所以它把`True`的证明变成`False`的证明。由`False`，`False.rec`给出每个类型的项。
:::

::: lean thm:univ-no-large-or
:::

这个证明只用到了证明无关性和两个不同的闭证明。若只有命题印证无关性（@prop:typ-proof-irrelevance），由`congrArg f`可得`true = false`，结论相同。第 8 章对`Or`到`Type`（@exr:indt-paulinmohring1993）用过同样的论证。所以 Lean 必须二选一：要么证明是无关的，要么带两个构造子的命题可以消去到`Type`。Lean 选择了前者。

::: check chk:univ-prop
1. `∀ α : Type 3, Nonempty α`在哪个宇宙中？
2. 把`∃ x, p x`写成一个非直谓的命题，仿照`PAnd`的写法。
:::
