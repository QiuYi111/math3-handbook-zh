---
title: 样本与收敛性
---

## 由图极限生成随机图

我们已经从图走到了图极限。回去的路是随机选择。

::: definition def:glim-random-graph (W-随机图)
设$W$是图极限。取独立点$x_1, x_2, \dots$，服从$[0, 1]$上的均匀分布。给定这些点后，以概率$W(x_i, x_j)$连接每一对$i < j$，所有选择相互独立。顶点为$1, \dots, n$的图称为**W-随机图**$\mathbb{G}(n, W)$。
:::

当$W = p$为常数时，这就是二项随机图$G(n, p)$。图$\mathbb{G}(1, W), \mathbb{G}(2, W), \dots$每步增加一个顶点，所以它们定义在同一个概率空间上，我们可以谈几乎必然收敛。我们可以取$[0, 1)$上的均匀变量$z_{ij}$，彼此独立，也与这些点独立，并在$z_{ij} < W(x_i, x_j)$时令$ij$成为边。由@prop:fub-independent-sequences，存在可数个独立的均匀变量。@fig:glim-samples给出了$W(x, y) = xy$的样本。

::: figure fig:glim-samples {fig=d7-glim-samples width=1}
图极限$W(x, y) = xy$在20、80和320个点时的样本，以及图极限$W$本身。每个样本中，顶点按对应点$x_i$的顺序排列。320个点的图用40行画出，单元格的灰度是矩阵中64个元素里边的占比。
:::

