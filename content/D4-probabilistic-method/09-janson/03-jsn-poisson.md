---
title: 泊松范式
---

当$\Delta$相对于$\mu$很小时，Janson 不等式使$\mathbb{P}(X = 0)$接近$e^{-\mu}$。这是均值为$\mu$的泊松分布下$0$的概率（@def:poisson）。**泊松范式**这一规律是说：稀有事件之间若关联较弱，那么这些事件的发生次数就近似服从泊松分布。本节用 Brun 筛法中的和，对完整的分布证明这一规律。

## 布鲁恩筛法

设$A_1, \dots, A_m$为概率空间中的事件，令$X$表示其中发生的事件个数。对于$r \ge 1$，设
$$ S_r = \sum_{I \subseteq [m], \; \lvert I \rvert = r} \mathbb{P}\Big( \bigcap_{i \in I} A_i \Big) , $$ {#eq:jsn-sieve-sums}
并设$S_0 = 1$。发生的事件中，由$r$个事件组成的集合共有$\binom{X}{r}$个，因此$S_r = \mathbb{E} \binom{X}{r}$。

::: theorem thm:jsn-brun (布鲁恩筛法) {lean="none: Bonferroni bounds and the Poisson limit; the proof is long"}
1. 依照上述符号，对每个整数 $t \ge 0$，
$$ \sum_{j=0}^{2t+1} (-1)^j S_j \le \mathbb{P}(X = 0) \le \sum_{j=0}^{2t} (-1)^j S_j . $$ {#eq:jsn-bonferroni}
2. 设$\lambda \ge 0$。对每个$n$，令$X_n$表示某个有限事件族中发生的事件个数，其和记为$S_r(n)$。若对每个$r \ge 1$都有$S_r(n) \to \lambda^r / r!$成立，则对每个$k \ge 0$都有$\mathbb{P}(X_n = k) \to e^{-\lambda} \lambda^k / k!$成立。
:::

::: proof
1. 如同证明@thm:bonferroni一样，我们在空间的每一点上比较两边。设$s \ge 0$。若$X = 0$，则$\sum_{j=0}^{s} (-1)^j \binom{X}{j} = 1$。若$X \ge 1$，该和由@lem:ie-partial-binomial得$(-1)^s \binom{X - 1}{s}$。因此差值$\sum_{j=0}^{s} (-1)^j \binom{X}{j} - \mathbf{1}[X = 0]$在偶数$s$时至少为$0$，在奇数$s$时至多为$0$。取期望，以$s = 2t$和$s = 2t + 1$为依据。
2. 首先令 $\lambda > 0$。由于 $X^{\underline{r}} = r! \binom{X}{r}$，得 $\mathbb{E}[X_n^{\underline{r}}] = r! \, S_r(n) \to \lambda^r$。每个 $X_n$都有界，因此具有有限矩，且 @prop:gnp-factorial-moments给出了极限。现在令 $\lambda = 0$，则有 $\mathbb{P}(X_n \ge 1) \le \mathbb{E} X_n = S_1(n) \to 0$。所以 $\mathbb{P}(X_n = 0) \to 1$，且对 $k \ge 1$有 $\mathbb{P}(X_n = k) \to 0$。
:::

第 1 部分是@thm:bonferroni在概率上的情形，当$t = 0$时，它的下界就是并集上界。第 2 部分只需要关于事件集合的和。每个和都是若干交集概率之和，而这些交集概率通常可以通过这些集合的重叠情况来计算。

## 一个严格平衡图的副本

设图$H$有$v$个顶点、$e \ge 1$条边和$a_H$个自同构。如同第4章所述，$K_n$包含$N_H = n^{\underline{v}} / a_H$个$H$，而$X_H$是$G(n, p)$中的副本数量。

::: theorem thm:jsn-balanced-poisson (阈值处的副本数) {lean="none: rests on thm:jsn-brun"}
设$H$严格平衡（@def:gnp-balanced），设$c > 0$为常数，设$p = c \, n^{-v/e}$，且设$\lambda = c^e / a_H$。则$X_H$依分布收敛于均值为$\lambda$的泊松分布。
:::

::: proof
对于$K_n$中$H$的一个副本$F$，设$A_F$表示$F$的所有边都在$G(n, p)$中的事件。于是$X_H$就是对事件$A_F$的计数。固定$r \ge 1$。由@thm:jsn-brun可知，只需证明$S_r \to \lambda^r / r!$。令$S'_r$为求和式中关于两两顶点不交副本的$r$元组的那一部分，令$S''_r$为关于其余$r$元组的那一部分。

顶点不交的副本没有公共边，因此$r$个这样的副本出现的概率为$p^{re}$。两两不相交副本的有序$r$元组至多有$N_H^r$个。在$j < r$个副本之后，至少有$n - rv$个顶点空着，而它们至少能容纳$(n - rv)^{\underline{v}} / a_H$个副本。所以
$$ \Big( \frac{(n - rv)^{\underline{v}}}{a_H} \Big)^r p^{re} \le r! \, S'_r \le \big( N_H \, p^e \big)^r . $$
由于$n^v p^e = c^e$和$(n - rv)^{\underline{v}} / n^v \to 1$，两边都趋近于$\lambda^r$。

现在取$r$个不同的副本$H_1, \dots, H_r$，它们并非两两顶点不交，并按$H_1$与$H_2$共用一个顶点的顺序排列。设$F_j = H_1 \cup \dots \cup H_j$，并对有$v_F$个顶点和$e_F$条边的图$F$令$\varphi(F) = v_F - (v/e) \, e_F$。对于$j \ge 2$，令$K_j$为$H_j$中由$F_{j-1}$里的顶点和边构成的子图。加入$H_j$会增加$v - v_{K_j}$个顶点和$e - e_{K_j}$条边，所以
$$ \varphi(F_j) - \varphi(F_{j-1}) = -v_{K_j} + \frac{v}{e} \, e_{K_j} . $$
若$v_{K_j} = 0$或$K_j = H_j$，则$0$。否则，由于$H$是严格平衡的，有$e_{K_j} / v_{K_j} < e / v$，且该变化为负。又$\varphi(F_1) = 0$。图$K_2$有一个顶点，而且$K_2 \ne H_2$，因为若$H_2 \subseteq H_1$成立，就会得到$H_2 = H_1$。所以$\varphi(F_r) < 0$。

固定一个图$F$，令$b_F$为并集是$F$的$r$个$H$副本的集合个数。$K_n$中至多有$n^{v_F}$个$F$的副本。因此，并集同构于$F$的$r$元组对$S''_r$的贡献至多是$b_F \, n^{v_F} p^{e_F} = b_F \, c^{e_F} n^{\varphi(F)}$，而这项贡献趋于$0$。$r$个副本的并集至多有$rv$个顶点，因此只有有限多个图$F$会出现，于是$S''_r \to 0$。
:::

严格平衡的图是连通的，因为不连通图的某个连通分支的密度至少与整个图的密度相同。这就证明了@rem:gnp-poisson-copies。对于$K_4$，由@ex:gnp-balanced-families可知它是严格平衡的，而$p = c \, n^{-2/3}$给出均值为$c^6/24$的泊松分布。这就是@fig:smm-k4中虚线曲线所对应的极限。对于三角形，$p = c/n$给出均值$c^3/6$，如@prop:gnp-cycles-poisson中一样。@fig:jsn-poisson将一个抽样分布与其泊松极限作了比较。

::: figure fig:jsn-poisson {fig=d4-jsn-poisson width=1}
条形图表示$1000$个$G(200, 3/200)$的样本中（种子为 7）的三角形个数，点表示均值为$\mu = \binom{200}{3} p^3 = 4.4327$的泊松分布。$\mu$的极限是$c^3/6 = 4.5$。样本均值为$4.515$，两种分布的峰值都在$4$处，总变差距离（@def:total-variation）为$0.040$。有$0.012$比例的样本不含三角形，而理论值为$e^{-\mu} = 0.0119$。
:::

## 再次讨论孤立顶点

::: proposition prop:jsn-isolated (用筛法找出孤立顶点) {lean="none: rests on thm:jsn-brun"}
设$c$为一个实常数，设$p = (\ln n + c)/n$，设$X$为图$G(n, p)$的孤立顶点个数。则对每个$r \ge 1$，有$S_r \to e^{-cr} / r!$，且$X$依分布收敛于均值为$e^{-c}$的泊松分布。
:::

::: proof
设事件$A_u$表示顶点$u$是孤立的。对于顶点集的一个$r$元组$I$，当与$I$相交的$r(n - r) + \binom{r}{2} = rn - r(r+1)/2$对顶点都不是边时，所有满足$u \in I$的$A_u$都发生。所以
$$ S_r = \binom{n}{r} (1 - p)^{rn - r(r+1)/2} , $$ {#eq:jsn-isolated-sums}
这就是@eq:gnp-isolated-moment除以$r!$。由于$\ln(1 - p) = -p + O(p^2)$且$n p^2 \to 0$，$1 - p$的幂的对数为$-r \ln n - rc + o(1)$。又$\binom{n}{r} n^{-r} \to 1/r!$。因此$S_r \to e^{-cr}/r!$，再结合@thm:jsn-brun的第 2 部分与$\lambda = e^{-c}$，证明完成。
:::

这是@thm:gnp-isolated-poisson的第二个证明。@thm:jsn-brun的第一部分也给出了固定$n$的界。对于$n = 1000$和$c = 0$，@eq:jsn-isolated-sums给出$S_1 = 0.98311$、$S_2 = 0.48612$、$S_3 = 0.16120$、$S_4 = 0.04033$、$S_5 = 0.00812$、$S_6 = 0.00137$和$S_7 = 0.00020$。前$j = 4, 5, 6, 7$项的部分和为$0.38214$、$0.37402$、$0.37539$和$0.37519$。因此$0.3751 \le \mathbb{P}(X = 0) \le 0.3754$，而极限是$e^{-1} = 0.3679$。

::: check chk:jsn-poisson
1. 设两个独立事件的概率均为$1/2$，求$S_1$和$S_2$，并验证在$t = 0$时@eq:jsn-bonferroni成立。
2. 对于哪些$c$，@thm:jsn-balanced-poisson给出$C_4$的副本的均值为$1$？
3. 为什么@thm:jsn-balanced-poisson的证明对@fig:gnp-density中的图不成立？
:::
