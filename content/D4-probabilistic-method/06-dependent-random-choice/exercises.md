---
title: 练习
---

::: exercise exr:drch-numbers {level=1}
设$n = 1000$、$d = 300$、$r = 2$和$m = 10$。对$t = 1, \dots, 5$计算@eq:drch-condition的左边。哪个$t$最好？@thm:drch-lemma给出哪个$a$？它的证明又给出多大的集合？
:::

::: exercise exr:drch-cube-degrees {level=1}
对立方体$Q_4$，求顶点数、每个顶点的度数、边数以及两部分的顶点数。把@cor:drch-cube对$r(Q_4)$的界与界$2^{3d}$作比较。
:::

::: exercise exr:drch-subdivision-count {level=1}
证明$K_k$的 1-细分有$k(k + 1)/2$个顶点和$k(k - 1)$条边，并在@fig:drch-subdivision中核对$k = 5$时的数值。证明对每个$k \ge 1$，都有$k(k + 1)/2 \le k^2$。
:::

::: exercise exr:drch-common-q3 {level=1}
在立方体$Q_3$中，求距离为 1、2 和 3 的两个顶点的公共邻居数。在$Q_3$中找出一个含 4 个顶点的集合，使其中任意两个顶点恰有 2 个公共邻居。
:::

::: exercise exr:drch-embedding-tight {level=2}
改变 @lem:drch-embedding，使得 $U$ 的每一个 $r$ 个顶点至少有 $a + b - 1$ 个公共邻居。证明 $G$ 仍包含 $H$。你的证明中在哪里使用了“没有顶点与自身相邻”这一条件？通过一个例子说明 $a + b - 2$ 个公共邻居是不够的。
:::

::: exercise exr:drch-kst-compare {level=2}
对$s = 2$和$t = 2, 3, 10$，对$\operatorname{ex}(n, K_{2,t})$计算形如$c \, n^{3/2}$的界中的三个常数$c$：分别用@prop:drch-kst-again的常数、去掉线性项后@thm:tur-kst的常数$\frac{1}{2} (t - 1)^{1/2}$，以及@thm:drch-turan-bipartite的常数$h = 2 + t$。哪个最好？
:::

::: exercise exr:drch-ramsey-families {level=2}
用@thm:drch-ramsey-bipartite证明：对每个$k \ge 2$，有$r(C_{2k}) \le 128 k$；对每个$s \ge 1$，有$r(K_{s,s}) \le s^2 \, 2^{s+4}$。把第二个界与下界$r(K_{s,s}) \ge 2s$作比较。
:::

::: exercise exr:drch-r-c4 {level=2}
证明 $r(C_4) = 6$。对于上界，取 $K_6$ 中一个具有三条同色边的顶点 $v$。对于下界，对 $K_5$ 的边进行着色，使得每种颜色都形成一个5圈。与 @thm:drch-ramsey-bipartite 的界进行比较。
:::

