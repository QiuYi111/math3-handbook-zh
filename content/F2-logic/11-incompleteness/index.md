---
title: 不完备定理的陈述，以及通往F5的道路
---

第10章表明，$\mathsf{PA}$能证明算术法则，并指出有两个真句子是$\mathsf{PA}$不能证明的。本章说明为什么没有任何可列出的公理集合能证明所有真的算术句子。方法分三步：先把公式和推导变成数字；于是关于公式和推导的陈述就变成关于数字的陈述，而这些陈述可以用$\mathcal{L}_A$的公式来表达；最后，可以让一个公式谈论自身的编号，于是“我不可证”这个句子无法被判定。

::: figure fig:inc-opening {fig=f2-inc-opening width=0.95}
用数字编码。公式是一串符号。每个符号都有一个代码，公式的编号$2^{a_1 + 1} 3^{a_2 + 1} 5^{a_3 + 1} \cdots$由它各个符号的代码$a_1, a_2, a_3, \dots$构成。推导是一棵由公式组成的树，它的编号也按同样方式由各个公式的编号构成：一个代码的代码。
:::

@fig:inc-opening展示了这种编码。@sec:inc-numbering给每个公式和每个推导编一个号，并说明程序能通过编号检查推导。@sec:inc-beta说明，一个含有$+$和$\cdot$的公式可以谈论有限个数的序列。@sec:inc-representable定义了公式何时在$\mathsf{Q}$中表示一个函数，并指出每个可计算函数都能被表示。@sec:inc-diagonal证明对角线引理，由此得到能谈论自身的句子。@sec:inc-tarski证明$\mathfrak{N}$中的真不能在$\mathfrak{N}$中定义。@sec:inc-statements从两个已陈述的结果出发，证明两个不完全性定理。@sec:inc-road列出这些定理没有断言的内容，证明可证性不可判定，并列出F5卷《可计算性》证明的内容。

本章部分结论未加证明，因为其证明需要精确定义程序。每个这样的结论均标有“已陈述”。使用它们的证明在这些结论被证明后即为完整。

## 目标

学完本章后，你能够：

- 计算一个短公式的哥德尔数，并将一个数解码为公式；
- 用哥德尔的$\beta$函数，用两个数编码一个有限序列；
- 说明一个函数或一个集合在$\mathsf{Q}$中可表示是什么意思；
- 从代换的可表示性证明对角线引理；
- 证明塔斯基定理：$\mathfrak{N}$中的真不可定义；
- 从可表示性定理证明第一个不完全性定理，并陈述罗塞尔形式和第二个定理；
- 说清楚不完备定理没有宣称的内容。

## 先决条件

你需要第10章：$\mathsf{Q}$的公理（@def:pa-robinson）、数词（@def:pa-numeral）、@prop:pa-numerals，以及@prop:pa-delta-zero-absolute后面的结论：$\mathsf{Q}$能证明每个真的$\Sigma_1$句子。你需要第5章的公式字符串的规范写法（@def:fol-formula）和唯一可读性（@prop:fol-formula-readability）。你需要第6章的推导（@def:fnd-derivable）和检查器（@alg:fnd-eigenvariable），以及第7章的完备性定理（@thm:henk-completeness）。你需要F1中的素因数分解（@thm:fundamental-theorem-arithmetic）、中国剩余定理（@thm:chinese-remainder）和对角线论证（@thm:cantor-diagonal）。
