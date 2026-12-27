---
title: 弱形式与选择的成本
---

分析中的许多证明需要对每一个自然数做出可数个选择。它们并不需要完整的选择公理。本节介绍两个较弱的选择公理，说明每个公理能推出什么结论，并陈述有关选择公理独立性的事实。

::: definition def:cho-countable-choice (可数选择公理)
**可数选择公理**$\mathsf{CC}$是说：每个由非空集合组成的可数集族都有一个选择函数。
:::

::: lean def:cho-countable-choice
:::

::: definition def:cho-dependent-choice (依赖选择)
**依赖选择公理**，$\mathsf{DC}$，说：设$R$是定义在非空集合$A$上的一个关系，使得对每个$x \in A$，都存在$y \in A$满足$x \mathrel{R} y$。则存在一个序列$(x_n)_{n \in \omega}$在$A$中，且对每个$n$都有$x_n \mathrel{R} x_{n+1}$。
:::

::: lean def:cho-dependent-choice
:::

在依赖选择中，每一次选择都可以依赖前一次选择，就像沿着$R$一步步走一样。选择公理蕴含$\mathsf{DC}$：对$A$的所有非空子集取一个选择函数$g$，再按$\omega$递归定义$x_0 = g(A)$和$x_{n+1} = g(\{y : x_n \mathrel{R} y\})$。反过来，$\mathsf{DC}$蕴含$\mathsf{CC}$（@exr:cho-dc-cc）。@fig:cho-weak-forms展示了这三个公理，以及各自由它推出的一个命题。

::: figure fig:cho-weak-forms {fig=f3-cho-weak-forms width=0.8}
选择公理蕴含依赖选择，依赖选择蕴含可数选择。每个公理旁边附着一个由它推出的命题：完整的选择公理给出良序、佐恩引理和基；依赖选择给出用序列判断良基性的判据；可数选择给出可数并集的情形。
:::

## 可数并集

F1第10章证明过：可数多个可数集的并是可数的（@prop:card-countable-union）。这个证明要为每个集合选一个枚举，因此做了可数多次选择。

::: proposition prop:cho-countable-union (可数选择公理下的可数并集)
假设 $\mathsf{CC}$。设 $(A_n)_{n \in \omega}$为可数集。则 $\bigcup_n A_n$是可数的。
:::

::: proof
我们可以去掉空集。对每个$n$，从$\omega$到$A_n$的满射组成的集合$E_n$非空，因为$A_n$可数且非空。由$\mathsf{CC}$，存在一个选择函数，它为每个$n$选出一个满射$f_n \in E_n$。映射$(n, k) \mapsto f_n(k)$是从$\omega \times \omega$到并集的满射。与康托尔配对函数的逆@alg:crd-cantor-pairing复合后，就得到从$\omega$到并集的满射$s$。于是$x \mapsto \min s^{-1}[\{x\}]$是从并集到$\omega$的单射，无需再做选择。
:::

::: lean prop:cho-countable-union
:::

@fig:cho-countable-union展示了这个证明的网格。可数多个枚举$f_n$就是可数多次选择。没有它们，ZF无法完成这个证明：第6章指出，如果ZF一致，ZF就不能证明这个命题@jech2003。

::: figure fig:cho-countable-union {fig=f3-cho-countable-union width=0.6}
@prop:cho-countable-union的证明。第$n$行按可数选择选出的枚举$f_n$列出$A_n$。路径按康托尔配对的顺序，一条对角线一条对角线地列出并集中的元素。
:::

## 递减序列

第4章证明过：良基关系没有无限递减序列，并指出其逆命题需要一条选择原理（@def:tfr-well-founded@exr:tfr-descending）。这条原理就是依赖选择公理。

::: proposition prop:cho-descending (良基关系与递减序列)
假设 $\mathsf{DC}$。集合 $A$ 上的关系 $R$ 是良基础的，当且仅当不存在序列 $(x_n)$ 在 $A$ 中，使得对每个 $n$ 都有 $x_{n+1} \mathrel{R} x_n$。
:::

::: proof
若$R$是良基的，则这样的序列的项的集合将没有最小元素，因此不存在这样的序列。反之，假设$R$不是良基的。则存在一个非空的$S \subseteq A$，它没有最小元素：对每个$x \in S$，都存在$y \in S$使得$y \mathrel{R} x$成立。将$\mathsf{DC}$应用于$S$和关系$x \mathrel{R'} y$当且仅当$y \mathrel{R} x$。由此得到一个序列，其中对每个$n$都有$x_{n+1} \mathrel{R} x_n$。
:::

::: lean prop:cho-descending
:::

## 选择公理的独立性

选择公理是ZF的定理，还是它的否定是ZF的定理？如果ZF一致，那么两者都不是。哥德尔在1938年证明，ZF不能否证选择公理：如果ZF一致，那么ZFC也一致[@godel1938]。科恩在1963年发明了力迫法，并用它证明：如果ZF一致，ZF也不能证明选择公理[@cohen1963]。F9讲述了力迫法的故事。

选择公理会带来一些看似奇怪的后果。1924年，巴拿赫和塔斯基证明了：有了选择公理，就可以把空间中的一个实心球切成有限多块，再用刚体运动把这些块拼成两个同样大小的球[@banachtarski1924]。这些块不是可测集，因此没有体积，这个结果并不与体积测度矛盾。代数和分析中的许多定理都要用到选择公理。摩尔的书讲述了这场争论的历史[@moore1982]。

::: check chk:cho-weak-forms
1. 每个证明需要哪种选择形式？第一，从$n$个非空集合中各选一个点。第二，对非空集合$A_n$选出序列$x_n \in A_n$。第三，在一个没有最小元的集合中选出序列$x_0 > x_1 > \dots$。
2. 设 $A_n = \{2n, 2n + 1\}$。证明 $\bigcup A_n$是可数集是否需要 $\mathsf{CC}$？
3. 设$A_n$为$n + 2$在$\mathbb{R}$中的两个平方根组成的集合。为族$(A_n)$给出一个无需公理的选择函数。
:::
