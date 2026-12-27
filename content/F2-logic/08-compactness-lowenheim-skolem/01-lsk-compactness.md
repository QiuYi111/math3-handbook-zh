---
title: 紧致性
---

第四章证明了命题公式的紧致性定理（@thm:psc-compactness）。本节证明一阶句子的紧致性定理。证明方法相同：推导是有限的，完备性定理将模型转化为推导。在本章中，$\mathcal{L}$是任意规模的语言，除非有说明指出它是可数的。

## 定理

$\mathcal{L}$语言中的句子集合$T$称为可满足的，当它有一个模型。当$T$的每一个有限子集都有一个模型时，称为有限可满足的，如@def:psc-finitely-satisfiable所述。可满足的集合也是有限可满足的，因为$T$的一个模型也是$T$每个子集的模型。

::: theorem thm:lsk-compactness (紧致性定理)
设$T$是$\mathcal{L}$语言中的一个句子集合。则$T$有模型当且仅当$T$的每一个有限子集都有模型。
:::

::: proof
一个方向已在上面证明。对于另一个方向，设$T$的每个有限子集都有模型，并假设$T$没有模型。由模型存在定理（@thm:henk-model-existence，以及当$\mathcal{L}$不可数时的@prop:henk-any-language），$T$是不相容的。所以存在$\bot$的一个推导，其未闭假设都在$T$中。推导是有限树，所以它只有有限个未闭假设。设$T_0$是它们的集合。那么$T_0$是$T$的有限子集，且$T_0 \vdash \bot$。但是$T_0$有模型，所以由@cor:fnd-consistent-if-model它是相容的。这是矛盾。
:::

::: lean thm:lsk-compactness
:::

我们称@thm:lsk-compactness为**一阶逻辑的紧致性定理**。它没有提到推导，但它的证明用到了推导。@sec:lsk-ultraproducts给出了一个直接构造模型的证明。该定理还有第二种形式，是关于逻辑后承的。

::: corollary cor:lsk-compactness-consequence (后承形式的紧致性定理)
设$T$为一组句子，$\sigma$为一个句子。若$T \models \sigma$，则$T_0 \models \sigma$对$T$的某个有限子集$T_0$成立。
:::

::: proof
若$T \models \sigma$，则$T \cup \{\neg \sigma\}$无模型。由@thm:lsk-compactness可知，$T \cup \{\neg \sigma\}$的某个有限子集无模型。该子集包含于$T_0 \cup \{\neg \sigma\}$中，对应一个有限的$T_0 \subseteq T$，因此$T_0 \cup \{\neg \sigma\}$也无模型。即$T_0 \models \sigma$。
:::

::: lean cor:lsk-compactness-consequence
:::

## 紧致性定理的用法

紧致性的用法大多遵循同一种模式。我们想要一个具有某种性质的结构，而这种性质无法由任何有限多条句子保证，例如论域无限，或者存在一个比所有数都大的元素。我们写下一个句子集$T$，常常会引入新的常量符号，使它的模型正好是想要的结构。然后我们验证$T$的每个有限子集都有模型。通常，这样的子集只会提到有限多个新常量，而某个旧结构可以解释这些常量。于是紧致性就给出$T$的模型。

::: example ex:lsk-infinite (具有任意大有限模型的理论)
设$\mathcal{L} = \{E\}$包含二元关系符号$E$，并设$T$断言$E$是等价关系，且每个等价类恰有两个元素：
$$ \forall x \, E(x, x), \quad \forall x \, \forall y \, (E(x, y) \to E(y, x)), \quad \forall x \, \forall y \, \forall z \, ((E(x, y) \wedge E(y, z)) \to E(x, z)), $$
$$ \forall x \, \exists y \, (E(x, y) \wedge \neg (x = y) \wedge \forall z \, (E(x, z) \to (z = x \vee z = y))) . $$
$T$的有限模型有$2, 4, 6, \dots$个元素。现在加入$\lambda_n$中的句子@prop:fol-at-least-n，它们分别说“至少有$n$个元素”。$T \cup \{\lambda_n : n \geq 1\}$的任意有限子集只包含有限多个$\lambda_n$，对应的$n$。设$2m$大于所有这些$n$，那么一个具有$2m$个元素的$T$模型就是该子集的模型。因此$T$有无限模型。这里我们已知一个：$\mathbb{N} \times \{0, 1\}$，其中当$n = m$时$(n, i) \mathrel{E} (m, j)$；但上面的论证并不需要用到它。
:::

这个例子就是这种模式最简单的形式。@sec:lsk-uses证明了一般性结论，并在另外三个地方再次使用了同样的模式。

::: check chk:lsk-compactness
1. 设 $T = \{\lambda_1, \lambda_2, \lambda_3, \dots\} \cup \{\neg \lambda_{100}\}$。$T$是否有限满足？它是否有模型？证明@thm:lsk-compactness中的哪一步会找到一个没有模型的有限子集？
2. 设$\mathcal{L} = \{c_0, c_1, c_2, \dots\}$包含可数多个常量符号，且设$T = \{\neg (c_i = c_j) : i < j\}$。利用紧致性证明$T$有一个模型，并给出一个具体模型。
3. 证明@cor:lsk-compactness-consequence的逆命题成立：若对有限的$T_0 \subseteq T$，有$T_0 \models \sigma$，则$T \models \sigma$。
:::
