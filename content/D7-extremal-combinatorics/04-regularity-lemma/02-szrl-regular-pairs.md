---
title: 正则对
---

## 一对的密度

::: definition def:szrl-density (边密度)
设$A$和$B$是图$G$的非空顶点集。我们用$e(A, B)$表示满足$a \in A$和$b \in B$且$ab$为边的顶点对$(a, b)$的个数。顶点对$(A, B)$的**边密度**是
$$ d(A, B) = \frac{e(A, B)}{\lvert A \rvert \, \lvert B \rvert} . $$
:::

对于不相交的集合，$e(A, B)$是$A$与$B$之间的边数。该定义也允许集合重叠，此时会将两个端点都在$A \cap B$中的边计数两次，分别对应两种顺序。特别地，$e(V, V) = 2m$在具有$m$条边的图中，由@thm:handshake得出。在矩阵中，$e(A, B)$是行属于$A$、列属于$B$的块中的黑格子数量。因此，$0 \le d(A, B) \le 1$且$d(A, B) = d(B, A)$。

我们反复使用一个简单事实。如果$A$被分成部分$A_1, \dots, A_r$，$B$被分成部分$B_1, \dots, B_s$，那么$e(A, B) = \sum_{i, j} e(A_i, B_j)$，所以
$$ d(A, B) = \sum_{i=1}^r \sum_{j=1}^s \frac{\lvert A_i \rvert \, \lvert B_j \rvert}{\lvert A \rvert \, \lvert B \rvert} \, d(A_i, B_j) . $$ {#eq:szrl-density-mean}
一个块的密度是其各部分密度的加权平均。

## 偶灰对

::: definition def:szrl-regular-pair (正则对)
设 $\varepsilon > 0$，设 $A$ 和 $B$ 为图 $G$ 的非空顶点集。若 pair $(A, B)$ 是一个 **ε-正则对**，则
$$ \lvert d(X, Y) - d(A, B) \rvert \le \varepsilon $$
对于所有满足$X \subseteq A$和$Y \subseteq B$的集合，且具有$\lvert X \rvert \ge \varepsilon \lvert A \rvert$和$\lvert Y \rvert \ge \varepsilon \lvert B \rvert$的情况。如果该配对不是$\varepsilon$-正则的，则称具有$X$和$Y$这些大小且满足$\lvert d(X, Y) - d(A, B) \rvert > \varepsilon$的集合构成一个*见证*。
:::

数$\varepsilon$有两个作用：表示允许的误差，并说明哪些集合大到够算。所以一个$\varepsilon$-正则对也是$\varepsilon'$-正则的，只要$\varepsilon' \ge \varepsilon$。当$\varepsilon \ge 1$时，每一对都是$\varepsilon$-正则的，因为密度在$[0, 1]$中。@fig:szrl-regular-pair比较两个密度约为$\frac{1}{2}$的对。

::: figure fig:szrl-regular-pair {fig=d7-szrl-regular-pair width=0.95}
两对顶点集$(A, B)$各有32个、32个顶点，作为矩阵的块。行是$A$，列是$B$。（a）每个格子为黑的概率为$\frac{1}{2}$。1024个格子中有517个黑格，所以密度为0.505。方框标出$X$和$Y$，各含12个顶点，其密度为0.528。（b）两个四分之一区域为黑，所以密度为$\frac{1}{2}$。方框标出$X$和$Y$，各含12个顶点，其密度为1。
:::

没有边相连的一对、包含所有边的对，以及只含两个单顶点的对，对每个$\varepsilon$都是$\varepsilon > 0$-正则的。图中第二对不是$\varepsilon$-正则的，对任何$\varepsilon < \frac{1}{2}$都不是，因为黑色四分之一区域中的两个集合构成见证。对随机点对，所有大集合的密度大致相同。

::: example ex:szrl-random (随机对)
设$A$和$B$各有$k$个顶点，以概率$\frac{1}{2}$连接任意$a \in A$与任意$b \in B$，所有选择相互独立。对固定的$X$和$Y$，若它们有$\varepsilon k$个或更多顶点，则密度$d(X, Y)$是至少$\varepsilon^2 k^2$个独立选择的平均值。由@thm:hoeffding，它与$\frac{1}{2}$相差超过$\frac{\varepsilon}{2}$的概率至多为$2 e^{-\varepsilon^4 k^2/2}$。对$(X, Y)$至多有$4^k$个，且$4^k$比$e^{\varepsilon^4 k^2/2}$增长得慢得多。所以对固定的$\varepsilon$和大的$k$，这对以接近1的概率为$\varepsilon$-正则。@exr:szrl-random-pair给出了细节。
:::

## 正则对的大子集

正则对的大子集仍是正则的，只是参数略差一些。这称为切分。

::: lemma lem:szrl-slicing (切分)
设$0 < \varepsilon \le \alpha \le 1$，并设$(A, B)$为$\varepsilon$-正则对。设$A' \subseteq A$和$B' \subseteq B$，满足$\lvert A' \rvert \ge \alpha \lvert A \rvert$和$\lvert B' \rvert \ge \alpha \lvert B \rvert$。则$\lvert d(A', B') - d(A, B) \rvert \le \varepsilon$，且$(A', B')$对$\varepsilon' = \max \left( \frac{\varepsilon}{\alpha}, 2 \varepsilon \right)$是$\varepsilon'$-正则的。
:::

::: proof
第一个结论就是定义，因为$\alpha \ge \varepsilon$。对于第二个结论，设$X \subseteq A'$和$Y \subseteq B'$，满足$\lvert X \rvert \ge \varepsilon' \lvert A' \rvert$和$\lvert Y \rvert \ge \varepsilon' \lvert B' \rvert$。则$\lvert X \rvert \ge \frac{\varepsilon}{\alpha} \cdot \alpha \lvert A \rvert = \varepsilon \lvert A \rvert$，同样有$\lvert Y \rvert \ge \varepsilon \lvert B \rvert$。所以$\lvert d(X, Y) - d(A, B) \rvert \le \varepsilon$。由第一个结论，$d(X, Y)$与$d(A', B')$之差至多为$2 \varepsilon \le \varepsilon'$。
:::

例如，设$(A, B)$为0.01-正则。取$A$和$B$的一半，得到的对是0.02-正则的。取各有十分之一顶点的部分，得到的对是0.1-正则的，其密度仍与$d(A, B)$相差至多0.01。对于小于$\varepsilon \lvert A \rvert$的部分，我们什么也不知道。

## 大多数顶点的度数都典型

在密度为$d$的一对中，$A$中的一个顶点在$B$中平均有$d \lvert B \rvert$个邻点。在正则对中，几乎所有顶点都接近这个数，即使只看$B$的一个大子集中的邻点也是如此。对顶点$v$，设$N(v)$为其邻点集。

::: lemma lem:szrl-degrees (典型度数)
设$(A, B)$是密度为$d$的$\varepsilon$-正则对，并设$Y \subseteq B$满足$\lvert Y \rvert \ge \varepsilon \lvert B \rvert$。则$a \in A$中满足$\lvert N(a) \cap Y \rvert < (d - \varepsilon) \lvert Y \rvert$的顶点少于$\varepsilon \lvert A \rvert$个，$a \in A$中满足$\lvert N(a) \cap Y \rvert > (d + \varepsilon) \lvert Y \rvert$的顶点少于$\varepsilon \lvert A \rvert$个。
:::

::: proof
设$X$为具有第一个性质的顶点集。若$X$非空，则$e(X, Y) = \sum_{a \in X} \lvert N(a) \cap Y \rvert < (d - \varepsilon) \lvert X \rvert \, \lvert Y \rvert$，所以$d(X, Y) < d - \varepsilon$。由正则对的定义，$\lvert X \rvert < \varepsilon \lvert A \rvert$。第二个结论同理可证。
:::

大多数应用都从这个引理开始。第五章用它来证明计数引理。

::: pitfall pit:szrl-small-sets (单个顶点可能不好)
正则对对 klein 集合什么也没说，对单个顶点也什么也没说。取一对顶点数各为100的完全对，删除一个顶点$a$处的全部100条边。新对的密度为0.99。它是0.1-正则的，因为$a$至多是含至少10个顶点的集合$X$的十分之一，所以对每个$Y$都有$d(X, Y) \ge 0.9$。但$a$一个邻点也没有。用正则对的论证必须先去引度数不好的顶点。
:::

::: check chk:szrl-regular-pairs
1. 设$A$和$B$各有4个顶点，它们之间的边构成一个完美匹配。求$d(A, B)$，并找出一个见证，说明这对不是$\frac{1}{4}$-正则的。
2. 由密度的定义证明@eq:szrl-density-mean。
3. 配对 $(A, B)$ 在密度为 0.6 的情况下是 0.05-正则的，且与 $\lvert A \rvert = \lvert B \rvert = 1000$ 相关。设 $Y \subseteq B$ 有 200 个顶点。关于在 $Y$ 中邻居少于 110 个的 $A$ 的顶点数量，你能说些什么？如果 $Y$ 有 40 个顶点呢？
:::
