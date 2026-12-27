---
title: 传递集与冯·诺伊曼自然数
---

F1第11章说明，所有算术都可以从一个皮亚诺系统推出。皮亚诺系统是一个带起点和后继函数的集合，满足三条公理（@def:peano-system）。它还说明，集合论能从无穷公理构造出这样的系统。本节就来构造它。起点是$\emptyset$，后继是第1.5节中的运算$S$。

## 后继与最初的自然数

::: definition def:zrel-successor (后继数)
集合$x$的*后继*是集合$S(x) = x \cup \{x\}$。
:::

::: lean def:zrel-successor
:::

由配对公理和并集公理，$S(x)$是一个集合。它的元素是$x$的元素以及$x$本身。从$\emptyset$开始，我们依次给$S$给出的集合命名：
$$ 0 = \emptyset, \quad 1 = S(0) = \{0\}, \quad 2 = S(1) = \{0, 1\}, \quad 3 = S(2) = \{0, 1, 2\}, \quad 4 = S(3) = \{0, 1, 2, 3\} . $$
这些是@fig:zrel-opening中的集合。每个数$n$都是含$n$个元素的集合，它的元素就是排在它前面的数。所以$n + 1 = S(n) = n \cup \{n\}$给集合添上一个元素，即$n$本身。这个选择归功于冯·诺伊曼，第3章把它推广到所有序数。

集合$0, 1, 2, \dots$具有大多数集合没有的性质：$3$的每个元素也是$3$的子集，即$0 = \emptyset \subseteq 3$、$1 = \{0\} \subseteq 3$和$2 = \{0, 1\} \subseteq 3$。

## 传递集

::: definition def:zrel-transitive (传递集)
集合$x$是**传递集**，如果属于$x$的元素的元素都属于$x$：若$z \in y$且$y \in x$，则$z \in x$。
:::

::: lean def:zrel-transitive
:::

这个名字来源于关系 $\in$：在传递集的元素上，$z \in y \in x$给出 $z \in x$，这是 F1 传递性的弱形式（@def:transitive）。还有两种定义形式很有用。一个集合 $x$是传递的，当且仅当 $x$的每一个元素都是 $x$的子集，当且仅当 $\bigcup x \subseteq x$。两者都再次说明：$x$的元素的元素都在 $x$中。

在第一章的成员图中，如果集合外没有箭头指向它，这个集合就是传递的：如果$z \in y$，并且$y$在该集合中，那么$z$也在该集合中。@fig:zrel-transitive展示了每种类型的一个集合。

::: figure fig:zrel-transitive {fig=f3-zrel-transitive width=0.9}
隶属箭头：从$u$到$v$的箭头表示$u \in v$。左：集合$3 = \{0, 1, 2\}$及其元素之间的所有箭头。每个箭头都从框内起始，因此$3$是传递的。右：集合$y = \{1, \{1\}\}$。其元素$1 = \{0\}$含元素$0$，而该元素不在$y$中，因此有一个箭头从外部进入，$y$不是传递的。
:::

::: example ex:zrel-transitive-sets (是否传递)
1. $\emptyset$是传递的：它没有元素，因此该条件成立。
2. $\{\emptyset\}$和$\{\emptyset, \{\emptyset\}\}$是传递的，逐一检验每个元素即可看出。
3. $\{\{\emptyset\}\}$不是传递的：$\emptyset \in \{\emptyset\} \in \{\{\emptyset\}\}$，但$\emptyset \notin \{\{\emptyset\}\}$。
4. $\{\emptyset, \{\{\emptyset\}\}\}$不是传递的，因为它的元素$\{\{\emptyset\}\}$包含元素$\{\emptyset\}$，而该元素缺失。
:::

后继保持这一性质。若$x$是传递的且$z \in y \in S(x)$，则$y \in x$或$y = x$。在第一种情况下$z \in x$，因为$x$是传递的；在第二种情况下$z \in x$直接成立。两种情形下都得到$z \in x \subseteq S(x)$。因此$S(x)$是传递的。

## 自然数的集合

自然数$0, 1, 2, \dots$是从$\emptyset$出发反复取$S$得到的集合。为了把它们放在同一个集合里，我们使用第1.5节的归纳集（@def:zfc-inductive）：包含$\emptyset$且对$S$封闭的集合。无穷公理说明这样的集合存在。任何归纳集都包含所有自然数，还可以包含别的集合。自然数就是每一个归纳集中都有的那些集合。

