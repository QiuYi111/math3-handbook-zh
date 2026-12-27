---
title: 练习
---

::: exercise exr:aft-grp-weakly-initial {level=1}
设$U \colon \mathsf{Grp} \to \mathsf{Set}$为遗忘函子，且$S = \{a\}$。证明满足$(\mathbb{Z}/n, 1)$的$n \ge 1$，加上$(\mathbb{Z}, 1)$，构成在$S$上的一个解集。其中哪一个对象是$(S \downarrow U)$的初始对象？
:::

::: exercise exr:aft-subobjects-count {level=1}
计算$\mathbb{Z}/12$在$\mathsf{Grp}$中的子对象数。再计算具有$2$个点的平庸拓扑空间在$\mathsf{Top}$中的子对象数。
:::

::: exercise exr:aft-interval-coseparator {level=1}
设$f, g \colon \{\ast\} \to S^1$为取值于$1$和$i$的映射。写出一个具有$h \circ f \ne h \circ g$的连续$h \colon S^1 \to [0, 1]$。然后证明离散空间$\{0, 1\}$不是$\mathsf{CHaus}$中的分离子。
:::

::: exercise exr:aft-complete-lattice {level=1}
设$Q$是$\{0, 1\}$的子集，按包含关系排序，且设$P = \{0 < 1\}$。当$0 \in A$时，定义$G(A) = 1$；当$A \ne \varnothing$时，定义$G'(A) = 1$，否则取值为$0$。判断$G$与$G'$中哪一个保持所有最大的下界。当存在时，求其左伴随，并解释@alg:aft-poset为何不存在。
:::

::: exercise exr:aft-initial-limit {level=2}
设$\mathcal{C}$为一个范畴。证明对象$I$是初始对象当且仅当它是恒等函子$1_{\mathcal{C}}$的极限的顶点。对于从极限$(L, p)$出发的方向，首先证明$p_L = 1_L$，利用锥条件对态射$p_X \colon L \to X$。
:::

::: exercise exr:aft-free-ring {level=2}
证明：一个由集合 $T$ 生成的交换环至多有 $\max(|T|, \aleph_0)$ 个元素。由 @thm:aft-general 可推得遗忘函子 $\mathsf{CRing} \to \mathsf{Set}$ 有左伴随，其名称为________。
:::

::: exercise exr:aft-monoid-complete {level=2}
设$M$是一个含有多于一个元素的幺半群，视为只有一个对象的范畴。证明$M$不完备。当$M$有限时，直接证明该对象的两个副本的积不存在。当$M$无限时，证明$|M|$个副本的积不存在。
:::

::: exercise exr:aft-ab-solution-set {level=2}
设$U \colon \mathsf{Ab} \to \mathsf{Set}$为遗忘函子，且$S = \{a\}$。按照@prop:aft-free-group的证明的显式形式，针对$\mathsf{Ab}$来推导：设$\Sigma$为形如$(H, f)$的对，其中$H$是$\mathbb{N}$的子集上的阿贝尔群，设$P = \prod_{(H, f) \in \Sigma} H$，并设$p(a) = (f(a))_{(H, f)}$。证明$\langle p(a) \rangle \cong \mathbb{Z}$。
:::

::: exercise exr:aft-chaus-epi {level=2}
证明：对于$\mathsf{CHaus}$中的态射$f \colon K \to L$，仅当$h = k$是满射时才有$h \circ f = k \circ f$。使用余分离子$[0, 1]$和Urysohn引理。
:::

::: exercise exr:aft-commuting-pairs {level=2}
设$H \colon \mathsf{Grp} \to \mathsf{Set}$把$G$映到满足$a b = b a$的元素对$(a, b)$组成的集合。用@thm:aft-representable证明$H$可表示。求出表示群和泛元素。
:::

::: exercise exr:aft-weakly-terminal {level=3}
陈述并证明@thm:aft-initial的对偶：一个有弱终集的余完备范畴有终对象。陈述@thm:aft-general对右伴随的对偶形式。用它证明遗忘函子$\mathsf{Top} \to \mathsf{Set}$有右伴随，并指出它是什么。
:::

::: exercise exr:aft-small-cocomplete {level=3}
证明小余完备范畴是预序。然后证明小范畴完备当且仅当它余完备，并且此时（在同构意义下）它是一个完备格。
:::

::: exercise exr:aft-haus-reflective {level=3}
设$\mathsf{Haus}$是$\mathsf{Top}$中的所有豪斯多夫空间构成的满子范畴。用@thm:aft-general证明包含映射$\mathsf{Haus} \to \mathsf{Top}$具有左伴随。求直线有两个原点的反射，即$\mathbb{R} \times \{0, 1\}$中将$(x, 0)$与$(x, 1)$在$x \ne 0$处等同的商空间。
:::

