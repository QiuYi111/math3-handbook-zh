---
title: 类型论中的集合
---

画出集合$2 = \{0, \{0\}\}$作为一棵树。根是这个集合，其下方为每个元素对应的一个点。元素$0$是空集，因此它的点下方没有其他内容。元素$\{0\}$下方有一个点。这是@fig:fpax-tree-set中的左树。

右边的树要大得多。根节点对应每一个自然数。点$0$是空集，其余每个点下面都有一个点。如果我们只关心哪些元素出现，那么我们再次看到$0$和$\{0\}$。因此，这两棵树表示相同的集合。

::: figure fig:fpax-tree-set {fig=f9-fpax-tree-set width=0.95}
两棵树对应集合$\{0, \{0\}\}$。在左树中，根节点的分支标注了两个真值的名称。在右树中，它们标注了自然数的名称。除分支0外，所有分支都给出相同的元素。
:::

## 带索引类型的树

类型论让我们能用这种递归方式定义类型。该定义在 F3（@def:stl-pre-set）中给出，下面我们把它放在宇宙的背景下再讲一遍。

::: definition def:fpax-pset (用树表示集合)
设 $\mathcal{U}$ 为类型的宇宙。**把集合看作树**的观点包含三部分。一个在 $\mathcal{U}$ 上的*树*是 $\mathcal{U}$ 中的一个类型 $\alpha$，并附上一个对每个 $i : \alpha$ 给出的树 $x_i$。我们把它记为 $(x_i)_{i : \alpha}$。对树作递归，如果满足下面两条，就称 $(x_i)_{i : \alpha}$ 和 $(y_j)_{j : \beta}$ *作为集合相等*：

- 对于每一个$i$，都存在一个$j$，使得$x_i$和$y_j$作为集合是相等的，且
- 对于每一个$j$，都存在一个$i$，使得$x_i$和$y_j$作为集合是相等的。

在 $\mathcal{U}$ 上的一个*集合*是若干棵作为集合相等的树组成的类。如果存在一个 $j$，使得 $x$ 和 $y_j$ 作为集合相等，那么树 $x$ 的集合就是 $(y_j)_{j : \beta}$ 的元素。“如果……那么……”这种说法力度较弱，不能改成“当且仅当”。
:::

这种相等不计分支的顺序，也不计重复，本应如此。在 Mathlib 中，宇宙 `Type u` 上的树组成类型 `PSet.{u}`，其字段为 `Type` 和 `Func`。相等关系是 `PSet.Equiv`，集合的类型是 `ZFSet.{u}`。

::: example ex:fpax-two-trees (一个集合，两棵树)
下面是图中两棵树在 Lean 4 中的写法，以及它们表示同一集合的证明。

```lean
def tree₁ : PSet.{0} := ⟨Bool, fun b => cond b {∅} ∅⟩

def tree₂ : PSet.{0} := ⟨ℕ, fun n => if n = 0 then ∅ else {∅}⟩

theorem trees_equiv : PSet.Equiv tree₁ tree₂ := by
  refine PSet.equiv_iff.2 ⟨fun b => ?_, fun n => ?_⟩
  · cases b
    · exact ⟨Nat.zero, .refl _⟩
    · exact ⟨Nat.succ .zero, .refl _⟩
  · cases n with
    | zero => exact ⟨false, .refl _⟩
    | succ n => exact ⟨true, .refl _⟩

theorem same_set : ZFSet.mk tree₁ = ZFSet.mk tree₂ := ZFSet.sound trees_equiv
```

用文字表述：对 `false` 选 $0$，对 `true` 选 $1$。反过来，对 $0$ 选 `false`，对其他每个数都选 `true`。这个证明就是这些选择的表格。最后一行说明：相等的树给出集合类型中*同一个*对象，因此我们可以在任何地方用一个替换另一个。
:::

## 哪些公理成立？

所有公理都成立：@thm:stl-zfset-axioms说明每个宇宙上的集合满足 ZFC，其证明给出了每条公理对应的树。例如，$(x_i)_{i : \alpha}$的幂集对类型 $\alpha$ 的每个子集都有一个分支。基础公理成立，因为树中没有向下无限延伸的路径。每次都要问两个问题：新的索引类型是否仍在 $\mathcal{U}$ 中？这个构造是否保持相等？

