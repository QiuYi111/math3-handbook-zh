---
title: 圆周
---

本节证明$\pi_1(S^1) \cong \mathbb{Z}$。沿圆周走一个环时，对应有一个点在实数轴上运动，环路绕行的圈数等于这个点移动的圈数。所用的工具是把路径和同伦提升到直线上。圆周的情形解决后，再由乘积法则得到环面的结果。本节最后给出两个计算多边形环路度数的算法。

## 提升到实数轴

设
$$ p \colon \mathbb{R} \to S^1 , \qquad p(x) = (\cos 2\pi x, \sin 2\pi x) . $$ {#eq:fgrp-p}
在$I$上，$\omega_1$就是@sec:fgrp-examples中的环。恰有在$x - y$是整数时$p(x) = p(y)$成立。@fig:fgrp-helix把$\mathbb{R}$画成$\mathbb{R}^3$中的螺旋线$x \mapsto (\cos 2\pi x, \sin 2\pi x, x)$，把$p$画成它到圆周所在平面的投影。映射$f \colon Z \to S^1$的一个提升是满足$p \circ \tilde{f} = f$的映射$\tilde{f} \colon Z \to \mathbb{R}$。

::: figure fig:fgrp-helix {fig=g5-fgrp-helix width=0.85}
把实数轴画成圆周上方的螺旋线，其中$p$是竖直向下的投影。$S^1$中点$(1, 0)$处的环$f$绕了两圈，它的提升$\tilde{f}$从螺旋线上的点$0$出发。提升的终点在点$2$，高出两圈，所以$f$的度数是$2$。
:::

::: lemma lem:fgrp-unique-lift (提升的唯一性)
设$Z$为一个连通空间，设$u, v \colon Z \to \mathbb{R}$是同一映射$f \colon Z \to S^1$的两个提升。则$u - v$是一个常数整数。若$u$和$v$在一点处相等，则$u = v$。
:::

::: proof
对每个$z$，有$p(u(z)) = p(v(z))$，所以$u(z) - v(z)$是整数。设它在点$z_0$处的值为$n$。使$u - v = n$成立的集合是开区间$(n - \frac12, n + \frac12)$在连续映射$u - v$下的原像，所以它是开集。它也是闭区间$[n - \frac12, n + \frac12]$的原像，所以它是闭集。它不是空集，因此由@prop:tcon-clopen可知它是$Z$。
:::

我们先在小方格构成的网格上提升正方形的映射，路径是其特例。

::: proposition prop:fgrp-homotopy-lifting (同伦提升)
设$F \colon I \times I \to S^1$为一个映射，设$\tilde{x}_0 \in \mathbb{R}$且$p(\tilde{x}_0) = F(0, 0)$。存在唯一的提升$\tilde{F} \colon I \times I \to \mathbb{R}$，使得$F$的提升满足$\tilde{F}(0, 0) = \tilde{x}_0$。
:::

::: proof
唯一性由@lem:fgrp-unique-lift得出，因为$I \times I$是连通的。为了证明存在性，两条开弧$U_+ = S^1 \setminus \{ (-1, 0) \}$和$U_- = S^1 \setminus \{ (1, 0) \}$覆盖圆周。原像$p^{-1}(U_+)$是不相交开区间$(k - \frac12, k + \frac12)$和$k \in \mathbb{Z}$的并集。在每个区间上，$p$是到$U_+$的双射，并且其逆映射$(x, y) \mapsto k + \operatorname{atan2}(y, x) / 2\pi$是连续的。对$U_-$同样成立，对应区间为$(k, k + 1)$，逆映射为$(x, y) \mapsto k + \frac12 + \operatorname{atan2}(-y, -x) / 2\pi$。

集合$F^{-1}(U_+)$和$F^{-1}(U_-)$构成紧致正方形的一个开覆盖。由@thm:cpt-lebesgue-number，存在一个数$N$，使得$F$把每个小正方形$S_{ij} = [\frac{i}{N}, \frac{i+1}{N}] \times [\frac{j}{N}, \frac{j+1}{N}]$映到$U_+$或$U_-$中。我们逐个、逐行地提升小正方形：先提升$j = 0$到$i = 0, 1, \dots, N - 1$，再提升$j = 1$，依此类推（@fig:fgrp-lifting-square）。

设$A$为已完成的各正方形的并集，在$A$上有一个连续提升$\tilde{F}$，且满足$\tilde{F}(0, 0) = \tilde{x}_0$。设$S = S_{ij}$为下一个正方形，满足$F(S) \subseteq U$，其中$U$为$U_+$或$U_-$。集合$S \cap A$是$S$的下边、左边或二者的并集，因此是连通的。它在$\tilde{F}$下的像是连通的，且包含于$p^{-1}(U)$中，所以包含于其中某个互不相交的开区间中，不妨记为$J$。第一个正方形的$A$为空集，而$J$是包含$\tilde{x}_0$的区间。设$\ell_J \colon U \to J$为$p$在$J$上的逆映射，并在$S$上定义$\tilde{F} = \ell_J \circ F$。在$S \cap A$上，旧值与新值都是同一点在$J$中的提升，而$p$在$J$上是单射，因此二者一致。$A$与$S$都是闭集，所以由@thm:tmap-pasting，$\tilde{F}$在$A \cup S$上连续。经过$N^2$步后，$\tilde{F}$在整个正方形上都有定义。
:::

::: figure fig:fgrp-lifting-square {fig=g5-fgrp-lifting-square width=0.9}
网格上的同伦提升。(a) 正方形$I \times I$被分成$4 \times 4$个小正方形，按提升的次序编号。阴影正方形已完成。正方形$7$（即$S_{21}$）是下一个，它的下边和左边已经提升。(b) $F$将$S_{21}$映入弧$U_+$。在$U_+$上，该映射分解为互不相交的区间，正方形的提升进入包含其下边和左边提升值的那个区间。
:::

::: proposition prop:fgrp-path-lifting (路径提升)
设$f \colon I \to S^1$为一条路径，且$\tilde{x}_0 \in \mathbb{R}$满足$p(\tilde{x}_0) = f(0)$。则$f$恰好有一个提升$\tilde{f} \colon I \to \mathbb{R}$满足$\tilde{f}(0) = \tilde{x}_0$。
:::

::: proof
令$F(s, t) = f(s)$，这是映射$I \times I \to S^1$，满足$F(0, 0) = p(\tilde{x}_0)$。由@prop:fgrp-homotopy-lifting，它有提升$\tilde{F}$且$\tilde{F}(0, 0) = \tilde{x}_0$。则$\tilde{f}(s) = \tilde{F}(s, 0)$是$f$的提升，且$\tilde{f}(0) = \tilde{x}_0$。由@lem:fgrp-unique-lift，它是唯一的，因为$I$是连通的。
:::

## 度数

::: definition def:fgrp-loop-degree (圆中环路的度数)
设$f$为$S^1$中的环路，$\tilde{f}$为$f$的提升。圆中环路$f$的**度数**为$\deg f = \tilde{f}(1) - \tilde{f}(0)$。
:::

数$\deg f$是整数，因为$p(\tilde{f}(1)) = f(1) = f(0) = p(\tilde{f}(0))$。它与提升的选取无关，因为两个提升相差一个常数（@lem:fgrp-unique-lift）。对于@eq:fgrp-omega中的环路，$s \mapsto n s$是$\omega_n$的提升，因此$\deg \omega_n = n$。@fig:fgrp-helix中的环路度数为$2$。

::: lemma lem:fgrp-degree-homotopy (通过环路的同伦) {lean="none: this library has not stated it yet"}
设$F \colon I \times I \to S^1$是映射，且对所有$t$都有$F(0, t) = F(1, t)$。则环路$F(\cdot, 0)$与$F(\cdot, 1)$的度数相同。
:::

::: proof
由@prop:fgrp-homotopy-lifting，设有$F$的提升$\tilde{F}$。对每个$t$，路径$s \mapsto \tilde{F}(s, t)$提升环路$F(\cdot, t)$，所以它的度数为$\tilde{F}(1, t) - \tilde{F}(0, t)$。这个整数连续依赖于$t$，因此在连通空间$I$上是常数，由@lem:fgrp-unique-lift证明中的论证可知。
:::

在引理中，基点可以移动。因此，两个同伦的映射$S^1 \to S^1$给出度数相同的环路。我们称映射$g \colon S^1 \to S^1$的度数为环路$g \circ \omega_1$的度数。

::: theorem thm:fgrp-circle (圆周的基本群)
规则$[f] \mapsto \deg f$是同构$\deg \colon \pi_1(S^1, (1, 0)) \to \mathbb{Z}$。它把$[\omega_n]$映为$n$。
:::

::: proof
在$(1, 0)$处的环路之间的路径同伦满足@lem:fgrp-degree-homotopy的条件。因此$\deg$在类上良定义。设$f$与$g$是在$(1, 0)$处的环路，它们的提升$\tilde{f}$与$\tilde{g}$都从$0$出发。则$\tilde{f}(1) = \deg f$是整数；对$s \le \frac12$，等于$\tilde{f}(2s)$，对$s \ge \frac12$，等于$\deg f + \tilde{g}(2s - 1)$的路径是连续的，且提升$f \cdot g$，因为$p(\deg f + x) = p(x)$。它的终点是$\deg f + \deg g$，所以$\deg$是同态。它满射，因为$\deg \omega_n = n$。设$\deg f = 0$。则$\tilde{f}$是$\mathbb{R}$中在$0$处的环路，且$H(s, t) = (1 - t) \tilde{f}(s)$是从$\tilde{f}$到常值环路的路径同伦。所以$p \circ H$是从$f$到$c_{(1, 0)}$的路径同伦，且核是平凡的。
:::

由@thm:fgrp-basepoint，圆上每点处的群都是$\mathbb{Z}$，所以$S^1$不是单连通的。由@cor:fgrp-contractible，它不可收缩，这解决了第1章中的一个论断。因此，@ex:htpy-letters中的圆字母（如O）不可收缩，$S^1$中的恒等映射不是零伦的。径向收缩$x \mapsto x / |x|$是从$\mathbb{R}^2 \setminus \{ 0 \}$到$S^1$的同伦等价（@prop:htpy-punctured-space），所以$\pi_1(\mathbb{R}^2 \setminus \{ 0 \}) \cong \mathbb{Z}$。对于$\mathbb{R}^2 \setminus \{ 0 \}$中的环路$\gamma$，称$\deg(\gamma / |\gamma|)$为$\gamma$绕$0$的度数，记作$\deg \gamma$。

## 圆的映射

::: example ex:fgrp-semicircles (两段半圆)
设$u(s) = (\cos \pi s, \sin \pi s)$与$l(s) = (\cos \pi s, -\sin \pi s)$分别为$S^1$的上半圆与下半圆，都从$(1, 0)$到$(-1, 0)$。在$\mathbb{R}^2$中，它们路径同伦，由直线同伦给出。在$S^1$中则不是。若$u \simeq_p l$，则由@lem:fgrp-product-classes与@prop:fgrp-path-laws得$u \cdot \bar{l} \simeq_p l \cdot \bar{l} \simeq_p c_{(1, 0)}$。但$u \cdot \bar{l}$是在$(1, 0)$处的环路，它的提升是$s \mapsto s$：在$[0, \frac12]$上是$p(s)$，在$[\frac12, 1]$上是$\bar{l}(2s - 1) = l(2 - 2s) = (\cos 2\pi s, \sin 2\pi s) = p(s)$。所以$\deg(u \cdot \bar{l}) = 1 \ne 0$。在$\mathbb{R}^2 \setminus \{ 0 \}$中也成立，因为径向收缩把它映到$S^1$上，并固定$u$与$l$。直线同伦在$s = \frac12$、$t = \frac12$处经过$0$；不存在从$u$到$l$且避开$0$的路径同伦。
:::

::: example ex:fgrp-circle-maps (旋转与反射)
设$\tau(x, y) = (x, -y)$为$S^1$关于$x$轴的反射。它固定$(1, 0)$，且$\tau \circ \omega_n = \omega_{-n}$，所以$\tau_*$是$\pi_1(S^1, (1, 0)) \cong \mathbb{Z}$上乘以$-1$的映射。绕角$\alpha$的旋转$\mathrm{rot}_\alpha$与$\mathrm{id}_{S^1}$同伦，同伦为$(z, t) \mapsto \mathrm{rot}_{t\alpha}(z)$。映射$(1, 0)$的轨迹是弧$h$，由@thm:fgrp-homotopy-invariance的第1部分得$(\mathrm{rot}_\alpha)_* = \beta_h$。设$d$为路径$h$的提升的变化量。路径$\bar{h} \cdot f \cdot h$的提升先移动$-d$，再移动$\deg f$，再移动$d$，所以$\beta_h[f]$的度数为$[f]$的度数。因此每个旋转的度数为$1$，$\tau$的度数为$-1$。所以$\tau$不与任何旋转同伦。对径映射$z \mapsto -z$是旋转$\pi$，所以在$S^1$上它与恒等映射同伦。
:::

::: proposition prop:fgrp-circle-classes (同伦意义下圆的映射) {lean="none: Mathlib has the winding number of a loop, but not the degree of a map of the circle"}
两个映射$S^1 \to S^1$同伦当且仅当它们的度数相同。因此，度数是同伦类集合$[S^1, S^1]$到$\mathbb{Z}$的双射，度数为$n$的类包含映射$z \mapsto z^n$。
:::

::: proof
同伦的映射度数相同，这由@lem:fgrp-degree-homotopy及其后的注记可知。反之，设$g$的度数为$n$，设$\tilde{f}$是$g \circ \omega_1$的提升，满足$\tilde{f}(0) = x_0$，因而$\tilde{f}(1) = x_0 + n$。令
$$ H(s, t) = p \bigl( (1 - t) \tilde{f}(s) + t (x_0 + n s) \bigr) . $$
然后 $H(0, t) = p(x_0)$ 和 $H(1, t) = p(x_0 + n) = p(x_0)$，所以每个 $H(\cdot, t)$ 都是一个循环。映射 $\omega_1 \times \mathrm{id}_I \colon I \times I \to S^1 \times I$ 是连续且满射的，从一个紧空间到一个豪斯多夫空间，因此它是闭映射（@thm:tcpt-homeomorphism）且是商映射（@prop:spq-closed-surjection）。它仅将 $(0, t)$ 粘合到 $(1, t)$，其中 $H$ 一致，因此 $H$ 通过 @thm:spq-quotient-universal 在 $S^1 \times I$ 上给出一个同伦。它从 $g$ 变为映射 $z \mapsto \mathrm{rot}_{2\pi x_0}(z^n)$，而该映射通过反向旋转与 $z \mapsto z^n$ 同伦。因此每个次数为 $n$ 的映射都同伦于 $z \mapsto z^n$，其次数为 $n$（@exr:fgrp-power-degree）。
:::

这就算出了第1章中的集合$[S^1, S^1]$。每个映射$S^1 \to S^1$恰好同伦于映射族$z \mapsto z^n$中的一个映射。度数把复合变成乘法。设$f$的度数为$m$，$g$的度数为$n$。则$f$同伦于$z \mapsto z^m$，$g$同伦于$z \mapsto z^n$，所以由@prop:htpy-composition，$g \circ f$同伦于$z \mapsto (z^m)^n = z^{mn}$，且$\deg(g \circ f) = m n$。若$f$是同胚，则得$\deg f \cdot \deg f^{-1} = \deg \mathrm{id} = 1$，所以$f$的度数为$1$或$-1$。

## 环面

::: corollary cor:fgrp-torus (环面的基本群) {lean="none: the proof needs the fundamental group of a product, which this library has not stated yet"}
设$x_0 = ((1, 0), (1, 0))$。则$\pi_1(T^2, x_0) \cong \mathbb{Z}^2$，环路$(\omega_m, \omega_n)$的类对应$(m, n)$。@ex:fgrp-torus-loops中的环路$a$与$b$给出生成元$(1, 0)$与$(0, 1)$。
:::

::: proof
由 G1，$T^2 \cong S^1 \times S^1$。对每个因子应用@prop:fgrp-product与@thm:fgrp-circle。
:::

这回答了@fig:fgrp-opening的问题。经线$a$不会收缩为一点，因为$[a] \ne 1$；在固定基点时，它也不会变形成纬线$b$，因为$[a] \ne [b]$。$x_0$处的环路与$a$路径同伦，当且仅当它的两个坐标的度数分别为$1$和$0$。

这个群是阿贝尔群，所以 $a \cdot b \simeq_p b \cdot a$。@fig:fgrp-torus-loops展示了一条路径同伦。设 $q \colon I^2 \to T^2$、$q(s, t) = (p(s), p(t))$为正方形的商映射。它把底边和顶边映到 $a$，把左边和右边映到 $b$。因此，$a \cdot b$是把 $q$ 作用在“沿底边再沿右边向上”这条路径上的结果；$b \cdot a$是把 $q$ 作用在“沿左边向上再沿顶边”这条路径上的结果。这两条路径在凸正方形中都从 $(0, 0)$ 到 $(1, 1)$，因此在正方形中路径同伦，而 $q$ 把这个同伦映到 $T^2$。

::: figure fig:fgrp-torus-loops {fig=g5-fgrp-torus-loops width=0.85}
环面上的关系 $a b = b a$。(a) 环面的正方形配上单词 $a b a^{-1} b^{-1}$，以及沿底边再沿右边向上的路径，即 $a \cdot b$。(b) 沿左边向上再沿顶边的路径，即 $b \cdot a$。(c) 两者之间的直线同伦的路径，它们扫过整个正方形并经过对角线。
:::

::: example ex:fgrp-solid-torus (实心环面)
实心环面是 $D^2 \times S^1$，即 @fig:fgrp-opening 的“甜甜圈”连同它的内部。由 @prop:fgrp-product、@ex:fgrp-convex和@thm:fgrp-circle，它在 $x_0 = ((1, 0), (1, 0))$ 处的群同构于 $\{ 0 \} \times \mathbb{Z} \cong \mathbb{Z}$。环面 $S^1 \times S^1$ 是它的边界，包含映射为 $i = j \times \mathrm{id}$，其中 $j \colon S^1 \to D^2$ 是包含映射。由于 $j_*$ 是平凡的，@prop:fgrp-product 的同构把 $i_*$ 变成从 $\mathbb{Z}^2$ 到 $\mathbb{Z}$ 的同态 $(m, n) \mapsto n$。因此，经线 $a$ 在实心环面中缩成一点，因为它围住圆盘 $D^2 \times \{ (1, 0) \}$；但经线 $b$ 不会缩成一点。环面上的环路在实心环面中缩成一点，当且仅当它的第二个坐标的次数为 $0$。由于 $i_*$ 不是单射，由 @sec:fgrp-functor 中关于收缩映射的评注可知，边界环面不是实心环面的收缩映射。
:::

::: example ex:fgrp-figure-eight (八字形图不是单连通的)
设$X = S^1 \vee S^1$为@def:spq-wedge中的八字形，楔点为$x_0$；设$a$和$b$是在$x_0$处分别绕第一个圆和第二个圆一圈的环路。设$r_1 \colon X \to S^1$为第一个圆上的恒等映射，视为 $S^1$（其中 $x_0 = (1, 0)$），并设为第二个圆上的常值映射 $x_0$。两个圆在$X$中都是闭集，且$r_1$在每个圆上连续，所以由@thm:tmap-pasting可知$r_1$连续。类似地定义$r_2$。从$\pi_1(X, x_0)$到$\mathbb{Z}^2$的同态$\gamma \mapsto ((r_1)_* \gamma, (r_2)_* \gamma)$把$[a]$映到$(1, 0)$，把$[b]$映到$(0, 1)$，所以它是满射。因此$\pi_1(X, x_0)$不是平凡群。它也不同构于$\mathbb{Z}$，因为循环群的像仍是循环群，而$\mathbb{Z}^2$不是循环群。由@thm:fgrp-homotopy-invariance可知，八字形与圆都不可收缩，但同伦型不同。因此，点、圆和八字形分属三个不同的类，而@ex:htpy-letters中的字母恰好分成三种同伦型。第三章表明$[a][b] \ne [b][a]$，所以这个同态不是单射。
:::

## 多边形回路

多边形环路由它在$\mathbb{R}^2$中的顶点$v_0, v_1, \dots, v_{m-1}$给出。它沿边从$v_k$走到$v_{k+1}$，其中$v_m = v_0$，每条边用时相同。我们假设没有边经过$0$。对于点$u = (u_1, u_2)$和$v = (v_1, v_2)$，令
$$ \sigma(u, v) = \operatorname{atan2}(u_1 v_2 - u_2 v_1, \ u_1 v_1 + u_2 v_2) \in (-\pi, \pi) , $$ {#eq:fgrp-step}
从$u$的方向到$v$的方向的有向角。这里$\operatorname{atan2}(y, x)$是点$(x, y)$在$(-\pi, \pi]$中的角。值$\pi$不会出现，因为那样$0$就会落在边上。

沿从$u$到$v$的边，移动点的角恰好改变$\sigma(u, v)$。若过$u$和$v$的直线不经过$0$，则该边位于一条过$0$的直线所界定的开半平面内。于是它的方向落在一个开半圆内，提升所移动的量就是从$u$到$v$的有向角，其绝对值小于$\pi$。若该直线经过$0$，则$u$和$v$方向相同，角度变化和$\sigma(u, v)$都为$0$。对各边相加得
$$ \deg = \frac{1}{2\pi} \sum_{k=0}^{m-1} \sigma(v_k, v_{k+1}) . $$ {#eq:fgrp-angle-sum}

::: algorithm alg:fgrp-winding (用角度步长求度数)
1. 输入：多边形环路的顶点$v_0, \dots, v_{m-1}$，没有边经过$0$
2. $S \leftarrow 0$
3. 对$k = 0, 1, \dots, m - 1$：$S \leftarrow S + \sigma(v_k, v_{k+1})$，其中$v_m = v_0$
4. 返回最接近$S / 2\pi$的整数
:::

函数`Steps`位于`examples/G5/winding/winding.go`中，实现了该算法。在浮点运算中，和$S$接近$2\pi$的倍数，第4步进行舍入。测试检查$S$与$2\pi \deg$之差是否小于$10^{-9}$。

第二种方法统计射线被穿越的次数。环路的一个提升从一个数 $\tilde{x}_0$ 走到$\tilde{x}_0 + \deg$，所以它向上经过整数的次数比向下多$\deg$。它经过整数，恰好发生在移动点穿过正$x$轴时；点逆时针穿过该轴时，算作向上。轴上的顶点算作在轴上方，这样每次经过都只计一次。

::: algorithm alg:fgrp-crossing (用带符号的穿越次数求度数)
1. 输入：多边形环路的顶点$v_0, \dots, v_{m-1}$，没有边经过$0$
2. $D \leftarrow 0$
3. 对每条从$u$到$v$的边：若$u_2 < 0 \le v_2$或$v_2 < 0 \le u_2$，令$x = u_1 - u_2 (v_1 - u_1) / (v_2 - u_2)$，即该边与$x$轴的交点
4. 若$x > 0$，当$u_2 < 0 \le v_2$时给$D$加$+1$，当$v_2 < 0 \le u_2$时加$-1$
5. 返回$D$
:::

同一文件中的函数`Crossings`实现了这一方法，`Signs`返回两个计数。两种方法的用时都与$m$成正比。第二种方法不用角度，也不用舍入，只用比较，以及每条边的一个乘积和一个商。

::: example ex:fgrp-pentagram (五角星)
取五个点 $(\cos \phi_k, \sin \phi_k)$，其中$\phi_k = \frac{\pi}{2} + \frac{4\pi}{5} k$（$k = 0, \dots, 4$），按这个顺序连接（@fig:fgrp-winding）。每一步转过的角为$\sigma = \frac{4\pi}{5}$，所以总和是$4\pi$，度数为$2$。正$x$轴被向上穿过两次，从未向下穿过，所以计数也是$2$。软件包的测试检查这些数值。它还检查绕过$0$的正方形（度数为$1$）、同一个正方形绕两圈（度数为$2$）以及不包含$0$的正方形（度数为$0$）。环路 $\omega_3$ 和 $\omega_{-2}$ 的多边形给出的度数为 $3$ 和 $-2$。在 $1000$ 个随机多边形上，两种方法结果一致。顶点在$0$时会报错；若环路在正轴上碰到后折回，则产生一次向上和一次向下的穿越，或一次也没有。
:::

::: figure fig:fgrp-winding {fig=g5-fgrp-winding width=0.6}
五角星作为绕原点的多边形环路。灰色弧线标出五次角度步长，每次$\frac{4\pi}{5}$，加起来是$4\pi$。沿正$x$轴的虚线射线被穿过两次，都是向上的。度数为$2$。
:::

这个计数与射线无关。平面的旋转会向移动点的角度加上一个常数，因此不会改变其度数，并且能将任意一条从$0$出发的射线转为正$x$轴。

::: example ex:fgrp-convex-polygon (凸多边形)
设$v_0, \dots, v_{m-1}$为凸多边形$Q$的顶点，按逆时针顺序列出。先设$0$在$Q$的内部。那么$0$在每条边的左侧，所以对每条从$u$到$v$的边都有$u_1 v_2 - u_2 v_1 > 0$，且每一步$\sigma(u, v)$都落在$(0, \pi)$内。从$0$出发的射线与$Q$的边界恰好交于一点。若它交于$b$和更远的点$b'$，那么$b'$和$0$附近小圆盘的凸包会包含$b$附近的一个圆盘。所以射线穿过环路一次，由于各步为正，是向上穿过，度数为$1$。现在设$0$在$Q$的外部，令$y$为$Q$中离$0$最近的点，这样的点存在，因为$Q$是紧的。对$k \in Q$和$t \in (0, 1]$，点$y + t (k - y)$在$Q$内，所以$|y + t (k - y)|^2 \ge |y|^2$。由此得到$2 y \cdot (k - y) + t |k - y|^2 \ge 0$，而当$t \to 0$时，有$y \cdot (k - y) \ge 0$。所以$Q$落在半平面$y \cdot x \ge |y|^2 > 0$内，从$0$出发、方向为$-y$的射线避开$Q$，度数为$0$。
:::

::: check chk:fgrp-circle
1. 求从$3$出发的环路$f(s) = (\cos 2\pi s^2, \sin 2\pi s^2)$的一个提升，并计算$\deg f$。
2. 设$f$是$S^1$中避开点$(-1, 0)$的环路。为什么$\deg f = 0$？
3. $\mathbb{Z}^2$中的哪个元素是$a \cdot b \cdot \bar{a}$在$\pi_1(T^2, x_0)$中的类？
4. @eq:fgrp-angle-sum对顶点为$(1, 0)$、$(0, 1)$和$(-1, -1)$的三角形给出什么结果？
5. 为何@alg:fgrp-crossing需要规定轴上的顶点算作在其上方？试以顶点为$(1, 0)$、$(0, 1)$、$(-1, 0)$和$(0, -1)$的正方形为例。
:::
