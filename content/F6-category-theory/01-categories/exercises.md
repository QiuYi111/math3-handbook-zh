---
title: 练习
---

::: exercise exr:cat-divisors-of-6 {level=1}
设$P = \{1, 2, 3, 6\}$，按整除关系排序。列出$P$的范畴中的态射，并写出不是恒等态射的那些态射对如何复合的复合表。其图中哪一个方块可交换？为什么它必然可交换？
:::

::: exercise exr:cat-n-plus-isos {level=1}
求$\mathsf{B}(\mathbb{N}, +)$、$\mathsf{B}(\mathbb{Z}, +)$和$\mathsf{B}(\mathbb{Z}, \cdot)$的同构。这三个范畴中哪些是广群？
:::

::: exercise exr:cat-two-objects {level=1}
描述所有满足以下条件的范畴：有两个对象$a$和$b$，且没有从$a$到$b$或从$b$到$a$的态射。其中哪些是广群？其中哪些恰好有两个态射？
:::

::: exercise exr:cat-opposite-poset {level=1}
设$(P, \le)$为一个偏序集。证明：$P$的范畴的对偶范畴，是$P$上以反向序$\ge$构成的范畴。$\mathsf{2}$的对偶是什么？
:::

::: exercise exr:cat-one-sided-identity {level=1}
设$X$是某范畴中的一个对象，且$e \colon X \to X$对每一个目标为$X$的态射$f$满足$e \circ f = f$。证明$e = 1_X$。只需验证$e$的两个恒等律之一。
:::

::: exercise exr:cat-left-right-inverse {level=1}
设 $f \colon X \to Y$，且设 $g, h \colon Y \to X$满足 $g \circ f = 1_X$ 和 $f \circ h = 1_Y$。证明 $g = h$，并推得 $f$ 是一个同构。
:::

::: exercise exr:cat-mono-ring {level=2}
证明：环同态是 $\mathsf{Ring}$ 中的单同态当且仅当它是单射。写出环 $\mathbb{Z}[t]$ 的作用，并说明证明中使用了 $\mathbb{Z}[t]$ 的哪一个性质。
:::

::: exercise exr:cat-epi-set {level=2}
证明：一个函数是$\mathsf{Set}$的上同态当且仅当它是满射。再证明在$\mathsf{FinSet}$中也成立，并说明该证明为什么在那里仍然适用。
:::

::: exercise exr:cat-gaussian {level=2}
证明满射的环同态是$\mathsf{Ring}$的上同态。再证明包含映射$\mathbb{Z} \to \mathbb{Z}[i]$不是$\mathsf{Ring}$的上同态，并与@thm:cat-epi-ring比较。
:::

::: exercise exr:cat-split-ab {level=2}
1. 证明每一个$\mathsf{Vect}_K$的满射都是分裂的。
2. 证明包含映射$\mathbb{Z} \to \mathbb{Q}$是$\mathsf{Ab}$的单同态，但不是分裂的。
3. 找出一个不是分裂的$\mathsf{Ab}$的满同态。
:::

::: exercise exr:cat-fields-initial {level=2}
一个范畴中的对象 $I$ 被称为初始对象，当且仅当从 $I$ 到每个对象恰好存在一个态射。证明 $\mathbb{Z}$ 在 $\mathsf{Ring}$ 中是初始对象。然后证明域与环同态构成的范畴没有初始对象。（提示：域的同态保持特征。）找出特征为 $p$ 的域范畴中的初始对象。
:::

::: exercise exr:cat-monoids-three {level=2 compute=true}
手动找出所有三个元素的幺半群（在同构意义下），即具有一个对象和三个态射的范畴。使用元素 $1$、$a$ 和 $b$，按可逆元素构成的子群对情况分类。将你的列表与 $7$ 中 `fincat.Monoids(3)` 找到的幺半群进行比较。然后运行 `fincat.Monoids(4)`，统计阶为 $4$ 的幺半群数量。
:::

::: exercise exr:cat-lean-iso-mono {level=2 lean=true}
在 Mathlib 中，`g : Z ⟶ X` 和 `f : X ⟶ Y` 的复合写作 `g ≫ f`，先进行 `g`，再进行 `f`。证明同构可以消去：

```lean
import Mathlib.CategoryTheory.Iso
open CategoryTheory

example {C : Type*} [Category C] {X Y Z : C} (f : X ⟶ Y) [IsIso f] (g h : Z ⟶ X)
    (w : g ≫ f = h ≫ f) : g = h := by
  sorry
```

这个陈述在书中$g \circ f$的记号下，给出了@def:cat-mono-epi中的两个消去律中的哪一个？
:::

::: lean exr:cat-lean-iso-mono
:::

