---
title: 答案与解法
---

## 自我检测

::: answer chk:covr-examples
1. 满足$z^3 = -1$的点$z$是$e^{\pi i / 3}$、$-1$和$e^{5 \pi i / 3}$。从$1$出发的$\omega_2$的提升是$s \mapsto e^{4 \pi i s / 3}$。它终止于$e^{4 \pi i / 3} \ne 1$，所以不是环。
2. 提升是$s \mapsto (3 s, -s)$，它终止于$(3, -1)$。
3. $a b b^{-1} a b$的路径沿$b$走再返回，因此它的终点与$a a b$的终点相同。约化后的词是$a^2 b$。
:::

::: answer chk:covr-lifting
1. 是的。设$U \subseteq X$被均匀覆叠，有$V_\alpha$层，则$U \cap A$在$A$中是开的，它在$p^{-1}(A)$中的原像是不交集合$V_\alpha \cap p^{-1}(A)$的并，这些集合在$p^{-1}(A)$中是开的。映射$p$把其中每个集合同胚地映到$U \cap A$上。
2. $1$上的纤维是$\{ 1, \zeta, \zeta^2 \}$，其中$\zeta = e^{2 \pi i / 3}$。$\omega_n$从$1$出发的提升是$s \mapsto e^{2 \pi i n s / 3}$，所以$1 \cdot [\omega_1] = \zeta$、$1 \cdot [\omega_2] = \zeta^2$、$1 \cdot [\omega_3] = 1$。
3. 群$\pi_1(X, x_0)$是平凡群，所以$H$是整个群，指数为$1$。因此每个纤维只有一个点。于是$p$是双射，而且它既开又连续，所以是同胚。
:::

::: answer chk:covr-criterion
1. 设$f$的次数为$d$。取定$z \mapsto z^4$后，从纤维中每一点出发都有提升，当且仅当$d \mathbb{Z} \subseteq 4 \mathbb{Z}$，因为$\pi_1(S^1)$是阿贝尔群，并且由@lem:covr-conjugate知纤维每一点处的子群都是$4 \mathbb{Z}$。因此，这样的映射恰好是次数能被$4$整除的映射。设$g$是满足$g(1) = 1$的提升，则$i g$是满足$i$在$1$处取值的提升。
2. $f_*$的像是$(2, 3)$生成的子群，它不是平凡群，所以$f$不能提升到$\mathbb{R}^2$，后者的子群是$0$。常值映射提升为常值映射。
3. 空间$S^1 \times \{ 0, 1 \}$不连通，而圆周是连通的。同胚保持连通性，所以这两个覆叠空间不同构。
:::

::: answer chk:covr-deck
1. 类$(2, -1)$是从$(0, 0)$出发的提升的终点为$(2, -1)$的环的类。所以$\varphi_g$是平移$(x, y) \mapsto (x + 2, y - 1)$。
2. 否：每个元素都固定点$0$，所以作用在$\mathbb{R}$上不是自由的。它作用在$(0, \infty)$上是覆叠空间作用：当$x > 0$时，区间$V = (x / \sqrt{2}, x \sqrt{2})$及其像$2^n V$互不相交。轨道空间是圆周。
3. 该环从$(1, 0)$出发的提升是$S^3$中的路径$t \mapsto (e^{2 \pi i t / m}, 0)$，它终止于$(\zeta, 0) = 1 \cdot (1, 0)$。所以这个环给出元素$1 \in \mathbb{Z}/m$。
:::

