---
title: 平均值与平方
---

## 忘记根

在@sec:flga-opening中，我们对一个数$x_v$关于所有顶点$v$取平均。现在我们对所有$k$个根的选择取平均。忘记根之后的旗是一个图，但我们必须保留在正确位置找到根的可能性。

::: definition def:flga-average (旗帜的平均值)
设$\sigma$是大小为$k$的类型，$F = (M, \theta)$是一个$\sigma$-旗。设$q_\sigma(F)$是随机单射$\eta \colon [k] \to V(M)$给出一个与$F$同构的$\sigma$-旗$(M, \eta)$的概率。$F$的*平均*是$\mathcal{A}^\emptyset$中的元素$[\![ F ]\!]_\sigma = q_\sigma(F) \, M$。对于组合$f = \sum_F a_F F$，我们规定$[\![ f ]\!]_\sigma = \sum_F a_F [\![ F ]\!]_\sigma$。
:::

如果类型明确，我们写作$[\![ f ]\!]$。@fig:flga-averaging给出了一个例子。

::: figure fig:flga-averaging {fig=d7-flga-averaging width=0.95}
旗子$\alpha_4$的平均值。它的图是两条边的路径。随机根是它的三个顶点之一。三种选择中，选路径两端的两种，得到与$\alpha_4$同构的旗子。选中间顶点，得到$\alpha_3$。所以因子为$\frac23$，$[\![ \alpha_4 ]\!]$是$\frac23$倍的路径。
:::

::: example ex:flga-average-table (带一个根的六个旗子)
设$D_i$是三个顶点、有$i$条边的图。对@ex:flga-one-root的全部六个旗子做同样的计数，得到

| $F$ | $\alpha_0$ | $\alpha_1$ | $\alpha_2$ | $\alpha_3$ | $\alpha_4$ | $\alpha_5$ |
|---|---|---|---|---|---|---|
| $[\![ F ]\!]$ | $D_0$ | $\frac23 D_1$ | $\frac13 D_1$ | $\frac13 D_2$ | $\frac23 D_2$ | $D_3$ |

另外，$[\![ e ]\!]$就是图$K_2$，因子为1。作为$\mathcal{A}^\emptyset$中的元素，我们把$K_2$写作$\rho$，因为$\varphi(K_2)$是边密度。
:::

