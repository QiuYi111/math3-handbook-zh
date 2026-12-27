---
title: 答案与解法
---

## 检查题的答案

::: answer chk:blue-history
1. 他查阅了兰兰的《分析基础》，该书从自然数出发构建数系，直到复数。他在1977年完成这项工作，并将其作为毕业论文。
2. HOL Light 检查了该证明的大部分内容。平面图列表来自一个程序，尼普科夫等人已在 Isabelle 中验证过该列表是完整的。
3. 第一：庞大的证明需要庞大的库，而这个库的价值往往比定理本身更高。第二：庞大的证明需要许多人，因此需要一个让他们分担工作的计划。
:::

::: answer chk:blue-blueprint
1. 节点`def:gcd`和`def:prime`。
2. 循环会使某个节点经由其他节点依赖自身。这样就不存在一个顺序，能让每个节点都排在其所用的节点之后，该节点的证明也就成了循环论证。
3. 是的。取一个节点，其证明使用了在 Lean 中已陈述但未证明的引理。对于`leanblueprint`，其证明已就绪，因为它可以通过其`sorry`使用该引理。在本章中，在引理被证明之前，它仍未就绪。
:::

::: answer chk:blue-lte
1. 证明很长，也很精细；很少有人完整读过，他对此也有些怀疑。形式化证明会检查每一步，包括那些别人没读过的步骤。
2. 它包含了证明中最难的部分，而且可以独立于凝聚数学的其余部分来陈述和证明。一旦它完成，关于主要论证的疑虑就消失了。
3. 一部分工作，具有精确的形式化陈述。人们可以在不知道它如何被使用的情况下证明它，其他人也可以在它被证明之前就使用它。
:::

::: answer chk:blue-pfr
1. 如果$A$是子空间，那么$A + A = A$，所以$K = 1$有效，而$A$被它自身的一个平移覆盖。猜想说，接近这种情况的集合也接近一个子空间。
2. 鲁扎斯距离只需要熵定律的陈述。在 Lean 中，引理的证明即使仍是`sorry`，也可以使用它，所以只要这些陈述进入 Lean，鲁扎斯距离的工作就可以开始。
3. 最长路径有 17 个节点。路径上的每个节点只能在它前一个节点完成后才能开始，所以这条路径需要 17 天，无论有多少工人。
:::

::: answer chk:blue-flt
1. 若$a^n + b^n = c^n$且$p$整除$n$，则$(a^{n/p})^p + (b^{n/p})^p = (c^{n/p})^p$。每个$n \ge 3$要么有素因子$p \ge 3$，要么能被 4 整除。情形$n = 4$和$n = 3$是费马和欧拉的旧定理，所以只剩下素数$p \ge 5$。
2. 意思是：该项目在 Lean 中，从 1989 年底前发表的一组陈述证明了该定理，并在 Lean 中陈述这些陈述而不加证明。图中一个灰色节点，马祖尔 1977 年的定理，就是这样一个陈述。
3. 把现代数论的主要对象引入 Mathlib，以供他人使用。或者：提供一份文档，让人们能逐个节点地跟随现代证明。
:::

::: answer chk:blue-contribute
1. 蓝图说明哪些节点已就绪，哪些节点无人处理，以及纸面上的证明是什么。没有纸面上的证明，节点的 Lean 代码就很难写。
2. 在你的节点上运行`#print axioms`。如果`sorryAx`在列表中，找出`sorry`：在你的证明中，或在你的证明所用的节点中。如果它在你所用的节点中，你的节点没有问题，但警告来自另一个节点。
3. 小的拉取请求容易审查，其中的错误也容易发现。大的拉取请求要等更久，而且在等待期间可能与其他人的工作冲突。
:::

## 解答

::: solution exr:blue-read-frontier
就绪的节点是`prop:divides-rules`、`thm:division-algorithm`、`def:coprime`和`def:prime`：它们所用的所有节点都已证明。其余节点在等待。`thm:bezout`节点等待`prop:divides-rules`和`thm:division-algorithm`。`lem:div-coprime-divides`节点等待`thm:bezout`和`def:coprime`。欧几里得引理等待`lem:div-coprime-divides`和`def:prime`，而`cor:pc-euclid-many`等待欧几里得引理。`prop:ind-prime-product`节点等待`def:prime`，基本定理等待`cor:pc-euclid-many`和`prop:ind-prime-product`。
:::

