---
title: 初始函数与复合
---

寄存器程序是一串指令，它的含义是一次运行。描述算法还有另一种方式：给出几个一眼就能看出可计算的函数，再加几条由旧函数造出新函数的规则。每条规则都把旧函数的算法变成新函数的算法。如果一个函数能由有限次应用规则得到，它就属于这个类。这样的列表也是一种程序，但它是一个定义，而不是一台机器。它没有寄存器，没有状态，也没有时间。

本章中每个函数都是全函数，其输入和输出均在$\mathbb{N}$中，且至少有一个输入。我们用$x$表示一个由$(x_1, \dots, x_k)$个输入组成的元组，用$\max x$表示$x_1, \dots, x_k$中的最大值。

::: definition def:prec-initial (初始函数与复合)
**初始函数**是：

1. 零函数$\operatorname{zero} \colon \mathbb{N} \to \mathbb{N}$，满足$\operatorname{zero}(x) = 0$；
2. 后继函数$\operatorname{succ} \colon \mathbb{N} \to \mathbb{N}$，满足$\operatorname{succ}(x) = x + 1$；
3. 对$1 \le i \le k$，投影函数$\operatorname{proj}^k_i \colon \mathbb{N}^k \to \mathbb{N}$，满足$\operatorname{proj}^k_i(x_1, \dots, x_k) = x_i$。

设$l, k \ge 1$，设$g \colon \mathbb{N}^l \to \mathbb{N}$，设$f_1, \dots, f_l \colon \mathbb{N}^k \to \mathbb{N}$。复合$g \circ (f_1, \dots, f_l)$是函数$h \colon \mathbb{N}^k \to \mathbb{N}$，满足
$$ h(x) = g(f_1(x), \dots, f_l(x)). $$
:::

::: lean def:prec-initial
:::

当$l = 1$时，这就是 F1 的复合$g \circ f_1$。每个初始函数都能由几行的寄存器程序计算，@prop:rgm-macro把程序复合起来。因此，由初始函数经复合造出的每个函数都可计算。

## 复合的作用

投影看起来什么也不做，但配合复合，它们可以搬动参数。设$g \colon \mathbb{N}^2 \to \mathbb{N}$。那么
$$ g \circ (\operatorname{proj}^2_2, \operatorname{proj}^2_1)(x, y) = g(y, x), \quad g \circ (\operatorname{proj}^1_1, \operatorname{proj}^1_1)(x) = g(x, x), \quad g \circ (\operatorname{proj}^3_1, \operatorname{proj}^3_3)(x, y, z) = g(x, z). $$
因此，我们可以交换参数、重复一个参数，也可以加上函数忽略的参数。从现在起，我们不再写出投影，例如直接写$h(x, y, z) = g(x, z)$。

常数由零函数和后继函数得到。有$k$个参数的常数函数$c$是
$$ \underbrace{\operatorname{succ} \circ \cdots \circ \operatorname{succ}}_{c} \circ \operatorname{zero} \circ \operatorname{proj}^k_1 . $$
我们也写作$c$。

只靠复合走不远。由初始函数只经复合造出的每个函数，要么是常数$c$，要么形如$x_i + c$。证明用归纳法：初始函数是这些形式；把这样的函数代入这样的函数，得到的仍是这样的函数。加法$x + y$不属于这两种形式。第二条规则，即@sec:prec-recursion中的规则，是一个循环。

## 项

一个类别的函数可以以多种方式构建，而算法是方式，不是函数。因此我们命名这些方式。一个「项」是有限树：叶子是$\operatorname{zero}$、$\operatorname{succ}$或一个投影$\operatorname{proj}^k_i$，内部节点则将其子节点代入一个规则。每个项都有一个序数，即它所表示的函数的参数个数，且只有当子节点的序数符合该规则时，节点才是良构的。对于组合而言，子项$g, f_1, \dots, f_l$必须具有序数$l, k, \dots, k$。

Go 包把项存成结构体，包含种类和子项列表，用函数`Zero`、`Succ`、`Proj`、`Comp`、`Rec`和`Rec0`构造。方法`Arity`在项不是良构时返回$-1$。项是有限的符号列表，所以可以编号，就像第 1 章的程序在@prop:rgm-numbering中编号一样。@sec:prec-diagonal用到了这种编号。

::: check chk:prec-initial
1. 把函数$(x, y, z) \mapsto y$和二元常数函数$2$写成初始函数的复合。
2. 设 $h = \operatorname{succ} \circ (\operatorname{succ} \circ \operatorname{proj}^2_2)$。$h(5, 7)$是多少？
3. 为什么$(x, y) \mapsto x + y$不能只靠复合由初始函数造出来？
:::
