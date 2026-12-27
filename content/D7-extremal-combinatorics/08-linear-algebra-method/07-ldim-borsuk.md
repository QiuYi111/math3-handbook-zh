---
title: 空间中的两个定理
---

## 直径更小的部分

集合在$\mathbb{R}^d$中的直径是其两点间距离的上确界。对有限集合，它就是最大距离。现在设$X$是$\mathbb{R}^d$中的有界集合，直径为$D > 0$。**Borsuk问题**问：$X$是否总能分成$d + 1$个直径都小于$D$的集合？Borsuk在1933年提出了这个问题[@borsuk1933]。一般说来，更少的部分不够。$d + 1$个顶点的正单纯形各顶点两两距离相等，所以每一部分至多含一个顶点。

当$d = 2$时，答案是肯定的。每个直径为1的平面集合都包含在一个正六边形内，它的对边距离为1。@fig:ldim-borsuk的左边部分把这个六边形分成三个直径为$\frac12 \sqrt 3$的部分。当$d = 3$时，答案也是肯定的。这两个事实我们不加证明地陈述[@aigner2018]。当$d \ge 4$时，这个问题悬而未决了六十年。后来Kahn和Kalai用Frankl和Wilson的定理证明了，在高维空间中答案是否定的[@kahnkalai1993]。

::: figure fig:ldim-borsuk {fig=d7-ldim-borsuk width=1}
左图：一个对边距离为1的正六边形。从中心到三条边中点的三条线段把它分成三个全等的部分。虚线表示其中一个部分的直径$\frac12 \sqrt 3 \approx 0.866$。中图和右图：平面中从$x$到$x \otimes x$的映射，只画出单位向量，并允许相差一个缩放。向量的角度加倍，所以$x$和$-x$映到同一个点。互相垂直的向量$x$和$y$映到相对的两个点，这是最大的距离。
:::

我们需要一个有限集，使得其中每个较大的部分都含有两个距离达到最大值的点。@thm:ldim-frankl-wilson说的是，一个很大的集合族中含有两个交集为给定值的集合。所以我们寻找一个从集合到点的映射，使这个交集变成最大距离。

设$p$为素数且$n = 4p$。一个*半集*是集合$[4p]$的子集$A$，包含$2p$个元素且满足$1 \in A$。其*符号向量*$x = x_A \in \mathbb{R}^{4p}$在$A$处取值为$1$，其余位置取值为$-1$。因此$x_1 = 1$且$\sum_i x_i = 0$。对于两个半集$A$和$B$，定义$c = \lvert A \cap B \rvert$。则有$2p - c$个元素仅属于$A$，而$2p - c$个元素仅属于$B$。这两个向量在这些$4p - 2c$个位置上不同，所以

