---
title: 哥德尔证明了什么
---

连续统假设是否成立？上一节并未作出断言。它指出，在某个世界中连续统假设成立，而这个世界可能比我们的世界更小。但这个问题的一个部分现已永远确定。除非ZF本身存在矛盾，否则任何人都无法从ZFC公理中推导出连续统假设的反例。

## 证明的翻译

::: theorem thm:gchl-consistency (哥德尔：选择公理（AC）和广义连续统假设（GCH）的相对一致性)
若ZF一致，则加上GCH的ZFC也一致。如果加入公理$\mathbf{V} = \mathbf{L}$，该理论仍保持一致。
:::

::: proof
设$S$是ZF加上公理$\mathbf{V} = \mathbf{L}$的理论。由@thm:gchl-choice和@thm:gchl-gch可知，$S$能证明选择公理和GCH。因此，ZFC中加上GCH与$\mathbf{V} = \mathbf{L}$的每一个定理，都是$S$的定理。由@cor:cstr-v-equals-l可知，若$S$中出现矛盾，则ZF中也会出现矛盾。所以，如果ZF是一致的，那么$S$也是一致的，ZFC加上GCH以及$S$的所有部分也都是一致的。
:::

这个假设是ZF的一致性，而不是ZFC的一致性。特别是，*选择公理并未给ZF带来矛盾*。如果你信任ZF，那么你也可以信任ZFC和GCH。

这个定理是关于有限文本的陈述。假设有人向我们展示了一个从ZFC和GCH公理出发证明$0 = 1$的证明。那么我们可以执行以下步骤：

1. 用$\mathbf{V} = \mathbf{L}$中的证明替代每一个选择公理和广义连续统假设的使用，从而得到$S$中$0 = 1$的证明；
2. 用$\varphi^{\mathbf{L}}$替代这个证明中的每一行$\varphi$，从而保持每条逻辑规则正确（@thm:absm-relative-consistency）；
3. 在每个相对化公理之前，加上它在ZF中的证明（@thm:cstr-zf和@thm:cstr-minimal）。

最后一行是$(0 = 1)^{\mathbf{L}}$，即$0 = 1$。因此我们在ZF中完成了$0 = 1$的证明。没有一步需要询问是否存在模型，或$\mathbf{V} = \mathbf{L}$是否成立。

::: corollary cor:gchl-no-refutation (无法被反驳的内容)
如果ZF是一致的，那么ZF不能证明选择公理是错误的，且ZFC也不能证明$2^{\aleph_0} \ne \aleph_1$。
:::

::: proof
如果ZF证明了选择公理的否定，那么ZFC是不一致的，再由该定理可知ZF也不一致。第二个命题也用同样的方法证明。
:::

这是连续统假设（CH）独立性中的一半。另一半是说，ZFC不能证明CH。一个内模型无法像这里的$\mathbf{L}$那样做到这一点。假定ZFC证明某个公式所定义的内模型中CH是假的。那么ZFC加上$\mathbf{V} = \mathbf{L}$也能证明这一点。但在$\mathbf{V} = \mathbf{L}$下，唯一的内模型就是$\mathbf{L}$本身（@thm:cstr-minimal），而且其中CH成立。这需要一种新思路，也就是第4章到第6章的主题。

::: remark rem:gchl-true
我们是否应将$\mathbf{V} = \mathbf{L}$视为一个新公理？它解答了许多问题，并清晰地描绘了所有集合的图景。许多集合论学者认为不应如此。该公理指出，除了定义所给出的集合之外，不存在其他集合，这限制了任意子集的概念。下一小节及第十章将探讨大基数，其中我们将看到另一个理由。数学并不能通过证明来决定这个问题。
:::

## L 中的大基数

一个不可达基数是不可数的、正则的，并且是一个强极限基数（@def:cum-inaccessible）。如果一个基数是不可数的、正则的且是一个极限基数，则称为弱不可达基数。这样的基数在$\mathbf{L}$中是否仍然存在？

::: proposition prop:gchl-inaccessible (不可达基数下降到L)
设$\kappa$是弱不可达基数。那么“$\kappa$是不可达的”在$\mathbf{L}$中成立，而且$L_\kappa$是ZFC加上$\mathbf{V} = \mathbf{L}$的模型。
:::

::: proof
*正则性。* 设$\mu < \kappa$，并设$f \in \mathbf{L}$是从$\mu$到$\kappa$的函数。那么$f$在$\mathbf{V}$中也是函数，而$\kappa$在那里是正则的。所以$f$的取值在$\kappa$中有界。这是绝对的，所以$\kappa$在$\mathbf{L}$中是正则的。同样，$\kappa$在$\mathbf{L}$中是基数。它在$\mathbf{L}$中是不可数的，因为如果$\mathbf{L}$中有从$\omega$到$\kappa$的满射，那么在$\mathbf{V}$中也会有这样的满射。

