---
title: 同伦不变性
---

基本群在同伦下不变（@thm:fgrp-homotopy-invariance）。同调也有同样的性质。它是计算奇异同调的主要工具，不必列出奇异单形。证明把棱柱切成单形，并把同伦化为链同伦。

## 棱柱

设$F \colon X \times I \to Y$是从$f$到$g$的同伦，因此$F(x, 0) = f(x)$和$F(x, 1) = g(x)$成立。一个奇异单纯形$\sigma \colon \Delta^n \to X$给出映射$F \circ (\sigma \times \mathrm{id}) \colon \Delta^n \times I \to Y$。它的底是$f \circ \sigma$，顶是$g \circ \sigma$。棱柱$\Delta^n \times I$不是单纯形，但它是由$n + 1$个维度为$n + 1$的单纯形（@fig:shom-prism）组成的并集。

令$v_i = (e_i, 0)$和$w_i = (e_i, 1)$是$\mathbb{R}^{n+1} \times \mathbb{R}$中底面和顶面的顶点。对$0 \le i \le n$，仿射映射$[v_0, \ldots, v_i, w_i, \ldots, w_n] \colon \Delta^{n+1} \to \Delta^n \times I$沿位于$e_i$上方的竖直棱从底面升到顶面。因为棱柱是凸的，它的像落在棱柱内。

::: figure fig:shom-prism {fig=g5-shom-prism width=0.9}
棱柱$\Delta^1 \times I$和$\Delta^2 \times I$被剖分成单形。左边是两个三角形$[v_0, w_0, w_1]$和$[v_0, v_1, w_1]$。右边是三个四面体$[v_0, w_0, w_1, w_2]$、$[v_0, v_1, w_1, w_2]$和$[v_0, v_1, v_2, w_2]$，每个都在棱柱的单独副本中着色。
:::

