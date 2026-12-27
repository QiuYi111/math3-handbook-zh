---
title: 在 Lean 中的排序
---

## Lean 中的有序列表 {#sec:srt-lean-link link=F4}

本节将本章与F4联系起来，其余部分不依赖于此内容。Lean库中包含列表的插入排序和归并排序，并附有它们正确性的证明。当一个排序算法的结果是有序的，且是输入的排列时，该排序就是正确的，Lean会明确陈述这两个条件。关系`l₁.Perm l₂`表示列表`l₁`是列表`l₂`的排列。关系`l.Pairwise (· ≤ ·)`表示列表`l`中的每个元素都不超过其后面的任一元素，关系`l.SortedLE`对归并排序也表达了同样的含义。

```lean
#eval [5, 2, 4, 6, 1, 3].insertionSort (· ≤ ·)   -- [1, 2, 3, 4, 5, 6]
#eval [5, 2, 4, 6, 1, 3].mergeSort               -- [1, 2, 3, 4, 5, 6]

example (l : List ℕ) : (l.insertionSort (· ≤ ·)).Perm l :=
  List.perm_insertionSort _ l

example (l : List ℕ) : (l.insertionSort (· ≤ ·)).Pairwise (· ≤ ·) :=
  List.pairwise_insertionSort _ l

example (l : List ℕ) : l.mergeSort.Perm l :=
  List.mergeSort_perm l _

example (l : List ℕ) : l.mergeSort.SortedLE :=
  List.sortedLE_mergeSort
```

名字`List.perm_insertionSort`、`List.pairwise_insertionSort`、`List.mergeSort_perm`和`List.sortedLE_mergeSort`是库定理。它们证明了D1对自然数列表的@prop:asy-insertion-correct和@thm:merge-sort-correct。函数`List.mergeSort`将顺序作为布尔函数处理，`≤`为默认值。库定理`List.pair_sublist_mergeSort`说明它是稳定的：如果`a`在输入中位于`b`之前且`a ≤ b`成立，那么`a`在结果中位于`b`之前。

## 逆序

图书馆没有提到比较的次数。我们可以定义@def:srt-inversion的逆序数，并自行证明关于它的第一个事实。

```lean
def inversions : List ℕ → ℕ
  | [] => 0
  | x :: xs => (xs.filter (· < x)).length + inversions xs

#eval inversions [5, 2, 4, 6, 1, 3]   -- 9

theorem inversions_eq_zero (l : List ℕ) (h : l.Pairwise (· ≤ ·)) :
    inversions l = 0 := by
  induction l with
  | nil => rfl
  | cons x xs ih =>
    rw [List.pairwise_cons] at h
    have hf : xs.filter (· < x) = [] := by
      rw [List.filter_eq_nil_iff]
      intro y hy
      have := h.1 y hy
      simp only [decide_eq_true_eq, not_lt]
      exact this
    simp [inversions, hf, ih h.2]

#eval ((List.range 4).permutations.map inversions).sum   -- 72
```

该定义针对列表的首项`x`，统计排在它后面且小于`x`的项，再加上尾部的计数。定理指出，已排序的列表没有逆序对。在归纳步骤中，`List.pairwise_cons`将归纳假设拆分为两个事实：一是`x`不超过后面的每一项，二是尾部已排序。因此，后面的项都不小于`x`，过滤器给出空列表。最后一行加上了$0, 1, 2, 3$的$4! = 24$个排列的逆序数之和。总和72等于$24 \cdot 4 \cdot 3/4$，与@prop:srt-insertion-inversions及其平均值所预测的一致。这一行只是对一个$n$的计算，而非证明。

## 决策树

@sec:srt-lower-bound的下界依赖于关于树的一个事实：高度为$h$的二叉树至多有$2^h$个叶子。我们把二叉树定义为归纳类型，并证明这个事实。对$n$个关键字的排序方法会得到一棵至少有$n!$个叶子的树，所以它的高度至少为$\log_2 n!$：

```lean
inductive DTree
  | leaf : DTree
  | node : DTree → DTree → DTree

namespace DTree

def leaves : DTree → ℕ
  | leaf => 1
  | node l r => l.leaves + r.leaves

def height : DTree → ℕ
  | leaf => 0
  | node l r => max l.height r.height + 1

theorem leaves_le (t : DTree) : t.leaves ≤ 2 ^ t.height := by
  induction t with
  | leaf => simp [leaves, height]
  | node l r ihl ihr =>
    have hl : 2 ^ l.height ≤ 2 ^ max l.height r.height :=
      Nat.pow_le_pow_right (by norm_num) (le_max_left _ _)
    have hr : 2 ^ r.height ≤ 2 ^ max l.height r.height :=
      Nat.pow_le_pow_right (by norm_num) (le_max_right _ _)
    simp only [leaves, height, pow_succ]
    omega

theorem factorial_le (t : DTree) (n : ℕ) (h : n.factorial ≤ t.leaves) :
    n.factorial ≤ 2 ^ t.height :=
  h.trans t.leaves_le

end DTree

example : ¬ (Nat.factorial 5 ≤ 2 ^ 6) := by decide

#eval (List.range 13).map fun n => Nat.clog 2 n.factorial
-- [0, 0, 1, 3, 5, 7, 10, 13, 16, 19, 22, 26, 29]
```

在`leaves_le`的归纳步骤中，两棵子树分别至多有$2^{h_l}$和$2^{h_r}$个叶子，两个幂都不超过$2^{\max(h_l, h_r)}$。策略`omega`随后将这两个界相加。`example`检验了6次比较不能对5个关键字排序，因为$5! = 120 > 64$。`Nat.clog 2 m`等于$\lceil \log_2 m \rceil$，最后一行给出了@sec:srt-lower-bound在$n \le 12$时的下界$\lceil \log_2 n! \rceil$。

类型`DTree`中既没有键，也没有比较操作。要在Lean中证明@thm:comparison-lower-bound，我们需要把比较方法定义为一棵节点存放位置对的树，并证明它的叶子必须对不同的排列给出不同的结果。该库没有给出本章中比较次数的界，所以在Lean中证明这些界将是新的工作。上面的函数`inversions`和`DTree`也是新的，库中没有。
