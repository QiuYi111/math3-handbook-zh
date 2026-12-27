---
title: 答案与解法
---

## 检查题的答案

::: answer chk:typ-terms
1. `1 / 3 : ℚ` 和 `[1, 2] : List ℝ`。在列表中，第一个项目的类型决定了第二个项目的类型。
2. `ℕ`是类型，不是集合；`3 : ℕ`是对项的判断，不是命题。符号`∈`的右侧需要类型为`Set ℕ`的项，而`{n : ℕ | n < 5}`就是这样的项，所以`3 ∈ {n : ℕ | n < 5}`是关于`Prop`的命题。
3. 在`a`和`b`处：该陈述为`↑a - ↑b < 0`，两个数在相减前均转换为`ℤ`。
:::

::: answer chk:typ-functions
1. `ℕ → Bool → ℕ`.
2. `f a b + c`是`((f a) b) + c`：函数应用的结合方向是从左到右，而且比`+`结合得更紧。`α → β → γ`是`α → (β → γ)`。
3. `7`。这个项把`fun x => x + 3`作用两次于`1`。
:::

::: answer chk:typ-dependent
1. `(n : ℕ) → Fin (n + 1)`是一个依赖函数类型：在`n`处的值的类型是`Fin (n + 1)`，它依赖于`n`。
2. `(x : ℝ) → 0 ≤ x ^ 2`.
3. 第一个参数是`ℕ`，也就是类型`α`。不写`@`时，Lean 通过统一来确定它：函数`fun n => n + 3`和数字`10`必须分别有类型`α → α`和`α`，而`10`是自然数。
:::

::: answer chk:typ-universes
1. `ℕ → Prop : Type`，`Prop → Prop : Type`和`Type → Prop : Type 1`。
2. 两者都在`Type 1`中，并且是同一个项。`α → α`的取值是`Type`中的类型，而不是命题，因此`Prop`的规则不适用；该论证的取值范围是`Type`，而它位于`Type 1`中。
3. `Type`这一项的类型是`Type 1`。规则`Type : Type`会使理论不一致（@prop:typ-no-type-in-type）。
:::

::: answer chk:typ-propositions
1. `fun hpq hnq hp => hnq (hpq hp)`.
2. `p ∧ q → p`.
3. 关于证明`h₁ : p`的命题`P h₁`，可以用`proof_irrel h₁ h₂`重写为`P h₂`。所以，对某个证明成立的命题，对该证明`p`的每个证明也都成立。
:::

::: answer chk:typ-inductive
1. 三：`a`、`b`和`c`。不同的构造函数产生不同的项，且没有其他项。
2. 构造函数是`none`和`some`。这些项是`none`、`some false`和`some true`。
3. 按情况定义需要为每个构造函数设立一个情况，而`False`没有构造函数。因此情况列表为空，定义完毕。
:::

::: answer chk:typ-recursion
1. `l`和`r`的类型都是`BTree`。数字`a`的类型是`ℕ`，不是`BTree`。
2. 动机是`fun _ => ℕ`，`0`处的值是`1`，步进函数是`fun _ r => 2 * r`。
3. 否则，像`f n = f n + 1`这样的定义就会被接受。接着就会得到`f 0 = f 0 + 1`，由此得出`0 = 1`，即`False`的证明。
:::

::: answer chk:typ-defeq
1. 仅`3 * 1 = 3`。在`1 * n`中，第二个参数是变量`n`，所以计算停止。在`n * 1`中，一步得到`n * 0 + n`，然后得到`0 + n`，在此处如@sec:typ-defeq一样停止。
2. 对`0 + n`的计算考察第二个参数`n`，它不是构造器。该命题对`n`的每个取值都成立，但证明需要对`n`归纳。
3. 不能。`decide`需要一个能判定该命题的算法，而Lean没有判定关于所有自然数的命题的算法。它报告找不到`Decidable`的实例。
:::

## 解法

::: solution exr:typ-check-ten
Lean 的回答如下。

