---
title: 展开
---

本节收集了更多与第二章圆上直线类似的映射。每个映射都把空间展开成一个更简单的空间，圈则变成路径。

## 五幅图画

下面每个例子都是一个到空间 $X$ 上的满射 $p \colon \tilde{X} \to X$，具有如下性质：每个 $X$ 中的点都有一个开邻域 $U$，其原像 $p^{-1}(U)$ 是不相交开集的不交并，并且 $p$ 把其中每个开集同胚地映到 $U$ 上。第 4.2 节给出了这个性质的名称。

::: example ex:covr-line-circle (圆上的直线)
映射 $p \colon \mathbb{R} \to S^1$ 是第一个例子，它来自 @eq:fgrp-p。对于开弧 $U_+ = S^1 \setminus \{ (-1, 0) \}$，原像是区间 $(k - \frac12, k + \frac12)$（$k \in \mathbb{Z}$）的并，而 @prop:fgrp-homotopy-lifting 的证明给出了 $p$ 在每个区间上的逆。开弧 $U_-$ 同理。每个 $S^1$ 中的点的原像都是一份 $\mathbb{Z}$，因此 $p$ 有无穷多层。@fig:covr-opening 把这条直线画成螺旋线，并标出了 $x_0 = (1, 0)$ 上方的点。
:::

::: example ex:covr-power (圆上的幂映射)
设 $n \ge 1$，并把圆看作单位复数。映射 $p_n \colon S^1 \to S^1$，$p_n(z) = z^n$，把圆 $n$ 次绕到自身上（@fig:covr-zn）。设 $U$ 是去掉一点 $w$ 的圆。它的原像是去掉 $n$ 个点 $z$ 的圆，这些点满足 $z^n = w$；这个原像是 $n$ 条开弧的不交并，且 $p_n$ 把每条弧同胚地映到 $U$ 上。每个点有 $n$ 个原像。@sec:fgrp-examples 中的圈 $\omega_1$ 提升为路径 $s \mapsto e^{2\pi i s / n}$，它只绕圆的 $1/n$ 走一圈。圈 $\omega_n$ 提升为圈 $\omega_1$。
:::

::: figure fig:covr-zn {fig=g5-covr-zn width=0.8}
映射 $z \mapsto z^3$ 作为覆叠。(a) 把圆画成一条绕基圆三圈的螺旋，位于基圆上方。点 $1$ 上方的三个点是 $1$、$\zeta$ 和 $\zeta^2$，其中 $\zeta = e^{2 \pi i / 3}$，而弧 $U$ 上方的开弧用粗线画出。(b) 从上方看上面那个圆上的同一个映射：圆的每三分之一都绕基圆一圈。
:::

::: example ex:covr-plane-torus (环面上的平面)
设 $q \colon \mathbb{R}^2 \to T^2 = S^1 \times S^1$ 为 $q(x, y) = (p(x), p(y))$。两个点有相同的像，当且仅当它们相差格$\mathbb{Z}^2$中的一个向量。设 $U$ 是边长为 $1$ 的开正方形的像，例如 $(x_1 - \frac12, x_1 + \frac12) \times (y_1 - \frac12, y_1 + \frac12)$。它的原像是该正方形平移 $\mathbb{Z}^2$ 所得的各平移之并，这些平移两两不交，且 $q$ 将每个平移同胚地映到 $U$ 上。以 $q(0, 0)$ 为基点的环提升为一条从 $(0, 0)$ 到某个格点 $(m, n)$ 的路径，而由 @cor:fgrp-torus，它在 $\pi_1(T^2) \cong \mathbb{Z}^2$ 中的类是 $(m, n)$（@fig:covr-torus-plane）。
:::

::: figure fig:covr-torus-plane {fig=g5-covr-torus-plane width=0.9}
环面上方的平面。（a）带格 $\mathbb{Z}^2$ 和边长为 $1$ 的正方形的平面。粗路径是环面中一个环从 $(0, 0)$ 出发的提升，终点是格点 $(2, 1)$。（b）同一个环画在 @fig:fgrp-torus-loops 的正方形上，表示环面上的这个环。它从角点出发并回到该角点，途中穿过竖直边一次，所以正方形把它切成两段。
:::

::: example ex:covr-sphere-projective (射影平面上方的球面)
设 $n \ge 1$。射影空间 $\mathbb{R}P^n$ 是 $S^n$ 在群 $\{ 1, -1 \}$ 作用下的轨道空间，该作用为 $x \mapsto -x$（@sec:spq-groups）。设 $p \colon S^n \to \mathbb{R}P^n$ 为商映射，并设 $x \in S^n$。开集 $V = \{ y \in S^n : y \cdot x > 0 \}$ 是一个半球，$-V$ 是相对的半球，与 $V$ 不交。集合 $U = p(V)$ 是开集，因为 $p$ 是开集（@prop:spq-orbit-open），并且 $p^{-1}(U) = V \cup (-V)$。在 $V$ 上，映射 $p$ 是单射、连续且为开映射，因此是到 $U$ 上的同胚；在 $-V$ 上也是如此。$\mathbb{R}P^n$ 的每一点有两个原像，构成一对对径点（@fig:covr-sphere-rp2）。当 $n = 1$ 时，$\mathbb{R}P^1$ 是一个圆，$p$ 是映射 $z \mapsto z^2$、即 @ex:covr-power。
:::

