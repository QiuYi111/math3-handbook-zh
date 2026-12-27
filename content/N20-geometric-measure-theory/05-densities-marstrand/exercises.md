---
title: 练习
---

这里$C$是三分康托集。在关于$C$的练习中，$\nu$是它的自然测度，并且$s = \log 2/\log 3$。

::: exercise exr:mdns-three-radii {level=1}
计算$q(0, r) = \nu(\overline{B}(0, r))/(2r)^s$在$r = \frac19$、$\frac29$和$\frac13$处的值。给出精确值，并保留四位小数。
:::

::: exercise exr:mdns-three-segments {level=1}
平面上有三条线段，它们有一个公共端点，且除此之外不相交。设$E$为它们的并集。求$\Theta^1(\mathcal{H}^1 \llcorner E, x)$在$E$上的每一点$x$处的值。$E$是否是正则的？
:::

::: exercise exr:mdns-point-mass {level=1}
对点质量$\mu$和$s > 0$计算$I_s(\mu)$。一个点质量与另一个有限测度之和能否具有有限能量？
:::

::: exercise exr:mdns-segment-projection {level=1}
设$A$为长度为$1$、方向为$\alpha$的线段。对每个$\theta \in [0, \pi)$，求$p_\theta(A)$的长度和维数。
:::

::: exercise exr:mdns-square-corner {level=2}
设$Q = [0, 1]^2$。求$\operatorname{Tan}(\mu, 0)$，分别对$Q$上的勒贝格测度和$Q$边界上的长度测度。这两种情形中，是否有一种的切测度是均匀的？
:::

::: exercise exr:mdns-line-uniform {level=2}
证明$\mathbb{R}$上每个$1$-均匀测度都是勒贝格测度的倍数。证明$\mathbb{Z}$上的计数测度是均匀分布的，但对任意$s > 0$都不是$s$-均匀的。
:::

::: exercise exr:mdns-uniform-support {level=2}
设$\nu$在$\mathbb{R}^n$上关于$s > 0$为$s$-均匀，其支撑为$S$。证明对所有$x \in S$和$r > 0$都有$0 < \mathcal{H}^s(S \cap \overline{B}(x, r)) < \infty$，并且$\dim_H S = s$。
:::

::: exercise exr:mdns-lower-upper {level=2}
证明对$\nu$-几乎处处的$x$，都有$\Theta_*^s(\mathcal{H}^s \llcorner C, x) \le 4^{-s}$。在那里，上密度与下密度至少相差多少倍？请使用在$m$之后连续出现很多个数字$0$的点。
:::

::: exercise exr:mdns-sum-uniform {level=2}
设$\nu_1$和$\nu_2$在$\mathbb{R}^n$上关于$s$均为均匀的。

1. 证明：若两个支撑相同，则$\nu_1 + \nu_2$是$s$-均匀的。
2. 设$n = 2$，$s = 1$，并设$\nu_i$是距离为$1$的两条平行线上线段的长度。这些线段长度之和是否均匀分布？它是否$1$-均匀？
3. 对两条相交的直线，回答同样的问题。
:::

::: exercise exr:mdns-energy-levels {level=2}
设$\mu$是$\mathbb{R}^n$上的有限Radon测度，$s > 0$。证明
$$ I_s(\mu) = s \int \int_0^\infty \frac{\mu(\overline{B}(x, r))}{r^{s+1}} \, dr \, d\mu(x) . $$
可得 $\Theta^s(\mu, x) = 0$ 对于 $\mu$-几乎处处 $x$ 若 $I_s(\mu) < \infty$。
:::

::: exercise exr:mdns-product-energy {level=2}
设$\mu$和$\nu$分别是$\mathbb{R}^n$和$\mathbb{R}^k$上的有限Radon测度，且$s, t > 0$。证明$I_{s+t}(\mu \times \nu) \le I_s(\mu) \, I_t(\nu)$。由此推出$\dim_H(A \times B) \ge \dim_H A + \dim_H B$，其中A、B是非空紧集。
:::

::: exercise exr:mdns-infinite-measure {level=2}
设$A$是一个Borel集，$\mu \ne 0$是有限Radon测度，满足$\mu(\mathbb{R}^n \setminus A) = 0$，且对某个$s > 0$有$I_s(\mu) < \infty$。证明$\mathcal{H}^s(A) = \infty$。
:::