```text
7 : ℕ
7 - 10 : ℤ
(1, 2) : ℕ × ℝ
[true, false] : List Bool
fun n => n = 0 : ℕ → Prop
∃ n, n > 3 : Prop
Nat.succ : ℕ → ℕ
(Nat.succ, Nat.pred) : (ℕ → ℕ) × (ℕ → ℕ)
ℕ × Bool : Type
Fin (n : ℕ) : Type
```

没有其他信息时，数字`7`的类型是`ℕ`。`Fin`是从`ℕ`到类型的函数，因此它属于`ℕ → Type`；Lean 打印它时会带上参数名，即`Fin (n : ℕ) : Type`。
:::

::: solution exr:typ-five-funs
例如，每个类型各取一个值：

```lean
#eval (fun (x : ℤ) => 3 * x + 1) (-2)
#eval (fun (p : ℕ × Bool) => (p.2, p.1)) (3, true)
#eval (fun (f : ℕ → ℕ) => f 0 + f 1) (fun n => n + 10)
#eval (fun (g f : ℕ → ℕ) => g ∘ f) (· + 1) (2 * ·) 5
#eval (fun (n : ℕ) => [n, n, n]) 4
```

```text
-5
(true, 3)
21
11
[4, 4, 4]
```
:::

::: hint exr:typ-tautologies
每个项以`fun`开头，并为每个假设命名。对于`¬`，回忆`¬p`是`p → False`。
:::

::: solution exr:typ-tautologies
```lean
example (p q : Prop) : p → q → p := fun hp _ => hp
example (p q : Prop) : p ∧ q → p ∨ q := fun h => Or.inl h.1
example (p q r : Prop) : (p → q → r) → (p → q) → p → r :=
  fun f g hp => f hp (g hp)
example (p : Prop) : ¬(p ∧ ¬p) := fun h => h.2 h.1
example (p q : Prop) : (p ∨ q) ∧ ¬p → q :=
  fun h => h.1.elim (fun hp => (h.2 hp).elim) (fun hq => hq)
```

第三个项是组合逻辑的规则S。在最后一个项中，情况`p`给出`False`，而`False.elim`将其变为`q`。
:::

::: solution exr:typ-universe-of
```lean
#check Bool
#check Bool → Prop
#check Prop → Bool
#check Type → Type
#check ∀ n : ℕ, n = n
#check List Prop
#check List Type
```

```text
Bool : Type
Bool → Prop : Type
Prop → Bool : Type
Type → Type : Type 1
∀ (n : ℕ), n = n : Prop
List Prop : Type
List Type : Type 1
```

只有`∀ n : ℕ, n = n`在`Prop`中。它是一个值为语句的依赖函数类型，因此它是一个语句。类型`Bool → Prop`是值为语句的函数类型；函数类型在`Type`中，因为`Prop`是`Type`中的项。
:::

::: solution exr:typ-curry
```lean
example (p q r : Prop) : (p ∧ q → r) ↔ (p → q → r) :=
  ⟨fun h hp hq => h ⟨hp, hq⟩, fun h hpq => h hpq.1 hpq.2⟩
```

接受一个对的函数`α × β → γ`，相当于依次接受两部分的函数`α → β → γ`。类型`p ∧ q`与`p → q → r`之间的等价正是这种对应：前者是柯里化，后者是去柯里化。
:::

::: hint exr:typ-de-morgan
在第三条定律中，若`p`成立，则`q`必不成立，因此证明`¬q`。
:::

::: solution exr:typ-de-morgan
```lean
example (p q : Prop) : ¬(p ∨ q) ↔ ¬p ∧ ¬q :=
  ⟨fun h => ⟨fun hp => h (Or.inl hp), fun hq => h (Or.inr hq)⟩,
   fun h hpq => hpq.elim h.1 h.2⟩
example (p q : Prop) : ¬p ∨ ¬q → ¬(p ∧ q) :=
  fun h hpq => h.elim (fun hnp => hnp hpq.1) (fun hnq => hnq hpq.2)
example (p q : Prop) : ¬(p ∧ q) → ¬p ∨ ¬q :=
  fun h => (Classical.em p).elim
    (fun hp => Or.inr (fun hq => h ⟨hp, hq⟩))
    (fun hnp => Or.inl hnp)
```

