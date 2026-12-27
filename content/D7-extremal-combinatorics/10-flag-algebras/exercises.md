---
title: 练习
---

::: exercise exr:flga-cycle-samples {level=1}
求三个顶点的四个图在$C_5$和$C_6$中的密度$d_0, \dots, d_3$。两次均测试@eq:flga-edge-density。
:::

::: exercise exr:flga-marked-three {level=1}
1. 一个根的旗的补旗仍是一个根的旗。对应$i = 0, \dots, 5$时，$\alpha_i$的补旗是什么？
2. 对四顶点上的 11 个图，分别数一数标记一个顶点后得到的旗有多少个。总和是多少？
:::

::: exercise exr:flga-edge-four {level=1}
用链式法则把边密度写成四个顶点上的图的线性组合。再用它求$C_5$的边密度。
:::

::: exercise exr:flga-marked-edge {level=1}
用旗$\alpha_0, \dots, \alpha_5$写出$e$，并对每一项取平均。验证结果是用三个顶点上的图写出的$\rho$。
:::

::: exercise exr:flga-edge-square {level=2}
在所有图的类中工作。

1. 写出大小为4的$e^3 = e \cdot e \cdot e$。
2. 用图写出$[\![ e^2 ]\!]$和$[\![ e^3 ]\!]$。用两种方法求它们在$K_{t,t}$极限下的值。
:::

::: exercise exr:flga-many-triangles {level=2}
设$\varphi$是图的极限，$\rho = \varphi(K_2)$和$\tau = \varphi(K_3)$。

1. 证明$\rho^2 \le \varphi(\frac13 D_2 + D_3)$和$\rho \ge \varphi(\frac23 D_2 + D_3)$。由此推出$\tau \ge \rho (2\rho - 1)$。
2. 设$\rho_0 > \frac12$。证明存在$\delta > 0$和$n_0$，使得每个有$n \ge n_0$个顶点、边密度至少为$\rho_0$的图至少有$\delta n^3$个三角形。
:::

::: exercise exr:flga-random-limit {level=2}
设$0 \le p \le 1$。对有$\ell$个顶点的图$F$，令$\varphi_p(F)$是$[\ell]$上的随机图与$F$同构的概率。其中每一对顶点以概率$p$独立地成为一条边。

1. 证明$\varphi_p$是所有图类的正同态$\mathcal{A}^\emptyset \to \mathbb{R}$。
2. 对于哪个$p$，成立$\varphi_p(D_0 + D_3) = \frac14$？
:::

::: exercise exr:flga-induced-path {level=2}
求$\varphi(D_2)$在图的极限$\varphi$上的最大值。那么三个随机顶点能张成一条含两条边的路径的情况最多出现多少次？
:::

::: exercise exr:flga-rank-one {level=2}
在@ex:flga-mantel-matrix中，把$Q$换成任意半正定矩阵$\begin{pmatrix} a & b \\ b & c \end{pmatrix}$。计算三个数$v(D_0), v(D_1), v(D_2)$。不用极限证明：该界只有对一个矩阵才等于$\frac12$，且这个矩阵的秩为 1。
:::

::: exercise exr:flga-mix-certificates {level=2}
同一图类、目标和$m$的两个证书给出界$B_1$和$B_2$。设$0 < \lambda < 1$。

1. 制作一张证书，其中给出的上界最多为$\lambda B_1 + (1 - \lambda) B_2$。
2. 设$B_1 = B_2 = B$，并假设$B$是$\varphi(T)$的真实最大值。对于哪些图$L$，新证书中有$v(L) = B$？
:::

::: exercise exr:flga-four-cycles {level=2}
设$N$是大小为 3 的旗，其类型有两个*不相邻*的根，第三个顶点与两根都相邻。设$N'$是根*相邻*时的同类旗。设$K_4^-$是$K_4$去掉一条边。