期望从一开始就是对的。设$F$是顶点为$1, \dots, n$的图。固定这些点，则$F$的所有边都出现的概率是$\prod_{ij \in E(F)} W(x_i, x_j)$。所以
$$ \mathbb{P}\big( F \subseteq \mathbb{G}(n, W) \big) = t(F, W) . $$ {#eq:glim-sample-density}

## 样本的收敛性

::: lemma lem:glim-pair-average (成对的平均值)
设$h \colon [0, 1]^2 \to [0, 1]$是Borel可测的对称函数，$x_1, x_2, \dots$是独立均匀点。则几乎必然有$\displaystyle A_n = \frac{1}{n^2} \sum_{1 \le i, j \le n, \, i \ne j} h(x_i, x_j) \to \int_{[0, 1]^2} h$。
:::

::: proof
设$I = \int h$。则$\mathbb{E}[A_n] = (1 - \frac{1}{n}) I$。如果两项$h(x_i, x_j)$和$h(x_k, x_l)$对应的下标对没有公共下标，它们就独立。至多有$4 n^3$对项有一个公共下标，且每个协方差至多为1。所以$\operatorname{Var}(A_n) \le \frac{4}{n}$。由切比雪夫不等式（@thm:chebyshev-inequality），$\mathbb{P}(\lvert A_{m^2} - \mathbb{E}[A_{m^2}] \rvert \ge \eta) \le \frac{4}{\eta^2 m^2}$。对$m$求和是有限的，所以由@thm:borel-cantelli-first，几乎必然有$A_{m^2} \to I$。和$n^2 A_n$随$n$增大而不减小。当$m^2 \le n \le (m+1)^2$时，这给出
$$ \frac{m^4}{(m+1)^4} A_{m^2} \le A_n \le \frac{(m+1)^4}{m^4} A_{(m+1)^2} , $$
两边都趋于$I$。
:::

::: theorem thm:glim-sampling (样本的收敛性)
设$W$是图极限。则几乎必然，当$n \to \infty$时，$\delta_\square(\mathbb{G}(n, W), W) \to 0$。
:::

::: proof
思路：先用数$W(x_i, x_j)$代替随机边，并对所有集合对给出尾部界。然后用阶梯函数代替$W$，两者用同样的点。对阶梯函数，取值矩阵是一个分块几乎相同的阶梯函数。

对图极限$V$，设$M_n^V$是在长为$\frac{1}{n}$的块$I_i \times I_j$上的阶梯函数，当$i \ne j$时取值为$V(x_i, x_j)$，当$i = j$时取0。设$G_n = \mathbb{G}(n, W)$。

*(a) 从边到值。* 我们证明几乎必然有$\lVert W_{G_n} - M_n^W \rVert_\square \to 0$。固定点$x_i$。对$X, Y \subseteq \{1, \dots, n\}$，令$Z_{X,Y}$为两个矩阵在$i \in X$和$j \in Y$上差值之和。每对$i < j$在这个和中出现0、1或2次。所以$Z_{X,Y}$是至多$\frac{n^2}{2}$个均值为0的独立项之和，且每一项都落在一个长度至多为2的区间内。由@thm:hoeffding，对$\eta > 0$，
$$ \mathbb{P}\big( \lvert Z_{X,Y} \rvert \ge \eta n^2 \big) \le 2 \exp \Big( - \frac{2 \eta^2 n^4}{4 \cdot n^2 / 2} \Big) = 2 e^{-\eta^2 n^2} . $$ {#eq:glim-sample-tail}
共有$4^n$对$(X, Y)$。由@eq:glim-cut-steps，$\lVert W_{G_n} - M_n^W \rVert_\square \ge \eta$的概率至多为$2 \cdot 4^n e^{-\eta^2 n^2}$。这对点的所有取法都成立，所以去掉条件后也成立。对$n$求和是有限的，由@thm:borel-cantelli-first可得结论，其中$\eta = 1, \frac{1}{2}, \frac{1}{3}, \dots$。

*(b) 阶梯函数。* 设$V$是对区间$J_1, \dots, J_k$的阶梯函数。我们证明几乎必然有$\delta_\square(M_n^V, V) \to 0$。如果把顶点按包含其点的区间排序，$M_n^V$的类不变。排序后，$M_n^V$在块$J_i' \times J_j'$上取$V$的值，只有对角线单元例外，这些单元的总面积为$\frac{1}{n}$。这里$J_1', \dots, J_k'$是连续区间，$J_i'$的长度是$x_1, \dots, x_n$中的点落在$J_i$中的比例。设$b_i$和$b_i'$分别是$J_i$和$J_i'$的右端点。若点$x$在$J_i$中，且当$i \ne i'$时它在$J_{i'}'$中，则对某个$l < k$，它位于$b_l$和$b_l'$之间。所以
$$ \delta_\square(M_n^V, V) \le \frac{1}{n} + 2 \sum_{l=1}^{k-1} \lvert b_l - b_l' \rvert . $$
由@thm:strong-law，位于$b_l$左侧的点的占比$b_l'$几乎必然趋于$b_l$。

*(c) 所有图极限。* 设$\varepsilon > 0$。存在图极限$V$，它是阶梯函数且$\lVert W - V \rVert_1 \le \varepsilon$。为此，取有限个函数$c_i \mathbf{1}_{B_i}$之和$s$，这些函数对应矩形$B_i$且$\lVert W - s \rVert_1 \le \varepsilon$（@thm:lsp-dense）。把$s(x, y)$换成$\frac{1}{2} (s(x, y) + s(y, x))$，再把小于0的值改为0，大于1的值改为1。这些都不增加与$W$的距离。这些矩形的边把$[0, 1]$分成有限个区间。

对$W$和$V$取同样的点，有
$$ \lVert M_n^W - M_n^V \rVert_1 = \frac{1}{n^2} \sum_{i \ne j} \lvert W(x_i, x_j) - V(x_i, x_j) \rvert . $$
由@lem:glim-pair-average，这几乎必然趋于$\lVert W - V \rVert_1 \le \varepsilon$。三角不等式给出
$$ \delta_\square(G_n, W) \le \lVert W_{G_n} - M_n^W \rVert_\square + \lVert M_n^W - M_n^V \rVert_1 + \delta_\square(M_n^V, V) + \lVert V - W \rVert_1 , $$
因此几乎必然有 $\limsup_n \delta_\square(G_n, W) \le 2 \varepsilon$。我们对 $\varepsilon = 1, \frac{1}{2}, \frac{1}{3}, \dots$ 使用这一结论，就得到定理。
:::

所以每个图元都是某个图序列的极限。几乎必然收敛意味着对每个$\varepsilon > 0$都有$\mathbb{P}(\delta_\square(\mathbb{G}(n, W), W) > \varepsilon) \to 0$成立，而这种较弱的形式通常已经足够。下一个证明只需要这一点。

## 两种收敛是同一回事

::: theorem thm:glim-equivalence (密度与切割距离)
1. 设$U$和$W$是图元，且对每个图$H$都有$t(H, U) = t(H, W)$。则$\delta_\square(U, W) = 0$。
2. 对于图元$W_1, W_2, \dots$，下列陈述等价：

（a）对每一张图 $H$，数值 $t(H, W_n)$收敛；

(b) 存在一个图元$W$，满足$\delta_\square(W_n, W) \to 0$。

如果它们成立，那么对每个图$H$都有$t(H, W_n) \to t(H, W)$，并且$W$在等价意义下唯一。
:::

::: proof
*第一部分。* 设$F$是顶点集$1, \dots, n$上的图。$\mathbb{G}(n, W) = F$的概率等于如下乘积的积分：在每条边上取$W(x_i, x_j)$，在其它的顶点对上取$1 - W(x_i, x_j)$。展开后得到一些项$\pm t(F', W)$之和，每项对应同一个顶点集上的一个图$F' \supseteq F$。因此$\mathbb{G}(n, U)$和$\mathbb{G}(n, W)$具有相同的分布。设$\varepsilon > 0$。由@thm:glim-sampling可知，存在一个$n$，满足
$$ \mathbb{P}\big( \delta_\square(\mathbb{G}(n, U), U) > \varepsilon \big) < \frac{1}{2} \quad \text{and} \quad \mathbb{P}\big( \delta_\square(\mathbb{G}(n, W), W) > \varepsilon \big) < \frac{1}{2} . $$
在第一个界中，我们可以把$\mathbb{G}(n, U)$换成$\mathbb{G}(n, W)$。因此存在一个图$F$，使得$\delta_\square(F, U) \le \varepsilon$和$\delta_\square(F, W) \le \varepsilon$都成立。于是对每个$\varepsilon > 0$都有$\delta_\square(U, W) \le 2 \varepsilon$。

*第二部分。* (b) 推出 (a)，并且由@thm:glim-counting可得$t(H, W_n) \to t(H, W)$。如果 (b) 对$W$和对$W'$都成立，那么由三角不等式可得$\delta_\square(W, W') = 0$。

现在设（a）成立。由@thm:glim-compactness，有一个子列收敛到一个图元$W$。由@thm:glim-counting，密度$t(H, W)$是数列$t(H, W_n)$的极限。假设$\delta_\square(W_n, W)$不趋于 0，则存在一个$\varepsilon > 0$和一个子列，该子列的每一项都满足$\delta_\square(W_n, W) \ge \varepsilon$。由紧性，这个子列中有一部分收敛到一个图元$W'$，且满足$\delta_\square(W', W) \ge \varepsilon$。但$W'$与$W$具有相同的密度，这与第一部分矛盾。
:::

图序列$G_n$称为*收敛的*，如果对每个图$H$，数列$t(H, G_n)$都收敛。由该定理，取$W_n = W_{G_n}$时，它就有极限图元；再由紧性，每个图序列都有收敛的子序列。这两方面我们可以自由选用。密度容易计算，而割距离适合用集合来估计。

@fig:glim-triangle用两个数说明了这一点。映射$W \mapsto (t(K_2, W), t(K_3, W))$在紧空间上连续，所以它的像是平面上的闭集。这些图的点趋近于它们极限的点。

::: figure fig:glim-triangle {fig=d7-glim-triangle width=1}
边密度和三角形密度。(a) 小灰点是所有 2 到 6 个顶点的图的点$(t(K_2, G), t(K_3, G))$。上面的曲线是$t^{3/2}$，它用两次柯西-施瓦茨不等式给出了对所有图元的一个界。(b) 是 (a) 中框内、边密度$\frac{1}{2}$附近的部分，去掉了灰点和曲线。黑点属于@fig:glim-opening中的三个序列，顶点数分别为 10、20、40、80 和 160。红圈是极限点$(\frac{1}{2}, \frac{1}{4})$、$(\frac{1}{2}, \frac{1}{6})$和$(\frac{1}{2}, \frac{1}{8})$，从上到下排列。
:::

::: check chk:glim-sampling
1. 当$W(x, y) = xy$时，$\mathbb{G}(3, W)$是三角形的概率是多少？$\mathbb{G}(n, W)$的期望边数是多少？
2. 设$W$为图核$W_{K_2}$。描述图$\mathbb{G}(n, W)$。
3. 设$G_n$在$n$为偶数时是两个各有$n$个顶点的完全图的不相交并，在$n$为奇数时是完全二部图$K_{n,n}$。这个序列收敛吗？
:::