::: solution exr:blue-draw-short
一张有五个节点的蓝图：`def:divides`；`prop:divides-rules`，它使用`def:divides`；`def:prime`，它使用`def:divides`；`ex:ind-prime-divisor`，其中每个$N \ge 2$都有一个素因子，它使用`def:prime`；以及`thm:infinitely-many-primes`，它使用`prop:divides-rules`、`def:prime`和`ex:ind-prime-divisor`。定理的证明需要这样的规则：由$q \mid N$和$q \mid M$得到$q \mid N - M$；以及没有素数整除 1 这一事实。两者都来自规则和素数的定义。上面列表的顺序就是一个拓扑顺序。图有六条弧：从`def:divides`到`prop:divides-rules`和`def:prime`；从`def:prime`到`ex:ind-prime-divisor`和定理；从`prop:divides-rules`和`ex:ind-prime-divisor`到定理。
:::

::: solution exr:blue-colours
在本章的状态中，该节点已被陈述：它尚未就绪，因为它所使用的一个节点尚未证明，但它的陈述已在 Lean 中。按照`leanblueprint`的规则，证明可以开始：它所使用的两个节点都已陈述，这就够了。
:::

::: solution exr:blue-history-order
用 Automath 检查《分析基础》（1977 年）。Coq 中的四色定理（2005 年）。Coq 中的奇数阶定理（2012 年）。Flyspeck 在 HOL Light 和 Isabelle 中完成（2014 年）。Liquid Tensor Experiment 在 Lean 3 中完成（2022 年）。PFR 猜想在 Lean 4 中完成（2023 年）。
:::

::: solution exr:blue-write-chapter
核准则只使用定义，秩-零度定理使用维数理论，推论两者都用。

```latex
\begin{theorem}[Rank-nullity]\label{thm:fla-rank-nullity}
  \lean{LinearMap.finrank_range_add_finrank_ker} \leanok
  \uses{def:fla-kernel, def:fla-image}
  If $V$ has finite dimension, then $\dim \operatorname{im} T + \dim \ker T = \dim V$.
\end{theorem}
\begin{proof}
  \leanok \uses{thm:fla-kernel-image-subspaces}
  Extend a basis of the kernel to a basis of $V$.
\end{proof}

\begin{theorem}\label{thm:fla-kernel-injective}
  \lean{LinearMap.ker_eq_bot} \leanok \uses{def:fla-kernel}
  $T$ is injective exactly when $\ker T = \{0\}$.
\end{theorem}
\begin{proof}
  \leanok
  If $T u = T v$, then $u - v$ is in the kernel.
\end{proof}

\begin{corollary}\label{cor:fla-injective-iff-surjective}
  \lean{LinearMap.injective_iff_surjective} \leanok
  An operator of a space of finite dimension is injective exactly when it is surjective.
\end{corollary}
\begin{proof}
  \leanok \uses{thm:fla-rank-nullity, thm:fla-kernel-injective}
  $T$ is injective iff $\dim \ker T = 0$ iff $\dim \operatorname{im} T = \dim V$.
\end{proof}
```

第 9.6 节中秩-零度定理的证明还使用了补空间的存在性。在完整的蓝图中，这会再多一个节点，或一个指向 Mathlib 的`\mathlibok`节点。
:::

::: solution exr:blue-orders
节点$a$在$b$和$c$之前，而这两者都在$d$之前。所以没有$e$时有两种顺序：$a, b, c, d$和$a, c, b, d$。节点$e$可以放进这种顺序的五个位置中的任意一个，所以共有$2 \cdot 5 = 10$种顺序。其中两种以$e$开头：$e, a, b, c, d$和$e, a, c, b, d$。
:::

