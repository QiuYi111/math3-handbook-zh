---
title: Lean 中的词
---

## 前缀、后缀和边界（border） {#sec:str-lean-link link=F4}

本节把本章与 F4 联系起来，全书的其余部分不依赖它。Mathlib 把词看作列表。它用`u <+: w`表示`List.IsPrefix u w`，用`u <:+ w`表示`List.IsSuffix u w`，用`u <:+: w`表示`List.IsInfix u w`，即因子的关系。引理`List.prefix_append`、`List.suffix_append`和`List.infix_append`给出了拼接的各部分之间的这三种关系。Boolean 测试`List.isPrefixOf`是程序执行的检验，`List.isPrefixOf_iff_prefix`说明它判定这个关系。清单按@def:str-border那样定义边界，并用`decide`检验了两种情况。

```lean
-- prefixes, suffixes and factors of a word
example : [1, 2] <+: [1, 2, 3] := List.prefix_append [1, 2] [3]
example : [2, 3] <:+ [1, 2, 3] := List.suffix_append [1] [2, 3]
example : [2] <:+: [1, 2, 3] := List.infix_append [1] [2] [3]

-- the test isPrefixOf decides the relation of being a prefix
example (u w : List Char) : u.isPrefixOf w = true ↔ u <+: w := List.isPrefixOf_iff_prefix

-- a border of w is a proper prefix that is also a suffix
def IsBorder (u w : List Char) : Prop := u <+: w ∧ u <:+ w ∧ u.length < w.length

instance (u w : List Char) : Decidable (IsBorder u w) := by
  unfold IsBorder; infer_instance

example : IsBorder ['a', 'b', 'a'] ['a', 'b', 'a', 'c', 'a', 'b', 'a'] := by decide
example : ¬ IsBorder ['a', 'b'] ['a', 'b', 'a', 'c', 'a', 'b', 'a'] := by decide

-- two prefixes of the same word: the shorter one is a prefix of the longer one
example (u v w : List Char) (hu : u <+: w) (hv : v <+: w) (h : u.length ≤ v.length) :
    u <+: v :=
  List.prefix_of_prefix_length_le hu hv h
```

最后一个例子是@prop:str-border-chain背后的事实：同一个词的两个前缀可以比较，较短的是较长的前缀。引理`List.prefix_of_prefix_length_le`对任意类型的列表陈述了这一事实。

## 周期与 Fine 和 Wilf 定理

Mathlib 把`List.HasPeriod w p`定义为`w <+: take p w ++ w`。词$w$右移$p$位，并把前$p$个字母放到前面，就是$w$。这正是$w$与自身的重叠，如@prop:str-period-border所示。引理`List.hasPeriod_iff_getElem?`给出了@def:str-period的形式。与本章不同，Mathlib 允许$p = 0$，它是每个列表的周期。定理`List.HasPeriod.gcd`就是@thm:str-fine-wilf，其中界写作`p + q - p.gcd q ≤ w.length`。Mathlib 中的证明也沿用欧几里得算法。

```lean
-- periods: w has period p when w is a prefix of (take p w) ++ w
example : List.HasPeriod ['a', 'b', 'a', 'a', 'b', 'a'] 3 := by
  unfold List.HasPeriod; decide
example : List.HasPeriod ['a', 'b', 'a', 'a', 'b', 'a'] 5 := by
  unfold List.HasPeriod; decide
example : ¬ List.HasPeriod ['a', 'b', 'a', 'a', 'b', 'a'] 1 := by
  unfold List.HasPeriod; decide

-- the theorem of Fine and Wilf, as stated in Mathlib
example {α : Type} (w : List α) (p q : ℕ) (hp : w.HasPeriod p) (hq : w.HasPeriod q)
    (len : p + q - p.gcd q ≤ w.length) : w.HasPeriod (p.gcd q) :=
  List.HasPeriod.gcd hp hq len

-- periods 5 and 3 on 7 letters force period 1
example {α : Type} (w : List α) (h5 : w.HasPeriod 5) (h3 : w.HasPeriod 3)
    (len : 7 ≤ w.length) : w.HasPeriod 1 := by
  have := List.HasPeriod.gcd h5 h3 (by norm_num; omega)
  simpa using this
```

兰兰用`decide`做的三个检验涉及@fig:str-fine-wilf中的字 abaaba。最后一个例子把定理由用于周期 5 和 3。附加条件$5 + 3 - \gcd(5, 3) \le n$经`norm_num`化为$7 \le n$，`simpa`把`Nat.gcd 5 3`改写为 1。

## 按定义的前缀函数和后缀数组

本章的算法不在 Mathlib 中，但它们的规约很短。函数`prefixFn`按@def:str-prefix-function计算$\pi(q)$：它尝试每个长度$k < q$，保留最大的$k$，使前$k$个字母等于后$k$个字母。函数`suffixArray`按后缀在列表的字典序`List.Lex`对位置排序，这与字母顺序一致。这两个函数的耗时都远高于本章的界，只用作检验。

```lean
-- the prefix function by its definition: the longest proper border of the first q letters
def prefixFn (p : List Char) (q : ℕ) : ℕ :=
  let w := p.take q
  ((List.range q).filter (fun k => w.take k == w.drop (q - k))).foldl max 0

#eval (List.range' 1 7).map (prefixFn "ababaca".toList)
-- [0, 0, 1, 2, 3, 0, 1]

-- the suffix array of banana: the start positions of the suffixes in sorted order
def suffixArray (s : List Char) : List ℕ :=
  (List.range s.length).mergeSort (fun i j => decide (s.drop i ≤ s.drop j))

#eval suffixArray "banana".toList
-- [5, 3, 1, 0, 4, 2]
```

输出与@fig:str-automaton和@fig:str-suffix-array一致。@thm:str-kmp和@thm:str-kasai的界以及快速算法的正确性不在 Mathlib 中。在 Lean 中证明@thm:str-kmp时，要陈述证明中的不变量$q = \sigma(t[0:i])$，并在整个循环中保持它不变。
