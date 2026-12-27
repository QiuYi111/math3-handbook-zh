---
title: 系统 F 计算的是什么
---

系统 F 的一个闭合项$F : \mathrm{Nat} \to \mathrm{Nat}$定义了自然数上的一个函数：由@thm:girsn-girard、@thm:sysf-subject-reduction和@thm:sysf-church-rosser可知，$F\,\overline{n}$恰好归约到类型$\mathrm{Nat}$的一个闭合正常项，而@prop:sysf-booleans列出了这些项。当对每个$n$，这个项都是数词$\overline{f(n)}$时，项$F$就定义了一个函数$f$，并且这样的函数是全定义的、可计算的。本节要问的是：这样的函数都是哪些函数？

## 可证全定义的函数

一个函数$f : \mathbb{N}^k \to \mathbb{N}$在系统F中是*可定义*的，如果存在一个闭合项$F : \mathrm{Nat} \to \dots \to \mathrm{Nat}$，它有$k$个参数，并且对所有参数都具有$F\,\overline{n_1} \cdots \overline{n_k} =_\beta \overline{f(n_1, \dots, n_k)}$。一个可计算函数在$\mathsf{PA}_2$中可证为总递归的，如果它的某个程序可以在$\mathsf{PA}_2$中被证明对每一个输入都会终止。

::: theorem thm:girsn-representable (吉拉尔) {lean="none: the statement needs provable totality in second-order arithmetic, which is not defined in Lean"}
函数$f : \mathbb{N}^k \to \mathbb{N}$在系统 F 中可定义，当且仅当它可计算，并且在$\mathsf{PA}_2$中可证全定义。
:::

该定理未给出证明[@girard1972；@girard1989]。其中一个方向是在$\mathsf{PA}_2$中形式化系统 F 在类型$\mathrm{Nat}$上的项的归一化；正如@sec:girsn-consistency所说，这种方法对每个项单独处理。另一个方向是@thm:girsn-unprovable背后的、在系统 F 中对$\mathsf{PA}_2$的解释。这一类函数非常多。它包含皮亚诺算术能证明为全定义的所有函数，而且更多：有一个函数对系统 T 所有项的归一化做对角化，它在$\mathsf{PA}_2$中可证全定义，但在$\mathsf{PA}$中不可证。

## 阿克曼-佩特函数

在单一类型上带有数词的简单类型演算，只能定义扩展多项式（@thm:stlc-schwichtenberg）。系统 F 可以在任意类型上迭代，而在类型$\mathrm{Nat} \to \mathrm{Nat}$上的迭代超出了原始递归。设
$$ \mathrm{ack} = \lambda m{:}\mathrm{Nat}.\,m\,[\mathrm{Nat} \to \mathrm{Nat}]\,G\,\mathrm{succ}, \qquad G = \lambda f{:}\mathrm{Nat} \to \mathrm{Nat}.\lambda n{:}\mathrm{Nat}.\,n\,[\mathrm{Nat}]\,f\,(f\,\overline{1}). $$

::: proposition prop:girsn-ackermann (阿克曼-彼得在系统F中) {lean="none: only the typing and the equations are in reach; the bound on the number of reduction steps needs a cost model of reduction in System F"}
1. 项$\mathrm{ack}$的类型是$\mathrm{Nat} \to \mathrm{Nat} \to \mathrm{Nat}$，并且$\mathrm{ack}\,\overline{m}\,\overline{n} =_\beta \overline{A(m, n)}$，其中$A$是@def:prec-ackermann中的阿克曼–佩特函数。
2. 把$\mathrm{ack}\,\overline{m}\,\overline{m}$消去后再归约到正常形，任何这种归约的步数都不受$m$的任何原始递归函数的限制。对归约项本身也是如此：它的归约至少和它的消去项归约一样多步。
:::