前两条法则不需要公理。在第三条中，项必须在`¬p`和`¬q`之间做出选择，而只有排中律能决定选哪一个。
:::

::: solution exr:typ-exists
```lean
example (P Q : ℕ → Prop) : (∃ x, P x ∧ Q x) → (∃ x, P x) ∧ (∃ x, Q x) :=
  fun ⟨x, hp, hq⟩ => ⟨⟨x, hp⟩, ⟨x, hq⟩⟩
example (P : ℕ → Prop) : (¬∃ x, P x) ↔ ∀ x, ¬P x :=
  ⟨fun h x hx => h ⟨x, hx⟩, fun h ⟨x, hx⟩ => h x hx⟩
```

第一个命题的逆命题对`P x := x = 0`和`Q x := x = 1`不成立。两种情况各有见证，但没有数同时满足`0`和`1`。
:::

::: solution exr:typ-compose
```lean
def compose {α β γ : Type} (g : β → γ) (f : α → β) : α → γ :=
  fun x => g (f x)
#check @compose
#eval compose (· + 1) (2 * ·) 5
```

```text
@compose : {α β γ : Type} → (β → γ) → (α → β) → α → γ
11
```

有三种类型是隐式的。Lean 从`g`和`f`的类型中发现它们：`f : α → β`固定了`α`和`β`，`g : β → γ`固定了`γ`。
:::

::: hint exr:typ-tree-size
在情况`node l a r`中，两个归纳假设分别关于`l`和`r`。用`simp only`结合定义和假设后，目标是一个求和的等式。
:::

::: solution exr:typ-tree-size
```lean
namespace F4

inductive BTree where
  | leaf : BTree
  | node (l : BTree) (a : ℕ) (r : BTree) : BTree

def BTree.mirror : BTree → BTree
  | leaf => leaf
  | node l a r => node r.mirror a l.mirror

def BTree.size : BTree → ℕ
  | leaf => 0
  | node l _ r => l.size + 1 + r.size

theorem BTree.size_mirror (t : BTree) : t.mirror.size = t.size := by
  induction t with
  | leaf => rfl
  | node l a r ihl ihr =>
    simp only [BTree.mirror, BTree.size, ihl, ihr]
    omega

end F4
```

`leaf`的情形通过计算成立。在`node`的情形下，目标变为`r.size + 1 + l.size = l.size + 1 + r.size`，而`omega`证明了它。
:::

::: solution exr:typ-append
```lean
namespace F4

inductive MyList (α : Type) where
  | nil : MyList α
  | cons (a : α) (l : MyList α) : MyList α

def MyList.append {α : Type} : MyList α → MyList α → MyList α
  | nil, l => l
  | cons a k, l => cons a (append k l)

theorem MyList.nil_append {α : Type} (l : MyList α) :
    append nil l = l := rfl

theorem MyList.append_nil {α : Type} (l : MyList α) :
    append l nil = l := by
  induction l with
  | nil => rfl
  | cons a k ih => rw [MyList.append, ih]

end F4
```

`append nil l = l`是定义的第一个情形，因此`rfl`证明了它。在`append l nil`中，递归作用于`l`这一变量，因此计算会终止，证明需要对`l`进行归纳，正如`0 + n = n`在@sec:typ-defeq中所做的那样。
:::

::: solution exr:typ-option
```lean
def F4.head? {α : Type} : List α → Option α
  | [] => none
  | a :: _ => some a

example {α : Type} (a : α) (l : List α) : F4.head? (a :: l) = some a := rfl

example {α : Type} (l : List α) : F4.head? l = none ↔ l = [] := by
  cases l with
  | nil => simp [F4.head?]
  | cons a k => simp [F4.head?]
```

