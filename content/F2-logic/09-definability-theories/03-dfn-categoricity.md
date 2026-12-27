---
title: 范畴性与沃特判别法
---

一个具有无穷模型的理论，具有每个无穷大小的模型（@cor:lsk-no-fixed-size），因此它无法在同构意义下描述一个无穷结构。它仍可能在某一特定大小上描述模型之间的同构关系。本节说明，这一较弱的性质足以使理论完备。

## 稠密线性序

::: definition def:dfn-dlo (没有端点的稠密线性序)
设 $\mathcal{L} = \{<\}$。一个**稠密线性序**没有端点，是指一种线性序，它满足
$$
\forall x \, \forall y \, (x < y \to \exists z \, (x < z \wedge z < y)) , \qquad \forall x \, \exists y \, (y < x) , \qquad \forall x \, \exists y \, (x < y) .
$$
第一句话说明这个序是*稠密的*，后两句说明不存在最小元也不存在最大元。设$\mathrm{DLO}$为由这三个句子以及线性序的三个公理所构成的理论。
:::

::: lean def:dfn-dlo
:::

有理数$(\mathbb{Q}, <)$和实数$(\mathbb{R}, <)$是$\mathrm{DLO}$的模型，它们的每个开区间也是。$(\mathbb{Z}, <)$不是稠密的，因为$0$和$1$之间没有整数。$\mathrm{DLO}$的模型是无限的：从一个元素$a$出发，公理依次给出$b > a$、$c > b$，依此类推。

## 康托尔定理

