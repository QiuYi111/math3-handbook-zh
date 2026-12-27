---
title: 随机图及集合族中的应用
---

章首的问题现在有了答案。设$Q$和$R$是定义在$[n]$上的图的递增性质，且$\mathbb{P}_p(R) > 0$。两者都是边集的上集，而$G(n, p)$是乘积测度，因此@thm:corr-harris给出
$$ \mathbb{P}_p(Q \mid R) = \frac{\mathbb{P}_p(Q \cap R)}{\mathbb{P}_p(R)} \ge \mathbb{P}_p(Q) . $$
对每个$n$和每个$p > 0$，知道图是连通的会使三角形出现的可能性不低于@ex:corr-g6中为$n = 6$得到的结果。

## 递减性质

没有三角形和是平面图（@def:plane-graph）都是递减性质：去掉一条边后，平面图仍可保持平面画法，也不会产生三角形。由两个下集的@thm:corr-harris，没有三角形且是平面图的概率至少为$\mathbb{P}_p(\text{no triangle}) \, \mathbb{P}_p(\text{planar})$。对$\binom{n}{3}$个三角形事件按@ex:corr-no-triangle使用@cor:corr-harris-product，右边至少为$(1 - p^3)^{\binom{n}{3}} \, \mathbb{P}_p(\text{planar})$。

## 相交家族

如果对所有$S, T \in \mathcal{A}$都有$S \cap T \ne \emptyset$（允许$S = T$），则称$[n]$的子集族$\mathcal{A}$是*相交的*；因此$\emptyset \notin \mathcal{A}$。包含点$1$的集合组成的族是相交族，共有$2^{n-1}$个集合。一个族不能同时包含一个集合和它的补集，所以相交族至多有$2^{n-1}$个集合。$k$个相交族的并集最多能有多大？

::: proposition prop:corr-kleitman-union (Kleitman 关于相交族的界)
设$n \ge 1$和$k \ge 1$，并设$\mathcal{A}_1, \dots, \mathcal{A}_k$是$[n]$的子集构成的相交族。则
$$ \Big| \bigcup_{i=1}^{k} \mathcal{A}_i \Big| \le 2^n - 2^{n-k} . $$ {#eq:corr-kleitman-union}
:::

::: proof
思路：把每个族扩充为极大相交族，证明这样的族是$2^{n-1}$个集合的上集，然后对补集应用@cor:corr-harris-product。

设$\mathcal{M}$是一个极大交集族：无法再添加任何集合进去。它非空，因为$[n]$与每一个非空集合相交。它是上闭集。若$S \in \mathcal{M}$且$S \subseteq T$，则$T$与$S$所交的每一个集合相交，且$T \ne \emptyset$，因此$\mathcal{M} \cup \{T\}$是交集族且$T \in \mathcal{M}$。它恰好包含每一对$\{S, [n] \setminus S\}$中的一个集合。它不可能同时包含两者，因为这两者互不相交。若$S \notin \mathcal{M}$，则$S = \emptyset$或$S$会遗漏某个$A \in \mathcal{M}$。在第一种情形下$[n] \setminus S = [n] \in \mathcal{M}$。在第二种情形下$A \subseteq [n] \setminus S$，因此$[n] \setminus S \in \mathcal{M}$，因为$\mathcal{M}$是上闭集。这些$2^n$集合构成$2^{n-1}$对这样的配对，因为$n \ge 1$，所以$|\mathcal{M}| = 2^{n-1}$。

每一个$\mathcal{A}_i$都包含在一个极大交集族$\mathcal{M}_i$中，把族扩大只会使并集变大。补集$\mathcal{M}_i^c = \mathcal{P}([n]) \setminus \mathcal{M}_i$是下闭集，每个包含$2^{n-1}$个集合。对均匀测度应用@cor:corr-harris-product，
$$ \frac{1}{2^n} \Big| \bigcap_{i=1}^{k} \mathcal{M}_i^c \Big| \ge \Big( \frac{1}{2} \Big)^k . $$
$\mathcal{M}_i$的并集是这个交集的补集，因此至多包含$2^n - 2^{n-k}$个集合。
:::

::: lean prop:corr-kleitman-union
:::

当$k \le n$时，该界可以达到：对$i = 1, \dots, k$，族$\{S : i \in S\}$的并集是与$[k]$相交的集合的全体，共有$2^n - 2^{n-k}$个。当$k > n$时，该界不是整数，@exr:corr-kleitman-sharp给出真正的最大值。

## 当假设不成立时

正相关需要对测度提出假设。具有两条边的最小均匀随机图说明了这一点。

::: example ex:corr-counterexample (一个不是对数超模的测度)
设基础集为三角形的三条边$1, 2, 3$，令$\mu$在三条边的三个图上均匀分布：三个图各含两条边，$\mu(\{1, 2\}) = \mu(\{1, 3\}) = \mu(\{2, 3\}) = 1/3$，其他集合满足$\mu(S) = 0$。这是$G(3, 2)$（@fig:corr-counterexample）。事件$\mathcal{A} = \{S : 1 \in S\}$和$\mathcal{B} = \{S : 2 \in S\}$是递增的，且$\mu(\mathcal{A}) = \mu(\mathcal{B}) = 2/3$。但$\mu(\mathcal{A} \cap \mathcal{B}) = \mu(\{1, 2\}) = 1/3 < 4/9$。该测度不是对数超模的：对$S = \{1, 2\}$和$T = \{1, 3\}$，有$\mu(S) \, \mu(T) = 1/9$，但$\mu(S \cup T) \, \mu(S \cap T) = 0$。
:::

::: figure fig:corr-counterexample {fig=d4-corr-counterexample width=1}
(a) 三条边的幂集上的测度@ex:corr-counterexample的权重：在$12$、$13$和$23$上为$1/3$，在其他集合上为$0$。(b) 三个含两条边的图，每个图中缺少的那条边用虚线表示。三个图中有两个含边$1$，两个含边$2$，但只有一个同时含两条边：$1/3 < (2/3)^2$。
:::

该程序包的测试计算@ex:corr-counterexample的差$1/3 - 4/9 = -1/9$，并检验该测度不满足@eq:corr-lsm。每条边的概率为$2/3$，但边数是固定的，这就造成了负相关。

::: check chk:corr-random-graphs
1. 事件“$G(n, p)$是连通的”与“$G(n, p)$是平面的”是正相关还是负相关？
2. 证明：包含至少$3$个元素的$[4]$的子集族是相交的。它是否是极大的？
3. 将测度@ex:corr-counterexample进行变换，使得给$\{1, 2\}$、$\{1, 3\}$、$\{2, 3\}$和$[3]$分别赋予权重$1/4$。这对$S = \{1, 2\}$、$T = \{1, 3\}$是否仍破坏@eq:corr-lsm？
:::
