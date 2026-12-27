---
title: 覆盖映射与提升
---

本节命名这五个例子的性质，并对它证明第 2.5 节的提升定理。

## 覆盖映射

::: definition def:covr-covering (覆盖映射)
设 $p \colon \tilde{X} \to X$ 为映射。当 $p^{-1}(U)$ 是两两不交的开集 $V_\alpha$ 之并，且 $p$ 将每个 $V_\alpha$ 同胚地映到 $U$ 上时，开集 $U \subseteq X$ 被 $p$ **均匀覆盖**。集合 $V_\alpha$ 是 $U$ 上的片。当 $X$ 的每一点都有一个被均匀覆盖的开邻域时，映射 $p$ 是**覆盖映射**。此时，$\tilde{X}$ 连同映射 $p$ 是 $X$ 的**覆盖空间**。对 $x \in X$，集合 $p^{-1}(x)$ 是 $x$ 上的纤维。
:::

@fig:covr-evenly-covered 展示了一个被均匀覆盖的集合。被均匀覆盖集合的开子集也被均匀覆盖。我们不要求 $p$ 是满射，某点上的纤维可能为空。覆盖映射是局部同胚：每一点 $\tilde{x}$ 位于一个片 $V$ 中，且 $p$ 将 $V$ 同胚地映到一个开集上。因此 $p$ 是开映射，各纤维是 $\tilde{X}$ 的离散子空间。

::: figure fig:covr-evenly-covered {fig=g5-covr-evenly-covered width=0.8}
被均匀覆盖的集合。底空间 $X$ 在下方，其中有一个开集 $U$。在它上方，$p^{-1}(U)$ 是三个两两不交的开集 $V_1$、$V_2$、$V_3$ 之并，箭头表明 $p$ 将每一个都映到 $U$ 上。$U$ 的点 $x$ 在每个片中有一个原像。
:::

::: lemma lem:covr-sheets-constant (片数) {lean="none: this library has not stated it yet"}
设 $p \colon \tilde{X} \to X$ 是覆盖映射。纤维 $p^{-1}(x)$ 的点数作为 $x$ 的函数是局部常值的。若 $X$ 连通，则对所有 $x \in X$ 该数相同；若还有 $\tilde{X}$ 非空，则 $p$ 是满射。
:::

::: proof
设 $U$ 是被均匀覆盖的开集。$U$ 上的每个片与点 $x \in U$ 上的纤维恰好交于一点，且各片两两不交。因此对所有 $x \in U$，纤维的点数等于 $U$ 上的片数。于是，对每个基数 $\kappa$，纤维恰有 $\kappa$ 个点的那些 $x$ 构成的集合是开集。这些集合两两不交，并覆盖 $X$。若 $X$ 连通，则其中一个是 $X$（@prop:tcon-clopen）。若 $\tilde{X}$ 非空，则某个纤维非空，于是没有纤维为空。
:::

对连通的 $X$，这个数是 $p$ 的片数；当它是 $n$ 时，$p$ 是 $n$ 片覆盖。平凡覆盖 $X \times D \to X$，$(x, d) \mapsto x$，其中 $D$ 是离散空间，有 $|D|$ 片，且 $X$ 本身被均匀覆盖。每个同胚都是 $1$ 片覆盖映射。

@eq:fgrp-p 的映射 $p$ 限制在开区间 $(0, 3)$ 上，是到 $S^1$ 的局部同胚，但不是覆盖映射。$p(\frac12)$ 上的纤维有三个点 $\frac12$、$\frac32$、$\frac52$，而 $(1, 0)$ 上的纤维只有两个点 $1$、$2$。这与 @lem:covr-sheets-constant 矛盾。

## 提升

::: definition def:covr-lift (映射的提升)
设 $p \colon \tilde{X} \to X$ 是覆盖映射，设 $f \colon Y \to X$ 是映射。$f$ 的一个**提升**是满足 $p \circ \tilde{f} = f$ 的映射 $\tilde{f} \colon Y \to \tilde{X}$。
:::

