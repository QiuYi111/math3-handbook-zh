---
title: 三个公理
---

Lean 在其库`Init`中声明了四个安全公理，以及八个仅供编译器使用的`unsafe`公理，如`lcProof`，内核会在安全声明中拒绝它们。这四个中，`sorryAx`表示缺少证明（@sec:lkern-trust）。其余三个是 F4 的标准公理（@def:tac-standard-axioms）。本节证明 F4 承诺过的 Diaconescu 定理（@prop:tac-em-from-choice）：选择公理加上另外两个公理，可以推出排中律。

## 公理

这些是三个声明，如 Lean 4.36.0 版本文件`Init/Core.lean`和`Init/Prelude.lean`中所示：

```lean
axiom propext {a b : Prop} : (a ↔ b) → a = b
axiom Quot.sound : ∀ {α : Sort u} {r : α → α → Prop} {a b : α},
    r a b → Eq (Quot.mk r a) (Quot.mk r b)
axiom Classical.choice {α : Sort u} : Nonempty α → α
```

对内核来说，每一个都是一个`axiomDecl`（@def:lkern-environment）：有类型、没有值，什么也不会展开它。

公理`propext`（@def:sfq-propext）说，两个等价的命题相等。公理`Classical.choice`接受一个$A$有元素的证明和一个命题`Nonempty A`的证明，并给出$A$的一个元素。由于`Nonempty A`的所有证明都相等（@prop:lkern-proof-irrelevance），`Classical.choice`在每次调用中为每个非空类型选同一个元素。

库用它定义了`Classical.choose`。对于在$A$上的谓词$P$和$\exists x,\ P\,x$的证明$h$，项`Classical.choose h`是$A$的一个元素，`Classical.choose_spec h`证明它满足性质$P$。

## Diaconescu 定理

::: theorem thm:lkern-diaconescu (迪亚科内斯库)
在 Lean 的类型论中，借助公理`Classical.choice`和`propext`以及函数外延性，每个命题$p$都满足$p \vee \neg p$。
:::

::: proof
在`Prop`上定义两个谓词：

