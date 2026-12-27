---
title: FKG 与 Holley 的不等式
---

在物理中，$[n]$的点是位置，相邻的位置倾向于处于相同状态。因此这些点不是独立的，哈里斯不等式不适用。本节证明此类测度的正相关性。

取顶点为$1, 2, 3$、边为$12$和$23$的路径。给每个集合$S \subseteq [3]$赋权$w(S) = 2^{e(S)}$，其中$e(S)$是两端都在$S$中的边数，并令$\mu(S) = w(S)/13$。

@fig:corr-fkg的测度不是乘积测度，因为$w(\{1\}) \, w(\{2\}) = 1 < 2 = w(\{1, 2\}) \, w(\emptyset)$；而乘积测度会使@eq:corr-lsm取等号。但它是对数超模的。两端都在$S$中或都在$T$中的边，两端也在$S \cup T$中；两端既在$S$中又在$T$中的边，两端也在$S \cap T$中。因此$e(S \cup T) + e(S \cap T) \ge e(S) + e(T)$，且@eq:corr-lsm对$w$成立。事件$1 \in S$和$3 \in S$都是递增事件，各自满足$\mu = 8/13$，并且正相关：$5/13 = 65/169 \ge 64/169$。

::: figure fig:corr-fkg {fig=d4-corr-fkg width=1}
(a) 路径$1, 2, 3$。(b) 立方体$\mathcal{P}([3])$上的权重$w(S) = 2^{e(S)}$：$123$取$4$，$12$和$23$取$2$，其余五个集合取$1$，总和为$13$。同时包含$1$和$3$的集合$13$和$123$用强调色标出，且$\mu(\text{both}) = 5/13 \ge (8/13)^2$。
:::

## FKG 不等式

下面的定理称为**FKG不等式**，以 Fortuin、Kasteleyn 和 Ginibre 的名字命名。

::: theorem thm:corr-fkg (FKG 不等式)
设$n \ge 0$，设$\mu$是$\mathcal{P}([n])$上的对数超模概率测度，$\mu$下的期望记为$\mathbb{E}$。设$f, g \colon \mathcal{P}([n]) \to \mathbb{R}$同时递增或同时递减。则$\mathbb{E}[fg] \ge \mathbb{E}[f] \, \mathbb{E}[g]$。
:::

::: proof
对于递减的$f$和$g$，把递增情形应用于$-f$和$-g$。因此设$f$和$g$递增。

先设$f \ge 0$和$g \ge 0$。令$\alpha = \mu f$，$\beta = \mu g$，$\gamma = \mu f g$，$\delta = \mu$。由@eq:corr-lsm，对所有$S, T$有$\mu(S) \, \mu(T) \le \mu(S \cup T) \, \mu(S \cap T)$；又因$f$和$g$递增，有$0 \le f(S) \le f(S \cup T)$和$0 \le g(T) \le g(S \cup T)$。这些不等式中的数都不小于$0$，相乘得
$$ \alpha(S) \, \beta(T) = \mu(S) \mu(T) f(S) g(T) \le \mu(S \cup T) \mu(S \cap T) f(S \cup T) g(S \cup T) = \gamma(S \cup T) \, \delta(S \cap T) . $$
所以@eq:corr-four-hyp成立。将$\mathcal{A} = \mathcal{B} = \mathcal{P}([n])$代入@thm:corr-four-functions中，则得$\mathcal{A} \vee \mathcal{B} = \mathcal{A} \wedge \mathcal{B} = \mathcal{P}([n])$，而@eq:corr-four变为$\mathbb{E}[f] \, \mathbb{E}[g] \le \mathbb{E}[fg] \cdot 1$。

一般的，取常数$a, b$使$f + a \ge 0$和$g + b \ge 0$；它们存在，因为$\mathcal{P}([n])$是有限的。函数$f + a$和$g + b$递增，且
$$ \mathbb{E}[(f + a)(g + b)] - \mathbb{E}[f + a] \, \mathbb{E}[g + b] = \mathbb{E}[fg] - \mathbb{E}[f] \, \mathbb{E}[g] , $$
因为$\mu$的总质量为$1$。上面的情形就给出了结论。
:::

::: lean thm:corr-fkg
:::

乘积测度总是对数超模的（@sec:corr-four-functions），所以@thm:corr-fkg包含@thm:corr-harris。与@prop:corr-decreasing相同，在对数超模测度下，一个递增函数和一个递减函数负相关。

