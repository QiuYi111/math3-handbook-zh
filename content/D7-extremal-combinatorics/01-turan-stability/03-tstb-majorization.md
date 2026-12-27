---
title: r 个部分时更大的度数
---

齐科夫斯基对称化通过逐步改变图来证明 Turán 定理（@sec:tur-more-proofs）。还有一种方法可以把不含$K_{r+1}$的图变成$r$部图。这是 Erdős 发现的，只需把顶点过一遍。它保持顶点集不变，度数也不会变小。@thm:tstb-furedi和@thm:tstb-stability都由此得到。

设$G$和$H$是定义在相同顶点集$V$上的图。若对每个$v \in V$都有$d_H(v) \ge d_G(v)$，则称$H$在度上支配$G$，这称为**度支配**。该条件比较两个图中各顶点的度。它并不涉及$G$中的边是否是$H$中的边。

## 构造

设$G$是不含$K_{r+1}$的图。我们选取一个度数最大的顶点$x_1$。不与$x_1$相邻的顶点和$x_1$一起构成第一部分$V_1$。然后在邻域$N(x_1)$中照样继续，只计算$N(x_1)$内部的边。@fig:tstb-majorization展示了三个步骤。

::: figure fig:tstb-majorization {fig=d7-tstb-majorization width=1}
在 9 个顶点、22 条边且不含$K_4$的图上进行构造。每一步中的大点是当前剩下图中度数最大的顶点$x_i$。阴影部分是新的部分$V_i$：顶点$x_i$以及它在此图中的所有非邻点。(a) $x_1$的度数是 6，所以$V_1$有 3 个顶点。(b) 在$N(x_1)$中，顶点$x_2$的度数是 3。(c) 剩下的部分没有边，是最后的部分。在$V_1$和$V_2$中各有一条边，用深色画出。
:::

用公式表示，设$U_0 = V$。如果$U_{i-1}$非空，设$x_i$是诱导子图$G[U_{i-1}]$中度数最大的顶点，并设
$$ U_i = U_{i-1} \cap N(x_i) , \qquad V_i = U_{i-1} \setminus U_i . $$ {#eq:tstb-parts}
当$U_i$为空时停止。顶点$x_i$属于$V_i$，所以过程会结束。每个$x_j$，其中$j > i$，都属于$U_i \subseteq N(x_i)$，所以$x_1, x_2, \dots$两两相邻。由于$G$不含$K_{r+1}$，部分至多有$r$个。

每个顶点$v \in V_i$在$U_{i-1}$中至多有$\lvert U_i \rvert$个邻点，因为$x_i$在其中恰好有$\lvert U_i \rvert$个邻点，且它的度数在那里最大：
$$ \lvert N(v) \cap U_{i-1} \rvert \le \lvert U_i \rvert \qquad (v \in V_i) . $$ {#eq:tstb-greedy}
接下来的证明只需要这个不等式。

::: theorem thm:tstb-degree-majorization (度数支配，Erdős)
设$r \ge 1$，$G$是定义在有限顶点集$V$上、不含$K_{r+1}$的图。设$H$是以$V_1, V_2, \dots$为各部分、由@eq:tstb-parts确定的完全多部图。那么$H$是$r$部图，且对每个$v \in V$都有$d_H(v) \ge d_G(v)$。如果对所有$v \in V$都有$d_H(v) = d_G(v)$，那么$H = G$。
:::

::: proof
部分至多有$r$个，所以$H$是$r$部图。设$v \in V_i$和$n = \lvert V \rvert$。$v$在$G$中的邻点，或者在$U_{i-1}$中，或者在$U_{i-1}$之外。利用@eq:tstb-greedy
$$ d_G(v) \le \lvert U_i \rvert + (n - \lvert U_{i-1} \rvert) = n - \lvert V_i \rvert = d_H(v) . $$ {#eq:tstb-majorize}
假设对所有$v$都取等号。那么每个$v \in V_i$在$G$中都和$U_{i-1}$外的每个顶点相邻，也就是和$V_1, \dots, V_{i-1}$中的每个顶点相邻。这对每个$i$都成立，所以不同部分中的任意两个顶点在$G$中都相邻。因此$H$是$G$的子图。两者的度数相同，所以$H = G$。
:::

## 再看 Turán 定理

边数是度数之和的一半。因此，该定理同时给出了@thm:tur-turan和@thm:tur-turan-unique的新证明。设$G$有$n$个顶点且不含$K_{r+1}$，设$H$是该定理中的图。根据握手引理（@thm:handshake）
$$ e(G) = \frac{1}{2} \sum_v d_G(v) \le \frac{1}{2} \sum_v d_H(v) = e(H) \le t_r(n) . $$ {#eq:tstb-turan-again}
最后一步是@prop:tur-edge-count的第 3 部分：在允许空部的情况下，Turán 图是$n$个顶点上边数最多的完全$r$部图。如果$e(G) = t_r(n)$，两个不等式都取等号。第一个不等式给出对每个$v$都有$d_G(v) = d_H(v)$，所以$G = H$。第二个不等式给出$H \cong T_r(n)$，因为其他任何一个完全$r$部图的边数都更少。

::: example ex:tstb-majorize-pentagon (五边形)
设$G$是 5 圈$1, 2, 3, 4, 5$，$r = 2$。所有顶点的度数都是 2。取$x_1 = 1$，得到$U_1 = \{2, 5\}$和$V_1 = \{1, 3, 4\}$。图$\{2, 5\}$没有边，所以$V_2 = \{2, 5\}$。图$H$是$K_{3,2}$，各顶点$1, \dots, 5$的度数为$2, 3, 2, 2, 3$。它有 6 条边，比$G$多一条。边$34$属于$G$，但不属于$H$，而$H$有新的边$24$和$35$。
:::

::: pitfall pit:tstb-not-subgraph (度数更大，但边多的地方并不相同)
该定理并不说明$G$是$H$的子图。在@ex:tstb-majorize-pentagon中这是不可能的，因为$H$是二部图，而$G$不是。$G$在各部分内的边在$H$中缺失。下一节会数这些边。
:::

::: check chk:tstb-majorization
1. 取$r = 2$，在顶点按$a, b, c, d$的顺序排列、且$x_1 = b$的路径上做构造。$H$是什么？
2. 当$r = 1$时，@thm:tstb-degree-majorization说的是什么？
3. 设$G$不含$K_{r+1}$，最大度数为$\Delta$。$V_1$有多少个顶点？由此推出：不含三角形的图有$n$个顶点时，至多有$\Delta(n - \Delta)$条边。
:::
