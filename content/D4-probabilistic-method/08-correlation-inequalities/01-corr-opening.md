---
title: 递增事件会互相帮助吗？
---

从最小的情况开始。在$G(3, p)$中，三条边$12$、$13$和$23$各自独立地以概率$p$出现。设$C$为图连通的事件，$E$为$12$是一条边的事件。图至少有三条边中的两条时就连通，所以
$$ \mathbb{P}_p(C) = 3p^2(1 - p) + p^3 = 3p^2 - 2p^3 . $$
事件$C \cap E$要求边$12$出现，且另外两条边中至少出现一条，所以$\mathbb{P}_p(C \cap E) = p\big(1 - (1 - p)^2\big) = 2p^2 - p^3$。于是
$$ \mathbb{P}_p(C \cap E) - \mathbb{P}_p(C) \, \mathbb{P}_p(E) = 2p^2 - p^3 - 3p^3 + 2p^4 = 2p^2(1 - p)^2 \ge 0 . $$ {#eq:corr-g3}
这两个事件对每一个$p$都呈正相关。当添加边时，这两个事件依然成立。本节为此类事件命名。

## 有限集上的子集

设$n \ge 0$和$[n] = \{1, \dots, n\}$，满足$[0] = \emptyset$。幂集$\mathcal{P}([n])$（@def:power-set）有$2^n$个元素，且包含关系在其上构成一个偏序（@def:partial-order）。我们称$\mathcal{P}([n])$的子集为一个*族*。

本章中，$\mathcal{P}([n])$上的一个*测度*是一个函数$\mu \colon \mathcal{P}([n]) \to [0, \infty)$，总质量为$1$的测度称为概率测度。对族$\mathcal{A}$和函数$f$，我们写
$$ \mu(\mathcal{A}) = \sum_{S \in \mathcal{A}} \mu(S) , \qquad \mathbb{E}[f] = \sum_{S \subseteq [n]} \mu(S) \, f(S) , $$
其中测度$\mu$由上下文确定。所以概率测度是$[n]$的随机子集$R$的分布，即$\mu(\mathcal{A}) = \mathbb{P}(R \in \mathcal{A})$。

主要的例子是独立选取各元素所得的随机子集的分布。设$p = (p_1, \dots, p_n)$，其中每个$p_i$属于$[0, 1]$，并让每个$i$以概率$p_i$独立地属于$R$。则$R = S$的概率为
$$ \mu_p(S) = \prod_{i \in S} p_i \prod_{i \notin S} (1 - p_i) . $$ {#eq:corr-product}
这就是 N6（@def:fub-product-measure）中参数为$p_i$的伯努利分布律在$\{0, 1\}^n$上的乘积测度，按集合来解读。当每个$p_i = 1/2$时，它就是*均匀测度*$\mu(S) = 2^{-n}$，此时$\mu(\mathcal{A}) = |\mathcal{A}|/2^n$。当所有$p_i$都等于同一个数$p$时，我们仍记作$\mu_p$。

随机图$G(n, p)$（@def:gnp-model）就是这个空间。它的底集是所有$N = \binom{n}{2}$个顶点对的集合，一个图就是它的边所成的集合。所以$G(n, p)$是大小为$N$的集合的子集上的$\mu_p$，而图性质就是一个族。

## 上集与下集

::: definition def:corr-up-set (上集与下集)
设$n \ge 0$，$\mathcal{A}$是$[n]$的子集族。若$S \in \mathcal{A}$和$S \subseteq T \subseteq [n]$蕴含$T \in \mathcal{A}$，则称$\mathcal{A}$为**上集**；若$S \in \mathcal{A}$和$T \subseteq S$蕴含$T \in \mathcal{A}$，则称它为**下集**。若$S \subseteq T$蕴含$f(S) \le f(T)$，则称函数$f \colon \mathcal{P}([n]) \to \mathbb{R}$是*递增的*；若$S \subseteq T$蕴含$f(S) \ge f(T)$，则称它是*递减的*。
:::

::: lean def:corr-up-set
:::

用概率的语言说，上集就是*递增事件*，下集就是*递减事件*。一个族是上集，当且仅当它的指示函数$\mathbf{1}_{\mathcal{A}}$是递增函数。上集的补集$\mathcal{P}([n]) \setminus \mathcal{A}$是下集，因为若一个集合位于$\mathcal{A}$之外某集合的下方，它也位于$\mathcal{A}$之外。上集的并和交仍是上集。函数$f$是递减的，当且仅当$-f$是递增的。

::: example ex:corr-upsets (立方体上的上集)
@fig:corr-opening把$\mathcal{P}([3])$画成一个立方体。由包含$1$或同时包含$2$和$3$的集合构成的族$\mathcal{U}$是上集。它是同时包含$\{1\}$和$\{2, 3\}$的最小上集，称为由这两个集合*生成的上集*。元素个数至多为 1 的集合构成的族$\mathcal{D}$是下集。空族和全集族$\mathcal{P}([n])$既都是上集，也都是下集。对每个$i$，族$\{S : i \in S\}$是上集；对每个$k$，族$\{S : |S| \ge k\}$是上集。
:::

当$n \ge 2$时，族$\{S : |S| = 1\}$既不是上集也不是下集，因为它包含$\{1\}$，却不包含$\emptyset$和$\{1, 2\}$。

对于图，边集的上集就是第 4 章中的递增单调图性质（@def:gnp-monotone），但不要求重标号下不变。连通、包含三角形以及有完美匹配都是递增性质。不含三角形、平面性以及色数至多为$3$都是递减性质。当$n \ge 4$时，恰好有一个三角形既不是递增性质也不是递减性质。

在@fig:corr-opening中，上集和下集呈负相关：$\mu(\mathcal{U} \cap \mathcal{D}) = 1/8$小于$\mu(\mathcal{U}) \, \mu(\mathcal{D}) = 5/16$。

## 连通性与三角形

两个事件$\mathcal{A}$和$\mathcal{B}$在$\mu(\mathcal{A} \cap \mathcal{B}) \ge \mu(\mathcal{A}) \, \mu(\mathcal{B})$时称为*正相关*，当相反的不等式成立时称为*负相关*。对于函数，差距$\mathbb{E}[fg] - \mathbb{E}[f] \, \mathbb{E}[g]$是$f$与$g$的协方差（@def:covariance）。当$0 < \mu(\mathcal{B})$时，正相关表示$\mu(\mathcal{A} \cap \mathcal{B})/\mu(\mathcal{B}) \ge \mu(\mathcal{A})$：知道$\mathcal{B}$后，$\mathcal{A}$的可能性至少不会降低。

::: example ex:corr-g6 (G(6, p) 的连通性与三角形)
设$C$表示$G(6, p)$连通的事件，$T$表示它包含三角形的事件。程序遍历$6$个标号顶点上的全部$2^{15} = 32768$个图，并对每个边数$m$，统计属于$C$、属于$T$以及同时属于两者的图的个数。利用这些计数，每个概率都是关于$p$的多项式，如@eq:gnp-polynomial所示。当$p = 1/2$时，$\mathbb{P}_{1/2}(C) = 1669/2048 \approx 0.815$，$\mathbb{P}_{1/2}(T) = 26979/32768 \approx 0.823$，$\mathbb{P}_{1/2}(C \cap T) = 23133/32768 \approx 0.706$。乘积$\mathbb{P}_{1/2}(C) \, \mathbb{P}_{1/2}(T)$约为$0.671$，因此差距约为$0.035$。在给定$C$的条件下，图包含三角形的概率为$23133/26704 \approx 0.866$。@fig:corr-graph-events绘制了所有$p$值对应的曲线。
:::

::: figure fig:corr-graph-events {fig=d4-corr-graph-events width=1}
$G(6, p)$连通的概率（$C$）和它包含三角形的概率（$T$）用细线表示；两者同时发生的概率用实线表示；乘积$\mathbb{P}_p(C) \, \mathbb{P}_p(T)$用虚线表示。这些曲线来自对全部$32768$个图的精确计数。对所有$p$，实线都在虚线上方；差距在$p = 0.36$附近最大，约为$0.07$。
:::

图暗示了一个一般事实：在$G(n, p)$中，两个递增性质正相关。@sec:corr-harris证明了这一点对每一个乘积测度都成立。

并非每个自然测度都如此。设$N = \binom{n}{2}$和$1 \le m < N$。在均匀随机图$G(n, m)$（@def:gnp-model）中，两对不同的顶点$e \ne f$都成为边的概率为$\binom{N - 2}{m - 2}/\binom{N}{m} = m(m - 1)/(N(N - 1))$。这小于$(m/N)^2$，因为$(m - 1) N < m (N - 1)$。因此，"$e$是边"和"$f$是边"这两个递增事件是负相关的，所以正相关需要对测度作假设。对乘积测度，这个假设是@sec:corr-harris；@sec:corr-fkg给出了一个更弱的假设。

::: check chk:corr-opening
1. $[4]$ 中包含至少两个点 $1, 2, 3$ 的子集族是一个上集吗？遗漏 $4$ 的集合族是一个下集吗？
2. 证明上闭集与下闭集的交集不一定具有上闭性或下闭性。
3. 在$G(3, p)$中，设$A$为图至少有一条边的事件，$B$为图没有边的事件$13$。$A$与$B$是正相关还是负相关？
:::
