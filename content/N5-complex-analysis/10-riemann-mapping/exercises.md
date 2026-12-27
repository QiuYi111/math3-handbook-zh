---
title: 练习
---

::: exercise exr:rmt-locally-bounded {level=1}
下列族中哪些在$\mathbb{D}$上局部有界？(a) $\{ z^n : n \ge 1 \}$；(b) $\{ n z^n : n \ge 1 \}$；(c) $\{ n z : n \ge 1 \}$；(d) 满足$|c| \le 1$的映射$\frac{c}{1 - z}$。
:::

::: exercise exr:rmt-normal-which {level=1}
证明族$\{ z^n : n \ge 1 \}$在$\mathbb{D}$上正规，在$\{ |z| > 1 \}$上不正规。它在圆盘$D(1, \frac12)$上正规吗？
:::

::: exercise exr:rmt-half-planes {level=1}
求右半平面$\{ \operatorname{Re} z > 0 \}$以$1$为基点的黎曼映射。比较其在$1$处的共形半径与@eq:rmt-conformal-radius的界限。
:::

::: exercise exr:rmt-bounded-compact {level=2}
设$U$为一个区域。证明$\{ f \in H(U) : |f(z)| \le 1 \text{ for all } z \in U \}$按度量@eq:rmt-metric是$H(U)$的紧子集。
:::

::: exercise exr:rmt-slit-plane {level=2}
证明：$f(z) = \frac{\sqrt{z} - 1}{\sqrt{z} + 1}$（取主平方根）是$\mathbb{C} \setminus (-\infty, 0]$以$1$为基点的黎曼映射，并且$f'(1) = \frac14$。
:::

::: exercise exr:rmt-plane-not-disc {level=2}
1. 用刘维尔定理证明$\mathbb{C}$与$\mathbb{D}$不共形等价。
2. 证明$\mathbb{D} \setminus \{ 0 \}$与$\mathbb{D}$不共形等价。提示：将共形映射$g \colon \mathbb{D} \setminus \{ 0 \} \to \mathbb{D}$延拓至$0$。
:::

::: exercise exr:rmt-positive-real {level=2}
设$\mathcal{P}$为在$\mathbb{D}$上满足$\operatorname{Re} f > 0$和$f(0) = 1$的全纯函数$f$组成的族。证明对$f \in \mathcal{P}$有$|f(z)| \le \frac{1 + |z|}{1 - |z|}$，且$\mathcal{P}$是正规族。
:::

::: exercise exr:rmt-annulus {level=2}
设$A = \{ 1 < |z| < 2 \}$。不用@thm:rmt-simply-connected证明：在$A$上不存在满足$g(z)^2 = z$的全纯函数$g$。提示：沿圆周$|z| = \frac32$对$g'/g$积分。
:::

::: exercise exr:rmt-conformal-radius {level=2}
求 (a) 带状区域$\{ 0 < \operatorname{Im} z < \pi \}$在$\frac{i\pi}{2}$处的黎曼映射与共形半径，以及 (b) 象限区域$\{ \operatorname{Re} z > 0, \operatorname{Im} z > 0 \}$在$1 + i$处的黎曼映射与共形半径。检验@eq:rmt-conformal-radius中的界。
:::

::: exercise exr:rmt-real-symmetric {level=2}
设$U \ne \mathbb{C}$是单连通的，且对所有$z \in U$有$\bar z \in U$，设$a \in U$为实数。证明以$a$为基点的黎曼映射满足$f(\bar z) = \overline{f(z)}$，且$f$在$U \cap \mathbb{R}$上为实数。
:::

::: exercise exr:rmt-montel-converse {level=2}
证明$H(U)$中的正规族局部有界。
:::

::: exercise exr:rmt-vitali {level=3}
设 $(f_n)$ 是 $H(U)$ 中的一个局部有界序列，$U$ 是一个区域，且假设对集合 $E \subseteq U$ 中的每个 $z$，$\lim f_n(z)$ 在 $U$ 中存在一个聚点。证明 $(f_n)$ 在 $U$ 上局部一致收敛。这就是 Vitali 定理。
:::

