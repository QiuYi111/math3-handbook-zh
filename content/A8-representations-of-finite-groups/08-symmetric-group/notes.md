---
title: 补充阅读
---

## 历史

Frobenius于1900年计算了对称群的特征标，每个划分对应一个特征标@frobenius1900。他把特征值的计算方法表示为：取幂和之积与变量差的乘积，其系数就是这些值。@exr:symr-frobenius-formula把它写成字符$\xi^\alpha$的带符号和。Young于1900年开始发表关于替换分析的系列论文@young1901。在文中，他把数$1, \dots, n$填入划分的图示，对行的置换求和，对列的置换求带符号和。这就是@exr:symr-column-sums的思想。James在他1978年的讲义中，用表板和置换模$M^\lambda$发展了$S_n$的表示，适用于任意域@james1978。本章在$\mathbb{C}$上使用同样的对象，只是用Mackey公式代替他的子模定理。

## 后续内容

第9章在$M^\lambda$中构造一个特征为$\chi^\lambda$的模，找出一个基，其指标集是Young格中通向$\lambda$的路径，并证明$\chi^\lambda(1) = f^\lambda$。它还计数@prop:symr-triangular的重数$m_{\lambda\mu}$，给出$f^\lambda$的公式，以及$\chi^\lambda$的取值规则。第10章用特征$\chi^\lambda$计数平方为$1$的置换。

在 Mathlib [@mathlib2026] 中，置换的循环类型是 `Equiv.Perm.cycleType`，`Equiv.Perm.partition` 使它成为一个 `Nat.Partition`。定理 `Equiv.Perm.isConj_iff_cycleType_eq` 是 A3, @thm:alt-conjugacy，@exr:symr-lean-inverse 用到了它。Young 图是 `YoungDiagram`，共轭是 `YoungDiagram.transpose`。模 $M^\lambda$、划分上的支配序以及特征 $\chi^\lambda$ 尚未包含在 Mathlib 中。

## 其他书籍

@sagan2001的第2章构建了杨子群、tabloid 以及模$M^\lambda$，并证明了支配序的行列引理。随后讲了 Specht 模、杨氏自然表示、分支法则和杨氏法则。@james1978在任意域上展开，并研究了模情形。@fultonharris1991第4讲用杨对称化子构造了$S_n$的表示，并证明了 Frobenius 公式。
