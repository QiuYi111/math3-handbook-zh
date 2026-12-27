---
title: 练习
---

::: exercise exr:drnd-cycle-hand {level=1}
在圈$C_5$上运行@alg:drnd-max-cut，顶点按沿圈的顺序排列。给出各边、每一步后的条件均值以及割的大小。这个割是最大的吗？
:::

::: exercise exr:drnd-sat-hand {level=1}
在四个子句$x_1 \lor x_2$、$\neg x_1 \lor x_2$、$x_1 \lor \neg x_2$和$\neg x_1 \lor \neg x_2$上运行@alg:drnd-max-sat。证明没有赋值能同时满足这四个子句，所以对$k = 2$而言，界$(1 - 2^{-k}) m$无法改进。
:::

::: exercise exr:drnd-tic-tac-toe {level=1}
在 3×3 棋盘上、以 8 条线为获胜集合的 Maker-Breaker 游戏中，计算$\Phi_0$以及 Maker 占据中心后的势。为什么@thm:drnd-erdos-selfridge不适用？证明 Maker 获胜。
:::

::: exercise exr:drnd-ramsey-small {level=1}
计算@prop:drnd-ramsey-coloring在$k = 3$和$n = 5$时的界，并找出$K_5$的一个不含单色三角形的着色。$n = 6$时的界是多少？
:::

::: exercise exr:drnd-poly-size {level=1}
当$p = 7$、$k = 3$时，@thm:drnd-polynomial-space的空间有多少个点？与@thm:drnd-sample-lower在 7 个变量时的界比较。
:::

::: exercise exr:drnd-greedy-bad {level=2}
设$t \ge 2$为偶数，$G$由$K_{t,t}$去掉两部分$x_1, \dots, x_t$和$y_1, \dots, y_t$，再去掉边$x_i y_i$得到。按顺序$x_1, y_1, x_2, y_2, \dots$运行@alg:drnd-max-cut。证明它割断$t^2/2$条边，而一共有$t(t-1)$条边，且存在一个割断所有边的割。
:::

::: exercise exr:drnd-weighted-cut {level=2}
设图上每条边$e$的权重为$c_e \ge 0$，总和为$C$。修改@alg:drnd-max-cut，使其找到一个权重至少为$C/2$的割，并证明。
:::

::: exercise exr:drnd-breaker-first {level=2}
本先走。证明若$\sum_{A} 2^{-\lvert A \rvert} < 1$，则本获胜。找出一个和为1的家族，使得兰兰获胜。
:::

::: exercise exr:drnd-property-b {level=2}
设$H$是一个$k$-均匀超图，满足$k \ge 2$，且边数少于$2^{k-1}$。使用条件期望法，求出其顶点的一个2-染色，使得没有单色边（@def:fmm-property-b）。运行时间是多少？
:::

::: exercise exr:drnd-small-sets {level=2}
设每个$S_1, \dots, S_m \subseteq [n]$至多有$s \ge 1$个点。修改@thm:drnd-set-balancing的证明，以求得一种着色，使得对每个$i$都有$\lvert \chi(S_i) \rvert < \sqrt{2 s \ln(2m)}$。
:::

::: exercise exr:drnd-lean-step {level=2 lean=true}
在 Lean 4 中使用 Mathlib，证明对实数而言，若$a \le (x + y)/2$，则$a \le x$或$a \le y$。然后证明非空有限选择集在`Finset.exists_le_of_le_expect`情形下的步骤：若$a$不超过$f$在$s$上的平均值，则存在$i \in s$使得$a \le f(i)$成立。
:::

::: exercise exr:drnd-compute-cut {level=2 compute=true}
使用`examples/D4/derandom`中的程序，画出50个有20个顶点、边概率为$1/2$的随机图。比较`MaxCut`和`EnumerationCut`的割，20次随机割中最好的割，以及最大割。每种割与最大割相差多少？
:::

::: exercise exr:drnd-three-wise {level=3}
设 $b \ge 2$，且设 $B_1, \dots, B_{b+1}$为独立的均匀比特。证明集合 $S \subseteq [b+1]$中满足 $1 \in S$的 $2^b$个比特 $Y_S$关于 @eq:drnd-parity是 3-wise 独立的。比较其空间大小与 @thm:drnd-sample-lower的上界。
:::

::: exercise exr:drnd-biased {level=3}
在偏置游戏中，兰兰先取1个点，然后本取$q \ge 1$个点，轮流进行。证明若$\sum_A (1 + q)^{-\lvert A \rvert} < 1/(1 + q)$，则本获胜。使用以$(1 + q)^{-f(A)}$为各项的势函数。
:::

::: exercise exr:drnd-kwise-sat {level=3}
设$\varphi$是一个有$n$个变量和$m$个子句的3-SAT公式。证明：若变量的取值是3-wise独立且均匀的比特，则满足子句数的平均值为$7m/8$。利用@exr:drnd-three-wise，搜索$O(n)$个点，可找到一个至少满足$7m/8$个子句的赋值。
:::

::: exercise exr:drnd-full-independence {level=3}
设$X_1, \dots, X_n$是有限空间上的独立随机变量，且$X_j$以正概率取$s_j \ge 2$个值。证明该空间至少有$s_1 s_2 \cdots s_n$个点具有正概率。与$k = n$情形下的@thm:drnd-sample-lower进行比较。
:::

::: exercise exr:drnd-lattice {level=4 source=raghavan1988}
设$A$是一个$m \times n$矩阵，元素在$[0, 1]$中，并设$p \in [0, 1]^n$。借助悲观估计，求$q \in \{0, 1\}^n$，使得对每个$i$都有$\lvert \sum_j a_{ij} (q_j - p_j) \rvert < \sqrt{n \ln(4m)/2}$。使用 Hoeffding 引理：对均值为0、取值在$[a, b]$中的$Z$，有$\mathbb{E} e^{\lambda Z} \le e^{\lambda^2 (b - a)^2/8}$（@lem:lln-hoeffding-lemma）。
:::

::: exercise exr:drnd-cube-lines {level=4 source=erdosselfridge1973}
设$k \ge 2$和$d \ge 1$。在棋盘$[k]^d$上的$k$子连线游戏中，获胜集是$k$个点组成的直线。证明共有$((k+2)^d - k^d)/2$条这样的直线。由此推出：若$(k+2)^d - k^d < 2^k$，则本获胜，并求出这对$d = 2$和$d = 3$给出的最小$k$。
:::