::: answer chk:covr-classification
1. 这个空间的每条路径连通分支要么是线段，要么是曲线，且两者都是可缩的。一个闭合路径位于某个路径连通分支中，因此每个闭合路径是平凡同伦的，该空间是半局部单连通的。在线段上的点处，该空间不满足局部路径连通性。
2. 群$\mathbb{Z}/6$是阿贝尔群，它在阶为$1$、$2$、$3$和$6$时各有一个子群。所以有四个覆叠空间，分别有$6$、$3$、$2$和$1$层：$S^3$、$L(2, 1) = \mathbb{R}P^3$、$L(3, 1)$以及$L(6, 1)$本身。
3. 图中，$6 \mathbb{Z}$位于$0$与$2 \mathbb{Z}$之间。它的覆叠空间是带有映射$z \mapsto z^6$的圆周，它到$2 \mathbb{Z}$的覆叠空间的映射是$z \mapsto z^3$，因为$(z^3)^2 = z^6$。
:::

::: answer chk:covr-graphs
1. 顶点是$1$、$2$和$3$。标为$a$的箭头沿$1 \to 2 \to 3 \to 1$走，标为$b$的箭头沿$1 \to 2$和$2 \to 1$走，还从$3$指向自身。从$1$出发的$a b a$路径是$1 \to 2 \to 1 \to 2$。它终止于$2$，所以$a b a$不在该子群中。
2. 花瓣图的基点是$0$，花瓣$0 \to 1 \to 0$标有$a$和$b$，花瓣$0 \to 2 \to 0$标有$b$和$a$。在$0$处，标为$a$的箭头一条出发、一条终止；在$b$处也是如此，其余两个顶点各有一条箭头进入、一条箭头离开。所以这个图已经折叠。词$a^2$从$0$走到$1$，然后在$1$处没有标为$a$的箭头出发。所以$a^2 \notin H$，由@prop:covr-folding知指数是无限的。
3. $t_4 = 3! \cdot s_4 = 6 \cdot 71 = 426$.
:::

::: answer chk:covr-link-g4
1. 不是。环的类是穿越次数模$2$，而五是奇数，所以这个环给出阶为$2$的元素。
2. 用$\theta = \pi$，这些点是$\pm (\cos \frac{\pi}{2} + \sin \frac{\pi}{2} \, \mathbf{n}) = \pm \mathbf{n}$。
:::

## 练习题

::: solution exr:covr-square-map
$U = S^1 \setminus \{ -w \}$的原像是$S^1$去掉$-w$的两个平方根$\pm i v$，其中$v^2 = w$。它是两个开半圆之并：绕$v$的$V_1$和绕$-v$的$V_2$。记$w = e^{i \alpha}$，其中$v = e^{i \alpha / 2}$。$U$中的每一点都对应$\theta \in (-\pi, \pi)$中的某个$e^{i (\alpha + \theta)}$。$p_2$在$V_1$上的逆是$e^{i (\alpha + \theta)} \mapsto e^{i (\alpha + \theta) / 2}$，在$V_2$上的逆则是它的负值。两者都连续，所以$U$被均匀覆叠。$\omega_1$从$1$出发的提升是$s \mapsto e^{\pi i s}$，它终止于$-1$，所以不是环。$\omega_2$的提升是$s \mapsto e^{2 \pi i s}$，是一个环。
:::

::: solution exr:covr-deck-line
由于 $p \circ \varphi = p$，我们有 $p(\varphi(x)) = p(x)$，因此 $\varphi(x) - x \in \mathbb{Z}$。映射 $x \mapsto \varphi(x) - x$是把连通空间 $\mathbb{R}$ 映入离散空间 $\mathbb{Z}$ 的连续映射，所以它是常值映射 $n$，且 $\varphi(x) = x + n$。反过来，每个整数平移都是覆叠变换，且复合时整数相加。因此 $\operatorname{Deck}(\mathbb{R}) \cong \mathbb{Z}$。以 $(1, 0)$ 为基点、次数为 $n$ 的闭路 $f$ 有一个从 $0$ 出发的提升，该提升终止于 $n$，因此 $0 \cdot [f] = n$，且 $\varphi_f$ 是把 $0$ 映到 $n$ 的覆叠变换，即平移 $n$。
:::

