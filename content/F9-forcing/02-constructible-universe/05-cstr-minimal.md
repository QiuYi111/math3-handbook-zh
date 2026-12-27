---
title: 最小内模型
---

设$N$是一个满足 ZF 且包含所有序数的传递类。住在$N$里的人可以在该模型中完成第2.3节的构造。她从$\emptyset$开始，反复形成可定义子集，得到$N$的阶段$L_0^N, L_1^N, L_2^N, \dots$。这些阶段与我们的不同吗？由@prop:cstr-def-absolute可知，一个集合的可定义子集对她和对我们而言是相同的。极限步骤是并集。因此，她必然得到相同的阶段。

如果她住在$\mathbf{L}$，那么她发现每个集合都属于某个$L_\alpha$。她说：“每个集合都是可构造的。”

::: definition def:cstr-v-equals-l (可构造性公理)
**可构造性公理**是陈述$\forall x\, \exists \alpha\ (\alpha \text{ is an ordinal} \wedge x \in L_\alpha)$。我们记作$\mathbf{V} = \mathbf{L}$。
:::

字母$\mathbf{V}$和$\mathbf{L}$是类，但$\mathbf{V} = \mathbf{L}$是集合论语言中的一句话。其中$L_\alpha$用递归公式写出来。

::: proposition prop:cstr-l-absolute (阶段是绝对的)
设$M$是一个传递类，其中 ZF 公理（不含幂集公理）成立。那么对每个序数$\alpha \in M$，都有$L_\alpha \in M$和$L_\alpha^M = L_\alpha$。这些公理中某个有限列表$\Lambda_L$足以保证这一点。
:::