::: exercise exr:aft-ab-coseparator {level=3}
证明$\mathbb{Q}/\mathbb{Z}$是$\mathsf{Ab}$中的余分离子。对于$A$中的$a \ne 0$，先定义一个在$a$处不为零的同态$\langle a \rangle \to \mathbb{Q}/\mathbb{Z}$。然后用Zorn引理把它扩张到$A$，利用$\mathbb{Q}/\mathbb{Z}$的每个元素对每个$n \ge 1$都有$n$等分部分这一点。由@thm:aft-special推出遗忘函子$\mathsf{Ab} \to \mathsf{Set}$有左伴随。
:::

::: exercise exr:aft-cocomplete {level=4 source=freyd1964}
设$\mathcal{A}$是完备的良幂范畴，且有余分离集，设$J$是小范畴。证明函子范畴$\mathcal{A}^J$完备，且对角函子$\Delta \colon \mathcal{A} \to \mathcal{A}^J$保持极限。由@thm:aft-special推出$\mathcal{A}$余完备。将此应用于$\mathsf{CHaus}$，并描述无限多个点的余积。
:::

::: exercise exr:aft-regular-open {level=4 source=hales1964}
设$C = \{0, 1\}^{\mathbb{N}}$为康托尔空间。开集$V$是正则的，当且仅当它是其闭包的内部。正则开集构成一个完备布尔代数$\operatorname{RO}(C)$，其中一族正则开集的并，是其并集的闭包的内部。证明$\operatorname{RO}(C)$作为完备布尔代数是可数集$\{x : x_n = 1\}$生成的。证明它恰好有$2^{\aleph_0}$个元素。解释为什么这还不能说明不存在$\mathbb{N}$上的自由完备布尔代数，以及@thm:aft-gaifman-hales补充了什么。
:::

::: exercise exr:aft-compute {level=2 compute=true}
设$Q$为$12$的约数，设$P$为$6$的约数，两者均按整除关系排序，且设$G(y) = \gcd(y, 6)$。

1. 按`TestMeets`测试中的做法，用`galois.New`构造这两个偏序集，并按递增顺序列出约数。手工验证$G$保持最大下界，并与`PreservesMeets`比较。
2. 由@alg:aft-poset手动计算左伴随，与`LeftAdjoint`和`galois.LeftAdjoint`比较。
3. 运行 `SolutionSet(Sym(4), 1)` 和 `SolutionSet(Sym(4), 2)`。每个列表包含多少个 $S_4$ 的子群？第二个列表中的多少个 $576$ 映射能生成整个 $S_4$？
:::

::: exercise exr:aft-lean {level=2 lean=true}
在 Mathlib 中，`SolutionSetCondition G`表述函子`G : D ⥤ C`的 Namely @def:aft-solution-set解集条件，其中索引集属于一个作为参数的宇宙`w`。下面，`SolutionSetCondition.{v} G`把`w`设为态射所在的宇宙`v`。定理`isRightAdjoint_of_preservesLimits_of_solutionSetCondition`就是@thm:aft-general，而`solutionSetCondition_of_isRightAdjoint`是它的逆命题。证明这两个命题：

```lean
import Mathlib.CategoryTheory.Adjunction.AdjointFunctorTheorems
open CategoryTheory Limits

universe v u u'

example {C : Type u} [Category.{v} C] {D : Type u'} [Category.{v} D]
    [HasLimits D] (G : D ⥤ C) [PreservesLimits G]
    (hG : SolutionSetCondition.{v} G) : G.IsRightAdjoint :=
  sorry

example {C : Type u} [Category.{v} C] {D : Type u'} [Category.{v} D]
    (G : D ⥤ C) [G.IsRightAdjoint] : SolutionSetCondition.{v} G :=
  sorry
```

注意，Mathlib 用`G.IsRightAdjoint`来表示$G$有左伴随这一命题。
:::

::: lean exr:aft-lean
:::

## 谈谈它

- 自由群可以由约简词构成，或通过@thm:aft-general构建。向朋友解释每种构造方式揭示了另一种所不具备的信息。
- 序数与完备布尔代数不满足解集条件的原因各不相同。用自己的话描述这两个原因。
- @thm:aft-freyd-preorder表明完备性与小性不能兼得。讨论：为什么伴随函子定理需要对象构成真类的范畴中的一组对象。
- 一般定理限制生成对象的大小，特殊定理则限制子对象，并要求一个分离集。对于群、向量空间和紧豪斯多夫空间，哪一个定理更容易应用？
- 小项目：用包`aft`列出阶为$8$的二面体群中由两个元素生成的子群，并统计生成各个子群的映射$\{a, b\} \to D_4$的数量。
