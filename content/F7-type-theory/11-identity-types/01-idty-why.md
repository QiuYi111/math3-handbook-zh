---
title: 相等作为一种类型
---

类型论有两种相等关系。第一种是定义相等，即$\equiv$中的@def:dept-conversion关系。当两个项计算到同一形式时成立，这种相等由内核判定，用户无需写出证明。在Lean中，$2 + 2 \equiv 4$和$(\lambda x{:}\mathrm{Nat}.\,x + 0)\,n \equiv n$成立，因为δ步、β步以及ι步将两边都化为相同的归约形式。第二种是命题相等：一种类型$a = b$，其项是证明。它是一个可能需要通过归纳法来证明的陈述，例如$0 + n = n$对变量$n$（@prop:cic-nat-add）的证明。第九章的内核接受$\mathrm{Eq.refl}\,\mathrm{Nat}\,n$作为$n + 0 = n$的证明，而拒绝$0 + n = n$，这种区别正是两种相等关系之间的区别。

在Lean中，第二种类型是归纳族。

```lean
inductive Eq {α : Sort u} (a : α) : α → Prop
  | refl : Eq a a
```

parameter $a$和一个索引。它在@def:indt-family的意义下构成一个族。构造函数`Eq.refl a`只构造`a = a`的证明，别无其他，因此变量`b`的`a = b`的证明只能借助假设存在。归纳函数`Eq.rec`遵循@def:indt-recursor的规定。启用选项`pp.proofs`时，Lean 4.36.0 会打印

```text
@Eq.rec : {α : Sort u_2} → {a : α} → {motive : (a_1 : α) → a = a_1 → Sort u_1} →
  motive a (Eq.refl a) → {a_1 : α} → (t : a = a_1) → motive a_1 t
```

动机取决于终点$a_1$和证明$t$，且一个次要前提为`refl`的情况。因此，要证明每一个$b$和每一个$a = b$的证明所具有的性质，只需证明它在$b$设为$a$、证明设为`refl`的情况下成立。这就是等式的归纳原理。

在 Lean 中，每次使用等式最终都归结为这个递归器。重写 `rw [h]`（已知 `h : a = b`）构造出项 `Eq.mpr (congrArg P h) ?new`（@prop:tac-rw-is-eq-rec），而 `Eq.mpr` 是 `Eq.rec` 的应用。对称性、传递性和同余性都是通过 `Eq.rec` 定义的。项 `h ▸ e` 将 `e : P a` 变为 `P b`，它是 `Eq.rec` 配以动机 `fun x _ => P x`。

递归器说明如何使用$a = b$的证明。它并未明确说明这样的证明是什么，这个问题有精确的形式。设$p$和$q$是$a = b$的两个证明。是否存在$p = q$的证明？在Lean中，答案是根据定义成立的：`Eq`存在于`Prop`中，且同一命题的两个证明在定义上相等。因此，`example (p q : a = b) : p = q := rfl`被接受。但这一答案来自Lean的证明无关规则，而非归纳声明本身。在`Type`中声明相同的族，如同马丁-洛夫所做，规则则无法给出$p = q$的证明，如第11.4节所示。

马丁-洛夫的类型理论[@martinlof1975; @martinlof1984]没有`Prop`。其等式类型存在于类型的宇宙中，其递归器可以消去到任意类型。本章其余部分研究这一等式类型。

::: check chk:idty-why
1. 在第九章的内核中，等式$n + 0 = n$和$0 + n = n$中哪一个有证明$\mathrm{Eq.refl}\,\mathrm{Nat}\,n$？为什么？
2. 写出当 `e : P a` 和 `h : a = b` 时 `h ▸ e` 所用的 `Eq.rec` 的动机。
:::
