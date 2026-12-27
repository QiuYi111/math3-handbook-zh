---
title: 定理的界限
---

结果@thm:hcob-h-cobordism有两个强假设：基本群是平凡的，且维数至少为$6$。没有这两个假设会怎样？本节介绍目前已知的结果。其重要定理的证明很长，我们不予给出，并注明了参考文献。

## 两个h-配边但不相同的流形

透镜空间$L(7, 1)$和$L(7, 2)$的基本群都是$\mathbb{Z}/7$（@prop:covr-lens）。它们同伦等价，因为$2 \equiv 3^2 \bmod 7$，但它们不同胚 [@milnor1966]。

::: theorem thm:hcob-milnor-lens (米尔诺) {lean="none: Mathlib has no lens spaces and no cobordism relation"}
闭7维流形$L(7, 1) \times S^4$和$L(7, 2) \times S^4$是h-配边的，但它们不微分同胚。
:::

出处是 [@milnor1961b]。所以它们之间维数为$8$的h-配边$W$不是柱体。我们的定理对它说明什么？万有覆叠$\widetilde{W}$是紧致的，因为群有$7$个元素。它的维数是$8$。包含映射$V \to W$是同伦等价，所以$\widetilde{W}$在$V$上方的部分是$V$的万有覆叠$S^3 \times S^4$。$V'$也是如此。因此$\widetilde{W}$是基本群平凡的h-配边，由@thm:hcob-h-cobordism得
$$ \widetilde{W} \cong S^3 \times S^4 \times [0, 1] . $$ {#eq:hcob-cover-cylinder}
所以$W$是一个圆柱体被七个对称性商出来的。但没有像@eq:hcob-cover-cylinder中的微分同胚，能把这些对称性变成保持高度$t \in [0, 1]$的映射。否则$W$就会是圆柱体。

## 障碍

*这一部分可以留到第二遍阅读。* 当$\pi = \pi_1(W)$不平凡时，证明中哪里出了问题？设$W$是从$V$到$V'$的h-配边，把所有柄提升到万有覆叠$\widetilde{W}$。每个柄上方有某个提升被$g \in \pi$中的元素平移得到的像。所以$\widetilde{W}$的柄链复形由*群环*上的自由模组成，
$$ \mathbb{Z}[\pi] = \Bigl\{ \sum_g a_g g \ :\ a_g \in \mathbb{Z}, \text{ almost all } 0 \Bigr\} , $$ {#eq:hcob-group-ring}
每个$W$的柄对应一个基元素。其矩阵的元素在$\mathbb{Z}[\pi]$中，$g$的系数计算附着球与标记为$g$的腰带球提升相交的点数。

@sec:hcob-whitney的论证对每个标记都成立。两个符号相反且$g$相同的点之间有一个环，它在$W$中是平凡的，因此存在 Whitney 圆盘。一个柄可以沿$g$的平移滑过另一个柄。所以我们可以把一列乘以$\pm g$后加到另一列上。还有一个自由度是提升的选择：它会把一列或一行乘以$\pm g$。最后剩下两个指标，它们之间的矩阵$D$在$\mathbb{Z}[\pi]$上可逆。我们的操作能把它变成单位矩阵吗？

在$\mathbb{Z}$上答案是肯定的（@lem:hcob-elementary）。在$\mathbb{Z}[\pi]$上答案可能是否定的。障碍是一个群中的一个元素。取$\mathbb{Z}[\pi]$上所有大小的所有可逆矩阵，其中把$A$与$\begin{pmatrix} A & 0 \\ 0 & 1 \end{pmatrix}$看作相同。标准的一对柄对矩阵所做的正是这件事。*Whitehead 群*$\operatorname{Wh}(\pi)$是这个群对由初等矩阵和$1 \times 1$矩阵$(\pm g)$生成的子群的商。它是交换群 [@milnor1966]。一个只含两个相邻指标的柄的h-配边的*挠率*$\tau(W, V) \in \operatorname{Wh}(\pi)$是$D$或其逆的类，取决于指标的奇偶性。

::: theorem thm:hcob-s-cobordism (Barden、Mazur 与 Stallings 的 s-配边定理) {lean="none: Mathlib has no Whitehead group and no handle decompositions"}
设$V$为一个维数至少为$5$的闭连通流形，其基本群为$\pi$。

1. 设$W$是从$V$到$V'$的h-配边。存在微分同胚$W \to V \times [0, 1]$，把每个$x \in V$映射到$(x, 0)$，当且仅当$\tau(W, V) = 0$。
2. $\operatorname{Wh}(\pi)$的每个元素都是某个从$V$出发的h-配边的挠率。
:::

证明参见 [@kervaire1965；@milnor1966]。对于$\pi = 1$的情形，第1部分就是我们的定理，因为由@lem:hcob-elementary得$\operatorname{Wh}(1) = 0$。现在我们来看一个不等于$0$的群。

::: example ex:hcob-unit (一个不是±1与某个元素之积的单位)
设$\pi = \mathbb{Z}/5$，生成元为$t$。在$\mathbb{Z}[\pi]$中有$t^3 = t^{-2}$，且
$$ (t + t^{-1} - 1)(t^2 + t^{-2} - 1) = t^3 + t^{-1} + t + t^{-3} - t - t^{-1} - t^2 - t^{-2} + 1 = 1 . $$ {#eq:hcob-unit}
所以$1 \times 1$矩阵$u = (t + t^{-1} - 1)$是可逆的。它在$\operatorname{Wh}(\mathbb{Z}/5)$中的类不是$0$。为了看出这一点，将矩阵的所有元素中$t$换成$\zeta = e^{2\pi i/5}$，并取其行列式的绝对值。这给出从可逆矩阵到正实数的一个同态。初等矩阵映到$1$，矩阵$(\pm t^k)$也如此。但$u$映到$|2\cos 72^\circ - 1| \approx 0.382$。由@thm:hcob-s-cobordism的第 2 部分，在每个具有群$\mathbb{Z}/5$的闭连通 5 维流形上，都有一个维数为$6$的 h-配边，其挠元为上文所说的这个挠元。它不是柱体。
:::

## 低维情形

现在，对于$W$的哪些维数$n$，每个具有单连通端部的单连通 h-配边都是圆柱体？

| $n = \dim W$ | 是否与圆柱体微分同胚？ | 原因 |
| --- | --- | --- |
| $1$ | 是 | $W$ 是一个区间 |
| $2$ | 没有这样的 $W$ | 每个非空的闭 1 维流形都是一个圆周 |
| $3$ | 是 | $V \cong S^2$，以及维度为$3$的庞加莱猜想@perelman2002 |
| $4$ | 开放 | $V \cong S^3$，且目前尚无经过同行评审的证明能决定每一个同伦4球是否微分同胚于 $S^4$（见注释） |
| $5$ | 否 | 一对 4 维流形 [@donaldson1987] |
| $\geq 6$ | 是 | @thm:hcob-h-cobordism |

当$n = 3$时，在$W$的每一端粘一个球。所得是一个闭单连通 3 维流形，因此同胚于$S^3$。由圆盘定理（@thm:tubn-disc），$S^3$中两个不相交圆盘的补集在微分同胚意义下总是同一个流形，而$W$是圆柱体。

维数$5$是最令人惊讶的情形。各柄的层次维数为$4$。Whitney 盘是把$2$维盘映射到$4$维流形中的映射。在一般位置下，带双点的 Whitney 盘仍会有孤立的二重点，且@lem:hcob-disc-exists不成立。能否用别的方法去掉这些二重点？

::: theorem thm:hcob-freedman-donaldson (弗里德曼、唐纳森) {lean="none: Mathlib has no cobordism relation"}
1. 设$W$是$5$维的单连通 h-配边，两端都是单连通的。则$W$同胚于$V \times [0, 1]$。
2. 存在闭单连通光滑 4 维流形$V$和$V'$，它们 h-配边但彼此不微分同胚。
:::

第一部分见@freedman1982。弗里德曼在每个双点处添加一个盘，然后在新盘的双点处再添加盘，如此不断进行。极限在拓扑上是一个盘，但不是光滑的。第二部分见@donaldson1987。唐纳森在4维流形上使用一个微分方程，其解能反映光滑结构。两部分共同说明$V$和$V'$是同胚的，但不是微分同胚的。因此在维度$4$上，光滑流形与拓扑流形相差甚远，即使同调群为零也是如此。

::: pitfall pit:hcob-five (什么的维度？)
定理中的数$6$是配边的维数。流形$V$和$V'$的维数至少为$5$。“该定理在维数$4$时不成立”说的是$V$，也就是“它不适用于$\dim W = 5$”。
:::

::: check chk:hcob-limits
1. 设$V$是闭连通的，且$\dim V \geq 5$；并设$\pi_1(V)$是一个满足$\operatorname{Wh}(\pi_1(V)) = 0$的群。关于从$V$出发的 h-配边，你能知道什么？
2. 为什么是$\operatorname{Wh}(1) = 0$？
3. 假设每个同伦 4 球面都微分同胚于$S^4$。证明：那么第$n = 4$行的答案是“是”。
:::
