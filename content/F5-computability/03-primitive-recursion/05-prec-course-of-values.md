---
title: 全值递归
---

模式@eq:prec-schema由一个值$h(x, y)$生成$h(x, y + 1)$。许多递推关系会回溯更早的项。斐波那契数列使用两个先前的值，而D1中的卡塔兰数则使用所有先前的值。本节说明这类递推关系仍属于该类：第一章中的编码将多个值打包成一个，而原始递推会携带这个打包的内容。

## 多个函数同时出现

可以同时定义多个函数，每一步都用到它们各自的上一个值。设$f_1, \dots, f_n \colon \mathbb{N}^k \to \mathbb{N}$和$g_1, \dots, g_n \colon \mathbb{N}^{k + 1 + n} \to \mathbb{N}$是原始递归函数，且
$$ h_j(x, 0) = f_j(x), \qquad h_j(x, y + 1) = g_j\bigl(x, y, h_1(x, y), \dots, h_n(x, y)\bigr) \quad (1 \le j \le n). $$
则每个$h_j$都是原始递归的。事实上，$H(x, y) = \operatorname{code}(h_1(x, y), \dots, h_n(x, y))$满足
$$ H(x, 0) = \operatorname{code}(f_1(x), \dots, f_n(x)), \qquad H(x, y + 1) = \operatorname{code}\bigl(g_1(x, y, e_1, \dots, e_n), \dots, g_n(x, y, e_1, \dots, e_n)\bigr), $$
其中$e_i = \operatorname{entry}(H(x, y), i)$。根据@prop:prec-coding可知，这是一个原始递归，且$h_j(x, y) = \operatorname{entry}(H(x, y), j)$。@thm:prec-loop的证明曾对循环的程序寄存器使用同样的技巧。

斐波那契数$F_0 = 0$、$F_1 = 1$、$F_{y + 2} = F_{y + 1} + F_y$就是这样定义的，用数对$a(y) = F_y$和$b(y) = F_{y + 1}$表示：
$$ a(0) = 0, \quad b(0) = 1, \qquad a(y + 1) = b(y), \quad b(y + 1) = a(y) + b(y). $$
循环和程序一样，只保留最后两个值，它需要运行$y$轮；而 F1 中为计算$F_y$所用的递归调用，其调用次数按$F_y$增长。

## 所有先前的值

对于$h \colon \mathbb{N}^{k + 1} \to \mathbb{N}$，$h$在$(x, y)$处的*历史*是所有先前值的编码，最新的值排在最前：
$$ \overline{h}(x, y) = \operatorname{code}\bigl(h(x, y - 1), h(x, y - 2), \dots, h(x, 0)\bigr), $$
其中$\overline{h}(x, 0) = \operatorname{code}() = 0$。则$\operatorname{entry}(\overline{h}(x, y), i) = h(x, y - i)$对$1 \le i \le y$成立。若定义中$h(x, y)$由$x$、$y$和$\overline{h}(x, y)$给出，这样的定义称为**值序列递归**（course-of-values recursion）。对$y$作强归纳，可知它至多定义一个函数，下面的证明说明它确实定义了一个函数。

::: proposition prop:prec-course-of-values (全值递归) {lean="none: the proof needs the coding of sequences, which this library has not stated yet"}
设$g \colon \mathbb{N}^{k + 2} \to \mathbb{N}$是原始递归的，且$h \colon \mathbb{N}^{k + 1} \to \mathbb{N}$满足
$$ h(x, y) = g\bigl(x, y, \overline{h}(x, y)\bigr) $$ {#eq:prec-course-of-values}
对所有$x$和$y$成立。则$h$是原始递归的。去掉$x$的假设，对$g \colon \mathbb{N}^2 \to \mathbb{N}$和$h \colon \mathbb{N} \to \mathbb{N}$同样成立。
:::

::: proof
历史一项一项增加，放在前面：
$$ \overline{h}(x, 0) = 0, \qquad \overline{h}(x, y + 1) = \operatorname{cons}\bigl(h(x, y), \overline{h}(x, y)\bigr) = \operatorname{cons}\bigl(g(x, y, \overline{h}(x, y)), \overline{h}(x, y)\bigr). $$
第二个等式成立是因为$\operatorname{code}(a_1, a_2, \dots, a_m) = \operatorname{cons}(a_1, \operatorname{code}(a_2, \dots, a_m))$。右边是$x$、$y$和$\overline{h}(x, y)$的原始递归函数，因此$\overline{h}$由原始递归定义且是原始递归的。然后$h(x, y) = g(x, y, \overline{h}(x, y))$是一个复合函数。没有$x$，该递归是$\operatorname{Rec}(0, \cdot)$。
:::

以最新值优先的顺序使这一步变为一个$\operatorname{cons}$。若以最旧值优先，则必须将新值放到末尾，这也属于原始递归函数，但需要更长的证明。

例如，卡塔兰数$C_0 = 1$和$C_{y} = \sum_{i < y} C_i \, C_{y - 1 - i}$满足（其中$y \ge 1$），它计数具有$y$个节点的二叉树（D1，@def:catalan-number）。这里$C_i = \operatorname{entry}(\overline{C}(y), y - i)$（其中$i < y$）。因此该步骤为
$$ g(y, z) = \begin{cases} 1 & \text{if } y = 0, \\ \sum_{i < y} \operatorname{entry}(z, y - i) \cdot \operatorname{entry}(z, i + 1) & \text{if } y \ge 1, \end{cases} $$
因为$C_{y - 1 - i} = \operatorname{entry}(\overline{C}(y), i + 1)$。它是一个有界求和且是分段定义的，所以$y \mapsto C_y$由@prop:prec-course-of-values可知是原始递归的。其值为$1, 1, 2, 5, 14, 42, \dots$。

## 什么仍然缺失

本章到目前为止的每种递归，都只对一个参数递归，并在预先知道的步数内减到$0$。而同时对两个参数递归，且$(m + 1, n + 1)$处的值会调用第二个参数本身是该函数值的函数，这是另一种递归。下一节说明，这种嵌套递归可以超出该类。

::: check chk:prec-course-of-values
1. 用$\overline{h}(3)$表示斐波那契数$h(y) = F_y$，先写成一个列表，再写成把$\operatorname{cons}$作用于$0$三次。
2. 定义 $h(0) = 1$ 和 $h(y) = h(0) + h(1) + \dots + h(y - 1)$ 用于 $y \ge 1$。写出 @eq:prec-course-of-values 的步骤 $g$，并计算 $h(4)$。
3. 为什么$\operatorname{entry}(\overline{h}(x, y), i) = h(x, y - i)$只对$1 \le i \le y$成立？当$i > y$时它是什么？
:::
