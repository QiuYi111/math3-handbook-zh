---
title: 赖斯定理
---

@sec:rice-programs中的集合问的是程序计算的函数，而不是它的文本。这类集合有个名字，而**赖斯定理**说，除两个平凡的例子外，它们都不可判定。

::: definition def:rice-index-set (索引集)
集合$A \subseteq \mathbb{N}$是**索引集**，如果对所有$a$和$b$，$a \in A$和$\varphi_a = \varphi_b$蕴含$b \in A$。等价地，$A = \{ e : \varphi_e \in \mathcal{C} \}$，其中$\mathcal{C}$是单变量部分可计算函数的集合。若索引集是$\emptyset$或$\mathbb{N}$，则称它是*平凡的*。
:::

::: lean def:rice-index-set
:::

$\mathrm{Tot}$、$E$和$\{ e : \varphi_e(0) \downarrow \}$是索引集。至多有$10$条指令的程序集合不是：由填充引理（@prop:halt-padding），一个有$10$条指令的程序与一个有$11$条指令的程序计算同一函数。

::: theorem thm:rice-rice (赖斯定理)
一个索引集只有在平凡情况下才是可判定的。更准确地说，如果$A$是一个索引集且满足$\emptyset \ne A \ne \mathbb{N}$，则$K \le_1 A$或$K \le_1 \mathbb{N} \setminus A$。
:::

::: proof
设$u$为一个处处未定义函数的索引，例如程序$\mathrm{dec}(0, 1)$，于是$u = 22$。先假设$u \notin A$。由于$A \neq \emptyset$，存在$a \in A$。设$P_c$是这样一个双输入程序：在输入$(x, y)$时，它运行$\Phi(x, x)$，然后返回$\Phi(a, y)$；并设$h(x) = s^1_1(c, x)$。对每一个$y$，
$$ \varphi_{h(x)}(y) \simeq \begin{cases} \varphi_a(y) & \text{if } x \in K, \\ \text{undefined} & \text{if } x \notin K. \end{cases} $$
所以若$x \in K$，则$\varphi_{h(x)} = \varphi_a$；若$x \notin K$，则$\varphi_{h(x)} = \varphi_u$。由于$A$是满足$a \in A$和$u \notin A$的索引集，这就得到$x \in K \iff h(x) \in A$。函数$h$和$g$一样，是全函数、可计算且单射的，所以$K \le_1 A$。

若$u \in A$，则$u \notin \mathbb{N} \setminus A$。补集也是索引集；又因为$A \neq \mathbb{N}$，它不是空的。对补集应用第一种情况，得到$K \le_1 \mathbb{N} \setminus A$。

无论哪种情况，@prop:rice-transitive和@prop:rice-down都表明$A$不可判定，因为$K$不可判定。
:::

::: lean thm:rice-rice
:::

@fig:rice-rice画出这两个程序。该证明不依赖$A$的任何性质，仅使用一个内部索引和一个外部索引，因此一次性解决了函数的所有问题。无论$\varphi_e$是否是总函数、是否为常数、是否具有有限定义域、是否取值为$7$、是否为多项式，或是否等于某个给定函数：这些都无法从$e$中决定。

::: figure fig:rice-rice {fig=f5-rice-rice width=0.9}
赖斯定理证明中的程序$P_{h(x)}$，其中$u \notin A$，$a \in A$。它首先在$x$上运行$P_x$。若该次运行停机，$P_{h(x)}$继续计算$\varphi_a$，其中$a \in A$；若不停机，它什么也不计算，$P_u$也是如此。若能判定$A$，就可区分这两种情况。
:::

## 定理没有说什么

赖斯定理只涉及索引集。关于程序的程序文本或运行时间的问题，常常是可判定的。$P_e$是否至多有$10$条指令、是否使用寄存器$R_5$、是否在$100$步内对$0$停机，这些都可判定。前两个问题读程序，第三个问题把程序运行$100$步。

该定理也没有说每个非平凡索引集都恰好和$K$一样难。第八章表明$\mathrm{Tot}$更难，第十章把这类集合放进一个分层结构中。它也不适用于单个程序：对每个固定的$e$，问题“$e \in A$是否有答案”是可判定的，集合$\{ e \}$也是可判定的。不可判定性说的是一个问题的族。

Mathlib 把该定理对它的代码表述为`ComputablePred.rice`。它的形式`ComputablePred.rice₂`是：若可判定集$C$对代码相等（即计算同一函数）的代码不加区分，则它要么包含所有代码，要么一个也不包含。@exr:rice-lean在 Lean 中用到了它。

::: check chk:rice-theorem
1. $\{ e : \varphi_e(3) = 3 \}$可判定吗？$\{ e : P_e \text{ halts on } 3 \text{ within } 3 \text{ steps} \}$呢？
2. 在证明中，当$x \in K$且$a = 0$时，$P_{h(x)}$计算什么？
3. 设$A = \{ e : W_e \text{ is finite} \}$。证明的两种情况中，哪一种适用？
:::
