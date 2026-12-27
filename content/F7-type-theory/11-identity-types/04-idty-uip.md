---
title: UIP 与公理 K
---

第11.1节问过：同一个等式的两个证明是否相等。对于马丁-洛夫的恒等类型，这个问题有两种标准形式。

::: definition def:idty-uip (UIP 与公理 K)
类型$A$的**恒等证明的唯一性**是如下命题
$$ \Pi x\,y{:}A.\,\Pi p\,q{:}\mathrm{Id}_A(x, y).\,\mathrm{Id}_{\mathrm{Id}_A(x, y)}(p, q). $$
$A$的**公理K**是如下命题：对每个$x : A$和每个族$C : \mathrm{Id}_A(x, x) \to \mathrm{Type}$，
$$ C\,\mathrm{refl}_x \to \Pi p{:}\mathrm{Id}_A(x, x).\,C\,p. $$
:::

::: lean def:idty-uip
:::

施特赖歇尔提出的公理K是关于环路的归纳原理：要证明每个位于$x$处的环路的性质，只需证明它对$\mathrm{refl}_x$成立。这就是@fig:idty-j所说的J给不出的规则，因为K的动机把两个端点都固定了。UIP 是说，类型$A$的恒等类型至多有一个元素（在路径意义下）。

::: theorem thm:idty-k-uip (K 和 UIP 等价。)
对于每种类型$A$，$A$的公理K成立当且仅当$A$的UIP成立。
:::

::: proof
设 K 成立。固定$x$，对每个$y$和$q : \mathrm{Id}_A(x, y)$，在基点为$x$处对$q$作基于点的路径归纳，证明$\Pi p{:}\mathrm{Id}_A(x, y).\,\mathrm{Id}(p, q)$。基础情形是$\Pi p{:}\mathrm{Id}_A(x, x).\,\mathrm{Id}(p, \mathrm{refl}_x)$。这是族$C\,p = \mathrm{Id}(p, \mathrm{refl}_x)$的 K，其中情形$C\,\mathrm{refl}_x$的项是$\mathrm{refl}_{\mathrm{refl}_x}$。

设 UIP 成立，并给定$C$、$c : C\,\mathrm{refl}_x$和$p : \mathrm{Id}_A(x, x)$。UIP 给出路径$u : \mathrm{Id}(\mathrm{refl}_x, p)$，而$\mathrm{transport}^C(u, c)$是$C\,p$的一个项。∎
:::

::: lean thm:idty-k-uip
:::

前半部分的证明对$q$用路径归纳，并保持环路$p$固定；K 做了 J 做不到的事。赫德伯格证明：相等性可判定的类型满足 UIP，这仅靠恒等类型的规则、不加任何公理[@hedberg1998]。因此`Nat`和`Bool`不用任何公理就满足 UIP。问题出在其他类型上，特别是类型的宇宙。

内核揭示了障碍所在。尝试对环路用基于点的路径归纳来证明 UIP，动机取$\lambda z\,q.\,\mathrm{Id}(q, \mathrm{refl}_x)$。在这个动机中，当$z$是变量时，$q : \mathrm{Id}_A(x, z)$和$\mathrm{refl}_x : \mathrm{Id}_A(x, x)$类型不同，因此该动机类型不正确。命令`idty -laws`执行后，内核回复如下：

```text
UIP by based path induction refused: in Id.rec.{1} α x (λ(z : α). λ(q : Id α x z). Id (Id α x z) q (Id.refl α x)): in Id (Id α x z) q (Id.refl α x): Id α x x ≢ Id α x z
```

一个证明失败，并不等于证明了它不成立。霍夫曼和施特赖歇尔用一个模型证明了它不成立[@hofmann1998]。类型论的模型把每个类型解释为一个数学对象，把每个项解释为其中的元素，使每条规则都成立。在某个模型中不成立的命题，无法用规则证明。他们的**群胚模型**把类型解释为群胚，把项解释为其对象，把$\mathrm{Id}_A(a, b)$解释为从$a$到$b$的箭头的集合。