::: proof
对每个序数$\alpha$，有
$$ L_\alpha = \bigcup_{\beta < \alpha} \operatorname{Def}(L_\beta) . $$ {#eq:cstr-one-clause}
当$\alpha = 0$时，两边都是空集。当$\alpha = \gamma + 1$时，集合$\operatorname{Def}(L_\beta) = L_{\beta + 1}$对每个$\beta \le \gamma$都是$L_{\gamma + 1}$的子集。当$\alpha$为极限序数时，阶段$L_{\beta + 1}$的并集就是所有低于$\alpha$的阶段的并集。因此，一条规则替代了@def:cstr-l的三种情形。

这是一个关于$\mathbf{Ord}$的递归，其关系为$\in$。$\alpha$的前驱构成集合$\alpha$本身。步骤由不含参数的公式给出：$G(\alpha, s) = \bigcup \{\operatorname{Def}(s(\beta)) : \beta \in \alpha\}$若$s$是定义域为$\alpha$的函数，且$G(\alpha, s) = \emptyset$若不是。若$\alpha, s \in M$，则每个$\operatorname{Def}(s(\beta))$都在$M$中，并在其中表示相同含义，依据@prop:cstr-def-absolute。通过$M$中的替换与并集，也得到$G(\alpha, s) \in M$，且$G$对$M$是绝对的。现在@thm:absm-recursion的第二部分说明$\alpha \mapsto L_\alpha$对$M$是绝对的。由@rem:absm-finite-list以及对@prop:cstr-def-absolute的相同注记，该证明仅使用有限多个公理。
:::

兰兰在$M$中理解下的$\mathbf{L}$是$\mathbf{L}^M = \bigcup_{\alpha \in M} L_\alpha$。因此它只依赖于$M$的序数。如果$M$包含所有序数，那么$\mathbf{L}^M = \mathbf{L}$。如果$M$是满足$M \cap \mathbf{Ord} = \delta$的集合，那么$\delta$是极限序数，且$\mathbf{L}^M = L_\delta$。

::: theorem thm:cstr-minimal (L 是最小的内模型)
1. 句子$\mathbf{V} = \mathbf{L}$在$\mathbf{L}$中为真。
2. 如果$N$是内模型，则$\mathbf{L} \subseteq N$和$\mathbf{L}^N = \mathbf{L}$。
:::

第一部分是ZF公理体系中的一个定理。在第二部分中，$N$由一个公式给出，因此这是一个公理模式。

::: proof
*第1部分。* 由@thm:cstr-zf可知，ZF 的公理在$\mathbf{L}$中成立，且$\mathbf{L}$是传递的。设$x \in \mathbf{L}$。存在序数$\alpha$满足$x \in L_\alpha$，且$\alpha \in \mathbf{L}$。由@prop:cstr-l-absolute对$M = \mathbf{L}$得$L_\alpha^{\mathbf{L}} = L_\alpha$。因此“$x \in L_\alpha$”在$\mathbf{L}$中为真。由于$x$是$\mathbf{L}$的任意元素，句子$\forall x\, \exists \alpha\ x \in L_\alpha$在$\mathbf{L}$中为真。

*第2部分。* 设$x \in \mathbf{L}$，且$x \in L_\alpha$。那么$\alpha \in N$，因为$N$包含所有序数。由@prop:cstr-l-absolute对$M = N$得$L_\alpha \in N$。由于$N$是传递的，故$x \in N$。所以$\mathbf{L} \subseteq N$。而$\mathbf{L}^N$是集合$L_\alpha^N = L_\alpha$与$\alpha \in N$的并集。这些都是阶段。
:::

@fig:cstr-minimal展示了三个内模型的第2部分。

::: figure fig:cstr-minimal {fig=f9-cstr-minimal width=0.95}
三个内模型，每个都包含$\mathbf{L}$。它们有相同的序数，但宽度不同。在其中任一个模型中建立可构造集合的人，都会得到相同的类$\mathbf{L}$。
:::

在满足$\mathbf{V} = \mathbf{L}$的宇宙中，没有比$\mathbf{V}$本身更小的内模型。因此借助内模型，我们无法证明$\mathbf{V} = \mathbf{L}$的否定是一致的。科恩1963年的方法相反，是把模型变大。

::: corollary cor:cstr-v-equals-l (V = L 相对于 ZF 是一致的)
1. 如果理论 ZF 加上公理 $\mathbf{V} = \mathbf{L}$是不一致的，那么 ZF 也是不一致的。
2. ZF 加上公理$\mathbf{V} = \mathbf{L}$可证明选择公理。
:::

::: proof
第一部分中，我们使用 @thm:absm-relative-consistency 和 $T = \mathrm{ZF}$，结合 ZF 的理论 $S$ 以及 $\mathbf{V} = \mathbf{L}$，和类 $\mathbf{L}$。该类由一个不含参数的公式给出，ZF 证明该类非空。ZF 通过 @thm:cstr-zf 证明了每个 ZF 公理 $\varphi$ 的 $\varphi^{\mathbf{L}}$，通过 @thm:cstr-minimal 证明了 $(\mathbf{V} = \mathbf{L})^{\mathbf{L}}$。

第二部分中，设$x$为一个集合。由$\mathbf{V} = \mathbf{L}$可知，存在一个无限的$\alpha$，包含$x \in L_\alpha$，然后得到$x \subseteq L_\alpha$。由@prop:cstr-levels的第4部分可知，存在一个从$L_\alpha$到序数$|\alpha|$的双射。这给出了$x$的一个良序。因此，每个集合都有一个良序，这蕴含了选择公理（@thm:cho-equivalence）。
:::

所以，若 ZF 一致，则 ZFC 也一致。选择公理并没有带来此前不存在的矛盾。第2部分中，每个集合都得到自己的良序。第3.2节做得更好：它为整个类定义了一个良序$\mathbf{L}$。

## L 的基数

::: example ex:cstr-cardinals (一个L的基数，它可能不是基数)
设$\omega_1^{\mathbf{L}}$是$\mathbf{L}$称为不可数的最小序数。因此在$\mathbf{L}$中不存在从$\omega$到它的满射。

$\mathbf{V}$的每个基数$\kappa$也是$\mathbf{L}$的基数：若$\mathbf{L}$存在从$\kappa$到更小序数的双射，那么$\mathbf{V}$也会有同样的双射。因此$\omega_1$是$\mathbf{L}$的不可数基数，且$\omega_1^{\mathbf{L}} \le \omega_1$。反方向可能不成立。$\omega$到$\omega_1^{\mathbf{L}}$的函数是一个集合，$\mathbf{V}$中可能有这样的函数，而$\mathbf{L}$中没有。此时$\omega_1^{\mathbf{L}}$是可数序数。

在ZFC中，我们无法判断哪种情形成立。如果$\mathbf{V} = \mathbf{L}$，则$\omega_1^{\mathbf{L}} = \omega_1$。第4章和第5章在模型中添加了一个从$\omega$到给定序数的满射函数，而在这样的扩张中，$\omega_1^{\mathbf{L}}$可以是可数的。
:::

同一例子也说明了哪些性质不是绝对的。函数$\alpha \mapsto L_\alpha$在$\mathbf{L}$和$\mathbf{V}$中相同，但函数$\alpha \mapsto \omega_\alpha$未必相同。

::: pitfall
$\mathbf{L}$并不小。每个阶段只得到少量新集合，但$\mathbf{L}$是真类，且包含所有序数。若$\mathbf{V} = \mathbf{L}$成立，则它包含所有集合。ZFC 中没有任何东西告诉我们某个集合在$\mathbf{L}$中缺失。
:::

::: check chk:cstr-minimal
1. 设$N_1$和$N_2$为内模型。证明$\mathbf{L} \subseteq N_1 \cap N_2$。
2. 设$M$是ZF的一个可数传递模型，且满足$M \cap \mathbf{Ord} = \delta$。$\mathbf{L}^M$是什么？它是一个ZF模型吗？
3. 为什么@thm:cstr-minimal第2部分的证明需要$N$包含所有序数？
4. 为什么“$\mathbf{V} = \mathbf{L}$在$\mathbf{L}$中为真”不是由定义决定的？
:::