::: proposition prop:covr-unique-lift (提升的唯一性)
设$p \colon \tilde{X} \to X$是覆盖映射，设$Y$是连通空间，设$\tilde{f}_1, \tilde{f}_2 \colon Y \to \tilde{X}$是同一映射$f \colon Y \to X$的两个提升。若$\tilde{f}_1$和$\tilde{f}_2$在一点处相等，则$\tilde{f}_1 = \tilde{f}_2$。
:::

::: proof
设 $A$ 是满足 $\tilde{f}_1(y) = \tilde{f}_2(y)$ 的点 $y \in Y$ 的集合。设 $y \in Y$，设 $U$ 是 $f(y)$ 的被均匀覆盖的邻域，并设 $V_1$ 和 $V_2$ 是 $U$ 上的片，分别包含 $\tilde{f}_1(y)$ 和 $\tilde{f}_2(y)$。集合 $N = \tilde{f}_1^{-1}(V_1) \cap \tilde{f}_2^{-1}(V_2)$ 是 $y$ 的开邻域。

若 $y \in A$，则 $V_1 = V_2$。对 $z \in N$，点 $\tilde{f}_1(z)$ 和 $\tilde{f}_2(z)$ 位于 $V_1$ 中，像同为 $f(z)$，而 $p$ 在 $V_1$ 上是单射，因此两点相等。于是 $N \subseteq A$。若 $y \notin A$，则 $V_1 \ne V_2$，因为 $p$ 在一个片上是单射，且两点的像相同。各片两两不交，所以对一切 $z \in N$ 有 $\tilde{f}_1(z) \ne \tilde{f}_2(z)$。于是 $N$ 与 $A$ 不交。所以 $A$ 既开又闭。它非空，而 $Y$ 连通，因此 $A = Y$。
:::

本节的主要定理是 @prop:fgrp-homotopy-lifting 的一般形式，证明相同。

::: theorem thm:covr-homotopy-lifting (同伦提升)
设$p \colon \tilde{X} \to X$是覆盖映射，$F \colon Y \times I \to X$是映射，$\tilde{f} \colon Y \to \tilde{X}$是$y \mapsto F(y, 0)$的提升。恰有一个$F$的提升$\tilde{F} \colon Y \times I \to \tilde{X}$，对所有$y \in Y$都有$\tilde{F}(y, 0) = \tilde{f}(y)$。
:::

::: proof
*一点附近的提升。* 固定$y_0 \in Y$。每个点$(y_0, t)$都有一个开邻域$N_t \times J_t$，其中$J_t$是$I$的开区间，且$F$把它映射到一个均匀覆盖集内。这些集合$J_t$覆盖紧区间$I$，所以其中有限个就能覆盖它，即对有限集$S$中的$t$成立。令$N$为这些集合$N_t$对$t \in S$的交。由@thm:cpt-lebesgue-number，存在点$0 = t_0 < t_1 < \dots < t_m = 1$，使得每个$[t_{i-1}, t_i]$都落在区间$J_t$（$t \in S$）中的某一个里。于是$F$把$N \times [t_{i-1}, t_i]$映射到均匀覆盖集$U_i$内。

