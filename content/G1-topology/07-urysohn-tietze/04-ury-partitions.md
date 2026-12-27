---
title: 单位分解
---

许多构造在小的开集上容易，在整个空间上却困难。单位分解把局部构造粘合起来：它把常值函数$1$写成若干个函数之和，其中每个函数都在给定覆盖中某个集合之外为零。

::: definition def:ury-support (支集)
函数$f \colon X \to \mathbb{R}$的**支集**是闭集
$$ \operatorname{supp} f = \overline{\{ x \in X : f(x) \ne 0 \}} . $$
:::

::: lean def:ury-support
:::

支集是闭包，因此它可能比满足$f \ne 0$的点的集合更大。对$\mathbb{R}$上的$f(x) = x$，支集是$\mathbb{R}$，尽管$f(0) = 0$。函数在开集$X \setminus \operatorname{supp} f$上为零。

::: definition def:ury-partition-of-unity (单位分解)
空间$X$上的一个**单位分解**是有限族连续函数$\varphi_1, \dots, \varphi_n \colon X \to [0, 1]$，满足
$$ \varphi_1(x) + \dots + \varphi_n(x) = 1 \qquad \text{for all } x \in X . $$
当对每个$i$都有$\operatorname{supp} \varphi_i \subseteq U_i$时，称它受$X$的开覆盖$U_1, \dots, U_n$支配。
:::

::: lean def:ury-partition-of-unity
:::

无限族也有所应用。它们需要局部有限性的条件，第10章会涉及这一点。这里我们仅考虑有限覆盖。第一步是缩小一个覆盖。

::: lemma lem:ury-shrinking (收缩引理)
设$U_1, \dots, U_n$是正规空间$X$的开覆盖。则存在$X$的开覆盖$V_1, \dots, V_n$，使得对每个$i$有$\overline{V_i} \subseteq U_i$。
:::

::: proof
我们逐个替换集合。假设已选出$V_1, \dots, V_{k-1}$，满足$\overline{V_i} \subseteq U_i$，且集合$V_1, \dots, V_{k-1}, U_k, \dots, U_n$覆盖$X$。集合
$$ C = X \setminus (V_1 \cup \dots \cup V_{k-1} \cup U_{k+1} \cup \dots \cup U_n) $$
是闭集，且$C \subseteq U_k$，因为这些集合覆盖$X$。由@prop:sax-regular-nbhd的第2部分，存在开集$V_k$，满足$C \subseteq V_k \subseteq \overline{V_k} \subseteq U_k$。于是$V_1, \dots, V_k, U_{k+1}, \dots, U_n$覆盖$X$：不在其他集合中的点属于$C$，因而属于$V_k$。经过$n$步，我们得到覆盖$V_1, \dots, V_n$。
:::

::: lean lem:ury-shrinking
:::

::: theorem thm:ury-partition (单位分解的存在性)
设$U_1, \dots, U_n$是正规空间$X$的开覆盖。则在$X$上存在一个受此覆盖支配的单位分解。
:::

::: proof
应用两次@lem:ury-shrinking：得到开覆盖$(V_i)$和$(W_i)$，满足$\overline{W_i} \subseteq V_i$和$\overline{V_i} \subseteq U_i$。闭集$\overline{W_i}$和$X \setminus V_i$不相交，所以@thm:ury-urysohn给出连续函数$\psi_i \colon X \to [0, 1]$，在$\overline{W_i}$上有$\psi_i = 1$，在$X \setminus V_i$上有$\psi_i = 0$。于是$\{ \psi_i \ne 0 \} \subseteq V_i$，所以$\operatorname{supp} \psi_i \subseteq \overline{V_i} \subseteq U_i$。每个点属于某个$W_i$，所以$X$上有$\psi = \psi_1 + \dots + \psi_n \ge 1$。函数$\varphi_i = \psi_i / \psi$连续，取值在$[0, 1]$中，和为$1$，且$\varphi_i$与$\psi_i$的支集相同。
:::

