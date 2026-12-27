---
title: 从稀疏族到更好的上界
---

Erdős 和 Rado 的上界证明：删去一个属于很多成员的点，再重复这一操作。每一步引入因子$w$、$w - 1$、……，总共引入因子$w!$。如果一次删去一整个点集，结果会更好。然后用随机选择来找到花瓣。

## 链环

::: definition def:sunf-link (链环)
设$\mathcal{F}$是一个族，$S$是一个有限集。$S$在$\mathcal{F}$中的*链环*是指族
$$ \mathcal{F}_S = \{ A \setminus S : S \subseteq A \in \mathcal{F} \} . $$
:::

映射$A \mapsto A \setminus S$在包含$S$的成员上是单射。所以$\lvert \mathcal{F}_S \rvert$是$\mathcal{F}$中包含$S$的成员个数。对于$w$-均匀族$\mathcal{F}$，链环$\mathcal{F}_S$是$(w - \lvert S \rvert)$-均匀的。如果链环含有一个核为$K$的$r$瓣太阳花，那么$\mathcal{F}$也有一个核为$K \cup S$的太阳花：在它的每个集合上加上$S$。

回忆@def:kkc-spread中的内容：一个非空有限族$\mathcal{H}$是$\tau$-分散的，如果对每个有限集合$T$，至多有$\tau^{\lvert T \rvert}$比例的成员包含$T$。在D4中，这是一个给每个成员相同概率的分散测度。对$\tau < 1$而言，它意味着大集合$T$只落在少数成员中。例如，取$w$个两两不交的块，每块有$m$个点，以及所有在每个块中各取一个点的集合，共$m^w$个。在每个块中至多取一个点的集合$T$落在$m^{-\lvert T \rvert}$比例的成员中，而所有其他集合不落在任何成员中。所以这个族是$\frac 1m$-分散的。

::: lemma lem:sunf-spread-link (分散链接)
设$\kappa > 0$和$w \ge 1$，并设$\mathcal{F}$是一个有限的$w$-一致族，其成员数超过$\kappa^w$。那么存在一个集合$S$，满足$\lvert S \rvert < w$，使得链接$\mathcal{F}_S$非空且为$\frac{1}{\kappa}$-分散的。
:::