::: exercise exr:drch-subdivision-turan {level=2}
设$F$是一个有$f \ge 1$个顶点和$q$条边的图，设$F'$为其1-细分。使用@thm:drch-turan-bipartite证明$\operatorname{ex}(n, F') < (f + q) \, n^{3/2}$。推得对每个固定的$F$，都有$\operatorname{ex}(n, F') = O(n^{3/2})$。
:::

::: exercise exr:drch-subdivision-random {level=2}
设$t \ge 1$为整数，且设$p = n^{-1/2 - 1/(2t)}$。

1. 证明$K_{2t+2}$的 1-细分有$v = (t + 1)(2t + 3)$个顶点和$e = (2t + 2)(2t + 1)$条边。
2. 证明：它在$G(n, p)$中的副本数的期望至多为$n^v p^e = n^{-(t+1)/t}$。
3. 利用 Markov 不等式（@thm:markov-inequality）推出：概率至少为$1 - n^{-(t+1)/t}$时，$G(n, p)$不含副本。
:::

::: exercise exr:drch-lean-degrees {level=2 lean=true}
在 Mathlib 中，有限图是一个`SimpleGraph V`，并带有`[Fintype V]`；`G.CliqueFree n`表示$G$不含$n$-团。

1. 在 Lean 中证明：顶点数少于$n$的图满足`CliqueFree n`，可应用`SimpleGraph.cliqueFree_of_card_lt`。由此推出：含$n$-团的图至少有$n$个顶点，并说明这如何给出$r(H) \ge \lvert V(H) \rvert$。
2. 用`G.degree v`表示`v`的度，陈述并证明：
$$ \frac{\bigl( \sum_v d(v) \bigr)^{t+1}}{n^t} \le \sum_v d(v)^{t+1} $$
在实数上成立，其中$n$是顶点数。使用`pow_sum_div_card_le_sum_pow`。再用`SimpleGraph.sum_degrees_eq_twice_card_edges`把度数和替换为$2e$，并说明这是@thm:drch-lemma证明中的哪一步。
:::

::: exercise exr:drch-compute-t {level=2 compute=true}
使用`examples/D4/dependent`中的`RandomBipartite`、`Choose`和`BipartiteBound`。随机生成一个二部图，每部分有 100 个顶点，$p = 1/2$。对$r = 2$、$m = 10$和$t = 1, \dots, 5$，用$Y$作为池，以 40 个种子运行`Choose`，并把$\lvert U \rvert$的平均值与界@eq:drch-bipartite作比较。哪个$t$得到的集合最大？该界能否很好地预测最优的$t$？
:::

::: exercise exr:drch-no-repetition {level=3}
将@thm:drch-lemma的证明修改为：$T$是包含$t$个不同顶点的均匀随机顶点集，且满足$t \le n$。

1. 证明$\mathbb{P}(S \subseteq A) = \binom{\lvert N(S) \rvert}{t} / \binom{n}{t}$，并证明它至多为$(\lvert N(S) \rvert / n)^t$。
2. 证明$G$中存在如引理所述的集合$U$，且它至少有$\sum_v \binom{d(v)}{t} / \binom{n}{t} - \binom{n}{r} (m/n)^t$个顶点。
3. 设$G$为$d$-正则图。证明新的第一项至多为$d^t / n^{t-1}$，因此“可重复选取顶点”的方案给出的界至少一样大。
:::

::: exercise exr:drch-bipartite-host {level=3}
设$H$如@thm:drch-turan-bipartite所述，且满足$r \le a$。设$G$为一个二部图，其两部分分别为$X$和$Y$，每部分各有$n$个顶点，且至少有$2h \, n^{2 - 1/r}$条边。利用@eq:drch-bipartite证明$G$包含一个$H$的副本，其中$A$在$X$中，$B$在$Y$中。
:::

::: exercise exr:drch-cube-basic {level=3}
设$d \ge 2$、$N = 2^{3d}$、$t = \lceil 3d/2 \rceil$、$m = 2^d$和$a = 2^{d-1}$。在$K_N$的二染色中，设$G$为边数较多的那种颜色的图。证明：当$G$取$r = d$时@eq:drch-condition成立，并推出$r(Q_d) \le 2^{3d}$。
:::

::: exercise exr:drch-subdivision-general {level=3}
设$F$是一个有$f \ge 2$个顶点和$q$条边的图。设$G$有$n$个顶点且至少有$\varepsilon n^2$条边，且满足$f + q \le \varepsilon^3 n$和$f \le \varepsilon \sqrt{n}$。证明$G$包含$F$的1-细分。
:::

::: exercise exr:drch-degenerate-embed {level=4 source=foxsudakov2011}
Fox 和 Sudakov 用两个丰富集嵌入退化图 [@foxsudakov2011, 引理7.1]。设$G$有顶点集$U_1$和$U_2$，使得对$k = 1, 2$，$U_k$中任意至多$r$个顶点都在$U_{3-k}$中至少有$n$个公共邻居。证明$G$包含每个有$n$个顶点的$r$-退化二部图。
:::

::: exercise exr:drch-tight-subdivision {level=4 source=foxsudakov2011}
Fox 和 Sudakov 用加权计数证明了 Alon、Krivelevich 和 Sudakov 的界 [@foxsudakov2011, 定理 8.1]。设$G$有含$k$个顶点的集合$U$，使得对每个满足$1 \le i \le \binom{k}{2}$的$i$，$U$中公共邻居少于$i$个且这些邻居在$U$之外的顶点对少于$i$对。证明$G$包含$K_k$的 1-细分。再证明每个有$n$个顶点和$\varepsilon n^2$条边的图都有这样的集合，其中$k$的阶为$\varepsilon \sqrt{n}$。
:::
