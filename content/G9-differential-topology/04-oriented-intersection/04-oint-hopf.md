---
title: 霍普夫关于次数的定理
---

同伦的两个到$S^n$的映射次数相同。霍普夫在 1927 年证明 converse 也成立，即一个整数就决定同伦类[@hopf1927c]。证明的思路容易说明：把一个映射的零点迁到一个球内，让它们在球内抵消。

## 移动的点

::: lemma lem:oint-move-points (移动的点) {lean="none: Mathlib has no such statement for manifolds"}
设$N$为一个无边界的维数为$n \geq 1$的连通流形。设$x_1, \dots, x_r$为$N$中的不同点，$y_1, \dots, y_r$为$N$中的不同点。设$n \geq 2$或$r = 1$。则存在一个紧集$K \subseteq N$和光滑映射$\Phi \colon [0, 1] \times N \to N$、$\phi_t = \Phi(t, \cdot)$，使得

1. 每一个$\phi_t$都是微分同胚，$\phi_0$是恒等映射，且$\phi_t(x) = x$对所有$t$和所有$x \notin K$成立；
2. $\phi_1(x_i) = y_i$对于$i = 1, \dots, r$。
:::

::: proof
一点。称$x$与$y$相关，如果存在一个族使得$\phi_1(x) = y$成立。两个族$\phi_t$与$\psi_t$具有复合$\psi_t \circ \phi_t$。族$\phi_t^{-1}$在$(t, x)$处光滑，由$(t, x) \mapsto (t, \phi_t(x))$的逆函数定理可知。因此，该关系是等价关系。@lem:pou-homogeneity的证明表明，对于每个接近$x = \mathbf{0}$的点$\mathbf{v}$，在某一坐标图中，存在一族$\phi_t(\mathbf{x}) = \mathbf{x} + t\beta(\mathbf{x})\mathbf{v}$及其一个截断函数$\beta$。这些是微分同胚，它们在紧集外恒为恒等映射，且满足$\phi_1(\mathbf{0}) = \mathbf{v}$。因此，每一类是开集。由于$N$连通，故只有一个等价类。

若干点，$n \geq 2$。我们将它们一个接一个地移动。假设找到一个族，其最后的映射将$x_j$映射到$y_j$，对应于$j < i$，令$x'$为$x_i$的像。集合$N' = N \setminus \{y_1, \dots, y_{i-1}\}$包含$x'$和$y_i$，并通过@prop:trnv-complement相连，因为点的余维数为$n \geq 2$。因此，在$N'$上存在一个族，将$x'$映射到$y_i$。该族在$N'$的紧致子集外恒为恒等映射。因此，它通过恒等映射延拓至$N$，并保持$y_1, \dots, y_{i-1}$不变。将这两个族复合。
:::

第 1 部分中的族是紧支集同痕。在$1$维时，该引理对两个点不成立：与恒等映射同痕的$\mathbb{R}$的微分同胚保持点的顺序。

## 定理

若$W$是$n + 1$维紧致定向流形，则$\partial W$可能有多个连通分支。映射$\partial W \to S^n$的次数是数$I(f, \{y\})$，故它是各分支上次数之和。

::: theorem thm:oint-hopf-degree (霍普夫定理) {lean="none: Mathlib has no degree of maps between manifolds"}
设 $n \geq 1$。

1. 设$W$是$n + 1$维、带边界的紧致连通定向流形。连续映射$f \colon \partial W \to S^n$能延拓为连续映射$W \to S^n$，当且仅当$\deg f = 0$。
2. 设$M$是$n$维、无边界的紧致连通定向流形。两个连续映射$f_0, f_1 \colon M \to S^n$同伦，当且仅当$\deg f_0 = \deg f_1$。
3. 对于第2部分中的$M$，每一个整数都是映射$M \to S^n$的度。
:::

这就是**霍普夫次数定理**。若$f$可延拓，则由@thm:oint-boundary得$\deg f = 0$。第 1 部分余下内容分两步。第 1 步是球的情形，对$n$归纳。@fig:oint-hopf展示了两步在$n = 1$时的思路。