*极限*。设$\mu < \kappa$为一个无穷基数，属于$\mathbf{L}$。由于$\kappa$是$\mathbf{V}$中的极限基数，存在一个基数$\nu$属于$\mathbf{V}$，且满足$\mu < \nu < \kappa$。由@ex:cstr-cardinals知，$\nu$是$\mathbf{L}$中的一个基数。因此，$\mu$在$\mathbf{L}$意义下的后继至多为$\nu$，且小于$\kappa$。

*强极限。* 在$\mathbf{L}$中，有 GCH（@thm:gchl-gch）。所以$\mathbf{L}$说明了$2^\mu = \mu^+$，而我们已经看到这低于$\kappa$。因此，“$\kappa$是强极限”在$\mathbf{L}$中成立。

*模型$L_\kappa$。* 由@prop:cstr-l-kappa可知，$L_\kappa$满足ZF除幂集公理以外的所有公理，并且满足$\mathbf{V} = \mathbf{L}$。我们在$\mathbf{L}$中工作，并设$x \in L_\kappa$。那么$x \subseteq L_\alpha$，其中$\alpha < \kappa$是$\mathbf{L}$中的某个无穷基数。正如@ex:gchl-powers中那样，$L_\alpha$的每个子集都在$L_\gamma$中，其中$\gamma = (\alpha^+)^{\mathbf{L}} < \kappa$。所以$\{y \in L_\gamma : y \subseteq x\}$是$x$在$L_\kappa$中的幂集，并且它是$L_{\gamma + 1} \subseteq L_\kappa$的元素。由@thm:gchl-choice可知，选择公理在$L_\kappa$中成立。
:::

所以$\mathbf{V} = \mathbf{L}$并不会去掉小的大基数。如果ZFC加上不可达基数是一致的，那么ZFC加上不可达基数和$\mathbf{V} = \mathbf{L}$也是一致的。第10章表明，这最晚到可测基数为止。如果其中有一个存在，那么$\mathbf{V} \ne \mathbf{L}$。

我们能否证明不可达基数存在？如果不能，我们能否证明它们无害？这是两个问题。设 I 表示“存在一个不可达基数”这一命题，设 $\operatorname{Con}(T)$ 表示说理论 $T$ 一致的算术命题。

::: proposition prop:gchl-inaccessible-strength (存在性与一致性)
1. 若ZFC一致，则ZFC不能证明I。
2. 如果ZFC加上I是一致的，那么ZFC不能证明语句$\operatorname{Con}(\mathrm{ZFC}) \to \operatorname{Con}(\mathrm{ZFC} + \mathrm{I})$。
:::

::: proof
ZFC加上I能证明$\operatorname{Con}(\mathrm{ZFC})$。事实上，设$\kappa$不可达。那么$V_\kappa$是一个集合，并且是ZFC的模型（@thm:cum-inaccessible-model），而有模型的理论是一致的。ZFC可以完成这个论证，@sec:cum-inaccessible对此作了解释。ZFC用带有加法和乘法的集合$\omega$来解释算术。所以第二不完全性定理对ZFC和ZFC加上I都成立。

*第1部分。* 如果ZFC证明I，那么ZFC证明$\operatorname{Con}(\mathrm{ZFC})$。由哥德尔的第二不完全性定理（@thm:inc-second），ZFC就不一致了。

*第2部分。* 假设ZFC证明了该蕴含。ZFC加上I能证明它的假设，所以ZFC加上I能证明$\operatorname{Con}(\mathrm{ZFC} + \mathrm{I})$。这是一个能证明自身一致性的理论。由第二不完全性定理，它是不一致的。
:::

把第2部分与@thm:gchl-consistency比较。对于AC、GCH和$\mathbf{V} = \mathbf{L}$，我们能证明它们不会引出新矛盾。而对于I，这样的证明不可能存在，即使允许使用全部ZFC也不行，除非ZFC加上I不一致。所以ZFC加上I这个理论在严格意义上更强。人们说它具有更高的*一致性强度*。在第7.7节，我们会遇到一个关于树的陈述，它的强度至少有这么高；第10章中有关于超滤子的陈述；第11.8节中有一个关于实数集的陈述。

::: check chk:gchl-consistency
1. 有人发现ZFC加上GCH中有矛盾。这对ZF意味着什么？
2. 为什么@thm:gchl-consistency的证明不需要一个作为集合的ZF模型？
3. 设$\kappa$在$\mathbf{L}$中不可达。$\kappa$必为$\mathbf{V}$中的基数吗？
4. 证明@prop:gchl-inaccessible中哪一部分对$\omega_1$这样的后继基数不成立？
:::
