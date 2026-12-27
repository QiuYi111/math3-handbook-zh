---
title: 递归与数学归纳法
---

在`ℕ`上定义的函数，如果能对`0`和`n + 1`各写一种情况，就是递归：其中`n + 1`这种情况要用到`n`处的值。F1 证明了这样的定义恰好给出一个函数（@thm:recursion-theorem）。在 Lean 中，这个定理就内置在每个归纳类型里，叫做它的递归器。本节展示递归器，并从中找出归纳法。

## 结构递归

阶乘对`ℕ`的每个构造函数各有一种情况。

```lean
def F4.fact : ℕ → ℕ
  | 0 => 1
  | n + 1 => (n + 1) * F4.fact n

#eval F4.fact 4
```

```text
24
```

第二种情况中的调用`F4.fact n`作用在`n`上，也就是模式`n + 1`中构造函数`succ`的参数。如果每次递归调用都作用在某个构造函数从该模式中取出的参数上，这种递归就是**结构递归**。它总会停止，因为每次调用都会在参数树中向下走一个构造函数，而参数树是有限的。@fig:typ-recursor-flow展示了`F4.fact 4`的计算过程。

::: figure fig:typ-recursor-flow {fig=f4-typ-recursor-flow width=1.0}
`F4.fact 4`的计算。往下走时，每一步都用情况`n + 1`，并求`n`处的值，直到情况`0`给出`1`。往上走时，每一步都做乘法：`1`，`1`，`2`，`6`，`24`。
:::

函数`BTree.sum`和`BTree.mirror`的@sec:typ-inductive也是结构性的：每个函数在子树`l`和`r`上递归调用自身，而这些子树是构造器`node`的参数。

## 递归器

对于每个归纳类型，Lean 都会生成一个函数，就是递归器；这个类型上的所有结构递归都由它构建。对于`ℕ`，它就是`Nat.rec`。

```lean
#check @Nat.rec
```

```text
@Nat.rec : {motive : ℕ → Sort u_1} → motive Nat.zero → ((n : ℕ) → motive n → motive n.succ) → (t : ℕ) → motive t
```

::: definition def:typ-recursor (递归器) {lean="none: Lean makes a recursor for each inductive type, and no one declaration defines the notion"}
归纳类型$T$的**递归器**接受一个类型族`motive : T → Sort u`，以及每个构造函数对应的一个函数。对于由某个构造函数构造的项，这个构造函数对应的函数会根据其参数在$T$中的值，给出“动机”在这个项处的值。递归器返回一个依赖函数`(t : T) → motive t`。当它作用在由某个构造函数构造的项上时，就会用该构造函数对应的函数进行计算。
:::

对于`ℕ`，递归器接受一个`0`处的值`z`和一个步进函数`s`，返回函数`f`，并满足`f 0 = z`和`f (n + 1) = s n (f n)`。这两个等式按计算成立。当动机不依赖于`n`时，动机就是一个类型`α`；这就是 F1 中的递归定理，这里的步进函数还可以看到`n`。

::: theorem thm:typ-nat-rec (ℕ 的递归器)
设`α`为一种类型，并设`z : α`和`s : ℕ → α → α`。函数`f = Nat.rec z s`对每个`n`满足`f 0 = z`和`f (n + 1) = s n (f n)`。每个满足`g 0 = z`和`g (n + 1) = s n (g n)`的函数`g : ℕ → α`对每个`n`都等于`f`。
:::

::: proof
由计算可知两个等式成立，因此`rfl`证明了它们。为证唯一性，对`n`作归纳，对每个`n`证明`g n = f n`。当`0`时，两边都是`z`。若`g k = f k`，则`g (k + 1) = s k (g k) = s k (f k) = f (k + 1)`。然后`funext`把每个`n`处的等式转化为函数的等式。

```lean
theorem F4.nat_rec_unique {α : Type} (z : α) (s : ℕ → α → α)
    (g : ℕ → α) (h0 : g 0 = z) (hs : ∀ n, g (n + 1) = s n (g n)) :
    g = fun n => Nat.rec (motive := fun _ => α) z s n := by
  funext n
  induction n with
  | zero => exact h0
  | succ k ih => exact (hs k).trans (congrArg (s k) ih)
```
:::

阶乘是`Nat.rec 1 (fun n r => (n + 1) * r)`。Lean 依据两种情况，借助递归器，用少量步骤构造出`F4.fact`的定义。用递归器给出的定义表述简短，却不易阅读；等式则易于阅读。这正是你写出各种情况、而由 Lean 写出递归器的原因。

## 归纳是对 Prop 进行递归

取一个取值为命题的动机：`motive = P`且`P : ℕ → Prop`。那么`Nat.rec`接受`P 0`的一个证明，并对每个`n`，接受一个从`P n`的证明到`P (n + 1)`的证明的函数。它返回每个`n`对应的`P n`的证明。这就是F1第7章的归纳原理。

```lean
theorem F4.induction (P : ℕ → Prop) (h0 : P 0)
    (hs : ∀ n, P n → P (n + 1)) : ∀ n, P n :=
  fun n => Nat.rec (motive := P) h0 hs n
```

所以归纳证明是一种取值为证明的递归。F1 中的策略`induction`构造这个项：它的情况`zero`给出第一个参数，情况`succ`给出步骤，其中`ih`是`k`处的值。每个归纳类型都以同样的方式拥有自己的归纳原理。`BTree`的递归器就是对树的归纳。它有一个针对`leaf`的情况，还有一个针对`node`的情况，后者有两个假设，分别对应两个子树。

## 按度量进行递归

并非所有递归都沿构造器向下。欧几里得算法会对`n % m`调用自身，它比`m`小，但不是它的一部分。因此 Lean 要求给出一个度量，即每次调用都会减小的自然数，并要求给出它确实减小的证明。

```lean
def F4.gcd : ℕ → ℕ → ℕ
  | 0, n => n
  | m + 1, n => F4.gcd (n % (m + 1)) (m + 1)
termination_by m _ => m
decreasing_by exact Nat.mod_lt _ (Nat.succ_pos m)

#eval F4.gcd 84 36
```

```text
12
```

第`termination_by`行给出度量，即第一个参数。第`decreasing_by`行证明调用中的第一个参数`n % (m + 1)`小于`m + 1`。接着 Lean 按度量进行递归来构造该函数，最终仍是结构递归。如果没有 Lean 找到或你给出的度量，Lean 会拒绝该定义：Lean 中的函数必须对每个参数都终止，否则就可能证明`False`。@exr:typ-ackermann需要以两个数为度量的度量，先按第一个数比较，再按第二个数比较。

::: check chk:typ-recursion
1. 在`BTree`上进行结构递归时，它可以对`BTree.node l a r`中的哪些参数调用自身？
2. 写出函数$n \mapsto 2^n$在`Nat.rec`中的动机和两个参数。
3. 为什么 Lean 中的每个函数都必须对每个参数终止？
:::
