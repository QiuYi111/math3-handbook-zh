---
title: 斯科特定理
---

哥德尔的类$\mathbf{L}$满足 ZFC 和 GCH，并且是最小的内模型。在第 3.5 节中，我们问过是否应当把$\mathbf{V} = \mathbf{L}$作为公理。1961 年，丹纳·斯科特提出了反对它的有力论证 [@scott1961]。前期工作已经完成，所以证明很短。

::: theorem thm:msbl-scott (斯科特)
如果存在可测基数，那么 $\mathbf{V} \ne \mathbf{L}$。
:::

::: proof
假设存在可测基数，且$\mathbf{V} = \mathbf{L}$。设$\kappa$为*最小*的可测基数。取$\kappa$上的一个非主$\kappa$-完备超滤子，并设$j : \mathbf{V} \to M$是@thm:msbl-embedding的嵌入。

类 $M$ 是一个内模型。由 @thm:cstr-minimal 我们得到 $\mathbf{L} \subseteq M$，因此有 $\mathbf{V} = \mathbf{L} \subseteq M \subseteq \mathbf{V}$ 和 $M = \mathbf{V}$。

句子“$\kappa$是可测基数”在$\mathbf{V}$中成立。由初等嵌入可知，“$j(\kappa)$是可测基数”在$M$中也成立。但$M = \mathbf{V}$。因此$j(\kappa)$是可测基数，且$j(\kappa) = \kappa$。这与$j(\kappa) > \kappa$相矛盾。
:::

@fig:msbl-scott说明看待$M$的两种方式，以及它们为何不能协调一致。另一种结尾也是可能的：$M = \mathbf{V}$在@prop:msbl-closure中与$U \notin M$矛盾。这个版本不需要最小基数，但需要对该命题作更长的证明。

::: figure fig:msbl-scott {fig=f9-msbl-scott width=0.8}
矛盾。在$\mathbf{V} = \mathbf{L}$之下，除了$\mathbf{V}$之外不存在其他内模型，所以$M = \mathbf{V}$。则$\kappa$和$j(\kappa)$都是最小的可测基数，且$\kappa < j(\kappa)$。
:::

该证明使用了有限多个初等性实例：$M$满足证明$\mathbf{L} \subseteq M$所需的有限多个ZF公理，以及关于可测基数的一个陈述。

## 该定理关于 L 说了什么

这个定理是关于$\mathbf{V}$的，但它对$\mathbf{L}$有一个无需任何假设的推论。

::: corollary cor:msbl-l (L 中没有可测基数)
ZF 证明“不存在可测基数”在$\mathbf{L}$中为真。因此，如果 ZFC 一致，那么加上公理“不存在可测基数”的 ZFC 也一致。
:::

::: proof
ZFC 的公理和句子$\mathbf{V} = \mathbf{L}$在$\mathbf{L}$中为真。所以 ZFC 从$\mathbf{V} = \mathbf{L}$证明的一切在$\mathbf{L}$中为真，而@thm:msbl-scott就是这样一个结果。第二个结论由@thm:absm-relative-consistency得出。
:::

现在假设 $\kappa$ 在 $\mathbf{V}$ 中可测，且具有一个正规超滤子 $U$。那么 $\kappa$ 是 $\mathbf{L}$ 的一个序数，并且由@prop:gchl-inaccessible可知它在 $\mathbf{L}$ 中不可达。不可达性会向下传递到 $\mathbf{L}$，可测性却不会。少了什么？对 $\kappa$ 的子集而言，集合 $U \cap \mathbf{L}$ 在 $\mathbf{L}$ 中具有非主超滤子的性质。但它不是 $\mathbf{L}$ 的元素。如果我们想要一个含可测基数的内模型，就必须把 $U$ 放进去：$\kappa$ 在 $\mathbf{L}[U]$ 中可测（@exr:msbl-l-of-u）。

::: example ex:msbl-l-of-real (小集合帮不上忙。)
设$\kappa$可测，且设$a$是实数集，或$V_\kappa$中的任意其他集合。则$\mathbf{V} \ne \mathbf{L}[a]$。为此，设$j : \mathbf{V} \to M$是$\kappa$上超滤子的嵌入。由@lem:msbl-critical的第3部分可知$a = j(a) \in M$。由@thm:cstr-l-of-a知，每个包含$a$的内模型也包含$\mathbf{L}[a]$。因此，若$\mathbf{V} = \mathbf{L}[a]$，则$M = \mathbf{V}$，与@prop:msbl-closure的第3部分矛盾。
:::

因此，可测基数离 $\mathbf{L}$ 很远。我们无法通过添加一个实数或一个属于 $V_\kappa$ 的集合，从 $\mathbf{V}$ 到达 $\mathbf{L}$。下一节会说明，这段距离在实数集合这一层就已经显现出来。

斯科特定理并不是说 $\mathbf{V} = \mathbf{L}$ 是假的。它说的是：两个命题互相排斥，我们只能接受其中一个。如果你接受可测基数，就必须否定 $\mathbf{V} = \mathbf{L}$。如果你接受 $\mathbf{V} = \mathbf{L}$，那么乌拉姆的问题的答案就是“否”。

::: check chk:msbl-scott
1. 证明采用最小可测基数。假设你取任意一个可测基数$\kappa$。在何处证明会失败？
2. 设 $N$ 是一个内模型。有没有可能在 $\mathbf{V}$ 中有可测基数，而在 $N$ 中没有？反过来又是否可能？
3. 假设 $\mathbf{V} = \mathbf{L}$。哪些超幂 $\operatorname{Ult}(\mathbf{V}, U)$ 是良基的？
:::
