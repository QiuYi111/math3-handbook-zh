---
title: 长度空间
---

从@thm:hori-hopf-rinow中的（c）到（b）的步骤仅涉及距离和紧集。在本节中，$(X, d)$是一个度量空间，而曲线是连续映射$c \colon [a, b] \to X$。

::: definition def:hori-length-space (长度空间)
曲线$c \colon [a, b] \to X$的长度为
$$ L(c) = \sup \sum_{i = 1}^{m} d(c(t_{i-1}), c(t_i)) \in [0, \infty] , $$ {#eq:hori-length}
对所有划分 $a = t_0 \le t_1 \le \dots \le t_m = b$。**长度空间**是满足以下条件的度量空间 $X$：对任意 $x, y \in X$，距离 $d(x, y)$ 是从 $x$ 到 $y$ 的曲线长度的下确界。
:::

在每个度量空间$L(c) \ge d(c(a), c(b))$中，取一步划分即可。圆在$\mathbb{R}^2$中，以$\mathbb{R}^2$为距离，不是长度空间：对径点之间的距离为$2$，但它们之间的曲线长度至少为$\pi$。正方体的表面以长度的下确界为距离，是一个长度空间。

连通黎曼流形$M$是长度空间，且对分段光滑曲线，新长度等于旧长度。事实上，设$\ell(t)$为曲线$c$在$[a, t]$上的新长度。对$h > 0$，有$d(c(t), c(t + h)) \le \ell(t + h) - \ell(t) \le \int_t^{t + h} |c'|$。除以$h$，并令$h \to 0$。由@exr:rgeo-distance可知，两边都趋于$|c'(t)|$。因此，除有限个拐点外，$\ell' = |c'|$。

::: lemma lem:hori-semicontinuous (极限下的长度)
设曲线$c_k \colon [a, b] \to X$在$[a, b]$的每一点处收敛于曲线$c$。则$L(c) \le \liminf_k L(c_k)$。
:::

::: proof
对于某一划分，式@eq:hori-length中$c$的和是式$c_k$的和的极限，因此它至多为$\liminf_k L(c_k)$。对所有划分取上确界。
:::

长度在极限情况下可能减少。具有$k$个齿、斜率$\pm 1$、跨度$[0, 1]$的折线其长度为$\sqrt{2}$，且收敛于一段长度为$1$的线段。

::: theorem thm:hori-cohn-vossen (科恩-福森)
设$X$是一个长度空间，它作为度量空间完备，且局部紧致。

1. $X$的每个有界闭子集都是紧致的。
2. 对任意$x, y \in X$，存在一条从$x$到$y$的曲线$c \colon [0, 1] \to X$，满足$d(c(s), c(t)) = |s - t| \, d(x, y)$对所有$s, t$成立。特别地，$L(c) = d(x, y)$。
:::

::: proof
我们多次使用一个步骤。(*) 设$d(p, x) > r > 0$和$\eta > 0$。那么存在$y$，满足$d(p, y) = r$和$d(y, x) < d(p, x) - r + \eta$。为了看出这一点，取一条从$p$到$x$的曲线，其长度小于$d(p, x) + \eta$。从$p$出发的距离在它上面的某点$y$处取值$r$。$y$之前的那部分长度至少为$r$，所以其余部分短于$d(p, x) - r + \eta$。

*第一部分。* 固定$p \in X$。只需证明所有$\bar{B}_r(p)$都是紧致的。设$R$为使该性质成立的$r > 0$的上确界。由于$X$局部紧致，$R > 0$。假设$R < \infty$。

*半径为$R$的球是紧致的。* 它是完备空间中的闭子集，因此完备。我们证明：对每个满足$0 < \varepsilon < R$的$\varepsilon$，它能被有限个半径为$2\varepsilon$的球覆盖。球$\bar{B}_{R - \varepsilon/2}(p)$是紧致的，因此其中存在有限个点$y_1, \dots, y_m$，使得该球中每一点到其中某点的距离小于$\varepsilon$。令$x \in \bar{B}_R(p)$。对$r = R - \frac{\varepsilon}{2}$和$\eta = \frac{\varepsilon}{2}$应用(*)，存在小球中的点$y$，满足$d(y, x) < \varepsilon$，或者$x$本身就在小球中。因此对某个$i$，有$d(x, y_i) < 2\varepsilon$。若一个完备度量空间对每个$\varepsilon$都有这样的有限覆盖，则它是紧致的。

*更大的球是紧致的。* $\bar{B}_R(p)$的每一点都有紧致邻域。有限多个这样的邻域的内部覆盖$\bar{B}_R(p)$。设$V$为这些内部的并集。它是开集，并包含在一个紧致集$U$中。紧致集$\bar{B}_R(p)$的点到$X \setminus V$的距离有正下界$2\eta$。（若$V = X$，取$\eta = 1$。）令$d(p, x) \le R + \eta$。对$r = R$应用(*)，存在点$y \in \bar{B}_R(p)$，满足$d(y, x) < 2\eta$，因此$x \in V$。于是$\bar{B}_{R + \eta}(p)$是$U$的闭子集，故紧致。这与$R$的选择矛盾。

*第二部分。* 设$x \ne y$和$\ell = d(x, y)$。我们先找一个*中点*，即点$z$，满足$d(x, z) = d(z, y) = \frac{\ell}{2}$。对$p = x$应用(*)，存在点$z_k$，满足$d(x, z_k) = \frac{\ell}{2}$和$d(z_k, y) < \frac{\ell}{2} + \frac1k$。由第一部分，某个子列有极限$z$。于是$d(x, z) = \frac{\ell}{2}$和$d(z, y) \le \frac{\ell}{2}$，再由三角不等式得到等号。

现令$c(0) = x$、$c(1) = y$，令$c(\frac12)$是$x$与$y$的中点，继续在相邻点之间取$c(\frac14)$和$c(\frac34)$，依此类推（@fig:hori-length-space）。这样就在$[0, 1]$中所有形如$j/2^n$的数构成的集合$D$上定义了$c$。第$n$层的相邻点之间的距离为$\ell/2^n$。所以对$s, t \in D$有$d(c(s), c(t)) \le |s - t| \, \ell$。如果对某个$s < t$这不是等号，那么$d(x, y)$就会小于$s\ell + (t - s)\ell + (1 - t)\ell = \ell$。因此这里取等号。由于$X$是完备的，且$D$在$[0, 1]$中稠密，$c$可延拓为$[0, 1]$上保持同一等式的连续映射。@eq:hori-length中的每个和都等于$\ell$，所以$L(c) = \ell$。
:::

::: figure fig:hori-length-space {fig=g8-hori-length-space width=1.0}
中点可在边长为$1$的正方体表面上，从一个面的中间点$x$到对面一个顶点$y$，构造最短路径。距离为$\frac{\sqrt{10}}{2} = 1.581$。(a) 一个中点。(b) 三个点。(c) 七个点和极限路径。
:::

局部紧致性和完备性都不能省略。去掉原点的平面局部紧致，但不完备。无限维希尔伯特空间是完备的长度空间，但它的闭球不是紧致的。

对于黎曼流形，该定理再次给出了从（c）到（b）的步骤以及最短曲线。它不包含（a）和（d），后者涉及对所有时间都存在的测地线。对于局部紧致的度量空间，也存在一种带有从一点出发的最短曲线条件的形式。@bishop2013，第8节

在流形上，以这种方式保持距离的曲线称为测地线，尽管我们不假定存在导数。

::: lemma lem:hori-metric-geodesic (保持距离的曲线)
设$M$为一个连通的黎曼流形，$I$为一个区间，且$\sigma \ge 0$。设$c \colon I \to M$为一个映射，使得每个$t_0 \in I$在$I$中都有一个邻域，满足对其中所有$s, t$，有$d(c(s), c(t)) = \sigma |s - t|$。则$c$是一条速度为$\sigma$的测地线。
:::

::: proof
对于$\sigma = 0$，映射$c$是常数。设$\sigma > 0$和$t_0 \in I$，并从@lem:rgeo-uniformly-normal中取$W \ni c(t_0)$和$\varepsilon$。设$s < u$接近$t_0$，且满足$c([s, u]) \subset W$。设$\gamma \colon [s, u] \to M$为从$c(s)$到$c(u)$的最短测地线。由@thm:rgeo-locally-shortest可知，它是连接二者之间唯一的一条常速分段光滑最短曲线。对于$s < t < u$，连接从$c(s)$到$c(t)$以及从$c(t)$到$c(u)$的最短测地线。总长度为$\sigma(t - s) + \sigma(u - t) = d(c(s), c(u))$。因此该曲线是$\gamma$，仅参数不同，且$c(t)$是$\gamma$上距离$c(s)$为$\sigma(t - s)$的点。故得$c(t) = \gamma(t)$。这对所有$t \in [s, u]$成立，且$[s, u]$可以是$I$中包含$t_0$的任意小区间。
:::

::: check chk:hori-length-spaces
1. $\mathbb{R}^2$与距离$|x_1 - y_1| + |x_2 - y_2|$构成的度量空间是否为长度空间？两点之间的最短曲线是否唯一？
2. 集合$\mathbb{Q}$配备通常的距离是否是长度空间？
3. 第一部分的证明在哪里用到了$X$的完备性？
:::