::: exercise exr:rmt-automorphisms {level=3}
设$U \ne \mathbb{C}$单连通，$a \in U$，$f$是以$a$为基点的黎曼映射。

1. 证明$U$的自同构是形如$f^{-1} \circ T \circ f$的映射，其中$T$是$\mathbb{D}$的自同构。
2. 证明：兰兰是$U$的一个满足$S(a) = a$的自同构，且存在某个实数$\theta$，使得$S$等于$f^{-1}(e^{i\theta} f)$；若同时满足$S'(a) > 0$，则$S$为恒等变换。
3. 证明$U$的自同构作用在$U$上是传递的。
:::

::: exercise exr:rmt-quarter {level=4 source=bieberbach1916}
本题证明科贝四分之一定理。

1. 设$g(z) = z + b_0 + \sum_{n \ge 1} b_n z^{-n}$在$\{ |z| > 1 \}$上单射且全纯。圆$|z| = r > 1$的像围成一个面积为$\frac{1}{2i} \oint \bar g \, dg$的区域。证明该面积等于$\pi \big( r^2 - \sum_n n |b_n|^2 r^{-2n} \big)$，并由此推出$\sum_n n |b_n|^2 \le 1$。
2. 设$f(z) = z + a_2 z^2 + \dots$在$\mathbb{D}$上是单叶的。证明$h(z) = z \sqrt{f(z^2)/z^2}$是一个奇单叶函数，并将第1部分应用于$g(z) = 1/h(1/z)$得到$|a_2| \le 2$。
3. 设 $w \notin f(\mathbb{D})$。将第2部分应用于 $\frac{w f}{w - f}$，推导出 $|w| \ge \frac14$。
:::

::: exercise exr:rmt-caratheodory {level=4 source=caratheodory1913}
设$U$为若尔当曲线$J$的内部，$g \colon \mathbb{D} \to U$为共形映射。设$|z_0| = 1$，$0 < \delta < 1$，并设$L(\rho)$为$g$对弧$C_\rho = \{ |z - z_0| = \rho \} \cap \mathbb{D}$的像的长度。

1. 证明$\int_\delta^{\sqrt\delta} L(\rho)^2 \frac{d\rho}{\rho} \le \pi \operatorname{area}(U)$，并由此推出某个$\rho \in (\delta, \sqrt\delta)$满足$L(\rho)^2 \le \frac{2\pi \operatorname{area}(U)}{\log(1/\delta)}$。
2. 利用第1部分证明$g$在$\mathbb{D}$上一致连续，从而可连续延拓到$\bar{\mathbb{D}}$。可以使用：对每个$\varepsilon > 0$，存在$\eta > 0$，使$J$中距离小于$\eta$的两点把$J$分成两段弧，其中一段的直径小于$\varepsilon$。
:::

::: exercise exr:rmt-square-compute {level=2 compute=true}
1. 计算 $K = \int_0^1 (1 - t^4)^{-1/2} \, dt$ 和 $\int_0^1 (1 + t^4)^{-1/2} \, dt$，保留六位数字，并验证第二个结果为 $K/\sqrt{2}$。用 @eq:rmt-square 来解释这一现象。
2. 对正方形$Q$用 Go 包`riemannmap`分别运行$200$步和$400$步，检查区间包含$\sqrt{2} K$。
3. 设$1 - r_n \approx C/n$。根据@sec:rmt-computing中的表估计$C$，并估计得到宽度为$10^{-3}$的区间所需的步数。
:::

::: exercise exr:rmt-lean {level=2 lean=true}
在紧空间上，设一族取值于$\mathbb{C}$的有界连续函数逐点以$R$为界，且等度连续。证明它的闭包紧。使用`BoundedContinuousFunction.arzela_ascoli`。再证明开集上全纯函数的局部一致极限仍全纯，并用`TendstoLocallyUniformlyOn.differentiableOn`。
:::

::: lean exr:rmt-lean
:::