::: lean thm:ury-partition
:::

证明用了三层嵌套的覆盖：函数$\psi_i$在$\overline{W_i}$上等于$1$，在$V_i$之外为零，且其支集包含在$U_i$内。@fig:ury-partition画出了区间的一个覆盖所对应的函数。

::: figure fig:ury-partition {fig=g1-ury-partition width=0.95}
$[0, 4]$上对应于四个开区间$U_i$覆盖的单位分解，画在数轴下方。(a) 函数$\psi_i$，每个的支集都在$U_i$内。(b) 商$\varphi_i = \psi_i / (\psi_1 + \dots + \psi_4)$，它们在每一点之和不等于……每一点处的和都是$1$。
:::

## 流形

单位分解的主要用途是在流形上，这类空间在每一点附近都像$\mathbb{R}^n$。

::: definition def:ury-manifold (拓扑流形)
维数为$n$的**拓扑流形**是 Hausdorff 第二可数空间$X$，其中每一点都有一个开邻域$U$，并有同胚$h \colon U \to h(U)$到$\mathbb{R}^n$的一个开集。数对$(U, h)$称为坐标卡。
:::

::: lean def:ury-manifold
:::

$\mathbb{R}^n$的开集是只有一个坐标卡的流形。球面$S^n$是维数为$n$的流形：从北极和南极出发的两个球极投影是覆盖它的坐标卡。环面是维数为$2$的流形。这两个条件并不自动成立。有两个原点的直线，即把$\mathbb{R}$的两个副本在点$x \ne 0$处粘合得到的商空间，每一点附近都有坐标卡，但不是 Hausdorff 空间。不可数集配上离散拓扑后，有维数为$0$的坐标卡，但不是第二可数的。

流形由坐标卡定义，它不必位于任何$\mathbb{R}^N$中。对紧流形，单位分解把它放进某个$\mathbb{R}^N$中。

::: theorem thm:ury-manifold-embedding (欧几里得空间中的紧致流形)
设$X$是维数为$n$的紧流形。则存在$X$到$\mathbb{R}^N$的嵌入，其中$N$为某个数。
:::

下面给出映射；细节见@exr:ury-manifold-proof。有限多个坐标卡$(U_1, h_1), \dots, (U_k, h_k)$覆盖$X$。由@thm:sax-compact-normal，空间$X$是正规的，所以@thm:ury-partition给出受$(U_i)$支配的单位分解$(\varphi_i)$。函数$\varphi_i h_i$在$U_i$外取$0$，它在$X$上连续，且
$$ F = (\varphi_1, \dots, \varphi_k, \varphi_1 h_1, \dots, \varphi_k h_k) \colon X \to \mathbb{R}^{k(n+1)} $$
这个映射就是嵌入。在每一点，某个$\varphi_i$为正，而在那里可由$F$读出坐标卡$h_i$。@fig:ury-circle-chart画出了圆用两个坐标卡得到的映射。

::: figure fig:ury-circle-chart {fig=g1-ury-circle-chart width=0.95}
用两个坐标卡的圆。(a) 弧$U_1$和$U_2$，各自同胚于一个开区间。(b) 单位分解$\varphi_1$、$\varphi_2$，按角度$t$的函数画出。(c) $(\varphi_1 h_1, \varphi_2 h_2, \varphi_1)$把圆映入$\mathbb{R}^3$的像。由于$\varphi_2 = 1 - \varphi_1$，这里$F$的四个坐标中有三个就够了。像是一条不自交的闭曲线。
:::

::: check chk:ury-partitions
1. 求一个函数的支集：它在$[0, \pi]$上等于$\sin x$，在$\mathbb{R}$的其他地方等于$0$。
2. 在@thm:ury-partition的证明中，为什么$\psi \ge 1$在每一点都成立？
3. 为什么具有两个原点的直线在局部上与$\mathbb{R}$同胚？
:::