我们依次对$i = 0, 1, \dots, m$在$N \times [0, t_i]$上定义$\tilde{F}$，并在每一步把$N$取得更小。当$i = 0$时，令$\tilde{F}(y, 0) = \tilde{f}(y)$。设$i \ge 1$，并设$\tilde{F}$是$F$在$N \times [0, t_{i-1}]$上的提升。令$V_i$为$U_i$上包含$\tilde{F}(y_0, t_{i-1})$的那一叶。映射$y \mapsto \tilde{F}(y, t_{i-1})$在$N$上连续，所以我们可以把$N$换成$y_0$的一个更小的开邻域，使该映射在这个邻域上取值于$V_i$。在$N \times [t_{i-1}, t_i]$上令
$$ \tilde{F}(y, t) = (p|_{V_i})^{-1} (F(y, t)) . $$ {#eq:covr-sheet-inverse}
在$t = t_{i-1}$处，两个定义都给出$V_i$中位于$F(y, t_{i-1})$上方的那个点，所以它们一致。这两部分在$N \times [0, t_i]$中是闭集，所以由@thm:tmap-pasting，$\tilde{F}$在那里连续。经过$m$步后，我们得到$y_0$的一个开邻域$N_{y_0}$，以及$F$在$N_{y_0} \times I$上的一个提升$\tilde{F}_{y_0}$，且$\tilde{F}_{y_0}(y, 0) = \tilde{f}(y)$。

*各线段上的唯一性。* 对每个$y$，路径$t \mapsto F(y, t)$在$X$中至多有一个从$\tilde{f}(y)$出发的提升，依据是@prop:covr-unique-lift，因为$I$是连通的。所以，$F$的两个提升若在$Y \times \{0\}$上一致，就在每条线段$\{y\} \times I$上一致。这就证明了$\tilde{F}$是唯一的。

*粘合。* 由各线段上的唯一性，提升$\tilde{F}_{y_0}$和$\tilde{F}_{y_1}$在$(N_{y_0} \cap N_{y_1}) \times I$上一致。所以它们在$Y \times I$上定义同一个函数$\tilde{F}$。这个函数连续，因为它在每个开集$N_{y_0} \times I$上连续，而这些开集覆盖了$Y \times I$。
:::

定理说，每个覆盖映射都具有**同伦提升性质**。当$Y$是一个点时，它给出路径的提升；当$Y = I$时，它给出路径同伦的提升。

::: corollary cor:covr-path-lifting (路径提升)
设$p \colon \tilde{X} \to X$是覆盖映射，设$f$是$X$中的一条路径，且设$\tilde{x} \in p^{-1}(f(0))$。恰有一个$f$的提升$\tilde{f}$满足$\tilde{f}(0) = \tilde{x}$。
:::

::: proof
将@thm:covr-homotopy-lifting应用于$Y$的一个点和$F(y, t) = f(t)$。
:::

这是**覆叠映射的路径提升性质**。

::: corollary cor:covr-path-homotopy (同伦路径的提升)
设$p \colon \tilde{X} \to X$是覆盖映射，设$f$和$g$是$X$中的路径，且$f \simeq g$模$\partial I$。设$\tilde{f}$和$\tilde{g}$是它们从同一点$\tilde{x}$出发的提升。则$\tilde{f}(1) = \tilde{g}(1)$，且$\tilde{f} \simeq \tilde{g}$模$\partial I$。
:::

::: proof
设$F \colon I \times I \to X$是模$\partial I$从$f$到$g$的同伦，满足$F(s, 0) = f(s)$和$F(s, 1) = g(s)$。由@thm:covr-homotopy-lifting（取$Y = I$），它具有一个提升$\tilde{F}$，满足$\tilde{F}(s, 0) = \tilde{f}(s)$。路径$t \mapsto \tilde{F}(0, t)$是点$f(0)$处常值路径的提升，且从$\tilde{x}$出发。点$\tilde{x}$处的常值路径也是这样的提升，所以由@prop:covr-unique-lift，对所有$t$都有$\tilde{F}(0, t) = \tilde{x}$。同样，对所有$t$都有$\tilde{F}(1, t) = \tilde{f}(1)$。路径$s \mapsto \tilde{F}(s, 1)$是$g$的提升，从$\tilde{x}$出发，所以它就是$\tilde{g}$。于是$\tilde{g}(1) = \tilde{F}(1, 1) = \tilde{f}(1)$，且$\tilde{F}$是模$\partial I$从$\tilde{f}$到$\tilde{g}$的同伦。
:::

## 对纤维的作用

从现在起，我们固定基点$x_0 \in X$，以及纤维$p^{-1}(x_0)$中的一点$\tilde{x}_0$。设$\tilde{x} \in p^{-1}(x_0)$，设$f$是$x_0$处的回路。我们定义
$$ \tilde{x} \cdot [f] = \tilde{f}(1) , \quad \text{where } \tilde{f} \text{ is the lift of } f \text{ with } \tilde{f}(0) = \tilde{x} . $$ {#eq:covr-fiber-action}
点$\tilde{f}(1)$位于$f(1) = x_0$上方。由@cor:covr-path-homotopy，它只依赖于类$[f]$。乘积$f \cdot g$从$\tilde{x}$的提升，等于先取$f$从$\tilde{x}$的提升，再接上$g$从$\tilde{x} \cdot [f]$的提升。所以$\tilde{x} \cdot ([f] [g]) = (\tilde{x} \cdot [f]) \cdot [g]$，且常值回路的作用是恒等。这是$\pi_1(X, x_0)$在纤维上的右作用，因为在$f \cdot g$中，回路$f$先走。对于圆周上的直线，$\tilde{x} \cdot [f] = \tilde{x} + \deg f$。

::: proposition prop:covr-injective (诱导映射是单射)
设$p \colon (\tilde{X}, \tilde{x}_0) \to (X, x_0)$是覆盖映射。则$p_* \colon \pi_1(\tilde{X}, \tilde{x}_0) \to \pi_1(X, x_0)$是单射。其像$H$由$x_0$处回路$f$的类$[f]$组成，条件是这些回路从$\tilde{x}_0$出发的提升也是回路。因此，$H$是作用@eq:covr-fiber-action下$\tilde{x}_0$的稳定子。
:::

::: proof
设$\tilde{f}$是$\tilde{x}_0$处的回路，且$p_* [\tilde{f}] = 1$。则$p \circ \tilde{f}$模$\partial I$同伦于$x_0$处的常值回路$c$。$p \circ \tilde{f}$从$\tilde{x}_0$出发的提升是$\tilde{f}$，而$c$从$\tilde{x}_0$出发的提升是常值回路。由@cor:covr-path-homotopy，二者模$\partial I$同伦，所以$[\tilde{f}] = 1$。

若$f$从$\tilde{x}_0$出发的提升$\tilde{f}$是回路，则$[f] = p_* [\tilde{f}]$属于$H$。反之，设$[f] = p_* [\tilde{g}]$，其中$\tilde{g}$是$\tilde{x}_0$处的回路。$p \circ \tilde{g}$从$\tilde{x}_0$出发的提升是$\tilde{g}$，它是回路。由于$f \simeq p \circ \tilde{g}$模$\partial I$，由@cor:covr-path-homotopy，$f$从$\tilde{x}_0$出发的提升终止于同一点$\tilde{x}_0$。
:::

::: proposition prop:covr-sheets (叶数) {lean="none: this library has not stated it yet"}
设$p \colon (\tilde{X}, \tilde{x}_0) \to (X, x_0)$是覆盖映射，其中$\tilde{X}$和$X$都道路连通，且设$H = p_* \pi_1(\tilde{X}, \tilde{x}_0)$。映射$H [f] \mapsto \tilde{x}_0 \cdot [f]$是$H$在$\pi_1(X, x_0)$中的右陪集之集到纤维$p^{-1}(x_0)$的双射。所以$p$的叶数是指数$[\pi_1(X, x_0) : H]$。
:::

::: proof
对$x_0$处的回路$f$和$g$，右作用规则给出：$\tilde{x}_0 \cdot [f] = \tilde{x}_0 \cdot [g]$当且仅当$\tilde{x}_0 \cdot [f] [g]^{-1} = \tilde{x}_0$。由@prop:covr-injective，这成立当且仅当$[f] [g]^{-1} \in H$，也就是当且仅当$H [f] = H [g]$。所以这个映射是良定义且单射的。设$\tilde{x} \in p^{-1}(x_0)$。由于$\tilde{X}$道路连通，存在从$\tilde{x}_0$到$\tilde{x}$的路径$\tilde{f}$。则$f = p \circ \tilde{f}$是$x_0$处的回路，它从$\tilde{x}_0$出发的提升是$\tilde{f}$，所以$\tilde{x}_0 \cdot [f] = \tilde{x}$。因此这个映射是满射。映射$g H \mapsto H g^{-1}$是左陪集到右陪集的双射，所以它们的个数就是@def:cos-index的指数。
:::

这是纤维上右作用的轨道-稳定子定理（@thm:act-orbit-stabilizer），该作用是传递的。

::: example ex:covr-sheets-examples (叶与子群)
对@ex:covr-power的幂映射$p_n(z) = z^n$，$p_n \circ \omega_1 = \omega_n$，所以$(p_n)_*$把$\pi_1(S^1) \cong \mathbb{Z}$的生成元$[\omega_1]$映为$[\omega_n] = n$（@thm:fgrp-circle）。因此$H = n \mathbb{Z}$，指数为$n$，且$p_n$有$n$叶。对于圆周上的直线，$\mathbb{R}$是可缩的，所以$H = 0$，且纤维$\mathbb{Z}$与$\pi_1(S^1)$一一对应。这个双射就是@def:fgrp-loop-degree的度数。

对于八字形上的树，$\Gamma$是它自己的极大树，所以由@thm:svk-graph-free，$\pi_1(\Gamma)$是平凡的，$H$也是平凡的。这个作用把顶点$1$映为顶点$1 \cdot [w] = w$，所以@prop:covr-sheets给出了$F_2$与顶点集之间的双射。
:::

子群$H$依赖于纤维中$\tilde{x}_0$的选择，但仅至共轭。

::: lemma lem:covr-conjugate (改变纤维中的点) {lean="none: this library has not stated it yet"}
设$p \colon \tilde{X} \to X$是覆盖映射，设$\tilde{x}_0, \tilde{x}_1 \in p^{-1}(x_0)$，且设$\tilde{x}_1 = \tilde{x}_0 \cdot [g]$。则
$$ p_* \pi_1(\tilde{X}, \tilde{x}_1) = [g]^{-1} \, p_* \pi_1(\tilde{X}, \tilde{x}_0) \, [g] . $$ {#eq:covr-conjugate}
若$\tilde{X}$是路径连通的，则纤维上各点$\tilde{x}$对应的子群$p_* \pi_1(\tilde{X}, \tilde{x})$构成$\pi_1(X, x_0)$的一个完整共轭类。
:::

::: proof
设$\tilde{g}$是$g$从$\tilde{x}_0$出发的提升，是一条到$\tilde{x}_1$的路径。由@thm:fgrp-basepoint，$\tilde{x}_1$处的每个回路类都可写成$\beta_{\tilde{g}} [\tilde{f}] = [\bar{\tilde{g}} \cdot \tilde{f} \cdot \tilde{g}]$，其中$\tilde{f}$是$\tilde{x}_0$处的回路。它在$p_*$下的像是$[g]^{-1} \, p_* [\tilde{f}] \, [g]$，这就证明了@eq:covr-conjugate。若$\tilde{X}$道路连通，则每个$[g]$都会出现：$\tilde{x}_0 \cdot [g]$是纤维中的某个点，且由@prop:covr-sheets的证明，纤维中每个点都具有这种形式。
:::

::: check chk:covr-lifting
1. 设$p \colon \tilde{X} \to X$是覆盖映射，设$A \subseteq X$是子空间。限制$p^{-1}(A) \to A$是覆盖映射吗？
2. 对映射$z \mapsto z^3$，计算$1 \cdot [\omega_1]$、$1 \cdot [\omega_2]$和$1 \cdot [\omega_3]$，使用作用@eq:covr-fiber-action。
3. 用@prop:covr-sheets证明：若覆盖映射$p \colon \tilde{X} \to X$的两个空间都道路连通，且$X$单连通，则该覆盖映射只有一叶。
:::
