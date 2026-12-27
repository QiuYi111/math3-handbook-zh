---
title: 答案与解法
---

## 自我检测

::: answer chk:glim-opening
1. 行是$0001$、$0011$、$0101$和$1110$。有 4 条边：$14$、$23$、$24$和$34$。这与$\frac{n^2}{4}$在$n = 4$时的情况一致。
2. 边$12$、$13$和$23$的概率分别为$\frac{1}{2}$、$\frac{1}{3}$和$\frac{2}{3}$。它们相互独立，所以答案是$\frac{1}{9}$。
3. 矩阵的每个元素是 0 或 1，与 $\frac{1}{2}$ 相差 $\frac{1}{2}$。所以对每个图，$L^1$ 距离都是 $\frac{1}{2}$。
:::

::: answer chk:glim-graphons
1. 图中有一个三角形，给出 6 个映射，所以$t(K_3, G) = \frac{6}{125}$。度数为$2, 2, 3, 2, 1$。$P$的映射就是选定一个中间顶点和它的两个邻点，允许重复。所以$t(P, G) = \frac{4 + 4 + 9 + 4 + 1}{125} = \frac{22}{125}$。
2. 星：由@eq:glim-product-density，它的密度是$\frac{1}{5} \cdot \left( \frac{1}{2} \right)^4 = \frac{1}{80}$；4-圈是$\frac{1}{81}$。
3. 新图有$m n$个顶点。从$H$到它的图是一个从$H$到$G$的图，再加上对$H$每个顶点的一种$m$选择。因此$\hom$以因子$m^{v(H)}$增长，所有图的数量也相应增长。（如果这些群是区间，新图也有相同的图元$W_G$。）
:::

