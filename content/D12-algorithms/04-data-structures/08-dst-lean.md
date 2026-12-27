---
title: Lean 中的数据结构
---

## Lean 中的 map {#sec:dst-lean-link link=F4}

本节把本章与 F4 联系起来，本书其余部分不依赖它。Lean 的标准库中有一个哈希表和一个平衡搜索树，并有说明它们各种操作效果的引理。`Std.HashMap α β`是从类型为`α`的键到类型为`β`的值的字典，存放在哈希表中。`Std.TreeMap α β`是存放在平衡搜索树中的字典，按键的比较顺序排列。

```lean
def ages : Std.HashMap String ℕ :=
  ((∅ : Std.HashMap String ℕ).insert "ada" 36).insert "alan" 41 |>.insert "ada" 37

#eval ages["ada"]?    -- some 37
#eval ages["kurt"]?   -- none
#eval ages.size       -- 2

example (m : Std.HashMap String ℕ) (a b : String) (v : ℕ) (h : a ≠ b) :
    (m.insert a v)[b]? = m[b]? := by
  rw [Std.HashMap.getElem?_insert]
  simp [h]

def years : Std.TreeMap ℕ String :=
  Std.TreeMap.ofList [(1962, "AVL"), (1972, "B-tree"), (1959, "Dijkstra"), (1978, "red-black")]

#eval years.toList
-- [(1959, "Dijkstra"), (1962, "AVL"), (1972, "B-tree"), (1978, "red-black")]
#eval years.minKey?   -- some 1959
```

map`ages`做了三次插入，第二次插入`"ada"`时替换了原来的值 36，这与@def:dst-dictionary中 Insert 的行为一致。查找操作`m[k]?`相当于 Search：返回`some v`或`none`。库引理`Std.HashMap.getElem?_insert`说明：若`k == a`，则`(m.insert k v)[a]?`为`some v`，否则为`m[a]?`。`example`用两个不同的键来使用这个引理：插入一个键不会改变另一个键的值。树形 map 按键的顺序列出键值对，与@prop:dst-inorder的预测一致，并且能找出最小的键。

## 堆

Mathlib 使用的 Batteries 库中有一个数组实现的二叉最大堆，以及@sec:dst-priority-queues中的二项堆：

```lean
#eval #[5, 2, 8, 1, 9, 3].heapSort   -- #[1, 2, 3, 5, 8, 9]

def h1 : Batteries.BinaryHeap ℕ := #[5, 2, 8, 1, 9, 3].toBinaryHeap
#eval h1.max                -- some 9
#eval h1.popMax.max         -- some 8
#eval (h1.insert 11).max    -- some 11
#eval h1.size               -- 6

def b1 : Batteries.BinomialHeap ℕ (· ≤ ·) :=
  Batteries.BinomialHeap.ofList (· ≤ ·) [12, 7, 25, 15, 28, 33, 41]
def b2 : Batteries.BinomialHeap ℕ (· ≤ ·) :=
  Batteries.BinomialHeap.ofList (· ≤ ·) [18, 3, 37, 10, 8, 29]
#eval (b1.merge b2).head?   -- some 3
#eval (b1.merge b2).size    -- 13
#eval ((b1.merge b2).deleteMin.map fun p => p.2.head?)   -- some (some 7)
#eval (b1.merge b2).toList
-- [3, 7, 8, 10, 12, 15, 18, 25, 28, 29, 33, 37, 41]
```

`Array.heapSort` 使用堆对数组进行排序。`Batteries.BinaryHeap` 是一个最大堆，包含 `insert`、`max` 和 `popMax`，用于移除最大键值。`Batteries.BinomialHeap` 以 `le` 为参数，因此在 `≤` 下构成最小堆。堆 `b1` 和 `b2` 存储图中 @fig:dst-binomial-heap 的键值。`merge` 是合并操作，`head?` 是取最小值，`deleteMin` 是 ExtractMin，该操作返回最小键值以及剩余的堆。在移除 3 之后，最小键值为 7。这些是针对单个输入的计算。Batteries 中没有支持 DecreaseKey 的二叉堆，且该库没有给出这些操作步骤数的界。

## AVL树的斐波那契界

@thm:dst-avl-height的证明包含一个算术部分，我们可以在Lean中验证。函数`minAVL h`是高度为$h$的AVL树的最小规模$N(h)$，由@sec:dst-avl的递推关系定义：

