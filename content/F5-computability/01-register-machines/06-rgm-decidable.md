---
title: 可判定集合
---

希尔伯特判定问题问的是：是否存在一种算法，能回答“是”或“否”。这种回答是一个只取$1$和$0$两个值的函数，所以，能用算法回答的问题，对应的集合恰是那些指示函数可计算的集合。本节定义这些集合，并证明它们在布尔运算下封闭。

## 可判定集合

回顾F1：子集$A$⊆$\mathbb{N}^k$的指示函数$\chi_A$在$A$上取$1$，在$A$之外取$0$。它是全函数。

::: definition def:rgm-decidable (可判定集合)
子集$A$为$\mathbb{N}^k$的**可判定集**，当且仅当其指示函数$\chi_A \colon \mathbb{N}^k \to \mathbb{N}$是可计算的。$k$数的性质是可判定谓词，当且仅当具有该性质的元组集合是可判定的。
:::

::: lean def:rgm-decidable
:::

所以，如果某个程序对每个输入$x$都停机，当$x \in A$时在$R_0$中给出$1$，当$x \notin A$时给出$0$，那么$A$就是可判定的。这样的程序判定$A$。可判定集也称为可计算集或递归集。

每个有限集都是可判定的：程序逐个把输入与每个元素比较，用$\mathrm{dec}$检验$0$。偶数集是可判定的，用程序包中的程序IsEven：它把$R_0$在$1$和$0$之间翻转，$x$每增加一个单位翻转一次。素数集也是可判定的：宏程序IsPrime逐个试除数$d = 2, \dots, x - 1$，每次调用一次Rem，一旦某个除数整除$x$就返回$0$。它的展开式有$73$条指令。满足$x < y$的数对$(x, y)$组成的集合也可判定，因为$x < y$当且仅当$(x + 1) \mathbin{\dot -} y = 0$。

## 对布尔运算封闭

::: theorem thm:rgm-decidable-closure (可判定集的闭包) {lean="none: the proof needs the macros, which this library has not stated yet"}
设$A$和$B$是$\mathbb{N}^k$的可判定子集。则其补集$\mathbb{N}^k \setminus A$、并集$A \cup B$和交集$A \cap B$都是可判定的。
:::

::: proof
设$P_A$和$P_B$分别是计算$\chi_A$和$\chi_B$的程序。这三个集合的指示函数是
$$ \chi_{\mathbb{N}^k \setminus A} = 1 \mathbin{\dot -} \chi_A, \qquad \chi_{A \cap B} = \chi_A \cdot \chi_B, \qquad \chi_{A \cup B} = 1 \mathbin{\dot -} \big( (1 \mathbin{\dot -} \chi_A)(1 \mathbin{\dot -} \chi_B) \big). $$
每一个都是$\chi_A$、$\chi_B$、常数$1$、截断减法和乘法的复合。由假设以及@sec:rgm-computable中的程序，这些函数都是可计算的，所以由@prop:rgm-macro，它们的复合也是可计算的。它们都是全函数，因为$\chi_A$和$\chi_B$都是全函数。
:::

例如，奇素数集是可判定的，它是素数集与偶数集补集的交集。由归纳法，可判定集的有限并和有限交也是可判定的。无限并不一定如此：任何$\mathbb{N}$的子集都可以写成单元素集之并；单元素集是可判定的，而由@sec:rgm-counting可知，$\mathbb{N}$的大多数子集不可判定。

## 字符串集合和公式集合

一个$\{ 1, \dots, b \}$上的字符串集合是可判定的，当且仅当它们的编码集合$\operatorname{str}_b(w)$属于@prop:rgm-strings是可判定的。根据该命题的第3部分，@sec:rgm-coding的编码选择不会改变哪些集合是可判定的。

命题逻辑中F2的公式是有限字母表上的字符串，一旦变量$p_1, p_2, \dots$用字母$p$后接索引数字表示。真值表算法（@alg:plf-truth-table）通过在每个公式$2^n$的真值赋值（@def:plf-truth-assignment）下求值（@alg:plf-eval），在有限步内检查一个公式是否是重言式。其步骤作用于有限字符串和表格，这些字符串和表格有编码，因此可以写成对编码的程序，从而重言式的集合是可判定的。写出这个程序很长，而第4章的丘奇-图灵 thesis（Church-Turing thesis）让我们可以跳过这一过程。对于公式字符串的集合以及F2的推导（@prop:inc-derivation-check），同样成立。

## 以终止作答

一个程序可以用终止运行或永远运行来作答，代替$1$或$0$。包中的程序 HaltsIfEven 在$x$上终止，当且仅当$x$是偶数：
$$ 1\ \mathrm{dec}(1, 4), \quad 2\ \mathrm{dec}(1, 5), \quad 3\ \mathrm{dec}(2, 1), \quad 4\ \mathrm{halt}, \quad 5\ \mathrm{dec}(2, 5). $$
对于可判定集合，这种作答方式并不弱：由判定$A$的程序$P_A$，可以得到宏程序
$$ 1\ R_0 \leftarrow P_A(R_1, \dots, R_k), \quad 2\ \mathrm{dec}(0, 4), \quad 3\ \mathrm{halt}, \quad 4\ \mathrm{goto}\ 4 $$
恰好在$A$上终止。反过来不成立，这是本卷第二部分讨论的内容。恰好在$A$上终止的程序会在有限步内回答“是”，但永远不会给出答案“否”；在@sec:rgm-algorithms中搜索推导就属于这种情况。存在某个程序在其上终止的集合，就是第8章的可计算可枚举集合；第6章的停机问题就是这样一个不可判定的集合。

::: check chk:rgm-decidable
1. $\mathbb{N}$的空子集是可判定的吗？$\mathbb{N}$呢？
2. 给出一个无限可判定集合，其补集是有限的，以及一个无限可判定集合，其补集是无限的。
3. 当 $x$ 为质数时，该程序在 $x$ 上停止并输出 $5$，否则在 $R_0$ 上停止并输出 $0$。它在 @def:rgm-decidable 意义下判定质数吗？质数集合是可判定的吗？
:::
