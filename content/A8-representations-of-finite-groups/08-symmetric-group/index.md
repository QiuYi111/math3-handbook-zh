---
title: 对称群的表示
---

第四章求出了$S_4$的五个不可约特征标，并把它们命名为$1$、$\operatorname{sgn}$、$\chi_2$、$\chi_3$和$\chi_3'$（@sec:ctab-opening）。这些名称只记录了求出它们的先后顺序。$S_{10}$有$42$个不可约特征标，这种命名方式在那里行不通。有没有一种规则，能给$S_n$的每个不可约特征标起名，并能由名称算出它？$S_n$的共轭类与$n$的划分一一对应，因此不可约特征标的个数等于划分的个数。@fig:symr-opening把$4$的五个划分画成方格行，每行下方是对应$S_4$共轭类的元素。本章给每个划分配一个不可约特征标。

::: figure fig:symr-opening {fig=a8-symr-opening width=0.95}
把$4$的五个划分画成杨图，每个杨图下方写一个该循环类型的置换，以及它在$S_4$中的类的大小。杨图$(4)$代表$4$-循环，杨图$(1, 1, 1, 1)$代表单位元。本章给每个杨图配一个$S_4$的不可约特征标。
:::

工具是对每个划分$\lambda$构造一个置换模$M^\lambda$。群$S_n$作用在把$\{1, \dots, n\}$分成大小依次为$\lambda_1, \lambda_2, \dots$的各行的方式上，$M^\lambda$就是这一作用的置换表示。它的特征$\xi^\lambda$容易计算，但不可约。第6章的Mackey公式表明：$\xi^\lambda$和$\varepsilon\xi^{\lambda'}$恰好有一个公共的不可约特征标，其中$\varepsilon$是符号特征，$\lambda'$是共轭划分。我们把这个特征标记为$\chi^\lambda$。划分上的一个偏序，即支配序，决定了$\xi^\lambda$的其余组成部分。于是Gram-Schmidt过程把$\xi^\lambda$变成$S_n$的特征表。最后一节把$\chi^\lambda$限制到$A_n$。第9章对每个$\chi^\lambda$构造一个模，并算出它的次数。一个Go软件包列出各共轭类，计算$\xi^\lambda$，并求出$S_5$和$S_6$的特征表。

## 目标

学完本章后，你可以：

- 计算$S_n$的类数，并求出中心化子的大小$z_\lambda$；
- 画出杨图，找出共轭划分，比较划分在主导序中的关系；
- 构造杨置换模$M^\lambda$，并通过计数不动表板来求其特征；
- 证明$\xi^\lambda$和$\varepsilon\xi^{\lambda'}$恰好有一个公共的不可约特征标$\chi^\lambda$，并且这些就是$S_n$的全部不可约特征标；
- 用Gram-Schmidt过程，对较小的$n$计算$S_n$的特征表；
- 将$S_n$的不可约特征限制到$A_n$。

## 预备知识

从A3你需要：置换的循环类型（@def:alt-cycle-type）、$S_n$中的共轭（@thm:alt-conjugacy）、共轭类的大小（@prop:alt-class-size），以及在$A_n$中分裂的共轭类（@prop:alt-class-split）。从第1章你需要：符号表示（@prop:rgal-sign-standard）。从第3章你需要：特征的内积（@def:chor-inner-product）、正交关系（@thm:chor-orthogonality）、检验$\langle \chi, \chi \rangle = 1$（@thm:chor-irreducibility），以及不可约特征标个数的计数（@cor:chor-sum-squares）。从第5章你需要：诱导特征（@thm:indr-induced-character）、Frobenius互反律（@thm:indr-frobenius-reciprocity）、平凡特征的诱导（@prop:indr-induced-perm）、乘积公式（@prop:indr-push-pull），以及双传递作用（@thm:indr-doubly-transitive）。从第6章你需要：双陪集（@def:mck-double-coset）、交缠数（@cor:mck-intertwining），以及限制到指数为$2$的子群（@cor:mck-index-two）。从D1你需要：整数的划分和共轭划分。