::: figure fig:oint-hopf {fig=g9-oint-hopf width=1}
(a) 映射到平面的一个映射的四个零点移动到一个球内。它们的符号之和为$0$。(b) 球上的映射$f$，每个符号各有一个零点。在圆上，它的方向度为$0$。(c) 一个无零点、在圆上取相同值的映射$g$。在球内，我们把$f$替换为$g$。
:::

::: proof (第1步。度为$0$的映射$f \colon S^n \to S^n$可延拓到$D^{n+1}$。)
由@prop:htpy-nullhomotopic-extends可知，$f$同伦于一个常值映射。

*情形$n = 1$。* 设$S^1$为$\mathbb{C}$中的单位圆。存在连续映射$g \colon \mathbb{R} \to \mathbb{R}$，满足$f(e^{is}) = e^{i g(s)}$，且对某个整数$d$有$g(s + 2\pi) = g(s) + 2\pi d$。映射$e^{i((1 - t) g(s) + t d s)}$是从$f$到$z \mapsto z^d$的同伦。当$d \neq 0$时，该映射在$1$上有$|d|$个点，每个点的符号为$d$，因此对每个$d$有$\deg f = d$。若$d = 0$，则$z \mapsto z^d$是常值映射。

*从$n - 1$到$n$的一步，其中$n \geq 2$。* 由@thm:trnv-whitney-approximation，可取$f$为光滑的。由@thm:pou-sard，它有两个不同的正则值$a$和$b$。若$f$不取到$a$，则$f$是到可缩空间$S^n \setminus \{a\}$的映射，于是结论成立。否则$f^{-1}(a)$和$f^{-1}(b)$是有限集，且$U = S^n \setminus f^{-1}(b)$连通（@prop:trnv-complement）。在$U$的一个坐标卡中选取一个闭球$B$。由@lem:oint-move-points，存在支集紧含于$U$的一族$\phi_t$，使得$\phi_1$把$f^{-1}(a)$的各个点映入$B$的内部。映射$f \circ \phi_1^{-1}$同伦于$f$。所以可假设$f^{-1}(a)$位于$B$的内部，且$f(B)$不包含$b$。

将$S^n \setminus \{b\}$与$\mathbb{R}^n$通过一个保持定向的微分同胚联系起来，该微分同胚将$a$映射到$\mathbf{0}$。因此，$f|_B$是一个$F \colon B \to \mathbb{R}^n$映射。它的零点是$f^{-1}(a)$上的点，而$\det dF$在这些点处的符号之和为$\deg f = 0$。由@lem:oint-direction可知，映射$F/|F| \colon \partial B \to S^{n-1}$的度为$0$。由情形$n - 1$可知，它可延拓为一个映射$u \colon B \to S^{n-1}$。设$c \colon B \to (0, \infty)$在$\partial B$上连续且满足$c = |F|$。则$g = cu$无零点，且在$\partial B$上$g = F$。同伦$(1 - t)F + tg$在$\mathbb{R}^n$中是$\partial B$上的常值。因此，$f$同伦于在$B$上为$g$、在$B$之外为$f$的映射。该映射避开$a$，故同伦于一个常值映射。
:::

::: proof (步骤2. 度为$0$的映射$f \colon \partial W \to S^n$可延拓至$W$)
*带零点的延拓。* 把$f$看作到$\mathbb{R}^{n+1}$的映射。由蒂策定理（@thm:ury-tietze），它逐坐标延拓为连续映射$F \colon W \to \mathbb{R}^{n+1}$。由@prop:pou-cutoff可知，存在光滑映射$\rho \colon W \to [0, 1]$，使得当$|F| \leq 5/8$时$1$成立，当$|F| \geq 3/4$时$0$成立。由@thm:trnv-whitney-approximation和@thm:pou-sard可知，存在光滑映射$G \colon W \to \mathbb{R}^{n+1}$，满足$|G - F| < 1/4$，且$\mathbf{0}$是它的正则值。令$F_1 = F + \rho (G - F)$。在$\partial W$上有$|F| = 1$，所以$F_1 = f$。当$|F| \geq 5/8$时有$|F_1| > 3/8$。当$|F| < 5/8$时有$F_1 = G$。所以$F_1$只有有限个零点，且全在$W \setminus \partial W$内。若没有零点，则$F_1/|F_1|$就是所需的延拓。

