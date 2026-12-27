---
title: 练习
---

::: exercise exr:rmet-sphere-matrix {level=1}
计算$S^2$在球坐标$(\theta, \varphi) \mapsto (\sin\theta\cos\varphi, \sin\theta\sin\varphi, \cos\theta)$下的圆度量矩阵$(g_{ij})$。通过@eq:rmet-change转换到立体投影坐标$u + iv = \cot\frac{\theta}{2} \, e^{i\varphi}$。
:::

::: exercise exr:rmet-three-circles {level=1}
计算在$S^2$中与一个点的距离为$1$的点的圆，在$\mathbb{R}^2$中和在$\mathbb{H}^2$中的长度。
:::

::: exercise exr:rmet-saddle {level=1}
$z = xy$在$\mathbb{R}^3$中的图像按$(x, y) \mapsto (x, y, xy)$给出$\mathbb{R}^2$上的一个度量。求$(g_{ij})$和密度$\sqrt{\det(g_{ij})}$。
:::

::: exercise exr:rmet-double-sine {level=1}
度量$dr^2 + \sin^2(2r) \, d\theta^2$$0 < r < \frac{\pi}{2}$在$r = 0$处是否光滑？它在$r = 0$附近看起来像哪个锥？
:::

::: exercise exr:rmet-inversion {level=2}
设$\iota(x) = \frac{x}{|x|^2}$定义在$\mathbb{R}^n \setminus \{0\}$上，并设$\bar{g}$为平直度量。证明$\iota^*\bar{g} = |x|^{-4} \bar{g}$。求$\mathbb{R}^n \setminus \{ 0 \}$上的函数$u$，使$\iota$是$e^{2u}\bar{g}$的等距映射。
:::

::: exercise exr:rmet-ball-volume {level=2}
证明$\mathbb{H}^3$中半径为$r$的球体积为$\pi(\sinh 2r - 2r)$。当$r$较小时以及当$r = 2$时，把它与$\mathbb{R}^3$中的球比较。
:::

::: exercise exr:rmet-lens-volume {level=2}
证明带有@sec:rmet-quotients中度量的透镜空间$L(p, q)$的体积为$\frac{2\pi^2}{p}$。由此得出：当$p \ne p'$时，$L(p, q)$和$L(p', q')$不是等距的。
:::

::: exercise exr:rmet-product-composition {level=2}
1. 设$\pi_i \colon M_i \to N_i$，$i = 1, 2$，是黎曼淹没。证明$\pi_1 \times \pi_2$对乘积度量也是黎曼淹没。
2. 设$\pi \colon M \to N$和$\rho \colon N \to P$是黎曼淹没。证明$\rho \circ \pi$也是黎曼淹没。
:::

::: exercise exr:rmet-hopf-volume {level=2}
在$S^3$上使用坐标$(z_1, z_2) = (\cos\chi \, e^{i\alpha}, \sin\chi \, e^{i\beta})$，其中$0 < \chi < \frac{\pi}{2}$，$0 < \alpha, \beta < 2\pi$。求$S^3$的度量和体积。然后在坐标$\chi$和$\alpha - \beta$下计算$\mathbb{C}P^1$的面积，并对霍普夫映射验证@prop:rmet-submersion-volume。
:::

::: exercise exr:rmet-torus-isometries {level=3}
设$\Lambda \subset \mathbb{R}^2$是一个格，其约化基$a, b$（@eq:rmet-reduced）满足$0 < 2\langle a, b \rangle < |a|^2 < |b|^2$。证明$\mathbb{R}^2/\Lambda$的每个等距变换都来自一个映射$x \mapsto \pm x + c$。对于$\langle a, b \rangle = 0$的矩形格，以及$2\langle a, b \rangle = |a|^2$或$|a| = |b|$的菱形格，会有什么变化？
:::

::: exercise exr:rmet-sl2 {level=3}
证明$SL(2, \mathbb{R})$不存在双不变的黎曼度量。
:::