::: solution exr:covr-torus-six
若 $(x, y)$ 与 $(x', y')$ 相差 $(m, n) \in \mathbb{Z}^2$，则 $(2 x, 3 y)$ 与 $(2 x', 3 y')$ 相差 $(2 m, 3 n)$，所以 $f$ 定义良好。$(0, 0)$ 的原像中的纤维是由满足 $i \in \{ 0, 1 \}$ 且 $j \in \{ 0, 1, 2 \}$ 的 $(i / 2, j / 3)$ 的所属类构成的集合，共六个点。设 $q \colon \mathbb{R}^2 \to T^2$ 为商映射，$g(x, y) = (2 x, 3 y)$。设 $Q = (a, a + \frac12) \times (b, b + \frac13)$。则 $g(Q)$ 是开的单位正方形，$q$ 在其上是单射，所以 $U = q(g(Q))$ 是开的，且 $f$ 把 $q(Q)$ 同胚映到 $U$ 上。$U$ 的原像是六个两两不交的集合 $q(Q + (i / 2, j / 3))$ 之并，且 $f$ 把其中每一个都同胚映到 $U$ 上。这些集合 $U$ 覆盖 $T^2$。因此 $f$ 是一个覆叠映射，有 $6$ 个片。闭路 $s \mapsto q(s, 0)$ 映为 $s \mapsto q(2 s, 0)$，所以 $f_*(1, 0) = (2, 0)$，同理 $f_*(0, 1) = (0, 3)$。像 $2 \mathbb{Z} \times 3 \mathbb{Z}$ 在 $\mathbb{Z}^2$ 中的指数为 $6$，正如 @prop:covr-sheets 所要求的那样。
:::

::: solution exr:covr-lean-line
数学库证明，对于每个使子群 $c \mathbb{Z}$ 离散的周期 $c$，商映射 $\mathbb{R} \to \mathbb{R} / c \mathbb{Z}$ 都是覆叠映射。证明遵循 @thm:covr-orbit；当 $c = 1$ 时，Lean 自动找到“$\mathbb{Z}$ 离散”这一实例。

```lean
import Mathlib.Topology.Covering.AddCircle
import Mathlib.Topology.Instances.AddCircle.Real

example : IsCoveringMap ((↑) : ℝ → AddCircle (1 : ℝ)) :=
  AddCircle.isCoveringMap_coe 1
```
:::

::: solution exr:covr-simply-connected-trivial
空间 $\tilde{X}$ 是局部路径连通的，所以它的路径分支是开集（@thm:tcon-open-path-connected），也是闭集。设 $C$ 是一个路径分支。对路径连通且均匀被覆的开集 $U$，$U$ 之上的每个片都路径连通，所以它或者含于 $C$ 内，或者与 $C$ 不相交。因此限制映射 $p|_C \colon C \to X$ 是覆叠映射，以 $C$ 中的片为它的片。由 @prop:covr-sheets 知，它有 $[\pi_1(X) : p_* \pi_1(C)] = 1$ 个片，因为 $\pi_1(X)$ 是平凡的。所以 $p|_C$ 是双射，又连续又开，因而是同胚。设 $D$ 是全体路径分支构成的集合，赋以离散拓扑。映射 $X \times D \to \tilde{X}$，即 $(x, C) \mapsto (p|_C)^{-1}(x)$，是同胚，并与到 $X$ 的映射相容。
:::

