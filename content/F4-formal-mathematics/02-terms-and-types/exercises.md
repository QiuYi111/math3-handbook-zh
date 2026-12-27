---
title: 练习
---

::: exercise exr:typ-check-ten {level=1 lean=true}
写出每一项的类型。然后用`#check`检验你的答案。

```lean
#check 7
#check (7 : ℤ) - 10
#check (1, (2 : ℝ))
#check [true, false]
#check fun (n : ℕ) => n = 0
#check ∃ n : ℕ, n > 3
#check @Nat.succ
#check (Nat.succ, Nat.pred)
#check ℕ × Bool
#check Fin
```
:::

::: exercise exr:typ-five-funs {level=1 lean=true}
用`fun`写出每个函数，并用`#eval`在两个值上检验。(a) 函数$x \mapsto 3x + 1$在`ℤ`上。(b) 交换一对中两个部分的函数，在`ℕ × Bool`上。(c) 取`f : ℕ → ℕ`并给出`f 0 + f 1`的函数。(d) 对`f g : ℕ → ℕ`，把复合$g \circ f$表示为`f`和`g`的函数。(e) 把`n`送到列表`[n, n, n]`的函数。
:::

::: exercise exr:typ-tautologies {level=1 lean=true}
用项证明每个命题，不使用策略。

```lean
example (p q : Prop) : p → q → p := sorry
example (p q : Prop) : p ∧ q → p ∨ q := sorry
example (p q r : Prop) : (p → q → r) → (p → q) → p → r := sorry
example (p : Prop) : ¬(p ∧ ¬p) := sorry
example (p q : Prop) : (p ∨ q) ∧ ¬p → q := sorry
```
:::

::: exercise exr:typ-universe-of {level=1 lean=true}
给出每一项的类型：`Bool`，`Bool → Prop`，`Prop → Bool`，`Type → Type`，`∀ n : ℕ, n = n`，`List Prop`，`List Type`。其中哪些项的类型是`Prop`？为什么？
:::

::: exercise exr:typ-curry {level=2 lean=true}
用一个项证明`(p ∧ q → r) ↔ (p → q → r)`。然后解释这个等价关系如何对应于@sec:typ-functions中两个参数的函数的柯里化形式。
:::

::: exercise exr:typ-de-morgan {level=2 lean=true}
证明下面的德摩根定律作为命题。第三条需要排中律：从`(Classical.em p).elim`开始。

```lean
example (p q : Prop) : ¬(p ∨ q) ↔ ¬p ∧ ¬q := sorry
example (p q : Prop) : ¬p ∨ ¬q → ¬(p ∧ q) := sorry
example (p q : Prop) : ¬(p ∧ q) → ¬p ∨ ¬q := sorry
```
:::

::: exercise exr:typ-exists {level=2 lean=true}
用术语证明。然后说明第一个命题的逆命题为假，并以`P`和`Q`为例说明。

```lean
example (P Q : ℕ → Prop) : (∃ x, P x ∧ Q x) → (∃ x, P x) ∧ (∃ x, Q x) := sorry
example (P : ℕ → Prop) : (¬∃ x, P x) ↔ ∀ x, ¬P x := sorry
```
:::

::: exercise exr:typ-compose {level=2 lean=true}
定义`compose {α β γ : Type} (g : β → γ) (f : α → β) : α → γ`。找出`@compose`的类型，并说明哪些参数是隐式的，以及为什么 Lean 能推断出它们。
:::

::: exercise exr:typ-tree-size {level=2 lean=true}
对类型为`BTree`的@sec:typ-inductive，定义`BTree.size`，即结点个数`node`。对每棵树`t`证明`t.mirror.size = t.size`，通过对`t`作归纳。
:::

::: exercise exr:typ-append {level=2 lean=true}
对类型为`MyList`的@sec:typ-inductive，通过对第一个列表递归来定义`append : MyList α → MyList α → MyList α`。证明`append nil l = l`和`append l nil = l`。这两个证明中哪一个是`rfl`？为什么？
:::

::: exercise exr:typ-option {level=2 lean=true}
定义`head? : List α → Option α`，它给出列表的第一个元素，空列表则为`none`。然后证明`head? (a :: l) = some a`，以及`head? l = none`当且仅当`l = []`。
:::

::: exercise exr:typ-rfl-or-not {level=2 lean=true}
对于每个含`n : ℕ`的等式，说明`rfl`能否证明它，并用 Lean 检验：(a)`n + 1 = Nat.succ n`；(b)`1 + n = Nat.succ n`；(c)`n * 0 = 0`；(d)`0 * n = 0`；(e)`n * 1 = n`；(f)`2 * 3 = 6`；(g)`[1, 2] ++ [3] = [1, 2, 3]`。对于每一个不能由`rfl`证明的等式，找出 Mathlib 中证明它的引理。
:::

::: exercise exr:typ-add-left {level=3 lean=true source=buzzard2023}
下面是 F1 的类型`MyNat`、@sec:numbers-in-lean及其加法（按第二个参数递归定义），以及另一个加法`add'`（按第一个参数递归定义）。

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

theorem add'_eq_add (m n : MyNat) : add' m n = add m n := sorry

end MyNat
```

证明`add'_eq_add`。先找出每个函数中由`rfl`成立的方程。
:::

::: exercise exr:typ-even {level=3 lean=true}
定义偶数为一个归纳族：

```lean
inductive Ev : ℕ → Prop where
  | zero : Ev 0
  | step (n : ℕ) : Ev n → Ev (n + 2)

theorem ev_iff (n : ℕ) : Ev n ↔ n % 2 = 0 := sorry
```

证明`ev_iff`。从左到右的方向，对`Ev n`的证明进行归纳。另一个方向，可对`n`进行强归纳，或先证明`Ev (2 * k)`中的每一个`k`。
:::

::: exercise exr:typ-btree-rec {level=3 lean=true}
用递归器`BTree.rec`代替分情况，写出@sec:typ-inductive的函数`BTree.sum`，并证明这两种定义在每棵树上一致。用`#check @F4.BTree.rec`查看递归器的参数。
:::

::: exercise exr:typ-ackermann {level=4 lean=true source=avigad2024tpil}
Ackermann 函数由 $A(0, n) = n + 1$、$A(m + 1, 0) = A(m, 1)$ 和 $A(m + 1, n + 1) = A(m, A(m + 1, n))$ 定义。在 Lean 中定义它。最后一次调用的第二个参数并未变小，因此 Lean 需要一个度量：给出 `termination_by`，即两个参数的有序对，先按第一个参数排序，再按第二个参数排序。解释为何这种有序对的排列不会产生无限递减链，并验证三个递归调用均在此度量下递减。
:::

::: exercise exr:typ-girard {level=4 source=hurkens1995}
按 Hurkens 的方法，用文字解释在具有`U : U`的类型论中吉拉德悖论的步骤。什么扮演所有良序的集合的角色？`U : U`又在哪里起作用？与集合论中的布拉利-福尔蒂悖论作比较。
:::

::: exercise exr:typ-go-checker {level=2 compute=true}
运行类型检查器`examples/F4/stlc`，测试十个项：五个证明你自选的永真式，五个会失败。对每个失败情况，在运行程序前预测错误信息。然后把`(p → q) → (p × r) → (q × r)`的项加入测试。
:::
