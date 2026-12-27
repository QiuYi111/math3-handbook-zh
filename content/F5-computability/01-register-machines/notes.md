---
title: 补充阅读
---

## 历史

希尔伯特和Ackermann在他们1928年的逻辑著作中提出了判定问题[@hilbert1928]，并称其为数理逻辑的主要问题。答案为“是”只需一个算法；答案为“否”则需要定义所有算法。1936年，丘奇用λ演算和递归函数，图灵用他的机器，给出了两种这样的定义，并证明没有算法能判定有效性[@church1936; @turing1937]。第2至第5章将回到他们的模型。

寄存器机出现较晚，作为更接近1950年代计算机的模型，那些计算机有少量寄存器和条件跳转。Melzak、Minsky和Lambek在1961年前后各自独立地描述了这种机器。Minsky在他的Post标签系统研究中使用它们，并证明只有两个计数器的机器能模拟任意图灵机[@minsky1961]。他的著作[@minsky1967]使带有加一和减一指令的“程序机”广为人知。Lambek的“无限算盘”有带计数器的位置，以及每个程序的图[@lambek1961]。Shepherdson和Sturgis写出了系统的论述[@shepherdson1963]：他们定义了无限寄存器机，把它的指令约简为一个小集合，并证明它恰好计算部分递归函数。

Cutland的教材[@cutland1980]以无限寄存器机为基础构建了可计算性入门课程，本章中部分函数的记号$f(x) \downarrow$、$f(x) \uparrow$和$\simeq$沿用了他的记法。欧几里得算法是至今仍在使用的最古老的算法，Knuth从它开始讲述算法[@knuth1968，第1.1节]。

## 后续内容

第2章定义图灵机，并把寄存器程序编译成图灵机。第3章定义原始递归函数，第4章加入@exr:rgm-search的搜索，并证明部分递归函数恰好是@def:rgm-computable的可计算函数。第5章用λ演算进行计算。@sec:rgm-counting的编号成为第6章的通用程序，它从$e$和$x$计算出$\varphi_e(x)$，而对角函数$d$成为停机问题。@def:rgm-decidable的可判定集在第8章与程序停机的集合相遇。第14章统计本章忽略的步数。

## 其他书籍

[@cutland1980，第1章和第2章]按本章的水平讲解无限寄存器机及其可计算函数，包括程序的接合与子程序。[@minsky1967，第11章和第14章]讲解带寄存器的程序机及其与图灵机的等价性。[@shepherdson1963]是原始出处，至今仍可读。

数学库中没有寄存器机。它通过`Nat.Partrec`定义可计算性，即在$\mathbb{N}$上的部分递归函数，其程序类型为`Nat.Partrec.Code`，求值过程为`Nat.Partrec.Code.eval`[@mathlib2026]。`Computable f`和`Partrec f`说明，从带有代码的类型之间的函数是可计算的，而`ComputablePred p`说明谓词以@def:rgm-decidable的意义下是可判定的。一个部分函数$A \rightharpoonup B$是`PFun A B`的，其值域为类型`Part B`，该类型允许未定义值。配对是`Nat.pair`，其逆为`Nat.unpair`，并有@exr:rgm-lean的引理`Nat.unpair_pair`和`Nat.pair_unpair`，且`Primrec.nat_pair`说明配对是原始递归的。数学库中的配对是Szudzik配对，而非F1中的配对$\pi$，这表明任何可计算的双射均可胜任。
