---
title: 嵌入定理
---

本节陈述弗雷德-米切尔嵌入定理：每个小阿贝尔范畴都通过一个正合函子成为某个模范畴的满子范畴。借助它，@sec:abc-chase中的追图可证明任意阿贝尔范畴中的五引理和蛇引理。随后一个链接部分指向A6，那里会再讨论这些引理，以及张量积与Hom对模的正合性。

## 定理

@sec:abc-chase的证明使用了模的元素。阿贝尔范畴$\mathcal{A}$没有元素，但它可以有一个到模范畴的正合函子，且不丢失任何信息。该定理指出，当$\mathcal{A}$的对象构成集合时，这样的函子存在。

::: theorem thm:abc-freyd-mitchell (弗雷德-米切尔嵌入定理)
设$\mathcal{A}$是一个小阿贝尔范畴。则存在一个环$R$和一个全忠实正合函子$F \colon \mathcal{A} \to \mathsf{Mod}_R$。
:::

::: lean thm:abc-freyd-mitchell
:::

我们不给出证明。**弗雷德-米切尔嵌入定理**所需的工具超出了本章的范围。一种证明将$\mathcal{A}$嵌入到一个阿贝尔范畴$\mathcal{D}$的反范畴$\mathcal{D}^{\mathrm{op}}$中；该范畴具有无限和，以及一个能检测非零态射的内射对象$E$。然后$F$是$\mathcal{D}^{\mathrm{op}}$上的同态函子$\operatorname{Hom}(G, -)$，其中$G$是$E$在$\mathcal{D}$中的若干份的积，而$R$来自$G$的自同态环。下面三个例子说明该定理的内容。

1. *有限阿贝尔群。* 有限阿贝尔群在$\mathsf{Ab} = \mathsf{Mod}_{\mathbb{Z}}$中的包含是满忠实且正合的，因为有限群的核与余核都是有限的。
2. *有限生成模。* 对诺特环$R$，有限生成模的子模也是有限生成的。因此，有限生成模构成$\mathsf{Mod}_R$的一个阿贝尔满子范畴，且包含是正合的。
3. *表示。* 对群$G$，函子$\mathsf{B}G \to \mathsf{Ab}$就是群环$\mathbb{Z}[G]$上的模，且$[\mathsf{B}G, \mathsf{Ab}]$等价于$\mathsf{Mod}_{\mathbb{Z}[G]}$。这种等价是满忠实且正合的。这里的范畴不是小范畴，但结论仍然成立。

## 该定理带来的好处

一个忠实的精确函子$F \colon \mathcal{A} \to \mathcal{B}$在阿贝尔范畴之间会反映零对象。如果$F(X) = 0$，则$F(1_X) = 0 = F(0)$，因此$1_X = 0$，且$X$是零对象。它也反映精确性。设$F(A) \to F(B) \to F(C)$为精确的。则$F(g f) = F(g) F(f) = 0$，所以$g f = 0$由忠实性得出。在$B$处精确性的失败由映射$\operatorname{im} f \to \ker g$的余核$H$来度量。一个精确函子保持核、余核和像，因此序列$F(A) \to F(B) \to F(C)$中的$F(H)$是同一个对象。该对象是$0$，所以$H = 0$，且$A \to B \to C$是精确的。同样地，$F$也反映单射和满射。

现在设 $\mathcal{A}$ 是任意阿贝尔范畴，并取 $\mathcal{A}$ 中的一个图，它只有有限多个对象和态射。@exr:abc-mitchell 表明，这个图位于某个小满子范畴 $\mathcal{A}_0$ 中，该子范畴是阿贝尔的，并且具有 $\mathcal{A}$ 中的核、余核和双积。对 $\mathcal{A}_0$ 应用 @thm:abc-freyd-mitchell。这个图被送到一个模的图，其行仍然正合，交换方块仍然交换。对于五引理，追图表明 $F(a_3)$ 是同构，所以 $a_3$ 是单态射和满态射，因而是同构。对于蛇引理，模的连接映射 $\delta$ 是一个态射 $F(\ker c) \to F(\operatorname{coker} a)$。由于 $F$ 是满的，它是 $\mathcal{A}_0$ 中某个态射 $\delta$ 的 $F(\delta)$，而六项序列在 $\mathcal{A}$ 中正合，因为 $F$ 反映正合性。因此：

1. @thm:abc-five和@thm:abc-snake在任意阿贝尔范畴中都成立。
2. @lem:abc-three-by-three在任意阿贝尔范畴中都成立。
3. 定理对模证明的每个关于有限图的命题，若涉及正合性、交换方块、单态射和满态射，则在每个阿贝尔范畴中也都成立。

该定理不迁移关于无限和或无限积的命题。层范畴是阿贝尔范畴，但层的无限积未必正合，而模的无限积是正合的。格罗滕迪德的公理 AB3 到 AB5（@exr:abc-grothendieck）按此类性质对阿贝尔范畴进行分类。

## 模、张量与同调代数 {#sec:abc-link-a6 link=A6}

本节将本章与 A6 联系起来，其余部分不依赖于此内容。A6 证明了模的五引理（@thm:exsq-five）和短五引理（@prop:exsq-short-five），以及带连接同态的蛇引理（@thm:exsq-snake）。这些正是@thm:abc-five和@thm:abc-snake的模情形。A6 还证明了模的张量积是右正合的（@thm:tnsm-right-exact，见@sec:tnsm-right-exact），以及 Hom 是左正合的（@thm:hadj-left-exact，见@sec:hadj-left-exact）。@prop:abc-adjoint-exact则从模的张量-同态伴随关系同时得出这两点。

一个模 $P$ 是投射的，当 $\operatorname{Hom}(P, -)$ 正合（@def:proj-projective）；一个模 $I$ 是内射的，当 $\operatorname{Hom}(-, I)$ 正合（@def:injf-injective）。这些定义在任意阿贝尔范畴中都有意义。A10（同调代数）通过投射分解与内射分解来构造左正合或右正合函子的导函子。$\operatorname{Hom}$ 与 $\otimes$ 的导函子衡量这些函子离正合有多远。

::: check chk:abc-embedding
1. 为什么忠实的正合函子会把非零对象映为非零对象？
2. 函子 $\mathsf{Ab} \to \mathsf{Ab}$、$A \mapsto A \oplus A$是忠实的且是精确的。它是满射的吗？
3. 在$\mathcal{A}$中蛇引理的证明里，$F$的满性用在哪里？
:::
