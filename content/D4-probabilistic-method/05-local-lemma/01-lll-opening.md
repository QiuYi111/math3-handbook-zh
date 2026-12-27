---
title: 事件的依赖图
---

我们要避免概率空间中的坏事件$A_1, \dots, A_n$。有两种极端情况很容易处理。如果$\sum_i \mathbb{P}(A_i) < 1$，则由并集界（@thm:union-bound）可得$\mathbb{P}(A_1 \cup \dots \cup A_n) < 1$。如果这些事件相互独立，且每个事件的概率都小于1，则由@prop:cp-independent-complements
$$ \mathbb{P}\Big( \bigcap_{i=1}^{n} A_i^c \Big) = \prod_{i=1}^{n} \big( 1 - \mathbb{P}(A_i) \big) > 0 , $$
对于任意多个事件，局部引理处于两种情况之间：每个事件可能依赖于少数几个其他事件。图记录了哪些事件相互依赖。

## 依赖图

如果$A$与每个事件$\bigcap_{j \in K} C_j$都独立，就称事件$A$与事件族$(B_j)_{j \in J}$*相互独立*，其中$K \subseteq J$是有限集，每个$C_j$是$B_j$或$B_j^c$。当$K = \emptyset$时，交集是整个样本空间。

::: definition def:lll-dependency-graph (事件的依赖图)
设$A_1, \dots, A_n$为概率空间中的事件。若每个$A_i$都与事件族$(A_j)_{j \in J_i}$相互独立，则顶点集$[n]$上的图$D$是事件$A_1, \dots, A_n$的**事件依赖图**。这里$J_i$是不在$D$中与$i$相邻的$j \ne i$组成的集合。记$\Gamma(i)$为$i$在$D$中的邻居集合。
:::

::: lean def:lll-dependency-graph
:::

在$[n]$上的完全图对任何事件都是事件依赖图，因为此时每个$J_i$都为空。给依赖图添加边，得到的仍是依赖图。无边图是依赖图，当且仅当这些事件相互独立（@chk:lll-opening）。该引理需要度数较小的依赖图。

本章用到它时，每个事件都依赖于一组独立变量中的某些变量，图中的边连接共享某个变量的两个事件。

::: lemma lem:lll-variables (由不相交变量集确定的事件) {lean="none: independence of events from disjoint sets of variables; the proof is long with the API of Mathlib"}
设$X_1, \dots, X_m$是相互独立的随机变量，每个都只取有限多个值。对每个$i \in [n]$，设$S_i \subseteq [m]$，并设$A_i$是由变量$X_v$（$v \in S_i$）确定的事件。那么在$[n]$上，当$S_i \cap S_j \ne \emptyset$时连接$i \ne j$的图，是$A_1, \dots, A_n$的事件依赖图。
:::

::: proof
固定$i$，令$J_i$为满足$S_j \cap S_i = \emptyset$的$j \ne i$组成的集合，令$T$为满足$j \in J_i$的$S_j$的并集。则$T \cap S_i = \emptyset$。设$C = \bigcap_{j \in K} C_j$，其中$K \subseteq J_i$，且每个$C_j$等于$A_j$或$A_j^c$。事件$C$由向量$Y = (X_v)_{v \in T}$确定，$A_i$由向量$Z = (X_v)_{v \in S_i}$确定。于是$A_i$是一组$a$值$P$对应的事件$\{Z = a\}$之并，$C$是一组$b$值$Q$对应的事件$\{Y = b\}$之并。这些变量相互独立，且$T$与$S_i$不相交，所以$\mathbb{P}(Z = a, Y = b) = \mathbb{P}(Z = a) \, \mathbb{P}(Y = b)$。对$a \in P$和$b \in Q$求和，得$\mathbb{P}(A_i \cap C) = \mathbb{P}(A_i) \, \mathbb{P}(C)$。
:::

::: example ex:lll-grid (一个九点网格)
用两种颜色给 3×3 网格的 9 个点着色，每个点独立且等概率地取一种颜色。@fig:lll-dependency的 6 条边为：顶行$E_1$、底行$E_2$、左列$E_3$、右列$E_4$、对角线$E_5$和中行$E_6$。设$A_i$为$E_i$是单色的事件，因此$\mathbb{P}(A_i) = 2 \cdot 2^{-3} = 1/4$。由@lem:lll-variables，两条边共享一个点时，对应的事件相连。每一行都与每一列和对角线相交，对角线也与两列相交。所以各点的度数为 3、3、4、4、5 和 3，$A_5$的度数最大，为$d = 5$。
:::

::: figure fig:lll-dependency {fig=d4-lll-dependency width=1}
(a) 3×3 网格的 9 个点，以及 6 条边$E_1, \dots, E_6$：顶行、底行、两侧的两列、对角线和中行。(b) 由@lem:lll-variables给出的“$E_i$是单色”这一事件的依赖图。它把每一行连接到两列和对角线，并把对角线连接到两列。对角线对应的事件$A_5$（强调色）度数最大，为 5。
:::

由@lem:lll-variables得到的图可能有多余的边。边$E_1$和$E_3$只共享一个点，且$\mathbb{P}(A_1 \cap A_3) = 2 \cdot 2^{-5} = 1/16 = \mathbb{P}(A_1) \, \mathbb{P}(A_3)$。所以$A_1$和$A_3$独立，但该引理把二者相连。局部引理接受任何依赖图，其中由变量给出的依赖图最容易检验。

## 方块环

::: example ex:lll-ring (圆周上的 8 个方块)
在@fig:lll-opening的超图中，设$A_i$为事件：$E_i$在均匀随机的 2-着色中是单色的。则$\mathbb{P}(A_i) = 1/8$。边$E_i$只与$E_{i-1}$和$E_{i+1}$共享顶点，下标按 8 取模。因此由@lem:lll-variables，8-圈$A_1 A_2 \cdots A_8$是这些事件的依赖图，每个事件有 2 个邻点。并集界需要$\sum_i \mathbb{P}(A_i) < 1$，而这里该和恰好为 1。
:::

这个环的好着色很容易手动找到。关键在于并集界看不出这一点，因为它忽略了事件之间的重叠。下一节将证明一个利用依赖图的引理，它表明$\mathbb{P}(A_1^c \cap \dots \cap A_8^c) \ge (2/3)^8 \approx 0.039$（@ex:lll-ring-weights）。

::: check chk:lll-opening
1. 证明：在$[n]$上的无边图是事件$A_1, \dots, A_n$的事件依赖图，当且仅当这些事件相互独立。
2. 在@ex:lll-grid中，哪些事件由@lem:lll-variables可知与$A_1$独立？
3. @ex:lll-grid的边$E_1, E_4, E_2, E_3$构成一个绕网格的圈。计算$\mathbb{P}(A_1 \cap A_2 \cap A_3 \cap A_4)$，并与$\mathbb{P}(A_1) \, \mathbb{P}(A_2) \, \mathbb{P}(A_3) \, \mathbb{P}(A_4)$比较。
:::
