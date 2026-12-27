---
title: 维度
---

平面中的贝西科维奇集面积为$0$。它能小到像一条曲线吗？维数衡量这一点，而极大函数对此作出判定。

如果$E_\delta$是一个在每个方向上都有单位线段的集合的邻域，那么在平面中$|E_\delta| \ge c / \log \frac1\delta$。这立即表明盒计数维数是$2$。豪斯多夫维数更难，因为覆盖可以用各种大小的集合。于是一条线段与每个大小的集合只在其长度的一部分上相交。所以我们需要对包含管状体一部分$\lambda$的集合给出界。

::: lemma lem:hkk-dimension (从极大函数到维数) {lean="none: new; Mathlib has Hausdorff dimension but no maximal function over tubes"}
设$0 < s_0 \le n$和$M > 0$。对每个$\varepsilon > 0$，存在$c_\varepsilon > 0$和$\delta_\varepsilon > 0$，使得
$$ |E| \ge c_\varepsilon \, \delta^{n - s_0 + \varepsilon} \, \lambda^M \, \sigma(S)^M , \qquad S = \{ e \in S^{n-1} : K_\delta 1_E(e) \ge \lambda \} , $$ {#eq:hkk-dimension}
对所有博雷尔集$E \subseteq \mathbb{R}^n$、$0 < \delta < \delta_\varepsilon$和$0 < \lambda \le 1$成立。那么$\mathbb{R}^n$中每个在每个方向上都有单位线段的集合，其豪斯多夫维数至少为$s_0$。
:::

@exr:hkk-dimension给出了证明。我们用球覆盖集合$B$，并把半径在$2^{-k}$到$2^{-k+1}$之间的球收集到$E_k$中。对每个方向，$B$中的线段与某个$E_k$相交，交出的长度至少为$\frac{1}{2k^2}$，因为$\sum \frac{1}{2k^2} < 1$。那么有一个$k$对方向集合$S_k$有效，其中$\sigma(S_k) \ge \frac{c}{k^2}$。对这个$k$，假设给出了$|E_k|$的下界，从而给出了它的球数的下界。因子$k^{-2}$没有影响，因为$2^{\varepsilon k}$大于$k$的任意次幂。

::: theorem thm:hkk-davies (戴维斯) {lean="none: new; Mathlib has no Besicovitch sets"}
每个在$\mathbb{R}^2$中带有每个方向单位线段的集合，其豪斯多夫维数为$2$。特别地，这适用于平面中的每个贝西科维奇集。
:::

::: proof
设$E$是博雷尔集，满足$|E| < \infty$、$0 < \delta \le \frac12$，并设$S$如@eq:hkk-dimension中。由马尔可夫不等式和@thm:hkk-cordoba（取$f = 1_E$）得到
$$ \lambda^2 \sigma(S) \le \int_{S^1} (K_\delta 1_E)^2 \, d\sigma \le C \log \frac1\delta \, |E| . $$ {#eq:hkk-restricted}
由于$\sigma(S) \ge \frac{1}{2\pi} \sigma(S)^2$且$\log \frac1\delta \le C_\varepsilon \delta^{-\varepsilon}$，这是@eq:hkk-dimension，其中$n = 2$、$s_0 = 2$、$M = 2$。所以由@lem:hkk-dimension，维数至少为$2$；而对平面中的每个集合，维数至多为$2$（@prop:haus-countable-stability，@thm:haus-box-compare）。
:::

最后一句的后半部分用到：平面是可数个有界集的并。所以平面中的贝西科维奇集面积很小，但维数并不小。@eq:hkk-cordoba中的对数允许面积$0$，只有$\frac1\delta$的幂才能降低维数。

::: example ex:hkk-scales (一小块区域与一个完整维度)
设$T$的面积为$\frac12$，底边为$1$，再取比例如@exr:hkk-best-ratio中的树。它的自然尺度是细三角形的底边$\delta = 2^{-k}$。把树的面积写成$\delta^\kappa$。如果一个集合的邻域$E_\delta$在所有小尺度上面积都是$\delta^\kappa$，它的盒计数维数就是$2 - \kappa$。所以$\kappa$衡量了树在尺度$\delta$上省下了多少维数。

面积至多为$\frac{1}{k+2}$，所以$\kappa \ge \frac{\log_2(k+2)}{k}$。当$k = 10$时这是$0.358$，当$k = 100$时这是$0.067$，当$k = 1000$时这是$0.010$。由@exr:hkk-tubes，面积至少为$\frac{c}{k}$，所以也有$\kappa \le \frac{\log_2 (k/c)}{k}$。两边都趋于$0$。面积趋于$0$，但比$\delta$的任何幂都慢，极限中一维也没有省下。
:::

::: check chk:hkk-dimension
1. 为什么对@lem:hkk-dimension来说，只知道在$\lambda = 1$上@eq:hkk-dimension还不够？
2. 这个引理从界 $\lVert K_\delta f \rVert_2 \le C \delta^{-1/4} \lVert f \rVert_2$ 得到 $n = 2$ 的维度是多少？
3. 设$B$是平面上的一个贝西科维奇集。$B \times [0, 1]$的豪斯多夫维数是多少？使用@thm:hkk-davies以及事实$\dim_H (B \times [0, 1]) \ge \dim_H B + 1$。
:::
