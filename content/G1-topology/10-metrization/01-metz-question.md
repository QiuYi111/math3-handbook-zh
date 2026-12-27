---
title: 度量化问题
---

第1章介绍了由度量产生的拓扑和不由度量产生的拓扑（@ex:tsp-not-metrizable）。现在给这一性质起个名字。

::: definition def:metz-metrizable (可度量空间)
如果存在$X$上的度量$d$，其开集恰好是$\mathcal{T}$中的集合，就称拓扑空间$(X, \mathcal{T})$是**可度量化的**。这样的度量与$\mathcal{T}$相容。
:::

::: lean def:metz-metrizable
:::

可度量化的空间有许多相容的度量。若$d$是其中一个，则$2d$和$\min(d, 1)$也是，因为它们有相同的开集。所以度量是额外结构，而可度量性是拓扑的性质。同胚把相容度量变成相容度量，所以与可度量化空间同胚的空间也可度量化。

::: example ex:metz-first (可度量化的空间)
1. 空间$\mathbb{R}^n$是可度量化的，可用欧几里得度量，也可用度量$\max_i |x_i - y_i|$。
2. 离散空间用离散度量可度量化，其中每个球$B(x, 1)$就是$\{ x \}$。
3. 可度量化空间$X$的子空间$A$是可度量化的。若$d$与$X$相容，则$d$在$A$上的限制与$A$相容，因为$B_A(a, r) = B(a, r) \cap A$。
4. 带有乘积拓扑的立方体$[0, 1]^{\mathbb{N}}$是可度量化的。第9章已证明它同胚于 N3 的 Hilbert 立方体，而后者是度量空间。
:::

## 可度量化的空间必须满足什么

依赖于开集的度量空间性质，会传递到每一个可度量化的空间中。

::: proposition prop:metz-necessary (必要条件)
可度量化的空间$X$是 Hausdorff 的、正规的，且满足第一可数性。此外，对$X$，下面三条等价：第二可数、可分、是 Lindelöf 空间。
:::

::: proof
固定一个相容度量$d$。对$x \ne y$，令$r = d(x, y)$；球$B(x, r/2)$和$B(y, r/2)$不相交，所以$X$是 Hausdorff 的。由@thm:sax-metric-normal，它是正规的。每个包含$x$的开集$U$都包含某个球$B(x, r)$，因此当$2^{-n} < r$时也包含$B(x, 2^{-n})$。所以球族$B(x, 2^{-n})$构成$x$处的可数邻域基。最后一句是@thm:sax-second-countable的第2部分。
:::

::: lean prop:metz-necessary
:::

@prop:metz-necessary中的每条性质都给出一个判别法。只要有一条不满足，空间就不可度量化。@fig:metz-necessary给出了三个这样的空间。

::: figure fig:metz-necessary {fig=g1-metz-necessary width=0.85}
Hausdorff 空间，其中正规空间和第一可数空间是两个相交的区域。可度量化空间同时位于这两个区域内。Sorgenfrey 直线$\mathbb{R}_\ell$同时位于这两个区域内，却不可度量化。空间$[0, \omega_1]$和$[0, 1]^{\mathbb{R}}$是正规的但不满足第一可数性，而 Moore 平面满足第一可数性但不正规。
:::

::: example ex:metz-not-metrizable (不可度量化的空间)
1. Sorgenfrey 直线是可分的，但不是第二可数的（@prop:sax-sorgenfrey）。可分的可度量化空间是第二可数的，所以 Sorgenfrey 直线不可度量化。它仍通过其他判别法：它是正规的，也是第一可数的。
2. 序数空间$[0, \omega_1]$紧致且Hausdorff，因此正规。它在$\omega_1$处不是第一可数的。假设$W_1, W_2, \dots$是$\omega_1$的邻域。每个$W_n$都包含一个区间$(\gamma_n, \omega_1]$，其中$\gamma_n$是可数的。序数$\gamma_n$的上确界$\gamma$是可数的，所以$(\gamma + 1, \omega_1]$是$\omega_1$的一个邻域，且不包含任何$W_n$。
3. 由@thm:tych-tychonoff可知积空间$[0, 1]^{\mathbb{R}}$紧致，且它是Hausdorff的，因此是正规的。由@exr:sax-rr-not-first的论证可知，它不是第一可数的。第3节对每个不可数积空间证明了这一点。
4. 摩尔平面是第一可数的，但不是正规的（@prop:sax-moore-plane）。
:::

第2项中的子空间$[0, \omega_1)$是第一可数且正规的，但仍不可度量化。它序列紧致，但非紧致（@prop:tcpt-omega-one）。在度量空间中，由@thm:cpt-sequential-equivalence可知这两个性质等价，所以不存在能给出其拓扑的度量。

所以@prop:metz-necessary的条件还不够。接下来各节寻找充分条件。第一个是可数基。

::: check chk:metz-question
1. 有限$T_1$空间可度量化吗？给出一个相容的度量。
2. 一个空间$X$是第一可数的、正规的，它有可数稠密子集，但没有可数基。$X$可度量化吗？
3. Sorgenfrey线的子空间$\mathbb{Q}$可度量化吗？（可数的正则空间若是第一可数的，就有可数基。）
:::
