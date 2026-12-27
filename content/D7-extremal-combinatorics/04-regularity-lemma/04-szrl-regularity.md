---
title: 正则引理
---

## 能量增长法的证明

::: theorem thm:szrl-regularity (Szemerédi 的正则性引理)
设$0 < \varepsilon \le 1$，且设$m_0 \ge 1$为整数。存在整数$M = M(\varepsilon, m_0)$，具有如下性质：设$G$是一个有$n \ge 1$个顶点的图，设$\mathcal{P}_0$是其顶点集的一个划分，至多有$m_0$个部分。则存在一个$\varepsilon$-正则划分，它细化$\mathcal{P}_0$，且至多有$M$个部分。

特别地，对于$m_0 = 1$：每一个图都有一个$\varepsilon$-正则划分，至多包含$M(\varepsilon, 1)$个部分。
:::

::: proof
计划：只要划分不是正则的，我们就应用@lem:szrl-energy-boost。能量的上界给出了步数的上界，这又给出了部分数的上界。

若$\mathcal{P}_s$有定义且不是$\varepsilon$-正则的，则令$\mathcal{P}_{s+1}$为由@lem:szrl-energy-boost得到的$\mathcal{P}_s$的细化。则$q(\mathcal{P}_{s+1}) > q(\mathcal{P}_s) + \varepsilon^5$。由@eq:szrl-energy-range，对每个使$\mathcal{P}_s$有定义的$s$，都有$s \, \varepsilon^5 \le q(\mathcal{P}_s) - q(\mathcal{P}_0) \le 1$。所以$s \le \varepsilon^{-5}$，过程在至多$S = \lfloor \varepsilon^{-5} \rfloor$步后停止，得到一个$\varepsilon$-正则划分。

定义$k_0 = m_0$和$k_{s+1} = k_s \, 2^{k_s + 1}$。函数$k \, 2^{k+1}$随$k$增长，所以由归纳法，$\mathcal{P}_s$至多有$k_s$个部分。$k_s$中的数随$s$增长，所以$M = k_S$是一个只依赖于$\varepsilon$和$m_0$的上界。
:::

这个定理就是**Szemerédi 的正则性引理**。带有给定划分$\mathcal{P}_0$的形式经常需要。例如，若$G$是二部图，两部分为$A$和$B$，则取$\mathcal{P}_0 = \{A, B\}$，结果的每一部分都位于同一侧内。

@fig:szrl-iteration展示了某个程序运行时的能量变化，该程序每一步切割一对部分。它始终远离上限1。

::: figure fig:szrl-iteration {fig=d7-szrl-iteration width=0.8}
@sec:szrl-computing中程序每一步之后的能量。该图是随机图，有240个顶点，包含三个隐藏组，每组80个顶点，如@fig:szrl-opening所示。这些划分的部分数依次为1、4、6、8、10、12和14。位于0.311处的虚线是隐藏组的能量。位于0.470处的直线是密度$d(V, V)$，它是任何划分对应能量的上界。位于1处的直线是证明中的上限。
:::

由引理得到的分区大小可能不同。对许多应用来说这并不方便，所以我们现在把各部分做成同样大小。

## 相等的部分

::: definition def:szrl-equitable (均衡划分)
有限集的**均衡划分**是一种划分，其中任意两个部分的大小之差至多为1。
:::

如果$n$个元素的均衡划分有$k$个部分，那么每部分有$\lfloor n/k \rfloor$或$\lceil n/k \rceil$个元素。对于均衡划分，我们可以用配对数代替权重。

::: theorem thm:szrl-equitable (等分正则引理)
设$0 < \varepsilon \le 1$，且设$m_0 \ge 1$为整数。存在整数$M = M(\varepsilon, m_0)$，具有如下性质：每个有$n \ge m_0$个顶点的图，其顶点集都有一个均衡划分$\{V_1, \dots, V_k\}$，满足$m_0 \le k \le M$，并且在$k^2$个有序对$(V_i, V_j)$中，至多有$\varepsilon k^2$个不是$\varepsilon$-正则的（其中允许$i = j$）。
:::

::: lemma lem:szrl-equalize (使各部分大小相等)
设$\mathcal{Q}$是一个有$n$个顶点的图的顶点集的一个划分，且$\mathcal{Q}$至多有$\ell$个部分。设$1 \le K \le n$为整数。则存在一个均衡划分$\mathcal{R}$，它恰好有$K$个部分，并满足$q(\mathcal{R}) \ge q(\mathcal{Q}) - \frac{4 \ell}{K}$。
:::

