---
title: Lean 中的并查集
---

## 不相交集合与阿克曼函数在Lean中的实现 {#sec:dsu-lean-link link=F4}

本节将本章与 F4 联系起来，其余内容不依赖本节。Batteries 库提供了带按秩合并和路径压缩的不相交集合森林，Mathlib 库中包含阿克曼函数的一种形式。以下代码以`import Mathlib`和`set_option autoImplicit false`为开头，可编译为一个文件，在 Lean 4.36.0 下运行。界限$O(m \log^{*} n)$和$O(m \, \alpha(n))$在库中并没有提供。

## Batteries 库的结构

`Batteries.UnionFind`维护一个节点数组，每个节点都有父节点和秩。该结构还包含两个证明：每个父节点都是数组中的一个索引；每个秩都小于其父节点的秩。第二个证明就是@prop:dsu-rank-properties的性质 1。这些操作的类型如下：

```lean
UnionFind.union : (self : UnionFind) → Fin self.size → Fin self.size → UnionFind
UnionFind.find : (self : UnionFind) → Fin self.size → (s : UnionFind) × { _root // s.size = self.size }
UnionFind.Equiv : UnionFind → ℕ → ℕ → Prop
```

类型为`Fin self.size`的参数是带范围证明的索引。find 返回一个新结构和一个根：新结构是路径压缩后的旧结构。Lean 在这里没有可变状态，所以每个操作都返回修改后的结构。关系`Equiv u a b`表示`a`和`b`有同一个根。它是一个等价关系，它的等价类就是这些集合。

```lean
open Batteries

/-- Six sets {0}, {1}, ..., {5}. -/
def six : UnionFind := (List.replicate 6 ()).foldl (fun u _ => u.push) {}

/-- The unions of {0, 1}, {2, 3} and then {1, 3}. -/
def joined : UnionFind := ((six.union! 0 1).union! 2 3).union! 1 3

#eval (joined.rootD 0, joined.rootD 3, joined.rootD 4)          -- (3, 3, 4)
#eval ((joined.checkEquivD 0 3).2, (joined.checkEquivD 0 4).2)  -- (true, false)
#eval (joined.rank 0, joined.rank 1, joined.rank 2)             -- (0, 1, 0)

/-- After `union x y`, the elements `x` and `y` are equivalent. -/
example (u : UnionFind) (x y : Fin u.size) : (u.union x y).Equiv x y :=
  UnionFind.equiv_union.2 (Or.inr (Or.inl ⟨UnionFind.Equiv.rfl, UnionFind.Equiv.rfl⟩))

/-- Ranks grow from a node to its parent. -/
example (u : UnionFind) (i : ℕ) (h : u.parent i ≠ i) : u.rank i < u.rank (u.parent i) :=
  UnionFind.rank_lt h
```

`push`添加一个只含一个元素的新集合，`union!`接受自然数，并在运行时检查是否越界。输出显示 0 和 3 的根是 3，而 4 仍在它自己的集合中。`rootD`不改变树，直接沿父节点向上走，`checkEquivD`比较两个根。引理`equiv_union`描述了合并之后的关系：`a`和`b`等价，当且仅当它们在合并前就等价，或者其中一个与`x`等价、另一个与`y`等价。

## 阿克曼函数

下一个列表定义了$A_k(j)$如@def:dsu-ackermann所示。记号`f^[i]`是`f`的$i$次迭代。它证明了@prop:dsu-ackermann-values中$A_1$和$A_2$的公式，并计算了@sec:dsu-ackermann取值时的$\alpha(n)$。

```lean
/-- Ackermann's function in the form of the chapter. -/
def A : ℕ → ℕ → ℕ
  | 0, j => j + 1
  | k + 1, j => (A k)^[j + 1] j

theorem A_zero : A 0 = Nat.succ := funext fun _ => rfl

theorem A_one (j : ℕ) : A 1 j = 2 * j + 1 := by
  rw [A, A_zero, Nat.succ_iterate]; omega

theorem A_one_iterate (i j : ℕ) : (A 1)^[i] j + 1 = 2 ^ i * (j + 1) := by
  induction i with
  | zero => simp
  | succ i ih => rw [Function.iterate_succ_apply', A_one, pow_succ, mul_comm (2 ^ i) 2, mul_assoc, ← ih]; ring

theorem A_two (j : ℕ) : A 2 j + 1 = 2 ^ (j + 1) * (j + 1) := by
  rw [A]; exact A_one_iterate (j + 1) j

#eval (List.range 4).map (fun k => A k 1)   -- [2, 3, 7, 2047]

/-- The inverse α(n), the least k with n ≤ A k 1; it gives 4 for all n ≤ A 4 1. -/
def alpha (n : ℕ) : ℕ := ((List.range 4).find? (fun k => n ≤ A k 1)).getD 4

#eval [1, 2, 3, 4, 7, 8, 2047, 2048].map alpha   -- [0, 0, 1, 2, 2, 3, 3, 4]
```

`Nat.succ_iterate`指出$j + 1$应用$i$次得到$j + i$。`A_one_iterate`的证明是@prop:dsu-ackermann-values的归纳法，利用恒等式$A_1^{(i)}(j) + 1 = 2^i(j + 1)$避免了减法。函数`alpha`不计算$A_4(1)$，而该值无法由任何计算机保存。

## Mathlib 中的函数

Mathlib 的`ack`有两个参数：`ack 0 n = n + 1`，以及`ack (m + 1) 0 = ack m 1`和`ack (m + 1) (n + 1) = ack m (ack (m + 1) n)`。它的各行与$A_k$的各行增长方式相同，但具体数值不同。

```lean
#check (ack_three : ∀ n, ack 3 n = 2 ^ (n + 3) - 3)
#check (ack_strictMono_left : ∀ n, StrictMono fun m => ack m n)
#check (not_primrec₂_ack : ¬Primrec₂ ack)
#eval (ack 3 5, ack 4 0)   -- (253, 13)
```

`ack_three`给出了第 3 行的闭式表达，`ack_strictMono_left`说明每一列都随行数严格增长，类似于@prop:dsu-ackermann-values中关于$j \ge 1$的性质 2。`not_primrec₂_ack`是@sec:dsu-ackermann的知识点：其中证明`ack`不是二元原始递归函数。Mathlib 中的证明表明，每个原始递归函数都低于`ack`的某一行。
