---
title: 可定义集合
---

含自由变量的公式谈论元素。在固定的结构中，它挑出使该公式为真的那些元组。本节研究这样得到的集合。本章中$\mathcal{L}$是一个一阶语言，写成$\varphi(x_1, \dots, x_n)$的公式，其自由变量在$x_1, \dots, x_n$之中。

## 定义

::: definition def:dfn-definable (可定义集合)
设$\mathfrak{A}$为一个$\mathcal{L}$-结构，$n \geq 1$和$B \subseteq A$。当存在公式$\varphi(x_1, \dots, x_n, y_1, \dots, y_m)$和元素$b_1, \dots, b_m \in B$使得以下成立时，称集合$X \subseteq A^n$在$\mathfrak{A}$中是**可定义的**（参数取自$B$）
$$
X = \{ (a_1, \dots, a_n) \in A^n : \mathfrak{A} \models \varphi[a_1, \dots, a_n, b_1, \dots, b_m] \} .
$$
$b_j$是*参数*。若$m = 0$时上述条件成立，则称集合$X$是*无参数可定义*的。此时用$\varphi(\mathfrak{A})$表示$X$。若集合$\{a\}$可定义，则元素$a$可定义。
:::

::: lean def:dfn-definable
:::

以$A$自身的元素为参数时，每个有限集都可定义：以$b_1, \dots, b_k$为参数的公式$x = y_1 \vee \dots \vee x = y_k$定义了$\{b_1, \dots, b_k\}$。所以有趣的问题是：哪些集合不用参数可定义，或者只需少量参数就可定义。

可定义集合对连接词和量词所表达的集合运算封闭。若$\varphi$定义$X$，$\psi$定义$Y$，则$\neg \varphi$定义$A^n \setminus X$，$(\varphi \wedge \psi)$定义$X \cap Y$，$(\varphi \vee \psi)$定义$X \cup Y$。若$\varphi(x_1, \dots, x_{n + 1})$定义$X \subseteq A^{n + 1}$，则$\exists x_{n + 1} \, \varphi$定义$X$在前$n$个坐标上的投影。

## 例子

::: example ex:dfn-n-order (带序的自然数的可定义集合)
设$\mathfrak{A} = (\mathbb{N}, <)$。公式$\delta_0(x) = \neg \exists y \, (y < x)$定义$\{0\}$。公式
$$
\operatorname{succ}(x, y) = (x < y \wedge \neg \exists z \, (x < z \wedge z < y))
$$
定义数对的集合$(n, n + 1)$。令$\delta_{k + 1}(x) = \exists y \, (\delta_k(y) \wedge \operatorname{succ}(y, x))$。对$k$归纳，$\delta_k$定义$\{k\}$。所以每个数都可无参数定义，$\mathbb{N}$的每个有限子集及其补集也是。

但大多数$\mathbb{N}$的子集是不可定义的。语言$\{<\}$是可数的，因此公式有可数多个，如@lem:henk-formulas-countable所示。即使使用参数，可定义的$\mathbb{N}$的子集也是可数的，因为参数的选择也是可数的。集合$\mathcal{P}(\mathbb{N})$是不可数的（@cor:card-power-nat-uncountable）。
:::

::: example ex:dfn-z-plus (带加法的整数)
设 $\mathfrak{A} = (\mathbb{Z}, +)$。公式 $x + x = x$定义了 $\{0\}$。公式 $\exists y \, (x = y + y)$定义了偶数集合。公式 $\exists y \, (x = y + y + y)$，其中和读作 $(y + y) + y$，定义了 $3$的倍数。
:::

::: example ex:dfn-reals (实数域)
设 $\mathfrak{A} = (\mathbb{R}, +, \cdot, 0, 1)$。该序可无参数定义：
$$
x \leq y \quad \text{if and only if} \quad \mathfrak{A} \models \exists z \, (y = x + z \cdot z) [x, y] ,
$$
因为这些数$y - x \geq 0$恰好是平方数。因此，我们可以将$\leq$和$<$作为实数域中公式的缩写。在平面中，闭单位圆盘由$\exists z \, (x \cdot x + y \cdot y + z \cdot z = 1)$定义，抛物线由$y = x \cdot x$定义，对角线以下的半平面由$y \leq x$定义。@fig:dfn-definable-sets展示了这三个集合。
:::