::: solution exr:blue-workers-bound
每天工人最多证明$k$个节点，所以$t$天后最多证明$kt$个节点。所有$n$个节点都被证明，当且仅当$kt \ge n$，也就是$t \ge \lceil n/k \rceil$。设$v_1, \dots, v_L$是一条最长路径上的节点，其中有一条从$v_i$到$v_{i+1}$的弧。节点$v_{i+1}$只能在$v_i$被证明之后的一天开始，所以$v_i$在第$i$天或更晚被证明，而$v_L$在第$L$天或更晚被证明。对 PFR 图，两名工人的界是$\max(17, 47) = 47$，四名工人是$\max(17, 24) = 24$，八名工人是$\max(17, 12) = 17$。该程序需要 47、24 和 17 天，所以它的计划是最好的。
:::

::: solution exr:blue-eight-days
最长路径是`thm:well-ordering`、`thm:division-algorithm`、`thm:bezout`、`lem:div-coprime-divides`、`thm:euclid-lemma`、`cor:pc-euclid-many`和基本定理。在七天计划中，这条路径上的第$i$个节点必须恰好在第$i$天被证明。所以`thm:bezout`在第 3 天被证明，而它所使用的所有节点都在第 2 天前被证明：`prop:divides-rules`、`thm:division-algorithm`、`thm:well-ordering`，以及结合`def:gcd`还有`def:divides`。节点`prop:divides-rules`和`def:gcd`使用`def:divides`，所以`def:divides`在第 1 天被证明，它们两者都在第 2 天被证明。节点`thm:division-algorithm`也在第 2 天被证明。这是第 2 天有三个节点，两名工人做不到。所以两名工人至少需要八天。
:::

::: solution exr:blue-leanblueprint-ready
13 个证明可以同时开始：每个节点都已陈述，所以每个证明所用的节点都已陈述。两名工人需要$\lceil 13/2 \rceil = 7$天，13 名工人需要一天。这与@exr:blue-workers-bound不矛盾，因为那个界假设证明只有在其所用节点都已证明时才能开始。在 Lean 中有`sorry`时，证明可以使用尚无证明的引理，所以链不再强制工作的顺序。最后一个证明完成的那天，就是整个定理首次有了不含`sorry`的证明的那天。
:::

::: solution exr:blue-frontier-run
`go test -v`的运行通过了测试`TestFTA`、`TestPFR`、`TestFrontierAllAtOnce`、`TestCycle`和`TestParseErrors`。下面的测试在每一轮中证明所有就绪节点，并检查前沿的大小。

```go file=examples/F4/blueprint/blueprint_test.go region=rounds
func TestFrontierAllAtOnce(t *testing.T) {
    g := load(t, "pfr.txt")
    done := map[string]bool{}
    var sizes []int
    for len(done) < len(g.Nodes) {
        front := Ready(g, done)
        sizes = append(sizes, len(front))
        for _, v := range front {
            done[v] = true
        }
    }
    want := []int{13, 14, 9, 11, 8, 4, 5, 9, 5, 5, 3, 2, 1, 1, 1, 1, 2}
    if len(sizes) != len(want) {
        t.Fatalf("sizes %v", sizes)
    }
    for i := range want {
        if sizes[i] != want[i] {
            t.Fatalf("sizes %v, want %v", sizes, want)
        }
    }
}
```

有 17 轮，各轮前沿分别有 13、14、9、11、8、4、5、9、5、5、3、2、1、1、1、1 和 2 个节点。在第$i$轮中，测试证明的是这样一些节点；以它们为终点的最长路径包含$i$个节点。关于$i$的归纳法说明了这一点。所以轮数等于最长路径上的节点数，即 17。
:::

::: solution exr:blue-ready-lean
解答的 Lean 代码组成一个文件。当节点未完成，且它所使用的每个节点都已完成时，该节点就绪。第一个断言由定义直接得出。对于第二个，关系`uses`在有限类型上无环，所以是良基的，而任何未完成且关于`uses`极小的节点都是就绪的。

