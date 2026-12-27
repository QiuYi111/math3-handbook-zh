---
title: 对称链
---

Sperner界就是中间那一层的大小。本节把全部$2^n$个子集分到若干条链中，链的条数等于中间层的成员数。这再次证明了Sperner界，因为Sperner族从每条链中至多取一个集合。它还给出更多：这些链可以替换成其他集合类，同样的计数方法就能解决向量和的问题。

::: definition def:sset-symmetric-chain (对称链)
设$n \ge 0$和$0 \le r \le n/2$。$\mathcal{P}([n])$中的一条*对称链*是一列集合$A_r \subset A_{r+1} \subset \dots \subset A_{n-r}$，其中每个$i$都满足$\lvert A_i \rvert = i$。$\mathcal{P}([n])$的一个**对称链分解**是把$\mathcal{P}([n])$划分成若干条对称链。
:::

一条对称链不跳过任何大小，而且它在中间以下开始得有多低，就在中间以上结束得有多高。如果$n$是偶数，它可以由一个大小为$n/2$的集合组成。由于$r \le \lfloor n/2 \rfloor \le n - r$，每条对称链恰好包含一个大小为$\lfloor n/2 \rfloor$的集合。因此，每种对称链分解恰好有$\binom{n}{\lfloor n/2 \rfloor}$条链。

::: theorem thm:sset-symmetric-chains (德布鲁因、滕伯根和克鲁伊斯威克)
对于每一个$n \ge 0$，家族$\mathcal{P}([n])$都有一个对称链分解。它有$\binom{n}{\lfloor n/2 \rfloor}$个链。
:::

