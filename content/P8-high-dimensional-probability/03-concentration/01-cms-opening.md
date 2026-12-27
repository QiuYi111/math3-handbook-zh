---
title: 在每个赤道附近
---

离赤道很远的球面部分有多大？一个**球冠**是满足条件 $\langle \xi, u \rangle \ge \varepsilon$ 的点 $\xi$ 的集合，其中 $S^{n-1}$ 是单位球面，$u$ 是单位向量，$\varepsilon \in [0, 1]$ 是数。向量 $u$ 是球冠的中心，$\varepsilon = 0$ 给出球体的一半。

由@eq:rvd-sphere-tail可知，两个球冠的总测度至多为$2 e^{-3n\varepsilon^2/8}$。比较两个体积，可以得到更好的指数。

::: proposition prop:cms-cap (球冠的测度) {lean="none: Mathlib has the surface measure but no caps"}
设$n \ge 1$，设$u \in \mathbb{R}^n$是单位向量，设$0 \le \varepsilon \le 1$。则
$$ \sigma_{n-1}\big( \{ \xi \in S^{n-1} : \langle \xi, u \rangle \ge \varepsilon \} \big) \le e^{-n \varepsilon^2 / 2} . $$ {#eq:cms-cap}
:::

集合$A \subseteq S^{n-1}$的测度，是锥体（以$A$为底）占单位球的份额。@fig:cms-cap表明，这个锥体可以放入一个半径更小的球。在高维情况下，这个小球的体积要小得多。

::: figure fig:cms-cap {fig=p8-cms-cap width=0.62}
球冠$\langle \xi, u \rangle \ge \varepsilon$对应$\varepsilon = 0.45$（厚），其上方为圆锥（阴影部分）。箭头指向$u$。灰色弦连接球冠的两个端点。圆锥位于球内，该球的球心为$\varepsilon u$，半径为$\sqrt{1 - \varepsilon^2} = 0.893$，其边界（虚线）经过这两个端点。
:::

::: proof
当$\varepsilon = 0$时，上界为$1$。设$\varepsilon > 0$，设$A$为球冠，设$K = \{ r\xi : 0 < r \le 1, \ \xi \in A \}$为以它为底的锥体。根据表面测度的定义（@def:cvar-surface-measure），$\sigma_{n-1}(A)$是$K$的体积除以单位球的体积。我们找到一个半径为$\rho$的球，它包含$K$。于是$\sigma_{n-1}(A) \le \rho^n$。

*$\varepsilon \le 1/\sqrt2$的情形。* 取中心为$\varepsilon u$、半径为$\rho = \sqrt{1 - \varepsilon^2}$的球。对$x = r\xi$∈$K$，
$$ \lvert x - \varepsilon u \rvert^2 = r^2 - 2 r \varepsilon \langle \xi, u \rangle + \varepsilon^2 \le r^2 - 2 r \varepsilon^2 + \varepsilon^2 . $$
右边是$r$的凸函数，所以在$[0, 1]$上，它不超过两端点函数值中较大的那个。这两个值是$\varepsilon^2$和$1 - \varepsilon^2$，并且此处$\varepsilon^2 \le 1 - \varepsilon^2$。所以$K$在这个球内，且$\sigma_{n-1}(A) \le (1 - \varepsilon^2)^{n/2} \le e^{-n\varepsilon^2/2}$。

*$\varepsilon > 1/\sqrt2$的情形。* 取中心为$u/(2\varepsilon)$、半径为$\rho = 1/(2\varepsilon)$的球。对$x = r\xi$∈$K$，
$$ \Big\lvert x - \frac{u}{2\varepsilon} \Big\rvert^2 = r^2 - \frac{r}{\varepsilon} \langle \xi, u \rangle + \frac{1}{4\varepsilon^2} \le r^2 - r + \frac{1}{4\varepsilon^2} \le \frac{1}{4\varepsilon^2} . $$
所以$\sigma_{n-1}(A) \le (2\varepsilon)^{-n}$。函数$\log(2\varepsilon) - \varepsilon^2/2$在$(0, 1]$上递增，在$1/\sqrt2$处其值为$\frac12 \log 2 - \frac14 > 0$。因此$(2\varepsilon)^{-n} \le e^{-n\varepsilon^2/2}$。
:::

::: example ex:cms-band (球带区域的测度)
两个相对的球冠给出$\sigma_{n-1}(\lvert x_1 \rvert \le \varepsilon) \ge 1 - 2e^{-n\varepsilon^2/2}$。当$\varepsilon = \frac1{10}$时，函数`Band`对@sec:cms-computing作计算，得出该测度本身。

| $n$ | $3$ | $30$ | $100$ | $1{,}000$ | $10{,}000$ |
| --- | --- | --- | --- | --- | --- |
| 球带区域的测度 | $0.100$ | $0.408$ | $0.680$ | $0.998$ | $1 - 1.2 \cdot 10^{-23}$ |
| $1 - 2e^{-n/200}$ | $-0.97$ | $-0.72$ | $-0.21$ | $0.987$ | $1 - 3.9 \cdot 10^{-22}$ |

只有当$n \varepsilon^2 > 2 \log 2$时这个界才有意义，这里对应$n > 138$。在$3$维时，测度恰好为$\varepsilon$，这由阿基米德关于球面带的定理（@exr:cms-archimedes）得出。
:::

由@prop:rvd-gallery，$\mathbb{E} \, \theta_1^2 = \frac1n$。所以典型点的高度量级为$1/\sqrt n$，而固定宽度的球带对大$n$来说很宽。

赤道并不特殊。对于单位向量$u_1, \ldots, u_N$，由并集界可知，$\theta$落在所有$N$条带$\lvert \langle \xi, u_j \rangle \rvert \le \varepsilon$中的概率至少为$1 - 2N e^{-n\varepsilon^2/2}$。当$\varepsilon < 1$时，没有任何点$\theta$同时落在所有$u$的带中，因为$u = \theta$满足$\langle \theta, u \rangle = 1$。

::: check chk:cms-opening
1. 当$n = 1$时，@eq:cms-cap说明了什么？球冠的测度是多少？
2. 对于哪些$n$，@eq:cms-cap给出的带有$\varepsilon = \frac1{10}$的球冠测度至多为$10^{-6}$？
3. 为什么证明中的第一个球不包含当$\varepsilon > 1/\sqrt2$时的锥体？
:::