::: proof
考察$\mathcal{F}$中成员的所有子集$S$，满足
$$ \lvert \mathcal{F}_S \rvert \ge \kappa^{-\lvert S \rvert} \, \lvert \mathcal{F} \rvert . $$ {#eq:sunf-heavy}
空集是其中之一。设 $S$ 是点数最多的那个。链接 $\mathcal{F}_S$ 非空，因为 $\lvert \mathcal{F} \rvert > 0$。如果 $\lvert S \rvert = w$，则 $S$ 是其中一员且 $\mathcal{F}_S = \{\emptyset\}$。但 @eq:sunf-heavy 的右边是 $\kappa^{-w} \lvert \mathcal{F} \rvert > 1$，矛盾。所以 $\lvert S \rvert < w$。

现在设$T$是一个非空有限集。如果$T$与$S$相交，或者$\mathcal{F}$中没有成员包含$S \cup T$，那么$\mathcal{F}_S$中没有成员包含$T$。否则，$\mathcal{F}_S$中包含$T$的成员数是$\lvert \mathcal{F}_{S \cup T} \rvert$。集合$S \cup T$比$S$大，所以它不满足@eq:sunf-heavy。因此
$$ \lvert \mathcal{F}_{S \cup T} \rvert < \kappa^{-\lvert S \rvert - \lvert T \rvert} \, \lvert \mathcal{F} \rvert \le \kappa^{-\lvert T \rvert} \, \lvert \mathcal{F}_S \rvert . $$
当$T = \emptyset$时，比例是1，这是允许的。
:::

::: example ex:sunf-link (九个三元组)
设$\mathcal{F}$是由以下九个成员组成的族
$$ 123, \; 124, \; 125, \; 126, \; 127, \; 147, \; 345, \; 367, \; 456 , $$
且设 $\kappa = 2$。由于 $9 > 2^3$，该引理成立。含有两个点的集合若至少处于 $\frac 94$个成员中，则满足 @eq:sunf-heavy，因此至少处于 3 个成员中。配对 $12$处于五个成员中。其他所有配对最多处于两个成员中。因此证明依赖于 $S = \{1, 2\}$，链接是族 $\{3\}, \{4\}, \{5\}, \{6\}, \{7\}$，如 @fig:sunf-link所示。每个点处于 $\frac 15 \le \frac 12$个成员中，因此是 $\frac 12$-分散的。包含 $12$的 $\mathcal{F}$的五个成员构成一个太阳花。
:::

::: figure fig:sunf-link {fig=d7-sunf-link width=1}
@ex:sunf-link的族。左：九个成员按行排列，点$1, \dots, 7$按列排列。标出的五行包含集合$S = \{1, 2\}$。右：$S$的链接有五个成员$\{3\}, \dots, \{7\}$。
:::

## 随机分组

::: theorem thm:sunf-log-bound (含对数的界)
设$w \ge 1$和$r \ge 2$。任何由超过
$$ \Big( 32 \, r \, \big( \lfloor \log_2 w \rfloor + 1 \big) \Big)^w $$ {#eq:sunf-log-bound}
个互不相同的、每个含$w$个点的集合组成的族，都有一个$r$瓣的向日葵。
:::

证明需要D4中关于阈值的界。设$X$是有限集，$\mathcal{U}$是$X$的子集的一个非平凡上闭集：若它包含某个集合，就包含$X$中所有更大的子集；它非空，且不包含$\emptyset$。设$X_p$是$X$的随机子集，其中每个点以概率$p$独立地被包含。概率$\mathbb{P}(X_p \in \mathcal{U})$随$p$增大，并在临界概率$p_c(\mathcal{U})$处等于$\frac 12$。设$\mathcal{U}$的极小元至多有$\ell$个点。如果极小元组成的族是$\tau$-分散的，那么由@cor:kkc-fknp可得
$$ p_c(\mathcal{U}) \le 16 \, \tau \, \big( \lfloor \log_2 \ell \rfloor + 1 \big) . $$ {#eq:sunf-fknp}

::: proof
思路：转到分散链接。把每个点随机放入$2r$个部分之一。每个部分包含链接中某个成员的概率至少为$\frac 12$，所以平均至少有$r$个部分包含成员。各部分互不相交，因此这给出$r$个互不相交的链接成员。

*第一步，链接。* 设$\mathcal{F}$为这个族。如果它是无限的，就把它换成一个仍然足够大的有限子族。设$L = \lfloor \log_2 w \rfloor$和$\kappa = 32 r (L + 1)$。由@lem:sunf-spread-link，存在集合$S$，满足$\lvert S \rvert < w$，使得$\mathcal{H} = \mathcal{F}_S$非空且为$\frac 1\kappa$-分散的。$\mathcal{H}$中所有成员都有$w' = w - \lvert S \rvert$个点，且$1 \le w' \le w$。

*第二步，上闭集。* 设$X$是$\mathcal{H}$中所有成员的并，它是有限集。设$\mathcal{U}$是$X$中所有包含$\mathcal{H}$的某个成员的子集组成的族。这是一个上闭集。它非空，且$\emptyset \notin \mathcal{U}$，因为$w' \ge 1$。$\mathcal{H}$中所有成员大小相同，所以没有一个包含另一个，从而$\mathcal{U}$的极小元恰好是$\mathcal{H}$的成员。对@eq:sunf-fknp取$\tau = \frac 1\kappa$和$\ell = w' \le w$，得
$$ p_c(\mathcal{U}) \le \frac{16}{\kappa} \, \big( \lfloor \log_2 w' \rfloor + 1 \big) \le \frac{16 (L + 1)}{32 r (L + 1)} = \frac{1}{2r} . $$

*第三步，各部分。* 把$X$的每个点独立于其他点地放入部分$X_1, \dots, X_{2r}$之一，每个部分的概率都是$\frac{1}{2r}$。固定$i$，集合$X_i$以概率$\frac{1}{2r}$独立地包含每个点。所以它与取$p = \frac{1}{2r} \ge p_c(\mathcal{U})$时的$X_p$同分布，并且以至少$\frac 12$的概率包含$\mathcal{H}$的某个成员。设$N$是满足这一点的$i$的个数。和的期望等于期望之和，所以
$$ \mathbb{E}[N] \ge 2r \cdot \frac 12 = r . $$
随机变量取到的值中总有一个至少等于它的期望。所以$X$的某个划分中，至少有$r$个部分包含$\mathcal{H}$的成员。

*第四步，向日葵。* 选出$r$个这样的部分，并在每个部分中选$\mathcal{H}$的一个成员。这$r$个成员非空，且位于互不相交的部分中，所以它们互不相同，并且两两不交。它们在$\mathcal{H}$中构成一朵核为空的向日葵。如果给每个成员加上$S$，就得到$\mathcal{F}$中一朵有$r$瓣、核为$S$的向日葵。
:::

@fig:sunf-random-parts展示了$r = 3$时的第三步。D4的定理完成了困难的部分。它说，密度为$\frac{1}{2r}$的随机部分包含某个完整的成员，尽管一个固定成员落在其中的概率只有很小的$(2r)^{-w'}$。

::: figure fig:sunf-random-parts {fig=d7-sunf-random-parts width=0.64}
36个点随机分成$2r = 6$个部分的随机划分，其中$r = 3$每个点上的数字表示它所在部分的编号。这个族的成员是网格中60对相邻的点。落在同一部分内的相邻对用线连接。来自三个不同部分的三条粗线组成一朵核为空的向日葵。
:::

::: pitfall pit:sunf-independent-parts (各部分并不独立)
每个单独的部分$X_i$都是一个各点相互独立的随机集。但不同的部分相互依赖：如果一个点落在$X_1$中，它就不落在$X_2$中。所以我们不能把不同部分事件的概率相乘。证明没有这样做。它把期望相加，而这不需要独立性。
:::

该定理对所有$w \ge 1$和$r \ge 2$成立，但当$w$较小时，它给出的结论弱于Erdős和Rado的界。下一节会找出这一变化的确切位置。

::: check chk:sunf-spread
1. 设$\mathcal{F}$是由$[10]$中全部45个二元子集组成的族。对哪些$\tau$，它是$\tau$-分散的？
2. 在@ex:sunf-link中取$\kappa = 1$。证明@lem:sunf-spread-link能选出哪些集合$S$？
3. @thm:sunf-log-bound的证明在哪里用到了链接的成员至少有一个点？
:::
