---
title: 深度
---

假设每个门是一个小型处理器，同一层的所有门同时工作。那么时间就是电路的深度，规模就是处理器的数量。哪些问题能在远小于$n$的深度内求解？

## 均匀族

到目前为止，一个电路族可以包含任何内容，也可以包含不可判定的信息。为了把电路与机器类相比较，必须有一台机器来构造这些电路。

::: definition def:ckts-nc (NC 和 AC 类) {lean="none: Mathlib has no Boolean circuits"}
一个电路族$C_0, C_1, \dots$称为*对数空间一致*，如果一台机器能从$1^n$计算出$C_n$的代码，所用空间为$O(\log n)$。那么它的规模是多项式。

1. 对$i \geq 1$，设$\mathrm{NC}^i$为深度为$O((\log n)^i)$的对数空间一致电路族所判定的集合类。并集$\mathrm{NC} = \bigcup_{i \geq 1} \mathrm{NC}^i$称为**类 NC**。
2. 对$i \geq 0$，设$\mathrm{AC}^i$为满足以下条件的类：门为$\neg$，以及有任意有限个输入的$\wedge$门和$\vee$门，深度为$O((\log n)^i)$。特别地，$\mathrm{AC}^0$是**类 AC⁰**，即由常数深度、使用这类门的对数空间一致电路所判定的集合的类。
:::

如同之前，$\log n$表示至少$1$。

::: proposition prop:ckts-nc-ac (NC 和 AC) {lean="none: Mathlib has no Boolean circuits"}
$\mathrm{NC}^i \subseteq \mathrm{AC}^i \subseteq \mathrm{NC}^{i+1}$对所有$i \geq 1$，$\mathrm{AC}^0 \subseteq \mathrm{NC}^1$，以及$\mathrm{NC} \subseteq \mathrm{P}$。
:::

::: proof
每个二输入的门都是深度至多为$3$的电路，使用$\neg$、$\wedge$和$\vee$。反之，在$\mathrm{AC}^i$族中，每个门有结点数模式地多。用一个深度为$O(\log n)$的平衡二叉树替代它，于是深度增大$O(\log n)$倍。机器在读取代码时用对数空间完成这两种变换。由@prop:spcx-log-composition，新的族是对数空间一致的。对最后一个包含关系，机器在多项式时间内写出$C_{|x|}$的代码并计算它。
:::

::: example ex:ckts-parity-depth (奇偶性与加法)
由$n - 1$个$\oplus$门构成的平衡树能在深度$\lceil \log n \rceil$内计算$n \geq 1$个比特的奇偶性。所以含奇数个 1 的字词组成的集合属于$\mathrm{NC}^1$。@exr:ckts-adder中两数之和的电路深度与$n$成正比，因为每个进位都要等待前一个进位。
:::

## 在两种电路类别之间

::: theorem thm:ckts-nl-nc (小深度与小空间) {lean="none: Mathlib has neither Boolean circuits nor space classes"}
$\mathrm{NC}^1 \subseteq \mathrm{L} \subseteq \mathrm{NL} \subseteq \mathrm{AC}^1 \subseteq \mathrm{NC}^2$.
:::

博罗金发现了这种联系 [@borodin1977]。第一个包含关系在不存储所有值的情况下评估一个电路。第三个关系对矩阵进行平方运算。

::: proof
*$\mathrm{NC}^1 \subseteq \mathrm{L}$。* 设电路$C_n$的深度至多为$d = O(\log n)$。机器从输出开始按深度优先方式计算$C_n$。若存储通往当前节点的路径上所有门的编号，每一层需要$O(\log n)$个格子，共需$O(\log^2 n)$个。改为在每一层只存一位，说明路径通向第一个还是第二个节点。如果通向第二个节点，机器还存下第一个节点的值，此时它已算出该值。这需要$O(\log n)$个格子。

为了找到当前节点，机器从输出开始，沿记录的方向走。它一次只记一个门的编号。每当需要$C_n$的代码中的一个字母时，它从头重新计算代码，并丢弃其他字母，如@prop:spcx-log-composition中那样。当一个节点的值已知时，机器向上回退一层。如果路径通向第一个节点，它就存下该值并转向第二个节点；如果路径通向第二个节点，此时它已知两个值，便计算出该门的值。

