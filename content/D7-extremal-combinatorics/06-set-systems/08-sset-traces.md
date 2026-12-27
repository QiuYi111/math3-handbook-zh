---
title: 迹与立方体的棱
---

平移$S_{ij}$保持每个集合的大小不变。本节使用一种更简单的压缩，即删除元素。由此得到一个关于迹的定理和一个关于立方体棱的定理。

## 被打碎的集合

族$\mathcal{F}$在集合$T$上的迹是指族$\{ F \cap T : F \in \mathcal{F} \}$。它表示透过窗口$T$能看到族$\mathcal{F}$的多少。

::: definition def:sset-shattered (被打碎的集合)
一家$\mathcal{F}$*破坏*一个有限集合$T$，如果它在$T$上的迹包含$2^{\lvert T \rvert}$的所有子集$T$。那么$T$是$\mathcal{F}$的*被破坏集合*。
:::

每个非空族都能破碎$\emptyset$。如果$\mathcal{F}$能破碎$T$，那么它也能破碎$T$的每个子集。成员少于$2^d$个的族不能破碎任何有$d$个元素的集合。那么，成员至少要达到多少个，才能保证某个集合被破碎？

::: definition def:sset-down-shift (下移)
设$\mathcal{F}$是$[n]$的子集族，$x \in [n]$。*下移*$D_x(\mathcal{F})$是这样得到的族：对每个满足$A \in \mathcal{F}$和$x \in A$的$A \setminus \{x\} \notin \mathcal{F}$，把它替换为$A \setminus \{x\}$。
:::

::: lemma lem:sset-down-shift
设$\mathcal{F}$是$[n]$和$x \in [n]$的子集族。

1. $\lvert D_x(\mathcal{F}) \rvert = \lvert \mathcal{F} \rvert$.
2. 如果$D_x(\mathcal{F})$能破碎集合$T$，那么$\mathcal{F}$也能破碎$T$。
3. 满足$y \notin A$且两个集合都在族中的无序对$\{A, A \cup \{y\}\}$的个数，对$D_x(\mathcal{F})$来说不小于对$\mathcal{F}$来说的个数。
:::

::: proof
对不含$x$的集合$B$，把$B$和$B \cup \{x\}$称为一对。下移不改变每一对中成员的个数。如果一对中只剩一个成员，它就变成$B$。这证明了第1部分。

*第2部分。* 若$x \notin T$，一对中的两个集合在$T$上迹相同，所以两个族的迹相同。设$x \in T$，并设$U \subseteq T$，其中$x \in U$。存在集合$A \in D_x(\mathcal{F})$，满足$A \cap T = U$。它包含$x$，所以它所在的一对中的两个集合都属于$\mathcal{F}$。它们的迹分别为$U$和$U \setminus \{x\}$。每个$T$的子集都具有这两种形式之一，所以$\mathcal{F}$粉碎$T$。

