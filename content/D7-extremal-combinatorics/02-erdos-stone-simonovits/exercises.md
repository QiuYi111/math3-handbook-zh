---
title: 练习
---

::: exercise exr:esst-three-densities {level=1}
求 Petersen 图、立方体图以及$K_7$的 Turán 密度。对这每一个图，说明当密度高于该数时，Erdős–Stone 定理保证存在这个图的副本的是哪些图。
:::

::: exercise exr:esst-five {level=1}
$\operatorname{ex}(5, K_4^{(3)}) = 7$指出至少有3个三元组是缺失的。

1. 再通过仅考察缺失的三元组来说明：每组四个顶点中都包含一个。包含给定三元组的这些集合有多少个？
2. 找出所有满足条件的3个缺失三元组。在顶点重命名下，共有多少个不同的集合？
:::

::: exercise exr:esst-turan-ten {level=1}
当$n = 10$且三类大小为 4、3、3 时，Turán 构造有多少条边？求密度，并解释为什么密度高于$\frac{5}{9}$并不与 Turán 的猜想矛盾。
:::

::: exercise exr:esst-partite-density {level=1}
当$a = 1, 2, 3, 10$时，计算$K^{(3)}(a)$作为$3a$个顶点上的超图的密度，并求$a \to \infty$时的极限。比较这个极限与固定的$a$时的 Turán 密度$\pi(K^{(3)}(a))$，并解释它们的差别。
:::

::: exercise exr:esst-c4-quotient {level=2}
$\operatorname{ex}(n, C_4)$对于$n = 4, \dots, 8$的值是$4, 6, 7, 9, 11$。

1. 计算@prop:esst-density-exists的商，并验证它们不会增大。
2. 对于从$n$到$n + 1$的每一步，当$4 \le n \le 7$时，比较真实值与由@eq:esst-average向下取整得到的界。在哪些步骤中这个界达到了？
3. 你得到$\operatorname{ex}(9, C_4)$的什么界，又得到$\pi(C_4)$的什么界？$\pi(C_4)$是什么？
:::

::: exercise exr:esst-bipartite {level=2}
设$H$是一个二分图，并设$\delta > 0$。

1. 由@thm:tur-kst推出：存在$n_0$，使得任意一个在$n \ge n_0$个顶点上、至少有$\delta n^2$条边的图都包含$H$。
2. 设 $H = C_6$ 和 $\delta = \frac{1}{10}$。证明 $n_0 = 300$ 成立。
:::

::: exercise exr:esst-delta-triangle {level=2}
在@thm:esst-supersaturation中，设$H = K_3$和$\varepsilon = \frac{1}{10}$。

1. 求满足$\operatorname{ex}(m, K_3) \le (\frac{1}{2} + \frac{\varepsilon}{2}) \binom{m}{2}$的最小的$m \ge 3$。
2. 仿照该定理的证明，证明：一个在$n \ge m$个顶点上、至少有$\frac{3}{5} \binom{n}{2}$条边的图至少有$\binom{n}{3}/3300$个三角形。
3. @prop:tur-triangle-count对同样的图给出什么界？
:::

::: exercise exr:esst-finite-family {level=2}
设$\mathcal{F}$是有限非空的图族，每个图至少有一条边。

1. 证明 $\pi(\mathcal{F}) = \min_{H \in \mathcal{F}} \pi(H)$。
2. 这对无限个图的家族也成立吗？
3. 对满足$k \ge 3$的$k$-一致超图族，哪个不等式成立？你的证明中哪一步用到了图？
:::

::: exercise exr:esst-unequal-parts {level=2}
设 $r \ge 1$ 和 $\varepsilon > 0$。证明存在 $c > 0$ 和 $n_0$，具有如下性质：任意一个有 $n \ge n_0$ 个顶点且至少有 $(1 - \frac{1}{r} + \varepsilon) \frac{n^2}{2}$ 条边的图，都包含一个完全多部图，它有 $r + 1$ 个部，其中 $r$ 个部的大小至少为 $c \log n$，最后一个部的大小至少为 $n^{1/2}$。然后把指数 $\frac{1}{2}$ 替换为任意固定的 $\beta < 1$，其中 $c$ 可以依赖于 $\beta$。
:::

