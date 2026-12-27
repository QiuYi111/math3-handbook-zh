---
title: 容器引理
---

## 独立集与度

$K_n$中的一个三角形是三条边组成的集合。所以，$[n]$上的无三角形图就是不含某些三元素集合的点对集合。我们用均匀超图（@def:fmm-hypergraph）的语言来表述这一点。对$k \ge 1$，一个$k$-均匀超图$\mathcal{H}$有一个有限的顶点集$V(\mathcal{H})$，它的边是含$k$个顶点的集合。我们用$e(\mathcal{H})$表示边数。当$k = 2$时，它就是图。

::: definition def:hcon-independent (独立集)
设$\mathcal{H}$是超图。超图$\mathcal{H}$的**独立集**$I \subseteq V(\mathcal{H})$是指不包含$\mathcal{H}$的任何边作为子集的集合。
:::

每个独立集的子集都是独立的。对于图来说，这是通常的定义。对于$U \subseteq V(\mathcal{H})$，令$\mathcal{H}[U]$为顶点集为$U$、且所有位于$U$内的$\mathcal{H}$的边构成的超图。因此，$U$是独立的，当且仅当$\mathcal{H}[U]$中没有边。

::: definition def:hcon-codegree (最大共度数)
设$\mathcal{H}$是$k$-均匀超图，且$T \subseteq V(\mathcal{H})$。*度*$d_{\mathcal{H}}(T)$是$\mathcal{H}$中包含$T$的边数。对$1 \le \ell \le k$，**最大共度**
$$ \Delta_\ell(\mathcal{H}) = \max \{ d_{\mathcal{H}}(T) : T \subseteq V(\mathcal{H}), \ \lvert T \rvert = \ell \} $$
是含$\ell$个顶点的集合的度的最大值。若不存在这样的集合，就规定$\Delta_\ell(\mathcal{H}) = 0$。
:::

