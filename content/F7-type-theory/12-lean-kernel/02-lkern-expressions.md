---
title: 表达式与环境
---

内核以一种形式读取项，即类型`Lean.Expr`，而环境为常量赋予其意义。

## 内核表达式

::: definition def:lkern-expression (核表达式)
一个 Lean 4 的**核表达式**是类型 `Lean.Expr`的值，由十二个构造函数构建而成：

1. `bvar i`，德布鲁因索引$i$的绑定变量；
2. `fvar x`，一个自由变量，代表局部上下文中的一个假设；
3. `mvar m`，一个元变量，即解释器尚未填写的空位；
4. `sort u`，层$u$的排序$\mathrm{Sort}\,u$；
5. `const c us`，名为$c$的常数，带一个层列表$us$；
6. `app f a`，把$f$应用于$a$；
7. `lam x A b bi`，λ 项$\lambda x{:}A.\,b$，带有绑定名$x$和绑定信息$bi$；
8. `forallE x A B bi`，Π 类型$\Pi x{:}A.\,B$；
9. `letE x A v b nd`，局部定义 $\mathrm{let}\ x : A := v;\ b$；
10. `lit l`，一个字面量：一个自然数 `natVal n` 或一个字符串 `strVal s`；
11. `mdata d e`，表达式$e$带有元数据$d$；
12. `proj S i e`的域编号$i$，从0开始计数，属于结构$S$的一个项$e$。

一个层是`zero`、`succ u`、`max u v`、`imax u v`，或者是参数`param p`，或者是层元变量。
:::

::: lean def:lkern-expression
:::

`lam`和`forallE`的绑定信息说明参数是显式的、隐式的还是实例，这是给解释器用的。内核忽略它，就像忽略`letE`的标志`nd`和`mdata`的元数据一样。

内核不接受元变量。在检查声明之前，它会测试类型和值中是否含有`mvar`或`fvar`；只要有，就拒绝该声明。自由变量只出现在检查器内部。当检查器进入$\lambda x{:}A.\,b$的绑定之下时，它会把$b$中的`bvar 0`替换成一个新的`fvar`，其类型为$A$。这就是第一章中的局部无名方法：绑定变量是数字（@def:ulc-de-bruijn），自由变量有名字，所以不会发生捕获。`lam x A b bi`中的名字$x$只用于打印。

`fun (f : N → N) (x : N) => f (f x)`是小文件@sec:lkern-print-axioms导出的定义`twice`的值。在这个值中，每个`f`都是`bvar 1`，`x`是`bvar 0`，因为 de Bruijn 索引数的是变量与它自己的绑定器之间的绑定器个数。@fig:lkern-expr画出这棵树，由`lkern -tree twice`打印。箭头`N → N`是一个 Π 类型，它的体不使用它的变量，绑定名是解释器编出来的。

::: figure fig:lkern-expr {fig=f7-lkern-expr width=1.0}
`fun (f : N → N) (x : N) => f (f x)`的核表达式画成树的样子。每个节点是`Lean.Expr`的一个构造器。`f`的类型`N → N`是一个`forallE`节点。每个绑定变量的颜色与它的绑定器相同，绑定器的名字写在它下面。
:::

解释器展开记号、类型类和每个常量的层，源代码中的每个数变成对`OfNat.ofNat`的一个字面量的应用（@exr:lkern-expr-succ）。

## 环境

::: definition def:lkern-environment (Lean 的环境)
内核的环境把名字映射到常量。每个常量有一个名字、一个层参数列表和一个类型，并且属于八种之一：

1. 一条公理，没有值；
2. 一个定义，有一个值和一个可约性提示：`opaque`、`abbrev`，或者带高度$h$的`regular h`；
3. 一个定理，有一个值；
4. 一个不透明常量，它的值内核从不展开；
5. 商集的四个常量之一（@def:lkern-quot）；
6. 一个归纳类型，包含其参数、索引和构造函数；
7. 一个构造器，带有其归纳类型及其字段数量；
8. 一个递归器，及其计算规则。

声明只能使用环境中已有的常量，但同一个互归纳块中的类型和构造器除外；一个名字只能声明一次。
:::

::: lean def:lkern-environment
:::

这是@def:cic-environment的全局环境，种类更多。内核检查定理的类型是一个命题，并把定理当作提示为`opaque`的常量，所以检查@sec:lkern-checking时最后展开它。不透明常量像定义一样检查，但进入环境时像一条带已知见证的公理，所以它的值从不展开。

内核不相信这些提示：提示只决定@sec:lkern-checking中展开的先后顺序，Lean 的源代码说这些提示“只影响性能”。解释器给一个定义的高度，是它值中正规定义的最大高度加一。所以在上面那个小文件里，`twice`的高度是 1，`two := twice s z`的高度是 2。

::: check chk:lkern-expressions
1. 写出`fun (a b : Prop) => a`带 de Bruijn 索引的核表达式。
2. 一个策略在证明项中留下一个元变量。内核会怎么处理这个声明？
:::