::: figure fig:covr-sphere-rp2 {fig=g5-covr-sphere-rp2 width=0.85}
射影平面上方的球面。（a）球面 $S^2$ 上有三对对径点，每一对由一条穿过中心的虚线段连接。每一对是 $\mathbb{R}P^2$ 的一个点。北极附近的小帽 $V$ 和相对的帽 $-V$ 涂有阴影，$p$ 将两者各自同胚地映到 $\mathbb{R}P^2$ 的同一个开集上。（b）从北极到南极的半大圆。它是 $S^2$ 中的一条路径，它在 $\mathbb{R}P^2$ 中的像是不能提升为环的环。
:::

::: example ex:covr-tree (8字形上方的树)
设 $\Gamma$ 为 $F_2$ 的凯莱图，$S^1 \vee S^1$ 为 @ex:svk-figure-eight 的 8 字形，其环路 $a$ 和 $b$ 以 $x_0$ 为基点。映射 $p \colon \Gamma \to S^1 \vee S^1$（见 @sec:svk-graphs）将每个顶点映到 $x_0$，将每条标号为 $a$ 的边绕圆 $a$ 走一圈，将每条标号为 $b$ 的边绕圆 $b$ 走一圈。设 $U$ 为 $S^1 \vee S^1$ 中沿圆周与 $x_0$ 的距离小于 $\frac12$ 的点构成的开集，即 $x_0$ 的开星。它是一个十字形，有四条臂。它的原像是 $\Gamma$ 各顶点的开星之并；这些开星是两两不交的十字，且 $p$ 将每一个同胚地映到 $U$ 上。由 $a$ 和 $b$ 组成的词提升为从 $1$ 出发、读出该词的走；该走是闭的，当且仅当该词约化为 $1$（@fig:covr-tree）。
:::

::: figure fig:covr-tree {fig=g5-covr-tree width=0.95}
8字形上方的树。（a）$F_2$ 的凯莱图 $\Gamma$，深度为 $4$，水平边标为 $a$，竖直边标为 $b$。从 $1$ 出发的粗走读出词 $a b a^{-1} b^{-1}$，终点是顶点 $a b a^{-1} b^{-1}$，而不是 $1$。（b）8 字形，其环路 $a$ 和 $b$ 以 $x_0$ 为基点，开星 $U$（即 $x_0$ 的开星）用粗线画出：它是 8 字形去掉与 $x_0$ 相对的两个点。
:::

## 轨道空间

在每个例子中，一个群作用于一个空间，$p$ 是到轨道空间上的映射。回顾 G1：当群 $G$ 通过同胚作用于空间 $Y$ 时，轨道空间 $Y / G$ 是轨道构成的集合，赋予商拓扑（@def:spq-orbit-space）。

- 群 $\mathbb{Z}$ 通过 $n \cdot x = x + n$ 作用于 $\mathbb{R}$，而 $\mathbb{R} / \mathbb{Z}$ 是一个圆（@ex:spq-r-mod-z）。
- 群 $\mathbb{Z}^2$ 通过平移作用于 $\mathbb{R}^2$，而 $\mathbb{R}^2 / \mathbb{Z}^2$ 是环面。
- 群 $\{ 1, -1 \}$ 作用于 $S^n$，而 $S^n / \{ \pm 1 \}$ 是 $\mathbb{R}P^n$。

幂映射$z \mapsto z^n$是单位根的$n$次单位根作用的轨道映射，其作用方式为乘法。树是$F_2$的轨道映射，其在$\Gamma$上通过左乘作用（@sec:covr-deck）。

每一点$y$都有一个邻域$V$，其像$g V$两两不相交，例如平面上边长为$1$的开正方形。这些像$g V$则是覆盖$p(V)$的分支。

::: check chk:covr-examples
1. 列出 $-1$ 在映射 $z \mapsto z^3$ 下的三个原像，以及环 $\omega_2$ 在此映射下从 $1$ 出发的提升。这个提升是环吗？
2. 在 @ex:covr-plane-torus 中，求环面中环 $s \mapsto (\omega_3(s), \omega_{-1}(s))$ 从 $(0, 0)$ 出发的提升的终点。
3. 在 @ex:covr-tree 的树中，哪个约化词对应的走终止于走 $a b b^{-1} a b$ 所到达的顶点？
:::