```lean
namespace F4.Sol

def Ready {α : Type} (uses : α → α → Prop) (done : Set α) (b : α) : Prop :=
  b ∉ done ∧ ∀ a, uses a b → a ∈ done

theorem ready_independent {α : Type} (uses : α → α → Prop) (done : Set α) (a b : α)
    (ha : Ready uses done a) (hb : Ready uses done b) : ¬ uses a b :=
  fun hab => ha.1 (hb.2 a hab)

theorem exists_ready {α : Type} [Finite α] (uses : α → α → Prop)
    (acyclic : ∀ a, ¬ Relation.TransGen uses a a) (done : Set α) (h : ∃ b, b ∉ done) :
    ∃ b, Ready uses done b := by
  have : Std.Irrefl (Relation.TransGen uses) := ⟨acyclic⟩
  have wf : WellFounded uses :=
    (Finite.wellFounded_of_trans_of_irrefl (Relation.TransGen uses)).mono
      (fun _ _ hab => Relation.TransGen.single hab)
  obtain ⟨b, hb, hmin⟩ := wf.has_min doneᶜ h
  refine ⟨b, hb, fun a hab => ?_⟩
  by_contra ha
  exact hmin a ha hab
```

关系`Relation.TransGen uses`是传递的，`acyclic`说明它无自反性。在有限类型上，这样的关系由`Finite.wellFounded_of_trans_of_irrefl`可知是良基的，而`WellFounded.mono`把这一性质传给包含在其中的`uses`。然后`WellFounded.has_min`给出一个节点`b`，它在`done`之外，且`b`不使用`done`之外的任何节点。这就是纸上证明的走法，以一种 Mathlib 已经实现的形式给出。
:::

::: solution exr:blue-two-nodes
`IsCoprime a b`的定义是`∃ u v, u * a + v * b = 1`。乘以`c`：得到`c = a * (u * c) + v * (b * c)`，并且`a`整除这两项。

```lean
theorem coprime_dvd (a b c : ℤ) (hab : IsCoprime a b) (h : a ∣ b * c) : a ∣ c := by
  obtain ⟨u, v, huv⟩ := hab
  have hc : c = a * (u * c) + v * (b * c) := by linear_combination (-c) * huv
  rw [hc]
  exact dvd_add (dvd_mul_right a _) (dvd_mul_of_dvd_right h v)

theorem euclid_lemma (p a b : ℤ) (hp : Irreducible p) (h : p ∣ a * b) :
    p ∣ a ∨ p ∣ b := by
  by_cases ha : p ∣ a
  · exact Or.inl ha
  · exact Or.inr (coprime_dvd p a b ((Irreducible.coprime_iff_not_dvd hp).2 ha) h)

end F4.Sol
```

引理`Irreducible.coprime_iff_not_dvd`说，不可约元`p`与`a`互素，当且仅当它不整除`a`。这两个定理是蓝图中的两个节点，第二个使用第一个，正如它在@fig:blue-frontier中的弧所示。
:::

::: solution exr:blue-kepler
1998年的证明包含三种计算：大量线性规划问题、许多非线性不等式的区间算术检验，以及平面图的列表。Flyspeck在HOL Light中验证了不等式和线性规划问题。对于线性规划问题，外部求解器得出结果，HOL Light则检查了这些结果的简短证明证书。尼普科夫及其合作者在Isabelle中验证了平面图列表，两部分在关于该列表的一个陈述上交汇。因此，该结果依赖于两个系统，因为平面图部分的工作是在Isabelle中完成的。将你的阅读与论文[@hales2017]的引言部分进行对比。
:::

::: solution exr:blue-lte-lessons
抽象边界是Lean中一个定义或陈述，它将工作划分为两部分。一边的人进行证明，另一边的人使用它，而双方都不需要了解对方的细节。在以规范驱动开发的过程中，团队先写出形式化的陈述作为规范，再进行证明。在第九章中，Mathlib的维度`Module.finrank`就是一个抽象边界：秩-零度定理的证明使用了其性质，而非其定义。第9.1节中的形式化陈述，在证明之前用`sorry`进行了验证，这是规范先行的一个小例子。将你的答案与论文[@commelin2024]进行比较。
:::