::: solution exr:covr-rpn-torus
空间 $\mathbb{R}P^n$ 是路径连通且局部路径连通的，$\pi_1(\mathbb{R}P^n)$ 的阶为 $2$（@cor:covr-rpn）。到 $\mathbb{Z}^2$ 的同态把阶为 $2$ 的元素映为满足 $2 v = 0$ 的元素 $v$，因此 $v = 0$。由 @thm:covr-lifting-criterion，映射 $f \colon \mathbb{R}P^n \to T^2$ 可提升到 $\tilde{f} \colon \mathbb{R}P^n \to \mathbb{R}^2$，且 $(y, t) \mapsto q((1 - t) \tilde{f}(y))$ 同伦于常值映射，其中 $q \colon \mathbb{R}^2 \to T^2$。第二部分中，设 $\ell \colon S^1 \to \mathbb{R}P^2$ 为半圆的像：$\ell(e^{2 \pi i s}) = p(\cos \pi s, \sin \pi s, 0)$，其中 $p \colon S^2 \to \mathbb{R}P^2$。它定义良好，因为 $s = 0$ 与 $s = 1$ 对应一对相反的点。设 $g = \ell \circ \mathrm{pr}_1 \colon S^1 \times S^1 \to \mathbb{R}P^2$。闭路 $s \mapsto (e^{2 \pi i s}, 1)$ 映为 @cor:covr-rpn 的闭路，后者生成 $\mathbb{Z}/2$。所以 $g_*$ 不平凡。若 $g$ 同伦于常值映射 $c$，则由 @thm:fgrp-homotopy-invariance 的第 1 部分可得 $c_* = \beta_h \circ g_*$。这里 $c_*$ 平凡，而 $\beta_h$ 是同构，于是 $g_*$ 将平凡。所以 $g$ 不是零伦的。
:::

::: solution exr:covr-seven-covers
$S_3$ 的传递子群是 $A_3$ 或 $S_3$。设 $c = (1\ 2\ 3)$。生成 $A_3$ 的序对，是 $\{ 1, c, c^2 \}$ 中除 $(1, 1)$ 之外的八个元素对。用对换作共轭交换 $c$ 与 $c^2$，所以它们构成四个类：$(c, 1)$、$(1, c)$、$(c, c)$ 和 $(c, c^2)$。覆叠空间对应类的子群，就是它那 $3$ 个顶点处的子群，其个数是 $3$ 除以便群群的阶。顶点的置换恰好当它与 $\sigma$ 和 $\tau$ 都交换时才与箭头交换。对这四个覆叠空间，阶为 $3$ 的群 $A_3$ 与这对元素交换，所以它们是正规的，每个类含一个子群。生成 $S_3$ 的序对有 $26 - 8 = 18$ 个，因为 $t_3 = 2! \cdot 13 = 26$。群 $S_3$ 通过共轭自由地作用于它们，因为其中心平凡，所以它们构成 $3$ 个类，每类含 $6$ 个序对。代表分别为：$((1\ 2), (2\ 3))$ 这样的两个不同对换；$((1\ 2), c)$ 这样的一个对换与一个 $3$-轮换；以及 $(c, (1\ 2))$ 这样的一个 $3$-轮换与一个对换。这三者都不正规，因为只有恒等元与生成 $S_3$ 的序对交换。所以这些覆叠的覆叠群是平凡的，每个这样的类含 $3$ 个子群。总数为 $4 \cdot 1 + 3 \cdot 3 = 13$。
:::

::: solution exr:covr-lens-higher
若 $k \cdot z = z$ 且 $z_j \ne 0$，则 $\zeta^{k r_j} = 1$，所以 $m$ 整除 $k r_j$，从而 $k$。因此作用是自由的，由 @lem:covr-finite-free 它是覆叠空间作用。$n \ge 2$ 时，球面 $S^{2 n - 1}$ 单连通（@prop:fgrp-sphere），所以由 @thm:covr-orbit 得到群 $\mathbb{Z}/m$。阶为 $m$ 的循环群对 $m$ 的每个因子 $d$ 恰有一个子群，且该群是阿贝尔群。由 @thm:covr-classification，对 $m$ 的每个正因子，同构意义下恰有一个路径连通的覆叠空间。
:::