::: exercise exr:cat-mono-divisible {level=3}
1. 写出 @thm:cat-mono-concrete 对于 $\mathsf{Grp}$ 和 $\mathsf{Top}$ 的完整证明。
2. 一个阿贝尔群 $D$ 称为 *可除的*，当且仅当对每个 $d \in D$ 和每个整数 $n \ge 1$，都存在 $x \in D$ 使得 $nx = d$ 成立。证明 $\mathbb{Q}$ 和 $\mathbb{Q}/\mathbb{Z}$ 是可除的，并且可除群在同态下的像也是可除的。
3. 在$\mathsf{Ab}$的可除群构成的满子范畴中，证明商映射$\mathbb{Q} \to \mathbb{Q}/\mathbb{Z}$是单同态。所以单同态不必是单射，第 1 部分在这个范畴中不成立。
:::

::: exercise exr:cat-epi-dense {level=3}
证明@prop:cat-epi-hausdorff的逆命题：若$e \colon X \to Y$是$\mathsf{Haus}$中的满态射，则它的像稠密。（提示：令$C$为$e(X)$的闭包。将两份$Y$沿$C$黏合，证明所得$Z$是 Hausdorff 的，并比较两个包含映射$Y \to Z$。）
:::

::: exercise exr:cat-localization {level=3}
设$R$为整环，$S$为乘法集，且满足$0 \notin S$（A4，@def:idom-ring-of-fractions）。证明映射$R \to S^{-1}R$、$a \mapsto a/1$是$\mathsf{CRing}$的单同态且满同态。在什么条件下它是同构？
:::

::: exercise exr:cat-slice-iso {level=3}
设$X$为一个集合。

1. 一个从$p \colon A \to X$到$q \colon B \to X$的$\mathsf{Set}/X$的态射$f$是$\mathsf{Set}/X$的同构，当且仅当$f$是双射。
2. 推得$p$与$q$是$\mathsf{Set}/X$中的同构对象，当且仅当对每个$x \in X$，纤维$p^{-1}(x)$与$q^{-1}(x)$有相同的基数。
3. 在$\mathsf{Set}/\{0, 1\}$中，对象为从至多含$3$个元素的集合出发的映射，这个满子范畴有多少个同构类？
:::

::: exercise exr:cat-linderholm {level=4 source=linderholm1970}
本题逐步推导@thm:cat-epi-grp。

1. 设 $H = S_3$ 和 $K = A_3$。列出证明中的集合 $X$，并将 $g_1(h)$ 和 $g_2(h)$ 写成 $X$ 的排列，用于 $h = (1\,2)$。验证 $g_1$ 和 $g_2$ 在 $A_3$ 上一致。
2. 在$\mathsf{Ab}$中，用更短的证明说明每个上同态都是满射：把商映射$H \to H/K$与零映射作比较。为什么这个证明在$\mathsf{Grp}$中不成立？
3. 证明@thm:cat-epi-grp也适用于有限群构成的满子范畴。
:::

::: exercise exr:cat-freyd-outline {level=4 source=freyd1970}
设$\mathsf{hTop}_*$为对象是带基点空间、态射是带基点映射的同伦类（G1，@def:fsp-homotopy）的范畴。当存在一种方式将每个对象映射到一个集合、每个态射映射到一个函数时，称该范畴为*具体范畴*。这种映射必须保持复合与恒等态射，并且必须将具有相同始端和终端的不同态射映射到不同的函数。第二章对此作了精确说明。弗雷德证明了$\mathsf{hTop}_*$不是具体范畴[@freyd1970]。

1. 说明为何$\mathsf{Set}$、$\mathsf{Grp}$以及@ex:cat-concrete中的每一个范畴都是具体的。
2. 证明每个小范畴都是具体的：把$X$送到所有以$X$为目标的态射构成的集合。
3. 阅读弗雷德的论文概要。说明一个具体范畴具有而$\mathsf{hTop}_*$缺乏的态射性质。
:::

## 谈谈你的想法

- 在$\mathsf{B}(\mathbb{Z}/3)$中，群的元素变成了箭头，而对象不携带任何信息。与朋友讨论$\mathsf{B}(\mathbb{Z}/3)$和群$\mathbb{Z}/3$是否是同一回事，以及什么样的回答可以成立。
- 包含映射$\mathbb{Z} \to \mathbb{Q}$是环的上同态。把这种映射叫作“上同态”是否名不副实，还是这个例子说明了环的某个真实性质？请在讨论中使用公式$f(m/n) = f(m) f(n)^{-1}$。
- 对偶性以一换二，证明两个定理。找出 A3 或 G1 中一个具有真对偶的定理，一个具有假对偶的定理，并解释其差异。
- 把一个数的“因数范畴”教给知道整除、但不了解范畴的人。这里以$12$为例。让来让他们画 Hasse 图，然后要求他们数出所有箭头（包括恒等态射和复合态射），最后再展示@fig:cat-divisors。
- 一个小项目：用包`fincat`，对每个$n \le 200$构造$n$的因数范畴，并把它有多少个态射与$\sum_{e \mid n} d(e)$比较，其中$d(e)$是$e$的因数个数。然后，用$n$的素因数分解中的指数，写出这个数的公式。