::: proof
1. 类型可由规则推出：当$f : \mathrm{Nat} \to \mathrm{Nat}$时，$n\,[\mathrm{Nat}]\,f\,(f\,\overline{1})$具有类型$\mathrm{Nat}$，所以$G : (\mathrm{Nat} \to \mathrm{Nat}) \to \mathrm{Nat} \to \mathrm{Nat}$。如果对所有$k$都有$h\,\overline{k} =_\beta \overline{g(k)}$，就说项$h$表示函数$g : \mathbb{N} \to \mathbb{N}$。我们有$\mathrm{ack}\,\overline{m} =_\beta G^m\,\mathrm{succ}$，其中有$m$个$G$；下面通过对$m$归纳，证明$G^m\,\mathrm{succ}$表示$A(m, \cdot)$。当$m = 0$时，$\mathrm{succ}$表示$n \mapsto n + 1$（@prop:sysf-numerals）。设$h$表示$g = A(m, \cdot)$。那么$G\,h\,\overline{n} =_\beta \overline{n}\,[\mathrm{Nat}]\,h\,(h\,\overline{1}) =_\beta h^{n+1}\,\overline{1} =_\beta \overline{g^{n+1}(1)}$。对$n$归纳可得$A(m + 1, n) = g^{n+1}(1)$：当$n = 0$时，两边都是$A(m, 1)$，并且$A(m + 1, n + 1) = g(A(m + 1, n)) = g(g^{n+1}(1))$。所以$G\,h$表示$A(m + 1, \cdot)$。
2. 一个项的大小是它的变量、抽象和应用的个数。在一个大小为$s$的项中，一步$(\lambda x.P)\,Q \to_\beta P[x := Q]$得到的项，大小至多为$s^2$。原因是：$P$中$x$的份数不超过$P$的大小，而每一份都被替换成大小与$Q$相同的项。所以，从大小为$s_0$的项出发，经过$k$步，所得项的大小至多为$s_0^{2^k}$。消去后的项$\mathrm{ack}\,\overline{m}\,\overline{m}$的大小为$s_0 \le c\,(m + 1)$，其中$c$是常数；它的正常形是$A(m, m)$的数词，大小大于$A(m, m)$。如果步数对某个原始递归的$p$至多为$p(m)$，那么$A(m, m) < (c\,(m + 1))^{2^{p(m)}}$，右边是关于$q(m)$的原始递归式。由@thm:prec-ackermann-dominates，存在$m_0$，使得对所有$m$有$q(m) < A(m_0, m)$；由@prop:prec-ackermann-monotone，对$m \ge m_0$有$A(m_0, m) \le A(m, m)$。所以对$m \ge m_0$有$A(m, m) < A(m, m)$，这是假的。
:::

该程序用@sec:sysf-encodings的检查器语法写出$\mathrm{ack}$：

```go file=examples/F7/girsn/ack.go region=girsn-ack
// Ack is the Ackermann function in System F. The step from row m to row
// m + 1 takes f to the function n ↦ f^(n+1)(1), by an iteration at Nat.
const Ack = "λm:Nat.m [Nat → Nat] (λf:Nat → Nat.λn:Nat.n [Nat] f (f 1)) succ"
```

`ExampleAckF`检查它的类型，`AckF`按正常序对消去后的项$\mathrm{ack}\,\overline{m}\,\overline{n}$做归一化。得到的结果与@def:prec-ackermann的递归式一致，步数随结果增大：

```text
ack : Nat → Nat → Nat
A(m,n)/steps      n=0      n=1      n=2      n=3
m=0               1/6      2/6      3/6      4/6
m=1              2/10     3/13     4/16     5/19
m=2              3/17     5/33     7/55     9/83
m=3              5/37   13/191   29/881  61/3795
```

在哥德尔的系统T中，也可以在更高类型上进行相同的迭代，因此阿克曼-彼得函数无法区分系统F与系统T。区分它们的是@thm:girsn-representable：系统T定义了皮亚诺算术能证明为全定义的函数，而系统F定义了$\mathsf{PA}_2$能证明为全定义的函数。