*第3部分。* 具有$y = x$的配对就是一对中的两个成员，它们的数量不变。现在固定$y \ne x$以及不含$x$和$y$的集合$B$。设$c$是$B$所在的一对中的成员数，$c'$是$B \cup \{y\}$所在的一对中的成员数。在这两对之间，含元素$y$的配对最多有两个。族$\mathcal{F}$中这样的配对至多有$\min(c, c')$个。族$D_x(\mathcal{F})$中恰好有$\min(c, c')$个，因为每一对中不含$x$的集合排在前面。
:::

只要族发生变化，就不断应用下移$D_1, \dots, D_n$。每次变化都会使成员大小之和变小，所以过程会停止。最后，对所有的$x \in A \in \mathcal{F}$都有$A \setminus \{x\} \in \mathcal{F}$。因此最终的族是$\mathcal{P}([n])$的下集：它包含一个集合，就包含该集合的所有子集。下集能破碎它包含的每个集合。

::: theorem thm:sset-sauer-shelah (萨乌尔；谢拉赫；瓦普尼克和切文尼克斯)
设$\mathcal{F}$是$[n]$的子集族。那么$\mathcal{F}$至少能破碎$\lvert \mathcal{F} \rvert$个集合。所以如果$0 \le d \le n$且
$$ \lvert \mathcal{F} \rvert > \sum_{i=0}^{d-1} \binom{n}{i} , $$ {#eq:sset-sauer}
那么$\mathcal{F}$能破碎一个含$d$个元素的集合。@eq:sset-sauer中的界是最优的。
:::

::: proof
设$\mathcal{D}$是下移后的最终族。它有$\lvert \mathcal{F} \rvert$个成员，并且能破碎它的所有成员。由@lem:sset-down-shift的第2部分，$\mathcal{F}$也能破碎它们。这就是第一个结论。

@eq:sset-sauer中的和是$[n]$中元素个数少于$d$的子集的个数。所以某个被破碎的集合至少有$d$个元素，其含$d$个元素的子集都被破碎。所有元素个数少于$d$的集合构成的族不能破碎任何含$d$个元素的集合$T$，因为$T$不在$T$上的迹中。所以这个界不能更小。
:::

这是Sauer–Shelah引理。被破碎的集合的最大大小称为族的*Vapnik–Chervonenkis维数*。

::: example ex:sset-twelve (一个四元素集合的十二个子集)
任取$[4]$的12个子集。因为$1 + 4 = 5 < 12$，所以有一对被破碎。因为$1 + 4 + 6 = 11 < 12$，所以有一个三元组被破碎：这三个元素的所有8个子集都作为迹出现。只有11个子集时这可以不成立，例如所有元素个数至多为2的集合构成的族。少于16个集合的族不能破碎$[4]$。
:::

## 一个顶点集合内的边

$n$维立方体是以$[n]$的子集为顶点的图，两个集合只差一个元素时就连边。它的度数是$n$。对顶点集$\mathcal{A}$，设$e(\mathcal{A})$是两端都在$\mathcal{A}$中的边数。给定顶点数时，$e(\mathcal{A})$最大能是多少？由@lem:sset-down-shift的第3部分，只需考虑下集。@fig:sset-cube展示了一步过程。

::: figure fig:sset-cube {fig=d7-sset-cube width=1}
3维立方体中的下移。顶点是$\{1, 2, 3\}$的子集，元素3指向上方。(a) 集合$\emptyset, 3, 12, 13, 23$内部有3条边，画成粗线。(b) 进行$D_3$后，集合变成$\emptyset, 1, 2, 3, 12$，内部有5条边。顶点$13$和$23$向下移动了。顶点$3$不动，因为$\emptyset$在集合中。
:::

::: theorem thm:sset-edge-isoperimetry (一个集合内的边)
设$n \ge 1$，设$\mathcal{A}$是$n$维立方体的非空顶点集。那么
$$ e(\mathcal{A}) \le \tfrac{1}{2} \lvert \mathcal{A} \rvert \log_2 \lvert \mathcal{A} \rvert . $$ {#eq:sset-edges}
:::

::: proof
我们对 $n$ 进行归纳。对于 $n = 1$，大小为 1 和 2 的情形分别得到 $0 \le 0$ 和 $1 \le 1$。设 $n \ge 2$。设 $\mathcal{A}_0$ 为 $\mathcal{A}$ 中去掉 $n$ 的集合，$\mathcal{A}_1$ 为 $\mathcal{A}$ 中包含 $n$ 的集合。两者均位于维度为 $n - 1$ 的立方体内。设 $a$ 和 $b$ 分别为它们的大小，且设 $a \ge b$。另一种情形只需交换名称即可。$\mathcal{A}_1$ 的每个顶点在 $\mathcal{A}_0$ 中至多有一个邻接点，所以
$$ e(\mathcal{A}) \le e(\mathcal{A}_0) + e(\mathcal{A}_1) + b \le \tfrac{1}{2} a \log_2 a + \tfrac{1}{2} b \log_2 b + b . $$
这里$b \log_2 b$在$b = 0$时取0。只需证明
$$ g(b) = (a + b) \log_2 (a + b) - a \log_2 a - b \log_2 b - 2b \ge 0 \quad \text{for } 0 \le b \le a . $$ {#eq:sset-entropy}
我们有$g(0) = 0$和$g(a) = 2a (1 + \log_2 a) - 2a \log_2 a - 2a = 0$。函数$g$是连续的，且对于$0 < b < a$，其二阶导数为$\frac{1}{\ln 2} \left( \frac{1}{a+b} - \frac{1}{b} \right) < 0$。所以$g$是凹的，并在其两个零点之间非负。
:::

如果$\lvert \mathcal{A} \rvert = 2^r$，界是$r 2^{r-1}$。这是$r$维立方体的边数，所以$r$维子立方体能达到这个界。对@fig:sset-cube中的5个顶点，界是$\frac{5}{2} \log_2 5 \approx 5.8$，所以边数最多是5。

各顶点的度数给出了离开$\mathcal{A}$的边数的界。度数之和是$n \lvert \mathcal{A} \rvert$，内部每条边被算两次。所以连接$\mathcal{A}$与其补集的边数是
$$ n \lvert \mathcal{A} \rvert - 2 e(\mathcal{A}) \ge \lvert \mathcal{A} \rvert \, (n - \log_2 \lvert \mathcal{A} \rvert) . $$ {#eq:sset-edge-boundary}
对于占全部顶点一半的情形，界是$2^{n-1}$，即一个方向上的边数。

顶点也有上界。设$N(\mathcal{A})$由$\mathcal{A}$及其所有邻点组成。

::: theorem thm:sset-harper (Harper的结果，未给出证明)
设 $0 \le r < n$，设 $\mathcal{A}$是 $n$-立方体的顶点集合，且包含至少 $\sum_{i=0}^{r} \binom{n}{i}$个元素。则 $N(\mathcal{A})$至少有 $\sum_{i=0}^{r+1} \binom{n}{i}$个元素。
:::

所有至多包含$r$个元素的集合族说明了这一点是最优的。L. H. Harper 证明了对所有规模成立的一个更强形式 [@harper1966]。

::: check chk:sset-traces
1. 家族 $\{\emptyset, 1, 12, 123\}$ 能够破碎哪些集合？将其数量与成员数量进行比较。
2. 有多少个$[10]$的子集能构成一个包含3个元素的破碎集？
3. @eq:sset-edges对6个顶点的集合说了什么？在3维立方体中找出6个顶点，它们之间有7条边。
:::
