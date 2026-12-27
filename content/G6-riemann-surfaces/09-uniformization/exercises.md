---
title: 练习
---

::: exercise exr:unfm-automorphisms {level=1}
1. 求$\mathbb{C}$的所有与$T(z) = z + 1$可交换的自同构。
2. 求$\mathbb{C} \setminus \{ 0 \}$的所有自同构。使用覆盖映射$z \mapsto e^{2 \pi i z}$和@thm:unfm-quotients第 3 部分的证明。
:::

::: exercise exr:unfm-green-examples {level=1}
1. 对于$a \in \mathbb{D}$、$a \neq 0$，求$G_a(0)$。证明每条水平曲线$G_a = t$（其中$t > 0$）都是一个圆。
2. 求$\mathbb{C} \setminus (- \infty, 0]$的格林函数，奇点为$1$。
:::

::: exercise exr:unfm-curvature-examples {level=1}
求这些度量的曲率。

1. $\mathbb{C} \setminus \{ 0 \}$上的$|z|^a \, |dz|$，其中$a$为实数。
2. $\mathbb{C}$上的度量$e^{|z|^2} \, |dz|$。
3. $\frac{|dz|}{\cos x}$在带域$|x| < \frac{\pi}{2}$上，其中$z = x + iy$。
:::

::: exercise exr:unfm-classify {level=1}
这些曲面各由哪个模型覆盖？

1. $\mathbb{D} \setminus \{ 0 \}$.
2. $\mathbb{C} \setminus \mathbb{Z}$.
3. 在$\mathbb{P}^2$中的光滑平面四次曲线$x^4 + y^4 + z^4 = 0$。
4. 曲线 $xy = 1$在 $\mathbb{C}^2$中。
:::

::: exercise exr:unfm-plane-not-disc {level=2}
给出三个证明，说明$\mathbb{C}$与$\mathbb{D}$不双全纯等价，且不使用整函数的刘维尔定理：

1. 利用格林函数；
2. 利用自同构：证明$\mathbb{C}$的任意两个无不动点的自同构可交换，并证明这一结论对$H$不成立；
3. 利用度量：证明$\mathbb{C}$上没有共形度量以$\mathbb{C}$的全体自同构为等距变换。
:::

::: exercise exr:unfm-smooth-subharmonic {level=2}
1. 设$u$是$X$上的光滑实值函数，在每张坐标图中满足$\Delta u \geq 0$。证明$u$是次调和的。对于闭坐标圆盘$B$，考察$u - u_B + \varepsilon |z|^2$。
2. 设$f$在$X$上全纯。在局部坐标下计算$\Delta \log(1 + |f|^2)$。
3. 再次推导：紧致黎曼面上的全纯函数是常数。
:::

::: exercise exr:unfm-no-green {level=2}
不用@thm:unfm-green证明这些曲面没有格林函数。

1. 一个紧致的黎曼面。观察最小值。
2. 平面$\mathbb{C}$。将正的$h$与$\log(R/|z|)$比较。
:::

::: exercise exr:unfm-flat-cylinder {level=2}
设$X = \mathbb{C} \setminus \{ 0 \}$，其覆盖映射为$\pi(z) = e^z$。

1. 求在$X$上的具有$\pi^* m = |dz|$的共形度量$m$。
2. 求圆$|w| = r$的周长和环域$1 < |w| < R$的面积。在这个度量下，$X$是什么样子？
3. 对覆盖映射$z \mapsto e^{2 \pi i z}$重复第 1 部分。对于非双曲曲面，这对@thm:unfm-curvature-metric的第 2 部分说明了什么？
:::

::: exercise exr:unfm-constant-maps {level=2}
1. 设$X$是不同构于$\mathbb{P}^1$的黎曼面。证明每个全纯映射$\mathbb{P}^1 \to X$都是常数。
2. 证明从环面到亏格为$g \geq 2$的紧致曲面的每一全纯映射都是常数。
:::

::: exercise exr:unfm-hyperbolic-maps {level=2}
1. 设$f \colon X \to Y$是双曲曲面之间的全纯映射，两曲面都带双曲度量。证明对$X$中的每条分段光滑路径$\gamma$，$f \circ \gamma$的长度不超过$\gamma$的长度。
2. 证明$\mathbb{D} \setminus \{ 0 \}$的双曲度量是$\frac{|dw|}{|w| \log(1/|w|)}$。
3. 求圆$|w| = r$在此度量下的长度，以及当$r \to 0$时的极限。
:::

::: exercise exr:unfm-prove-perron {level=3}
证明 @thm:unfm-perron。设 $\mathcal{F}$ 是定义在 $W$ 上的佩龙族，其包络为 $s$，且 $B \subset W$ 为一个闭坐标圆盘。

