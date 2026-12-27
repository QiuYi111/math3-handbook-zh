---
title: 紧空间上的连续映射
---

在闭有界区间上，N1证明了连续函数的三个定理：极值定理、Heine-Cantor定理，以及连续双射的逆映射连续。每个证明都取了一个收敛子列。第4章说明，紧集正是使这一做法有效的集合，所以这三个定理在紧致度量空间上都成立。本节证明第一个和第三个定理，@sec:mcont-uniform证明第二个。

::: theorem thm:mcont-compact-image (紧集的连续像)
设$f \colon X \to Y$连续，且$K \subseteq X$紧致，则$f(K)$紧致。
:::

::: proof
设$\mathcal{V}$是$f(K)$的一个开覆盖。对每一个$V \in \mathcal{V}$，其原像$f^{-1}(V)$由@thm:mcont-open-preimage可知是开集，并且这些原像覆盖$K$。由于$K$是紧致的，其中有限多个，即$f^{-1}(V_1), \dots, f^{-1}(V_m)$，覆盖$K$。于是$V_1, \dots, V_m$覆盖$f(K)$。
:::

::: lean thm:mcont-compact-image
:::

用序列来证明同样简洁。一个序列$f(K)$的形式为$f(x_n)$，其中$x_n \in K$。某个子列$x_{n_k}$收敛于一点$x \in K$，然后$f(x_{n_k}) \to f(x)$由@prop:mcont-sequential得出。

该定理给出了新的紧集。圆周$S$是紧区间$[0, 2\pi]$在映射$t \mapsto (\cos t, \sin t)$下的像。连续函数$g \colon [a, b] \to \mathbb{R}$的图像是$[a, b]$在映射$t \mapsto (t, g(t))$下的像。两者都是紧集，无需借助Heine-Borel定理。连续映射把$[0, 1]$映成的像也可以很大：@exr:mcont-hilbert-curve构造了一个从$[0, 1]$到正方形$[0, 1]^2$的连续映射。

## 最大值与最小值

::: theorem thm:mcont-extreme-value (最大值定理)
设$K$为非空紧致度量空间，$f \colon K \to \mathbb{R}$为连续映射。则$f$有界，且存在点$p, q \in K$，使得
$$ f(p) \le f(x) \le f(q) \quad \text{for all } x \in K . $$
:::

::: proof
由@thm:mcont-compact-image可知，集合$f(K)$是$\mathbb{R}$的紧子集。由@prop:cpt-closed-bounded可知它是有界的闭集，且非空。它的上确界$M$是$f(K)$中点的极限，因此由@thm:mtop-closed-sequential知它属于$f(K)$。所以存在$q \in K$，使$M = f(q)$成立。下确界同理。
:::

::: lean thm:mcont-extreme-value
:::

对于$K = [a, b]$，这就是N1中的极值定理（@thm:extreme-value）。@fig:mcont-extreme-value展示了一个线性函数在平面紧集上的情形。最大值出现在函数的最后一条等值线与该集合相交之处。

::: figure fig:mcont-extreme-value {fig=n3-mcont-extreme-value width=0.55}
平面中的紧集$K$，由曲线$r = 1 + 0.25 \cos 3\theta$围成，以及函数$f(x, y) = x + y$。虚线是等值线$x + y = c$。两条实线是最后与$K$相交的等值线，它们分别在$f$取最大值和最小值的点处与$K$相切。
:::

该定理需要紧性。在$(0, 1]$上函数$1/x$无界，而在$(0, 1)$上函数$x$有界但没有最大值。该定理有许多应用，以下是三个例子。

::: corollary cor:mcont-nearest-point (最近点与距离)
1. 设$K$是$X$中的非空紧集，且$p \in X$。则存在一点$k \in K$，使得$d(p, k) = d(p, K)$。
2. 一个非空紧集$K$有两个点$x$和$y$满足$d(x, y) = \operatorname{diam} K$。
3. 设$K$是$X$中的紧集，$F$是闭集，两者均非空，且$K \cap F = \emptyset$。则存在$r > 0$，对所有$x \in K$和$y \in F$都有$d(x, y) \ge r$。
:::

::: proof
1. 函数$x \mapsto d(p, x)$在$K$上由@ex:mcont-distance连续，因此它有最小值。
2. 乘积$K \times K$由@prop:cpt-product-two可知是紧致的，距离$d \colon K \times K \to \mathbb{R}$由@exr:mcont-distance-continuous可知是连续的。因此它有最大值。
3. 函数 $x \mapsto d(x, F)$ 在 $K$ 上连续且在此区间为正：$d(x, F) = 0$ 会将 $x$ 置于 $F$ 的闭包中，即 $F$。它在 $K$ 上的最小值 $r$ 为正，且 $d(x, y) \ge d(x, F) \ge r$。
:::

::: lean cor:mcont-nearest-point
:::

第三部分对两个闭集不成立。在$\mathbb{R}^2$中，$x$轴和双曲线$xy = 1$是闭且不相交的，点$(n, 0)$与点$(n, 1/n)$之间的距离为$1/n$。

## 逆映射

@ex:mcont-circle-bijection中的映射是连续双射，但它的逆映射不连续。它的定义域$[0, 2\pi)$不是紧致的，这就是问题所在。

::: theorem thm:mcont-compact-bijection (紧致空间上的连续双射)
设 $K$ 是一个紧致度量空间，设 $f \colon K \to Y$ 是一个连续的双射，映射到一个度量空间 $Y$。则 $f$ 是一个同胚。
:::

::: proof
我们用@thm:mcont-open-preimage的(3)证明$g = f^{-1}$是连续的。设$F$是$K$中的闭集。则$F$由@prop:cpt-closed-subset可知是紧致的，所以$f(F)$由@thm:mcont-compact-image可知是紧致的，再由@prop:cpt-closed-bounded可知它是$Y$中的闭集。而$f(F)$正是原像$g^{-1}(F)$。所以$g$将每个闭集的原像映为闭集，因此$g$是连续的。
:::

::: lean thm:mcont-compact-bijection
:::

这个证明还说明：从紧致空间出发的连续映射把闭集映为闭集（@exr:mcont-closed-map）。对于$K = [a, b]$，该定理给出了闭区间上@thm:continuous-inverse的第二个证明。它还表明，把$[0, 2\pi]$的两端粘合后，圆周的参数化$t \mapsto (\cos t, \sin t)$就成为一个同胚。下面的检验会明确这一点。

::: check chk:mcont-compact
1. 在闭单位圆盘上求$f(x, y) = x + y$的最大值和最小值，以及它们出现的点。
2. 设$f \colon [0, 1] \to \mathbb{R}$在所有$x$上连续，且$f(x) > 0$成立。证明存在一个$c > 0$，使得$f(x) \ge c$对所有$x$成立。这结论是否在$(0, 1]$上成立？
3. 在$[0, 2\pi)$上取度量$d(s, t) = \min(|s - t|, 2\pi - |s - t|)$，在这个度量下，靠近$2\pi$的点与$0$很接近。证明这个空间是紧致的，且$t \mapsto (\cos t, \sin t)$是从它到$S$的同胚。
:::
