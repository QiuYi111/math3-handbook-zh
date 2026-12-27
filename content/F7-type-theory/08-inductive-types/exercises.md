---
title: 练习
---

::: exercise exr:indt-bool-rec {level=1}
用@def:indt-recursor写出`Bool.rec`的类型及其两条 ι 规则。证明：当动机为`fun _ => A`时，它就是条件式。
:::

::: exercise exr:indt-iota-tree {level=1}
设`t = Tree.node Tree.leaf 7 Tree.leaf`。写出`Tree.rec z s t`经过一个 ι 步后的项，以及 ι 步最终到达的不含递归器的项。步数是否与@prop:indt-iota一致？
:::

::: exercise exr:indt-which-positive {level=1}
下列`T`的构造子中，哪些是严格正的？对每个不是严格正的，指出其不良出现处。

1. `c : (Nat → T) → T`
2. `c : (T → Nat) → T`
3. `c : ((Nat → T) → Nat) → T`
4. `c : (n : Nat) → Fin n → T → T`
5. `c : Prod T T → T`
:::

::: exercise exr:indt-cases-on {level=1}
用`Nat.rec`定义`casesOn : {motive : Nat → Sort u} → (n : Nat) → motive 0 → ((k : Nat) → motive (k + 1)) → motive n`，并检验其两条 ι 规则。再用它定义前驱函数。
:::

::: exercise exr:indt-add-mul {level=2}
把加法和乘法写成系统 T 的项$\mathit{add}$和$\mathit{mul}$，对第二个参数递归，就像$\mathit{pred}$在@sec:indt-system-t中那样。以$m$和$n$为函数，计算`examples/F7/indt`的求值器在$\mathit{add}\,\underline{m}\,\underline{n}$和$\mathit{mul}\,\underline{m}\,\underline{n}$上所需的 β 步和 ι 步数，并与`indt -t`比较。
:::

::: exercise exr:indt-tree-rec {level=2}
用`Tree.rec`定义节点数`size : Tree α → Nat`和镜像`mirror : Tree α → Tree α`，镜像在每个节点交换两棵子树。用`Tree.rec`在`Prop`中证明`size (mirror t) = size t`。
:::

::: exercise exr:indt-nat-w-bool {level=2}
设$A = \mathrm{Bool}$，$B\,\mathrm{false} = \mathrm{Empty}$，$B\,\mathrm{true} = \mathrm{Unit}$，并设$N = \mathrm{W}_{a : A}\,B\,a$。

1. 定义$\mathrm{zero}, \mathrm{succ}$，并用$\mathrm{W.rec}$定义函数$\mathit{dbl} : N \to N$，满足$\mathit{dbl}\,\mathrm{zero} = \mathrm{zero}$和$\mathit{dbl}\,(\mathrm{succ}\,w) = \mathrm{succ}\,(\mathrm{succ}\,(\mathit{dbl}\,w))$。
2. 用 ι 步计算 $\mathit{dbl}\,(\mathrm{succ}\,\mathrm{zero})$。
3. 证明：对每个$f : \mathrm{Empty} \to N$，$\mathit{dbl}\,(\mathrm{sup}\,\mathrm{false}\,f)$和$\mathrm{zero}$按定义相等，但$\mathrm{sup}\,\mathrm{false}\,f$和$\mathrm{zero}$不按定义相等，而函数外延性可证明它们相等。
:::

::: exercise exr:indt-ev {level=2}
对于@sec:indt-families中的族`Ev`：

1. 用带下标的公式写出`Ev.rec`的类型。
2. 用`Ev.rec`证明`Ev n → ∃ k, n = k + k`。
3. 用`Ev.rec`和一个在索引 3 处失效的动机证明`¬ Ev 3`。
:::

::: exercise exr:indt-sigma {level=2}
依赖对`Sigma β`的`β : α → Type`只有一个构造子`mk : (a : α) → β a → Sigma β`。用@prop:indt-projection定义它的两个投影，写出每个投影的动机，并说明为什么第二个投影要借助第一个投影的 ι 规则才有类型。
:::

::: exercise exr:indt-acc-nat {level=2}
用`Nat.rec`证明`∀ n : Nat, Acc (· < ·) n`。使用动机`fun n => ∀ m, m < n → Acc (· < ·) m`。
:::

::: exercise exr:indt-compute {level=2 compute=true}
运行`indt -all`，检查`Chapter`中的十六个声明，并打印每个合格声明的递归器及 ι 规则。把每个递归器类型与 Lean 中`#check @T.rec`的输出比较，并解释每处差异。
:::

::: exercise exr:indt-lean-wtype {level=2 lean=true}
对@sec:indt-w-types中的二叉树`WTree α`，用`WType.elim`定义节点数`WTree.size : WTree α → Nat`。用`rfl`证明`WTree.size (WTree.node l a r) = WTree.size l + WTree.size r + 1`，并计算@fig:indt-w-tree中树的大小。然后读`#check @WType.equivSigma`，证明其逆映射把`⟨a, f⟩`送到`WType.mk a f`。
:::

::: lean exr:indt-lean-wtype
:::

::: exercise exr:indt-family-rec-type {level=3}
将@thm:indt-recursor-type推广到@def:indt-family的归纳族：写出带索引的构造子的次要前提，并证明每条 ι 规则保持类型。在`Vec.cons a v`处完整检查`Vec.rec`的步骤。
:::

::: exercise exr:indt-negative-bool {level=3}
设`E`只有一个构造子`mk : (E → Bool) → E`，并设`unmk : E → E → Bool`为其分情况定义，步骤为`unmk (mk f) → f`。证明`False`成立。注意`E`位于`Type`中。
:::

::: exercise exr:indt-w-initial-list {level=3}
对`List α`陈述@thm:indt-w-initial，函子为$X \mapsto 1 + \alpha \times X$，并用`List.rec`证明。说明此处唯一性不需要函数外延性。
:::

::: exercise exr:indt-compile-alt {level=3}
手工编译@sec:indt-compile中的`alt`：按@prop:indt-compile给出`motive`和`F`，使$g$满足`alt`的方程，并由$b_l$计算$g\,[5, 3, 2]$。
:::

::: exercise exr:indt-dybjer1994 {level=4 source=dybjer1994}
Dybjer 给出了归纳族的规则方案。对一个类型为$I$的索引写出该方案：构造子接受非递归参数$\vec{a}$和递归参数$(\vec{y} : \vec{B}) \to T\,(e(\vec{a}, \vec{y}))$，并返回$T\,(e_0(\vec{a}))$。读出消去规则和相等规则，检查`Vec`、`Fin`和`Ev`是否适用，并说明为什么索引不能使用递归参数。
:::

::: exercise exr:indt-paulinmohring1993 {level=4 source=paulinmohring1993}
在归纳构造演算中，有两个构造子的归纳命题只能消去到命题。说明原因：设有一个从`Or`到`Type`的消去子，定义`f : A ∨ A → Bool`，满足`f (Or.inl a) = true`和`f (Or.inr a) = false`，并用证明无关性由`A`的证明推出`False`。哪些归纳命题可以消去到`Type`而没有这种问题？
:::