::: proof
我们对 $n$ 进行归纳。对于 $n = 0$，单个集合 $\emptyset$ 是一个对称链。假设已有一个 $n$ 的分解，将新元素记为 $x = n + 1$。从每条链 $A_r \subset \dots \subset A_{n-r}$ 中构造两个序列：
$$ A_r \subset A_{r+1} \subset \dots \subset A_{n-r} \subset A_{n-r} \cup \{x\} \quad \text{and} \quad A_r \cup \{x\} \subset \dots \subset A_{n-r-1} \cup \{x\} . $$ {#eq:sset-two-chains}
若$r = n - r$，则第二个序列为空，予以省略。

新的序列是对称链。第一个序列的大小从$r$到$n - r + 1 = (n+1) - r$。第二个序列的大小从$r + 1$到$n - r = (n + 1) - (r + 1)$。在两个序列中，相邻项相差一个元素。

它们构成一个划分。一个不含$x$的$[n+1]$的子集，恰好属于某一条旧链中的一个$A_i$，且在该链的第一个序列中出现一次。一个含$x$的子集形式为$A_i \cup \{x\}$，其中恰好有一个$A_i$。若$i = n - r$成立，则它出现在第一个序列中；否则出现在第二个序列中。

链的数量在定理提出之前就已经被发现。
:::

::: example ex:sset-six-chains ($n = 4$的六条链)
对于$n = 3$，这种构造得到三条链
$$ \emptyset \subset 1 \subset 12 \subset 123, \quad 2 \subset 23, \quad 3 \subset 13 , $$
其中$12$代表$\{1, 2\}$。它们各自为$n = 4$提供两条链：
$$ \begin{aligned} & \emptyset \subset 1 \subset 12 \subset 123 \subset 1234, & & 4 \subset 14 \subset 124, \\ & 2 \subset 23 \subset 234, & & 24, \\ & 3 \subset 13 \subset 134, & & 34 . \end{aligned} $$
这些集合共有$5 + 3 + 3 + 3 + 1 + 1 = 16$个。@fig:sset-chains展示了这六条链。每条链都经过一对元素。
:::

::: figure fig:sset-chains {fig=d7-sset-chains width=1}
$\mathcal{P}([4])$的六条对称链，来自@ex:sset-six-chains：四条粗的竖直线，以及单个的$24$和$34$。细线表示@fig:sset-opening的其他包含关系，并标出了成对元素。在每一层中，集合都按新的顺序排列，使任意两条链都不相交。Sperner族在每条链上最多有一个成员，所以最多有6个成员。
:::

每种长度的链各有几条？在$n$的分解中，每个大小为$r \le n/2$的集合都位于一条从大小$r$或更小开始的链中。因此恰好
$$ \binom{n}{r} - \binom{n}{r-1} \quad \text{chains have } n + 1 - 2r \text{ members} $$ {#eq:sset-chain-lengths}
对于$0 \le r \le n/2$，其中$\binom{n}{-1} = 0$。对于$n = 4$，对于长度$5, 3, 1$，这些数依次是$1, 3, 2$。

## 相距很近的和

取$n$个实数$x_1, \dots, x_n$，满足$x_i \ge 1$。它们有$2^n$个和$\sum_{i \in S} x_i$，每个和对应一个$S \subseteq [n]$。这些和中，有多少个能落在长度为1的开区间内？J. E. Littlewood 和 A. C. Offord 在研究随机多项式的根时，需要这样一种界限。P. Erdős 发现，Sperner 定理给出了最好的界限。如果$S \subset T$是不同的集合，那么它们的和至少相差1，所以不会都落在这个区间内。因此，和落在这个区间内的集合构成一个 Sperner 族，这样的集合至多有$\binom{n}{\lfloor n/2 \rfloor}$个。

::: example ex:sset-five-sums (五个数)
对于五个都至少为1的数，共有32个和，而长度为1的开区间至多包含其中$\binom{5}{2} = 10$个和（每个集合计一次）。数$1, 1.1, 1.2, 1.3, 1.4$达到了这个界限：十个两数之和都在$2.1$和$2.7$之间。对于数$1, 1.3, 1.4, 1.7, 1.9$，最好的区间包含8个和。@fig:sset-littlewood-offord展示了这两个和表。
:::

::: figure fig:sset-littlewood-offord {fig=d7-sset-littlewood-offord width=1}
直线上的五个数共有32个和，相等的和叠放在一起。(a) 对于$1, 1.1, 1.2, 1.3, 1.4$，从$1.9$到$2.9$的开区间包含10个两数之和，不含其他和。(b) 对于$1, 1.3, 1.4, 1.7, 1.9$，从$4.05$到$5.05$的开区间包含8个和：$4.1, 4.2, 4.3, 4.4, 4.6, 4.6, 4.9, 5$。没有长度为1的开区间包含更多的和。
:::

对于平面上的向量，Erdős 的论证不成立。如果$S \subset T$，多出来的向量可以相互抵消，两个和可能相等。但这个界限在任意维数下都成立。D. J. Kleitman 的证明用这样的类代替链：在同一类中，任意两个和的距离都至少为1；它还照搬了@eq:sset-two-chains中的归纳法。

::: theorem thm:sset-littlewood-offord (埃爾多斯；克萊特曼)
设$d \ge 1$和$n \ge 1$，设$v_1, \dots, v_n \in \mathbb{R}^d$为长度为$\lvert v_i \rvert \ge 1$的向量。对于$S \subseteq [n]$，设$v_S = \sum_{i \in S} v_i$。则每个直径为1的开球至多包含$v_S$个$2^n$个集合$S$中的$\binom{n}{\lfloor n/2 \rfloor}$个。此上界是最优的。
:::

思路：把$\mathcal{P}([n])$分成$\binom{n}{\lfloor n/2 \rfloor}$个类，使同一类中任意两个不同集合对应的和之间距离至少为1。这样，直径为1的开球从每个类中至多取一个集合。

::: proof
称$[n]$的一个不同子集类$\{S_1, \dots, S_s\}$是*分散的*，如果对所有$i \ne j$都有$\lvert v_{S_i} - v_{S_j} \rvert \ge 1$。只含一个集合的类是分散的。

*归纳。* 我们断言，对于每个$n \ge 0$，族$\mathcal{P}([n])$都能划分成若干个分散的类。我们还断言，这些类的大小列表，就是@thm:sset-symmetric-chains中链的长度列表。对于$n = 0$，有一个只含一个集合的类。假设断言对$n$成立，令$x = n + 1$，并令$w = v_{n+1}$。取一个含$s$个集合的类。给其中的集合编号，使$S_s$的标量积$\langle v_{S_i}, w \rangle$在$i = 1, \dots, s$中最大。我们构造两个类
$$ \{ S_1, \dots, S_s, \; S_s \cup \{x\} \} \quad \text{and} \quad \{ S_1 \cup \{x\}, \dots, S_{s-1} \cup \{x\} \} . $$
对于$s = 1$，第二个类是空的，我们就不写它。和链的证明一样，$[n+1]$的每个子集恰好属于一个新类。大小为$s$的类给出大小分别为$s + 1$和$s - 1$的两个类，与长度为$s$的链完全一样。所以大小列表仍然相等。

*新类是分散的。* 在第二个类中，所有和都加上同一个向量$w$，所以距离不变。在第一个类中，我们比较$S_s \cup \{x\}$和$S_i$，其中$1 \le i \le s$：
$$ \langle v_{S_s} + w - v_{S_i}, \, w \rangle = \langle v_{S_s}, w \rangle - \langle v_{S_i}, w \rangle + \lvert w \rvert^2 \ge \lvert w \rvert^2 . $$
由柯西-施瓦茨不等式，左边至多为$\lvert v_{S_s} + w - v_{S_i} \rvert \cdot \lvert w \rvert$。两边除以$\lvert w \rvert > 0$，得到$\lvert v_{S_s} + w - v_{S_i} \rvert \ge \lvert w \rvert \ge 1$。

*界限。* 所以$\mathcal{P}([n])$分成$\binom{n}{\lfloor n/2 \rfloor}$个分散的类。直径为1的开球内任意两点的距离都小于1。因此，这个球从每个类中至多包含一个集合$S$对应的$v_S$。

*界限可以达到。* 设所有$v_i$都是同一个单位向量$u$，并令$m = \lfloor n/2 \rfloor$。以$m u$为中心、直径为1的开球，包含所有$\binom{n}{m}$个满足$m$=$S$'s 的集合对应的$v_S$……
:::

::: pitfall pit:sset-closed-ball (开球与闭球)
球必须是开的。设所有$v_i$都是同一个单位向量$u$，且$n = 2m + 1$。以$(m + \frac{1}{2}) u$为中心、直径为1的闭球包含点$m u$和$(m+1) u$。因此它包含$v_S$，共$\binom{n}{m} + \binom{n}{m+1}$个这样的和，是定理中界限的两倍。
:::

::: check chk:sset-symmetric-chains
1. 对于$n = 6$，一种分解有多少条对称链？它们的长度分别是多少？
2. 为什么@eq:sset-two-chains把$A_{n-r} \cup \{x\}$放在第一个序列的末尾，而不是第二个序列的末尾？
3. 实数$x_1, \dots, x_n$满足$\lvert x_i \rvert \ge 1$时可能为负。对于至多多少种符号的选择，$\pm x_1 \pm \dots \pm x_n$能落在长度为2的开区间内？
:::
