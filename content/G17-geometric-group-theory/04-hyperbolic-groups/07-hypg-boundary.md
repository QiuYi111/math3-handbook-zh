---
title: 边界
---

在圆盘模型中，从$0$出发的每条半径都终止于单位圆上的一点，而单位圆不属于$\mathbb{H}^2$。每个双曲空间都有这样的边界。本节中，$X$是恰当$\delta$-双曲空间，例如双曲群的凯莱图。

两条测地射线$c, c'$在$X$中等价，当且仅当距离$d(c(t), c'(t))$、$t \geq 0$有界。

::: definition def:hypg-boundary (边界)
**格罗莫夫边界**$\partial X$是$X$中测地射线的等价类的集合。对双曲群$G$，$\partial G$是其凯莱图的边界。
:::

::: lemma lem:hypg-rays (射线与类)
1. 设$c, c'$是射线，且对所有$t \geq 0$，$c(t)$与$c'$的像的距离都不超过$K$。那么对所有$t$，都有$d(c(t), c'(t)) \leq 2K + d(c(0), c'(0))$，因此$c$与$c'$等价。
2. 设$c$是一条射线，$o \in X$。存在一条从$o$出发、与$c$等价的射线，它所经过的每一点与$c$的距离都不超过$\delta + d(o, c(0)) + 1$。
3. 若$c$与$c'$等价，且$c(0) = c'(0)$，则对所有$t$，都有$d(c(t), c'(t)) \leq 4\delta$。
:::

::: proof
1. 设 $d(c(t), c'(s)) \leq K$。则 $|s - t| \leq K + d(c(0), c'(0))$，且 $d(c(t), c'(t)) \leq K + |s - t|$。

2. 设$c_n$是从$o$到$c(n)$的测地线。在三角形$o, c(0), c(n)$中，$c_n$上每一点与$c$的距离都不超过$\delta + d(o, c(0))$。由@lem:hypg-limit，$c_n$的一个子列收敛到一条从$o$出发的射线。现在用第1部分。

3. 由$o = c(0)$得$(c(n) \mid c'(n))_o = n - \frac12 d(c(n), c'(n)) \to \infty$。使用@lem:hypg-product的第2部分。
:::

## 拓扑

固定一个点 $o \in X$。设 $\mathcal{R}_o$为从 $o$出发的所有射线组成的集合，配备度量 $\sum_{n \geq 1} 2^{-n} \min\bigl( 1, \max_{t \leq n} d(c(t), c'(t)) \bigr)$。其收敛性是指在紧集上的均匀收敛，且由 @lem:hypg-limit可知它是紧致的。根据上一引理的第2部分，从 $\pi \colon \mathcal{R}_o \to \partial X$到类的映射是满射的。我们给 $\partial X$赋予商拓扑。

::: proposition prop:hypg-boundary-compact (边界是紧致且可度量的)
1. 在此拓扑下，$\partial X$是紧致且可度量的。
2. 设$c_n$和$c$是从$o$出发的属于$\xi_n$和$\xi$类的射线。则$\xi_n \to \xi$成立当且仅当存在一个数$K$，使得对每个$t \geq 0$，当$n$充分大时，都有$d(c_n(t), c(t)) \leq K$成立。
:::

::: proof
1. 作为紧致空间$\partial X$的像，它是紧致的。由@lem:hypg-rays的第3部分，$\mathcal{R}_o \times \mathcal{R}_o$中所有等价射线对组成的集合$E$由$d(c(t), c'(t)) \leq 4\delta$对所有$t$决定。所以$E$是闭的、紧致的。

映射$\pi$是闭的。如果$F \subseteq \mathcal{R}_o$是闭的，则$\pi^{-1}(\pi(F))$是紧集$E \cap (F \times \mathcal{R}_o)$的投影，因此是闭的。所以对于每个开集$U \subseteq \mathcal{R}_o$，集合$U^* = \{ \xi : \pi^{-1}(\xi) \subseteq U \}$是开的，因为它的补集是$\pi(\mathcal{R}_o \setminus U)$。

两个不同的类在$\mathcal{R}_o$中是两个不相交的紧致集，因此它们有不交的开邻域$U_1$和$U_2$，并且$U_1^*$和$U_2^*$把$\partial X$中的这两个点分开。所以$\partial X$是紧致豪斯多夫空间，从而是正则的。设$\mathcal{B}$是$\mathcal{R}_o$的可数基。由$\mathcal{B}$中元素的有限并$U$构成的集合$U^*$，是$\partial X$的可数基。为说明这一点，设$W$是$\xi$的开邻域。$\mathcal{B}$中落在$\pi^{-1}(W)$里的有限个元素覆盖紧致集$\pi^{-1}(\xi)$。它们的并记为$U$，有$\xi \in U^* \subseteq W$。由@thm:metz-urysohn，$\partial X$是可度量的。

2. 假设$\xi_n \to \xi$，但条件对$K = 4\delta + 1$不成立。则存在$t$和一个子列，满足$d(c_n(t), c(t)) > 4\delta + 1$；该子列的一部分收敛到一条射线$c'$。由$\pi$的连续性，$c'$的类是$\xi$，但$d(c'(t), c(t)) \geq 4\delta + 1$。这与@lem:hypg-rays矛盾。现设条件成立。$c_n$的每个子列都有一部分收敛到一条射线$c'$。则对所有$t$都有$d(c'(t), c(t)) \leq K$，所以$c'$属于类$\xi$，沿该部分有$\xi_n \to \xi$。因此$\xi_n \to \xi$。
:::

::: theorem thm:hypg-boundary-map (拟等距映射与边界)
设$f \colon X \to Y$是恰当双曲测地空间之间的拟等距映射。对$X$中的每条射线$c$，$Y$中都有一条射线与$f \circ c$的距离有界，且它的类只依赖于$c$的类。得到的映射$\partial f \colon \partial X \to \partial Y$，对$X$和$Y$中基点的任意选取，都是同胚。特别地，$\partial X$的拓扑不依赖于$o$。
:::

::: proof
设$o \in X$和$o' \in Y$是基点。对从$o$出发的射线$c$，映射$f \circ c$是拟测地线。由@cor:hypg-rays，存在一条从$f(o)$出发、接近它的射线；由@lem:hypg-rays，也存在一条从$o'$出发这样的射线。于是存在常数$K_1$，它与$c$无关，以及一条从$o'$出发的射线$c^f$，使得$c^f$上每一点与$f \circ c$上某点的距离都不超过$K_1$，反过来也如此。若$c_1$与$c_2$等价，则$f \circ c_1$与$f \circ c_2$的距离有界，所以由@lem:hypg-rays的第1部分，$c_1^f$与$c_2^f$等价。故$\partial f$是良定义的，且不依赖于$c^f$的选取。

*连续性。* 设 $\xi_n \to \xi$ 具有来自 $o$ 的射线 $c_n, c$，且设 $K$ 如 @prop:hypg-boundary-compact 中所述。设 $s \geq 0$。则 $c^f(s)$ 与某个 $f(c(t))$ 的距离在 $K_1$ 之内。对于所有充分大的 $n$，该点与 $f(c_n(t))$ 的距离在 $LK + C$ 之内，而后者与某个 $c^f_n(s')$ 的距离在 $K_1$ 之内。因此 $d(c^f(s), c^f_n(s')) \leq K_2 = 2K_1 + LK + C$。两条射线都始于 $o'$，因此 $|s - s'| \leq K_2$ 和 $d(c^f(s), c_n^f(s)) \leq 2K_2$。由同一命题 $\partial f(\xi_n) \to \partial f(\xi)$。

*逆*. 根据定义$\partial(f' \circ f) = \partial f' \circ \partial f$，且当$f \colon X \to X$与单位元的距离有界时，$\partial f$是单位元。因此，$f$的准逆给出了$\partial f$的连续逆。对于具有两个基点的$f = \mathrm{id}_X$，我们得到最后的结论。
:::

所以$\partial G$与有限生成集无关，准等距的双曲群具有同胚的边界。通过左乘，$G$在$\partial G$上作用为同胚。

## 两个边界

::: example ex:hypg-boundaries (圆与康托尔集)
1. *双曲平面。* 在圆盘模型中，从$0$出发的射线就是半径。两条夹角为$\gamma \neq 0$的半径满足$\cosh d(c(t), c'(t)) = 1 + \sinh^2 t \, (1 - \cos\gamma)$（由@eq:qiso-cosine），而这个区域无界。因此，方向给出了从圆$S^1$到$\partial\mathbb{H}^2$的双射。它是连续的，所以是同胚（@thm:tcpt-homeomorphism）。由@thm:qiso-octagon，对$g \geq 2$有$\partial\pi_1(M_g) \cong S^1$。
2. *自由群。* 设$F_n$是秩为$n \geq 2$的自由群。树中从$1$出发的射线是无限约化词，由@lem:hypg-rays的第3部分取$\delta = 0$可知，不同的射线不等价。若两个词有很长的共同前缀，则称它们彼此接近。当$n = 2$时，用$00, 01, 10, 11$编码四种可能的首字母，用$0, 10, 11$编码紧接的三种可能字母。$\{0, 1\}^{\mathbb{N}}$中的每个序列都能以唯一一种方式解码。它是紧豪斯多夫空间之间的连续双射，因此$\partial F_2 \cong \{0, 1\}^{\mathbb{N}}$，而它就是康托尔集（@thm:tych-cantor-cube，@fig:hypg-boundary）。当$n > 2$时，使用位数正确的编码$0, 10, 110, \dots, 1 \cdots 10, 1 \cdots 11$。
:::

::: figure fig:hypg-boundary {fig=g17-hypg-boundary width=1.0}
(a) $F_2$的凯莱树。从$1$出发的射线终止于边界上的一点。(b) 首字母分别为$1$、$2$、$3$和$4$个字母的词所对应的边界部分，画成区间。对任意字母数都保留下来的点构成一个康托尔集。
:::

::: corollary cor:hypg-surface-not-free (曲面群不是虚自由群。)
当$g \geq 2$时，群$\pi_1(M_g)$没有有限指数的自由子群。
:::

::: proof
设$F$是这样的子群。它是有限生成的，并与$\pi_1(M_g)$准等距（@prop:qiso-first），因此它有有限秩$n$，而且$\partial F$同胚于一个圆。但$\partial F$在$n = 0$时没有点，在$n = 1$时有两个点，在$n \geq 2$时是康托尔集，不连通。
:::

::: check chk:hypg-boundary
1. 一个有界空间的边界是什么？$\mathbb{Z} \times \mathbb{Z}/2$的边界是什么？
2. 在$\mathbb{R}^2$中，取来自$0$的射线模有界距离。这个集合是什么？@prop:qiso-spiral的螺旋是一条准测地线。哪一个关于@cor:hypg-rays的陈述对其不成立？
3. 在时刻$t$，无限词$ababab\cdots$和$abbbbb\cdots$相距多远？
:::