::: theorem thm:idty-hofmann-streicher (群胚模型，源自霍夫曼和施特赖歇尔) {lean="none: the groupoid model of type theory is not defined in Lean"}
直觉主义马丁-洛夫类型论（含Π型、Σ型、恒等类型和一个宇宙）有一个模型：在该模型中，每个闭类型都是群胚，每个闭项$a : A$是其中的对象。$\mathrm{Id}_A(a, b)$的元素是从$a$到$b$的箭头，$\mathrm{refl}_a$是恒等箭头，J 由群胚结构定义。在这个模型中，宇宙可取为以集合为对象、以双射为箭头的群胚，于是$\mathrm{Id}(\mathrm{Bool}, \mathrm{Bool})$有两个不同的元素。所以 UIP 和公理 K 不能由规则证明[@hofmann1998]。
:::

J 的解释正是在这里体现了群胚的作用。依赖于上下文$\Gamma$的类型是从$\Gamma$的群胚到群胚的函子，因此上下文中的每个箭头都会移动纤维。恒等类型$\mathrm{Id}_A(x, y)$是各对$(x, y)$上的、从$x$到$y$的箭头集合构成的族。这个族对$x$是反变的，群胚中的逆箭头使它成为函子。对于箭头$p : a \to b$，由$1_a$和$p$组成的对是三元组群胚中从$(a, a, 1_a)$到$(a, b, p)$的箭头，而$\mathrm{J}_C(c, a, b, p)$是$c\,a$在这个箭头下的像。@fig:idty-groupoid-model画出了模型的宇宙，其中有类型`Bool`及其两个环路。

::: figure fig:idty-groupoid-model {fig=f7-idty-groupoid-model width=1.0}
群胚模型中的宇宙，靠近对象$\mathrm{Bool}$处。该群胚以集合为对象、以双射为箭头。在$\mathrm{Bool}$处有两个环路：恒等双射和两个元素的交换，所以$\mathrm{Id}(\mathrm{Bool}, \mathrm{Bool})$有两个元素。交换与其自身复合等于恒等双射，正如群的运算表所示。
:::

该模型也否定了马丁-洛夫的扩张规则，这条规则把$\mathrm{Id}_A(a, b)$的每个证明变成一个判断$a \equiv b$。这条规则蕴含 UIP，并使类型检查不可判定。直觉主义类型论对 UIP 保持开放，两种可能的回答对应两种理论。一种加入 UIP 或 K，正如 Agda 在模式匹配中默认的做法，除非给出选项`--without-K`。另一种认真对待路径，让路径携带信息，正如本章最后几节所做的那样。

Lean 依照证明无关性规则走第一条路。

::: proposition prop:idty-lean-uip (Lean 中的 UIP)
在 Lean 中，任意两个证明`p q : a = b`都相等，由`proof_irrel p q`可得，甚至由`rfl`可得。公理 K 由定义成立：对`C : a = a → Sort v`、`c : C rfl`和`p : a = a`，项`c`本身的类型就是`C p`。
:::

::: proof
`Eq`属于`Prop`，而`proof_irrel : ∀ {a : Prop} (h₁ h₂ : a), h₁ = h₂`是 Lean 的一个定理，它由定义的证明无关性规则推出：同一命题的两个项是定义相等的。因此`p ≡ q`，而`rfl : p = p`的类型是`p = q`。对于 K，`p ≡ rfl`，因此`C p ≡ C rfl`，而由转换可知`c : C rfl`的类型是`C p`。∎
:::

::: lean prop:idty-lean-uip
:::

Lean 4.36.0 接受这两个项。它还接受：对每个`c : P a`和`h : a = a`，有`@Eq.rec α a (fun x _ => P x) c a h = c`等于`rfl`；这是内核的一条归约，把每个这样的`h`视为`Eq.refl a`。第11.7节的@fig:idty-lean展示了这使`Eq`处于什么位置。

::: check chk:idty-uip
1. 写出在证明“K 蕴含 UIP”时所用的基于点的路径归纳的动机。
2. 在群胚模型中，若宇宙由集合和双射构成，$\mathrm{Id}(\mathrm{Fin}\,3, \mathrm{Fin}\,3)$有多少个元素？
:::
