---
title: 通用机器与停机问题
---

第一章对注册程序进行了编号，第四章用数字编码了它们的运行过程。本章将这些代码转化为两个结果。其一是积极的：存在一个程序，即通用程序，能够根据其编号运行任意一个程序，因此一台机器可以完成所有程序的工作。其二是消极的：没有任何程序能够判断一个给定程序在给定输入下是否会停止运行。这两个结论源于同一个思想——一个能够将程序当作数据来读取的程序，而@fig:halt-opening展示了如何通过康托尔对角线论证得出第二个结论。

::: figure fig:halt-opening {fig=f5-halt-opening width=1.0}
停机表。对于十二个数字$e$和相同的十二个数字$x$，第$e$行第$x$列的单元格在$P_e$在$x$上停机时填入，否则为空。标记为$x = e$的单元格构成对角线，并被框出。第$D$行恰好在对角线为空的位置被填满。一个程序$D$在$e$上停机当且仅当单元格$(e, e)$为空，它与每一类表格中的每一行都不同，因此它不是$P_e$。这就是@thm:halt-halting的证明。
:::

兰兰的 Go 包`examples/F5/univ`包含通用程序、s-m-n 变换器和交错运行，因此可以使用该包重新运行本章中的每一个步骤。

## 目标

学完本章后，你可以：

- 找出一个短程序的数值及其对应的程序，产生一个函数的多个索引；
- 解释通用程序如何根据其编号运行一个程序，并追踪其执行过程；
- 陈述并证明s-m-n定理，并用它从程序构造程序；
- 证明停机问题是不可判定的，无论是对$K$还是对数对。
- 证明忙蜂函数最终会超过每一个总可计算函数；
- 列出通过交错执行能使其终止的程序的输入，并说明显然的顺序为何失效。

## 先决条件

从第一章你需要程序的编号$P_e$和$\varphi_e$（@prop:rgm-numbering），宏（@prop:rgm-macro）以及@thm:rgm-uncomputable-exists的对角论证。从第二章你需要词上的可计算函数（@def:turm-computable）、@thm:turm-equivalence，busy beaver 函数（@def:turm-busy-beaver）和@exr:turm-two-symbols-proof。从第三章你需要闭包规则（@thm:prec-closure）和序列的编码（@prop:prec-coding）。从第四章你需要克莱尼的正常形式（@thm:murec-normal-form）、步函数（@thm:murec-step-primitive）和@thm:murec-recursive-computable。
