---
title: 小集合与 Cᵏ 映射
---

我们用$|x|$表示$x \in \mathbb{R}^m$的欧几里得范数。光滑流形之间映射的类，是指它在坐标图中的类。

## 我们从G4中学到的内容

若一个光滑流形的子集在每个光滑坐标图中的像具有测度零，则该子集具有测度零（@def:pou-measure-zero）。只需一个坐标系即可进行检验。来自G4的两个事实仅需一阶导数。

1. 设$f \colon U \to \mathbb{R}^n$在开集$U \subseteq \mathbb{R}^n$上属于类$C^1$。若$A \subseteq U$是零测集，则$f(A)$（@prop:pou-measure-zero-invariant）也是零测集。
2. 设$f \colon M \to N$属于$C^1$类且为$\dim M < \dim N$。则$f(M)$在$N$中测度为零。

G4 对光滑映射陈述了第二个事实（@prop:pou-mini-sard）。在坐标图中，它对每个$C^1$类映射都由第一个事实推出。设$U \subseteq \mathbb{R}^m$且$m < n$。映射$G(x, y) = f(x)$在$U \times \mathbb{R}^{n-m}$上属于$C^1$类，而$f(U)$是集合$U \times \{0\}$的像，该集合在$\mathbb{R}^n$中测度为零。

## 切片

::: lemma lem:msrd-slices (多变量中的切片) {lean="none: a direct form of measure_prod_null of Mathlib"}
设 $r, q \geq 1$，且设 $S \subseteq \mathbb{R}^r \times \mathbb{R}^q$是可数个紧集的并。假设对每个 $u \in \mathbb{R}^r$，切片 $S_u = \{ v : (u, v) \in S \}$在 $\mathbb{R}^q$中测度为零。则 $S$在 $\mathbb{R}^{r+q}$中测度为零。
:::

::: proof
$S$的子集的切片是$S$的切片的子集。所以我们可以假设$S$是紧集。当$r = 1$时，结论是@lem:pou-fubini。设$r \geq 2$，并假设结论对$r - 1$成立。对$t \in \mathbb{R}$，令$S_t \subseteq \mathbb{R}^{r-1} \times \mathbb{R}^q$是$S$在第一个坐标为$t$处的切片。它是紧集，而它的每个切片都是$S$的切片。所以由归纳法，$S_t$测度为零。由@lem:pou-fubini，集合$S$测度为零。
:::

$\mathbb{R}^m$的开集是可数个闭球的并。因此，开集的闭子集是可数个紧集的并；它在连续映射下的像也是如此。

## 立方体的数量

::: lemma lem:msrd-cubes (立方体的数量) {lean="none: Mathlib bounds the Hausdorff measure of the image under a Hölder map, and has no statement in this form"}
设$m, n, k \geq 1$为整数，且$kn \geq m$。设$A \subseteq \mathbb{R}^m$有界，$f \colon A \to \mathbb{R}^n$为映射。假设对每个$\varepsilon > 0$，存在$\delta > 0$，使得
$$ |f(x) - f(y)| \leq \varepsilon |x - y|^k \qquad \text{for all } x, y \in A \text{ with } |x - y| < \delta . $$ {#eq:msrd-cubes}
则$f(A)$在$\mathbb{R}^n$中测度为零。
:::

::: proof
设$A$位于边长为$L$的闭方体$Q$中。设$\varepsilon > 0$，并按假设取$\delta$。把$Q$分成$s^m$个边长为$L/s$的闭方体，其中$s$足够大，使这些方体的直径$\sqrt{m} \, L/s$小于$\delta$。设$q$是其中一个小方体。由@eq:msrd-cubes，集合$f(A \cap q)$的直径至多为$d = \varepsilon (\sqrt{m} \, L)^k s^{-k}$。因此它位于一个边长为$2d$、体积为$(2d)^n$的闭方体中。于是$f(A)$被体积之和至多为以下值的方体覆盖
$$ s^m \cdot (2\varepsilon)^n (\sqrt{m} \, L)^{kn} s^{-kn} \leq (2\varepsilon)^n (\sqrt{m} \, L)^{kn} , $$
因为 $m - kn \leq 0$。这里 $\varepsilon$是任意的。所以 $f(A)$的测度为零。
:::

@fig:msrd-cubes展示了平面上的计数情况。假设只需在各部分上成立：只要$A$是可数个有界集合的并，且每个集合都有自己的数$\delta$即可。

::: figure fig:msrd-cubes {fig=g9-msrd-cubes width=0.95}
一个位于边长为$1/s$的方格网中的集合$A$，以及标记方格在直线上的像。每个像的长度至多是一个常数乘以$\varepsilon/s^2$。即使所有$s^2$个方格都被标记，总和也至多是这个常数乘以$\varepsilon$。
:::

::: pitfall pit:msrd-one-epsilon (一个常数不够)
$[0, 1]^m$上的恒等映射满足$|f(x) - f(y)| \leq 1 \cdot |x - y|$。这里$k = 1$，且$n = m$，所以$kn = m$。但像的体积为$1$。只有当每个$\varepsilon$都被允许时，体积才会变为$0$。
:::

若$kn > m$，一个常数就够了，因为因子$s^{m-kn}$趋于$0$。G4 中的证明利用了这一余量。

::: check chk:msrd-small-sets
1. 设$A = \{ 1/j : j \geq 1 \} \subseteq \mathbb{R}$和$f(1/j) = 1/j^2$。@lem:msrd-cubes的假设对$k = 1$成立吗？
2. 为什么@lem:msrd-slices中的集合$S$必须比任意集合更特殊？证明中哪里用到了紧集？
3. 长度为$1$的线段至多能与边长为$1/s$的网格中多少个正方形相交（相差一个常数因子）？于是对$|f(x) - f(y)|$的什么界就够了，可用于从线段到直线的映射？
:::