$$
U\,x := (x = \mathrm{True}) \vee p, \qquad V\,x := (x = \mathrm{False}) \vee p .
$$ {#eq:lkern-diaconescu-uv}

两者都有元素：$U\,\mathrm{True}$由它的左边成立，$V\,\mathrm{False}$由它的左边成立。设$h_U$和$h_V$是这两个存在性证明，并设$u := \mathrm{choose}\,h_U$和$v := \mathrm{choose}\,h_V$，于是由`choose_spec`可得$U\,u$和$V\,v$。

首先，$p$蕴含$u = v$。假设$p$。那么对每个$x$，由各自的右边可知$U\,x$和$V\,x$都成立，所以$U\,x \leftrightarrow V\,x$成立，`propext`给出$U\,x = V\,x$。函数外延性给出$U = V$。现在在项$\mathrm{choose}\,h_U$中把$U$用$V$改写：它变成$\mathrm{choose}\,h'$，其中$h'$是$\exists x,\ V\,x$的证明。由证明无关性$h' \equiv h_V$，所以$u = \mathrm{choose}\,h' = \mathrm{choose}\,h_V = v$。

接下来，看两个事实$U\,u$和$V\,v$。如果其中任一式的右边成立，那么$p$成立，从而$p \vee \neg p$成立。否则$u = \mathrm{True}$和$v = \mathrm{False}$。于是$u \neq v$，因为$\mathrm{True} = \mathrm{False}$会把`True`的证明变成`False`的证明。由第一部分，$p$会给出$u = v$，所以$\neg p$成立，从而$p \vee \neg p$再次成立。
:::

::: lean thm:lkern-diaconescu
:::

证明用到了三个公理：`Classical.choice`用在$u$和$v$中，`propext`用在$U\,x = V\,x$中，`Quot.sound`通过@thm:lkern-funext用在函数外延性中。它还用了证明无关性，这是内核的一条规则，不是公理。@fig:lkern-diaconescu画出两种情况。选择函数分不清自己处在哪种情况，但它的两个答案告诉了我们。这就是 **Diaconescu 定理** 所指的定理；Diaconescu 在拓扑斯中证明了它[@diaconescu1975]，在拓扑斯中选择公理使逻辑成为布尔逻辑。

::: figure fig:lkern-diaconescu {fig=f7-lkern-diaconescu width=1.0}
Diaconescu 证明中的两个谓词，各自画成它成立的命题区域，并标出了`True`和`False`。左边，$p$为假：$U$只在`True`上成立，$V$只在`False`上成立，选择选取了$u = \mathrm{True}$和$v = \mathrm{False}$，二者不同。右边，$p$为真：$U$和$V$在所有命题上都成立且相等，所以选择相等。
:::

所以 Lean 的逻辑是经典逻辑。实例`Classical.propDecidable`借助`Classical.choice`使每个命题可判定，但背后没有算法，所以使用它的代码必须标为`noncomputable`。

## Classical.em 逐行解读

库在文件`Init/Classical.lean`中，用同样的论证证明了名为`Classical.em`的定理：

```lean
theorem em (p : Prop) : p ∨ ¬p :=
  let U (x : Prop) : Prop := x = True ∨ p
  let V (x : Prop) : Prop := x = False ∨ p
  have exU : ∃ x, U x := ⟨True, Or.inl rfl⟩
  have exV : ∃ x, V x := ⟨False, Or.inl rfl⟩
  let u : Prop := choose exU
  let v : Prop := choose exV
  have u_def : U u := choose_spec exU
  have v_def : V v := choose_spec exV
  have not_uv_or_p : u ≠ v ∨ p :=
    match u_def, v_def with
    | Or.inr h, _ => Or.inr h
    | _, Or.inr h => Or.inr h
    | Or.inl hut, Or.inl hvf =>
      have hne : u ≠ v := by simp [hvf, hut]
      Or.inl hne
  have p_implies_uv : p → u = v :=
    fun hp =>
    have hpred : U = V :=
      funext fun x =>
        have hl : (x = True ∨ p) → (x = False ∨ p) :=
          fun _ => Or.inr hp
        have hr : (x = False ∨ p) → (x = True ∨ p) :=
          fun _ => Or.inr hp
        show (x = True ∨ p) = (x = False ∨ p) from
          propext (Iff.intro hl hr)
    have h₀ : ∀ exU exV, @choose _ U exU = @choose _ V exV := by
      rw [hpred]; intros; rfl
    show u = v from h₀ _ _
  match not_uv_or_p with
  | Or.inl hne => Or.inr (mt p_implies_uv hne)
  | Or.inr h   => Or.inl h
```

::: proposition prop:lkern-em-classical (经典.em) {lean="none: the statement is about a proof term and the output of print axioms, which a statement in Lean cannot express"}
Lean 4.36.0 中的项`Classical.em`是@thm:lkern-diaconescu的证明，而`#print axioms Classical.em`输出`[propext, Classical.choice, Quot.sound]`。
:::

::: proof
逐行读这个项。两个`let`定义了@eq:lkern-diaconescu-uv的$U$和$V$；对内核来说，它们是`letE`结点，由 ζ 步移除。两个`have`是存在性证明$h_U$和$h_V$，`u`、`v`、`u_def`和`v_def`是选择及其性质。项`not_uv_or_p`是证明第二部分的分情况讨论：`match`变成`Or`的递归子的应用，而策略`simp`从$u = \mathrm{True}$和$v = \mathrm{False}$证明$u \neq v$。项`p_implies_uv`是第一部分：`hpred`由`funext`和`propext`得到类型$U = V$，`h₀`用`rw`把$U$改写为$V$。改写后两边都是$\exists x,\ V\,x$的一个证明的`choose`，`rfl`用证明无关性关闭目标。最后，`match`把两部分合起来，其中`mt`用于逆否命题。常量`choose`和`choose_spec`依赖`Classical.choice`，`funext`依赖`Quot.sound`（@thm:lkern-funext）；`propext`以名字被使用。项中的其他常量，包括`simp`证明中用到的那些，都不引入新的公理，这一点由`#print axioms`对每个常量逐一显示。所以列表就是这三个公理。
:::

::: check chk:lkern-axioms
1. 证明@thm:lkern-diaconescu在步骤$U = V$中使用了三个公理中的哪一个？
2. 为何证明需要$\mathrm{choose}\,h' = \mathrm{choose}\,h_V$来支持两个证明$h'$和$h_V$？是哪个核规则提供了它？
:::