```lean
def minAVL : ℕ → ℕ
  | 0 => 1
  | 1 => 2
  | h + 2 => minAVL (h + 1) + minAVL h + 1

#eval (List.range 10).map minAVL   -- [1, 2, 4, 7, 12, 20, 33, 54, 88, 143]

theorem minAVL_add_one : ∀ h, minAVL h + 1 = Nat.fib (h + 3)
  | 0 => rfl
  | 1 => rfl
  | h + 2 => by
    have h1 : minAVL (h + 1) + 1 = Nat.fib (h + 4) := minAVL_add_one (h + 1)
    have h0 : minAVL h + 1 = Nat.fib (h + 3) := minAVL_add_one h
    have e : Nat.fib (h + 5) = Nat.fib (h + 3) + Nat.fib (h + 4) := Nat.fib_add_two
    show minAVL (h + 1) + minAVL h + 1 + 1 = Nat.fib (h + 5)
    omega

theorem gold_pow_le_fib : ∀ n, Real.goldenRatio ^ n ≤ Nat.fib (n + 2)
  | 0 => by simp
  | 1 => by
    have h3 : Nat.fib 3 = 2 := by decide
    rw [h3]
    have := Real.goldenRatio_lt_two
    simp only [pow_one, Nat.cast_ofNat]
    linarith
  | n + 2 => by
    have h1 : Real.goldenRatio ^ (n + 1) ≤ Nat.fib (n + 3) := gold_pow_le_fib (n + 1)
    have h0 : Real.goldenRatio ^ n ≤ Nat.fib (n + 2) := gold_pow_le_fib n
    have e : Nat.fib (n + 4) = Nat.fib (n + 2) + Nat.fib (n + 3) := Nat.fib_add_two
    have s : Real.goldenRatio ^ (n + 2) =
        Real.goldenRatio ^ (n + 1) + Real.goldenRatio ^ n := by
      rw [pow_add, Real.goldenRatio_sq]; ring
    show Real.goldenRatio ^ (n + 2) ≤ ((Nat.fib (n + 4) : ℕ) : ℝ)
    rw [e, s]
    push_cast
    linarith

theorem avl_size (h n : ℕ) (hn : minAVL h ≤ n) : Real.goldenRatio ^ (h + 1) ≤ n + 1 := by
  have a : Real.goldenRatio ^ (h + 1) ≤ Nat.fib (h + 3) := gold_pow_le_fib (h + 1)
  have b : (minAVL h : ℝ) + 1 = Nat.fib (h + 3) := by exact_mod_cast minAVL_add_one h
  have c : (minAVL h : ℝ) ≤ n := by exact_mod_cast hn
  linarith
```

定理`minAVL_add_one`是@thm:dst-avl-height（$N(h) + 1 = F_{h+3}$）中的第一个命题，其证明遵循`minAVL`的递推关系。两种情形$h = 0$和$h = 1$都通过计算成立；归纳步骤用到定理$h + 1$和$h$、库引理`Nat.fib_add_two`、$F_{k+2} = F_k + F_{k+1}$，以及用于线性算术的`omega`。定理`gold_pow_le_fib`用界$\phi^n \le F_{n+2}$代替了比奈公式。其归纳步骤用到`Real.goldenRatio_sq`和$\phi^2 = \phi + 1$，从而得到$\phi^{n+2} = \phi^{n+1} + \phi^n$，并把关于$n + 1$和$n$的两个界相加。情形$n = 1$用到`Real.goldenRatio_lt_two`。定理`avl_size`把这两部分结合起来：一棵高度为$h$、有$n \ge N(h)$个节点的树满足$\phi^{h+1} \le n + 1$，即$h \le \log_\phi(n + 1) - 1 < 1.441 \log_2(n + 1)$。

函数`minAVL`和这三个定理都是新的，库中没有。它们只证明了算术部分。Mathlib 中没有 AVL 树，所以“高度为$h$的最小 AVL 树有$N(h)$个节点”这一断言并没有在 Lean 中陈述。红黑树高度的界、@thm:dst-chaining、@thm:dst-universal和@thm:dst-open-addressing中哈希的界，也都没有在 Lean 中陈述。要给出这些内容的 Lean 证明，需要新的工作。