::: solution exr:covr-torus-klein
由 @ex:covr-klein 的公式，$a^m b^{2 k} (x, y) = (x + m, y + 2 k)$。这些映射构成子群 $G_0 = \{ a^m b^n : n \text{ even} \}$，它是同态 $G \to \mathbb{Z}/2$（$a^m b^n \mapsto n \bmod 2$）的核。所以 $G_0$ 是 $2$ 阶的正规子群。轨道空间 $\mathbb{R}^2 / G_0$ 是 $\mathbb{R}^2$ 对由 $(1, 0)$ 与 $(0, 2)$ 张成的格取的商，是一个环面。群 $G / G_0 \cong \mathbb{Z}/2$ 通过由 $b$ 诱导的映射作用于这个环面，该映射为 $(x, y) \mapsto (-x, y + 1)$；它没有不动点，因为它把 $y$ 变为 $1 \bmod 2$。由 @lem:covr-finite-free 和 @thm:covr-orbit，商 $T^2 \to T^2 / (\mathbb{Z}/2) = \mathbb{R}^2 / G$ 是 $2$ 层覆叠映射。它的子群是 $G_0 = \langle a, b^2 \rangle$ 在 $\pi_1(K) \cong G$ 中对应的子群。
:::

::: solution exr:covr-sheets-divide
设 $x \in X$。由于 $p = p' \circ r$，纤维 $p^{-1}(x)$ 是各纤维 $r^{-1}(x')$（$x' \in p'^{-1}(x)$）的不交并。每个都不空，因为 $r$ 是满射，所以 $p'^{-1}(x)$ 至多有 $n$ 个点，且 $m$ 有限。空间 $\tilde{X}'$ 连通，因此 $r$ 的每个纤维的点数都相同，为 $k$（@lem:covr-sheets-constant）。于是 $n = m k$，且 $r$ 有 $n / m$ 个层。对 $p(z) = z^6$ 与 $p'(z) = z^2$，映射 $r$ 满足 $r(z)^2 = z^6$，所以 $r(z) / z^3$ 是从 $S^1$ 到 $\{ 1, -1 \}$ 的连续映射。圆周连通，所以这个映射是常值映射，从而 $r(z) = z^3$ 或 $r(z) = -z^3$。两者都有 $3 = 6 / 2$ 个层。
:::

::: solution exr:covr-warsaw
1. 这段弧把曲线的端点 $(1, \sin 1)$ 连到线段，所以每一点都有一条通往 $(0, -1)$ 的路径，因而 $Y$ 是路径连通的。设 $(0, y)$ 为线段上的一点。以它为中心的小圆盘与 $Y$ 的交，是曲线的一些片段，它们在圆盘内不与线段相连。所以 $Y$ 在那里不是局部路径连通的。
2. 设 $h$ 是 $Y$ 中的闭路。闭正弦曲线中没有从曲线延伸到线段的路径，所以 $h$ 只在 $(1, \sin 1)$ 处进入和离开曲线。$h$ 每次到达曲线且抵达 $x < \frac12$，所走的距离至少为 $\frac12$，所以由一致连续性，这样的次数有限。每次访问在曲线上的像都紧。于是对某个 $\varepsilon > 0$，点 $h$ 位于线段、弧以及曲线中满足 $x \ge \varepsilon$ 的部分的并 $A$ 内。这个集合同胚于闭区间，所以 $h$ 在 $A$ 中零伦，从而在 $Y$ 中零伦。
3. 把线段收缩成一个点 $z_0$。商空间是一条简单闭曲线，所以商映射是映射 $f \colon Y \to S^1$。因为 $\pi_1(Y)$ 平凡，@eq:covr-criterion 成立。假设 $f$ 存在提升 $\tilde{f}$。它把连通的线段映入 $z_0$ 上的离散纤维，所以在该线段上取常值 $c$。令 $\gamma \colon [0, 1) \to Y$ 从 $(0, -1)$ 出发，沿弧前进，再沿曲线中满足 $x \to 0$ 的部分前进。那么 $f \circ \gamma$ 绕圆周一圈并趋于 $z_0$，所以 $\tilde{f} \circ \gamma$ 趋于 $c + 1$ 或 $c - 1$。但 $\gamma$ 会靠近线段上的每一点，而在那些点上 $\tilde{f}$ 接近 $c$，矛盾。证明中的连续性一步失败，因为线段上的点没有小的路径连通邻域。
:::

