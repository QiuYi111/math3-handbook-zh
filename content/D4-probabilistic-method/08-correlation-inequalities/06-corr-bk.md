---
title: 不相交发生
---

两个递增事件同时发生的概率，至少与它们各自发生概率的乘积一样大。如果改为要求它们发生在互不相交的点集上，则概率会低于乘积。

## 两个事件的不相交发生

::: definition def:corr-disjoint-occurrence (不相交发生)
设 $n \ge 0$，且设 $\mathcal{A}, \mathcal{B}$ 是 $[n]$ 的子集族。当存在不相交的集合 $K, L \subseteq [n]$，使得每个满足 $T \cap K = S \cap K$ 的 $T$ 都属于 $\mathcal{A}$，且每个满足 $T \cap L = S \cap L$ 的 $T$ 都属于 $\mathcal{B}$ 时，集合 $S \subseteq [n]$ 属于 $\mathcal{A} \square \mathcal{B}$。族 $\mathcal{A} \square \mathcal{B}$ 是 $\mathcal{A}$ 和 $\mathcal{B}$ 的*不相交出现*。
:::

::: lean def:corr-disjoint-occurrence
:::

无论其他点如何，$K$中的点都能保证$S$属于$\mathcal{A}$，$L$中的点能保证$\mathcal{B}$。总有$\mathcal{A} \square \mathcal{B} \subseteq \mathcal{A} \cap \mathcal{B}$；取$T = S$即可。若$\mathcal{A} = \mathcal{P}([n])$，则$K = \emptyset$可行，并且$\mathcal{A} \square \mathcal{B} = \mathcal{B}$。

对于上闭集，$S \in \mathcal{A} \square \mathcal{B}$当且仅当存在不相交的集合$K \in \mathcal{A}$和$L \in \mathcal{B}$使$S$成立。事实上，若$K$能保证$\mathcal{A}$，则$T = S \cap K$表明$S \cap K \in \mathcal{A}$。反之，若$K \subseteq S$属于$\mathcal{A}$，则每个满足$T \cap K = K$的$T$都属于$\mathcal{A}$，且满足$K$。该程序包采用这种形式，并逐一检验$S$分成$K$和$S \setminus K$的每一种分法。

::: example ex:corr-box-sizes (四个点中选出两对)
设$n = 4$，设$\mathcal{A}$为至少含$2$个元素的集合构成的上闭集。一个集合若包含两个不相交的、大小为$2$的子集，则该集合属于$\mathcal{A} \square \mathcal{A}$，所以$\mathcal{A} \square \mathcal{A} = \{[4]\}$。在均匀测度$\mu(\mathcal{A}) = 11/16$下，$\mu(\mathcal{A} \square \mathcal{A}) = 1/16 \le (11/16)^2$，而$\mu(\mathcal{A} \cap \mathcal{A}) = 11/16$。
:::

## van den Berg与Kesten的不等式

::: theorem thm:corr-bk (van den Berg与Kesten的不等式) {lean="none: the van den Berg-Kesten inequality is not in Mathlib; the proof is long"}
设$n \ge 0$，设$p = (p_1, \dots, p_n)$，其中每个$p_i$都在$[0, 1]$中，且设$\mathcal{A}, \mathcal{B}$为$[n]$的子集构成的上闭集。则
$$ \mu_p(\mathcal{A} \square \mathcal{B}) \le \mu_p(\mathcal{A}) \, \mu_p(\mathcal{B}) . $$ {#eq:corr-bk}
:::

J. van den Berg与H. Kesten在1985年证明了该定理[@vandenbergkesten1985]。这里不给出证明。该程序包的测试用随机的乘积测度，在$300$对随机的上闭集上检验@eq:corr-bk，其中$n \le 7$。

两位作者问：@eq:corr-bk是否对所有集族成立，而不仅限于上闭集？D. Reimer在2000年证明了这一点[@reimer2000]，所以该不等式对乘积测度下的任意两个事件都成立。本书不给出他的证明。对于一个上闭集和一个下闭集，$\mathcal{A} \square \mathcal{B} = \mathcal{A} \cap \mathcal{B}$（@chk:corr-bk），所以Reimer定理包含关于集族的@prop:corr-decreasing。

## 一个盒子的穿越

P3以概率$p$使一个$L \times L$格点网格的每条边开放，并问是否存在从左到右的开放路径（@ex:indep-percolation）。用种子$8$和$400$个样本，对$p = 1/2$和$L = 10$，它得到穿越的比例$0.527$。

设事件$H$表示存在开放穿越。它关于开放边集合是递增的，事件$H \square H$表示存在两条没有公共边的穿越。由@thm:corr-bk，存在两条边不相交的开放穿越的概率至多为$\mathbb{P}(H)^2$。对于@fig:corr-bk，程序给每条开放边赋予容量$1$，用增广路径求最大流，从而找出边不相交的开放穿越的最大条数。

::: figure fig:corr-bk {fig=d4-corr-bk width=1}
在$10 \times 10$格点网格上取$p = 1/2$的键渗流样本（种子13）；开放边为灰色。两条从左到右的开放穿越用两种颜色表示，它们没有公共边。在$1000$个样本（种子5）中，$541$个有开放穿越，$111$个有两条边不相交的开放穿越，并且$0.111 \le 0.541^2 \approx 0.293$，正如@thm:corr-bk所说。
:::

估计值$0.541$在抽样误差范围内与P3的估计值$0.527$一致；标准误约为$0.016$和$0.025$。界$0.293$与$0.111$相差很远。盒子的穿越是H. Kesten在1980年证明$\mathbb{Z}^2$上边渗流的临界概率为$1/2$时所用的主要工具[@kesten1980]。

::: check chk:corr-bk
1. 设$\mathcal{A}$为上集，$\mathcal{D}$为下集。证明$\mathcal{A} \square \mathcal{D} = \mathcal{A} \cap \mathcal{D}$。提示：对于$S \in \mathcal{A} \cap \mathcal{D}$，取$K = S$和$L = [n] \setminus S$。
2. 设 $n = 3$，$\mathcal{A} = \{S : 1 \in S\}$ 和 $\mathcal{B} = \{S : 2 \in S\}$。求 $\mathcal{A} \square \mathcal{B}$，并比较 $\mu_p(\mathcal{A} \square \mathcal{B})$ 与 $\mu_p(\mathcal{A}) \, \mu_p(\mathcal{B})$。
3. 哪些上闭集 $\mathcal{A}$ 满足 $\mathcal{A} \square \mathcal{A} = \mathcal{A}$？
:::