::: proposition prop:shom-prism (棱柱算子) {lean="none: Mathlib has the chain homotopy of a homotopy, but not its formula by the prism operator"}
设$F \colon X \times I \to Y$是从$f$到$g$的同伦。对奇异单纯形$\sigma \colon \Delta^n \to X$定义
$$ P \sigma = \sum_{i=0}^{n} (-1)^i \, F \circ (\sigma \times \mathrm{id}) \circ [v_0, \ldots, v_i, w_i, \ldots, w_n] , $$ {#eq:shom-prism}
并由线性性将 $P$ 延拓至链。则 $P \colon C_n(X) \to C_{n+1}(Y)$ 满足
$$ \partial P + P \partial = g_\sharp - f_\sharp . $$
所以$P$是从$f_\sharp$到$g_\sharp$的链同伦。
:::

::: proof
固定 $\sigma$，写出奇异单纯形 $F \circ (\sigma \times \mathrm{id}) \circ [u_0, \ldots, u_k]$的表达式 $[u_0, \ldots, u_k]$。单纯形 $[v_0, \ldots, v_i, w_i, \ldots, w_n]$有 $n + 2$个顶点。去掉 $v_j$与 $j \le i$得到面编号 $j$，去掉 $w_j$与 $j \ge i$得到面编号 $j + 1$。所以
$$ \partial P \sigma = \sum_{j \le i} (-1)^{i+j} [v_0, \ldots, \hat{v}_j, \ldots, v_i, w_i, \ldots, w_n] + \sum_{j \ge i} (-1)^{i+j+1} [v_0, \ldots, v_i, w_i, \ldots, \hat{w}_j, \ldots, w_n] . $$
先取含有$j = i$的项。第一个和式给出$[v_0, \ldots, v_{i-1}, w_i, \ldots, w_n]$，符号为$+1$，第二个和式给出$[v_0, \ldots, v_i, w_{i+1}, \ldots, w_n]$，符号为$-1$。第一个和式中索引为$i \ge 1$的项与第二个和式中索引为$i - 1$的项相消。剩下两项：$[w_0, \ldots, w_n] = g \circ \sigma$对应$i = 0$，$-[v_0, \ldots, v_n] = -f \circ \sigma$对应$i = n$。

现在计算$P \partial \sigma = \sum_j (-1)^j P(\sigma \circ \delta_j)$。映射$\delta_j \times \mathrm{id}$把$\Delta^{n-1} \times I$的顶点送到$\Delta^n \times I$中除$v_j$和$w_j$以外的顶点。所以$P(\sigma \circ \delta_j)$是对$k$求和：当$k < j$时$(-1)^k$乘$[v_0, \ldots, v_k, w_k, \ldots, \hat{w}_j, \ldots, w_n]$，当$k \ge j$时乘$[v_0, \ldots, \hat{v}_j, \ldots, v_{k+1}, w_{k+1}, \ldots, w_n]$。在第一种情况下$i = k$，在第二种情况下$i = k + 1$，
$$ P \partial \sigma = \sum_{i < j} (-1)^{i+j} [v_0, \ldots, v_i, w_i, \ldots, \hat{w}_j, \ldots, w_n] + \sum_{j < i} (-1)^{i+j-1} [v_0, \ldots, \hat{v}_j, \ldots, v_i, w_i, \ldots, w_n] . $$
这些正是$\partial P \sigma$中满足$j \ne i$的项，每一项符号相反。所以$\partial P \sigma = g \circ \sigma - f \circ \sigma - P \partial \sigma$。
:::

在低维情形，这个公式看得很清楚。对点$x$，即奇异$0$-单形，$P x$是从$f(x)$到$g(x)$的路径$t \mapsto F(x, t)$，并且$\partial P x = g(x) - f(x)$。对路径$\sigma$，$P \sigma$是正方形$F \circ (\sigma \times \mathrm{id})$剖分成三角形$[v_0, w_0, w_1]$和$[v_0, v_1, w_1]$，符号分别为$+1$和$-1$。其边界是上边$g \circ \sigma$减去下边$f \circ \sigma$，加上左边$[v_0, w_0]$，减去右边$[v_1, w_1]$。对角线相互抵消。两条竖直边给出$[v_0, w_0] - [v_1, w_1] = -P(\partial \sigma)$。

## 同伦映射

::: theorem thm:shom-homotopy-invariance (同伦不变性)
若$f, g \colon X \to Y$同伦，则对每个$n$有$f_* = g_* \colon H_n(X) \to H_n(Y)$，约化同调也如此。若$f \colon X \to Y$是同伦等价，则对每个$n$，$f_* \colon H_n(X) \to H_n(Y)$是同构，$f_* \colon \tilde{H}_n(X) \to \tilde{H}_n(Y)$也是同构。
:::

::: proof
由@prop:shom-prism，链映射$f_\sharp$和$g_\sharp$是链同伦的，所以由@prop:shom-chain-homotopy得$f_* = g_*$。对约化同调，使用在维数$n \ge 0$处的$P$，以及维数$-1$处的零映射$\tilde{C}_{-1}(X) \to C_0(Y)$。在维数$-1$处，$f_\sharp$和$g_\sharp$都是$\mathbb{Z}$的恒等映射，恒等式两边都是$0$。在维数$0$处，恒等式为$\partial P x = g(x) - f(x)$，它是成立的。

设$g \colon Y \to X$是$f$的同伦逆（@def:htpy-equivalence）。则$g \circ f \simeq \mathrm{id}_X$且$f \circ g \simeq \mathrm{id}_Y$。由第一部分和@lem:shom-functor，得$g_* f_* = (g \circ f)_* = \mathrm{id}$且$f_* g_* = \mathrm{id}$。所以$f_*$是同构，其逆为$g_*$。约化同调上的映射也是函子性的，因为$(g \circ f)_\sharp = g_\sharp f_\sharp$在增广复形上成立。所以同样的论证，用约化同调的第一部分，就得到$\tilde{H}_n$上的同构。
:::

::: corollary cor:shom-contractible (可缩空间)
若$X$可缩，则对一切$n$有$\tilde{H}_n(X) = 0$。所以$H_0(X) \cong \mathbb{Z}$，且对$n \ge 1$有$H_n(X) = 0$。
:::

::: proof
一个可缩空间同伦等价于一个点 $P$（@def:htpy-contractible）。由 @thm:shom-homotopy-invariance可知，它的减缩同调是 $P$的，即为 $0$，由 @thm:shom-point得出。
:::

## 例

因为$\mathbb{R}^n$的每个非空凸子集都由@prop:htpy-convex可知是可缩的，所以$\mathbb{R}^n$、圆盘$D^n$和单形$\Delta^n$都具有一个点的同调。每个锥$C X$（@prop:htpy-cone-contractible）也是如此，无限球面$S^\infty$（@prop:cw-s-infinity）也是如此，尽管它包含所有球面$S^n$。

变形退化是同伦等价（@lem:htpy-deformation-equivalence）。孔洞空间 $\mathbb{R}^n \setminus \{ 0 \}$ 向 $S^{n-1}$ 退化（@prop:htpy-punctured-space），因此对每个 $k$ 都有 $H_k(\mathbb{R}^n \setminus \{ 0 \}) \cong H_k(S^{n-1})$。莫比乌斯带退化到其中间圆圈（@ex:htpy-mobius），所以它具有 $S^1$ 的同调。theta 图和八字图具有相同的同伦类型（@prop:htpy-theta），因此它们具有相同的同调，这由 @sec:shom-examples 对 theta 图求得。映射胞腔的映射 $f \colon X \to Y$ 退化到 $Y$（@thm:htpy-mapping-cylinder），因此它具有 $Y$ 的同调。

该定理给出了同伦类型的判别法。若两个空间的同调群不同，则它们的同伦类型不同，特别地，它们不同胚。我们还不知道$S^1$或$S^2$的奇异同调。第6.6节由$\pi_1$给出$H_1(S^1) \cong \mathbb{Z}$。第七章用切除计算了所有$n$和$k$的$H_n(S^k)$，发现：当$n = k$时，$\tilde{H}_n(S^k)$为$\mathbb{Z}$，否则为$0$。于是没有两个球面具有相同的同伦类型，也没有球面是可缩的。

::: check chk:shom-invariance
1. 对于一个点 $x$ 和一个同伦 $F$，$P x$ 是什么？$\partial P x$ 是什么？
2. 对于奇异$1$-单形$\sigma$，把$P \sigma$写成两个带符号的奇异$2$-单形之和。
3. 使用@cor:shom-contractible求圆的锥体的同调。
:::
