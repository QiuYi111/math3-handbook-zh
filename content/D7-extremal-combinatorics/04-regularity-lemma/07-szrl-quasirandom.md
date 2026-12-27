---
title: 伪随机图
---

## 随机的五种观察方式

边概率为$p$的随机图具有许多典型性质：大规模集合之间的边数接近其期望值，两个顶点的共同邻居数量约为$p^2 n$，等等。令人惊讶的是，一个数值——四元环的数量——控制了所有这些性质。

这些是关于不断增长的图的陈述。在整个这一节中，设$0 \le p \le 1$固定，设$S$为正整数的无限集合，对每个$n \in S$，设$G_n$为一个有$n$个顶点和$e(G_n)$条边的图，其中$2 e(G_n) = p n^2 + o(n^2)$成立。因此密度$d(V, V)$的极限为$p$。符号$o(f(n))$表示一个误差：对每个固定的$\eta > 0$以及所有足够大的$n \in S$，该误差小于$\eta f(n)$。

::: definition def:szrl-quasirandom (拟随机图)
如果对所有集合$X, Y \subseteq V(G_n)$，$\big\lvert e(X, Y) - p \, \lvert X \rvert \, \lvert Y \rvert \big\rvert$的最大值为$o(n^2)$，那么图序列$G_n$在密度$p$下是*拟随机的*，每个$G_n$称为一个**拟随机图**。
:::

那么，只有一个部分的划分在@thm:szrl-weak的意义上描述了一个大图$G_n$。

