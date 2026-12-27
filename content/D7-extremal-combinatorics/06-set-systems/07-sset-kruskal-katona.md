---
title: 克鲁斯卡尔与卡托纳定理
---

按共排字典序排在最前面的 $m$ 个集合，它们的影子很小，因为它们只用到了少数几个元素。J. B. Kruskal 和 G. O. H. Katona 各自独立发现，没有别的集合族能做得更好。

::: theorem thm:sset-kruskal-katona (克鲁斯卡尔；卡托娜)
设$k \ge 1$和$m \ge 0$，设$\mathcal{F}$是$m$个大小为$k$的集合族。则
$$ \lvert \partial \mathcal{F} \rvert \ge \partial_k(m) . $$ {#eq:sset-kk}
按共排字典序排在最前面的 $m$ 个大小为 $k$ 的集合达到这个界。
:::

这就是**Kruskal–Katona 定理**。我们采用 P. Frankl 的一个简短证明。证明思路如下：向元素 1 方向做平移，不会使影子变大。当平移停止时，不含 1 的成员的影子已经出现在含 1 的成员中。然后我们按元素 1 把集合族拆开，并运用归纳法。

## 平移与影子

::: lemma lem:sset-shift-shadow
设$\mathcal{F}$是一族$k$元集，其中$k \ge 1$，$i < j$。那么$\partial(S_{ij}(\mathcal{F})) \subseteq S_{ij}(\partial \mathcal{F})$。所以$\lvert \partial(S_{ij}(\mathcal{F})) \rvert \le \lvert \partial \mathcal{F} \rvert$。
:::

::: proof
如@eq:sset-shift-rule所述，$A^*$是把集合$A$中的$i$和$j$互换得到的。如果$A$是从$F$中去掉一个元素得到的，那么$A^*$是从$F^*$中去掉一个元素得到的。

设 $A \in \partial(S_{ij}(\mathcal{F}))$，因此 $A = G \setminus \{x\}$ 且 $G \in S_{ij}(\mathcal{F})$ 和 $x \in G$。由 @eq:sset-shift-rule 可知，$G$ 和 $G^*$ 中至少有一个在 $\mathcal{F}$ 内，所以 $A \in \partial\mathcal{F}$ 或 $A^* \in \partial \mathcal{F}$。

*如果$i \in A$且$j \notin A$*，这足以证明$A \in S_{ij}(\partial \mathcal{F})$。

*如果$A$同时包含$i$和$j$，或者都不包含，那么$A = A^*$，因此$A \in \partial\mathcal{F}$，这就足够了。*

*如果$j \in A$和$i \notin A$，则需要在$\partial \mathcal{F}$中同时具备$A$和$A^*$。如果$x \ne i$，那么就有$j \in G$和$i \notin G$。因此$G$和$G^*$都在$\mathcal{F}$中，且$A, A^* \in \partial \mathcal{F}$成立。如果$x = i$，那么$G = A \cup \{i\}$包含$i$和$j$。所以$G = G^* \in \mathcal{F}$成立，且$A = G \setminus \{i\}$和$A^* = G \setminus \{j\}$都在$\partial \mathcal{F}$中。*

最后一个陈述成立，因为平移保持集合的数量。
:::

现在设$\mathcal{F}$为一组$k$集，具有$k \ge 2$，且在所有平移$S_{1j}$下保持稳定，其中平移参数为$j \ge 2$。我们将它分为
$$ \mathcal{F}_0 = \{ F \in \mathcal{F} : 1 \notin F \} \quad \text{and} \quad \mathcal{F}_1 = \{ F \setminus \{1\} : 1 \in F \in \mathcal{F} \} . $$ {#eq:sset-split}

::: lemma lem:sset-stable-split
如果$\mathcal{F}$在所有$S_{1j}$下都是稳定的，则$\partial \mathcal{F}_0 \subseteq \mathcal{F}_1$和$\lvert \partial \mathcal{F} \rvert = \lvert \mathcal{F}_1 \rvert + \lvert \partial \mathcal{F}_1 \rvert$。
:::

::: proof
设$F \in \mathcal{F}_0$和$j \in F$。由于$\mathcal{F}$在$S_{1j}$下是稳定的，集合$(F \setminus \{j\}) \cup \{1\}$属于$\mathcal{F}$。因此$F \setminus \{j\} \in \mathcal{F}_1$。这是第一个命题。

$\partial \mathcal{F}$中不含1的集合，是$\mathcal{F}_1$和$\partial \mathcal{F}_0$中的集合，因此也是$\mathcal{F}_1$中的集合。$\partial \mathcal{F}$中含1的集合，是形如$H \cup \{1\}$的集合，其中$H \in \partial \mathcal{F}_1$。
:::

## 证明

用$\mathcal{I}$表示按余字典序排在最前、大小为$k$的前$m$个集合组成的族。由@prop:sset-first-sets可知，它的影子有$\partial_k(m)$个集合。往族中添加集合，影子不会变小。所以当$m$增大时，$\partial_k(m)$不会减小。这个事实我们会多次用到。

$\mathcal{I}$对所有$S_{1j}$都稳定：把一个较大的元素换成1，集合在余字典序中就会提前。所以@lem:sset-stable-split对$\mathcal{I}$成立。把它分成两部分，记为$\mathcal{I}_0$和$\mathcal{I}_1$。在一个按余字典序排列的列表中，把含有1的集合中的1都去掉，顺序不变。所以$\mathcal{I}_1$和$\mathcal{I}_0$分别由底集$\{2, 3, \dots\}$上按余字典序排列的前$\lvert \mathcal{I}_1 \rvert$个大小为$k - 1$的集合和前$\lvert \mathcal{I}_0 \rvert$个大小为$k$的集合组成。定理的界对这个底集也成立，因为变化的只是元素的名称。

::: proof {of=thm:sset-kruskal-katona}
我们对$k$归纳，对固定的$k$，再对$m$归纳。当$m = 0$时，界为0。当$k = 1$和$m \ge 1$时，影子是$\{\emptyset\}$和$\partial_1(m) = 1$。设$k \ge 2$和$m \ge 1$。

*约化。* 可以给元素重新命名，所以可设$\mathcal{F}$包含于某个$\mathcal{P}([n])$。只要还存在能改变这个族的平移$S_{1j}$，就一直做下去。由@prop:sset-shift，这一过程会停止，而且集合的个数始终是$m$。由@lem:sset-shift-shadow，影子不会变大。所以只需对满足以下条件的族$\mathcal{F}$证明：它对所有$S_{1j}$都稳定。因为$m \ge 1$，族中有集合含1，所以$\lvert \mathcal{F}_1 \rvert \ge 1$。

*情形1：$\lvert \mathcal{F}_1 \rvert \ge \lvert \mathcal{I}_1 \rvert$。* 由关于$k - 1$的归纳假设，有$\lvert \partial \mathcal{F}_1 \rvert \ge \partial_{k-1}(\lvert \mathcal{F}_1 \rvert) \ge \partial_{k-1}(\lvert \mathcal{I}_1 \rvert) = \lvert \partial \mathcal{I}_1 \rvert$。对两个族都用@lem:sset-stable-split，得
$$ \lvert \partial \mathcal{F} \rvert = \lvert \mathcal{F}_1 \rvert + \lvert \partial \mathcal{F}_1 \rvert \ge \lvert \mathcal{I}_1 \rvert + \lvert \partial \mathcal{I}_1 \rvert = \lvert \partial \mathcal{I} \rvert = \partial_k(m) . $$

*情形2：$\lvert \mathcal{F}_1 \rvert < \lvert \mathcal{I}_1 \rvert$.* 我们证明这是不可能的。两个族都有$m$个成员，所以$\lvert \mathcal{F}_0 \rvert \ge \lvert \mathcal{I}_0 \rvert + 1$。令$\mathcal{J}$由$\mathcal{I}_0$和一个额外的集合$G$组成，它是$\{2, 3, \dots\}$中按colex顺序排列的下一个$k$-集。我们断言
$$ \mathcal{I}_1 \subseteq \partial \mathcal{J} . $$ {#eq:sset-next-shadow}
设$H \in \mathcal{I}_1$，并设$y \ge 2$是满足$y \notin H$的最小整数。那么$H \cup \{y\}$是一个不含1的$k$元集。把它和$G$比较，后者不在$\mathcal{I}$中。因为$H \cup \{1\}$在$\mathcal{I}$中，而$G$不在，所以$H \cup \{1\} < G$。设$z$是这两个集合首次出现不同之处的那个元素，即两者不同的最大元素。它在$G$中，所以$z \notin H$，并且$z \ne 1$。因此$z \ge y$。若$z > y$，则$H \cup \{y\}$和$G$也首次在$z$处不同，且$H \cup \{y\} < G$。若$z = y$，则$G$包含$y$；$2, \dots, y - 1$是$G$在小于$y$的元素中唯一可能拥有的元素；并且$G$和$H \cup \{y\}$在$y$以上一致。两者大小相同，且$H$包含$2, \dots, y - 1$的全部元素，所以$G = H \cup \{y\}$。两种情形下都有$H \cup \{y\} \in \mathcal{J}$，所以$H \in \partial \mathcal{J}$。这就证明了这个断言。

族$\mathcal{F}_0$不到$m$个集合，因为$\mathcal{F}_1$非空。所以可以对$\mathcal{F}_0$用归纳假设。族$\mathcal{J}$是余字典序中最前面的$\lvert \mathcal{I}_0 \rvert + 1$个集合，所以
$$ \lvert \partial \mathcal{F}_0 \rvert \ge \lvert \partial \mathcal{J} \rvert \ge \lvert \mathcal{I}_1 \rvert > \lvert \mathcal{F}_1 \rvert . $$
但$\partial \mathcal{F}_0 \subseteq \mathcal{F}_1$。这是矛盾。
:::

这个界对每个$m$都是精确的，但$\partial_k(m)$不便于在公式中使用。L. Lovász 给出了一个更弱但便于使用的界。对实数$x$和整数$k \ge 0$，定义$\binom{x}{k} = \frac{x (x-1) \cdots (x-k+1)}{k!}$。当$k \ge 1$时，该函数在$x \ge k - 1$上从0递增到无穷大。所以对每个$m \ge 1$，恰有一个实数$x \ge k$满足$m = \binom{x}{k}$。

::: corollary cor:sset-lovasz-form (Lovász 形式)
设$k \ge 1$，设$x \ge k$为一个实数，设$\mathcal{F}$为一个由$\binom{x}{k}$个大小为$k$的集合组成的家族。则$\lvert \partial \mathcal{F} \rvert \ge \binom{x}{k-1}$。
:::

::: proof
我们做同样的归纳：先对$k$归纳，再对$m = \binom{x}{k}$归纳。当$k = 1$时，影子有$1 = \binom{x}{0}$个成员。设$k \ge 2$。和前面一样，可以假设$\mathcal{F}$对所有$S_{1j}$都稳定。由帕斯卡恒等式（它对实数$x$也成立），有$\binom{x}{k} = \binom{x-1}{k} + \binom{x-1}{k-1}$。

*情形1：$\lvert \mathcal{F}_1 \rvert \ge \binom{x-1}{k-1}$。* 设$\lvert \mathcal{F}_1 \rvert = \binom{x'}{k-1}$，其中$x' \ge k - 1$。则$x' \ge x - 1$，由归纳假设$\lvert \partial \mathcal{F}_1 \rvert \ge \binom{x'}{k-2} \ge \binom{x-1}{k-2}$。所以$\lvert \partial \mathcal{F} \rvert \ge \binom{x-1}{k-1} + \binom{x-1}{k-2} = \binom{x}{k-1}$。

*情形2：$\lvert \mathcal{F}_1 \rvert < \binom{x-1}{k-1}$。* 则$\lvert \mathcal{F}_0 \rvert > \binom{x-1}{k}$。因为$\mathcal{F}_0$非空，可写$\lvert \mathcal{F}_0 \rvert = \binom{x'}{k}$，其中$x' \ge k$。又有$x' > x - 1$：当$x - 1 < k$时，这由$x' \ge k$推出；其他情形下，该函数递增。对$\mathcal{F}_0$用归纳假设，它不到$m$个集合，得$\lvert \partial \mathcal{F}_0 \rvert \ge \binom{x'}{k-1} \ge \binom{x-1}{k-1} > \lvert \mathcal{F}_1 \rvert$。这与$\partial \mathcal{F}_0 \subseteq \mathcal{F}_1$矛盾。
:::

::: example ex:sset-seven-triples (七组三元组)
设$k = 3$，$m = 7$。级联为$7 = \binom{4}{3} + \binom{3}{2}$，所以影子至少有$\binom{4}{2} + \binom{3}{1} = 9$个对。在 Lovász 形式中解$\binom{x}{3} = 7$，得$x \approx 4.572$。于是$\binom{x}{2} \approx 8.17$，而影子中的对数必须是整数，所以界仍是9。当$m = 5$时，精确界是8。这里$x \approx 4.214$，$\binom{x}{2} \approx 6.77$，所以 Lovász 形式只给出7。
:::

@fig:sset-kruskal-katona对所有$m \le 35$比较这两个界。

::: figure fig:sset-kruskal-katona {fig=d7-sset-kruskal-katona width=1}
$m$个三元组的最小影子，其中$0 \le m \le 35$。点是精确值$\partial_3(m)$。曲线是 Lovász 界$\binom{x}{2}$，其中$m = \binom{x}{3}$。它在$m = 1, 4, 10, 20, 35$处与这些点重合，此时$x$是整数。在$m = 4, 10, 20, 35$处，一个平坦的台阶结束，下一个三元组需要一个新的元素。
:::

## 相交族的第二个证明

@thm:sset-ekr中的界可由 Kruskal–Katona 定理推出。这是 D. E. Daykin 发现的。设$\mathcal{F}$是$[n]$中一个由$k$元集组成的相交族，且$n \ge 2k$。假设$\lvert \mathcal{F} \rvert \ge \binom{n-1}{k-1} + 1$。各集合的补集构成一个族$\mathcal{G}$，由$(n-k)$元集组成，至少有$\binom{n-1}{n-k}$个成员。$\mathcal{F}$中任意两个成员都相交，所以$\mathcal{F}$中没有成员是$\mathcal{G}$中某个成员的子集。

我们取$n - 2k$次影子，把集合大小从$n - k$降到$k$。一个至少有$\binom{n-1}{r}$个$r$元集的族，其影子至少有$\binom{n-1}{r-1}$个集合，这由@cor:sset-lovasz-form取$x = n - 1$得到，用到的只是族的一部分。最后我们至少得到$\binom{n-1}{k}$个$k$元集，它们都不在$\mathcal{F}$中。再加上$\mathcal{F}$，总数至少为
$$ \binom{n-1}{k} + \binom{n-1}{k-1} + 1 = \binom{n}{k} + 1 $$
$[n]$中大小为$k$的集合。这矛盾。

::: check chk:sset-kruskal-katona
1. 一个有12个三角形的图至少有多少条边？
2. 按余字典序排在最前6个三元组的影子是9个对。在$[5]$中另找6个三元组，它们不是这6个三元组（元素可以改名），却有相同的影子。
3. 定理的证明在哪里用到了$\mathcal{F}_1$非空？
:::
