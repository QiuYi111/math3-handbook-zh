---
title: Lean 中的递归
---

本节展示 Lean 和 Mathlib 中的归纳、递归与不动点。与前面一样，不运行 Lean 也可以阅读本节，正文会逐行解释。所有代码清单都用 Lean 4 和 Mathlib 验证过。

## 归纳

Mathlib 指出，类型`α`上的关系`r : α → α → Prop`是良基础的，写作`WellFounded r`。该定义说每个元素都是可达的：从它出发不可能无限向下。Mathlib 证明这等价于@def:tfr-well-founded，即每个非空集合都有极小元。

```lean
example {α : Type} (r : α → α → Prop) (hr : WellFounded r) (P : α → Prop)
    (h : ∀ x, (∀ y, r y x → P y) → P x) (a : α) : P a :=
  hr.induction a h

example (P : Ordinal → Prop) (h : ∀ o, (∀ o' < o, P o') → P o) (o : Ordinal) : P o :=
  WellFoundedLT.induction o h

example : WellFounded (fun x y : ZFSet => x ∈ y) :=
  ZFSet.mem_wf
```

第一个例子是@prop:tfr-well-founded-induction，用性质`P`代替集合$X$。假设`h`是说：如果`P`在`x`的每个前驱`y`处成立，那么在`x`处也成立。第二个例子是 Mathlib 序数中@thm:tfr-induction的第 2 部分。名称表明`<`在`Ordinal`上是良基础的，而`WellFoundedLT.induction`是对它的归纳。第三个例子是@prop:tfr-epsilon-well-founded的第 1 部分：Mathlib 的 ZFC 模型中集合上的属于关系是良基础的。

## 递归

递归定理是`WellFounded.fix`。它接受一条规则`G`，该规则由`x`和`x`在各前驱处的值给出`x`处的值，并返回满足@thm:tfr-recursion-wf的函数$F$。

```lean
example {α β : Type} (r : α → α → Prop) (hr : WellFounded r)
    (G : ∀ x, (∀ y, r y x → β) → β) (x : α) :
    WellFounded.fix (C := fun _ => β) hr G x
      = G x (fun y _ => WellFounded.fix (C := fun _ => β) hr G y) :=
  WellFounded.fix_eq hr G x
```

引理`WellFounded.fix_eq`是该定理的方程：`x`处的值是`G`作用于`x`以及把每个前驱`y`映到其值的函数的结果。这些值属于类型`β`。`G`的第二个参数接收一个证明，即`y`是`x`的前驱，所以它就是限制$F \restriction \operatorname{pred}_R(x)$。参数`(C := fun _ => β)`说明值的类型不依赖于`x`。

## 三种情形

对于序数，Mathlib 用`Ordinal.limitRecOn`给出@prop:tfr-three-cases的三种情形的递归。代码清单用它定义@ex:tfr-iterates的迭代，并检验这三条规则。

```lean
noncomputable def iter (f : Ordinal → Ordinal) (a o : Ordinal) : Ordinal :=
  Ordinal.limitRecOn o a (fun _ b => f b) (fun o _ g => ⨆ x : Set.Iio o, g x.1 x.2)

example (f : Ordinal → Ordinal) (a : Ordinal) : iter f a 0 = a :=
  Ordinal.limitRecOn_zero ..

example (f : Ordinal → Ordinal) (a o : Ordinal) : iter f a (o + 1) = f (iter f a o) :=
  Ordinal.limitRecOn_add_one ..

example (f : Ordinal → Ordinal) (a o : Ordinal) (h : Order.IsSuccLimit o) :
    iter f a o = ⨆ x : Set.Iio o, iter f a x.1 :=
  Ordinal.limitRecOn_limit _ _ _ _ h
```

定义`iter f a o`是$F(o)$在$F(0) = a$和$F(\beta + 1) = f(F(\beta))$处的情形，在极限处取上确界。它在`o`之后的三个参数对应三种情形。`0`处的值是`a`。后继的规则把先前的值`b`送到`f b`。极限`o`的规则接收函数`g`，它给出`o`以下每个序数处的值。该规则返回这些值在`o`以下所有序数组成的集合`Set.Iio o`上的上确界`⨆`。`noncomputable`一词表示 Lean 不能把该定义当作程序运行，因为序数不是有限对象。三个例子陈述了@prop:tfr-three-cases的三条规则，而`Order.IsSuccLimit o`说明`o`是极限。

## 正规函数与不动点

```lean
example (a : Ordinal) : Order.IsNormal (a + ·) :=
  Ordinal.isNormal_add_right a

example (f : Ordinal → Ordinal) (hf : Order.IsNormal f) (a : Ordinal) :
    f (Ordinal.nfp f a) = Ordinal.nfp f a :=
  Ordinal.nfp_fp hf a

example (f : Ordinal → Ordinal) (a : Ordinal) (n : ℕ) : f^[n] a ≤ Ordinal.nfp f a :=
  Ordinal.iterate_le_nfp f a n

example : Ordinal.nfp (Ordinal.omega0 + ·) 0 = Ordinal.omega0 * Ordinal.omega0 :=
  Ordinal.nfp_add_zero Ordinal.omega0

example (f : Ordinal → Ordinal) (hf : Order.IsNormal f) (a : Ordinal) : a ≤ f a :=
  hf.strictMono.le_apply
```

`Order.IsNormal f`的定义是@def:tfr-normal，第一个例子是@ex:tfr-normal-examples的第 1 部分。Mathlib 中的`Ordinal.nfp f a`即下一个不动点，是$\sup_n f^n(a)$，其中用`f^[n] a`表示$f^n(a)$。第二个和第三个例子是@thm:tfr-fixed-point的第 1 部分：它是一个不动点，并且位于每个迭代之上。第四个例子是@sec:tfr-normal：$\alpha \mapsto \omega + \alpha$的第一个不动点是$\omega \cdot \omega = \omega^2$，其中`Ordinal.omega0`是$\omega$。最后一个例子是@ex:tfr-increasing，用于正规函数。

## 没有莫斯托夫斯基坍缩

Mathlib 中没有莫斯托夫斯基坍缩，我们也不给出@thm:tfr-mostowski的代码。它有的是@ex:tfr-collapse-well-order中良序的情形：`Ordinal.type`把良序送到它的序数。`Ordinal.typein`把点送到它下方段的序数，如@sec:wo-lean所示。对于属于关系，`ZFSet.mem_wf`和递归`WellFounded.fix`给出了证明用到的所有部分。

::: check chk:tfr-lean
1. 在`WellFounded.fix`的列表中，`G`的第二个参数的类型是什么？它代表哪一章的集合？
2. 在`iter`的三种情况中，哪一种用到了上确界？是对哪个集合取上确界？
3. `f^[n] a`是什么意思？当`f a = a`时，`Ordinal.nfp f a`是多少？
:::
