---
title: Mackey 理论
---

第5章把$H = \{1, (1\ 2)\}$的特征$\varepsilon$诱导到$S_3$，并得到$\operatorname{Ind}\varepsilon = \operatorname{sgn} + \chi$，它是可约的。第5章还诱导了$C_3$的一个特征，并得到不可约的$\chi$。是什么决定这两种情况？按集合$HgH$对$S_3$的六个元素分类。集合$H$有$2$个元素，集合$H(1\ 3)H$包含其余$4$个（见@fig:mck-opening）。每个这样的集合在诱导特征的范数中给出一个项，而集合$H$始终给出$\langle \psi, \psi \rangle$。只有当其余各项都为$0$时，范数才为$1$。

::: figure fig:mck-opening {fig=a8-mck-opening width=0.95}
$S_3$的六个元素排成网格，每行是一个左陪集$gH$，每列是一个右陪集$Hg$，其中$H = \{1, (1\ 2)\}$。双陪集$H$是大小为$2$的着色单元格，双陪集$H(1\ 3)H$包含其余$4$个元素。与陪集不同，这两个双陪集大小不同。
:::

本章计算诱导表示在另一个子群上的限制。Mackey 的答案是按双陪集$KsH$求和，由此得到判定诱导表示是否不可约的准则。当子群正规时，Clifford 定理描述不可约表示的限制；特征的惯性群把$G$的研究化归为较小的群。对具有阿贝尔正规子群的半直积，由此得到全部不可约特征——这就是小群方法。最后几节求出$\mathrm{GL}_2$在有限域上的全部不可约特征及其度数，正如 A4 第10.8节所预告的那样。一个 Go 程序包可对小素数计算双陪集和这些度数。

## 目标

学完本章后，你可以：

- 求两个子群的双陪集，并统计其元素个数；
- 陈述并证明特征的麦克凯公式及模的麦克凯公式；
- 用 Mackey 准则检验诱导表示是否不可约；
- 用 Clifford 定理和惯性群，把表示限制到正规子群上；
- 列出一个具有阿贝尔正规子群的半直积的不可约特征；
- 求$\mathrm{GL}_2$在有限域上的不可约特征标及其度数。

## 先决条件

从第3章你需要特征及其内积（@def:chor-character，@def:chor-inner-product），以及正交关系（@thm:chor-orthogonality）。你还需要判别准则$\langle \chi, \chi \rangle = 1$（@thm:chor-irreducibility）、不可约特征标的个数（@thm:chor-basis）和次数平方和（@cor:chor-sum-squares）。从第4章你需要来自商群的提升（@prop:ctab-lift）和核（@def:ctab-kernel）。从第5章你需要诱导特征（@thm:indr-induced-character）、Frobenius 互反律（@thm:indr-frobenius-reciprocity）、乘积公式（@prop:indr-push-pull）和双传递作用（@thm:indr-doubly-transitive）。从A3你需要陪集、轨道-稳定子定理（@thm:act-orbit-stabilizer）和半直积（@def:sdp-semidirect）。从A4你需要$\mathrm{GL}_2$在有限域上的共轭类（@prop:canf-classes-gl2），从A6你需要诱导模（@def:hadj-induced-module）。
