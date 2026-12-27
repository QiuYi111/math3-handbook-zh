---
title: 弦图及其正确性
---

把态射$f \colon A \to A'$画成一个方框，方框上方有一条弦$A$，下方有一条弦$A'$。在$f$的右边放第二个方框$g \colon B \to B'$。@fig:strd-interchange画出了这对框的三幅图。

::: figure fig:strd-interchange {fig=f14-strd-interchange width=0.95}
两个方框并排，从上往下读。左边：$f$较高，所以$f$在前。中间：$g$在前。右边：两个方框一样高，看不出顺序。三幅图都表示$f \otimes g$。
:::

左图是公式$(1_{A'} \otimes g) \circ (f \otimes 1_B)$，中图是$(f \otimes 1_{B'}) \circ (1_A \otimes g)$。由交换律，两者都等于$f \otimes g$。长算式中的许多步骤只改变括号、单位元和各部分的顺序。图里看不出这些，所以这些步骤消失了。

图能作为证明吗？本章用一个定理来回答。一幅图记录为层的列表，而列表上的一个移动代表交换律。@sec:strd-value证明：源和目标的括号一旦选定，每幅图就恰有一个值，而且这个移动能找出所有普遍成立的等式。此后，一串图就是证明，本卷其余部分也这样写许多证明。

## 目标

学完本章后，你将能够：

- 把一幅图写成层的列表，并画出公式的图；
- 用词判断两个相邻的层能否交换；
- 证明：按这个移动取商的图，构成以其方框为生成元的自由严格单子范畴；
- 计算图在非严格单子范畴中的值；
- 用一串图证明等式，例如伴随的幺半群律。

## 预备知识

你需要单子范畴（@def:mcc-monoidal）、严格单子函子（@def:mcc-monoidal-functor）和单子对象（@def:mcc-monoid-object），这些来自F6。你需要第一章中的标量（@cor:mnct-scalars）及其两个作用（@prop:mnct-two-actions），以及第二章中的括号词（@def:mlch-word）和一致性定理（@thm:mlch-coherence）。@sec:strd-functors使用伴随（@def:adj-adjunction）和单子（@def:mnd-monad）。
