---
title: m-度
---

一个归约定量比较两个集合的难度。能相互归约的集合难度相同，我们把它们归为一类。

::: definition def:tdeg-m-degree (m-度)
集合$A, B \subseteq \mathbb{N}$若满足$A \le_m B$且$B \le_m A$，则称它们是 *m-等价*的，记作$A \equiv_m B$。集合$A$的**m-度**是类$\deg_m(A) = \{ B : B \equiv_m A \}$。若$A \le_m B$，我们记$\deg_m(A) \le \deg_m(B)$。同样地，$\le_1$给出$A \equiv_1 B$和$1$-度。
:::

::: lean def:tdeg-m-degree
:::

由@prop:rice-transitive可知，$\equiv_m$是自反的且传递的，又因其形式而对称，所以它是等价关系。这个序是良定义的：若$A \equiv_m A'$、$B \equiv_m B'$且$A \le_m B$，则$A' \le_m A \le_m B \le_m B'$。例如，由@prop:rice-k-k0得$K \equiv_1 K_0$，因此$\deg_m(K) = \deg_m(K_0)$。

$A$与$B$的并是$A \oplus B = \{ 2x : x \in A \} \cup \{ 2x + 1 : x \in B \}$。它在偶数上放置$A$的副本，在奇数上放置$B$的副本。

::: proposition prop:tdeg-m-order (m-度的序)
1. 关系$\le$是m度上的偏序。
2. $\deg_m(A \oplus B)$是$\deg_m(A)$和$\deg_m(B)$的上确界。
3. $\deg_m(\emptyset) = \{ \emptyset \}$和$\deg_m(\mathbb{N}) = \{ \mathbb{N} \}$。如果$A$是可判定的且$B \ne \emptyset, \mathbb{N}$，那么$A \le_m B$。
4. 一个与递归可枚举集m等价的集合也是递归可枚举的。在递归可枚举集的m-度中，$\deg_m(K)$是最大的。
:::

::: proof
1. 自反性和传递性来自@prop:rice-transitive。如果$\deg_m(A) \le \deg_m(B) \le \deg_m(A)$，那么$A \equiv_m B$，所以两个度相等。
2. 映射$x \mapsto 2x$和$x \mapsto 2x + 1$分别把$A$和$B$归约到$A \oplus B$。设$f$把$A$归约到$C$，$g$把$B$归约到$C$。令$h(2x) = f(x)$和$h(2x + 1) = g(x)$。则$h$是全函数且可计算，并且$h$把$A \oplus B$归约到$C$。
3. 若$f$将$B$化为$\emptyset$，则$x \in B \iff f(x) \in \emptyset$，因此$B = \emptyset$。$\mathbb{N}$的情况相同。现在设$b \in B$和$c \notin B$。映射$f(x) = b$对$x \in A$，映射$f(x) = c$对$x \notin A$是可计算的，因为$A$是可判定的，且它将$A$归约至$B$。
4. 第一个断言是 @prop:cenum-union。每一个可枚举集都由 @exr:rice-k-complete$\le_1 K$，且 $K$是可枚举的（@prop:cenum-k-ce）。
:::

::: lean prop:tdeg-m-order
:::

所以可判定集的m-度是$\{ \emptyset \}$、$\{ \mathbb{N} \}$，以及其余所有集合共同构成的一个度；这个度位于除前两个之外的所有度之下。@fig:tdeg-m-degrees画出了部分度的示意图。$K$与$\overline{K}$不可比较。若$K \le_m \overline{K}$，则由@prop:rice-transitive得$\overline{K} \le_m K$，于是由@prop:cenum-union可知$\overline{K}$是可枚举集，这与@prop:cenum-k-ce矛盾。$\overline{K} \le_m K$的情形相同。

::: figure fig:tdeg-m-degrees {fig=f5-tdeg-m-degrees width=0.85}
一些m-度，当$A \le_m B$时，从$\deg_m(A)$向$\deg_m(B)$画箭头。由传递性可推出的箭头省略。$\emptyset$和$\mathbb{N}$的度位于底部，且互不可比较。偶数代表其他可判定集。$K$和$\overline{K}$不可比较，$K \oplus \overline{K}$是它们的上确界，而$\mathrm{Tot}$由@thm:ahier-tot位于它们之上。
:::

::: check chk:tdeg-m-degrees
1. $\{ 0 \}$是否与偶数集合m-等价？
2. $K \oplus \overline{K}$是递归可枚举的吗？
3. 为什么@prop:tdeg-m-order的第3部分需要$B \ne \emptyset, \mathbb{N}$？
:::