::: definition def:zrel-omega (集合 ω)
集合$\omega$是所有归纳集的交集：
$$ \omega = \{x \in I : x \in J \text{ for each inductive set } J\} , $$
其中$I$是任意归纳集。其元素是**冯·诺依曼自然数**，或称自然数。
:::

::: lean def:zrel-omega
:::

这个集合不依赖于$I$：对于两个归纳集$I$和$I'$，两种版本都是处于每一个归纳集中的$x$的集合。@fig:zrel-omega-inductive展示了这一思想。每个归纳集包含链$0, 1, 2, \dots$，或许还包含更多内容，而它们共同拥有的部分就是这条链。

::: figure fig:zrel-omega-inductive {fig=f3-zrel-omega-inductive width=0.9}
三个归纳集$I_1$、$I_2$和$I_3$。每个集合都包含链$0, 1, 2, \dots$以及一些其他集合，以灰色表示。所有集合重叠的阴影条带中仅包含链。所有归纳集的交集是$\omega$。
:::

关于$\omega$，我们需要两个事实。第一，$\omega$是归纳集。集合$\emptyset$在每个归纳集中，所以$\emptyset \in \omega$。如果$n \in \omega$，那么$n$在每个归纳集$J$中，所以对每个$J$都有$S(n) \in J$，从而$S(n) \in \omega$。第二，根据定义，对每个归纳集$J$都有$\omega \subseteq J$。所以$\omega$是最小的归纳集。第二个事实其实就是归纳原理，第2.5节把它作为定理陈述。

::: proposition prop:zrel-nat-transitive (自然数是传递的。)
每一个自然数都是一个传递集，且$\omega$是一个传递集。
:::

::: proof
设 $T = \{n \in \omega : n \text{ is transitive}\}$。则 $0 = \emptyset \in T$，若 $n \in T$，则 $S(n)$是传递的，如上所示，所以 $S(n) \in T$。因此 $T$是归纳的，且 $\omega \subseteq T$。所以 $T = \omega$，且每个自然数都是传递的。

对于$\omega$，设$U = \{n \in \omega : n \subseteq \omega\}$。则$\emptyset \in U$。若$n \in U$，则$n \subseteq \omega$和$n \in \omega$，所以$S(n) = n \cup \{n\} \subseteq \omega$，且$S(n) \in U$。因此$U$是归纳的，且$U = \omega$。$\omega$的每一个元素都是$\omega$的子集，所以$\omega$是传递的。
:::

::: lean prop:zrel-nat-transitive
:::

每个自然数的元素都是自然数。在第2.6节中，我们证明$n$的元素恰好是小于$n$的自然数。

## 自然数作为编码

每个自然数都是遗传有限的，因此按第1.7节的意义有编码。后继是在原有集合上再加一个元素$n$，它的编码是$c(n)$，所以
$$ c(S(n)) = c(n) + 2^{c(n)} . $$
$0, 1, 2, 3, 4$的编码是$0$、$1$、$3$、$11$和$2059$，而$5$的编码是$2059 + 2^{2059}$，这是一个有620位的数。

::: algorithm alg:zrel-nat (自然数 n 作为编码)
1. 设$c = 0$，即$\emptyset$的代码
2. 重复$n$次：把$c$的第$c$位设为1，也就是加上$2^c$
3. 返回 $c$
:::

```go file=examples/F3/hfset/hfset.go region=nat
c := new(big.Int) // the code of 0 = ∅
for i := 0; i < n; i++ {
    pos := int(c.Int64()) // the code of i, a bit position
    c.SetBit(c, pos, 1)   // i ∪ {i}: add 2^code(i)
}
return c
```

测验检查当$n \le 4$时，$n + 1$的编码是否为$c(n) + 2^{c(n)}$，并检查$n$的元素是否解码为$0, \dots, n - 1$。测验还检查$0$到$3$的编码能通过测试`Transitive`，而$\{\{\emptyset\}\}$的编码2不能通过。

::: check chk:zrel-von-neumann
1. 只用花括号和$\emptyset$写出$3$，并检查它有三个元素。
2. $\{\emptyset, \{\emptyset\}, \{\{\emptyset\}\}\}$是否是传递的？它是一个自然数吗？
3. 证明对每个自然数$n$成立$\bigcup S(n) = n$。
:::
