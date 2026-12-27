---
title: 紧性定理
---

## 方法

形如“对每个$\varepsilon$，存在一个$\delta$”的命题可以用反证法证明。如果它对某个$\varepsilon$不成立，那么对$\delta = 1, \frac{1}{2}, \frac{1}{3}, \dots$存在反例$G_1, G_2, \dots$。取一个子序列，它收敛到图元$W$；在$W$中，小的误差已经消失了。我们研究$W$，再把它的结构传回图。代价是证明没有给出$\delta$的值。

下一个引理是传回去的方法。它说明，$[0, 1]$的一个划分会给出顶点的一个划分，使得边数几乎相同。

::: lemma lem:glim-assign (从极限到图)
设$G$是有$n \ge 1$个顶点的图，$W$是图元，$\eta \ge 0$，$\varphi$是一个重排，满足$\lVert W_G - W^\varphi \rVert_\square \le \eta$。设$J_1, \dots, J_M$是把$[0, 1]$分成博雷尔集的划分，并设$B$是满足$1 \le a, b \le M$的数对$(a, b)$组成的集合，它关于交换$(b, a)$和$(a, b)$封闭。那么存在映射$\alpha \colon V(G) \to \{1, \dots, M\}$，使得$G$中满足$(\alpha(i), \alpha(j)) \in B$的边$ij$的条数至多为
$$ \frac{n^2}{2} \Big( \sum_{(a, b) \in B} \int_{J_a \times J_b} W + \lvert B \rvert \, \eta \Big) . $$ {#eq:glim-assign}
:::

::: proof
设$K_a = \varphi^{-1}(J_a)$。对所有顶点独立地随机选取$\alpha(i)$，满足$\mathbb{P}(\alpha(i) = a) = n \lvert I_i \cap K_a \rvert$。对固定的$(a, b)$，满足$ij \in E(G)$、$\alpha(i) = a$和$\alpha(j) = b$的有序对$(i, j)$的期望个数是
$$ \sum_{(i, j) \colon ij \in E(G)} n^2 \lvert I_i \cap K_a \rvert \lvert I_j \cap K_b \rvert = n^2 \int_{K_a \times K_b} W_G \le n^2 \Big( \int_{K_a \times K_b} W^\varphi + \eta \Big) = n^2 \Big( \int_{J_a \times J_b} W + \eta \Big) . $$
我们对$B$求和。每条边对应两个有序对，所以该引理中边的期望条数至多为@eq:glim-assign的值。存在一种对$\alpha$的选择，使其值不超过平均值。
:::

## 再次使用移除引理

::: theorem thm:glim-removal (图移除引理，通过极限方法)
设$H$是有$h$个顶点、至少有一条边的图。对每个$\varepsilon > 0$，存在一个$\delta > 0$，具有如下性质：若一个$n \ge 1$个顶点的图中$H$的副本至多有$\delta n^h$个，那么我们可以删去至多$\varepsilon n^2$条边，使剩下的图不含$H$。
:::

这就是@thm:rmvl-graph-removal。新的证明不使用塞迈雷迪正则引理。

::: proof
思路：反例的极限$W$满足$t(H, W) = 0$。我们把$[0, 1]$切成小区间，并删去这样的边：它所在的块中，集合$W > 0$没有几乎填满该块。

*极限。* 假设该定理对$H$和$\varepsilon$不成立。那么对每个$k \ge 1$，存在一个图$G_k$，它有$n_k$个顶点，至多有$\frac{1}{k} n_k^h$个$H$的副本，并且删去至多$\varepsilon n_k^2$条边也不能使它不含$H$。$G_k$至少有一个副本，所以$n_k^h \ge k$，且$n_k \to \infty$。每个副本至多来自$h!$个单射，不是单射的映射至多有$\binom{h}{2} n_k^{h-1}$个。所以$t(H, G_k) \le \frac{h!}{k} + \binom{h}{2} \frac{1}{n_k} \to 0$。由@thm:glim-compactness，我们可以假设对某个图元$W$有$\delta_\square(G_k, W) \to 0$。由@thm:glim-counting得$t(H, W) = 0$。

*好块。* 设$Z = \{ (x, y) : W(x, y) > 0 \}$。对$m \ge 1$，把$[0, 1]$分成$M = 2^m$个等长的区间$J_1, \dots, J_M$。如果$Z$覆盖的面积超过该块面积的$1 - \frac{1}{2e(H)}$，就称块$J_a \times J_b$是*好块*，否则称为坏块。假设存在映射$\theta \colon V(H) \to \{1, \dots, M\}$，使得对$H$的每条边$uv$，$J_{\theta(u)} \times J_{\theta(v)}$都是好块。独立地选取点$x_v$，它们在$J_{\theta(v)}$中均匀分布。对每条边，$(x_u, x_v) \notin Z$的概率小于$\frac{1}{2e(H)}$。所以$W(x_u, x_v)$全部为正的概率大于$\frac{1}{2}$，从而$t(H, W) > 0$。这是矛盾。因此这样的映射$\theta$不存在。

*坏块很小。* 设$g_m$是$\mathbf{1}_Z$在每个块上的平均值。函数$g_1, g_2, \dots$在正方形上构成有界鞅，由@thm:mconv-levy-upward可得在$L^1$中$g_m \to \mathbf{1}_Z$，因为各步的块生成$[0, 1)^2$的博雷尔集。在$Z$中位于坏块的点处，$\mathbf{1}_Z - g_m \ge \frac{1}{2e(H)}$。所以$Z$落在坏块中的部分面积至多为$2e(H) \lVert \mathbf{1}_Z - g_m \rVert_1$，而$W$在所有坏块上的积分也不超过这个值。我们固定一个$m$，使该积分至多为$\varepsilon$。

*删除。* 设$B$是由坏块组成的数对$(a, b)$的集合。取足够大的$k$，使$\delta_\square(G_k, W) < \eta$且$\eta = \frac{\varepsilon}{M^2}$。@lem:glim-assign给出映射$\alpha \colon V(G_k) \to \{1, \dots, M\}$，使得至多有$\frac{n_k^2}{2} (\varepsilon + M^2 \eta) = \varepsilon n_k^2$条边$ij$的块$(\alpha(i), \alpha(j))$是坏块。删去这些边。如果剩下的图含有$H$的一个副本，那么$\alpha$会给出一个从$V(H)$到$\theta$的映射，把每条边都映到好块。这样的映射不存在。所以剩下的图不含$H$，这与$G_k$的选取矛盾。
:::

## 无数字的稳定性

Mantel 定理（@thm:tur-mantel）有一个稳定性形式：一个边数接近$\frac{n^2}{4}$的无三角形图，与图$T_2(n)$（即两边尽可能相等的完全二部图）很接近。在第一章中，这有一个显式的$\delta$（@thm:tstb-stability）。用极限，我们只需解决图元的极值问题，而它有唯一的精确解。

::: proposition prop:glim-stability (三角形问题的稳定性)
对每个$\varepsilon > 0$，存在一个$\delta > 0$，使得对所有$n \ge 1$，每个有$n$个顶点、至少有$\frac{n^2}{4} - \delta n^2$条边的无三角形图，到$T_2(n)$的距离至多为$\varepsilon n^2$（@def:tstb-edit-distance）。
:::

::: proof
假设存在$\varepsilon$使结论不成立，设$G_k$是$\delta = \frac{1}{k}$中一个有$n_k$个顶点的反例。若$n_k$中有某个$n$出现无穷多次，则当$k$充分大时$\frac{n^2}{4} - \frac{n^2}{k} > \lfloor \frac{n^2}{4} \rfloor - 1$成立。于是$G_k$有$\lfloor \frac{n^2}{4} \rfloor$条边，并且是$T_2(n)$由@thm:tur-mantel，矛盾。因此$n_k \to \infty$，不妨设$\delta_\square(G_k, W) \to 0$。

*极限。* 我们有$t(K_3, W) = 0$和$t(K_2, W) = \lim \frac{2 e(G_k)}{n_k^2} \ge \frac{1}{2}$。令$d = d_W$。对于几乎每个满足$W(x, y) > 0$的$(x, y)$，都有$\int W(x, z) W(y, z) \, dz = 0$。因此$W(x, \cdot)$和$W(y, \cdot)$在交集为空集的两个集合上为正，且$d(x) + d(y) \le 1$。两边乘以$W(x, y)$并积分：
$$ 2 \int_0^1 d(x)^2 \, dx = \int W(x, y) \big( d(x) + d(y) \big) \, dx \, dy \le \int W = \int_0^1 d(x) \, dx . $$
由$q = \int_0^1 d$得$2 q^2 \le 2 \int d^2 \le q$。所以$q \le \frac{1}{2}$，从而$q = \frac{1}{2}$且$\int d^2 = q^2$。这说明$d = \frac{1}{2}$几乎处处成立。对于几乎每个满足$W(x, y) > 0$的$(x, y)$，这两个交集为空集的集合各自的测度至少为$d(x) = d(y) = \frac{1}{2}$。因此两者测度都为$\frac{1}{2}$，且$W(x, \cdot) = 1$在第一个集合上成立。固定这样的$x$，它还满足$\int W(x, z) W(x, z') W(z, z') \, dz \, dz' = 0$，并令$A = \{ z : W(x, z) > 0 \}$。则$\lvert A \rvert = \frac{1}{2}$和$W = 0$在$A \times A$上几乎处处成立。由于$d = \frac{1}{2}$，可得$W = 1$在$A \times A^c$和$A^c \times A$上成立，进而$W = 0$在$A^c \times A^c$上几乎处处成立。

*回到图。* 设$\eta > 0$。当$k$充分大时，有$\frac{1}{k} < \eta$、$\frac{1}{n_k} < \eta$和$\delta_\square(G_k, W) < \eta$。我们对$J_1 = A$、$J_2 = A^c$和$B = \{ (1, 1), (2, 2) \}$应用@lem:glim-assign。它把$n = n_k$个顶点划分为$X$和$Y$，其中$X$和$Y$内部的边数至多为$\eta n^2$。从$X$到$Y$至少有$\frac{n^2}{4} - 2 \eta n^2$条边。因此$\lvert X \rvert \lvert Y \rvert \ge \frac{n^2}{4} - 2 \eta n^2$，即$\big\lvert \lvert X \rvert - \frac{n}{2} \big\rvert \le \sqrt{2 \eta} \, n$，且$X$与$Y$之间至多有$2 \eta n^2$对不是边。至多做$3 \eta n^2$次修改后，$G_k$就是以$X$和$Y$为两部分的完全二部图。若把至多$\sqrt{2 \eta} \, n + 1$个顶点移到另一侧，每个至多需$n$次修改，就得到$T_2(n)$。所以距离至多为$(4 \eta + \sqrt{2 \eta}) n^2$。当$\eta$较小时，这小于$\varepsilon n^2$，矛盾。
:::

## 拟随机图有一个常数极限

::: proposition prop:glim-quasirandom (常数极限)
设$0 \le p \le 1$，并设$G_1, G_2, \dots$是一列顶点数趋于无穷的图。以下陈述等价：(a) 该序列是密度为$p$的拟随机序列；(b)$\delta_\square(G_n, p) \to 0$；(c)$t(K_2, G_n) \to p$且$t(C_4, G_n) \to p^4$。
:::

::: proof
重排不改变常数，所以$\delta_\square(G_n, p) = \lVert W_{G_n} - p \rVert_\square$。由@eq:glim-discrepancy，(a)与(b)等价。由@thm:glim-counting，(b)蕴含(c)。现在设(c)成立，并假设对无穷多个$n$有$\delta_\square(G_n, p) \ge \varepsilon > 0$。由紧性，其中一些图收敛到一个图式$W$，满足$\delta_\square(W, p) \ge \varepsilon$。同时有$t(K_2, W) = p$和$t(C_4, W) = p^4$。由@exr:glim-c4-equality得$W = p$几乎处处成立，矛盾。
:::

这是@thm:szrl-quasirandom的主要部分，一句话解释了该定理中各种性质为何等价：它们每一个都迫使极限为常数。

::: check chk:glim-applications
1. 在证明@thm:glim-removal时，为什么只删去$W = 0$几乎处处成立的块中的边还不够？
2. 哪个图式是图$T_3(n)$在等价意义下的极限？求它的边密度和三角形密度。
3. 设$G_n$是顶点数为$n$的图，$t(K_2, G_n) \to \frac{1}{2}$，$t(C_4, G_n) \to \frac{1}{16}$。求$t(K_3, G_n)$的极限。
:::
