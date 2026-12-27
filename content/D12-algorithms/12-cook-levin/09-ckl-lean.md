---
title: Lean 中的可满足性与着色
---

## Lean 中的公式 {#sec:ckl-lean-link link=F4}

本节把本章与 F4 联系起来，本书其余部分不依赖本节。代码把文字、子句和 CNF 公式定义为列表，并在给定赋值下求值。每个文字包含一个从 0 开始编号的变量，以及一个表示是否取否定的标志。`Satisfiable n f`表示存在对变量$0, \dots, n - 1$的某个赋值，使$f$为真。这样的赋值有$2^n$个，所以 Lean 逐一试遍所有赋值，以此判定这个命题，就像`BruteSAT`所做的那样。

```lean
structure Lit where
  var : ℕ
  neg : Bool
deriving DecidableEq, Repr

abbrev Clause := List Lit
abbrev CNF := List Clause

def Lit.eval (x : ℕ → Bool) (l : Lit) : Bool := x l.var != l.neg

def CNF.eval (x : ℕ → Bool) (f : CNF) : Bool := f.all fun c => c.any (Lit.eval x)

def Satisfiable (n : ℕ) (f : CNF) : Prop :=
  ∃ x : Fin n → Bool, f.eval (fun i => if h : i < n then x ⟨i, h⟩ else false) = true

instance (n : ℕ) (f : CNF) : Decidable (Satisfiable n f) := by
  unfold Satisfiable; infer_instance

def phi : CNF :=
  [[⟨0, false⟩, ⟨1, true⟩, ⟨2, false⟩],
   [⟨0, true⟩, ⟨1, false⟩, ⟨2, false⟩],
   [⟨0, true⟩, ⟨1, true⟩, ⟨2, true⟩]]

#eval phi.eval fun i => i != 2
-- true
example : Satisfiable 3 phi := by decide
example : ¬ Satisfiable 1 [[⟨0, false⟩], [⟨0, true⟩]] := by decide
```

公式`phi`是贯穿全章的示例（@ex:ckl-running），其中$x_1, x_2, x_3$的编号为 0、1、2。求值时所用的赋值只让$x_3$为假。最后一行表明$(x_1) \wedge (\neg x_1)$不可满足。

## 公式对应的图

下一个代码清单构造@sec:ckl-independent-set的图$G_\varphi$。顶点$v$是子句$\lfloor v / 3 \rfloor$的第$v \bmod 3$个文字。两个顶点在同一子句中，或者互为相反文字时，就冲突。`SimpleGraph.fromRel`使这个关系对称，并去掉自环。Mathlib 的`IsNIndepSet`表示一个有限顶点集是独立集，并且大小等于给定值；`decide`则在这个图上检查这一点。

```lean
def litAt (f : CNF) (v : ℕ) : Lit := (f.getD (v / 3) []).getD (v % 3) ⟨0, false⟩

def conflict (f : CNF) (u v : ℕ) : Bool :=
  u != v && (u / 3 == v / 3 ||
    ((litAt f u).var == (litAt f v).var && (litAt f u).neg != (litAt f v).neg))

def isGraph (f : CNF) (n : ℕ) : SimpleGraph (Fin n) :=
  SimpleGraph.fromRel fun u v => conflict f u v = true

instance (f : CNF) (n : ℕ) : DecidableRel (isGraph f n).Adj := fun u v =>
  decidable_of_iff _ (SimpleGraph.fromRel_adj _ u v).symm

#eval (List.range 9).flatMap fun u =>
  (List.range 9).filterMap fun v => if u < v && conflict phi u v then some (u, v) else none

example : (isGraph phi 9).IsNIndepSet 3 {0, 4, 8} := by decide
example : ¬ (isGraph phi 9).IsNIndepSet 3 {0, 1, 8} := by decide
```

边表中有三个三角形的 9 条边，以及 6 条连接互为相反文字的顶点的边。顶点集 {0, 4, 8} 就是@fig:ckl-independent-set中的独立集。顶点集 {0, 1, 8} 不是独立集，因为 0 和 1 在同一个子句中。

## Mathlib 中的着色

Mathlib 把以类型$\alpha$中的元素作为颜色的着色定义为`G.Coloring α`，即到$\alpha$的映射，它给相邻顶点不同的值。`G.Colorable k`表示存在用`Fin k`的着色。下面的代码用三种颜色给五个顶点组成的环着色。

```lean
def C5 : SimpleGraph (Fin 5) := SimpleGraph.fromRel fun i j => j.val = (i.val + 1) % 5

instance : DecidableRel C5.Adj := fun u v =>
  decidable_of_iff _ (SimpleGraph.fromRel_adj _ u v).symm

def c5Coloring : C5.Coloring (Fin 3) :=
  SimpleGraph.Coloring.mk (fun v => if v.val = 4 then 2 else ⟨v.val % 2, by omega⟩) (by decide)

theorem C5_three : C5.Colorable 3 := ⟨c5Coloring⟩
```

由`Colorable.mono`可知，用三种颜色的着色也是用四种颜色的着色。因为环是奇环，所以不存在两色着色。证明先给定一个着色`C`，收集五条边对应的五个事实`C.valid`，再让`decide`尝试从`Fin 2`中取五个值的所有$2^5$种方式。

```lean
example : C5.Colorable 4 := C5_three.mono (by norm_num)

example : ¬ C5.Colorable 2 := by
  rintro ⟨C⟩
  have h0 := C.valid (show C5.Adj 0 1 by decide)
  have h1 := C.valid (show C5.Adj 1 2 by decide)
  have h2 := C.valid (show C5.Adj 2 3 by decide)
  have h3 := C.valid (show C5.Adj 3 4 by decide)
  have h4 := C.valid (show C5.Adj 4 0 by decide)
  have key : ∀ a b c d e : Fin 2,
      ¬ (a ≠ b ∧ b ≠ c ∧ c ≠ d ∧ d ≠ e ∧ e ≠ a) := by decide
  exact key _ _ _ _ _ ⟨h0, h1, h2, h3, h4⟩
```

这是着色问题较简单的一半：图是固定的，证明只需分情况讨论。@sec:ckl-colouring中的归约需要多项式时间的形式化模型。Mathlib 为其图灵机提供了多项式时间可计算性，但没有 Cook-Levin 定理的证明。
