---
title: 不可分离集合
---

两个互不相交的可枚举集 $A$ 和 $B$ 给出两个程序，一个确认属于 $A$，另一个确认属于 $B$。若 $A \cup B = \mathbb{N}$，@thm:cenum-complement使$A$可判定。若不是，可判定的集合仍可能把它们分开，把全部 $A$ 放一边，全部 $B$ 放另一边。本节表明这不一定能做到。

::: definition def:cenum-inseparable (递归不可分离的)
如果$A \subseteq C$且$B \cap C = \emptyset$，就说可判定集$C$*分离*不相交的集合$A, B \subseteq \mathbb{N}$。如果没有可判定集能分离它们，集合$A$和$B$就是**递归不可分离**的。
:::

::: lean def:cenum-inseparable
:::

如果$A$不可判定，那么$A$和$\overline{A}$是递归不可分离的，因为唯一能分离它们的集合是$A$。有趣的情况是两个可枚举集的并集遗漏了无限多个数。

::: theorem thm:cenum-inseparable (递归不可分离的可枚举集)
集合
$$ A = \{ e : \varphi_e(e) = 0 \}, \qquad B = \{ e : \varphi_e(e) = 1 \} $$
是可枚举的，互不相交，且递归不可分离。
:::

::: proof
$A$ 是这样一个函数的定义域：把 $e$ 输入 $P_e$ 运行，若输出为 $0$ 就停机，否则循环。所以 $A$ 是可枚举的，$B$ 也同理。它们不相交，因为 $\varphi_e(e)$ 至多只取一个值。假设可判定的 $C$ 能把它们分开。函数 $\chi_C$ 是全定义且可计算的；设$c$是它的一个索引。若 $c \in C$，则 $\varphi_c(c) = 1$，于是 $c \in B$，而它与 $C$ 不相交。若 $c \notin C$，则 $\varphi_c(c) = 0$，于是 $c \in A \subseteq C$。两种情况都不可能。
:::

::: lean thm:cenum-inseparable
:::

证明是@thm:halt-halting的对角线论证的一种变体。程序$c$被问及自身，分离集预测了$c$行为的相反结果。@fig:cenum-inseparable将其画出。既$A$也$B$都是不可判定的：一个可判定的$A$能将它们分开，一个可判定的$B$的补集也能做到这一点。

::: figure fig:cenum-inseparable {fig=f5-cenum-inseparable width=0.85}
$\mathbb{N}$中的集合$A = \{ e : \varphi_e(e) = 0 \}$和$B = \{ e : \varphi_e(e) = 1 \}$，以及一个可判定的集合$C$，它包含$A$且不含$B$。集合$\chi_C$的索引$c$无法安放：若它在$C$内，它对自己输出$1$，于是属于$B$；若它在$C$外，它输出$0$，于是属于$A$。
:::

第 9 章把这样的数对用于理论。如果一致的理论对 $e \in A$ 证明断言$e \in A$的句子，对 $e \in B$ 反驳它们，那么若该理论的定理集可判定，它就能把 $A$ 与 $B$ 分开。所以该理论不可判定；若其公理可枚举，则它不完全。第 9 章还用一个这样的数对证明 Tennenbaum 定理。

::: check chk:cenum-inseparable
1. $\{ e : \varphi_e(e) = 2 \}$与$A$及$B$是否不相交？它是否是可枚举的？
2. 给出一个可判定的集合，它能将偶数与$\{ 1 \}$区分开。
3. 为什么$A \cup B$是不可判定的？
:::
