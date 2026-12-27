---
title: 理论与一致性
---

在数学中，我们从公理出发进行推导。@sec:fnd-practice中的群公理、第5章中的序公理和第10章中的算术公理都是句子。从这些公理出发的证明是开放假设均为公理的推导。

::: definition def:fnd-consistent-theory (理论，一致理论)
设$\mathcal{L}$为一阶语言。$\mathcal{L}$中的一个*理论*是$\mathcal{L}$的一个句子集合$T$，其元素是$T$的*公理*。当$T \vdash \sigma$时，句子$\sigma$是$T$的*定理*。**一致的理论**是满足$T \nvdash \bot$的理论$T$。
:::

::: lean def:fnd-consistent-theory
:::

理论可以是无限的，但一个推导只用到有限多个公理，所以$T \vdash \varphi$成立当且仅当存在有限的$T_0 \subseteq T$使$T_0 \vdash \varphi$成立，如在@prop:pnd-finite-assumptions中一样。@prop:psc-consistent-iff中的事实对理论同样成立，证明方法相同，因为这些证明只用到第3章的规则。所以$T$不一致当且仅当它推出每一个公式；$T \nvdash \sigma$成立当且仅当$T \cup \{\neg \sigma\}$一致；而$T$一致当且仅当$T$的每个有限子集都一致。

因为公理是句子，所以没有任何公理会妨碍${\forall}\mathrm{I}$这一规则。于是带有自由变量的定理（如$x \cdot e = x$）就按通常的方式理解：它是关于所有$x$的陈述。

::: proposition prop:fnd-closure (定理中的自由变量)
设$T$为一个理论，$\varphi$为一个公式，$x$为一个变量。则$T \vdash \varphi$当且仅当$T \vdash \forall x \, \varphi$。
:::

::: proof
若$T \vdash \varphi$经由推导$D$，则$D$的开放假设为公理，且$x$不在其中自由出现，因此${\forall}\mathrm{I}$推出$\forall x \, \varphi$。反之，${\forall}\mathrm{E}$带项$x$可由$\forall x \, \varphi$推出$\varphi$。
:::

::: lean prop:fnd-closure
:::

## 模型能提供一致性

要证明一个理论是不一致的，我们给出$\bot$的一个推导。要证明它是一致的，必须排除所有推导，而正确性将此问题归结为一个结构。

::: corollary cor:fnd-consistent-if-model (具有模型的理论是一致的。)
如果一个理论$T$有模型，那么$T$是一致的。
:::

::: proof
设 $\mathfrak{A} \models T$。若 $T \vdash \bot$，则 $T \models \bot$由 @thm:fnd-soundness得，故 $\mathfrak{A} \models \bot$，这为假。
:::

::: lean cor:fnd-consistent-if-model
:::

@sec:fnd-practice中的公理G1、G2和G3构成一个相容的理论：整数连同加法以及对应$e$的常量$0$是它的一个模型。用同样的方法可以说明，一个句子可以独立于一个理论。句子$\forall x \, \forall y \, (x \cdot y = y \cdot x)$不是G1、G2和G3的定理。$\{1, 2, 3\}$的六个置换，连同作为$\cdot$的复合和作为$e$的恒等映射，构成这些公理的一个模型，其中有两个置换不可交换。它的否定也不是定理，因为整数是它的一个反例模型。若某个理论对某个句子$\sigma$既不推出$\sigma$也不推出$\neg \sigma$，就称这个理论是*不完全的*；群的理论在这个意义下是不完全的。

第7章的哥德尔完备性定理给出了@cor:fnd-consistent-if-model的逆命题：每个一致的理论都有模型。第11章展示了这种方法的极限。对于算术公理，任何一致性证明都必须用到公理本身之外的东西。

## 演绎定理

在数学中，我们从公理出发，通过添加$\sigma$作为新假设，来证明“若$\sigma$，则$\varphi$”。规则${\to}\mathrm{I}$使它成为一个定理。

::: theorem thm:fnd-deduction (演绎定理)
设$T$为一个理论，$\sigma$为一个句子，$\varphi$为一个公式。则$T \cup \{\sigma\} \vdash \varphi$当且仅当$T \vdash \sigma \to \varphi$。
:::

::: proof
这是用于一阶推导的@prop:pnd-move-assumption，@sec:fnd-equality中它已被继承下来。从$T \cup \{\sigma\}$的开放假设下$\varphi$的一个推导出发，一个消去叶子$\sigma$的${\to}\mathrm{I}$步骤给出$\sigma \to \varphi$，而${\to}\mathrm{I}$没有条件。反之，由假设$\sigma$出发，${\to}\mathrm{E}$从$\sigma \to \varphi$推出$\varphi$。
:::

::: lean thm:fnd-deduction
:::

在这个演算中，该证明对每个公式$\sigma$都成立，而不只是对句子。含有自由变量的假设$x$仍然是对$x$某个取值的陈述，因为特征变量条件阻止${\forall}\mathrm{I}$作用于其下的$x$。有些教材把含自由变量的公理读作它的全称闭包，如@def:fol-model后的说明所述，并允许推导在所有情况下由$\varphi$推出$\forall x \, \varphi$。使用@exr:fnd-hilbert中规则的希尔伯特系统就属于这一类。于是$P(x)$“推出”$\forall x \, P(x)$，但$P(x) \to \forall x \, P(x)$并不成立，演绎定理对假设$P(x)$失效（@exr:fnd-deduction-free）。当公理是句子时，两种读法一致，这就是理论被定义为句子集合的原因。

::: check chk:fnd-theories
1. 通过推导$\bot$，证明理论$\{\forall x \, P(x), \exists x \, \neg P(x)\}$不一致。
2. 该理论$\{\exists x \, \exists y \, \neg (x = y)\}$是否一致？它能否推出$\forall x \, \forall y \, (x = y)$？
3. 对每个句子$\sigma$，用@thm:fnd-deduction和反证法（RAA）证明：$T \vdash \sigma$成立当且仅当$T \cup \{\neg \sigma\}$不一致。
:::