对于一个图$G$和一个随机的单射映射$\Theta \colon [k] \to V(G)$，所有映射出现的机会相同。设$X_F$是随机数
$$ X_F = p(F; (G, \Theta)) \text{ if } (G, \Theta) \text{ is a } \sigma\text{-flag, and } X_F = 0 \text{ if not} . $$ {#eq:flga-random-roots}

::: lemma lem:flga-average (平均值是一个平均数)
设$F = (M, \theta)$是一个$\sigma$-旗，大小为$\ell$，并设$G \in \mathcal{G}$有$n \ge \ell$个顶点。那么$\mathbb{E}\, X_F = q_\sigma(F)\, p(M; G)$。
:::

::: proof
在$\Theta$之后，随机选取一个由$\ell - k$个其他顶点组成的集合$S$，并令$U = S \cup \Theta([k])$。如果根没有张成$\sigma$，那么$(G[U], \Theta)$不是$\sigma$-旗。所以$\mathbb{E}\, X_F$就是$(G[U], \Theta)$与$F$同构的旗子的概率。现在按另一种顺序做同样的选取。由$\ell$个顶点组成的所有集合$U$出现的机会相同；给定$U$后，从$[k]$到$U$的所有单射映射出现的机会也相同。对于旗$F$，我们需要$G[U] \cong M$，其概率为$p(M; G)$。那么$\Theta$是好映射的概率为$q_\sigma(F)$。
:::

::: corollary cor:flga-average-defined (平均值保持这些关系)
映射$f \mapsto [\![ f ]\!]_\sigma$是从$\mathcal{A}^\sigma$到$\mathcal{A}^\emptyset$的、定义明确的线性映射。
:::

::: proof
我们必须证明元素@eq:flga-relations的平均值为0。设$F = (M_0, \theta_0)$，并设$G \in \mathcal{G}$有$m$个顶点。由@lem:flga-chain，对每一种根的选法都有$X_F = \sum_N p(F; N)\, X_N$，其中$N \in \mathcal{F}^\sigma_m$。（如果根没有张成$\sigma$，两边都是0。）我们取平均值，并用@lem:flga-average。对于大小为$m$的旗$N$，其图为$M_N$，密度$p(M_N; G)$在$G \cong M_N$时为1，否则为0。所以
$$ q_\sigma(F)\, p(M_0; G) = \sum_{N :\, M_N \cong G} p(F; N)\, q_\sigma(N) . $$
乘以$G$，并对所有$G \in \mathcal{F}^\emptyset_m$求和。左边变为$\mathcal{A}^\emptyset$中的$q_\sigma(F) M_0$，右边变为$\sum_N p(F; N) [\![ N ]\!]_\sigma$。
:::

::: pitfall pit:flga-average-product (平均值不满足乘法性)
一般地，$[\![ fg ]\!] \ne [\![ f ]\!] \cdot [\![ g ]\!]$：乘积的平均值不等于平均值之积。单位的平均值也不总是1。它等于随机根按正确顺序张成$\sigma$的概率。对于有一条边的类型，它是$\rho$。对于顶点为$1, 2, 3$、边为$12$的类型，它是$\frac13 D_1$，因为六个单射映射中有两个是好映射。
:::

## 平方的平均值

对于$\mathbb{R}\mathcal{F}^\emptyset$中的$h = \sum_M c_M M$和有足够多顶点的图$G$，我们写作$p(h; G) = \sum_M c_M\, p(M; G)$。

::: theorem thm:flga-cauchy-schwarz (平均值的柯西-施瓦茨不等式)
设$\sigma$是大小为$k$的类型。

1. 设$f = \sum_F a_F F$是$\sigma$-旗的组合，这些旗大小都是$\ell$。设$m \ge 2\ell - k$，并设$G \in \mathcal{G}$有$n \ge m$个顶点，且$n > k$。如果把$f^2$按@eq:flga-product那样用大小为$m$的旗表示，那么
$$ p([\![ f^2 ]\!]_\sigma; G) \ge - \frac{(\ell - k)^2}{n - k} \Bigl( \sum_F \lvert a_F \rvert \Bigr)^2 . $$ {#eq:flga-square-error}
2. 设$\varphi \colon \mathcal{A}^\emptyset \to \mathbb{R}$是$\mathcal{G}$中一串图的极限。那么对所有$f, g \in \mathcal{A}^\sigma$
$$ \varphi([\![ f^2 ]\!]_\sigma) \ge 0 \qquad \text{and} \qquad \varphi([\![ fg ]\!]_\sigma)^2 \le \varphi([\![ f^2 ]\!]_\sigma)\, \varphi([\![ g^2 ]\!]_\sigma) . $$ {#eq:flga-cauchy-schwarz}
:::

::: proof
思路：在$G$中，对每种根的选法，数$X = \sum_F a_F X_F$的平方都不小于0。我们用乘积引理比较$X^2$与$f^2$的密度，然后取平均值。

第一部分。设$\Theta$是从$[k]$到$V(G)$的随机单射映射。如果$(G, \Theta)$是$\sigma$-旗，就令
$$ X = \sum_F a_F\, p(F; (G, \Theta)) , \qquad Y = \sum_{F, F'} a_F a_{F'}\, p(F, F'; (G, \Theta)) . $$
如果不是，就令$X = Y = 0$。由@lem:flga-product，$X^2$的每一项与$Y$中对应项相差至多$\lvert a_F a_{F'} \rvert \frac{(\ell - k)^2}{n - k}$。所以
$$ Y \ge X^2 - \frac{(\ell - k)^2}{n - k} \sum_{F, F'} \lvert a_F a_{F'} \rvert \ge - \frac{(\ell - k)^2}{n - k} \Bigl( \sum_F \lvert a_F \rvert \Bigr)^2 . $$

还需证明$\mathbb{E}\, Y = p([\![ f^2 ]\!]; G)$。由@eq:flga-chain-pairs得$Y = \sum_{F, F'} a_F a_{F'} \sum_N p(F, F'; N) X_N$，其中$N$遍历$\mathcal{F}^\sigma_m$，$X_N$是@eq:flga-random-roots中的数。这些系数就是$f^2$在@eq:flga-product中的系数。由@lem:flga-average，$X_N$的平均值为$p([\![ N ]\!]; G)$，再由线性性可得结论。

*第二部分.* 由链式法则，我们可以将$f$和$g$写成具有相同规模标志$\ell$的形式。设$G_1, G_2, \dots$为一系列图，其极限为$\varphi$。由第一部分结合$G = G_i$和$i \to \infty$，可得第一个不等式成立，因为@eq:flga-square-error右边趋于0。

现在将它应用于$f + tg$，其中$t$为实数。乘积和平均值都是线性的，因此
$$ \varphi([\![ f^2 ]\!]) + 2t\, \varphi([\![ fg ]\!]) + t^2 \varphi([\![ g^2 ]\!]) \ge 0 \qquad \text{for all } t \in \mathbb{R} . $$
若$\varphi([\![ g^2 ]\!]) > 0$，代入$t = -\varphi([\![ fg ]\!]) / \varphi([\![ g^2 ]\!])$并乘以$\varphi([\![ g^2 ]\!])$。若$\varphi([\![ g^2 ]\!]) = 0$，左边是$t$的线性函数且永不为负，故$\varphi([\![ fg ]\!]) = 0$。
:::

由$g = 1_\sigma$和$\sigma = 1$得$[\![ 1_\sigma ]\!] = 1$。因此@eq:flga-cauchy-schwarz变为$\varphi([\![ f ]\!])^2 \le \varphi([\![ f^2 ]\!])$。平均数的平方不超过平方的平均值，如@sec:flga-opening所示。

## 兰兰和本各自说了一句话。

从现在起，如果对类内图的序列的每个极限$\varphi$，都有$\varphi(f) \ge 0$，我们就说$\mathcal{A}^\emptyset$中的元素之间成立不等式，例如$f \ge 0$。取$\sigma = 1$和$\bar e - e = 1_\sigma - 2e$的平方。由@eq:flga-edge-products和@ex:flga-average-table

$$ [\![ (1_\sigma - 2e)^2 ]\!] = [\![ \alpha_0 + \alpha_2 - \alpha_1 - \alpha_4 + \alpha_3 + \alpha_5 ]\!] = D_0 - \tfrac13 D_1 - \tfrac13 D_2 + D_3 . $$ {#eq:flga-one-square}

::: example ex:flga-mantel (曼特尔定理)
设$\mathcal{G}$为不含三角形的图类，因此$D_3$缺失。我们有$1 = D_0 + D_1 + D_2$和$\rho = \frac13 D_1 + \frac23 D_2$。比较等式两边中$D_0$、$D_1$和$D_2$的系数：
$$ \tfrac12 = \rho + \tfrac12 [\![ (1_\sigma - 2e)^2 ]\!] + \tfrac13 D_1 . $$ {#eq:flga-mantel}
右边是$\frac12$，然后是$\frac13 - \frac16 + \frac13 = \frac12$，接着是$\frac23 - \frac16 = \frac12$。因此这个恒等式成立。由@thm:flga-cauchy-schwarz和$D_1 \ge 0$可知，平方的平均值至少为 0。所以$\rho \le \frac12$。这说明，有$n$个顶点的不含三角形的图，最多有$(\frac12 + o(1)) \binom n2$条边。

这个恒等式说明得更多。如果一个极限有$\rho = \frac12$，那么$D_1$以及平方的平均值都是0。因此，几乎所有的次数都接近$\frac n2$，如$K_{n/2, n/2}$所示。
:::

::: theorem thm:flga-goodman (戈登)
1. 在所有图的类中 $D_0 + D_3 \ge \frac14$。
2. 设$K_n$、$n \ge 1$的边用两种颜色染色。则至少有$\frac{1}{24} n (n - 1)(n - 5)$个单色三角形。
:::

::: proof
第一部分使用@eq:flga-one-square和$1 = D_0 + D_1 + D_2 + D_3$。比较系数得
$$ D_0 + D_3 - \tfrac14 = \tfrac34 [\![ (1_\sigma - 2e)^2 ]\!] . $$ {#eq:flga-goodman}
对于$D_0$和$D_3$两边都有$\frac34$，对于$D_1$和$D_2$两边都有$-\frac14$。由@thm:flga-cauchy-schwarz可知右边至少为0。

第二部分中，设$G$为第一种颜色边所构成的图，设$d(v)$为其度数。一个两色三角形恰好有两个顶点，在这两个顶点处两种颜色相遇。在$v$处，颜色不同的边对的数量为$d(v)(n - 1 - d(v)) \le \frac14 (n - 1)^2$。因此，单色三角形的数量为
$$ \binom n3 - \frac12 \sum_v d(v) (n - 1 - d(v)) \ge \binom n3 - \frac{n (n-1)^2}{8} = \frac{n (n-1)(n-5)}{24} . $$ {#eq:flga-goodman-count}
:::

这是**Goodman定理**[@goodman1959]。两部分都说明，至少约有四分之一的三角形是单色的。这是最优结果：在$K_{t,t}$中，三个顶点必须属于同一部分，因此$D_0 + D_3$趋于$2 \cdot \frac18 = \frac14$。对于较小的$n$，第二部分的数值需要更仔细地处理：见@exr:flga-goodman-small。

::: check chk:flga-averaging
1. 求由两个相邻顶点的类型与第三个顶点仅与根顶点 1 相邻的旗标所确定的$q_\sigma(F)$。
2. 证明：$[\![ 1_\sigma - 2e ]\!] = 1 - 2\rho$对于$\sigma = 1$成立，并且$D_0 - \frac13 D_1 - \frac13 D_2 + D_3 \ge (1 - 2\rho)^2$。
3. 哪些图$G$以$\frac14$为$D_0 + D_3$的极限：圈图$C_n$、图$K_{t,2t}$，还是图$K_t \cup K_t$？
:::