第一个事实是定义的特例。第二个事实，根据`List`的两个构造函数来分析。对于`[]`，两边都为真；对于`a :: k`，两边都为假，因为`some a ≠ none`和`a :: k ≠ []`。
:::

::: solution exr:typ-rfl-or-not
`rfl`证明了（a）、（c）、（f）和（g）。其余各项在定义所考察的位置，即第二个参数处，是变量`n`，因此需要一个引理。

```lean
example (n : ℕ) : n + 1 = Nat.succ n := rfl
example (n : ℕ) : 1 + n = Nat.succ n := Nat.one_add n
example (n : ℕ) : n * 0 = 0 := rfl
example (n : ℕ) : 0 * n = 0 := Nat.zero_mul n
example (n : ℕ) : n * 1 = n := Nat.mul_one n
example : 2 * 3 = 6 := rfl
example : [1, 2] ++ [3] = [1, 2, 3] := rfl
```

在（e）中，计算进行一步得到`n * 0 + n`，然后得到`0 + n`，至此停止。所以最终`Nat.mul_one`就是引理`Nat.zero_add`。
:::

::: hint exr:typ-add-left
先用归纳法证明`add zero n = n`和`add (succ m) n = succ (add m n)`，归纳变量为`n`。然后用归纳法证明主要命题，归纳变量为`m`。
:::

::: solution exr:typ-add-left
由`rfl`：`add m zero = m`，`add m (succ n) = succ (add m n)`，`add' zero n = n`和`add' (succ m) n = succ (add' m n)`。提示中的两个引理把`zero`和`succ`移到`add`的第一个参数中。

```lean
inductive MyNat where
  | zero : MyNat
  | succ (n : MyNat) : MyNat

namespace MyNat

def add : MyNat → MyNat → MyNat
  | m, zero => m
  | m, succ n => succ (add m n)

def add' : MyNat → MyNat → MyNat
  | zero, n => n
  | succ m, n => succ (add' m n)

theorem add_succ (m n : MyNat) : add m (succ n) = succ (add m n) := rfl
theorem add'_zero (n : MyNat) : add' zero n = n := rfl
theorem add'_succ (m n : MyNat) : add' (succ m) n = succ (add' m n) := rfl

theorem zero_add (n : MyNat) : add zero n = n := by
  induction n with
  | zero => rfl
  | succ k ih => rw [add_succ, ih]

theorem succ_add (m n : MyNat) : add (succ m) n = succ (add m n) := by
  induction n with
  | zero => rfl
  | succ k ih => rw [add_succ, ih, add_succ]

theorem add'_eq_add (m n : MyNat) : add' m n = add m n := by
  induction m with
  | zero => rw [add'_zero, zero_add]
  | succ k ih => rw [add'_succ, ih, succ_add]

end MyNat
```
:::

::: hint exr:typ-even
从左到右，情形`step`给出`n % 2 = 0`，并要求`(n + 2) % 2 = 0`，这由`omega`证明。从右到左，写出`n = 2 * k`，并对`k`进行归纳。
:::

::: solution exr:typ-even
```lean
inductive Ev : ℕ → Prop where
  | zero : Ev 0
  | step (n : ℕ) : Ev n → Ev (n + 2)

theorem ev_iff (n : ℕ) : Ev n ↔ n % 2 = 0 := by
  constructor
  · intro h
    induction h with
    | zero => rfl
    | step k _ ih => omega
  · intro h
    obtain ⟨k, rfl⟩ : ∃ k, n = 2 * k := ⟨n / 2, by omega⟩
    clear h
    induction k with
    | zero => exact Ev.zero
    | succ j ih =>
      have e : 2 * (j + 1) = 2 * j + 2 := by ring
      rw [e]
      exact Ev.step _ ih
```

第一个方向是对证明`h`进行归纳，它是一个归纳族中的项：其情况是`Ev`的两个构造器。
:::

::: solution exr:typ-btree-rec
递归器接受动机、一个`leaf`的值，以及一个处理`node l a r`的函数。该函数接受`l`、`a`、`r`，以及`l`和`r`处的两个值。