$$ x_A \cdot x_B = 4p - 2(4p - 2c) = 4 \lvert A \cap B \rvert - 4p . $$ {#eq:ldim-half-product}

所以两个向量垂直当且仅当 $\lvert A \cap B \rvert = p$。

::: lemma lem:ldim-half-sets (没有垂直对的半集)
设$p$为素数，设$\mathcal{F}$为$[4p]$的半集族，且对所有$A, B \in \mathcal{F}$有$\lvert A \cap B \rvert \ne p$。则$\lvert \mathcal{F} \rvert \le \binom{4p-1}{p-1}$。
:::

::: proof
移除每个成员中的元素 1。我们得到一些在基数为 $4p - 1$ 的基础集合上的、含有 $k = 2p - 1$ 个元素的集合。对于 $A \ne B$，新交集有 $\lvert A \cap B \rvert - 1$ 个元素。这个数值介于 $0$ 和 $2p - 2$ 之间，且不等于 $p - 1$。在这个范围内，只有 $p - 1$ 这个数模 $p$ 同余于 $-1$。因此，新交集的类属于 $L = \{0, 1, \dots, p - 2\}$。$k = 2p - 1$ 的类等同于 $-1$ 的类，所以它不属于 $L$。也满足 $s = p - 1 \le k$。根据 @thm:ldim-frankl-wilson，至多有 $\binom{4p-1}{p-1}$ 个集合。
:::

对于$x \in \mathbb{R}^n$，设$x \otimes x \in \mathbb{R}^{n^2}$是具有$n^2$个分量$x_i x_j$的向量。则

$$ (x \otimes x) \cdot (y \otimes y) = \sum_{i,j} x_i x_j y_i y_j = (x \cdot y)^2 . $$ {#eq:ldim-square}

这是主要思想。一个乘积$x \cdot y$可以为负数，但当$x \cdot y = 0$时，其平方最小。如果所有向量长度相同，则乘积越小，距离越大。因此，垂直的向量对应最大的距离。

下一个引理把一个例子从一维推广到下一维。

::: lemma lem:ldim-apex (再多一个维度)
设$X \subset \mathbb{R}^d$为一个直径为$D > 0$的有限集，且位于半径为$\rho \le D / \sqrt 2$的球面上。假设$X$不是$m$个直径小于$D$的集合的并集。则存在一个位于$\mathbb{R}^{d+1}$中的有限集$X'$，其直径为$D$，且位于半径不超过$D / \sqrt 2$的球面上，它也不是$m + 1$个直径小于$D$的集合的并集。
:::

::: proof
设 0 为球心。令$h = \sqrt{D^2 - \rho^2}$，则$h \ge D / \sqrt 2 > 0$。令$X'$由满足$x \in X$的$(x, 0)$以及点$z = (0, h)$组成。每个$(x, 0)$到$z$的距离为$\sqrt{\rho^2 + h^2} = D$。所以$X'$的直径为$D$。

假设$X'$是$m + 1$个较小直径集合的并集。一个包含$z$的集合不包含$X'$中的其他点。因此，其余$m$个集合覆盖了$X$，产生矛盾。

点$(0, t)$到$z$的距离为$h - t = (h^2 + \rho^2)/(2h) = D^2/(2h)$，其中$t = (h^2 - \rho^2)/(2h)$。它到$(x, 0)$的距离为$\sqrt{\rho^2 + t^2}$，且由$t$的选取可知$\rho^2 + t^2 = (h - t)^2$。所以$X'$位于半径为$D^2/(2h) \le D / \sqrt 2$的球面上。
:::

::: theorem thm:ldim-borsuk (卡恩–卡拉伊)
对于每个整数$d \ge 1325$，在$\mathbb{R}^d$中存在一个直径为$D > 0$的有限集合，它不能表示为$d + 1$个直径小于$D$的集合的并集。
:::

::: proof
先设$p$为任意素数，且$n = 4p$。设$X$为$[4p]$的所有半集$A$所对应的点$x_A \otimes x_A$组成的集合。

*点数* 若$x \otimes x = y \otimes y$，则$i = 1$处的分量给出$x_1 x_j = y_1 y_j$。由于$x_1 = y_1 = 1$，得$x = y$。所以$X$有$\binom{4p-1}{2p-1}$个点。

*直径* 每个符号向量满足$x \cdot x = 4p$。由@eq:ldim-square，

$$ \lvert x \otimes x - y \otimes y \rvert^2 = 2 (4p)^2 - 2 (x \cdot y)^2 \le 2 (4p)^2 , $$

当且仅当$x \cdot y = 0$时取等号。这发生在半集$\{1, \dots, 2p\}$和$\{1, \dots, p\} \cup \{2p + 1, \dots, 3p\}$的情况下。因此直径为$D = 4p \sqrt 2$。

*各个部分。* 一个直径更小的$X$的子集，其中不存在来自垂直向量的两点。由@eq:ldim-half-product和@lem:ldim-half-sets可知，这样的子集最多有$\binom{4p-1}{p-1}$个点。因此，如果$X$是$m$个这样的子集的并集，那么

$$ m \ge \binom{4p-1}{2p-1} \Big/ \binom{4p-1}{p-1} . $$ {#eq:ldim-parts}

*维数* $x \otimes x$在$(i, j)$和$(j, i)$处的分量相等，而在$(i, i)$处的分量为1。所以$\binom{4p}{2}$个满足$i < j$的分量以线性方式确定该点。它们还满足一个额外的线性方程：由$\sum_i x_i = 0$得$\sum_{i < j} x_i x_j = \frac12 (0 - 4p) = -2p$。所以$X$位于维数为$\binom{4p}{2} - 1$的仿射子空间内。

*$p = 13$的情形* 此时$\binom{52}{2} - 1 = 1325$，而@eq:ldim-parts中的商为

$$ \binom{51}{25} \Big/ \binom{51}{12} = \frac{247\,959\,266\,474\,052}{158\,753\,389\,900} = 1561.9\dots $$

所以$X$是 1325 维空间中的一个集合，它不是 1561 个直径更小的集合的并集。$X$的所有点到$\mathbb{R}^{n^2}$的原点距离均为$4p = D / \sqrt 2$。所以它们位于该仿射子空间内的一个球面上，球心为原点向该仿射子空间所作的垂足，半径至多为$D / \sqrt 2$。我们可以应用@lem:ldim-apex，并对所得结果再次应用。对每个$j \ge 0$，都得到一个位于维数$1325 + j$空间中的集合，它不是$1561 + j$个直径更小的集合的并集。由于$1561 + j \ge 1326 + j$，取$d = 1325 + j$即得定理。
:::

::: example ex:ldim-borsuk-numbers (为何 $p = 13$)
对素数$p$，令$m(p)$为@eq:ldim-parts中的商向上取整。对$d = \binom{4p}{2} - 1$，需要$m(p) > d + 1$。

| $p$ | 维度 $d$ | $d + 1$ | $m(p)$ |
|---|---|---|---|
| 7 | 377 | 378 | 68 |
| 11 | 945 | 946 | 549 |
| 13 | 1325 | 1326 | 1562 |
| 17 | 2277 | 2278 | 12660 |

对$p = 11$，界值 549 小于 946，所以这种情况不能证明什么。对$p = 13$，有$1562 > 1326$。此后，部分个数关于$p$指数增长，而维数仅按$8 p^2$增长。@fig:ldim-borsuk-count展示了这两个数。
:::

::: figure fig:ldim-borsuk-count {fig=d7-ldim-borsuk-count width=1}
证明所强制的部分个数$m(p)$（实线）与博苏克问题所允许的部分个数$d + 1 = \binom{4p}{2}$（虚线），对应素数$p = 7, 11, 13, 17$。纵轴为对数刻度。强制的个数在$p = 11$与$p = 13$之间超过允许的个数。
:::

集合$X$甚至位于更小的空间中。对每个$i$，方程$\sum_{j \ne i} x_i x_j = x_i (0 - x_i) = -1$成立。当$p = 13$时，这是 1326 个分量上的 52 个独立方程，所以仿射维数至多为 1274，从而该定理对所有$d \ge 1274$成立。更好的向量可给出小得多的维数。已发表的结果达到 64 维@jenrich2014。注释中对此有更多说明。

对于大的$d$，部分的数量远大于$d + 1$。在@eq:ldim-parts中，$\binom{4p-1}{2p-1}$是$16^p$，$\binom{4p-1}{p-1}$是$(256/27)^p$，两者最多相差一个至多为$p$次方的因子。因此商是$(27/16)^{(1 + o(1)) p}$，带有$p \approx \sqrt{d/8}$。这大约是$1.203^{\sqrt d}$，并且在每个大数附近存在一个素数$p$，如下所述。我们所知的上界是关于$d$的指数型，而非关于$\sqrt d$的，因此真正的增长情况尚不明确。

## 空间的色数

将$\mathbb{R}^n$中的所有点染色，使得距离为1的两个点颜色不同。所需的最少颜色数记为$\chi(\mathbb{R}^n)$。这个数是有限的：将空间分割成小立方体，并重复一个有限的颜色模式。在平面上至少需要4种颜色（@exr:ldim-plane），事实上至少需要5种颜色@degrey2018。当$n$增大时，这个数值如何增长？

在本卷第 3 章中我们见过有限点集的单位距离图。若$\mathbb{R}^n$中的一个有限点集的单位距离图没有大的独立集，它就需要很多种颜色。@thm:ldim-frankl-wilson中的集合就给出这样的点。

::: theorem thm:ldim-chromatic-space (空间的色数)
对每个满足$0 < c < \frac12 (1 + \sqrt 2) = 1.2071\dots$的实数$c$，存在一个只依赖于$c$的数$n_0$，使得对所有$n \ge n_0$都有$\chi(\mathbb{R}^n) \ge c^n$。
:::

::: proof
*一个素数的界* 设$p$为满足$2p - 1 \le n$的素数。取$[n]$的所有$(2p-1)$元子集$A$的关联向量$v_A \in \mathbb{R}^n$。对其中两个向量，

$$ \lvert v_A - v_B \rvert^2 = 2 (2p - 1 - \lvert A \cap B \rvert) . $$

所以距离是$\sqrt{2p}$当且仅当$\lvert A \cap B \rvert = p - 1$。将所有向量除以$\sqrt{2p}$，并如上用$\chi(\mathbb{R}^n)$种颜色对色空间进行着色。则同一颜色的两个集合$A \ne B$有$\lvert A \cap B \rvert \ne p - 1$。交集的大小至多为$2p - 2$，因此它不恒等于$-1$模$p$。大小$2p - 1$恒等于$-1$。如同@lem:ldim-half-sets，@thm:ldim-frankl-wilson与$s = p - 1$表明，每种颜色至多出现$\binom{n}{p-1}$次。

$$ \chi(\mathbb{R}^n) \ge \binom{n}{2p-1} \Big/ \binom{n}{p-1} . $$ {#eq:ldim-chi-prime}

*商的大小* 对$0 < x < 1$，设$h(x) = -x \log x - (1 - x) \log (1 - x)$，取自然对数。（第 7 章中函数$h$用的是以 2 为底的对数。）对$0 < k < n$，$\bigl( \frac kn + \frac{n-k}{n} \bigr)^n = 1$的二项式展开有$n + 1$项，其中最大的一项为$\binom{n}{k} (\frac kn)^k (\frac{n-k}{n})^{n-k} = \binom nk e^{-n h(k/n)}$。所以$\frac{1}{n+1} e^{n h(k/n)} \le \binom{n}{k} \le e^{n h(k/n)}$，且当$n \to \infty$时$\frac1n \log \binom nk = h(k/n) + o(1)$。

*$p$的选取* 令$\alpha = \frac14 (2 - \sqrt 2) = 0.1464\dots$，并令$p$为满足$p \le \alpha n$的最大素数。如@thm:tur-c4的证明中一样，我们用到：对每个$\varepsilon > 0$和所有足够大的$x$，在$(1 - \varepsilon) x$与$x$之间都有一个素数。这可由素数定理推出，此处不证明。所以当$n \to \infty$时$p / n \to \alpha$，且对大的$n$有$2p - 1 \le n$。函数$h$连续，所以由@eq:ldim-chi-prime得

$$ \tfrac1n \log \chi(\mathbb{R}^n) \ge h(2 \alpha) - h(\alpha) + o(1) . $$

*值。* 写出 $h(x) = -\log(1 - x) + x \log \frac{1-x}{x}$。数 $\alpha$ 是 $8 \alpha^2 - 8 \alpha + 1 = 0$ 的根，这说明 $(1 - 2 \alpha)^2 = 4 \alpha (1 - \alpha)$。两边除以 $4 \alpha^2$ 并取对数，得 $2 \log \frac{1 - 2\alpha}{2 \alpha} = \log \frac{1 - \alpha}{\alpha}$。所以 $2 \alpha \log \frac{1 - 2\alpha}{2\alpha} = \alpha \log \frac{1-\alpha}{\alpha}$，而这两项在差中相互抵消：

$$ h(2 \alpha) - h(\alpha) = \log \frac{1 - \alpha}{1 - 2 \alpha} = \log \frac{(2 + \sqrt 2)/4}{\sqrt 2 / 2} = \log \frac{1 + \sqrt 2}{2} . $$

所以 $\frac1n \log \chi(\mathbb{R}^n) \ge \log \frac{1 + \sqrt 2}{2} + o(1)$。对 $0 < c < \frac12 (1 + \sqrt 2)$，当 $n$ 很大时，这个量至少为 $\log c$。
:::

关于 $\alpha$ 的方程并不是什么窍门。它说明 $h(2x) - h(x)$ 在 $x = \alpha$ 处的导数为 0，所以对界 @eq:ldim-chi-prime 来说，这样选取 $p$ 是最好的。

增长是指数式的，并且不会比指数式更快：$\chi(\mathbb{R}^n) \le (3 + o(1))^n$当 $n \to \infty$ 时[@larmanrogers1972]。底数 1.2071 可以改进。拉戈罗德斯基利用分量为 $-1, 0, 1$ 的向量，把底数提高到了 1.239 [@raigorodskii2000]，见 @exr:ldim-raigorodskii。

::: pitfall pit:ldim-large (关于大 $n$ 的结论)
该定理并没有说对每个 $n$ 都有 $\chi(\mathbb{R}^n) \ge 1.2^n$。因子 $\frac{1}{n+1}$ 以及 $\alpha n$ 与最大素数 $p \le \alpha n$ 之间的差距，在 $o(1)$ 中丢失了。对给定的 $n$，采用 @eq:ldim-chi-prime。对 $n = 10$，素数 $p = 2$ 给出 $\binom{10}{3} / \binom{10}{1} = 12$ 种颜色，多于 $1.2071^{10} \approx 6.6$，不过在小维数下其他方法效果更好。
:::

::: check chk:ldim-borsuk
1. 对于 $p = 2$，$[8]$ 有多少个一半集合？@lem:ldim-half-sets 又说明了什么？
2. 为什么我们取 $x \otimes x$，而不直接取 $x$ 本身？
3. 对 $n = 5$ 和 $p = 2$，@eq:ldim-chi-prime 分别给出什么结果？
:::