::: answer chk:glim-cut-distance
1. 一个块的积分是$\frac{1}{4}$。对于$I, J \subseteq \{1, 2\}$，在$I \times J$上的值之和为$\pm 1$或$0$。因此割范数是$\frac{1}{4}$。
2. 由@thm:glim-counting可知，边密度介于$0.49$与$0.51$之间，三角形的密度与$\frac{1}{8}$的差值最多为$3 \cdot 0.01 = 0.03$。
3. 差值$W_{G'} - W_G$非负，因此最大的积分是整个正方形上的积分。它在面积为$\frac{1}{n^2}$的$2m$个块上的值为1。
:::

::: answer chk:glim-compactness
1. $x$两半的平均值是$\frac{1}{4}$和$\frac{3}{4}$。所以$W_{\mathcal{P}}$的取值是$\frac{1}{16}$、$\frac{3}{16}$、$\frac{3}{16}$和$\frac{9}{16}$。它们的平均值是$\frac{1}{4} = t(K_2, W)$。
2. 交换数字$1$和$n$的映射$\varphi$是一个重排，并且$W_1^\varphi = W_n$几乎处处成立。因此$\delta_\square(W_n, W_1) = 0$。对于$n \ne m$，设$S$为数字$n$和$m$分别是$0$和$0$的$x$的集合，并设$T$为数字是$0$和$1$的$y$的集合。在$S \times T$上有$W_n = 1$和$W_m = 0$，面积为$\frac{1}{16}$。因此没有子列在割范数意义下收敛。
3. 在弱引理中，能量至多为1。在第3步中，需要步骤函数的值具有收敛的子列。在第3步和第4步中，涉及有界收敛以及鞅的收敛。
:::

::: answer chk:glim-sampling
1. 由@eq:glim-sample-density可知，概率为$t(K_3, W) = \frac{1}{27}$。期望边数为$\binom{n}{2} \cdot \frac{1}{4}$。
2. 每个顶点以概率$\frac{1}{2}$独立地位于两个部分之一。两部分之间的所有边都存在，其他边均不存在。因此这是一个两边大小随机的完全二部图。
3. 不对。两种情况的边密度都趋于$\frac{1}{2}$。但当$n$为偶数时，三角形密度趋于$\frac{1}{4}$；当$n$为奇数时，三角形密度为0。
:::

::: answer chk:glim-applications
1. 那么，一个在$Z$中占很小但非零份额的块会保留其边，“使$\theta$到好块的映射给出$t(H, W) > 0$”这一步就会失败。在这样的块中，随机点$x_u, x_v$几乎总是错过$Z$，因此$G_k$的其余部分仍可能包含$H$。
2. $K_3$的图元：三个长度为$\frac{1}{3}$的区间，对角块上为0，其余位置为1。边密度为$\frac{2}{3}$，三角形密度为$\frac{6}{27} = \frac{2}{9}$。
3. 由@prop:glim-quasirandom应用于$p = \frac{1}{2}$，图形收敛于常数$\frac{1}{2}$。因此极限为$\frac{1}{8}$。
:::

::: answer chk:glim-sidorenko
1. 这条路径是一棵树，因此具有该性质。五边形不是二部图，因此不具有该性质。在$K_{3,3}$中去掉一条边后，每一侧仍各有两个顶点与另一侧的全体顶点相邻，因此@thm:glim-cfs适用。在六边形$1, \dots, 6$中加入对角线$14$后，顶点1与2、4、6相邻，而这正是另一侧的全体顶点，因此@thm:glim-cfs适用。
2. 对一片叶子的点进行积分。这得到因子$p$，并剩下一棵少一条边的树。经过$e(T)$步后，结果为$p^{e(T)}$。
3. 这里$p = \frac{2000}{10\,000} = \frac{1}{5}$，所以$t(K_{2,3}, G) \ge \left( \frac{1}{5} \right)^6 = 0.000064$。共有$100^5 = 10^{10}$个映射，因此其中至少有$640\,000$个是同态。
:::

::: answer chk:glim-status
1. 对于森林$F$，当每个图核的度数都相等时，等号成立。例如$K_2$的图核，它不是常数。
2. 对$W(x, y) W(y, z) W(z, x)$积分。$r_1$、$r_2$和$r_1 r_2$的积分分别为0，且$r_1^2 = r_2^2 = 1$。因此，$W$中三个项的乘积的积分在三个项不全都属于同一类时为0。这只剩下$\frac{1}{8} + \frac{1}{64} - \frac{1}{64} = \frac{1}{8}$和$t(K_2, W) = \frac{1}{2}$。
3. 变量$\xi_i$是点$x_i$，而$\lambda_{ij}$决定$ij$是否为一条边。图具有对称性，因此行与列使用相同的点。变量$\alpha$不出现，因为$W$是固定的。
:::

::: answer chk:glim-computing
1. 在循环顺序$S_v = \{1, v - 1\}$中对于$3 \le v \le 6$，所以这些集合最多有2个元素。如果某一边的三个顶点先出现，那么$S_4$包含这三个顶点。
2. 对于$J = \{1, 2\}$，各行之和均为0，因此$I$为空集，搜索以0结束。对于$J = \{1\}$，它对正号找到$I = \{1\}$，对负号找到$I = \{2\}$，得到值$\frac{1}{4}$，即割范数。这就是搜索需要多次随机起点的原因。
3. $t(K_2, G) = \frac{2 e(G)}{400}$，且$e(G)$的平均值是$\frac{190}{4}$。因此，平均值是$\frac{95}{400} = 0.2375$。因子$1 - \frac{1}{20}$来自对角线。
:::

## 练习题

::: solution exr:glim-two-blocks
$t(K_2, W) = \frac{1}{4} \left( 1 + \frac{1}{2} + \frac{1}{2} + 0 \right) = \frac{1}{2}$。就三角形而言，三个点所在块有8种选择。如果三个点都在第一个块，乘积为1。如果恰有一个点在第二个块，这有3种方式，乘积为$1 \cdot \frac{1}{2} \cdot \frac{1}{2}$。其余情况下至少有两个点在第二个块，乘积为0。因此$t(K_3, W) = \frac{1}{8} \left( 1 + \frac{3}{4} \right) = \frac{7}{32}$。
:::

::: solution exr:glim-constant
被积函数是常数$p^{e(H)}$，所以$t(H, W) = p^{e(H)}$。它对所有$p$都相同，当且仅当$H$没有边。此时它为1。
:::

::: solution exr:glim-path-c5
选择中间顶点有5种方式，每个端点有2种方式。这给出$5 \cdot 2 \cdot 2 = 20$个映射。其中两端不同的有$5 \cdot 2 \cdot 1 = 10$个，这些就是单射。因此$t(P, C_5) = \frac{20}{125} = \frac{4}{25}$。
:::

::: solution exr:glim-complete-bipartite
这个图核在$[0, \frac{1}{2})^2$和$[\frac{1}{2}, 1]^2$上为0，在其他地方为1。它是$K_2$的图核。因此$t(K_2, W) = \frac{2}{4} = \frac{1}{2}$。在16个映射中，4圈到$K_2$有2个同态，所以$t(C_4, W) = \frac{1}{8}$。三角形没有同态，因此$t(K_3, W) = 0$。
:::

::: solution exr:glim-cut-l1
1. 对于所有$S$和$T$，都有$\lvert \int_{S \times T} U \rvert \le \int_{S \times T} \lvert U \rvert \le \lVert U \rVert_1$。如果$U \ge 0$，那么$S = T = [0, 1]$取等号。
2. $\lvert U \rvert = 1$处处成立，所以$\lVert U \rVert_1 = 1$。对于两个不同的列$j$和$l$，有$\sum_i u_{ij} u_{il} = \sum_i (-1)^{i \cdot (j + l)} = 0$，因为$j$和$l$在某个位置上不同，而改变$i$在该位置上的数字会改变符号。对于$j = l$，和为$n$。因此，对于名称集合$I$和$J$，
$$ \Big\lvert \sum_{i \in I} \sum_{j \in J} u_{ij} \Big\rvert \le \lvert I \rvert^{1/2} \Big( \sum_i \Big( \sum_{j \in J} u_{ij} \Big)^2 \Big)^{1/2} = \lvert I \rvert^{1/2} \big( n \lvert J \rvert \big)^{1/2} \le n^{3/2} . $$
由@eq:glim-cut-steps可知，我们将$n^2$除得$\lVert U \rVert_\square \le \frac{1}{\sqrt{n}}$。
:::

::: solution exr:glim-cut-functions
1. 记$f = f^+ - f^-$和$g = g^+ - g^-$，采用取值为$[0, 1]$的正部和负部。积分是四个带符号的积分之和，由@lem:glim-cut-functions的第1部分可知，每个积分的绝对值至多为$\lVert U \rVert_\square$。
2. 设$U$为阶梯函数，它有两个长度为$\frac{1}{2}$的块，对角块上的取值为$1$，其他块上的取值为$-1$。设$f = g = 1$在$[0, \frac{1}{2})$上，$f = g = -1$在其他处。则$f(x) U(x, y) g(y) = 1$处处成立，因此积分为1。由@sec:glim-cut-distance的第一问，割范数为$\frac{1}{4}$。
:::

::: solution exr:glim-distance-zero
1. 设$\varphi$通过平移交换区间$[\frac{1}{4}, \frac{1}{2})$和$[\frac{1}{2}, \frac{3}{4})$。这会交换$x$的前两个二进制数字。$U(x, y) = 1$意味着首位数字相等（除去一个零测集）。所以$U^\varphi = W$几乎处处成立，且$\delta_\square(U, W) = 0$。当$x$和$y$的两个数字中恰好一个相同时，函数$U$和$W$不同。这种情况发生的概率为$\frac{1}{2}$，因此$\lVert U - W \rVert_1 = \frac{1}{2}$。
2. 将$[0, 1)$划分为区间$K_l = [\frac{l-1}{2n}, \frac{l}{2n})$（$1 \le l \le 2n$）。对于$1 \le l \le n$，设$\varphi$将$K_{2l-1}$移到$K_l$，将$K_{2l}$移到$K_{n+l}$。对于$x \in K_{2l-1} \cup K_{2l} = [\frac{l-1}{n}, \frac{l}{n})$，数$\{2\varphi(x)\}$落在同一个区间$[\frac{l-1}{n}, \frac{l}{n})$中。因此$\lvert \{2 \varphi(x)\} - x \rvert \le \frac{1}{n}$和$\lvert W^\varphi(x, y) - xy \rvert \le \frac{2}{n}$。这对每个$n$都给出$\delta_\square(U, W) \le \frac{2}{n}$。

   现在假设对某个重排$\varphi$有$\lVert U - W^\varphi \rVert_\square = 0$。那么$U = W^\varphi$几乎处处成立。对$y$积分，由于$\int_0^1 \{2 \varphi(y)\} \, dy = \int_0^1 \{2y\} \, dy = \frac{1}{2}$，对几乎每个$x$都有$x = \{2\varphi(x)\}$。所以$\varphi(x) = \frac{x}{2}$或$\varphi(x) = \frac{x + 1}{2}$。设$A$为第一种情形下$x$所成的集合。由于$\varphi$保持测度，$\lvert A \rvert = \lvert \varphi^{-1}([0, \frac{1}{2})) \rvert = \frac{1}{2}$。集合$S = \{ \frac{x}{2} : x \in A \}$的测度为$\frac{1}{4}$。但$\varphi^{-1}(S)$在零测集之外等于$A$，测度为$\frac{1}{2}$。这矛盾。
:::

::: solution exr:glim-stars
1. 对于中心的一个固定点$x$，这$r$条轨道上的点相互独立，而每条轨道上的积分都给出$d_W(x)$。
2. 设$q = \int_0^1 d_W = t(K_2, W)$。由詹森不等式，对函数$u^{r/2}$和函数$u^2$，有$\int d_W^r \ge \left( \int d_W^2 \right)^{r/2} \ge q^r$。如果两端相等，则$\int d_W^2 = q^2$，即$\int (d_W - q)^2 = 0$。所以$d_W = q$几乎处处成立。如果$d_W$为常数，则两边都是$q^r$。
3. $d_W(x) = x$，所以密度是 $\int_0^1 x^r \, dx = \frac{1}{r+1}$。
:::

::: solution exr:glim-c4-equality
@eq:glim-four-cycle中的两个步骤都是等式。第二个等式给出$\int d_W^2 = p^2 = \left( \int d_W \right)^2$。因此$\int (d_W - p)^2 = 0$，且$d_W = p$几乎处处成立。对于$U = W - p$，这意味着：对几乎所有的$x$，都有$\int U(x, y) \, dy = 0$。

将$W = p + U$代入$t(C_4, W)$并展开。每一项对应一个边集，即4环中带因子$U$的边所成的集合$E$，其余边带因子$p$。若$E$既非空也非整个环，则有某个顶点恰好只在$E$的一条边上，而对该顶点的点作积分得0。因此$p^4 = t(C_4, W) = p^4 + t(C_4, U)$，且$t(C_4, U) = 0$。

设 $K(x, y) = \int_0^1 U(x, z) U(y, z) \, dz$。则 $\int K^2 = t(C_4, U) = 0$，因此 $K = 0$几乎处处成立。对于一个集合 $S$
$$ \int_0^1 \Big( \int_S U(x, z) \, dx \Big)^2 dz = \int_{S \times S} K = 0 . $$
所以 $\int_S U(x, z) \, dx = 0$ 对几乎每一个 $z$ 成立，且 $\int_{S \times T} U = 0$ 对所有集合 $S$ 和 $T$ 成立。因此 $\lVert U \rVert_\square = 0$，且 $U = 0$ 几乎处处成立，正如我们在 @def:glim-cut-norm 之后所见。
:::

::: solution exr:glim-triangle-fails
在8种块的选择中，有2种情况是将三个点都放在同一个块里，其乘积为$a^3$。在其余6种情况下，有两个点在一个块里，第三个点在另一个块里，其乘积为$a b^2$。所以
$$ t(K_3, W) = \frac{2a^3 + 6ab^2}{8} = \frac{(a+b)^3 + (a-b)^3}{8} = p^3 + \Big( \frac{a-b}{2} \Big)^3 . $$
对每个满足$0 < p < 1$的$p$，取$a = p - \eta$和$b = p + \eta$，其中$\eta > 0$很小。此时这个三角形的密度为$p^3 - \eta^3 < p^3$。
:::

::: solution exr:glim-bipartite
如果$H$不是二部图，则不存在从$H$到$K_2$的同态。所以$t(H, K_2) = 0$，且$H$至少有一条边。但$t(K_2, K_2)^{e(H)} = 2^{-e(H)} > 0$。因此$H$不具备该性质。

现在设$W(x, y) = \mathbf{1}_S(x) \mathbf{1}_S(y)$，且$s = \lvert S \rvert$。设$r$为$H$中不是孤立点的顶点个数。当所有这些顶点的点都位于$S$中时，被积函数为1，否则为0，因此$t(H, W) = s^r$。度数之和为$2 e(H)$，所以$r \le 2 e(H)$。由$0 \le s \le 1$得$t(H, W) = s^r \ge s^{2 e(H)} = t(K_2, W)^{e(H)}$。
:::

::: solution exr:glim-c6
1. 从$C_k$到$G$的同态就是一个有$k$步的闭游走。这类游走的条数是$A^k$的迹，其中$A$是邻接矩阵，迹为$\sum_i \lambda_i^k$。再除以$n^k$。
2. 设$\mathbf{1}$为各分量全为1的向量。由谱定理，$\lambda_1 \ge \frac{\mathbf{1}^{\mathsf T} A \mathbf{1}}{n} = \frac{2 e(G)}{n} = n \, t(K_2, G) \ge 0$。各项$\lambda_i^6$都不小于0，因此$t(C_6, G) \ge \left( \frac{\lambda_1}{n} \right)^6 \ge t(K_2, G)^6$。正如@def:glim-sidorenko之后所见，对所有图成立的不等式推出它对所有图元也成立。
3. 设$q_i = \lambda_i^2$。最大的$q_i$不超过$\left( \sum_i q_i^2 \right)^{1/2}$。因此$\sum_i q_i^3 \le \left( \sum_i q_i^2 \right)^{1/2} \sum_i q_i^2 = \left( \sum_i \lambda_i^4 \right)^{3/2}$。即$t(C_6, G)^2 \le t(C_4, G)^3$。对于图元$W$，取满足$\delta_\square(G_n, W) \to 0$的图$G_n$（@thm:glim-sampling）。两种密度都根据@thm:glim-counting收敛。
:::

::: solution exr:glim-weak
1. 设$R$是$\mathcal{P}$的两个部分之积，且面积为正。它是$\mathcal{P}'$中若干块的并。因此$\int_R W_{\mathcal{P}'} = \int_R W = \int_R W_{\mathcal{P}}$。由于$W_{\mathcal{P}}$在$R$上是常数，也有$\int_R W_{\mathcal{P}'} W_{\mathcal{P}} = \int_R W_{\mathcal{P}}^2$。对所有的$R$求和得$\int W_{\mathcal{P}'} W_{\mathcal{P}} = q(\mathcal{P})$，因此$\int (W_{\mathcal{P}'} - W_{\mathcal{P}})^2 = q(\mathcal{P}') - 2 q(\mathcal{P}) + q(\mathcal{P})$。
2. 设$\mathcal{P}'$为新的划分。$S$和$T$是其部分的并集，因此$\int_{S \times T} W = \int_{S \times T} W_{\mathcal{P}'}$。利用柯西-施瓦茨不等式
$$ \varepsilon^2 < \Big( \int_{S \times T} (W_{\mathcal{P}'} - W_{\mathcal{P}}) \Big)^2 \le \lvert S \rvert \lvert T \rvert \int (W_{\mathcal{P}'} - W_{\mathcal{P}})^2 \le q(\mathcal{P}') - q(\mathcal{P}) . $$
3. 从$\mathcal{P}_0$开始。只要$\lVert W - W_{\mathcal{P}} \rVert_\square > \varepsilon$成立，就存在如第2部分所述的集合$S$和$T$，并把每个部分至多分成4个部分。经过$s$步后$1 \ge q(\mathcal{P}) \ge s \varepsilon^2$，因为$0 \le W_{\mathcal{P}} \le 1$。因此该过程最多在$\frac{1}{\varepsilon^2}$步后停止，最多有$m_0 \, 4^{1/\varepsilon^2}$个部分。证明只用到平均和柯西-施瓦茨不等式，不用任何关于极限的命题。所以不存在循环论证。
:::

::: solution exr:glim-not-l1-compact
设$D_k$为@exr:glim-cut-l1第2部分中的函数$U$，取$n = 2^k$，并设$W_k = \frac{1}{2} (1 + D_k)$。图元（graphon）的取值为0或1。对每个重排$\varphi$，都有$\lVert W_k^\varphi - \frac{1}{2} \rVert_\square = \frac{1}{2} \lVert D_k \rVert_\square \le \frac{1}{2} \cdot 2^{-k/2}$和$\lVert W_k^\varphi - \frac{1}{2} \rVert_1 = \frac{1}{2}$。

假设对某个子列有$\lVert W_{k_j}^{\varphi_j} - U \rVert_1 \to 0$。那么它在割范数中也收敛，于是$\lVert U - \frac{1}{2} \rVert_\square \le \lVert U - W_{k_j}^{\varphi_j} \rVert_\square + \lVert W_{k_j}^{\varphi_j} - \frac{1}{2} \rVert_\square \to 0$。所以$U = \frac{1}{2}$几乎处处成立。但这又导致对所有$j$都有$\lVert W_{k_j}^{\varphi_j} - U \rVert_1 = \frac{1}{2}$，矛盾。
:::

::: solution exr:glim-disjoint-copies
1. 根据@eq:glim-disjoint-union，有$t(kH, W) = t(H, W)^k$，且$e(kH) = k \, e(H)$。对非负数$u, v \ge 0$，有$u^k \ge v^k$当且仅当$u \ge v$。把它用于$u = t(H, W)$和$v = t(K_2, W)^{e(H)}$。
2. 从$V(H)$到$V(G) \times V(G')$的映射由一对映射组成，它到$G \times G'$的同态当且仅当两个映射都是同态。因此$t(H, G \times G') = t(H, G) \, t(H, G')$；对$K_2$也同理。设$G^k$为$k$个$G$的积。$G^k$的假设给出$t(H, G)^k \ge c \, t(K_2, G)^{k e(H)}$。取$k$次方根，并令$k \to \infty$。当$c^{1/k} \to 1$时，对每个图$G$都有$t(H, G) \ge t(K_2, G)^{e(H)}$。正如@def:glim-sidorenko之后所见，这就给出了该性质。
:::

::: solution exr:glim-growing
1. 设$P_n$为各块$I_i \times I_j$上的阶梯函数：当$i \ne j$时取$\left( \frac{\min(i, j)}{\max(i, j)} \right)^s$，当$i = j$时取0。$G_n$的矩阵在$i < j$处的元素相互独立，它们的期望是$P_n$的取值。因此同样的证明给出界@eq:glim-sample-tail，并且几乎必然有$\lVert W_{G_n} - P_n \rVert_\square \to 0$。现在设$0 < x < y \le 1$，令$x \in I_i$和$y \in I_j$，其中$i$和$j$依赖于$n$。则$\frac{i}{n} \to x$且$\frac{j}{n} \to y$。当$n$很大时，有$i < j$且$P_n(x, y) = \left( \frac{i}{j} \right)^s \to \left( \frac{x}{y} \right)^s = W(x, y)$。由对称性，$P_n \to W$几乎处处成立；再由@cor:mct-bounded得$\lVert P_n - W \rVert_1 \to 0$。结论成立，因为$\lVert P_n - W \rVert_\square \le \lVert P_n - W \rVert_1$。
2. 由@thm:glim-counting可知，该极限为
$$ t(K_2, W) = 2 \int_0^1 \int_0^y \Big( \frac{x}{y} \Big)^s dx \, dy = 2 \int_0^1 \frac{y}{s+1} \, dy = \frac{1}{s+1} . $$
当$s = 1$时，它等于$\frac{1}{2}$，此时是@sec:glim-opening的增长图。当$s \to 0$时，它趋于1：几乎所有点对都是边。当$s \to \infty$时，它趋于0：新顶点大多只连接与它年龄相差不大的顶点，而这样的顶点很少。
:::

::: solution exr:glim-cube
1. 这个映射将$010$与$100$互换，将$011$与$101$互换。设$x_1, x_2, x_3, x_4$为$000, 001, 110, 111$的顶点。在这四个顶点中，存在从$000$到$001$的边，以及从$110$到$111$的边。顶点$100$和$101$彼此相邻，$100$与$000$和$110$相邻，$101$与$001$和$111$相邻。在顶点$u$和$v$上的$100$与$101$的积分是
$$ k = \int W(u, x_1) W(u, x_3) W(u, v) W(v, x_2) W(v, x_4) \, du \, dv . $$
$010$和$011$的点给出相同的积分，且没有边连接这两个点对。因此共有$2 + 5 + 5 = 12$条边，公式成立。
2. 设$w = W(x_1, x_2) W(x_3, x_4)$。则$\int w = p^2$。积分$\int w k$对应这样的图：它有路径$x_1 u x_3$和$x_2 v x_4$，以及边$x_1 x_2$、$uv$和$x_3 x_4$。这个图就是$R$，其中$a, b, c = x_1, u, x_3$和$a', b', c' = x_2, v, x_4$。对$\sqrt{w}$和$\sqrt{w} \, k$应用柯西-施瓦茨不等式，得$t(R, W)^2 = \left( \int w k \right)^2 \le \int w \cdot \int w k^2 = p^2 \, t(Q_3, W)$。
3. 将$a$与$c$互换、$a'$与$c'$互换的映射是$R$的对称，它固定$b$和$b'$。设$y$和$y'$分别是$b$和$b'$的点，并设$l(y, y') = \int W(y, u) W(u, v) W(v, y') \, du \, dv$。则$t(R, W) = \int W(y, y') \, l(y, y')^2 \, dy \, dy'$且$t(C_4, W) = \int W(y, y') \, l(y, y') \, dy \, dy'$。由柯西-施瓦茨不等式得$t(C_4, W)^2 \le p \, t(R, W)$。利用@eq:glim-four-cycle，
$$ t(Q_3, W) \ge \frac{t(R, W)^2}{p^2} \ge \frac{t(C_4, W)^4}{p^4} \ge \frac{p^{16}}{p^4} = p^{12} . $$
当$p = 0$时，不等式显然成立。因此$Q_3$具有Sidorenko性质。
4. $Q_3$的每条边有4个顶点，每个顶点的度为3。因此没有一个顶点与整条边都相邻。
:::

::: solution exr:glim-ten-graphs
种子为1的生成器，其第一个样本给出第二行。

| 图 | $K_2$ | $P_2$ | $P_3$ | $K_{1,3}$ | $K_3$ |
| --- | --- | --- | --- | --- | --- |
| 样本 | 0.2812 | 0.1047 | 0.0388 | 0.0429 | 0.0489 |
| 极限 | 0.2500 | 0.0833 | 0.0278 | 0.0313 | 0.0370 |

| 图 | $C_4$ | $C_5$ | $C_6$ | $K_4$ | $K_{2,3}$ |
| --- | --- | --- | --- | --- | --- |
| 样本 | 0.0194 | 0.0070 | 0.0026 | 0.0057 | 0.0044 |
| 极限 | 0.0123 | 0.0041 | 0.0014 | 0.0039 | 0.0023 |

这里$P_e$是有$e$条边的路径。在这个样本中，各点比通常大，十种密度也都一起偏大：这是因为同样这100个点出现在每一种密度里。

多次抽样的平均值并非极限，因为非单射的映射有另一个平均值。对于$K_2$，这类映射给出0，因此平均值为$0.99 \cdot \frac{1}{4} = 0.2475$。对于$C_4$，四个顶点各不相同的映射给出$0.99 \cdot 0.98 \cdot 0.97 \cdot \frac{1}{81} \approx 0.01162$。将一对相对顶点合并的映射给出$2 \cdot \frac{0.99 \cdot 0.98}{100} \cdot \frac{1}{12} \approx 0.00162$，将两对相对顶点都合并的映射给出$\frac{0.99}{100^2} \cdot \frac{1}{4} \approx 0.00002$。平均值约为$0.0133$，大于$\frac{1}{81} \approx 0.0123$。差值趋于0，速度为$\frac{1}{n}$。
:::

::: solution exr:glim-lean-walks
一条边的走法数量等于所有度数之和，两条边的走法数量等于所有度数的平方和。因此该结论是度数的柯西-施瓦茨不等式。它也是$r = 2$中的@exr:glim-stars对于$W_G$的情况：$t(K_{1,2}, G) \ge t(K_2, G)^2$表示$\frac{w_2}{n^3} \ge \frac{w_1^2}{n^4}$，对应于走法数量$w_1$和$w_2$。

```lean
import Mathlib.Algebra.Order.Chebyshev
import Mathlib.Combinatorics.SimpleGraph.Finite
import Mathlib.Tactic

open Finset

variable {V : Type*} [Fintype V] (G : SimpleGraph V) [DecidableRel G.Adj]

def walks1 : Finset (V × V) := univ.filter fun e => G.Adj e.1 e.2

def walks2 : Finset (V × V × V) :=
  univ.filter fun t => G.Adj t.2.1 t.1 ∧ G.Adj t.2.1 t.2.2

theorem degree_sum (v : V) : G.degree v = ∑ w, if G.Adj v w then 1 else 0 := by
  rw [← G.card_neighborFinset_eq_degree, G.neighborFinset_eq_filter, card_filter]

theorem card_walks1 : (walks1 G).card = ∑ v, G.degree v := by
  simp only [walks1, card_filter, Fintype.sum_prod_type, degree_sum]

theorem card_walks2 : (walks2 G).card = ∑ v, G.degree v ^ 2 := by
  simp only [walks2, card_filter, Fintype.sum_prod_type, degree_sum]
  rw [sum_comm]
  refine sum_congr rfl fun v _ => ?_
  rw [sq, sum_mul_sum]
  refine sum_congr rfl fun u _ => sum_congr rfl fun w _ => ?_
  split_ifs <;> simp_all

theorem walks (G : SimpleGraph V) [DecidableRel G.Adj] :
    (walks1 G).card ^ 2 ≤ Fintype.card V * (walks2 G).card := by
  rw [card_walks1, card_walks2]
  exact sq_sum_le_card_mul_sum_sq
```

在`walks2`中，三元组的第一个元素是$u$，第二个是$v$，第三个是$w$，条件$uv$写作`G.Adj v u`。
:::
