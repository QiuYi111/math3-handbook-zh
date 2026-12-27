---
title: 函数空间 H(U)
---

蒙特尔定理是关于全纯函数紧集的命题，因此我们首先需要在开集上的函数集合上定义一个度量。第四章使用了局部一致收敛：在每个紧子集上一致收敛（@def:cif-locally-uniform）。本节将构造一个度量，其收敛序列恰好是局部一致收敛的序列。以下始终设$U \subseteq \mathbb{C}$为开集，$C(U)$为从$U \to \mathbb{C}$的连续函数集合，$H(U) \subseteq C(U)$为$U$上的全纯函数集合。对于紧集$K$和$K$上的函数$f$，记$\lVert f \rVert_K = \max_{z \in K} |f(z)|$。

## 穷尽法

::: definition def:rmt-exhaustion (紧集的穷尽)
一个开集 $U$ 的*穷尽*是一列紧集 $K_1, K_2, \dots$，其并集为 $U$，且每个 $K_n$ 都位于 $K_{n+1}$ 的内部。
:::

::: lean def:rmt-exhaustion
:::

每个开集$U \ne \mathbb{C}$都有穷尽。
$$ K_n = \{ z \in \mathbb{C} : |z| \le n , \ \operatorname{dist}(z, \mathbb{C} \setminus U) \ge 1/n \} . $$ {#eq:rmt-exhaustion}
到闭集$\mathbb{C} \setminus U$的距离是$z$的连续函数，因此$K_n$是闭集。它有界，所以是紧集（@thm:cpt-heine-borel），且包含于$U$中。集合$\{ |z| < n + 1 , \ \operatorname{dist}(z, \mathbb{C} \setminus U) > 1/(n + 1) \}$是开集，包含$K_n$，且包含于$K_{n+1}$中。每个$z \in U$到$\mathbb{C} \setminus U$的距离为正，因此当$n$充分大时有$z \in K_n$。对于$U = \mathbb{C}$取$K_n = \bar D(0, n)$。@fig:rmt-exhaustion展示了狭缝平面的这些集合。

::: figure fig:rmt-exhaustion {fig=n5-rmt-exhaustion width=0.5}
$K_2$、$K_3$和$K_5$是狭缝平面$U = \mathbb{C} \setminus (-\infty, 0]$在@eq:rmt-exhaustion中的集合。每一个都是闭圆盘，沿射线方向开有一条通道，并去掉了一个以$0$为中心的小圆盘。
:::

穷尽序列能包住每个紧集。若$K \subseteq U$是紧集，则集合$K_n$的内部构成$K$的一个开覆盖，它有有限子覆盖。这些内部随指标增大，因此$K$包含于某个$K_n$的内部。

## 度量

::: proposition prop:rmt-metric (局部一致收敛的度量) {lean="none: needs the comparison of the metric of an exhaustion with locally uniform convergence; the proof is long"}
设$(K_n)$是$U$的一个穷尽。对$f, g \in C(U)$定义
$$ \rho(f, g) = \sum_{n = 1}^{\infty} 2^{-n} \min \big( 1, \lVert f - g \rVert_{K_n} \big) . $$ {#eq:rmt-metric}
则$\rho$是$C(U)$上的度量，且$\rho(f_k, f) \to 0$当且仅当$f_k \to f$在$U$上局部一致成立。
:::

::: proof
级数收敛，因为其各项至多为$2^{-n}$。若$\rho(f, g) = 0$，则每个$K_n$上都有$f = g$，因此在$U$上成立。对称性显然。对三角不等式，注意对$s, t \ge 0$有$\min(1, s + t) \le \min(1, s) + \min(1, t)$，并逐项应用。

假设$f_k \to f$局部一致成立。设$\varepsilon > 0$，取$N$满足$2^{-N} < \varepsilon/2$。满足$n > N$的各项之和小于$\varepsilon/2$。前$N$项趋于$0$，因为$K_n$是紧集。因此当$k$充分大时，有$\rho(f_k, f) < \varepsilon$。

反之，假设$\rho(f_k, f) \to 0$，并设$K \subseteq U$为紧集。则对某个$n$有$K \subseteq K_n$，且$2^{-n} \min(1, \lVert f_k - f \rVert_{K_n}) \le \rho(f_k, f)$。因此$\lVert f_k - f \rVert_K \le \lVert f_k - f \rVert_{K_n} \to 0$。
:::

该度量依赖于穷尽序列，但由@prop:rmt-metric可知其收敛序列不受影响。因此所有这些度量具有相同的闭集和相同的紧集。从现在起，$C(U)$和$H(U)$都带有这样的度量。

::: theorem thm:rmt-complete (完备性)
度量空间$C(U)$是完备的，且$H(U)$是闭集。因此$H(U)$也是完备的。
:::

::: proof
设$(f_k)$是$\rho$的柯西序列。对每个$n$和每个$\varepsilon \in (0, 1)$，存在$N$使得$\rho(f_k, f_l) < 2^{-n} \varepsilon$对$k, l \ge N$成立，然后得到$\lVert f_k - f_l \rVert_{K_n} < \varepsilon$。因此，限制在$K_n$上的序列是最大范数下的柯西序列。对每个$z \in U$，数列$f_k(z)$构成一个柯西序列，其极限为$f(z)$。将$l \to \infty$代入$\lVert f_k - f_l \rVert_{K_n} < \varepsilon$得$\lVert f_k - f \rVert_{K_n} \le \varepsilon$对$k \ge N$成立。所以$f_k \to f$在每个$K_n$上一致成立。$U$中的每一点都位于某个$K_n$的内部，其中$f$是连续函数的均匀极限，因此$f$是连续的。每个紧集都包含于某个$K_n$中，故$f_k \to f$在局部上一致成立，并由@prop:rmt-metric得$\rho(f_k, f) \to 0$。因此$C(U)$是完备的（@def:cmpl-complete）。

若$f_k \in H(U)$和$f_k \to f$在$C(U)$中成立，则由魏尔斯特拉斯定理（@thm:cif-weierstrass）可知$f$是全纯的。因此$H(U)$是闭集，而闭集是完备空间中的完备集。
:::

::: lean thm:rmt-complete
:::

根据同一个魏尔斯特拉斯定理，映射$f \mapsto f'$从$H(U)$到$H(U)$是连续的：如果$f_k \to f$局部一致，则$f_k' \to f'$也局部一致。特别地，对每个$a \in U$，$f \mapsto f'(a)$是$H(U)$上的连续函数。映射定理的证明要在函数集合上最大化$|f'(a)|$，这种连续性正是证明所需的前一半。后一半是紧性，这是下一节的主题。

::: check chk:rmt-space
设$U = \mathbb{D}$，$K_n = \bar D(0, 1 - 1/(n + 1))$。对$m = 1$计算$\rho(z^m, 0)$，精确到$2^{-10}$，并判断当$m \to \infty$时是否有$\rho(z^m, 0) \to 0$。
:::

