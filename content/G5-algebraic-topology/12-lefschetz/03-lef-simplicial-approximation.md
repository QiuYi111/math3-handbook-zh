---
title: 单纯逼近
---

霍普夫迹公式需要胞腔映射，而@thm:cell-approximation给出了同伦意义下的胞腔映射，但没有证明。对不动点定理，我们需要更强的控制：新映射必须接近原映射。本节证明，单纯复形的映射在经过定义域细分后，会接近一个单纯映射。

## 单纯映射与星

设$\mathcal{K}$是顶点集为$V = \{ 0, \ldots, m \}$的有限单纯复形，其空间为$|\mathcal{K}| \subseteq \mathbb{R}^{m+1}$（@def:shom-simplicial-complex）。点$x \in |\mathcal{K}|$的坐标为$x_v \ge 0$，满足$\sum_v x_v = 1$。点$x$的**载体**是集合$\{ v : x_v > 0 \}$，它是$\mathcal{K}$的一个单纯形。设$|s|$是闭单纯形，即点$e_v$（$v \in s$）的凸包。则$x$位于$|s|$中，当且仅当它的载体是$s$的一个面。

::: definition def:lef-simplicial-map (单纯映射)
设$\mathcal{K}$和$\mathcal{L}$是有限单纯复形。**单纯映射**$g \colon \mathcal{K} \to \mathcal{L}$是顶点之间的映射，使得对$\mathcal{K}$的每个单纯形$s$，$g(s) = \{ g(v) : v \in s \}$都是$\mathcal{L}$的单纯形。它诱导映射$|g| \colon |\mathcal{K}| \to |\mathcal{L}|$，$x \mapsto \sum_v x_v \, e_{g(v)}$。
:::

映射$|g|$是把$e_v$映到$e_{g(v)}$的线性映射的限制，因此连续。它在每个闭单纯形上是仿射的，并把$|s|$映到$|g(s)|$，后者是维数可能更小的单纯形。我们记$g$为$|g|$。以开单纯形为胞腔时，单纯映射是胞腔映射，因为它把$k$维单纯形映到维数至多为$k$的单纯形的并中。

::: definition def:lef-star (开星) {lean="none: the definition uses the space of a simplicial complex, which Mathlib does not have"}
$\mathcal{K}$的顶点$v$的**开星**是$\operatorname{St} v = \{ x \in |\mathcal{K}| : x_v > 0 \}$。
:::

坐标$x_v$是连续的，所以$\operatorname{St} v$在$|\mathcal{K}|$中是开集。它是所有载体包含$v$的点的集合，即以顶点$v$为顶点的单纯形的内部的并集（@fig:lef-star）。所有顶点的开星覆盖$|\mathcal{K}|$，因为点的坐标之和为$1$。

::: figure fig:lef-star {fig=g5-lef-star width=0.9}
(a) 一个已三角剖分的圆盘，以及顶点$v$的开星（阴影部分）。它包含顶点$v$处的开三角形和开边，以及点$v$，但不包含这些三角形的外边。(b) 星形条件：映射$f$把$v$的开星映到顶点$g(v)$的开星中。
:::

::: lemma lem:lef-stars (相交的星) {lean="none: the statement uses open stars, which this library has not defined yet"}
设$w_0, \ldots, w_k$是$\mathcal{L}$的顶点。点$y$位于$\operatorname{St} w_0 \cap \cdots \cap \operatorname{St} w_k$中，当且仅当$w_0, \ldots, w_k$是$y$的载体的顶点。因此，交集非空，当且仅当$\{ w_0, \ldots, w_k \}$是$\mathcal{L}$的一个单纯形。
:::

::: proof
第一个陈述就是定义：对每个$i$都有$y_{w_i} > 0$。如果$y$在交集中，那么$\{ w_0, \ldots, w_k \}$是$y$的载体的子集，因此是单纯形。反过来，如果它是单纯形$t$，那么$|t|$的重心在每个$w_i$处的坐标都是$1/(k+1)$。
:::