*$\mathrm{NL} \subseteq \mathrm{AC}^1$。* 设非确定型机器$N$用空间$O(\log n)$判定$A$。如@thm:spcx-path-nl-complete的证明中那样，$N$有一个接受格局，而它在长度为$n$的字词上的格局都是长度相同的字词$m = O(\log n)$。所以有$V = 2^m$个可能的格局，这个数目是$n$的多项式。格局包含输入头的位置。因此对两个格局$u, v$，命题“$v$一步之后得到$u$”至多依赖于$x$的一个字母。设$M_0[u, v]$在$u = v$时取$1$，否则取这个命题的值。它是$0$、$1$、$x_i$和$\neg x_i$之一。对$j = 0, \dots, m - 1$设
$$ M_{j+1}[u, v] = \bigvee_w \bigl( M_j[u, w] \wedge M_j[w, v] \bigr) . $$ {#eq:ckts-squaring}
对$j$进行归纳可知，$M_j[u, v] = 1$当且仅当存在一条从$u$到$v$、步数不超过$2^j$的路径。最短路径的步数少于$V = 2^m$。因此，$N$接受$x$当且仅当对于起始配置$u_0$和接受配置$u_1$，有$M_m[u_0, u_1] = 1$。

每个$m$次平方运算的深度为$2$，对输入的取反操作贡献$1$。因此深度为$2m + 1 = O(\log n)$，规模是多项式级的。各门编号都是$j$、$u$、$v$和$w$的显式表达式，而且$N$的一步很容易检验。因此，该族是对数空间均匀的。其他包含关系是已知的。
:::

::: example ex:ckts-squaring (八个顶点之间的路径)
给定一个有$8$个顶点的图，用邻接表表示它，且邻接表的对角线上为1。三次平方运算可得到所有步数不超过$8$的路径。若边仅为$1 \to 2 \to \dots \to 8$，则顶点$1$在$0$、$1$、$2$和$3$次平方后（@fig:ckts-squaring），分别到达不超过$2$、$3$、$5$和$8$的顶点。

每个门有两个输入，所以乘积中的一个项需要$8$个$\wedge$门和$7$个$\vee$门，并构成一棵树。因此，一次平方运算需要$64 \cdot 15 = 960$个门，深度为$1 + 3 = 4$。整个电路有$2880$个门，深度为$12$。
:::

::: figure fig:ckts-squaring {fig=d14-ckts-squaring width=0.95}
四个表$M_0, M_1, M_2, M_3$对应具有八个顶点的路径。第$u$行、第$v$列的实心方块表示，从$u$出发，最多经过$1$、$2$、$4$或$8$步可以到达$v$。
:::

## 难以解决的问题

::: proposition prop:ckts-p-complete (P-完全集与NC) {lean="none: Mathlib has no Boolean circuits"}
若一个P-完全集属于$\mathrm{NC}$，则$\mathrm{P} = \mathrm{NC}$。
:::

::: proof
设$B$是P-完全问题，且$B \in \mathrm{NC}$∈ P。每个$A \in \mathrm{P}$都满足$A \leq_{\ell} B$，并且$\mathrm{NC}$在对数空间归约下封闭（@exr:ckts-nc-closed）。因此，$A \in \mathrm{NC}$。
:::

因此，证明一个问题属于P-完全，说明并行处理器帮助有限。电路值问题是第一个例子：电路求值似乎需要一层接一层地进行。本书没有任何定理能判定$\mathrm{P} = \mathrm{NC}$是否成立，甚至不能判定$\mathrm{NC}^1 = \mathrm{NP}$是否成立。

::: check chk:ckts-depth
1. 在@thm:ckts-nl-nc的证明中，对深度为$d$的电路进行评估时，机器最多会存储多少位信息？
2. 若去掉边$4 \to 5$，@ex:ckts-squaring中哪些项$M_1[u, v]$会改变？
3. 为什么$\mathrm{NC}$中电路的层数不能限制单处理器机器的运行时间？
:::