::: proof
计划：我们把顶点依次排成一列，一部分接一部分，再把这一列切成$K$个长度几乎相等的块。只有少数块会与$\mathcal{Q}$的两个部分相交。

设$n = K s + r$，其中$0 \le r < K$且$s \ge 1$。将顶点一部分接一部分地排成一列。把这一列切成$r$个含$s + 1$个顶点的块和$K - r$个含$s$个顶点的块，这就得到$\mathcal{R}$。一个不包含在$\mathcal{Q}$的某个部分内的块，必包含一个部分结束、下一个部分开始的位置。所以这样的块至多有$\ell - 1$个。设$U$为这些块的并。则$\lvert U \rvert \le \ell (s + 1) \le 2 \ell s \le \frac{2 \ell n}{K}$。

设$\mathcal{S}$为$\mathcal{Q}$和$\mathcal{R}$的公共细化。由@lem:szrl-energy-pair得$q(\mathcal{S}) \ge q(\mathcal{Q})$。现在比较$\mathcal{S}$与$\mathcal{R}$。$\mathcal{R}$中位于$U$外的两部分$R$和$R'$也是$\mathcal{S}$的部分，对两个能量的贡献相同。对其余每一对$(R, R')$，它对$q(\mathcal{S})$的贡献至多为$\lvert R \rvert \, \lvert R' \rvert / n^2$，而对$q(\mathcal{R})$的贡献至少为0。满足$R \subseteq U$或$R' \subseteq U$的对的总权重至多为$2 \lvert U \rvert n / n^2$。因此$q(\mathcal{S}) - q(\mathcal{R}) \le \frac{2 \lvert U \rvert}{n} \le \frac{4 \ell}{K}$。
:::

::: proof (@thm:szrl-equitable的证明)
计划如下：每一步用@lem:szrl-energy-boost进行细化，增加的量超过$\frac{\varepsilon^5}{4}$。然后用@lem:szrl-equalize使各部分大小相等，至多损失这一增量的一半。如果图太小，无法进行一步，就取单顶点划分。

设 $c = \lceil 32 \, \varepsilon^{-5} \rceil$。定义 $k_0 = m_0$ 和 $k_{s+1} = c \, k_s \, 2^{k_s + 1}$，并设 $S = \lfloor 8 \varepsilon^{-5} \rfloor$ 和 $M = k_S$。这些数仅依赖于 $\varepsilon$ 和 $m_0$，且 $k_0 < k_1 < \dots$

若$n \le M$，则取单顶点划分。它有$k = n \ge m_0$个部分，且所有对都是$\varepsilon$-正则的。

设$n > M$。从一个有$k_0 = m_0$个部分的均衡划分$\mathcal{P}_0$开始。假设$\mathcal{P}_s$是一个恰有$k = k_s$个部分的均衡划分，其中$s \le S$。如果它的有序对中至多有$\varepsilon k^2$个不是$\varepsilon$-正则的，我们就停止。否则，每个部分至少有$\lfloor n/k \rfloor \ge \frac{n}{2k}$个顶点，因为$n \ge k$。所以不规则对的总权重超过$\varepsilon k^2 \cdot \frac{1}{4k^2} = \frac{\varepsilon}{4}$。由@eq:szrl-boost可知，存在$\mathcal{P}_s$的一个细化$\mathcal{Q}$，它至多有$\ell = k \, 2^{k+1}$个部分，且$q(\mathcal{Q}) > q(\mathcal{P}_s) + \frac{\varepsilon^5}{4}$。若$s < S$，我们对@lem:szrl-equalize应用$K = k_{s+1} = c \ell \le M < n$，得到一个有$k_{s+1}$个部分的均衡划分$\mathcal{P}_{s+1}$，且
$$ q(\mathcal{P}_{s+1}) \ge q(\mathcal{Q}) - \frac{4}{c} > q(\mathcal{P}_s) + \frac{\varepsilon^5}{4} - \frac{\varepsilon^5}{8} = q(\mathcal{P}_s) + \frac{\varepsilon^5}{8} . $$

假设该过程对所有$s \le S$都不停止。那么$\mathcal{P}_S$有一个细化，其能量超过$S \frac{\varepsilon^5}{8} + \frac{\varepsilon^5}{4} > (S + 1) \frac{\varepsilon^5}{8} > 1$。这与@eq:szrl-energy-range矛盾。因此，该过程在某个$s \le S$处停止，且此时划分有$k_s$个部分，并满足$m_0 \le k_s \le M$。
:::

