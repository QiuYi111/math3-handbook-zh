---
title: 一个理论的定理
---

F2证明了有程序能列出所有有效的一阶句子（@prop:henk-listable）。本节用可枚举集的语言重述这一结果及其两个推论。句子像@sec:inc-numbering中那样用数来编码。句子编码的集合是可判定的；关系“$d$编码了从假设$\alpha_1, \dots, \alpha_n$到$\sigma$的一个推导”也是可判定的（@prop:inc-derivation-check）。

::: theorem thm:cenum-theories (定理构成一个可枚举集合) {lean="none: Mathlib has no numbering of formulas and no proof system for first order logic"}
设$T$是有限语言中的理论，其公理集可枚举。那么它的推论集合$\{ \sigma : T \models \sigma \}$是可枚举的。
:::

::: proof
如果$T$没有公理，它的推论就是所有有效句子，而@prop:henk-listable列出了它们。否则，由@thm:cenum-equivalent-forms，公理是某个全可计算函数$g$的取值$g(0), g(1), \dots$。令$R(\sigma, z)$表示：$z = \pi(d, n)$和$d$编码了$\sigma$的一个推导，其未关闭的假设都在$g(0), \dots, g(n)$中。那么$R$是可判定的。由完备性，$T \models \sigma$当且仅当$\exists z \, R(\sigma, z)$，这正是形式4。
:::

列表按见证$z$的大小排序，大致相当于按推导长度排序。@fig:cenum-theory就以这种方式列出了霍夫施塔特MIU系统的定理[@hofstadter1979]。它唯一的一条公理是$\mathrm{MI}$，有四条重写规则。列表能在有限时间内列出每个定理。它从不说$\mathrm{MU}$缺失，而这个问题需要一个不变量：字母$\mathrm{I}$的个数永远不是$3$的倍数。

::: figure fig:cenum-theory {fig=f5-cenum-theory width=1.0}
按最短推导长度列出的MIU系统定理，从$0$到$3$步。规则为：$x\mathrm{I} \to x\mathrm{IU}$（1）、$\mathrm{M}x \to \mathrm{M}xx$（2）、$\mathrm{III} \to \mathrm{U}$（3）和$\mathrm{UU} \to$无操作（4）。每条箭头标有它所应用的规则编号。下一层增加了$14$个定理。单词$\mathrm{MU}$从未出现。
:::

对于丘奇定理中的有限语言（@thm:rice-church），有效句子的集合是可枚举但不可判定的。所以它们是一个可枚举但非共可枚举的集合的第二个例子。不是有效句子的那些句子有反模型，而没有程序能列出它们。

完备理论的情况更好。对每个句子，它能证明该句子或其否定，程序可以等着看哪一个先被证明。

::: proposition prop:cenum-complete-decidable (完备理论是可判定的) {lean="none: Mathlib has no numbering of formulas and no proof system for first order logic"}
一个有限语言中的完备理论，若其公理集是可枚举的，则该理论是可判定的：其所有推论的集合是可判定的。
:::

::: proof
设$C$为后果集，它由@thm:cenum-theories可知是可枚举的。一个完备理论有一个模型（@def:dfn-complete-theory），因此它不能同时证明$\sigma$和$\neg \sigma$。故一个数位于$C$之外，当且仅当它不是句子，或其编码属于$\neg \sigma$且该编码在$C$中。这两个条件定义了可枚举集，所以$\overline{C}$由@prop:cenum-union可知是可枚举的，且@thm:cenum-complement成立。
:::

这证明了有限语言下F2中的@rem:dfn-complete-decidable。逆向阅读，它说明不可判定的完备理论没有可枚举的公理集。自然数的理论是完备的。因此，没有任何程序能列出它（@exr:inc-th-not-listable），即说明该理论是不可判定的。第九章从停机问题证明了这一点。

::: check chk:cenum-theories
1. 这些不是永真的句子的集合是可枚举的吗？
2. 为什么@fig:cenum-theory的列表中不会显示$\mathrm{MU}$不是定理？
3. 一个完备理论$T$有一个可枚举的公理集合。对于输入$\sigma$，判定程序等待哪两个句子？
:::
