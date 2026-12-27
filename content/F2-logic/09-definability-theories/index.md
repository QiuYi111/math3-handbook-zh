---
title: 可定义集合、理论与解释
---

第8章表明，一阶句子无法把一个无限结构确定到同构。本章探讨一阶句子能做到什么。本章看三个问题：一个公式能在某个结构内部定义哪些集合？一组公理什么时候能决定每一个句子，也就是把能说的都说尽？如何用公式在一个结构中搭建另一个结构，使关于后者的性质变成关于前者的性质？

有理数及其顺序是第一个例子。任意两个可数的致密序，如果都没有最小元或最大元，就彼此同构。证明是一对一对地建立同构的。偶数步时取左边次序中的下一个点，在右边找到与之对应的点；奇数步时反过来从右边取。@fig:dfn-opening展示了前几步。由此可知，无端点的致密序的公理能决定关于该序的每个句子。

::: figure fig:dfn-opening {fig=f2-dfn-opening width=0.95}
$A$与$B$这两个可数致密序之间的来回构造。每一步加上一对匹配的点，按加入的先后编号。第1步和第3步从$A$中取一个新点，并在$B$中找一个点，使它相对于前面已匹配的点的位置与新点相同。第2步和第4步则反过来做。匹配线不会相交，所以这个映射保持顺序。
:::

@sec:dfn-definable定义了公式可定义的集合，并说明自同构会保持这些集合不变。@sec:dfn-theories引入演绎封闭理论和完备理论。@sec:dfn-categoricity用来回构造证明康托尔定理，以及瓦特（Vaught）判别法——它把某一大小下模型的唯一性转化为完备性。@sec:dfn-ef-games用博弈比较两个结构，并证明没有任何句子能表达“有限序的元素个数是偶数”。@sec:dfn-quantifier-elimination用一个算法，从关于稠密序的每个公式中消去量词。@sec:dfn-interpretations用公式在自然数中构造整数，在实数中构造复数。@sec:dfn-ax-grothendieck利用紧致性和完备性，证明关于复数多项式映射的一个定理。

## 目标

学完本章后，你可以：

- 找出结构中定义集合的公式，并利用自同构证明某个集合不可定义。
- 判断一个理论是否完备，可使用瓦乌特测试或量词消去法；
- 用来回法证明可数稠密序的康托尔定理；
- 玩埃伦费斯特-弗拉伊赛游戏，并用它来证明某性质不是一阶的；
- 去掉关于稠密序的关系式中的量词，手动进行，并用程序实现；
- 将整数和有理数的构造视为解释；
- 用有限域的性质证明 Ax-Grothendieck 定理。

## 先决条件

你需要第八章：初等等价（@def:lsk-elementary-equivalence），紧致性（@thm:lsk-compactness、@cor:lsk-compactness-consequence），特征为$p$的域（@prop:lsk-char-p）以及每种无限大小的模型（@cor:lsk-no-fixed-size）。从第五章你需要公式、量词深度、满足关系和同构（@def:fol-formula、@def:fol-satisfaction、@thm:fol-isomorphism-invariance、@prop:fol-renaming）。从第二章你需要正规形式（@thm:bool-normal-form）。从F1你需要可数集，整数和有理数作为数对类（@def:int-pair、@def:rat-pair），以及不可数集$\mathcal{P}(\mathbb{N})$（@cor:card-power-nat-uncountable）。
