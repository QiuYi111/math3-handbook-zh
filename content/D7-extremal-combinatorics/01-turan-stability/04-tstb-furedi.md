---
title: 少量删除
---

设$G$是一个不含$K_{r+1}$且有$t_r(n) - t$条边的图。我们执行@sec:tstb-majorization的构造。若删除位于部分$V_i$内部的$G$的边，则剩余部分是$r$部图。这些边有多少条？@fig:tstb-furedi展示了在一个有10个顶点、分为两部分的图中的情况。Füredi于2015年注意到，重新审视不等式@eq:tstb-greedy即可回答这个问题[@furedi2015]。

::: figure fig:tstb-furedi {fig=d7-tstb-furedi width=0.8}
五边形的爆炸，包含大小为2的部分以及构造所发现的两部分。这里$x_1$的度数为4，因此$\lvert V_1 \rvert = 6$和$\lvert V_2 \rvert = 4$。四条粗线段位于$V_1$内部，没有一条边位于$V_2$内部。16条细线段在各部分之间构成一个二部图。
:::

::: theorem thm:tstb-furedi (Füredi 的删除定理)
设$r \ge 1$和$t \ge 0$是整数，$G$是有$n$个顶点、不含$K_{r+1}$且有$t_r(n) - t$条边的图。那么删除至多$t$条边后，$G$就变成$r$部图。
:::

::: proof
思路：把不等式@eq:tstb-greedy先对某一部分的所有顶点求和，再对所有部分求和。在左边，部分内部的边被算两次，其他边各算一次。

取部分$V_1, \dots, V_k$和@eq:tstb-parts的集合$U_0 \supseteq U_1 \supseteq \dots \supseteq U_k = \emptyset$，其中$k \le r$。设$e(V_i)$是$G$在$V_i$内部的边数，$e(V_i, U_i)$是$V_i$与$U_i$之间的边数。由于$U_{i-1} = V_i \cup U_i$，对$v \in V_i$求和$\lvert N(v) \cap U_{i-1} \rvert$得到$2 e(V_i) + e(V_i, U_i)$。因此由@eq:tstb-greedy可得
$$ 2 e(V_i) + e(V_i, U_i) \le \lvert V_i \rvert \, \lvert U_i \rvert . $$ {#eq:tstb-part-sum}
现在对$i = 1, \dots, k$求和。$G$的一条边或者在某个部分$V_i$内部，或者连接$V_i$与后面的一个部分，而后面的部分是$U_i$的子集。因此$\sum_i (e(V_i) + e(V_i, U_i)) = e(G)$。在右边，$\sum_i \lvert V_i \rvert \, \lvert U_i \rvert = e(H)$是以$V_i$为各部分的完全多部图$H$的边数。我们得到
$$ e(G) + \sum_i e(V_i) \le e(H) \le t_r(n) , $$ {#eq:tstb-inner}
其中最后一步是@prop:tur-edge-count。因此，各部分内部至多有$t_r(n) - e(G) = t$条边。我们删除这些边。
:::

当$t = 0$时，定理说明$G$是$r$部图，有$t_r(n)$条边，所以$G = T_r(n)$。当$t < 0$时，由 Turán 定理，这样的图不存在。

::: example ex:tstb-furedi-pentagon (五边形的吹胀)
设$G$是五边形的吹胀，各部分大小都为 2，所以$n = 10$、$r = 2$、$e(G) = 20 = t_2(10) - 5$。定理说明删除 5 条边就够了。该构造给出$\lvert V_1 \rvert = 6$和$\lvert V_2 \rvert = 4$，且@eq:tstb-inner是$20 + 4 \le 24 \le 25$。它在各部分内部找到 4 条边。由@ex:tstb-pentagon，这就是必须删除的边数。
:::

该定理对每个$n$都成立，其中没有未知常数。但界$t$的大小合适吗？我们来和@sec:tstb-opening中的例子比较。一个含$\frac{n^2}{5}$条边且$5 \mid n$的无三角形图，当$n$为偶数时，给出的界是$t = \frac{n^2}{4} - \frac{n^2}{5} = \frac{n^2}{20}$。五边形吹胀图需要删除$\frac{n^2}{25}$条边。所以在这个边数下，该界至多是真实值的$\frac{5}{4}$倍。接近最大值时，该界较弱：当$t$较小时，所需删除的边数远少于$t$。在$0 \le t \le \lfloor n/2 \rfloor - 2$且$r = 2$的范围内，无需删除，下一节会说明这一点。

::: check chk:tstb-furedi
1. 一个有 12 个顶点的图不含$K_4$，有 45 条边。删除多少条边才能保证它是 3 部图？
2. 证明中何时使用了$G$没有$K_{r+1}$这一事实？
3. 设$G$是有$n$个顶点、不含三角形且最大度数为$\Delta$的图。证明删去$\Delta(n - \Delta) - e(G)$条边就足以使它成为二部图。
:::