@fig:corr-fkg的测度是一个具有正耦合的小型*伊辛模型*。一般的，设$h_1, \dots, h_n$为实数，且对$i < j$有$J_{ij} \ge 0$，并设$\mu(S)$与$\exp\big(\sum_{i \in S} h_i + \sum_{i < j, \ i, j \in S} J_{ij}\big)$成正比。上面关于$e(S)$的论证表明$\mu$是对数超模的，因为每个$J_{ij}$至少为$0$。该软件包的测试抽取$1000$个这样的测度，满足$n \le 6$，检查@eq:corr-lsm，并检查随机上集的间隙。

## 霍利不等式

FKG 不等式比较一个测度下的两个函数。Holley 不等式比较两个测度下的一个函数。

::: theorem thm:corr-holley (霍利不等式)
设$n \ge 0$，设$\mu_1, \mu_2$是$\mathcal{P}([n])$上的概率测度，满足
$$ \mu_1(S) \, \mu_2(T) \le \mu_1(S \cap T) \, \mu_2(S \cup T) \qquad \text{for all } S, T \subseteq [n] . $$ {#eq:corr-holley}
则对每个上集$\mathcal{U}$，有$\mu_1(\mathcal{U}) \le \mu_2(\mathcal{U})$；对每个递增的$f$，有$\sum_S \mu_1(S) f(S) \le \sum_S \mu_2(S) f(S)$。
:::

::: proof
设$\mathcal{U}$为上集。若$\mathcal{U}$为空，则两边均为$0$，所以设$\mathcal{U}$非空；于是$[n] \in \mathcal{U}$。将@thm:corr-four-functions应用于$\alpha = \delta = \mu_1$，$\beta = \gamma = \mu_2$，$\mathcal{A} = \mathcal{U}$和$\mathcal{B} = \mathcal{P}([n])$。假设@eq:corr-four-hyp就是@eq:corr-holley。当$S \in \mathcal{U}$时，并$S \cup T$在$\mathcal{U}$中；又因$S = S \cup \emptyset$，所以$\mathcal{A} \vee \mathcal{B} = \mathcal{U}$。每个集合$T$都是$[n] \cap T$，所以$\mathcal{A} \wedge \mathcal{B} = \mathcal{P}([n])$。于是@eq:corr-four变为$\mu_1(\mathcal{U}) \cdot 1 \le \mu_2(\mathcal{U}) \cdot 1$。

设$f$为递增函数，其值为$t_0 < t_1 < \dots < t_r$。则
$$ f = t_0 + \sum_{k=1}^{r} (t_k - t_{k-1}) \, \mathbf{1}_{\mathcal{U}_k} , \qquad \mathcal{U}_k = \{ S : f(S) \ge t_k \} , $$
并且每个$\mathcal{U}_k$都是上集，因为$f$递增。系数$t_k - t_{k-1}$为正，所以第一部分推出第二部分。
:::

::: lean thm:corr-holley
:::

霍利不等式给出了@prop:gnp-monotone-coupling的另一种证明：对于$p \le q$，测度$\mu_p$和$\mu_q$满足@eq:corr-holley（@exr:corr-holley-monotone）。它也再次给出了FKG不等式（@exr:corr-holley-to-fkg）。

::: pitfall pit:corr-holley-order (两个测度的顺序)
条件@eq:corr-holley不对称：$\mu_2$在上集上占优，它位于并集一方。在$\mathcal{P}([1])$上，令$\mu = (1, 0)$和$\nu = (1/2, 1/2)$定义在$(\emptyset, \{1\})$上。数对$\mu_1 = \mu$，$\mu_2 = \nu$满足该条件；数对$\mu_1 = \nu$，$\mu_2 = \mu$在$S = \{1\}$，$T = \emptyset$处不满足。
:::

## 分配格 {#sec:corr-link-d2 link=D2}

D2 定义了格：一种偏序，其中任意两个元素都有最小上界（称为并）和最大下界（称为交）。当交对并满足分配律，即在$\mathcal{P}([n])$中$\cap$对$\cup$满足分配律时，称它为*分配格*。根据 Birkhoff 的一个定理，每个有限分配格都同构于一个对并和交封闭的集合族。因此由@exr:corr-four-sublattice，四函数定理和 FKG 不等式在每个有限分配格上都成立，其中用并代替$\cup$，用交代替$\cap$ [@alon2016]。

::: check chk:corr-fkg
1. $\emptyset$、$\{1\}$、$\{2\}$、$[2]$这四个集合上的均匀测度是对数超模的吗？$\{1\}$和$\{2\}$上的均匀测度是对数超模的吗？
2. 在证明@thm:corr-fkg时，为何必须先确保$f$和$g$至少为$0$，才能将不等式相乘？
3. 设$\mu$为@fig:corr-fkg中的测度。事件$2 \in S$和$1 \notin S$是正相关还是负相关？
:::