设$v(H)$和$e(H)$分别为图$H$的顶点数和边数。设$\hom(H, G)$为从图$H$的顶点到图$G$的顶点、且把图$H$的每条边映到图$G$的一条边的映射个数。两个不相邻的顶点可以有相同的像。例如，$\hom(C_4, G)$计算长度为4的闭途径$u, x, v, y, u$的个数。对于固定的$u$和$v$，$x$和$y$各有$\lvert N(u) \cap N(v) \rvert$种选择。所以
$$ \hom(C_4, G) = \sum_{u, v \in V} \lvert N(u) \cap N(v) \rvert^2 = \lambda_1^4 + \dots + \lambda_n^4 , $$ {#eq:szrl-hom-c4}
其中$\lambda_1 \ge \dots \ge \lambda_n$是邻接矩阵的特征值。第二个等式成立，因为两边都是该矩阵四次方的迹（@thm:walks，@thm:trace-det-eigenvalues）。

至多有$\binom{v(H)}{2} n^{v(H) - 1} = o(n^{v(H)})$个映射不是单射。所以，下面我们数所有映射还是只数单射映射（即$H$的带标号副本），都没有区别。

::: theorem thm:szrl-quasirandom (Chung、Graham 和 Wilson)
对于如上所述的图$G_n$，其中$2e(G_n) = p n^2 + o(n^2)$成立，下列性质等价。

(a) 该序列在密度$p$下是拟随机的。

(b) 对每个固定的图 $H$，$\hom(H, G_n) = p^{e(H)} n^{v(H)} + o(n^{v(H)})$。

(c) $\hom(C_4, G_n) \le p^4 n^4 + o(n^4)$.

(d) $\displaystyle \sum_{u, v \in V(G_n)} \big\lvert \lvert N(u) \cap N(v) \rvert - p^2 n \big\rvert = o(n^3)$.

（e）$\lambda_1 = pn + o(n)$，并且满足$i \ge 2$的$\lvert \lambda_i \rvert$的最大值为$o(n)$。
:::

@fig:szrl-quasirandom给出了我们将要证明的蕴含关系。性质（c）看起来比（b）弱得多，但箭头绕了一圈。

::: figure fig:szrl-quasirandom {fig=d7-szrl-quasirandom width=0.8}
五个性质以及证明中的蕴含关系。从（a）到（b）的一步是逐个替换$H$的边。从（c）经过（d）回到（a）的几步使用柯西-施瓦茨不等式，在（c）与（e）之间的几步使用迹。
:::

::: proof
计划：从 (a) 出发，依次经过 (b)、(c)、(d)，回到 (a)，然后把 (e) 与 (c) 连起来。

*(a) 推出 (b)。* 设$\delta_n n^2$是@def:szrl-quasirandom中的最大值，所以$\delta_n \to 0$。设$e_1, \dots, e_r$是$H$的边，$h = v(H)$。对每个映射$\varphi \colon V(H) \to V(G_n)$，取$r$个因子的乘积，每条边$e_i = xy$对应一个因子。当$i \le j$时，因子为$p$。当$i > j$时，若$\varphi(x)\varphi(y)$是边，因子为 1，否则为 0。设$S_j$为这些乘积对所有$\varphi$的和，其中$0 \le j \le r$。那么$S_0 = \hom(H, G_n)$，且$S_r = p^r n^h$。我们比较$S_{j-1}$与$S_j$。设$e_j = xy$，并固定$H$中所有其他顶点的像。没有其他因子同时依赖$\varphi(x)$和$\varphi(y)$。所以，其他因子的乘积在$\varphi(x)$属于某个集合$X$且$\varphi(y)$属于某个集合$Y$时为$p^{j-1}$，否则为 0。对$\varphi(x)$和$\varphi(y)$求和，给$S_{j-1} - S_j$贡献$p^{j-1} \big( e(X, Y) - p \lvert X \rvert \lvert Y \rvert \big)$，其绝对值至多为$\delta_n n^2$，而其他像有$n^{h-2}$种选择。所以$\lvert S_{j-1} - S_j \rvert \le \delta_n n^h$，且$\big\lvert \hom(H, G_n) - p^r n^h \big\rvert \le r \, \delta_n n^h = o(n^h)$。

*(b) 推出 (c)。* 取$H = C_4$。

*(c) 推出 (d)。* 设$c(u, v) = \lvert N(u) \cap N(v) \rvert$。每个度为$d(w)$的顶点$w$，是$d(w)^2$组有序对的公共邻居。由柯西-施瓦茨不等式
$$ \sum_{u, v} c(u, v) = \sum_w d(w)^2 \ge \frac{1}{n} \Big( \sum_w d(w) \Big)^2 = p^2 n^3 + o(n^3) . $$ {#eq:szrl-codegree-sum}
由 (c) 和@eq:szrl-hom-c4，所有$c(u, v)^2$之和至多为$p^4 n^4 + o(n^4)$。所以
$$ \sum_{u, v} \big( c(u, v) - p^2 n \big)^2 = \sum_{u, v} c(u, v)^2 - 2 p^2 n \sum_{u, v} c(u, v) + p^4 n^4 \le o(n^4) . $$
共有$n^2$对。由柯西-施瓦茨不等式，(d) 中的和至多为$\big( n^2 \cdot o(n^4) \big)^{1/2} = o(n^3)$。

*(d) 推出 (a)。* 首先，我们证明几乎所有顶点的度都接近$pn$。由 (d) 和@eq:szrl-codegree-sum的第一个等式，$\sum_w d(w)^2 = p^2 n^3 + o(n^3)$，且$\sum_w d(w) = p n^2 + o(n^2)$。所以
$$ \sum_w \big( d(w) - pn \big)^2 = p^2 n^3 - 2pn \cdot p n^2 + p^2 n^3 + o(n^3) = o(n^3) , $$
并由柯西-施瓦茨不等式得$\sum_w \lvert d(w) - pn \rvert = o(n^2)$。现在设$X, Y \subseteq V(G_n)$，对每个顶点$y$，令$f(y) = \lvert N(y) \cap X \rvert - p \lvert X \rvert$。那么
$$ \sum_{y \in V} f(y)^2 = \sum_{u, v \in X} c(u, v) - 2p \lvert X \rvert \sum_{u \in X} d(u) + p^2 \lvert X \rvert^2 n . $$
由 (d)，第一个和是$p^2 n \lvert X \rvert^2 + o(n^3)$，第二个和是$pn \lvert X \rvert + o(n^2)$。所以右边是$o(n^3)$，其中误差与$X$无关。所以
$$ \big\lvert e(X, Y) - p \lvert X \rvert \lvert Y \rvert \big\rvert = \Big\lvert \sum_{y \in Y} f(y) \Big\rvert \le \Big( \lvert Y \rvert \sum_{y \in V} f(y)^2 \Big)^{1/2} = o(n^2) . $$

*(c) 推出 (e)。* 最大特征值至少等于平均度（@thm:gmx-degree-bounds），所以$\lambda_1 \ge pn + o(n)$。由 (c) 和@eq:szrl-hom-c4，$\lambda_1^4 \le p^4 n^4 + o(n^4)$，所以$\lambda_1 = pn + o(n)$。于是$\sum_{i \ge 2} \lambda_i^4 \le p^4 n^4 + o(n^4) - \lambda_1^4 = o(n^4)$，且每个满足$i \ge 2$的$\lvert \lambda_i \rvert$都是$o(n)$。

*(e) 推出 (c)。* 所有$\lambda_i^2$的和是邻接矩阵平方的迹，即$2e(G_n) \le n^2$。若对所有$i \ge 2$都有$\lvert \lambda_i \rvert \le \mu$，则$\hom(C_4, G_n) = \lambda_1^4 + \sum_{i \ge 2} \lambda_i^4 \le \lambda_1^4 + \mu^2 n^2$。结合$\lambda_1 = pn + o(n)$和$\mu = o(n)$，这等于$p^4 n^4 + o(n^4)$。
:::

若一个图满足$2e(G) = d n^2$，则总有$\hom(C_4, G) \ge \lambda_1^4 \ge d^4 n^4$。所以，在给定密度下，拟随机序列的4圈数是最少的，误差很小。

::: example ex:szrl-random-graph (随机图是拟随机的)
每一对$n$顶点以概率$p$为边，所有选择相互独立。对固定的$X$和$Y$，数$e(X, Y)$是对$\binom{n}{2}$对$\{u, v\}$求和。每条边计 0、1 或 2 次。由@thm:hoeffding，$e(X, Y)$与它的均值相差至少$\eta n^2$的概率至多为$2 \exp \Big( - \frac{2 \eta^2 n^4}{4 \binom{n}{2}} \Big) \le 2 e^{-\eta^2 n^2}$。均值为$p \, \lvert X \rvert \, \lvert Y \rvert - p \, \lvert X \cap Y \rvert$，因为顶点不与自身相邻。最后一项至多为$n$。共有$4^n$对$(X, Y)$，对每个固定的$\eta > 0$有$4^n \cdot 2 e^{-\eta^2 n^2} \to 0$。所以，所有误差至多为$(\eta + \frac{1}{n}) n^2$的概率趋于 1。
:::

## 帕莱图（Paley 图）

素数$n \equiv 1 \pmod 4$的 Paley 图$P(n)$以模$n$的剩余类为顶点；若$x - y$是非零平方数（@def:srg-paley-graph），则$x$与$y$相邻。

::: proposition prop:szrl-paley (Paley 图是拟随机的)
对素数$n \equiv 1 \pmod 4$，Paley 图$P(n)$在密度$\frac{1}{2}$下是拟随机的。
:::

::: proof
由@thm:srg-paley，每个顶点的度为$\frac{n-1}{2}$，两个相邻顶点有$\frac{n - 5}{4}$个公共邻居，两个不相同且不相邻的顶点有$\frac{n-1}{4}$个公共邻居。所以$2e = \frac{n(n-1)}{2} = \frac{1}{2} n^2 + o(n^2)$。在$p = \frac{1}{2}$时 (d) 的和中，$u \ne v$的项至多为$\frac{5}{4}$，其余$n$项至多为$\frac{n}{4}$。该和至多为$\frac{5}{4} n^2 + \frac{1}{4} n^2 = o(n^3)$。
:::

所以，五个性质对 Paley 图都成立。例如，(b) 对三角形成立，说明$P(n)$约有$\frac{1}{6} \cdot \frac{n^3}{8}$个三角形。(a) 是一个关于数的陈述：若$X$和$Y$是大的剩余类集合，则大约一半的差$x - y$是平方数。

::: example ex:szrl-paley-13 (有 13 个顶点的 Paley 图)
模 13 的非零平方数是$1, 3, 4, 9, 10, 12$。每个顶点有 6 个邻居；相邻顶点有 2 个公共邻居，其他顶点对有 3 个。对固定的$u$，有一个顶点$v = u$有 6 个公共邻居，六个有 2 个，六个有 3 个。所以由@eq:szrl-hom-c4
$$ \hom(C_4, P(13)) = 13 \cdot (6^2 + 6 \cdot 2^2 + 6 \cdot 3^2) = 13 \cdot 114 = 1482 . $$
特征值给出同样的数。它们是$6$，出现一次；$\frac{-1 + \sqrt{13}}{2} \approx 1.303$和$\frac{-1 - \sqrt{13}}{2} \approx -2.303$，各出现六次（@thm:srg-multiplicities）。后两个数的平方是$\frac{7 \mp \sqrt{13}}{2}$，它们的四次方之和为$\frac{2 (49 + 13)}{4} = 31$。所以所有四次方之和为$6^4 + 6 \cdot 31 = 1296 + 186 = 1482$。

该密度的下界$d^4 n^4$是$6^4 = 1296$。
:::

对一般的$n$，同样的计算给出特征值$\frac{n-1}{2}$和$\frac{-1 \pm \sqrt{n}}{2}$。第二种特征值的数量级为$\sqrt{n}$，远小于 (e) 中的界$o(n)$。

::: pitfall pit:szrl-edges-needed (边的个数是定理的一部分。)
假设$2 e(G_n) = p n^2 + o(n^2)$是定理的一部分。当图中没有边时，取$p = \frac{1}{2}$的性质 (c) 成立，但这些图在密度$\frac{1}{2}$下不是拟随机的。对于有$o(n^2)$条边的图，定理在$p = 0$时成立，但什么也没说：此时五个性质都因平凡的理由成立。
:::

设$\varepsilon > 0$固定。若$G_n$是拟随机的，则当$n$足够大时，对$(V, V)$是$\varepsilon$-正则的：对$\lvert X \rvert, \lvert Y \rvert \ge \varepsilon n$，$e(X, Y)$中的误差$o(n^2)$是密度上的误差$o(1)$。

::: check chk:szrl-quasirandom
1. 求一个有$m$条边和$t$个三角形的图的$\hom(K_2, G)$和$\hom(K_3, G)$。
2. 有$2n$个顶点的完全二部图$K_{n,n}$的密度为$d(V, V) = \frac{1}{2}$。性质 (a)、(c) 和 (e) 中哪些不成立？逐一直接验证。
3. 证明 (d) 推出 (a) 时，哪里用到了边的个数？
:::