::: solution exr:covr-orbit-plane
设$(x, y) \ne 0$，并设$x \ne 0$。满足$|u|$介于$|x| / \sqrt{2}$与$|x| \sqrt{2}$之间的点$(u, v)$构成的集合$V$是开集，而$n \cdot V$是满足$|u|$介于$2^n |x| / \sqrt{2}$与$2^n |x| \sqrt{2}$之间的点的集合。这两个集合不相交。对于$y \ne 0$的情形，只需把$v$换成与它相应的量，结论相同。因此，这个作用是覆盖空间作用。轨道$(1, 0)$的每个邻域都包含点$(1, \delta)$的像，其中$\delta$很小。取$\delta = 2^{-k}$。当$k$很大时，点$-k \cdot (1, \delta) = (2^{-k}, 1)$靠近$(0, 1)$。因此，$(1, 0)$的像的每个邻域都与$(0, 1)$的像的每个邻域相交，$Y / \mathbb{Z}$不是豪斯多夫空间。去掉$0$的平面是道路连通的，也是局部道路连通的，所以由@thm:covr-orbit可得$\pi_1(Y / \mathbb{Z}) / q_* \pi_1(Y) \cong \mathbb{Z}$。
:::

::: solution exr:covr-earring-bouquet
花束是一个图，且图上每一点都有可缩的开邻域，所以$B$是半局部单连通的。设$m_n$为第$n$个圆上与顶点相对的点。集合$\{ m_n \}$与每条闭边至多交于一点，所以它的每个子集都是闭集，且它是一个无限的闭离散子集。紧空间没有这样的子集，所以$B$不是紧的。映射$B \to W$在每个圆上连续，所以在$B$上连续，而且是双射。耳环是平面上闭的有界子集，所以是紧的。若存在同胚，就会使$B$成为紧空间，因此该映射不是同胚。此外，由@prop:covr-hawaiian可知，$W$不是半局部单连通的。
:::

::: solution exr:covr-rank-covers
对$X$的每条边$e$及映射$\chi_e \colon I \to X$，在$e$的起点之上的$n$个点$\tilde{v}$记作一点，则路径$\chi_e$从$\tilde{v}$出发有一个提升（@cor:covr-path-lifting）。这$n E$个提升在两个端点间的开区间上是单射，彼此不相交，且由提升的唯一性，它们各自内部覆盖了$p^{-1}$条开边。图$\tilde{X}$的顶点是位于$X$的顶点之上的$n V$个点。由$p$是局部同胚且$X$具有这一性质，$\tilde{X}$中的集合是开集，当且仅当它在每条提升边上的原像是开集。因此$\tilde{X}$是有$n V$个顶点和$n E$条边的图，由@cor:svk-graph-rank可知它的群的秩为$n E - n V + 1 = n (E - V) + 1$。秩为$r$的自由群是$\pi_1$某个有$E - V = r - 1$个顶点的图的群，因此由@thm:covr-classification可知，指数为$n$的子群的秩为$n (r - 1) + 1$。对$F_3$，秩为$2 n + 1$时有$n \ge 1$，所以可能的秩是奇数$s \ge 3$。
:::

::: solution exr:covr-hall-general
1. 计算$(n!)^k$个$k$阶排列的$\{ 1, \dots, n \}$元组，按$1$的轨道分类，共$j$个点，如@prop:covr-hall-count：$(n!)^k = \sum_{j = 1}^{n} \binom{n - 1}{j - 1} t_j ((n - j)!)^k$，其中$t_j = (j - 1)! \, s_j(F_k)$表示传递元组的个数。除以$(n - 1)!$。对$k = 1$，递推式为$n = \sum_{j = 1}^{n} s_j(F_1)$，因此由归纳法得$s_n(F_1) = 1$，即子群$n \mathbb{Z}$。
2. 由第1部分可知，$s_j(F_k) \le j (j!)^{k - 1}$。所以第1部分的和至多为$\sum_{j = 1}^{n - 1} j \, ((n - j)! \, j!)^{k - 1}$。除以$n (n!)^{k - 1}$。对$k \ge 2$，$j$对应的项变为$(j / n) \binom{n}{j}^{-(k - 1)} \le \binom{n}{j}^{-1}$。$j = 1$和$j = n - 1$对应的项给出$2 / n$，其余$n - 3$项每项至多为$\binom{n}{2}^{-1} = 2 / (n (n - 1))$。所以该和除以$n (n!)^{k - 1}$的商趋于$0$，结论得证。
:::