::: exercise exr:esst-inside-edges {level=2}
设$G$是图$G_A$（顶点集为$A$）与图$G_B$（顶点集为$B$）的连接，其中$\lvert A \rvert \ge 2$和$\lvert B \rvert \ge 2$。@sec:esst-opening表明，$G$中的八面体至少使用4条位于$A$和$B$内部的边。

1. $G$中恰好包含一个正八面体，当且仅当$G_A$或$G_B$中包含$C_4$，或者$G_A$和$G_B$中各自包含一条具有3个顶点的路径。
2. 哪些组的4条边可以添加到塔尔图图$T_2(n)$中，加上$n \ge 8$，使得出现一个八面体？
:::

::: exercise exr:esst-decaen-five {level=2}
设$\mathcal{G}$是一个不含$K_5^{(3)}$的3-均匀超图，有$n \ge 5$个顶点、$e > 0$条边和$q$个$K_4^{(3)}$。

1. 数出满足条件的配对 $(Q, Q')$，使得 $Q$是 $K_4^{(3)}$的副本，$Q'$是不构成副本的4个顶点集合，且 $\lvert Q \cap Q' \rvert = 3$。证明至少存在 $2(n - 4) q$个这样的配对，并推导出 $q \le \frac{n - 2}{8} e$。
2. 将证明中@thm:esst-decaen的下界改为$\lvert P \rvert \ge (n - 3) e - 4q$。
3. 得出$\operatorname{ex}(n, K_5^{(3)}) \le \left( 1 - \frac{n - 4}{6(n - 2)} \right) \binom{n}{3}$和$\pi(K_5^{(3)}) \le \frac{5}{6}$。
:::

::: exercise exr:esst-linear {level=2}
设$\mathcal{G}$是一个有$n$个顶点的3-一致超图，其中每一对顶点至多同属于一条边。

1. 证明$\mathcal{G}$至多有$\frac{n(n-1)}{6}$条边，并且法诺平面达到这个上界。
2. 所以法诺平面的边很少：35个三元组中只有7个。证明它的图 Turán 密度仍然不为0。不要使用已给出的值$\frac{3}{4}$。
:::

::: exercise exr:esst-search-six {level=2 compute=true}
编写一个程序，找出一个不含$K_4^{(3)}$的6个顶点超图中缺失三元组的最少数量，且不使用平均值的界限。然后列出所有这种大小的缺失三元组集合。共有多少个？在对顶点重新命名后有多少个不同的情况？并将结果与Turán构造进行比较。
:::

::: exercise exr:esst-lean-density {level=2 lean=true}
Mathlib 中，Turán 密度为 `SimpleGraph.turanDensity`，且存在一个 Erdős 与 Stone 定理的变体，其中用最小度代替边数：`SimpleGraph.eventually_completeEquipartiteGraph_isContained_of_minDegree`。

1. 设$H$是一个有限图，具有3种颜色的正常着色，且设$\varepsilon > 0$。在Lean中证明：对所有足够大的$n$，每个具有$n$个顶点且最小度至少为$(\frac{1}{2} + \varepsilon) n$的图都包含$H$。
2. 设$H$是一个不能用2种颜色正常着色的图。在Lean中证明$\pi(H) \ge \frac{1}{2}$。
3. 在纸上，从边到度数推导：证明一个有$n$个顶点且至少有$(\frac{1}{2} + \varepsilon) \binom{n}{2}$条边的图，在大$n$时，存在一个诱导子图，包含$n' \ge \frac{\sqrt{\varepsilon}}{2} n$个顶点，其最小度至少为$(\frac{1}{2} + \frac{\varepsilon}{4}) n'$。由此得出，$\pi(H) = \frac{1}{2}$对每个染色数为3的图$H$成立。
:::

::: exercise exr:esst-random-partite {level=3}
设$k \ge 2$和$t \ge 2$。证明存在一个$c > 0$，它依赖于$k$和$t$，使得对每个$n \ge k$，都有一个$k$-一致超图，其顶点数为$n$，且至少有
$$ c \, n^{k - \beta} \quad \text{edges, with } \beta = \frac{k(t-1)}{t^k - 1}, $$
并且不含$K^{(k)}(t)$。对$k = 3$和$t = 2$，把这个指数与@thm:esst-erdos-partite中的指数作比较。
:::

::: exercise exr:esst-minus-edge {level=3}
设超图$K_4^{(3)-}$有4个顶点和3条边。取顶点$0, 1, 2, 3, 4, \infty$，以及十个三元组$\{\infty, i, i+1\}$和$\{i, i+1, i+3\}$作为$i = 0, \dots, 4$，其中数字按模5运算。

1. 证明每组4个顶点中恰好包含十个三元组中的两个。
2. 将每个顶点替换为一个$6^{j-1}$顶点类，取对应十个三元组的所有组合，并在每个类内部重复此构造。证明所得的$6^j$顶点结构中不含$K_4^{(3)-}$。
3. 推导出 $\pi(K_4^{(3)-}) \ge \frac{2}{7}$。
:::

::: exercise exr:esst-graph-jumps {level=3}
1. 证明每个$\alpha \in [0, 1)$都是$k = 2$的跳跃，并对每个$\alpha$求出常数$c$。
2. 不用色数，推导出每个非空的图族（其中每个图都至少有一条边）的 Turán 密度都是形如$1 - \frac{1}{r}$的数之一，其中$r \ge 1$。
:::

::: exercise exr:esst-larger-tripartite {level=3}
设$t \ge 2$。设$G$是由$A$的$K_{t,t}$-自由图与$B$边的匹配的连接。

1. 证明$G$中不含$K_3(t)$。
2. 可推得存在一个$c > 0$，它依赖于$t$，使得$\operatorname{ex}(n, K_3(t)) \ge \frac{n^2}{4} + c \, n^{2 - 2/(t+1)}$对所有充分大的$n$成立。
:::

::: exercise exr:esst-second-construction {level=4 source=kostochka1982}
Kostochka 找到了一大类边数与 Turán 构造一样多的超图@kostochka1982。本题给出其中一些，并给出了对边对的定向，其思想源自 Fon-Der-Flaass@razborov2011。

设$S$是$m \ge 1$个实数的有限列表（允许重复），使得对$S$中所有$x, y$，都有$x + y \ne 0$，当$x = y$时也成立。取三个由$m$个顶点组成的类$V_0, V_1, V_2$。在每个类中，把$S$中的数分配给顶点。将来自不同类的每对顶点用一条箭头连接。设$u \in V_i$的数为$x$，$w \in V_{i+1}$的数为$y$。若$x + y < 0$，箭头从$u$指向$w$；若$x + y > 0$，箭头从$w$指向$u$。一个三元组是边，如果它至少有两对顶点之间已有箭头，且三元组中没有顶点同时向另外两个顶点发出箭头。

1. 若$S$中的所有数为负数，则此构造即为Turán的构造。
2. 证明一个$K_4^{(3)}$在每类中都有两个顶点，且其箭头构成一个有向4环。由此推得该超图中不含$K_4^{(3)}$。
3. 每个顶点恰好发出$m$条箭头，因此对于每种$S$的选择，边的数目为$\frac{1}{2}(5m^3 - 3m^2)$。
4. 设 $m \ge 3$，且设 $S$含有数 $1$一次，含有数 $-2$恰好 $m - 1$次。证明该超图不与Turán的构造同构。
:::

## 讨论

1. 向朋友解释：为什么一个图的边数比$\frac{n^2}{4}$多出一点时，不仅有三角形，还会有八面体。请用上"许多副本"和"稠密的三元组集合"这两个说法。
2. 对于图来说，Turán密度是$0, \frac{1}{2}, \frac{2}{3}, \dots$。你首先会尝试什么来寻找一个超图，其Turán密度略高于$\frac{2}{9}$？这个问题为什么困难？
3. 对7个顶点的搜索证明了关于所有具有1000个顶点的超图的命题。哪一步使得这一点成为可能，又失去了什么？
4. 小项目：选取一个具有3条边的3-均匀超图。用程序求出$\operatorname{ex}(n, \mathcal{H})$中的$n \le 7$，运行@alg:esst-average的链，并将其与你手动构造的方案进行比较。
