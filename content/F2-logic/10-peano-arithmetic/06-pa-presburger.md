---
title: Presburger算术
---

去掉乘法后，情况就不同了。自然数加法理论有一组简单的公理，能判定每个句子。第9章陈述了该理论的量词消去，并描述了它的可定义集合（@prop:dfn-presburger-periodic）。本节给出这些公理，并推出其结论。

::: definition def:pa-presburger (Presburger算术)
设$\mathcal{L}_+ = \{0, S, +, <\}$。**Presburger算术**$\mathsf{Pr}$是由@def:pa-robinson的公理Q1至Q5和Q8，以及对$\mathcal{L}_+$中所有公式$\varphi$的归纳公理$\mathrm{I}_\varphi$构成的$\mathcal{L}_+$句集合。
:::

结构$\mathfrak{N}_+ = (\mathbb{N}, 0, S, +, <)$是$\mathsf{Pr}$的模型。@prop:pa-add-commutative第1至3部分和@prop:pa-order第1至4部分的证明只用到这些公理。因此，$\mathsf{Pr}$证明了这些定律，并由它们推出除以每个标准数$\bar{m}$的运算：只需把@prop:pa-division的证明中的$y \cdot q$换成$m$个$q$的和。

::: theorem thm:pa-presburger-complete (Presburger定理的陈述)
$\mathsf{Pr}$是完备的，所以$\operatorname{Cn}(\mathsf{Pr}) = \operatorname{Th}(\mathfrak{N}_+)$。存在一个程序，对$\mathcal{L}_+$的每个句子$\sigma$，都能判定是否$\mathfrak{N}_+ \models \sigma$。
:::

该定理由M. Presburger 提出，他用量词消去法证明了它@presburger1929。所用的方法是@sec:dfn-quantifier-elimination中的方法。为$m \geq 2$添加同余关系$x \equiv_m y$，每个同余关系在$\mathsf{Pr}$中由$\exists z \, (x = y + m z \vee y = x + m z)$定义，其中$m z$是$m$个$z$的和。于是每个公式在$\mathsf{Pr}$中都等价于一个无量词公式。无量词的句子只比较数字，$\mathsf{Pr}$像在@prop:pa-numerals中那样判定它是否为真。消去过程是一个程序，因此给出了判定方法。完备性也给出了一种方法：$\mathsf{Pr}$的公理可以列出，所以@rem:dfn-complete-decidable适用。

例如，句子$\forall x \, \exists y \, (x = y + y \vee x = S(y + y))$在$\mathfrak{N}_+$中为真。所以$\mathsf{Pr}$能证明它，$\mathsf{Pr}$的每个模型都满足它。在$\mathsf{Pr}$的每个非标准模型中，每个元素不是偶数就是奇数。

@thm:pa-order-type的证明只用到加法法则、序以及除以$\bar{2}$。$\mathsf{Pr}$也能证明它，因此$\mathsf{Pr}$的一个可数非标准模型也具有序型$\mathbb{N} + \mathbb{Q} \times \mathbb{Z}$。

## 乘法不可定义

在$\mathfrak{N}_+$中，$\mathbb{N}$的可定义子集是那些从某一点开始呈周期性的集合（@prop:dfn-presburger-periodic）。@fig:pa-presburger-sets展示了一些这样的集合。这是一个很强的限制，它排除了乘法。

::: figure fig:pa-presburger-sets {fig=f2-pa-presburger-sets width=0.95}
$\{0, 1, \dots, 29\}$的子集，每行一个，其中的元素画成实心方块。前三行分别是偶数，除以$5$余$1$或余$2$的数，以及一个有限集与从$20$起的所有数。每个子集从某一点起都是周期的，因此可在$\mathfrak{N}_+$中定义。实心方块则不然：它们之间的间隔越来越大。
:::

::: proposition prop:pa-mul-not-definable (乘法不能由加法定义)
$\mathcal{L}_+$中没有公式$\varphi(x, y, z)$能在$\mathfrak{N}_+$中定义集合$\{ (x, y, z) \in \mathbb{N}^3 : x \cdot y = z \}$。
:::

::: proof
假设$\varphi$能定义它。那么$\exists x \, \varphi(x, x, z)$就定义了平方数集合$\{0, 1, 4, 9, \dots\}$。设它从$N$起是周期的，周期为$p$。取$n \geq \max(N, p)$。那么$n^2 \geq N$，而$n^2$是平方数，所以$n^2 + p$也是平方数。但$n^2 < n^2 + p < n^2 + 2n + 1 = (n + 1)^2$，所以它不是。这与@prop:dfn-presburger-periodic矛盾。
:::

::: lean prop:pa-mul-not-definable
:::

所以$\mathfrak{N}_+$是比$\mathfrak{N}$更弱的结构。加上乘法后，可定义的集合包括素数、$2$的幂，以及如第11章所示，程序能列出的每个集合。代价是完备性。$\operatorname{Th}(\mathfrak{N})$不可判定，而且没有任何可列出的公理集能判定$\mathcal{L}_A$中的每个句子。第11章陈述了这些定理。

::: check chk:pa-presburger
1. 集合$\{ x : x \equiv_3 1 \}$在$\mathfrak{N}_+$中可定义吗？请给出$\mathcal{L}_+$中的一个公式。
2. 素数集合在$\mathfrak{N}_+$中可定义吗？请使用@prop:dfn-presburger-periodic。
3. 为什么@prop:pa-mul-not-definable的证明需要$n \geq p$？
:::