1. 对于$x_0 \in \operatorname{int} B$，在$\mathcal{F}$中找出一个在$\operatorname{int} B$上是调和的、且在$x_0$处极限为$s(x_0)$的递增数列。
2. 设 $s(x_0) < \infty$。证明数列的极限 $w$ 在 $\operatorname{int} B$ 的全体上为 $s$。
3. 完成证明。
:::

::: exercise exr:unfm-prove-uniformization {level=3}
设$X$是具有格林函数的单连通黎曼面。证明$X$与$\mathbb{D}$双全纯等价。

1. 构造$f_p \colon X \to \mathbb{D}$，使得$|f_p| = e^{-G_p}$。
2. 证明 $G_p(q) = G_q(p)$ 对于 $p \neq q$。
3. 证明$f_p$是单射，并完成证明。
:::

::: exercise exr:unfm-prove-picard {level=3}
1. 证明 @thm:unfm-picard。
2. 设$f$为整函数，使得$f \circ f$没有不动点。证明$f(z) = z + b$，其中$b \neq 0$。考察$h(z) = \frac{f(f(z)) - z}{f(z) - z}$。
:::

::: exercise exr:unfm-curvature-comparison {level=3}
1. 设$\lambda \, |dz|$是$\mathbb{D}$上的共形度量，在每一点曲率为$K \leq -1$。证明$\lambda(z) \leq \frac{2}{1 - |z|^2}$。对于$r < 1$，在$|z| < r$上，于$\lambda/\lambda_r$的最大值处比较$\lambda$与$\lambda_r(z) = \frac{2r}{r^2 - |z|^2}$。
2. 设$X$是紧致的。证明常数曲率$-1$的共形度量在$X$上至多有一个。
:::

::: exercise exr:unfm-exhaustion {level=4 source=koebe1907}
设$X$是具有格林函数的单连通开集$\Omega_1 \subset \Omega_2 \subset \cdots$的并集。科贝发现，$X$的映射是来自各集合$\Omega_n$上映射的极限。设$p \in \Omega_1$，并设$z$是一个坐标图，带有$z(p) = 0$。

1. 证明存在双全纯映射$f_n \colon \Omega_n \to \{ |w| < R_n \}$，满足$f_n(p) = 0$和$\frac{d f_n}{dz}(p) = 1$，且满足$R_1 \leq R_2 \leq \cdots$。
2. $|\zeta| < R$上满足$F(0) = 0$和$F'(0) = 1$的单射全纯函数$F$满足$|F(\zeta)| \leq \frac{R^2 |\zeta|}{(R - |\zeta|)^2}$。你可以不加证明地使用这一结论。证明$(f_n)$的一个子列在$X$上收敛，且在紧集上一致收敛到单射全纯函数$f$。
3. 证明$X$双全纯同构于$\mathbb{C}$或$\mathbb{D}$。
:::

::: exercise exr:unfm-algebraic-functions {level=4 source=poincare1883}
庞加莱1883年定理指出，一个多值函数$y$，自变量为$x$，可用第三个变量的两个单值函数来表示。设$F(x, y)$是关于$y$的正次数不可约多项式，设$X$是它来自@thm:brc-algebraic-function的曲面。

1. 证明存在模型$M$和$M$上的亚纯函数$x(t)$、$y(t)$，满足$F(x(t), y(t)) = 0$。证明它们在$M$的自同构群$\Gamma \cong \pi_1(X)$下不变，且该群的作用没有不动点。
2. 如果$X$的亏格是$0$，$x(t)$和$y(t)$是什么类型的函数？如果它的亏格是$1$呢？
3. 设$X$的亏格为$g \geq 2$，设$x(t)$、$y(t)$是$\mathbb{C}$上的亚纯函数，且满足$F(x(t), y(t)) = 0$。证明二者都是常数。
:::

::: exercise exr:unfm-compute {level=2 compute=true}
使用`uniformize`包中的`Green`函数，容差设为$10^{-9}$。

1. 设$n = 80$。求单位圆盘以及整个正方形在点$(\frac{1}{2}, 0)$处的值。为什么第二个值在方法误差范围内必定更大？
2. 以网格的步长为长度单位，于是单位圆盘的半径为$n/2$。求距中心四个步长的圆盘在$n = 20$、$40$、$80$处的值。你看到了$\mathbb{C}$的什么性质？
:::

::: exercise exr:unfm-lean {level=2 lean=true}
在 Lean 中证明$\exp$是从$\mathbb{C}$到$\mathbb{C} \setminus \{ 0 \}$的覆盖映射，并求其纤维。第一个结论在 Mathlib 中。

```lean
import Mathlib.Analysis.Complex.CoveringMap

example : IsCoveringMap
    (fun z : ℂ ↦ (⟨Complex.exp z, z.exp_ne_zero⟩ : {z : ℂ // z ≠ 0})) := by
  sorry

example (z w : ℂ) : Complex.exp z = Complex.exp w ↔
    ∃ n : ℤ, z = w + n * (2 * Real.pi * Complex.I) := by
  sorry
```
:::