::: figure fig:dfn-definable-sets {fig=f2-dfn-definable-sets width=0.95}
在实数域中不用参数即可定义的$\mathbb{R}^2$的三个子集。左：闭单位圆盘，由$\exists z \, (x \cdot x + y \cdot y + z \cdot z = 1)$定义。中：抛物线$y = x \cdot x$。右：半平面$y \leq x$，由$\exists z \, (x = y + z \cdot z)$定义。每个公式只使用符号$+$、$\cdot$、$0$和$1$。
:::

## 自同构

我们如何证明一个集合是不可定义的？公式有无穷多个，我们无法逐一尝试。结构提供了一种工具。$\mathfrak{A}$的*自同构*是从$\mathfrak{A}$到$\mathfrak{A}$上的同构，其意义见@def:fol-isomorphism。

::: theorem thm:dfn-automorphism (自同构保持可定义集合)
设$\pi$是$\mathfrak{A}$的自同构，且$X \subseteq A^n$可由$B$中的参数定义，其中对每个$b \in B$都有$\pi(b) = b$。那么对所有$a_1, \dots, a_n \in A$，
$$
(a_1, \dots, a_n) \in X \quad \text{if and only if} \quad (\pi(a_1), \dots, \pi(a_n)) \in X .
$$
所以$\pi$把$X$映到$X$上。
:::

::: proof
设$\varphi(x_1, \dots, x_n, y_1, \dots, y_m)$和$b_1, \dots, b_m \in B$定义$X$。设$s$是一个指派，满足$s(x_i) = a_i$且$s(y_j) = b_j$。由@thm:fol-isomorphism-invariance，$\mathfrak{A} \models \varphi[s]$当且仅当$\mathfrak{A} \models \varphi[\pi \circ s]$。指派$\pi \circ s$把$x_i$映到$\pi(a_i)$，把$y_j$映到$\pi(b_j) = b_j$。所以$(a_1, \dots, a_n) \in X$恰好当$(\pi(a_1), \dots, \pi(a_n)) \in X$。于是$\pi(X) \subseteq X$，并且每个$c \in X$都是$\pi(a)$，其中$a = \pi^{-1}(c)$由同样的等价关系属于$X$。所以$\pi(X) = X$。
:::

::: lean thm:dfn-automorphism
:::

::: example ex:dfn-n-in-z (整数中的自然数)
在$(\mathbb{Z}, +)$中，映射$\pi(x) = -x$是双射，且$\pi(x + y) = -x - y = \pi(x) + \pi(y)$。因此$\pi$是自同构。它将$1 \in \mathbb{N}$映射到$-1 \notin \mathbb{N}$。由@thm:dfn-automorphism可知，$\mathbb{N}$在$(\mathbb{Z}, +)$中无法不带参数地定义。@fig:dfn-automorphism展示了该映射。同样地，除$0$外，$(\mathbb{Z}, +)$中没有任何元素是可定义的。
:::

::: figure fig:dfn-automorphism {fig=f2-dfn-automorphism width=0.9}
$x \mapsto -x$是$(\mathbb{Z}, +)$的自同构。它保持$0$不变，并交换$n$与$-n$。用实心点画出的集合$\mathbb{N}$不被映到自身，所以没有不含参数的公式能定义它。偶数集合被映到自身，这是必然的，因为$\exists y \, (x = y + y)$定义了它。
:::

::: example ex:dfn-q-order (有理数及其顺序)
在$(\mathbb{Q}, <)$中，对每个$a, b \in \mathbb{Q}$，映射$x \mapsto x + (b - a)$是一个自同构，把$a$映到$b$。不用参数定义的集合$X \subseteq \mathbb{Q}$只要包含$a$，就包含$b$。所以$X = \emptyset$或$X = \mathbb{Q}$。加入一个参数$c$后，会出现更多集合，例如$\{c\}$，以及满足$x < c$的$x$构成的区间。@sec:dfn-quantifier-elimination找出了$\mathbb{Q}$的所有可定义子集。
:::

这种方法有局限。有的结构除恒等映射外没有别的自同构，例如$(\mathbb{N}, <)$，这时定理什么也说明不了。在$(\mathbb{N}, <)$中我们发现每个数都是可定义的，但这并不意味着每个子集都是可定义的。对这类结构，我们需要其他工具：@sec:dfn-ef-games中的博弈，以及@sec:dfn-quantifier-elimination中的量词消去。

::: check chk:dfn-definable
1. 给出一个公式，定义$(\mathbb{N}, <)$中的$\{1\}$，且不包含参数。
2. $\{0\}$在$(\mathbb{Z}, +)$中是否可无参数定义？$\{1\}$呢？
3. 设$\mathfrak{A}$是某个可数语言的结构，其论域$A$不可数。证明$A$中有一个元素不能不用参数定义。
:::
