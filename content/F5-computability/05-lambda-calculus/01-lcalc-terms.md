---
title: 术语
---

λ-演算将规则$x \mapsto x^2 + 1$写作$\lambda x.\, x^2 + 1$，并将此类规则作为理论的研究对象。

::: definition def:lcalc-term (λ项)
固定一个无限变量集合 $x, y, z, x', \dots$。**λ项**由三条规则给出：

1. 每个变量$x$都是一个λ项；
2. 如果$M$和$N$是λ项，则应用$(M N)$也是λ项；
3. 如果$x$是变量且$M$是λ项，则抽象$(\lambda x.\, M)$也是λ项。

没有其他λ项。在本章中，“项”指λ项。
:::

::: lean def:lcalc-term
:::

应用 $M N$ 是将 $M$ 应用于 $N$ 所得的结果，而 $\lambda x.\, M$ 是将 $x$ 映射到 $M$ 的函数。应用向左结合，所以 $M N P$ 是 $((M N) P)$；$\lambda$ 的主体尽可能向右延伸，而 $\lambda x y.\, M$ 是 $\lambda x.\, \lambda y.\, M$。

一个项是一棵树，如@fig:lcalc-tree所示。我们用递归，在这棵树上定义定义在项上的函数。

## 自由变量与约束变量

$x$的出现被其上方最近的$\lambda x$所绑定，若没有则为自由。这是F1的绑定变量，其中$\lambda$是绑定者，代替了$\forall$。变量$x$是λ项$M$的**自由变量**，当$x$在$M$中有一个自由出现时成立。这些变量的集合记为$\operatorname{FV}(M)$。
$$ \operatorname{FV}(x) = \{ x \}, \qquad \operatorname{FV}(M N) = \operatorname{FV}(M) \cup \operatorname{FV}(N), \qquad \operatorname{FV}(\lambda x.\, M) = \operatorname{FV}(M) \setminus \{ x \}. $$ {#eq:lcalc-fv}
没有自由变量的项称为闭合项。在$x (\lambda x.\, x y)$中，第一个$x$是自由的，第二个是绑定的。

两个仅约束变量名称不同的项，称为**α-等价**，记作$M =_\alpha N$。确切地说，$=_\alpha$是包含$\lambda x.\, M =_\alpha \lambda y.\, M[y/x]$（其中$y$不在$M$中）的最小等价关系，且它对项构造规则封闭。从现在起，我们把α-等价的项视为相等。

::: figure fig:lcalc-tree {fig=f5-lcalc-tree width=1.0}
$c_2 = \lambda f x.\, f (f x)$的树（左）和$(\lambda x.\, x x)(\lambda y.\, y)$的树（右）。节点$@$表示一个应用，函数在左，参数在右。虚线弧把每个被约束的出现连接到其$\lambda$。叶节点下方的数字是它的德布鲁因索引。
:::

@fig:lcalc-tree中的数字完全省去了名称。把每个被约束的出现替换为其*德布鲁因索引*，即向上到达其约束者所经过的$\lambda$节点的个数。于是$\lambda x y.\, x$和$\lambda y z.\, y$都变成$\lambda\, \lambda\, 1$：两个项α-等价，当且仅当它们具有相同的索引树。

::: algorithm alg:lcalc-parse (读入一个项)
输入：一个字符串，如`\x y. x (y z)`（其中`\`表示$\lambda$），以及一个命名项表。输出：该项的树，其中约束变量用德布鲁因索引表示。

1. 把一个项读成原子列表，并从左向右应用。原子可以是名称、括号中的项，或是`\x1 ... xk.`后接一个延伸到所在括号末尾的项。
2. 保存当前位置周围被约束的名称列表，最内层在前。
3. 用名称在该列表中的位置替换该名称；若不在列表中，则用表中的项替换；否则用自由变量替换。
:::

`Parse`按照这些步骤进行，且`String`会打印出带有名称的树。

## 替换

把$\lambda x.\, M$应用于$N$，得到用$N$代替$x$后的$M$。这是对F2（@def:fol-term-substitution）的替换，有同样的危险。把$y$代入常数函数$\lambda y.\, x$中的$x$：朴素的答案$\lambda y.\, y$是恒等映射。自由变量$y$已被捕获，如同F2中的@fig:fol-capture所示。解决方法是先重命名约束变量。

把$M$中$x$的自由出现替换为$N$，得到的替换记作$M[N/x]$。它通过对$M$的递归来定义：
$$ x[N/x] = N, \quad y[N/x] = y, \quad (P Q)[N/x] = P[N/x]\, Q[N/x], \quad (\lambda y.\, P)[N/x] = \lambda y.\, P[N/x], $$ {#eq:lcalc-subst}
其中$y \ne x$；在最后一种情况下，通过重命名选取$y$，使它不在$\operatorname{FV}(N) \cup \{ x \}$中。于是$(\lambda y.\, x)[y/x] = \lambda y'.\, y$。使用德布鲁因索引时，无需重命名。

::: proposition prop:lcalc-substitution (替换引理) {lean="none: the proof is long and is left to a later pass"}
设 $x \ne y$ 和 $x \notin \operatorname{FV}(P)$。则
$$ M[N/x][P/y] = M[P/y]\, [\, N[P/y]/x \,]. $$
:::

::: proof
对$M$归纳。若$M = x$，两边都是$N[P/y]$。若$M = y$，两边都是$P$，因为$x \notin \operatorname{FV}(P)$。其他变量保持不变。应用的情形由归纳假设得到；将$z$重命名，使其避开$x$、$y$、$N$和$P$后，$M = \lambda z.\, Q$的情形也可由归纳假设得到。
:::

::: check chk:lcalc-terms
1. 在$\lambda x.\, x y \lambda z.\, z x$中加入所有括号，并给出其自由变量。
2. $\lambda x y.\, x y$、$\lambda y x.\, y x$和$\lambda x y.\, y x$中哪些是α等价的？
3. 计算 $(\lambda x.\, y x)[x z/y]$。
:::