::: exercise exr:rmet-so3-invariant {level=3}
设$g$是$S^2$上的黎曼度量，使得$SO(3)$中的每个旋转都是等距变换。证明$g$是圆度量的常数倍。
:::

::: exercise exr:rmet-berger {level=3}
设$X_1 = \begin{pmatrix} i & 0 \\ 0 & -i \end{pmatrix}$，$X_2 = \begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}$和$X_3 = \begin{pmatrix} 0 & i \\ i & 0 \end{pmatrix}$，是$SU(2)$在单位元处切空间的一组基。

1. 证明$SU(2)$上的每个左不变度量都与一个使$X_1, X_2, X_3$正交的左不变度量等距。
2. Berger 度量是满足$X_1, X_2, X_3$正交、且$|X_1| = \epsilon$和$|X_2| = |X_3| = 1$的度量。证明$SU(2)$中对角矩阵的右平移是等距变换，并且对每个$\epsilon$，$\frac12 H$是到$S^2(\frac12)$的黎曼淹没。求纤维的长度。
:::

::: exercise exr:rmet-cpn-isotropic {level=3}
每个矩阵$U(n + 1)$都给出$\mathbb{C}P^n$的一个等距变换，且这些等距变换在单位切向量上是传递的。因此$\mathbb{C}P^n$是齐次且各向同性的。
:::

::: exercise exr:rmet-isothermal {level=4 source=gauss1825}
设$g = E \, dx^2 + 2F \, dx \, dy + G \, dy^2$在$0 \in \mathbb{R}^2$附近具有实解析系数，并设$W = \sqrt{EG - F^2}$。证明在$0$附近存在坐标$(u, v)$，使$g = \lambda(du^2 + dv^2)$，其中$\lambda$是正函数。可以使用以下事实：若$\varphi$是复解析的，则微分方程$\frac{dx}{dy} = \varphi(x, y)$在$0$附近有解，而且这些解解析依赖于$y$和初值。
:::

::: exercise exr:rmet-revolution {level=4 source=engman2004}
设$g = dr^2 + f(r)^2 d\theta^2$，$0 < r < L$，是一个度量，它能像@sec:rmet-warped中那样延拓为$S^2$上的光滑度量。设$z$是$(0, L)$上的光滑函数，令$F(r, \theta) = (f(r)\cos\theta, f(r)\sin\theta, z(r))$。

1. 证明$F$恰好诱导出度量$g$，当且仅当$z'^2 = 1 - f'^2$。所以$|f'| \le 1$是存在这种曲面的必要条件。
2. 假设在两个中心处都有$K > 0$。证明存在一个$F$，满足$z' > 0$，它诱导出$g$，且其像与两个中心一起构成一个光滑紧致的曲面，当且仅当$|f'| < 1$在$(0, L)$上成立。
3. 证明 $\int_{r < s} K \, dV_g = 2\pi(1 - f'(s))$。给出一个度量 $g$，使得不存在 $F$。
:::

::: exercise exr:rmet-grid-error {level=2 compute=true}
用@alg:rmet-length-grid在$m = 5$和@sec:rmet-computing的网格下计算半平面中从$(-1, 1)$到$(1, 1)$的距离，并与$\operatorname{arcosh} 3$比较。然后取$m = 10$，用$200$步。误差缩小了多少倍？
:::

::: exercise exr:rmet-lean-speed {level=2 lean=true}
曲线$c(t) = \big( \frac{2t}{1 + t^2}, \frac{1 - t^2}{1 + t^2} \big)$位于单位圆上。手算证明其速度为$\frac{2}{1 + t^2}$。然后在 Lean 中证明两个导数及其平方和。
:::

## 谈谈它

- 一只动物生活在平直环面上，它能测量一米范围内的长度和角度。它能发现自己的世界不是平面吗？它必须走多远？
- 本章中的哪些度量可以看作你周围房间里的曲面？其他的度量你用什么来对应？
