---
title: 代数及其极限
---

## 模链式法则的线性组合

如果标记$F$代表一个巨大图中的密度，那么链式法则说明$F$和$\sum_M p(F; M)\, M$代表同一个数。因此我们规定它们相等。

::: definition def:flga-algebra (旗代数)
设$\sigma$是一种大小为$k$的类型。设$\mathbb{R}\mathcal{F}^\sigma$是其基为所有$\sigma$-旗（不论尺寸）且在同构意义下的集合的实向量空间。其元素是旗的有限线性组合。设$\mathcal{K}^\sigma$是所有元素张成的子空间。
$$ F - \sum_{M \in \mathcal{F}^\sigma_m} p(F; M)\, M , \qquad F \in \mathcal{F}^\sigma_\ell , \quad k \le \ell \le m . $$ {#eq:flga-relations}
**旗代数**$\sigma$是商空间$\mathcal{A}^\sigma = \mathbb{R}\mathcal{F}^\sigma / \mathcal{K}^\sigma$，其双线性乘积对大小为$\ell_1, \ell_2$的旗$F_1, F_2$定义如下：
$$ F_1 \cdot F_2 = \sum_{M \in \mathcal{F}^\sigma_m} p(F_1, F_2; M)\, M , \qquad m \ge \ell_1 + \ell_2 - k . $$ {#eq:flga-product}
:::

我们用同一个字母表示一个旗及其在$\mathcal{A}^\sigma$中的类。乘积似乎依赖于$m$和代表元，因此需要证明某些内容。

::: proposition prop:flga-well-defined (乘积是良定义的)
@def:flga-algebra的乘积不依赖于$m$，也不依赖于代表元。由此可知，$\mathcal{A}^\sigma$是一个交换且结合的代数，旗标$1_\sigma$是它的单位。
:::

::: proof
*大小 $m$.* 设 $\ell_1 + \ell_2 - k \le m \le m'$。我们将 @eq:flga-product 中的每一个 $M \in \mathcal{F}^\sigma_m$ 用 $\sum_{M'} p(M; M')\, M'$ 替换，其中 $M' \in \mathcal{F}^\sigma_{m'}$。这会使和改变一个属于 $\mathcal{K}^\sigma$ 的元素。$M'$ 的系数变为 $\sum_M p(F_1, F_2; M)\, p(M; M')$，由 @eq:flga-chain-pairs 知，它等于 $p(F_1, F_2; M')$。因此，$m$ 和 $m'$ 的和在 $\mathcal{A}^\sigma$ 中相等。

*代表元。* 积在$\mathbb{R}\mathcal{F}^\sigma$上是双线性的且是对称的。因此，只需证明一个元素@eq:flga-relations，满足$F = F_1$和$m = m_1$，乘以一个旗子$F_2$后，在$\mathcal{A}^\sigma$中为0。取$m \ge m_1 + \ell_2 - k$。我们需要对每一个$M \in \mathcal{F}^\sigma_m$，
$$ p(F_1, F_2; M) = \sum_{N \in \mathcal{F}^\sigma_{m_1}} p(F_1; N)\, p(N, F_2; M) . $$
选取一个随机的不相交集合对$(T, S_2)$，它们分别有$m_1 - k$和$\ell_2 - k$个元素，都是$M$的非根元素，再选取一个含$\ell_1 - k$个元素的随机集合$S_1 \subseteq T$。集合对$(S_1, S_2)$是一个随机的不相交集合对。右边按$T$与根一起张成的旗$N$对选择进行分类，左边则没有。

*代数的法则。* 乘积是可交换的，因为$p(F_1, F_2; M) = p(F_2, F_1; M)$。对于结合律，设$p(F_1, F_2, F_3; M)$为三个随机的互不相交的非根集合生成三个旗的概率。设$M$的大小为$m \ge \ell_1 + \ell_2 + \ell_3 - 2k$。如上一步所示，$(F_1 \cdot F_2) \cdot F_3$的系数为
$$ \sum_{N} p(F_1, F_2; N)\, p(N, F_3; M) = p(F_1, F_2, F_3; M) $$
在$M$中，其中$N$遍历$\mathcal{F}^\sigma_{\ell_1 + \ell_2 - k}$。右边的表达式与三个旗帜的顺序无关。

*单位*。属于$1_\sigma$的集合是空集，所以$p(1_\sigma, F; M) = p(F; M)$。因此$1_\sigma \cdot F = \sum_M p(F; M)\, M = F$在$\mathcal{A}^\sigma$中。
:::

对于$F = 1_\sigma$，关系@eq:flga-relations说明了

$$ 1_\sigma = \sum_{M \in \mathcal{F}^\sigma_m} M \qquad \text{for each } m \ge k . $$ {#eq:flga-unit-sum}

所有相同尺寸的旗子的密度之和为1。在所有图的类中，对于$\sigma = 1$我们得到$e + \bar e = 1_\sigma$。@ex:flga-products给出了乘积。

$$ e^2 = \alpha_3 + \alpha_5 , \qquad e \bar e = \tfrac12 (\alpha_1 + \alpha_4) , \qquad \bar e^2 = \alpha_0 + \alpha_2 . $$ {#eq:flga-edge-products}

作为测试，$e^2 + 2 e \bar e + \bar e^2$是所有六个大小为3的旗帜的总和，且等于$1_\sigma = (e + \bar e)^2$。@fig:flga-product展示了一个更大的乘积。

::: figure fig:flga-product {fig=d7-flga-product width=1}
类三角图中的乘积$\alpha_1 \cdot \alpha_2$。两个旗共享仅根节点，即正方形。在$\alpha_1$中，根节点有一个邻点；在$\alpha_2$中，边避开根节点。该乘积是五个大小为5的旗的和。其中三个的系数为$\frac16$，两个的系数为$\frac13$。
:::

::: example ex:flga-five-terms (图中的五个项)
设$\alpha_2$的边为$xy$，且$z, w$为$\alpha_1$的其他顶点，其边为$rz$。在无三角形图中，$z$至多与$x$和$y$中的一个相邻，$w$也是如此。如果我们不命名$x$和$y$，则有五种情况：无新边；$zx$；$wx$；$zx$和$wx$；$zx$和$wy$。这些是大小为5的五种旗标$M$，具有$p(\alpha_1, \alpha_2; M) > 0$。

对于$\alpha_2$，集合$S_2$有$\binom42 = 6$种选择，$S_1$是剩下的部分。集合$S_2$必须是两个都不是$r$的邻点的顶点之间的一条边。在情形$wx$和$zx, wx$中，边$xy$和$xw$都可能，且每种情况下剩下的部分都是$\alpha_1$。所以系数是$\frac26$。在情形$zx, wy$中，对于$\alpha_2$，边$yw$是可能的，但剩下的部分是$\{z, x\}$，它张成$\alpha_4$。所以这个系数是$\frac16$，与前两种情形相同。
:::

## 图的极限

::: definition def:flga-homomorphism (正同态)
一个**正同态**是满足$\varphi \colon \mathcal{A}^\sigma \to \mathbb{R}$的线性映射，对所有$f, g$有$\varphi(fg) = \varphi(f)\varphi(g)$，满足$\varphi(1_\sigma) = 1$，且对每个$\sigma$-旗$F$有$\varphi(F) \ge 0$。
:::

由@eq:flga-unit-sum可知，所有$M \in \mathcal{F}^\sigma_m$的$\varphi(M)$之和为1。因此每个旗都有$0 \le \varphi(F) \le 1$。我们可以把$\varphi$看作一个理想的无限图，其中$F$的密度为$\varphi(F)$。

::: proposition prop:flga-limit-homomorphism (极限是正同态。)
设$G_1, G_2, \dots$为一组$\sigma$-旗，其规模趋于无穷大。

1. 存在一个子列，对于每一个$\sigma$-旗$F$，$p(F; G_i)$收敛。
2. 若$p(F; G_i)$对每一个$\sigma$-旗$F$收敛，则$\varphi(F) = \lim_{i \to \infty} p(F; G_i)$定义了一个正同态$\varphi \colon \mathcal{A}^\sigma \to \mathbb{R}$。
:::

::: proof
*第一部分。* 每个大小下只有有限多个$\sigma$-旗，因此所有旗构成一个可数序列$F_1, F_2, \dots$。所有密度都在$[0, 1]$中。所以$(G_i)$有一个子列，使$F_1$的密度收敛。它又有一个子列，使$F_2$的密度也收敛，我们如此继续下去。现在取第一个子列的第一项，再取第二个子列中较后的一项，再取第三个子列中更后的一项，依此类推。从第$j$项起，这个对角序列是第$j$个子列的子列。因此，沿它每个$F_j$的密度都收敛。

*第二部分.* 数字$\varphi(F)$可扩展为作用于$\mathbb{R}\mathcal{F}^\sigma$上的线性映射。取@eq:flga-relations中的一个元素。由@lem:flga-chain可知，只要$G_i$至少有$m$个顶点，则有$p(F; G_i) = \sum_M p(F; M)\, p(M; G_i)$。该和是有限的，因此可以取极限，于是$\varphi$在此元素上为0。所以$\varphi$在$\mathcal{K}^\sigma$上为0，并给出作用于$\mathcal{A}^\sigma$上的线性映射。

设$F_1, F_2$为大小为$\ell_1, \ell_2$的旗标，设$k$为$\sigma$的大小，且设$m = \ell_1 + \ell_2 - k$。由@lem:flga-product知，数$p(F_1; G_i)\, p(F_2; G_i)$与$p(F_1, F_2; G_i)$有相同的极限。第一个极限是$\varphi(F_1) \varphi(F_2)$。由@eq:flga-chain-pairs知，第二个极限是$\sum_M p(F_1, F_2; M)\, \varphi(M) = \varphi(F_1 \cdot F_2)$。由于两边均为双线性，$\varphi(fg) = \varphi(f)\varphi(g)$对所有$f, g$成立。最后$p(1_\sigma; G_i) = 1$对所有$i$成立，且所有密度至少为0。
:::

我们称$\varphi$为该序列的*极限*。反过来也成立：每个正同态$\mathcal{A}^\sigma \to \mathbb{R}$都是某个$\sigma$-旗序列的极限[@razborov2007]。我们不加证明地陈述这一点，也不使用它。

::: example ex:flga-blowup-limit (爆破的极限)
设$H$是一个顶点集为$[h]$的无三角形图，设$G_t = H(t)$是各部分大小为$t$（@def:esst-blowup）的吹胀。从$G_t$中随机选取$\ell$个顶点。当$t \to \infty$时，它们所属部分的联合分布趋于$[h]$中相互独立的均匀随机元素$x_1, \dots, x_\ell$的联合分布，因为$\ell$个相互独立的均匀随机顶点两两不同的概率趋于1。因此所有密度都收敛，$\varphi(F)$是当且仅当$i \sim j$时由$x_i x_j \in E(H)$构成的图与$F$同构的概率。

取$H$为五边形$C_5$，以及$F = C_5$。样本是五边形的条件是五个元素各不相同。（同一部分中的两个顶点具有相同的邻居，而在五边形中没有两个顶点具有相同的邻居。）所以
$$ \varphi(C_5) = \frac{5!}{5^5} = \frac{24}{625} = 0.0384 . $$ {#eq:flga-pentagon-density}
:::

对于有$k \ge 1$个顶点的类型，需要小心处理。图$G_i$可能不含$\sigma$的副本，这时就没有$\sigma$-旗包含图$G_i$。所以我们不从$\mathcal{A}^\sigma$上的极限出发。我们从$\mathcal{A}^\emptyset$上的极限$\varphi$出发，它对每个图序列的某个子列都存在。下一节把$\mathcal{A}^\sigma$中的元素降到$\mathcal{A}^\emptyset$中，张不成$\sigma$的随机根将计为0。

::: check chk:flga-algebra
1. 将$e$表示为图类中旗帜$\alpha_0, \dots, \alpha_5$的组合。
2. 设$\varphi$是定义在$\mathcal{A}^1$上的正同态，且满足$\varphi(e) = \frac13$。$\varphi(\bar e)$和$\varphi(\alpha_3 + \alpha_5)$是什么？
3. 在@ex:flga-blowup-limit中令$H = K_2$。求三个顶点的四个图的$\varphi(F)$。
:::