所以$\Delta_1(\mathcal{H})$是顶点的最大度数。一条包含某个集合的边也包含该集合的所有子集，因此
$$ \Delta_1(\mathcal{H}) \ge \Delta_2(\mathcal{H}) \ge \dots \ge \Delta_k(\mathcal{H}) , $$ {#eq:hcon-delta-falls}
若有边，则$\Delta_k(\mathcal{H}) = 1$。我们数边与其中顶点的配对，得到$\sum_v d_{\mathcal{H}}(\{v\}) = k\, e(\mathcal{H})$。

::: example ex:hcon-triangles (三角形的超图)
设$n \ge 3$。$\mathcal{T}_n$的顶点是$[n]$中的$N = \binom n2$个点对，它的边是$\binom n3$个集合$\{xy, xz, yz\}$。这是一个3-均匀超图。$\mathcal{T}_n$的独立集，就是在$[n]$上无三角形图的边集。

点对$xy$对每个其他顶点都位于一个三角形中，所以$\Delta_1 = n - 2$。两个点对至多位于同一个三角形中：若它们有公共顶点，第三条边就确定了；否则没有公共三角形。所以$\Delta_2 = \Delta_3 = 1$。
:::

## 指纹与容器

::: definition def:hcon-fingerprint (指纹与容器)
设$\mathcal{H}$是一个超图，其顶点集为$V$。假设对$\mathcal{H}$的每一个独立集$I$，都给出一个集合$S(I) \subseteq I$，且存在一个从$V$的子集到$V$的子集的函数$f$，使得$I \subseteq f(S(I))$对每个$I$成立。则$S(I)$称为独立集$I$的**指纹**，$f(S(I))$称为$I$的**容器**。
:::

函数$f$是定义的要点：容器仅依赖于指纹，而不依赖其他任何内容。因此，如果所有指纹最多包含$s$个元素，则最多有
$$ \sum_{j=0}^{s} \binom{\lvert V \rvert}{j} \le (\lvert V \rvert + 1)^s $$ {#eq:hcon-number-of-containers}
个容器。右边的界成立，因为每个至多含$s$个元素的集合，都是长度为$s$、取自$V \cup \{\ast\}$的序列中$V$的成员所成的集合。

有两种极端情形没有用。可以取$S(I) = I$和$f(S) = S$。这时容器尽可能小，但数量和多出来的独立集一样多。也可以取$S(I) = \emptyset$和$f(\emptyset) = V$。这时只有一个容器，但它太大。我们想要小的指纹，也想要比$V$小固定比例的容器。@fig:hcon-fingerprint画出了这些集合。

::: figure fig:hcon-fingerprint {fig=d7-hcon-fingerprint width=0.85}
顶点集$V$中的独立集$I$，及它的指纹$S$和容器$f(S)$。指纹是$I$的一小部分。$V$的灰色部分被排除。另一个独立的集$I'$（虚线）有相同的指纹，因此落在同一个容器中。
:::

## 引理

::: lemma lem:hcon-container (超图容器引理)
设$k \ge 2$，设$\mathcal{H}$是$k$-均匀超图，顶点集为$V$，有$N$个顶点且至少有一条边。设$b$和$r$是正整数，满足
$$ \Delta_\ell(\mathcal{H}) \le \Big( \frac bN \Big)^{\ell - 1} \frac{e(\mathcal{H})}{r} \qquad \text{for } \ell = 1, 2, \dots, k . $$ {#eq:hcon-condition}
设$\delta = 2^{-k(k+1)}$。则存在指纹$S(I)$和如@def:hcon-fingerprint中的函数$f$，对$\mathcal{H}$的每个独立集$I$（令$S = S(I)$）满足以下性质。

1. $S \subseteq I$ 和 $\lvert S \rvert \le (k-1) b$。
2. $S \subseteq I \subseteq f(S)$ 和 $\lvert f(S) \rvert \le N - \delta r$。
3. 若$S \subseteq I' \subseteq I$，则$S(I') = S$。所以$I'$与$I$具有相同的容器。
:::

这就是**超图容器引理**，采用Balogh、Morris和Samotij的综述[@baloghmorris2018]中的形式。证明见@sec:hcon-proof。我们先来读陈述。

*数$r$。*由$k e(\mathcal{H}) \le N \Delta_1(\mathcal{H})$和@eq:hcon-condition（取$\ell = 1$），有$r \le N/k$。最好的情形是所有顶点度数几乎相同的超图。这时$r$可以接近$N/k$，引理排除全部顶点中的固定一部分。

*数$b$。*对$\ell \ge 2$，该条件说明各条边没有太集中在一起。若以概率$b/N$随机选取集合$B$的每个元素，则取$\ell = k$时的@eq:hcon-condition说明，$B$平均至少含$r b/N$条边，因为$\Delta_k = 1$。这是$B$与一个大小为$r$的集合的交集的平均元素个数。所以$b/N$是这样的密度：随机集合内的边数大致等于集合的元素个数。我们将在@sec:hcon-random-turan中再次遇到这个密度。

*大$b$。*引理允许$b > N$。这时它关于$S$说得很少，但仍然成立。

*性质3。*取$I' = S$时，它说集合$S$就是它自己的指纹。所以我们可以从$S$找到$f(S)$：把$S$当作独立集，运行证明中的算法。多次应用引理时（@cor:hcon-iterate），这个性质会派上用场。

::: example ex:hcon-numbers (三角形对应的数)
设$n \ge 3$，取$\mathcal{T}_n$为从@ex:hcon-triangles中取出的，有$N = \binom n2$个顶点和$\binom n3 = \frac{n-2}{3} N$条边。对$\ell = 1$来说，条件@eq:hcon-condition是$n - 2 \le \frac{n-2}{3} \cdot \frac Nr$，即$r \le \frac N3$。我们取$r = \lfloor \frac N3 \rfloor$。于是$e(\mathcal{T}_n)/r \ge n - 2$。如果$\ell = 2$和$\ell = 3$的条件成立，那么
$$ \frac bN (n - 2) \ge 1 \quad \text{and} \quad \Big( \frac bN \Big)^2 (n - 2) \ge 1 . $$
第二种更强，因为在我们关心的情形下$b/N \le 1$成立。所以我们取
$$ b = \Big\lceil \frac{N}{\sqrt{n-2}} \Big\rceil . $$
这关于$\frac12 n^{3/2}$。引理对每个无三角形图$I$，给出一个最多包含$2b \approx n^{3/2}$条边的指纹和一个最多包含$N - 2^{-12} \lfloor \frac N3 \rfloor$条边的容器。

这个常数很小。对于$n = 158$，我们有$N = 12\,403$、$r = 4134$和$b = 994$。于是$2^{-12} r = 1.009\ldots$，所以容器中的配对至少比$K_{158}$少两个。这是第一个必须排除多于一对配对的$n$。该引理是处理大$n$的工具，我们必须多次使用它。
:::

::: pitfall pit:hcon-independent-large (容器并非独立的)
容器$f(S)$可能包含$\mathcal{H}$的边，通常包含很多条边。该引理并未说明$f(S)$的边数很少。它只说$f(S)$小于$V$。少量边是引理反复使用的结果。
:::

::: check chk:hcon-lemma
1. 设$\mathcal{H}$是一个7-一致超图，有7个顶点和一条边。@eq:hcon-condition中最大的$r$是多少？哪些$b$是可能的？
2. @eq:hcon-condition中哪个不等式说明没有顶点落在过多的边里？
3. 为什么$f$不能定义为“$I$的容器”，即$I$的函数？
:::