::: exercise exr:mdns-four-corner {level=2 compute=true}
设$\lambda$是四角集$F$的自然测度，每个$k$级正方形上的质量为$4^{-k}$，并设$Q(r) = \lambda(\overline{B}(0, r))/(2r)$。

1. 证明 $Q(r/4) = Q(r)$ 对于 $r < 3$。
2. 证明$Q(\frac34) = \frac16$和$Q(\frac{\sqrt{17}}{4}) \ge \frac{3}{2\sqrt{17}}$。得出$F$在$0$处无密度。
3. 用程序求出$Q$的最小值和最大值，精确到三位小数；该程序统计球内的正方形，以及被圆周切过的正方形。
:::

::: exercise exr:mdns-cantor-energy {level=2}
证明对所有$x \in \mathbb{R}$和$r > 0$有$\nu(\overline{B}(x, r)) \le 4 r^s$。由此推出：当$0 < t < s$时$I_t(\nu) < \infty$，并有$I_s(\nu) = \infty$。
:::

::: exercise exr:mdns-plane-lines {level=3}
设$\nu$是$\mathbb{R}^2$上的$1$-均匀测度，常数为$c$，支撑集为$S$。证明$S$是一条直线，且$\nu = \frac c2 \mathcal{H}^1 \llcorner S$。设$0 \in S$。

1. 设$S$不在任何一条直线上。设$I(t) = \int e^{-t|z|^2} d\nu(z)$。证明对$y \in S$有$\int e^{-t|z|^2} e^{2t z \cdot y} \, d\nu(z) = e^{t|y|^2} I(t)$。把$t \to 0$展开，求一个向量$b$和一个迹为$1$的对称矩阵$M \ge 0$，使得对所有$y \in S$有$2 b \cdot y + y \cdot My = |y|^2$。
2. 可得$S$位于抛物线或两条平行线上。
3. 证明$\nu = \frac c2 \mathcal{H}^1 \llcorner S$，从而对所有$y \in S$和$r > 0$有$\mathcal{H}^1(S \cap \overline{B}(y, r)) = 2r$。排除这两种情形。
:::

::: exercise exr:mdns-frostman-line {level=3}
设$A \subset \mathbb{R}$为紧集，$0 < s \le 1$具有$\mathcal{H}^s_\infty(A) > 0$。设$\varphi(t) = \mathcal{H}^s_\infty(A \cap (-\infty, t])$。证明$\varphi$是定义在$A$上的测度$\mu$的分布函数，且对所有$x$和$r > 0$有$\mu(\overline{B}(x, r)) \le \omega_s r^s$。将其质量与@thm:mdns-frostman比较。
:::

::: exercise exr:mdns-lean {level=3 lean=true}
在 Lean 中使用 Mathlib。设`μ`是度量空间`X`上的测度。设对每个直径至多为`ε`的集合`U`有`μ U ≤ b * Metric.ediam U ^ d`，其中`ε > 0`，且`b`既不是`0`也不是`⊤`。证明对每个集合`E`有`μ E ≤ b * μH[d] E`，且当`μ E ≠ 0`时有`d ≤ dimH E`。
:::

::: exercise exr:mdns-lines-in-space {level=4 source=mattila1995}
设$A \subset \mathbb{R}^3$为紧集，对于单位向量$e \in S^2$，令$p_e(x) = x \cdot e$。设$\sigma$为$S^2$的表面测度。

1. 证明对$z \ne 0$和$0 < t < 1$有$\int_{S^2} |z \cdot e|^{-t} d\sigma(e) = \frac{4\pi}{1 - t} |z|^{-t}$。
2. 证明 $\dim_H p_e(A) = \min(\dim_H A, 1)$ 对于 $\sigma$ 几乎处处成立的 $e$。
3. 证明：当$\dim_H A > 1$成立时，$p_e(A)$在$\sigma$-几乎处处对$e$具有正长度。
4. 找出一个维数为$1$的紧集$A$，使得第2部分中例外的$e$构成的集合维数为$1$。
:::

## 谈谈它

1. 一位朋友说：“对分形而言，一个球的测度是$r^s$，相差一个常数。”这对哪些集合成立？Marstrand 定理又补充了什么？
2. 四角集和一条线段的维数都是$1$。本章哪些测量指标可以区分它们？
3. 将弗罗斯特曼引理与道路交通进行比较。容量是什么？覆盖是什么？

项目：从图像中选取一组点。给每个点相同的质量，以对数方式将球的质量与半径绘制成图，并寻找斜率。在哪些尺度上该斜率是合理的？