## 单纯逼近

::: definition def:lef-simplicial-approximation (单纯逼近) {lean="none: the definition uses open stars, which Mathlib does not have"}
设$f \colon |\mathcal{K}| \to |\mathcal{L}|$为一个映射。$f$的一个**单纯逼近**是一个把$\mathcal{K}$的顶点映到$\mathcal{L}$的顶点的映射$g$，且满足
$$ f(\operatorname{St} v) \subseteq \operatorname{St} g(v) \qquad \text{for each vertex } v \text{ of } \mathcal{K} . $$ {#eq:lef-star-condition}
:::

::: lemma lem:lef-approximation-close (单纯逼近是接近的) {lean="none: the statement uses simplicial approximation, which this library has not defined yet"}
设$g$是$f \colon |\mathcal{K}| \to |\mathcal{L}|$的单纯逼近。则$g$是单纯映射。对每个$x \in |\mathcal{K}|$，点$f(x)$和$g(x)$都位于$f(x)$的载体$t$中的闭单纯形$|t|$内。映射$f$和$g$经由$h_s(x) = (1 - s) f(x) + s \, g(x)$同伦。
:::

::: proof
设$x \in |\mathcal{K}|$的载体为$s = \{ v_0, \ldots, v_k \}$。则对每个$i$都有$x \in \operatorname{St} v_i$，所以由@eq:lef-star-condition得$f(x) \in \operatorname{St} g(v_i)$。由@lem:lef-stars知，每个$g(v_i)$都是$f(x)$的载体$t$的顶点。所以$g(s) \subseteq t$是单纯形，且$g(x) = \sum_i x_{v_i} e_{g(v_i)}$位于$|t|$中。$\mathcal{K}$的每个单纯形都是其重心的载体，因此$g$是单纯映射。从$f(x)$到$g(x)$的线段位于凸集$|t| \subseteq |\mathcal{L}|$中。$h_s$的公式关于$(x, s)$连续，它是到$\mathbb{R}^{m'+1}$的映射，且取值在$|\mathcal{L}|$中。
:::

一个单纯逼近未必存在。设$\mathcal{S}$为三角形的边界，顶点为$0$、$1$、$2$。用同胚把$|\mathcal{S}|$与$S^1$等同起来，这个同胚把每条边以恒定速度映到三分之一转长的弧上。各顶点位于角度$0$、$\frac{1}{3}$和$\frac{2}{3}$处（单位为转）。设$f(z) = z^2$。顶点$0$的星是角度介于$-\frac{1}{3}$与$\frac{1}{3}$之间的开弧。该弧长为$\frac{2}{3}$转；$f$把长度加倍，所以它的像绕了$\frac{4}{3}$转，恰好是整个$S^1$。每个开星都漏掉一个顶点，所以没有哪个开星包含这个像。解决办法是把定义域中的单纯形取得更小，这就是我们要细分的原因。

## 细分

重心细分$\operatorname{Sd} \mathcal{K}$是其顶点为$\mathcal{K}$的所有单纯形、其单纯形为$s_0 \subsetneq s_1 \subsetneq \cdots \subsetneq s_k$的单纯复形。将顶点$s$映射到$|s|$的重心$b(s)$，并在每个单纯形上进行仿射延拓。此映射$|\operatorname{Sd} \mathcal{K}| \to |\mathcal{K}|$是连续的。它是双射，因为每个单纯形的细分所构成的单纯形覆盖了它，且任意两个这样的单纯形在公共面上相交，如@def:exc-subdivision所述。其定义域是紧致的，目标空间是豪斯多夫空间，因此它是同胚。我们借此将$\operatorname{Sd} \mathcal{K}$视为同一空间的更细的三角剖分。迭代得到$\operatorname{Sd}^r \mathcal{K}$。$\mathcal{K}$的网格是指其闭合单纯形的最大直径。若$\mathcal{K}$的维数为$n$，则@lem:exc-diameter给出
$$ \operatorname{mesh} \operatorname{Sd}^r \mathcal{K} \le \Big( \frac{n}{n+1} \Big)^r \operatorname{mesh} \mathcal{K} , $$
当$r \to \infty$时，它趋于$0$。

::: theorem thm:lef-simplicial-approximation (单纯逼近) {lean="none: the statement uses simplicial approximation, which this library has not defined yet"}
设$\mathcal{K}$和$\mathcal{L}$是有限单纯复形，设$f \colon |\mathcal{K}| \to |\mathcal{L}|$是一个映射。那么存在$r \ge 0$和$f$的一个单纯逼近$g \colon \operatorname{Sd}^r \mathcal{K} \to \mathcal{L}$，并且$g \simeq f$。此外，$r$可以是任何使$\operatorname{mesh} \operatorname{Sd}^r \mathcal{K}$小于$|\mathcal{K}|$由集合$f^{-1}(\operatorname{St} w)$构成的覆盖的勒贝格数的整数。
:::

我们称之为**单纯逼近定理**。证明分四步。

1. $f^{-1}(\operatorname{St} w)$构成一个具有勒贝格数$\delta$的开覆盖。
2. 不断细分，直到网格小于$\delta$。
3. 于是该细分的每个开星都落在一个半径为$\delta$的球内，从而落在覆盖的某一个集合内；这就选定了$g$。
4. 再由@lem:lef-approximation-close得到其余结论。

::: proof
第1步。$\mathcal{L}$的开星覆盖$|\mathcal{L}|$，且$f$连续，所以集合$f^{-1}(\operatorname{St} w)$构成$|\mathcal{K}|$的开覆盖。空间$|\mathcal{K}|$是有限个闭单纯形之并，因此紧致。紧致度量空间是序列紧致的，由@thm:cpt-lebesgue-number可得勒贝格数$\delta > 0$：每个球$B(x, \delta)$都落在某个$f^{-1}(\operatorname{St} w)$中（@def:cpt-lebesgue-number）。

第2步。选取$r$，使$\operatorname{mesh} \operatorname{Sd}^r \mathcal{K} < \delta$，并记$\mathcal{K}' = \operatorname{Sd}^r \mathcal{K}$。

步骤3. 设$v$为$\mathcal{K}'$的一个顶点，设$x \in \operatorname{St} v$是$\mathcal{K}'$中的开星。$x$的载体包含$v$，因此$x$和$v$位于$\mathcal{K}'$的一个闭合单纯形内，该单纯形的直径小于$\delta$。故$\operatorname{St} v \subseteq B(v, \delta)$位于某个$f^{-1}(\operatorname{St} w)$中。选取这样的$w$，并令$g(v) = w$。则$f(\operatorname{St} v) \subseteq \operatorname{St} g(v)$成立。

第4步。于是$g$是$f$的一个单纯逼近，而@lem:lef-approximation-close表明$g$是单纯映射，且与$f$同伦。
:::

证明还给出了更多信息。每个点$g(x)$与$f(x)$位于$\mathcal{L}$的同一个闭单纯形内。因此，若$\operatorname{mesh} \mathcal{L} < \varepsilon$，则对所有$x$都有$|f(x) - g(x)| < \varepsilon$。

## 由单纯映射求度数

设$\mathcal{S}$是以$\{ 0, \ldots, n+1 \}$的所有非空真子集为单形的单纯形的边界，所以$|\mathcal{S}| \cong S^n$。设$f \colon |\mathcal{S}| \to |\mathcal{S}|$有单纯逼近$g \colon \operatorname{Sd}^r \mathcal{S} \to \mathcal{S}$。固定$\mathcal{S}$的一个$n$-单纯形$\sigma$及其重心$y$。$\operatorname{Sd}^r \mathcal{S}$的一个$n$-单纯形$\tau$含有$g^{-1}(y)$中的点，仅当$g$把它顶点的顶点集双射到$\sigma$的顶点集。此时$g$是仿射同胚$|\tau| \to |\sigma|$，且这样的点只有一个，它在$\tau$内。低维单纯形映入面，因而避开$y$。由@lem:cell-local-sum，
$$ \deg f = \deg g = p - q , $$ {#eq:lef-degree-count}
其中$p$和$q$分别计数$\tau$中$n$-单纯形$g$以与方向一致和相反的方向映到$\sigma$上的个数。这里每个局部度数都是$\pm 1$，与同胚的情形一样（@def:cell-local-degree）。

对$\mathcal{S}$上的$f(z) = z^2$，一次细分就够了（@fig:lef-simplicial-approximation）。$\operatorname{Sd} \mathcal{S}$的六个顶点位于角度$\frac{k}{6}$处，第$k$个顶点的星是角度介于$\frac{k-1}{6}$与$\frac{k+1}{6}$之间的弧。映射$f$把它映到角度$\frac{k-1}{3}$与$\frac{k+1}{3}$之间的弧，即角度$\frac{k}{3}$处顶点的开星。所以$g$把$\operatorname{Sd} \mathcal{S}$的顶点$k$映到$\mathcal{S}$的角度模$3$为$k$的顶点。$\mathcal{S}$的每条边都被$\operatorname{Sd} \mathcal{S}$的两条边覆盖，且方向都一致，所以$\deg f = 2$。

::: figure fig:lef-simplicial-approximation {fig=g5-lef-simplicial-approximation width=0.9}
(a) 三角形边界的细分$\operatorname{Sd} \mathcal{S}$，其中顶点$0, \ldots, 5$位于角度$\frac{k}{6}$处。每条边按其在$g$下的像着色。(b) 三角形$\mathcal{S}$，顶点为$0$、$1$、$2$。映射$g$把顶点$k$映到$k$，角度模$3$，并且它把$\mathcal{S}$的每条边沿同一方向覆盖两次，所以$\deg g = 2$。
:::

## 映入更大球面的映射

第8.6节指出，每一个具有$S^k \to S^n$的映射$k < n$同伦于一个常值映射（@cor:cell-spheres-homotopy），并由此推导出@thm:cell-approximation，而该结论在当时并未证明。下面给出完整的证明。设$\mathcal{S}^k$和$\mathcal{S}^n$分别为维数为$k+1$和$n+1$的单纯形的边界，设$f \colon |\mathcal{S}^k| \to |\mathcal{S}^n|$是一个映射。由@thm:lef-simplicial-approximation可知，$f$同伦于一个单纯映射$g \colon \operatorname{Sd}^r \mathcal{S}^k \to \mathcal{S}^n$。其像位于维数不超过$k < n$的单纯形的并集中，因此避开了一个$n$-单纯形的重心$y$。空间$|\mathcal{S}^n| \setminus \{ y \}$通过从大单纯形中心出发的径向投影，与$S^n$减去一点是同胚的。因此它同胚于$\mathbb{R}^n$且是收缩的。故$g$在其中同伦于一个常值映射，因而$f$也同伦于一个常值映射。

::: check chk:lef-simplicial-approximation
1. 描述四面体的边界上一个顶点的开星，以及四面体重心的细分中相应顶点的开星。
2. 设$\mathcal{K}$是边$\{ 0, 1 \}$及其顶点构成的复形。取值$\frac{1}{2}(e_0 + e_1)$的常值映射$|\mathcal{K}| \to |\mathcal{K}|$是单纯映射吗？求它的一个单纯逼近。
3. 为什么当$k < n$时，单纯映射$g \colon \operatorname{Sd}^r \mathcal{S}^k \to \mathcal{S}^n$的像不是$|\mathcal{S}^n|$的全部？
:::
