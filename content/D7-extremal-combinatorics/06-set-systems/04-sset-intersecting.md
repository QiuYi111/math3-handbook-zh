---
title: 相交族
---

**相交族**是满足对所有$S, T \in \mathcal{F}$都有$S \cap T \ne \emptyset$的族$\mathcal{F}$。我们也允许$S = T$，所以$\emptyset$永远不会是成员。如果成员的大小可以任意，那么对$[n]$的子集来说，最多的数量是$2^{n-1}$。这是 D4 中@prop:corr-kleitman-union的$k = 1$情形：$k$个相交族的并至多有$2^n - 2^{n-k}$个成员。@exr:sset-any-size要求给出这个情形的一个简短证明。

本节中所有成员的大小都是$k$。如果$n < 2k$，那么$[n]$中任意两个$k$-集都相交，而$\binom{[n]}{k}$是一个相交族。对于$n \ge 2k$，有一个简单的候选：固定一个元素$x$，取所有包含它的$k$-集。我们称这个族为$x$的*星*。它有$\binom{n-1}{k-1}$个成员。

::: theorem thm:sset-ekr (埃爾多斯、科和拉多)
设$k \ge 1$且$n \ge 2k$，设$\mathcal{F}$是$[n]$中由$k$-集组成的相交族。那么
$$ \lvert \mathcal{F} \rvert \le \binom{n-1}{k-1} . $$ {#eq:sset-ekr}
当$n > 2k$时，等号只在某个元素的星上成立。
:::

这就是**Erdős-Ko-Rado 定理**。G. O. H. Katona 用圆给出了一个证明，我们沿用这个证明。思路是：把$[n]$的元素放在一个圆上，只看元素相邻的那些$k$-集。在一个圆上，这类集合中至多有$k$个属于$\mathcal{F}$。然后对所有圆取平均，就得到这个界。对于等号成立的情形，我们通过交换两个相邻元素来改动圆。

## 圆上的弧

取一个圆，上面有$n$个位置。*弧*是连续的$k$个位置。当$n > k$时，弧共有$n$条，每个起始位置对应一条。

::: lemma lem:sset-circle
设$k \ge 1$且$n \ge 2k$，设$\mathcal{G}$是圆上的一个相交弧族，每条弧有$k$个位置，圆上共有$n$个位置。那么$\lvert \mathcal{G} \rvert \le k$。如果$n > 2k$且$\lvert \mathcal{G} \rvert = k$，那么$\mathcal{G}$由所有包含同一个位置$p$的弧组成。
:::

::: proof
设 $A \in \mathcal{G}$。我们将位置编号，使得 $A$ 的位置为 $1, \dots, k$。对于 $1 \le i \le k - 1$，设 $L_i$ 为终点位置为 $i$ 的弧，设 $R_i$ 为起点位置为 $i + 1$ 的弧。由于 $n \ge 2k$，每一个与 $A$ 相交且不是 $A$ 的弧都是上述这些弧之一。弧 $L_i$ 和 $R_i$ 共有 $2k \le n$ 个连续的位置，因此它们互不相交。因此，对于每个 $i$，至多有一个在 $\mathcal{G}$ 中。这得到 $\lvert \mathcal{G} \rvert \le 1 + (k - 1) = k$。

现在设 $n > 2k$ 和 $\lvert \mathcal{G} \rvert = k$。那么对于每个 $i$，$L_i$ 和 $R_i$ 中恰好有一个在 $\mathcal{G}$ 中。弧 $L_i$ 和 $R_{i+1}$ 位于从 $i - k + 1$ 到 $i + k + 1$ 的 $2k + 1 \le n$ 个位置上，且互不相交。因此 $L_i \in \mathcal{G}$ 推出 $R_{i+1} \notin \mathcal{G}$，进而推出 $L_{i+1} \in \mathcal{G}$。所以存在一个数 $p$，满足 $1 \le p \le k$，使得 $R_i \in \mathcal{G}$ 对于 $i < p$ 成立，且 $L_i \in \mathcal{G}$ 对于 $i \ge p$ 成立。这些弧的起始位置分别是 $2, \dots, p$ 和 $p - k + 1, \dots, 0$。结合 $A$，我们得到所有起始位置在 $p - k + 1$ 到 $p$ 之间的弧。这些就是包含 $p$ 的弧。
:::

@fig:sset-circle展示了针对$n = 8$和$k = 3$的证明中的配对。

::: figure fig:sset-circle {fig=d7-sset-circle width=1}
一个圆周上有$n = 8$个位置，还有长度各为$k = 3$的弧，它们用粗线画在圆外。(a) 弧$A$及其位置 1、2、3，以及与它相交的四条弧。它们组成两对互不相交的弧$L_1, R_1$和$L_2, R_2$，所以两两相交的弧最多有$1 + 2 = 3$条。(b) 三条达到上界的弧，它们恰好是包含位置 3 的所有弧。
:::

当$n = 2k$时，第二个结论不成立：弧$L_i$和$R_i$互为补弧，从每对互补的弧中任选一条即可。

## 定理的证明

::: proof {of=thm:sset-ekr}
*上界。* 一个*循环次序*是把$[n]$中的元素放到圆周上的一种方式，旋转视为相同。这样的循环次序有$(n-1)!$个。如果$k$-集$S$的元素占据相邻的位置，我们就说它是一条弧。这种情况出现在$k! \, (n-k)!$个循环次序中：$S$的元素按某种顺序排列，其余元素也按某种顺序排列。

我们数这样的配对：一个循环次序，以及$\mathcal{F}$中作为它的一条弧的成员。由@lem:sset-circle知，每个次序至多出现在$k$个配对中。所以
$$ \lvert \mathcal{F} \rvert \cdot k! \, (n-k)! \le k \cdot (n-1)! , $$ {#eq:sset-circle-count}
和 $\frac{k \, (n-1)!}{k! \, (n-k)!} = \binom{n-1}{k-1}$。

*等号情形。* 设$n > 2k$且$\lvert \mathcal{F} \rvert = \binom{n-1}{k-1}$。当$k = 1$时，该族只有一个成员，这就是一个星形族。设$k \ge 2$。现在@eq:sset-circle-count取等号，所以在每个循环次序中，恰好有$k$条弧属于$\mathcal{F}$。由引理，这些弧就是包含同一元素的那些弧。我们称这个元素为该次序的*中心*。它是唯一的，因为包含$p$的弧只在位置$p$处有公共点。

*中心不变。* 取一个循环次序，把它的位置按模$n$编号为$0, 1, \dots, n - 1$，使中心$x$位于位置 0。设$T_s$为起点是位置$s$的弧。于是$T_s \in \mathcal{F}$恰好当$-k + 1 \le s \le 0$时成立。交换位置$i$和$i + 1$上的元素，其中$1 \le i \le n - 2$。我们断言$x$也是新次序的中心。

只有两条弧变成了别的集合：$T_{i-k+1}$终点在位置$i$，$T_{i+1}$起点在位置$i + 1$。第一条只当$i \le k - 1$时才包含位置 0。第二条只当$i + k \ge n$时才包含位置 0。由于$k - 1 < n - k$，两者至多有一个包含$x$。如果都不包含，那么包含$x$的$k$条弧和原来相同，所以$x$仍是中心。

否则，不妨设$i \le k - 1$，因为另一种情形是它的镜像。于是包含$x$的弧中有$k - 1$条仍是$\mathcal{F}$的成员。不包含$x$的弧，除$T_{i+1}$外，作为集合都不变，且不在$\mathcal{F}$中。所以新次序中又多了一条弧属于$\mathcal{F}$，它是$T_{i-k+1}$或$T_{i+1}$。如果它是$T_{i-k+1}$，那么$x$是中心。假设它是$T_{i+1}$。由引理，$\mathcal{F}$中$k \ge 2$条弧的起点两两相邻，所以$i$或$i + 2$是其中一个起点。但$1 \le i$且$i + 2 \le k + 1 \le n - k$，而除$i + 1$外的所有起点（模$n$）都在$n - k + 1$到$n$之间。矛盾。

*结尾。* 交换位置$1, \dots, n-1$上相邻的元素，可以从任一循环次序得到其他任何循环次序。所以每个循环次序的中心都是$x$。每个包含$x$的$k$-集都是某个循环次序的弧，所以它在$\mathcal{F}$中。于是$\mathcal{F}$包含$x$的星形族，且两者成员数相同。
:::

::: example ex:sset-seven-three ($n = 7$和$k = 3$的数值)
在$[7]$中有 35 个三元组，共有$6! = 720$个循环次序。每个三元组在$3! \cdot 4! = 144$个循环次序中是弧。相交族在每个次序中至多有 3 条弧，所以至多有$3 \cdot 720 / 144 = 15$个成员。这是全部三元组的七分之三。一般地，上界是全部$k$-集的$k/n$，因为$\binom{n-1}{k-1} = \frac{k}{n} \binom{n}{k}$。
:::

::: pitfall pit:sset-small-n ($n$的取值范围)
当$n < 2k$时，上界@eq:sset-ekr不成立。当$n = 5$且$k = 3$时，全部 10 个三元组构成相交族，但$\binom{4}{2} = 6$。当$n = 2k$时上界成立，但星形族不是唯一达到上界的族。当$n = 4$且$k = 2$时，三角形$12, 13, 23$有 3 个成员，与星形族一样多。@exr:sset-half统计了当$n = 2k$时所有最大规模的族。
:::

## 平移

定理的第一个证明用了另一个工具，我们在后面几节中需要用到它。我们每次交换一次，把族中的成员向小元素方向推。

::: definition def:sset-shift (平移)
设$\mathcal{F}$是$[n]$的子集族，且$1 \le i < j \le n$。对$A \in \mathcal{F}$，设
$$ S_{ij}(A) = \begin{cases} (A \setminus \{j\}) \cup \{i\} & \text{if } j \in A, \; i \notin A, \; (A \setminus \{j\}) \cup \{i\} \notin \mathcal{F}, \\ A & \text{otherwise.} \end{cases} $$
$\mathcal{F}$的*平移*是族$S_{ij}(\mathcal{F}) = \{ S_{ij}(A) : A \in \mathcal{F} \}$。如果$S_{ij}(\mathcal{F}) = \mathcal{F}$，我们说$\mathcal{F}$在$S_{ij}$下是*稳定的*。
:::

这种把一个族换成同样大小、但更简单的族的操作，叫做**压缩**。下面是理解定义的一种有用方式。对集合$A$，令$A^*$为$i$和$j$互换角色后得到的集合。于是当$A$同时包含它们或都不包含它们时，$A^* = A$，并且$A^{**} = A$。那么
$$ A \in S_{ij}(\mathcal{F}) \iff \begin{cases} A \in \mathcal{F} \text{ or } A^* \in \mathcal{F} & \text{if } i \in A, \; j \notin A, \\ A \in \mathcal{F} \text{ and } A^* \in \mathcal{F} & \text{if } j \in A, \; i \notin A, \\ A \in \mathcal{F} & \text{otherwise.} \end{cases} $$ {#eq:sset-shift-rule}
如果$A$和$A^*$中有一个属于$\mathcal{F}$，那么含$i$的那个属于平移后的族。含$j$的那个只在原来两者都属于$\mathcal{F}$时，才属于平移后的族。

::: proposition prop:sset-shift
设$\mathcal{F}$是$[n]$的子集族。

1. $S_{ij}(\mathcal{F})$中每种大小的成员个数都和$\mathcal{F}$中相同。
2. 如果$\mathcal{F}$是相交族，那么$S_{ij}(\mathcal{F})$也是相交族。
3. 如果我们反复进行会改变该族的平移，那么过程会在有限步后停止。
:::

::: proof
*第 1 部分。* 由@eq:sset-shift-rule，对每一对$\{A, A^*\}$，$S_{ij}(\mathcal{F})$和$\mathcal{F}$中的成员数相同，并且$A$和$A^*$大小相同。

*第 2 部分。* 设$A, B \in S_{ij}(\mathcal{F})$且$A \cap B = \emptyset$。它们不可能都在$\mathcal{F}$中，所以设$A \notin \mathcal{F}$。由@eq:sset-shift-rule，$A$包含$i$而不包含$j$，且$A^* \in \mathcal{F}$。因为$B$与$A$不相交，我们有$i \notin B$。如果$j \in B$，那么由规则的第二行得$B^* \in \mathcal{F}$。如果$j \notin B$，那么由第三行得$B^* = B \in \mathcal{F}$。两种情形下$A^*$和$B^*$都是$\mathcal{F}$的成员，且$A^* \cap B^* = (A \cap B)^* = \emptyset$。矛盾。

*第三部分.* 考虑所有成员中所有元素的总和。每个发生变化的成员会将$j$替换为较小的数$i$，因此总和会变小。这是一个非负整数，所以这种变化只会发生有限次。
:::

::: example ex:sset-shift (一个三角形向下移动)
取$\mathcal{F} = \{23, 24, 34\}$。平移$S_{12}$把$23$换成$13$，把$24$换成$14$。然后$S_{23}$把$13$换成$12$，把$34$换成$24$，得到$\{12, 14, 24\}$。平移$S_{34}$得到$\{12, 13, 23\}$。这个族在所有平移下都稳定。集合$23$保持不变，尽管$S_{12}$和$S_{13}$可以把它变成$13$或$12$，因为这两个集合都在族中。所有元素的总和从 18 变为 16、14 和 12。
:::

最终的族可能取决于平移的顺序。从$12, 14, 23$出发，平移$S_{34}$得到$12, 13, 23$，平移$S_{12}$得到$12, 13, 14$，而且两者都稳定。但最终的族总有这个性质：如果$j \in A \in \mathcal{F}$、$i \notin A$且$i < j$，那么$(A \setminus \{j\}) \cup \{i\} \in \mathcal{F}$。

::: check chk:sset-intersecting
1. 在$[5]$中有多少个 4-元相交族？哪个定理给出了答案？
2. 对于$n = 8$和$k = 3$，一个给定的三元组在多少个循环顺序中构成一段弧？验证@eq:sset-circle-count给出的上界为21。
3. 把$S_{12}$作用在族$\{2\}, \{1, 3\}, \{2, 3\}$上。哪些成员保持不变？为什么？
:::
