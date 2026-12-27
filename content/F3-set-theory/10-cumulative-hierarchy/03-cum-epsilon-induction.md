---
title: ∈-归纳与∈-递归
---

对$\omega$进行归纳，可以从较小的数的情况出发，证明每个自然数都满足某个命题。基础公理给出了对所有集合同样的原理：用$\in$代替$<$。

::: theorem thm:cum-epsilon-induction (∈-归纳)
设$\varphi(x)$为一个公式，可能带有参数。假设对每个集合$x$，若对每个$y \in x$，$\varphi(y)$成立，则$\varphi(x)$成立。那么对每个集合$x$，$\varphi(x)$成立。
:::

::: proof
假设$\varphi(x)$对某个$x$不成立。在使$\varphi$不成立的集合中，按@thm:cum-foundation-hierarchy及序数的良序性，选取秩最小的一个，记为$x$。由@prop:cum-rank-properties可知，每个$y \in x$的秩都更小，因此$\varphi(y)$成立。由假设可知$\varphi(x)$成立，矛盾。
:::

::: lean thm:cum-epsilon-induction
:::

这个原理就是**∈-归纳法**。也可以用传递闭包代替秩来证明：把使$\varphi$不成立的、属于$\operatorname{TC}(\{x\})$的成员组成一个集合，对它应用基础公理。以下是第一个应用。

::: example ex:cum-no-cycles (没有成员循环)
没有集合$x$具有$x \in x$。让$\varphi(x)$说$x \notin x$。假设对于每个$y \in x$，$\varphi(y)$成立。如果$x \in x$，则$y = x$是$x$中的一个元素，且具有$y \in y$，这与$\varphi(y)$矛盾。因此$\varphi(x)$成立，且由@thm:cum-epsilon-induction可知，对所有集合，$\varphi$都成立。同样的论证，若$\varphi(x)$说“不存在具有$y$的$x \in y \in x$”，可排除长度为2的循环。@thm:zfc-no-self-member曾直接从基础公理证明了第一个事实。
:::

递归和第四章一样，源自归纳法。类$V$上的关系$\in$是良基的（@prop:tfr-epsilon-well-founded），并且任一集合的成员也构成一个集合。所以@thm:tfr-recursion-wf适用于它。

∈-递归。设$G$是定义在$V$上的类函数。则存在唯一一个定义在$V$上的类函数$F$，使得
$$
F(x) = G(F \restriction x) \quad \text{for each set } x ,
$$ {#eq:cum-epsilon-recursion}
其中$F \restriction x = \{(y, F(y)) : y \in x\}$。存在性和唯一性都由@thm:tfr-recursion-wf对关系$\in$得出，唯一性也可由$\in$-归纳法得出。

秩就是这样的一个递归。由@prop:cum-rank-properties第3点可知，秩满足@eq:cum-epsilon-recursion，其中$G(f) = \sup\{f(y) + 1 : y \in \operatorname{dom} f\}$。有些书把这个式子当作秩的定义，于是@prop:cum-rank-properties第1点就成了定理。传递闭包也是一种递归：
$$
\operatorname{TC}(x) = x \cup \bigcup \{\operatorname{TC}(y) : y \in x\} .
$$ {#eq:cum-tc-recursion}
两边都是包含$x$的传递集，并且都包含于每一个包含$x$的传递集。所以它们相等；而第10.2节的检验正是在$16384$以下的编码上验证@eq:cum-tc-recursion。@thm:tfr-mostowski的莫斯托夫斯基坍缩$\pi(x) = \{\pi(y) : y \mathrel{R} x\}$是良基关系$R$上同类的递归。

::: check chk:cum-epsilon-induction
1. 设$\varphi(x)$表示$x$属于某个阶段$V_\alpha$。证明$\varphi$满足@thm:cum-epsilon-induction的前提，而不用基础公理。这一步用到了哪条公理？
2. 用$\in$-递归定义函数$F$：当$F(x) = 0$时，$x = \emptyset$；否则$F(x) = \sup\{F(y) : y \in x\} + 1$。$F$是秩吗？
:::
