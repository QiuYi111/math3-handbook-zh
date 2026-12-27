---
title: 逻辑与搜索
---

迄今所学的策略仅适用于某一类特定目标。本节介绍的策略是搜索策略：它们将规则应用于目标，将其拆分，并在某个分支失败时回溯。这些策略可以证明多种形式的目标，但失败并不意味着目标为假。

## 自洽的

策略`tauto`证明了命题逻辑的重言式，即F1中的公式@sec:tautologies，这些公式对它们字母的所有真值都为真。这些字母可以代表任何命题：

```lean
example (p q : Prop) : (p → q) → (¬ q → ¬ p) := by tauto
example (p q r : Prop) : (p ∨ q) ∧ r ↔ (p ∧ r) ∨ (q ∧ r) := by tauto
example (p q : Prop) : (p → q) ∨ (q → p) := by tauto
```

第三个目标需要经典逻辑，`tauto`用的是经典逻辑。`tauto`把假设和目标拆成各部分，每条分支都用某个假设封闭。命题逻辑是可判定的，所以在这类目标上，`tauto`成功当且仅当目标是重言式。在$(p \to q) \to (q \to p)$上它因`Tactic tauto failed`而失败；真值$p$取假、$q$取真，就说明了原因。

## 阿西欧

策略`aesop`用一组规则[@limperg2023aesop]搜索证明。一条规则作用于一个目标，产生零个或多个新目标。规则分三类：

- 归一化规则最先作用于每个目标。主要的一条是`simp_all`，它把目标和所有假设放在一起化简；
- 安全规则永远不会丢失可证明的目标，例如将`p ∧ q`拆分为`p`和`q`，或引入一个变量。Aesop 在应用这些规则时不会回溯；
- 不安全的规则可能导致死胡同，例如应用一个前提可能不成立的引理。每个规则都有成功概率，比如50%。

Aesop 维护一棵目标树，如@fig:auto-aesop-search所示。每一步它都扩展概率最高的未完成目标。目标的概率是通向它的各条不安全规则的初始概率之积。这是最佳优先搜索。当根目标被证明时搜索结束：对根目标使用某条规则后，所有子目标都已用同样的方式被证明。

::: figure fig:auto-aesop-search {fig=f4-auto-aesop-search width=1.0}
一棵搜索树`aesop`。每个方框是一个目标，每条箭头是一个带有概率的规则。搜索总是优先扩展概率最高的开放目标：此处左侧目标概率为0.5，失败；搜索接着转向概率为0.25的目标，该目标最终关闭。安全规则没有标注数字，因为搜索永远不会再次访问它们。
:::

如同`simp?`，`aesop?`打印出它找到的证明作为战术脚本：

```lean
example {α : Type*} (s t : Set α) (x : α) (h : x ∈ s) : x ∈ s ∪ t := by
  simp_all only [Set.mem_union, true_or]
example {α : Type*} (p q : α → Prop) (h : ∀ x, p x → q x) (a : α) (ha : p a) :
    ∃ x, q x := by
  apply Exists.intro
  · apply h
    exact ha
```

这些是`aesop?`为两个目标生成的脚本。在第二个目标中，`apply Exists.intro`将证人保留为一个元变量。然后`apply h`留下目标`p ?w`，而`exact ha`将证人固定为`a`。Mathlib 自己添加了一些规则：标记为`@[aesop safe]`或`@[aesop unsafe 50%]`的引理会加入规则集，如同简化引理加入简化集合一样。

Aesop 有时会失败，而小小的一步就能帮它成功。在目标`s ∩ u ⊆ t ∩ u`中，已知`h : s ⊆ t`，它却因`failed to prove the goal after exhaustive search`而停下，尽管这个目是 Mathlib 中的一条引理。执行`intro x hx`后，`aesop`证明了该目标。它的规则无法触及集合的元素，直到`intro`为其中一个元素命名。

## grind 策略

策略`grind`收集假设中的事实以及目标的否定，并寻找矛盾。它的核心是等式闭包@nelson1980。它把已知相等的项归入同一类，并按照两条规则合并类。假设$s = t$会合并$s$和$t$所在的类。如果$s$和$t$在同一个类中，那么$f(s)$和$f(t)$也在同一个类中。例如：

```lean
example (f : ℕ → ℕ) (a b c : ℕ) (h1 : f a = b) (h2 : f b = c) (h3 : a = b) :
    f c = c := by grind
```

由`h3`，$a$与$b$属于同一类；由`h1`，$f(a)$也属于同一类。由于$a$与$b$相等，故$f(a)$与$f(b)$相等，且由`h2`可知该类得到$c$。现在该类包含$a, b, c, f(a), f(b)$。由于$c$与$a$相等，故$f(c)$加入$f(a)$的类，因此$f(c) = c$。这与否定的目标$f(c) \ne c$矛盾。

围绕这个核心，`grind`提供了带`ℤ`和有序域上的线性算术求解器、交换环求解器等等。当带`@[grind]`标记的引理的模式出现在各项中时，它还会实例化这些引理。固定版本中`grind`的文档说明，它的线性整数算术求解器是完备的。第7.6节展示了一个目标：`grind`能证明它，而`omega`不能。

```lean
example (x y : ℤ) (h1 : x ≤ y) (h2 : y < x + 1) : x = y := by grind
example (xs : List ℕ) (h : xs ≠ []) : 0 < xs.length := by grind
```

`grind?`会打印出一个调用`grind only [...]`，并附上它用到的引理。对于库中的引理，`grind`只使用为它做了标记的引理。它在$\sin^2 x + \cos^2 x = 1$上失败，而`simp`能用 Mathlib 的一条 simp 引理证明它。

## fun_prop 与连续性

策略`fun_prop`证明了在复合运算下封闭的函数性质：连续性、可微性、可测性。它将函数分解为各个部分，并利用各部分以及组合方式的引理。

```lean
example : Continuous (fun x : ℝ => x ^ 2 + Real.sin x) := by fun_prop
example : Differentiable ℝ (fun x : ℝ => x ^ 2 + Real.sin x) := by fun_prop
example : Continuous (fun x : ℝ => Real.exp (x ^ 2) * Real.cos x) := by fun_prop
```

当某部分需要条件时，`fun_prop`指明了该条件：

```text
example : Continuous (fun x : ℝ => 1 / x) := by fun_prop
error: `fun_prop` was unable to prove `Continuous fun x => 1 / x`

Issues:
  Failed to prove necessary assumption `∀ (x : ℝ), x ≠ 0` when applying theorem `Continuous.div₀`.
```

按照 Mathlib 的定义，函数$1/x$在$0$处不连续，因为$1/0 = 0$。较早的策略`continuity`通过与`fun_prop`相同的搜索方式`aesop`证明连续性。它较慢，新代码使用`fun_prop`。

::: check chk:auto-search
1. `(p → q) → (¬ p → ¬ q)` 是否是重言式？`tauto` 对它做了什么？
2. 在上面`grind`的例子中，当你去掉`h3`时，会得到哪些项的类别？目标命题是否仍然可证明？
3. 为什么`aesop`在真命题上会失效，而`tauto`在重言式上不会失效？
:::