下界$m_0$很有用：$k$组$(V_i, V_i)$至多占所有组的$\frac{1}{m_0}$，因此当$m_0$足够大时，各部分内部的边可以忽略不计。下一个形式是我们与@prop:szrl-cleaning一起使用的。

::: corollary cor:szrl-equitable-weights (等大的部分与权重)
设$0 < \varepsilon \le 1$，并设$m_0 \ge 1$为整数。存在整数$M$，使得每个有$n \ge m_0$个顶点的图都有一个均衡划分：它分成$k$个部分，满足$m_0 \le k \le M$，按@def:szrl-regular-partition的定义是$\varepsilon$-正则的。每个部分至少有$\frac{n}{2M}$个顶点，至多有$\frac{2n}{m_0}$个顶点。
:::

::: proof
取@thm:szrl-equitable在$\frac{\varepsilon}{4}$和$m_0$处的划分。一个不是$\varepsilon$-正则的对也不是$\frac{\varepsilon}{4}$-正则的，所以这样的对至多有$\frac{\varepsilon}{4} k^2$个。由于$k \le n$，每个部分至少有$\lfloor n/k \rfloor \ge \frac{n}{2k}$个顶点，至多有$\lceil n/k \rceil \le \frac{2n}{k}$个顶点。所以每对的权重至多为$\frac{4}{k^2}$，而所有不规则对的总权重至多为$\varepsilon$。
:::

## 压缩图

::: definition def:szrl-reduced-graph (压缩图)
设$\{V_1, \dots, V_k\}$为图顶点集的一个划分，并设$\varepsilon > 0$和$\delta > 0$。参数为$\varepsilon$和$\delta$的**压缩图**$R$的顶点是$1, \dots, k$。两个不同顶点$i$和$j$在$R$中相邻，当且仅当对$(V_i, V_j)$是$\varepsilon$-正则的，且$d(V_i, V_j) \ge \delta$。
:::

不属于$R$边的$G$的边分为三种类型，如@fig:szrl-reduced所示。它们数量很少。

::: figure fig:szrl-reduced {fig=d7-szrl-reduced width=1}
一个有6个部分的划分及其压缩图，以示意图形式给出。（a）两个部分之间的色带表示它们之间所有的边，密度越大，颜色越深。压缩图忽略三种类型的边：部分内部的边（环）、不规则对（虚线），以及密度小的对（细线）。（b）压缩图中每个部分对应一个顶点，每个稠密的规则对对应一条边。
:::

::: proposition prop:szrl-cleaning (压缩图之外的边)
设$\{V_1, \dots, V_k\}$是一个有$n$个顶点的图$G$的顶点集的$\varepsilon$-正则划分，并对每个$i$设$\lvert V_i \rvert \le \beta n$。设$R$是参数为$\varepsilon$和$\delta$的压缩图。那么$G$中至多有$\frac{\beta + \varepsilon + \delta}{2} \, n^2$条边不在这样的两部分$V_i$和$V_j$之间：它们的符号$ij$是$R$的一条边。
:::

::: proof
各部分内部至多有$\frac{1}{2} \sum_i \lvert V_i \rvert^2 \le \frac{1}{2} \beta n \sum_i \lvert V_i \rvert = \frac{\beta}{2} n^2$条边。每个不规则对$\{V_i, V_j\}$（其中$i \ne j$）至多有$\lvert V_i \rvert \, \lvert V_j \rvert$条边，并在@def:szrl-regular-partition的和中按两种顺序各计一次。所以这些对至多有$\frac{\varepsilon}{2} n^2$条边。密度低于$\delta$的对至多有$\delta \sum_{i < j} \lvert V_i \rvert \, \lvert V_j \rvert \le \frac{\delta}{2} n^2$条边。
:::

因此，用正则性证明分三步。取$G$的一个正则划分。删除@prop:szrl-cleaning中的少数边。然后利用$R$进行工作：$R$的每条边代表一对，这一对的行为类似于密度至少为$\delta$的随机二部图。这就是第五章中删除引理的思路。

::: check chk:szrl-regularity
1. 对$\varepsilon = 0.1$，@thm:szrl-regularity的证明可能需要多少步？
2. 设$d(V, V) = \frac{1}{2}$且$m_0 = 1$。利用$d^2 \le d$证明该证明至多需要$\frac{1}{4} \varepsilon^{-5}$步。
3. 一个划分满足@thm:szrl-equitable，其中$\varepsilon = 0.01$，有$k = 200$个部分，且$n$能被200整除。取$\delta = 0.05$。压缩图之外的部分$\frac{n^2}{2}$中，边至多占多大比例？
:::