下一个定理的证明用有限的部分来构造同构。从$(A, <)$到$(B, <)$的一个*有限部分同构*，是从有限集$D \subseteq A$到$B$的映射$p$，使得对一切$a, a' \in D$，$a < a'$蕴含$p(a) < p(a')$。这样的$p$是单射，因为在线性序中，由$a \neq a'$可得$a < a'$或$a' < a$。

::: lemma lem:dfn-extension (来回一步)
设$(A, <)$和$(B, <)$是$\mathrm{DLO}$的模型，设$p$是从$A$到$B$的有限部分同构。对每个$a \in A$，存在$b \in B$，使得$p \cup \{(a, b)\}$是有限部分同构。对每个$b \in B$，存在$a \in A$，使得$p \cup \{(a, b)\}$是有限部分同构。
:::

::: proof
设$p$的定义域为$\{c_1, \dots, c_k\}$，并以$c_1 < \dots < c_k$为基准，使得$p(c_1) < \dots < p(c_k)$成立。若$a = c_i$对某个$i$成立，则令$b = p(c_i)$。否则$a$位于其中一个空隙中：在$c_1$之下，位于$c_i$与$c_{i + 1}$之间，或在$c_k$之上。选择$b$位于$B$对应的匹配空隙中：在$p(c_1)$之下，这成立是因为$B$没有最小元素；严格位于$p(c_i)$与$p(c_{i + 1})$之间，这成立是因为$B$是稠密的；或在$p(c_k)$之上。若$k = 0$，则任取$b$均可。于是$b$相对于$p(c_i)$的位置，与$a$相对于$c_i$的位置相同，因此扩展后的映射保持顺序。第二个结论通过将$A$与$B$互换，并对$p^{-1}$应用相同的论证可得。
:::

::: theorem thm:dfn-cantor (康托尔关于可数稠密序的定理)
任意两个$\mathrm{DLO}$的可数模型都同构。因此，每个可数的无端点稠密线性序都与$(\mathbb{Q}, <)$同构。
:::

::: proof
设$(A, <)$和$(B, <)$为可数模型。它们是无限的，因此可以列出为$A = \{a_0, a_1, a_2, \dots\}$和$B = \{b_0, b_1, b_2, \dots\}$。我们构建有限的部分同构$p_0 \subseteq p_1 \subseteq p_2 \subseteq \cdots$，从空映射$p_0$开始。

- *前进。* 在第$2n + 1$步，令$a$为$A$的列表里第一个不在$p_{2n}$定义域中的元素。由@lem:dfn-extension选取$b$，使得$p_{2n + 1} = p_{2n} \cup \{(a, b)\}$是有限部分同构。
- *后退。* 在第$2n + 2$步，令$b$为$B$的列表里第一个不在$p_{2n + 1}$值域中的元素。选取$a$，使得$p_{2n + 2} = p_{2n + 1} \cup \{(a, b)\}$是有限部分同构。

设$p$为所有$p_k$的并。它是一个映射，因为各$p_k$彼此延伸。它保持顺序，因为其定义域中任意两点都在某个$p_k$的定义域内。第$2n + 1$步时，前进步骤已把$a_0, \dots, a_n$放入定义域，因为每个前进步骤都取第一个遗漏的元素。所以定义域是$A$，由后退步骤可知值域是$B$。因此$p$是从$A$到$B$的保序双射。它的逆也保序：若$p(a) < p(a')$，则$a' < a$和$a' = a$都不可能成立。所以$p$是同构。
:::

::: lean thm:dfn-cantor
:::

@fig:dfn-back-and-forth展示了前进和后退各一步。这种方法称为**往返法**。只用前进步骤的证明，得到的是定义在整个$A$上、保持顺序的映射，但它可能遗漏$B$中的点。后退步骤使该映射成为满射。

::: figure fig:dfn-back-and-forth {fig=f2-dfn-back-and-forth width=0.95}
@thm:dfn-cantor的证明中的两步，此前已有两对匹配点。前进：$A$的新点$a$位于第一对和第二对匹配点之间，因此把它的配对点$b$选在它们在$B$中的配对点之间，这是可行的，因为$B$是稠密的。后退：$B$的新点$b'$位于所有已匹配点之上，因此把它的配对点$a'$选在$A$中所有已匹配点之上，这是可行的，因为$A$没有最大元。
:::

## 范畴理论

::: definition def:dfn-categorical (范畴理论)
设$K$为无限集。当$T$有一个论域与$K$一一对应的模型，且任意两个这样的模型都同构时，称理论$T$在大小$K$上是**范畴的**。当这对$K = \mathbb{N}$成立时，称它是*可数范畴的*。
:::

::: lean def:dfn-categorical
:::

由@thm:dfn-cantor，$\mathrm{DLO}$是可数范畴的。它在$\mathbb{R}$的大小上不是范畴的。$(\mathbb{R}, <)$和$\mathbb{R} \setminus \{0\}$按通常的顺序都是模型，大小都是$\mathbb{R}$。在$(\mathbb{R}, <)$中，每个有上界的非空集都有最小上界。在第二个序中，负数集有上界$1$，但没有最小上界。同构保持最小上界，所以这两个序不同构。

::: theorem thm:dfn-vaught (沃特判别法)
设$\mathcal{L}$可数，设$T$是$\mathcal{L}$中一个有模型的理论，它没有有限模型，并且在某个无限集$K$的大小上是范畴的。那么$T$是完备的。
:::

::: proof
假设$T$不是完备的。那么存在句子$\sigma$，使得$T \not\models \sigma$且$T \not\models \neg \sigma$。于是$T \cup \{\neg \sigma\}$和$T \cup \{\sigma\}$都有模型，且这些模型是无限的，因为$T$没有有限模型。由@cor:lsk-no-fixed-size，这两个理论各有一个模型，其论域与$K$一一对应。这两个模型都是$T$的模型，所以同构。但其中一个满足$\sigma$，另一个不满足，这与@thm:fol-isomorphism-invariance矛盾。
:::

::: lean thm:dfn-vaught
:::

::: proposition prop:dfn-dlo-complete (DLO 是完备的)
理论$\mathrm{DLO}$是完备的。所以$\operatorname{Th}(\mathbb{Q}, <) = \operatorname{Th}(\mathbb{R}, <) = \mathrm{DLO}$，且$(\mathbb{Q}, <) \equiv (\mathbb{R}, <)$。
:::

::: proof
该理论$\mathrm{DLO}$有模型$(\mathbb{Q}, <)$，它没有有限模型，且由@thm:dfn-cantor可知其可数范畴。由@thm:dfn-vaught知其完备。其余结论由@prop:dfn-complete-iff-equivalent得出。
:::

::: lean prop:dfn-dlo-complete
:::

因此，$\{<\}$中在$(\mathbb{Q}, <)$中为真的句子，恰好是从六条公理推出的句子。要判断$(\mathbb{Q}, <)$是否满足$\sigma$，可以看$\mathrm{DLO}$的任意一个模型，不论大小。@sec:dfn-quantifier-elimination给出了@prop:dfn-dlo-complete的另一个证明，同时也给出了算法。

## 代数闭域

同样的检验也适用于域。我们不加证明地陈述代数部分。它需要域论中的超越基，这部分内容在代数卷中处理。

::: proposition prop:dfn-acf-complete (ACF 是完备的)
设$p$为$0$或一个素数。任意两个特征为$p$的代数闭域，若其域的大小都是不可数基数，则它们同构。因此，$\mathrm{ACF}_p$在每个不可数基数下都是范畴的，且$\mathrm{ACF}_p$是完备的。
:::

::: proof
第一个命题取自代数。对于第二个命题，$\mathrm{ACF}_p$有模型：当$p = 0$时取域$\mathbb{C}$，对素数$p$取$\mathbb{F}_p$的代数闭包。它没有有限模型。如果$K = \{c_1, \dots, c_n\}$是有限域，那么多项式$(x - c_1) \cdots (x - c_n) + 1$在每个元素处的取值都是$1$，所以它在$K$中没有根。语言$\mathcal{L}_{\mathrm{ring}}$是可数的。由@thm:dfn-vaught可知，$\mathrm{ACF}_p$是完备的。
:::

::: lean prop:dfn-acf-complete
:::

$\mathrm{ACF}_0$不是可数范畴的。复数中满足有理系数多项式方程的数域是可数的且代数闭合的。有理函数域$\mathbb{Q}(t)$的代数闭包也是可数的，它包含元素$t$，该元素不是任何此类多项式的根。两个域之间的域同构在$\mathbb{Q}$上恒等，因此保持这一性质，这两个域不相等。

::: check chk:dfn-categoricity
1. 找出$(\mathbb{Z}, <)$中的两个元素，它们之间没有其他元素。哪一个$\mathrm{DLO}$的公理失效了？
2. $(\mathbb{Q}, <)$和区间$(0, 1)$内的有理数，以其顺序是否同构？
3. 设$\mathcal{L} = \emptyset$，仅含等号作为符号，且设$T = \operatorname{Cn}(\emptyset)$。证明$T$在每个无限基数下都是范畴的，但不完备。@thm:dfn-vaught的哪一个假设不成立？
:::