1. 证明 $[\![ N^2 ]\!] + [\![ N'^2 ]\!] = \frac13 C_4 + \frac13 K_4^- + K_4$。
2. 证明在每种极限下，该值至少为$\rho^4$。
:::

::: exercise exr:flga-ten-of-fourteen {level=2}
证明表中@lem:flga-pentagon-certificate里的$L_4$、$L_6$、$L_7$、$L_{11}$不是五边形吹胀图的诱导子图。证明其余十个是。
:::

::: exercise exr:flga-blowup-trick {level=3}
设$T$是一个有$h$个顶点的图。

1. 设$r \ge 3$，并假设对每个不含$K_r$的图的极限，都有$\varphi(T) \le B$。证明：每个有$n$个顶点的不含$K_r$的图至多有$B n^h / h!$个与$T$同构的诱导子图。这对$T = K_2$和$r = 3$意味着什么？
2. 对不含$C_5$的图的极限$\rho \le \frac12$，由@thm:esst-erdos-stone。证明第 1 部分的结论对这一图类和$T = K_2$不成立。哪一步不成立？
:::

::: exercise exr:flga-goodman-small {level=3}
$K_n$的边用两种颜色染色。

1. 设$n = 2k$为偶数。证明单色三角形的最少个数是$2 \binom k3$。当$n = 6$时，这个数是 2。
2. 证明当$n = 7$时，最小数是 4。
:::

::: exercise exr:flga-two-thirds {level=3}
设$g$为曲线@eq:flga-razborov-curve。

1. 不使用@thm:flga-razborov，证明$\frac29$是具有$\rho = \frac23$的极限的最小三角形密度。
2. 证明在每个区间内$g'(\rho) = \frac{3 (t - 1)(t + w)}{t (t + 1)}$。由此推出每段弧都是凹的。
3. 求$g$在$\rho = \frac23$两侧的斜率，并与抛物线的斜率比较。
:::

::: exercise exr:flga-no-finite-graph {level=3}
设$\varphi$是$\mathcal{A}^\emptyset$在所有图类上的正同态，设$G$是一个有$n \ge 2$个顶点的图。假设对所有至多有$n$个顶点的图$F$，都有$\varphi(F) = p(F; G)$。证明：$G$是完全图，或者没有边。因此，@exr:flga-random-limit的极限$\varphi_{1/2}$中不存在具有相同密度的有限图。

提示：$\varphi(G)$是什么？然后用@thm:ramsey-finite。
:::

::: exercise exr:flga-complete-four {level=4 source=razborov2007}
本导读为不含$K_4$、且满足$T = K_2$和$m = 4$的图找出一个紧致证书。使用带标志$e, \bar e$的类型1，以及带头尾为相邻根的标志$N_\emptyset, N_1, N_2, N_{12}$的类型。索引说明哪些根与第三个顶点相邻。

1. 求所有这些标志在$K_{t,t,t}$的极限中的值。在紧致证书中，哪些组合$a e + b \bar e$是可能的？
2. 取$e - 2\bar e$和$N_1 + N_2 - 2N_{12}$的平方。求它们在四个顶点上的十个图$L \ne K_4$中的平均值。
3. 求两个系数，使得对$K_{t,t,t}$中出现的每个$L$，都有$v(L) = \frac23$。检查其余的图。
4. 由此推出：任意不含$K_4$、有$n$个顶点的图至多有$\frac{n^2}{3}$条边。
5. 在参考文献中阅读：同一套代数如何用于图以外的其他结构。
:::

::: exercise exr:flga-list-fourteen {level=2 compute=true}
编写一个程序，列出五个顶点上的无三角形图（按同构意义）。让程序精确计算这些图在五边形吹胀的极限中的密度，用精确分数表示。验证这些密度之和为1。
:::

::: exercise exr:flga-lean {level=2 lean=true}
用Lean证明：$K_6$的边的任意二染色中，至少有两个同色三角形。用整数$x_{ij} \in \{0, 1\}$表示颜色，并对整数$d$使用不等式$(d - 2)(d - 3) \ge 0$。
:::

## 讨论一下

1. 以立方图为例子，向朋友解释：密度的平方怎样能证明关于三角形的结论。
2. 一个计算机程序找到一个证书，另一个程序验证它。这算证明吗？在相信它之前，你希望看到什么？
3. 关于五边形的证明并没有说明为什么五边形是最好的形状。你能在证书的哪里看到五边形的吹胀？
4. 小项目：选择一个小图$T$，用程序求在具有6、7和8个顶点的无三角形图中$T$的最大密度。猜测最好的极限。
