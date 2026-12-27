---
title: 练习
---

::: exercise exr:conf-images {level=1}
1. 求直线$\operatorname{Im} z = 1$在$z \mapsto \frac{1}{z}$作用下的像。
2. 求单位圆在$T(z) = \frac{z + 1}{z - 2}$作用下的像，以及在$\mathbb{D}$作用下的像。
3. 求虚轴在$T(z) = \frac{z - 1}{z + 1}$下的像。
:::

::: exercise exr:conf-zero-one-inf {level=1}
求将$0, 1, \infty$映射到的莫比乌斯变换。

1. $i, -1, -i$;
2. $\infty, 0, 1$;
3. $1, 2, 3$.

每种情况写出一个行列式为$1$的矩阵。
:::

::: exercise exr:conf-fixed-types {level=1}
求不动点及其对应的映射类型，并求一个不动点处的乘数。

1. $T(z) = \frac{z}{2z + 1}$.
2. $T(z) = \frac{3z - 1}{z + 1}$.
3. $T(z) = \frac{iz + 1}{z + i}$.
4. $T(z) = 2z + 3$.
:::

::: exercise exr:conf-concyclic {level=2}
设$z, z_1, z_2, z_3$是$\mathbb{C}$中的互异点。

1. 证明 $\arg (z, z_1, z_2, z_3) = \arg \frac{z - z_1}{z - z_3} - \arg \frac{z_2 - z_1}{z_2 - z_3}$ 模 $2\pi$。
2. 利用圆周角定理，无需使用@thm:conf-circles即可证明：当四个点共圆时，交叉比为实数。
3. 证明当四个点共线时，交叉比是实数。
:::

::: exercise exr:conf-half-plane-disc {level=2}
1. 将$\mathbb{H}$共形映到$\mathbb{D}$且把$i$映到$0$的共形映射是$e^{i\theta} \frac{z - i}{z + i}$。
2. 求从$\mathbb{H}$到$\mathbb{D}$的共形映射，满足$f(i) = 0$和$f'(i) > 0$。
3. 求一个从右半平面到$\mathbb{D}$的共形映射，它把$1$映到$0$。
:::

::: exercise exr:conf-sector-power {level=2}
1. 求扇形$0 < \arg z < \frac{\pi}{4}$在$z^3$作用下的像，以及同一扇形去掉圆盘$\overline{\mathbb{D}}$后的像。
2. 将扇形区域$0 < \arg z < \frac{\pi}{4}$共形映射到区域$\mathbb{D}$，并将$e^{i\pi/8}$映射到$0$。
3. 将$\mathbb{C} \setminus [0, \infty)$共形映射到$\mathbb{D}$。
:::

::: exercise exr:conf-distance-zero-r {level=2}
1. 证明 $\int_0^r \frac{2 \, dt}{1 - t^2} = \log \frac{1 + r}{1 - r}$ 对于 $0 \le r < 1$，且这等于 $d(0, r)$。
2. 证明 $d(0, z) = d(0, |z|)$，并计算 $d(0, \frac{i}{2})$ 和 $d(\frac12, \frac{i}{2})$。
3. 证明 $d(0, r) + d(r, s) = d(0, s)$ 对于 $0 < r < s < 1$。
:::

::: exercise exr:conf-finite-order {level=2}
1. 设$T$为椭圆函数，其乘子为$e^{i\alpha}$。证明$T^n$恒等当且仅当$n \alpha$是$2\pi$的倍数。
2. 证明$T(z) = \frac{1}{1 - z}$满足$T^3 = \operatorname{id}$，并求其不动点及其迹。
3. 证明：若莫比乌斯变换由行列式为$1$、迹为$\tau$且满足$|\tau| < 2$的实矩阵表示，则它共轭于一个旋转。
:::

::: exercise exr:conf-sine-rectangle {level=2}
1. 证明：$\sin$把线段$\{ x + iy : -\frac{\pi}{2} \le x \le \frac{\pi}{2} \}$（其中$y > 0$）映成以$\pm 1$为焦点的椭圆的上半部分。
2. 求$\sin$将矩形$\{ -\frac{\pi}{2} < x < \frac{\pi}{2}, \ 0 < y < 1 \}$映射后的像。
3. 证明$J(z) = z + \frac1z$把圆环$\{ 1 < |z| < 2 \}$映到椭圆内部去掉线段$[-2, 2]$的集合上。
:::

::: exercise exr:conf-harmonic-measure {level=2}
设$u(z) = \frac{1}{\pi} \big( \arg (z - 1) - \arg (z + 1) \big)$在$\mathbb{H}$上，自变量为$(0, \pi)$。

1. 证明$u$调和且有界，在$(-1, 1)$上极限为$1$，在$|x| > 1$上极限为$0$。
2. 证明函数$u$的等值线是经过$-1$和$1$的圆弧。
:::

::: exercise exr:conf-schwarz-general {level=3}
证明 Schwarz 引理（@thm:conf-schwarz-lemma）的下列形式。

1. 若$f \colon \mathbb{D} \to \mathbb{D}$是全纯函数，在$0$处有阶数为$m$的零点，则$|f(z)| \le |z|^m$。
2. 若$f$在圆盘$|z| < R$上全纯，满足$|f| \le M$和$f(0) = 0$，则$|f(z)| \le \frac{M |z|}{R}$和$|f'(0)| \le \frac{M}{R}$。
3. 由第2部分推导出利奥维尔定理（@thm:cif-liouville）。
:::