```lean
namespace F4

def BTree.sum : BTree → ℕ
  | leaf => 0
  | node l a r => l.sum + a + r.sum

#check @BTree.rec

noncomputable def BTree.sum' (t : BTree) : ℕ :=
  BTree.rec (motive := fun _ => ℕ) 0 (fun _ a _ sl sr => sl + a + sr) t

theorem BTree.sum'_eq (t : BTree) : t.sum' = t.sum := by
  induction t with
  | leaf => rfl
  | node l a r ihl ihr =>
    show l.sum' + a + r.sum' = l.sum + a + r.sum
    rw [ihl, ihr]

end F4
```

```text
@BTree.rec : {motive : BTree → Sort u_1} →
  motive BTree.leaf →
    ((l : BTree) → (a : ℕ) → (r : BTree) → motive l → motive r → motive (l.node a r)) → (t : BTree) → motive t
```

需要`noncomputable`，因为Lean的代码生成器不支持递归器`BTree.rec`。内核仍然可以用它计算，这正是`show`所依赖的。
:::

::: hint exr:typ-ackermann
写出`termination_by m n => (m, n)`。Lean 先按第一部分、再按第二部分给数对排序。
:::

::: solution exr:typ-ackermann
```lean
def F4.ack : ℕ → ℕ → ℕ
  | 0, n => n + 1
  | m + 1, 0 => F4.ack m 1
  | m + 1, n + 1 => F4.ack m (F4.ack (m + 1) n)
termination_by m n => (m, n)

#eval F4.ack 2 3
```

```text
9
```

调用`F4.ack m 1`和`F4.ack m (...)`时，第一部分从`m + 1`降到`m`，无论第二部分是什么。调用`F4.ack (m + 1) n`时，第一部分不变，第二部分下降。在这种顺序下，沿链每一步都下降，第二部分只能下降有限次，然后第一部分必须下降。第一部分也只能下降有限次。所以每条链都是有限的，递归会停止。Lean 一旦得到这个测度，就会自行证明这三个下降关系。数值增长很快：$A(4, 2) = 2^{65536} - 3$有 19729 位数字。
:::

::: solution exr:typ-girard
Hurkens [@hurkens1995] 的论证沿袭 Girard 的思路。有了`U : U`，所有“序”（即`U`中带良基关系的类型）构成的类型本身也是`U`的项。因此它也能被排序：若一个序同构于另一个序的真初始部分，就把它排在另一个序下面。这个关系是良基的，所以所有序连同这个关系也构成一个序。于是它排在自己下面，而良基关系不允许这样。每一步都是一个项，最后一步是`False`的项。

规则`U : U`在把“所有序构成的类型”（它量化的是`U`）放回`U`的地方出现。在集合论中，Burali-Forti 悖论有相同的形式：序数是良序的，所以所有序数构成的集合本身将是一个比每个序数都大的序数，而它又是这些序数之一。策梅洛的集合论避开了它，因为序数不构成集合；Lean 则用层级宇宙避开了它，把所有序构成的类型放在`U`的上一层。
:::

::: solution exr:typ-go-checker
`examples/F4/stlc`中的检查器接受用`Var`、`Fun`、`App`、`Pair`、`Fst`、`Snd`、`Inl`、`Inr`和`Case`构造的项。对于失败情况，@alg:typ-type-check的三条规则分别给出消息：未知变量，把一个不是函数的项应用到参数上，以及参数类型错误。最后一部分的项把`f`应用于对的第一个分量，并保留第二个分量。

```go file=examples/F4/stlc/stlc_test.go region=pair-map
term := Fun("f", Arrow(p, q), Fun("h", Prod(p, r),
    Pair(App(Var("f"), Fst(Var("h"))), Snd(Var("h")))))
want := Arrow(Arrow(p, q), Arrow(Prod(p, r), Prod(q, r)))
```

测试`TestPairMap`检查`term`的类型是否为`want`。
:::