::: solution exr:covr-stallings-howson
1. 如果两个标号为$x$的箭头从$(u, v)$出发，它们的第一个坐标是$\Gamma_H$中从$u$出发、标号为$x$的箭头，所以它们相等；同理，第二个坐标也相等。终点处同样如此。因此$\Gamma$是折叠的。折叠图$\Gamma$中从基对出发的一条路径，是一对具有相同字的路，分别落在两个图中。由@prop:covr-folding可知，一个约化字恰好读作$\Gamma$中的闭合路径，当且仅当它属于$H$且属于$J$。
2. 设$\Gamma_0$是$\Gamma$中含有基对的那个分支，它是一个有限连通图。由第1部分可知，它的闭路径所读出的元素构成的集合为$H \cap J$。到花束的映射在$\pi_1$上诱导单射，因为约化闭路径读出的约化词不是$1$。所以$H \cap J \cong \pi_1(\Gamma_0)$，而由@cor:svk-graph-rank可知它是有限秩的自由群。
3. 在$V$个顶点的有限折叠图$\Gamma_H$中，标号为$x$的箭头在顶点的一个子集上给出单射，并可以扩充为顶点的一个置换。补齐每个标号缺失的箭头。由@prop:covr-schreier的证明可知，新图$\Gamma'$是覆盖图，所以其子群$H'$的指数为$V$。$\Gamma_H$的极大树包含全部$V$个顶点，所以也是$\Gamma'$的极大树。由@thm:svk-graph-free可知，$H'$是以$\Gamma_H$的树外边和新边为自由生成元的自由群，而$H$以第一组边为自由生成元。所以$H$是$H'$的自由因子。
:::

::: solution exr:covr-hall-compute
该程序对$n = 1, \dots, 10$给出$s_n = 1$、$3$、$13$、$71$、$461$、$3447$、$29093$、$273343$、$2829325$、$31998903$，对$n \le 5$给出$t_n = 1, 3, 26, 426, 11064$和$c_n = 1, 3, 7, 26, 97$。乘积$(n - 1)! \, s_n$与$t_n$一致。每个共轭类至少含一个子群，所以$c_n \le s_n$。对$n = 2$，三个子群都是正规的，且$c_2 = s_2 = 3$。对$n = 3$，@exr:covr-seven-covers的共轭类中有$1, 1, 1, 1, 3, 3, 3$个子群。对$n = 4$，$26$个共轭类中有$71$个子群。
:::

::: solution exr:covr-fold-compute
$\langle a^2, b^2, a b \rangle$的折叠图有$2$个顶点，$a$和$b$都交换这两个顶点，所以指数为$2$。它是偶长词构成的子群，且$a b a b$属于它。子群$\langle a b a^{-1}, b \rangle$折叠成一个有$2$个顶点的图，其中没有标号为$a$的箭头从第二个顶点出发，所以指数是无穷。词$a b a b$不读作闭路径，所以它不在这个子群中。子群$\langle a^3, b, a b a^{-1}, a^2 b a^{-2} \rangle$折叠成一个有$3$个顶点的覆盖图：由标号为$a$的箭头组成的三角形，每个顶点上还有一个标号为$b$的环。它的指数是$3$，它是那些$a$的指数和能被$3$整除的词组成的集合。词$a b a b$在$a$中的指数和为$2$，所以它不在其中。
:::