::: exercise exr:conf-automorphisms-proof {level=3}
给出@thm:conf-disc-automorphisms的第二个证明。

1. 设$g$是$\mathbb{D}$的一个自同构，且满足$g(0) = 0$。将$|g'(0)| \le 1$作用于$g$和$g^{-1}$，并证明$|g'(0)| = 1$。
2. 以 Schwarz 引理中的等号成立情况结束 $f'(0)$ 的讨论，并按文本所述完成证明。
3. 证明：固定点$a$的$\mathbb{D}$的自同构是映射$\varphi_{-a} \circ (e^{i\theta} \varphi_a)$。
:::

::: exercise exr:conf-schwarz-pick-proof {level=3}
1. 详细证明@thm:conf-schwarz-pick，包括等号成立的情况。
2. 设$f \colon \mathbb{H} \to \mathbb{H}$为全纯函数。证明$\frac{|f'(z)|}{\operatorname{Im} f(z)} \le \frac{1}{\operatorname{Im} z}$利用柯西变换。
3. 设$f \colon \mathbb{D} \to \mathbb{D}$在$f(0) = \frac12$处全纯。证明$|f(z)| \le \frac{|z| + \frac12}{1 + \frac12 |z|}$。
:::

::: exercise exr:conf-symmetry-orthogonal {level=3}
设$C$为圆$|z - c| = R$，设$z \ne c$为圆$C$外一点。

1. 证明：以$m$为圆心、半径为$\rho$的圆与$C$相交于直角，当且仅当$|m - c|^2 = R^2 + \rho^2$成立。
2. 证明：每一个通过$z$和$z^* = c + \frac{R^2}{\overline{z - c}}$的圆都与$C$相交成直角，且$z^*$是除$z$外唯一具有这一性质的点。
3. 再从第2部分以及莫比乌斯变换保持圆和角度的事实出发，证明@thm:conf-symmetry。
:::

::: exercise exr:conf-lorentz {level=4 source=needham2023}
以埃尔米特矩阵$X = \begin{pmatrix} t + w & x + iy \\ x - iy & t - w \end{pmatrix}$在时空中的一个点$(t, x, y, w)$来表征，使得$\det X = t^2 - x^2 - y^2 - w^2$。

1. 设$A$为一个复$2 \times 2$矩阵，满足$\det A = 1$。证明$X \mapsto A X A^*$是保持行列式的埃尔米特矩阵的线性映射，且为洛伦兹变换。
2. 从原点出发的光线是由行列式为$0$的矩阵$X = \binom{\xi}{\eta} \binom{\xi}{\eta}^*$表示的。证明$A$对这些光线的作用，等同于莫比乌斯映射$T_A$对$\frac{\xi}{\eta} \in \hat{\mathbb{C}}$的作用，因此每个洛伦兹变换都在方向球面（即天空）上作为莫比乌斯映射起作用。
:::

::: exercise exr:conf-lemniscate {level=4 source=driscolltrefethen2002}
设$\varpi = 2 \int_0^1 \frac{dt}{\sqrt{1 - t^4}}$为双纽线常数。

1. 证明$f(z) = \int_0^z \frac{d\zeta}{\sqrt{1 - \zeta^4}}$将线段$[0, 1]$和$[0, i]$分别映射到$[0, \frac{\varpi}{2}]$和$[0, \frac{i\varpi}{2}]$，且$f(iz) = i f(z)$。
2. Schwarz-Christoffel 公式的圆盘形式具有$f'(z) = A \prod (1 - \frac{z}{z_k})^{-\alpha_k}$，其预顶点$z_k$位于单位圆上。由此说明为何$f$将$\mathbb{D}$映射为顶点是$\pm \frac{\varpi}{2}$和$\pm \frac{i\varpi}{2}$的正方形。
3. 写出两个包含$t = \sin u$的积分，并证明$K(\frac{1}{\sqrt2}) = \sqrt2 \int_0^{\pi/2} \frac{du}{\sqrt{1 + \cos^2 u}} = \frac{\varpi}{\sqrt2}$，其中$K$等于@eq:conf-k。使用@alg:conf-schwarz-christoffel程序计算$\varpi = 2.6221$。
:::

::: exercise exr:conf-three-points-compute {level=2 compute=true}
使用程序@alg:conf-three-points。

1. 求将$1, i, -1$映射到$0, 1, \infty$的矩阵，并验证其在三个点上的取值。
2. 计算 $(z, 1, i, -1)$ 对于 $z = -i$、$z = 2$ 和 $z = \frac{1 + i}{2}$ 的值，判断其中哪些点位于单位圆上。
3. 取一个随机的莫比乌斯变换 $T$ 和四个随机点，数值上验证 @thm:conf-cross-ratio。舍入误差有多大？
:::

::: exercise exr:conf-lean {level=2 lean=true}
Mathlib 将 Schwarz 引理表述为 `Complex.norm_le_norm_of_mapsTo_ball`：如果 `f` 在 `ball 0 R` 上复可微，将它映射到 `closedBall 0 R` 中，并且 `f 0 = 0`，那么对 `‖z‖ < R`，有 `‖f z‖ ≤ ‖z‖`。

1. 在 Lean 中陈述关于 $R = 1$ 的 @thm:conf-schwarz-lemma，并用这条引理证明它。
2. 为什么$f$将开圆盘映射到闭圆盘就足够了？
3. 陈述并证明$|f'(0)| \le 1$，使用`Complex.norm_deriv_le_one_of_mapsTo_ball`。
:::

::: lean exr:conf-lean
:::