*合为一个球。* 流形$W \setminus \partial W$是连通的。事实上，$\partial W$中每一点在$W$中都有小邻域，这些邻域在$\partial W$外的部分是连通的，所以若$W \setminus \partial W$能分成两个开部分，也会给出$W$的一个分解。它的维数是$n + 1 \geq 2$。由@lem:oint-move-points可知，存在$W$的微分同胚$\phi$，它在$\partial W$附近是恒等映射，并$F_1$的所有零点移入某个坐标图内的闭球$B$的内部。令$F_2 = F_1 \circ \phi^{-1}$，$u = F_2/|F_2|$。映射$u$定义在$W$上去掉$B$的内部，该流形的有向边界是$\partial W - \partial B$。由@thm:oint-boundary，$\deg u|_{\partial B} = \deg f = 0$。由第1步，映射$u|_{\partial B}$延拓到$B$。它在$B$外等于$u$，因此合起来是$f$到$W$的延拓。
:::

::: proof (第二部分和第三部分)
令$W = [0, 1] \times M$，令$f$为$f_0$上的$\{0\} \times M$，$\{1\} \times M$上的$f_1$。从$f_0$到$f_1$的同伦就是$f$到$W$的延拓。由于$\partial W = \{1\} \times M - \{0\} \times M$，有$\deg f = \deg f_1 - \deg f_0$。所以第2部分就是第1部分应用于这个$W$。

第3部分中，令$q = (\mathbf{0}, 1) \in S^n$，令$B \subset \mathbb{R}^n$为闭单位球。存在光滑映射$c \colon B \to S^n$，形式为
$$ c(\mathbf{x}) = \Bigl( \sin(\pi s(|\mathbf{x}|)) \, \frac{\mathbf{x}}{|\mathbf{x}|}, \; -\cos(\pi s(|\mathbf{x}|)) \Bigr) , $$ {#eq:oint-collapse}
其中在$0$附近$s(r) = r$，在$[0, 3/4)$上$s' > 0$，在$[3/4, 1]$上$s = 1$。它在$\partial B$附近等于$q$，并把半径为$3/4$的开球微分同胚地映到$S^n \setminus \{q\}$上。必要时对$B$作一次反射，使其行列式具有我们想要的符号。对$d \neq 0$，在$M$的正的坐标卡中取$|d|$个互不相交的闭球。设$f$在每个球上是这样的映射$c$，其$d$具有指定符号，并在球外令$f = q$。则$f$光滑，且每个$y \neq q$都是正则值，具有$|d|$个同号的原像。故$\deg f = d$。对$d = 0$，取常值映射。
:::

::: example ex:oint-torus-sphere (一个球体无法看见的地图)
设$f \colon T^2 \to S^2$是第3部分中带有$d = 1$的映射。设$\alpha \colon S^k \to T^2$连续，且$k \geq 1$。对于$k = 1$，映射$f \circ \alpha$同伦于一个常值映射，因为$\pi_1(S^2)$是平凡的。对于$k \geq 2$，映射$\alpha$可提升到平面上，而平面是可收缩的。因此，对于每个从球面出发的映射$\alpha$，$f \circ \alpha$同伦于一个常值映射。但$\deg f = 1$，所以$f$不与常值映射同伦。由定理可知，映射$T^2 \to S^2$的同伦类恰好是整数。
:::

*我们在哪里用了定向？* 设$M$紧致、连通、无边界，但不可定向。那么整数就不复存在，*两个映射$M \to S^n$同伦，当且仅当它们的度数模$2$相同*。一个方向是@thm:pou-mod2-degree。另一个方向的想法如下。令$W = [0, 1] \times M$（$n \geq 1$），重复第2步。由同一计数模$2$，现在$F_1$的零点个数为偶数。一个零点沿路径移入$B$时，带着由$B$的定向给出的符号。沿一个反转定向的环路引导这条路径，它就带着相反的符号进入。所以我们可安排一半的符号为$+1$。和为$0$，证明照常进行。

::: check chk:oint-hopf
1. $S^3$的对径映射与恒等映射同伦吗？$S^2$的呢？
2. 设$W$是一个有两个洞的圆盘。给出一个映射$\partial W \to S^1$，它在任何连通分支上都不恒定，并可延拓至$W$。
3. 归纳法中哪里用到了$n - 1 \geq 1$？
:::
