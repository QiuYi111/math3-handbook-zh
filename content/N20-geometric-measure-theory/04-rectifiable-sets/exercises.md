---
title: 练习
---

这里$1 \le m \le n$，而$F$是四角集。

::: exercise exr:rcfb-union {level=1}
证明可数个$m$-可求长集的并是$m$-可求长的，且每个$m$-可求长集的可测子集是$m$-可求长的。
:::

::: exercise exr:rcfb-koch-length {level=1}
$[0, 1]$上的科赫曲线的第$k$阶段由$4^k$条线段组成，每条线段长为$3^{-k}$。当这一阶段的长度超过$100$时，满足条件的$k$最小是多少？
:::

::: exercise exr:rcfb-circle-tangent {level=1}
设$E$为平面上的单位圆。对每个$x \in E$求$T_xE$。在点$x \notin E$处会发生什么？
:::

::: exercise exr:rcfb-countable {level=1}
设$D \subset \mathbb{R}^n$是可数的。证明$D$是$1$-可求长的，并且是纯$1$-不可求长的。$D$在哪些点有近似切线？
:::

::: exercise exr:rcfb-product {level=2}
设$E \subset \mathbb{R}^n$是$m$-可求长的。证明$E \times [0, 1] \subset \mathbb{R}^{n+1}$是$(m+1)$-可求长的。先证明：若$\mathcal{H}^m(Z) = 0$，则$\mathcal{H}^{m+1}(Z \times [0, 1]) = 0$。
:::

::: exercise exr:rcfb-image {level=2}
设$E \subset \mathbb{R}^n$是$m$-可求长的，$f \colon \mathbb{R}^n \to \mathbb{R}^N$是满足$N \ge m$的 Lipschitz 函数。证明$f(E)$是$m$-可求长的。纯$m$-不可求长集的像是否总是纯$m$-不可求长的？
:::

::: exercise exr:rcfb-infinite {level=2}
设$E = \mathbb{R} \times \mathbb{Q}$。证明$E$是$1$-可求长的，并且每个球内的长度都是无穷大。证明对每个$x \in \mathbb{R}^2$和每个$r > 0$，对某些$\varphi \ge 0$，@eq:rcfb-tangent中的积分是无穷大。
:::

::: exercise exr:rcfb-bv {level=2}
设$u \colon [a, b] \to \mathbb{R}$具有有限总变差$V$（@def:bv-bounded-variation）。证明其图像$G$是$1$-可求长的，且$\mathcal{H}^1(G) \le b - a + V$。使用参数$s(x) = x + v(x)$，其中$v(x)$是$u$在$[a, x]$上的变差。
:::

::: exercise exr:rcfb-touching {level=2}
设$E$是抛物线$y = x^2$与$y = -x^2$的并集。求@eq:rcfb-tangent在点$0$处的极限。$E$在那里有近似切线吗？与@cor:rcfb-locality比较。
:::

::: exercise exr:rcfb-diagonal {level=2}
证明单位正方形的两条对角线分别与$F$相交，所得集合的维数为$\frac12$。
:::

::: exercise exr:rcfb-arctan2 {level=2}
设 $h(x, y) = x + 2y$。

1. 证明对每个阶段$F_k$，都有$h(F_k) = [0, 3]$。
2. 证明存在一个可数集$N \subset [0, 3]$，使得每个$t \in [0, 3] \setminus N$恰好对一个$z \in F$的$h(z)$成立。
3. 是否存在一个集合$A \subset F$，在其上$\mathcal{H}^1(A) > 0$成立，使得$h$的逆是利普希茨连续的？
:::

::: exercise exr:rcfb-circles {level=2}
设$E \subset \mathbb{R}^2$为所有圆心和半径都是有理数的圆的并集。证明$E$是$1$-可求长的，并且在每一个球中的长度都是无限的。证明尽管如此，抛物线$y = x^2$与$E$的交集是一个零测集。
:::

::: exercise exr:rcfb-projection-length {level=2 compute=true}
计算$F_6$在方向$(1, q)$上（$q = 1, \dots, 8$）的投影长度。除$q = 2$外，还有一个$q$使投影长度在所有从$1$到$6$的阶段都相同。找出它，并求出$F$在这个方向上的投影长度。
:::

::: exercise exr:rcfb-half {level=2}
用@thm:rcfb-continua和阿泽拉-阿斯科利定理，证明右端含有因子$2$的@eq:rcfb-golab。不使用密度。
:::

::: exercise exr:rcfb-normal-cone {level=3}
1. 找出一个紧的$1$-可求长集$E \subset \mathbb{R}^2$，它具有有限正长度，并满足以下性质：对几乎每一个$x \in E$，对所有的$\varepsilon > 0$和所有的$r > 0$，都存在满足$y \ne x$的点$y \in E \cap B(x, r)$，使得$|P_T(y - x)| \le \varepsilon |P_{T^\perp}(y - x)|$对$T = T_xE$成立。
2. 证明有限正长度的连续统永远不具有这一性质。
:::

::: exercise exr:rcfb-density-set {level=3}
设$E$是平面中一个有有限长度的$1$-可求长紧集，设$D(E)$是所有使密度$\Theta^1(\mathcal{H}^1 \llcorner E, x)$不存在或不等于$1$的$x \in E$组成的集合。证明$D(E)$是零测集。找出一个$E$，使得$D(E)$不可数。为此，考虑$x \mapsto d(x, C)$在$[0, 1]$上的图像。
:::

::: exercise exr:rcfb-lean {level=3 lean=true}
在 Lean 中使用 Mathlib，设 `f : X → Y`在两个度量空间之间是利普希茨连续的，常数为 `K`，设 `s`是 `X`的一个子集。证明 `f '' s`在每个维度 `d`上，高于 `dimH s`时具有豪斯多夫测度 `0`。然后在不依赖库中该定理的情况下证明 `dimH (f '' s) ≤ dimH s`。
:::

::: exercise exr:rcfb-inner {level=4 source=eilenbergharrold1943}
设$E$为有限长度的连续体。对$E$中的$x \ne y$，令$d_E(x, y)$为@lem:rcfb-arcs的最小常数$\ell$，并令$d_E(x, x) = 0$。

1. 证明$d_E$是$E$上的一个度量，并且$|x - y| \le d_E(x, y)$。
2. 证明 $d_E(x_j, x) \to 0$当且仅当 $|x_j - x| \to 0$，对于 $x_j, x \in E$。
3. 证明：任意两个不同的点$x \ne y$可以由一条曲线$\gamma \colon [0, 1] \to E$连接，并且对所有$s, t$都有$d_E(\gamma(s), \gamma(t)) = |s - t| \, d_E(x, y)$。
:::

## 谈谈它

1. 一位朋友说：“一个有限长度的集合是缺少某些点的曲线。” 本章中哪两个例子回答了这个问题？
2. 你看到一幅平面上某个集合的照片，照片由有限个像素组成。你能判断这个集合是否可求长吗？贝塔数能说明什么？
3. 本章哪个证明最好地说明了为何尺度必须依赖于点？

项目：从图像中提取海岸线或叶片的轮廓，将其表示为一组点。计算若干个 $k$ 对应的 @sec:rcfb-computing 的水平和，并将其与圆的水平和以及 $F$ 的水平和进行比较。