替换公理中，第二个问题需要小心。设 $f$ 是从集合到集合的函数，设 $x$ 为 $(x_i)_{i : \alpha}$ 的集合。$x$ 的像应该是某棵树的集合，这棵树的索引类型仍是 $\alpha$，其 $i$ 分支是 $f(x_i)$ 的一棵树。但 $f(x_i)$ 是树的类。我们取这个类中的哪一棵树？对无穷多个 $i$，这就需要做一次选择。

有两个答案。

- *函数在树上给出。* 假设 $f$ 来自一个从树到树的函数 $F$，且该函数保持相等。那么我们取 $F(x_i)$，无需选择。日常工作中的函数，如 $x \mapsto \{x\}$ 或 $x \mapsto \bigcup x$，都属于这一类。在 Mathlib 中，它们是 `ZFSet.Definable₁ f` 的实例。
- *函数是任意的。* 那么我们就用类型论的选择公理。在 Mathlib 中，这就是 `Classical.allZFSetDefinable`：有了选择公理，集合之间的每个函数都有这样的 $F$。在 @exr:fpax-replacement 中，请再来看这两种情况。

采用第二个答案时，模型满足的要求比 ZFC 更多。ZFC 的替换公理只适用于由公式给出的函数。在 $\mathcal{U}$ 上的集合对类型论中的*所有*函数都满足替换公理。

::: pitfall
Mathlib 中的`Definable`一词并不是说“由集合论的公式定义”。它说的是：这个函数来自树上的函数。
:::

## 宇宙与不可达基数

在 $\mathcal{U}$ 上的所有树构成的类型不在 $\mathcal{U}$ 中。如果它在，我们就能把它当作索引类型，做出“所有树的树”，也就是一个包含所有集合的集合。在 Lean 中，宇宙依次是 `Type 0`、`Type 1`、`Type 2` 等。类型 `ZFSet.{0}` 在 `Type 1` 中，在那里它和其他索引类型一样。因此在 `Type 1` 上有一个*集合*，其元素是 `Type 0` 上所有集合的副本（@fig:fpax-universes）。

::: figure fig:fpax-universes {fig=f9-fpax-universes width=0.9}
两个宇宙上的集合。大锥是 `ZFSet.{1}`。其中带阴影的锥是 `ZFSet.{0}` 的一个副本，它是大锥中的一个元素。它的高度是 `univ.{0,1}`，即 `Type 0` 的序数个数；它是大锥中的一个不可达基数。
:::

在集合论中，我们知道这个图景：如果 $\kappa$ 不可达，那么 $V_\kappa$ 是一个满足 ZFC 所有公理的集合（@thm:cum-inaccessible-model）。一个宇宙就扮演这样的 $V_\kappa$ 的角色。Mathlib 中有精确的陈述。设 `univ.{0,1}` 为 `Type 0` 的序数所构成的类型 `Ordinal.{0}` 的基数，在 `Type 1` 中计数。

```lean
open Cardinal in
example : (univ.{0, 1}).IsInaccessible := IsInaccessible.univ
```

它说这个数不可数、是正则的，并且是强极限。如果 $\alpha$ 在 `Type 0` 中，那么 `Set α` 也在其中，所以这个数是强极限。在 `Type 0` 中的类型和，只要索引类型在 `Type 0` 中，也在其中，所以这个数是正则的。

这就是 12.1 节力量的来源。在 `Type 1` 中，程序有一个 ZFC 的集合模型，因此可以证明 ZFC 是一致的。这个模型对 CH 没有帮助。CH 在 `ZFSet.{0}` 中是否成立，问的其实是 CH 对程序的类型是否成立。我们需要一个可以改变的模型。

::: check chk:fpax-sets
1. 索引类型为 `Bool` 的树，如果分支只能是空树和 $\{0\}$ 的树，那么这样的树有多少棵？它们给出多少个不同的集合？
2. 一个学生对树定义了一个函数：“根节点处分支的个数，如果它是有限的”。这是集合上的函数吗？
3. 在证明 `ZFSet.{0}` 满足幂集公理时，在哪里用到了 `Set α` 与 `α` 在同一个宇宙中？
:::
