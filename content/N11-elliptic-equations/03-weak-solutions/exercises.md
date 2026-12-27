---
title: 练习
---

若无特别说明，$U$是$\mathbb{R}^n$的非空开子集，且$L$具有有界系数，一致椭圆。

::: exercise exr:ewk-form {level=1}
写出$-\Delta u + x \cdot \nabla u + 2u = f$在球$B_1 \subset \mathbb{R}^n$中的狄利克雷问题的弱形式。计算$a(u, u)$，并证明当$n \le 4$时该形式在$H_0^1(B_1)$上是强制的。
:::

::: exercise exr:ewk-matrix {level=1}
求出使$A = \begin{pmatrix} 2 & 1 \\ 1 & 2 \end{pmatrix}$成立的最佳$a_0$和$a_1$。画出椭圆$A \xi \cdot \xi = 1$。给定斜率$|\nabla u|$，哪个方向的通量最大？
:::

::: exercise exr:ewk-three-layers {level=1}
一堵墙由$0.1$m 的砖、$0.2$m 的泡沫和$0.1$m 的砖构成。导热系数分别为$0.5$和$0.04$W/(m K)。两侧面的温度分别为$20$℃和$0$℃。求热通量及各接缝处的温度。只由砖构成、热通量相同的墙有多厚？
:::

::: exercise exr:ewk-neumann-line {level=1}
对于哪些$k$，方程$-u'' = x^2 + k$在$(0, 1)$上有满足$u'(0) = 0$和$u'(1) = 1$的解？使用@eq:ewk-compatibility，然后求出所有解。
:::

::: exercise exr:ewk-classical {level=2}
证明@prop:ewk-classical的逆命题。设$A$属于类$C^1$，且$b$、$c$和$f$连续，$u \in H^1(U)$属于类$C^2$。若$u$是$Lu = f$的弱解，则该方程在$U$的每一点上成立。
:::

::: exercise exr:ewk-drift {level=2}
设$U$有界，且$b$在$\bar U$上属于类$C^1$，其中$\operatorname{div} b \le 2c$位于$U$。证明：对每个$\ell \in H^{-1}(U)$，无论$b$多大，$Lu = \ell$在$H_0^1(U)$中恰有一个弱解。为何具有$\operatorname{div} b = 0$的场在能量中无害？
:::

::: exercise exr:ewk-dual {level=2}
设$U$有界，且$\ell \in H^{-1}(U)$。

1. 证明@prop:ewk-dual的第3部分：存在$F \in L^2(U; \mathbb{R}^n)$，使得对所有$v \in H_0^1(U)$都有$\ell(v) = \int_U F \cdot \nabla v \, dx$。
2. 证明：在所有这样的$F$中，场$\nabla w$（其中$-\Delta w = \ell$，$w \in H_0^1(U)$）在$L^2$中的范数最小。
:::

::: exercise exr:ewk-disc {level=2}
在单位圆盘内设$A = k I$，在平面其余部分设$A = I$，且$k > 0$。求方程$\operatorname{div}(A \nabla u) = 0$的弱解，在圆盘内形如$u = \gamma x_1$，在圆盘外形如$u = x_1 + \beta \frac{x_1}{|x|^2}$。圆盘内的通量比远处的通量大多少倍？当$k \to \infty$时会怎样？
:::

::: exercise exr:ewk-compact-solution {level=2}
设$U$有界且$N = \{0\}$。设$f_k \rightharpoonup f$在$L^2(U)$中弱收敛，并设$u_k, u \in H_0^1(U)$分别是$Lu_k = f_k$和$Lu = f$的弱解。证明$u_k \to u$在$H^1(U)$的范数意义下成立。
:::

::: exercise exr:ewk-mixed {level=2}
设$U$为连通利普希茨区域，$A$如@eq:ewk-elliptic中所述，且$\Gamma_0 \subset \partial U$具有正的曲面测度。设$V = \{ v \in H^1(U) : Tv = 0 \text{ almost everywhere on } \Gamma_0 \}$。

1. 证明存在常数$C$，使得对所有$v \in V$有$\lVert v \rVert \le C \lVert \nabla v \rVert$。用反证法，并利用紧性。
2. 证明：对$f \in L^2(U)$和$h \in L^2(\partial U)$，存在唯一的$u \in V$，使得对所有$v \in V$都有$\int_U A \nabla u \cdot \nabla v \, dx = \int_U f v \, dx + \int_{\partial U} h v \, dS$。若该解光滑，它满足哪些边界条件？
:::

::: exercise exr:ewk-robin {level=3}
设$U$为一个连通的利普希茨域，$f \in L^2(U)$和$h = 0$位于@eq:ewk-robin中。

1. 证明对所有$\kappa \in L^\infty(\partial U)$，当$\kappa \ge 0$几乎处处不为$0$时，@prop:ewk-robin成立。
2. 对于常数$\kappa > 0$，设$u_\kappa$为解。证明对于$\kappa \to \infty$，它在$H^1(U)$中收敛于狄利克雷问题的解。
:::

::: exercise exr:ewk-weak-coefficients {level=3}
设$A_k(x) = 1 + \frac12 \sin(2\pi k x)$在$(0, 1)$上，设$u_k \in H_0^1(0, 1)$为$-(A_k u_k')' = f$在$f \in L^2(0, 1)$下的解。

1. 证明 $A_k \rightharpoonup 1$在 $L^2(0, 1)$中弱收敛，但 $u_k$一致收敛于 $-\frac{\sqrt 3}{2} u'' = f$的解。
2. 证明：除非$f = 0$成立，否则$u_k$在$H^1(0, 1)$的范数下不收敛。
:::

::: exercise exr:ewk-critical-potential {level=3}
设$n \ge 3$，设$U$有界，$b = 0$和$c \in L^{n/2}(U)$不一定有界。

1. 证明 $\int_U |c u v| \, dx \le C \lVert c \rVert_{L^{n/2}(U)} \lVert \nabla u \rVert \, \lVert \nabla v \rVert$ 对于 $u, v \in H_0^1(U)$。
2. 对每一个$\varepsilon > 0$，存在一个$C_\varepsilon$，使得$\int_U |c| u^2 \, dx \le \varepsilon \lVert \nabla u \rVert^2 + C_\varepsilon \lVert u \rVert^2$成立于$u \in H_0^1(U)$。因此，@thm:ewk-fredholm在$L$上成立。
3. 哪些功率允许在 $B_1$ 上启用 $c(x) = -|x|^{-s}$？
:::

::: exercise exr:ewk-poisson-ratio {level=3}
设$U \subset \mathbb{R}^2$有界，$0 \le \sigma < 1$，且设$D^2 u : D^2 v = \sum_{i,j} \partial_{ij} u \, \partial_{ij} v$。支撑板问题是求$u \in V = H^2(U) \cap H_0^1(U)$。
$$ \int_U \big( \sigma \, \Delta u \, \Delta v + (1 - \sigma) \, D^2 u : D^2 v \big) \, dx = \int_U f v \, dx \qquad \text{for all } v \in V . $$

1. 证明它对每个$f \in L^2(U)$恰好有一个解。
2. 设$U$为单位圆盘，$f = 1$。假设$u$在$\bar U$上光滑，且仅依赖于$r$。证明自然边界条件为$u_{rr} + \sigma u_r = 0$，并求出$u$。
3. 将$\sigma = 0.3$在中心处的挠度与固定板进行比较。
:::

::: exercise exr:ewk-lax-milgram {level=4 source=laxmilgram1954}
兰兰和米尔格拉姆运用了他们的关于抛物型方程的定理。设$L$如@thm:ewk-existence所述，其中$\beta$来自@lem:ewk-energy。

1. 设 $h > 0$ 与 $h \beta < 1$。证明对每个 $f \in L^2(U)$，存在唯一的 $u \in H_0^1(U)$ 满足 $u + h L u = f$，且 $\lVert u \rVert \le \frac{1}{1 - h\beta} \lVert f \rVert$。我们记作 $u = (1 + hL)^{-1} f$。
2. 兰兰用于求解$u_t + L u = 0$的隐式欧拉法需要$m$步，每步大小为$\frac tm$。证明当$m > \beta t$时，结果$u_m = (1 + \frac tm L)^{-m} u_0$满足$\lVert u_m \rVert \le (1 - \frac{\beta t}{m})^{-m} \lVert u_0 \rVert$。当$m \to \infty$趋近于无穷大时，该上界趋于何值？
3. 设$U$有界且$L = -\Delta$。利用@thm:psv-eigenfunctions的特征函数，证明对所有$m \ge 1$、$t > 0$和$u_0 \in L^2(U)$，有$\lVert u_m - e^{t\Delta} u_0 \rVert \le \frac 4m \lVert u_0 \rVert$。其中$e^{t \Delta} u_0 = \sum_k e^{-t\lambda_k} (u_0, w_k) \, w_k$表示以$w_k$为正交归一基的特征函数。
:::

::: exercise exr:ewk-garding {level=4 source=garding1953}
戈丁不等式是@lem:ewk-energy适用于任意阶方程。设$U$有界，$m \ge 1$，且$a_{\alpha\gamma}$在$\bar U$上对所有阶数为$\alpha, \gamma$的多重指标$m$连续。假设$\sum_{\alpha, \gamma} a_{\alpha\gamma}(x) \, \xi^{\alpha + \gamma} \ge a_0 |\xi|^{2m}$对所有$x \in \bar U$和$\xi \in \mathbb{R}^n$成立，且$a_0 > 0$。设
$$ a(u, v) = \sum_{\alpha, \gamma} \int_U a_{\alpha\gamma} \, \partial^\alpha u \, \partial^\gamma v \, dx , \qquad |u|_m^2 = \sum_{|\alpha| = m} \lVert \partial^\alpha u \rVert^2 . $$

1. 设$a_{\alpha\gamma}$为常数。通过傅里叶变换证明$a(u, u) \ge a_0 |u|_m^2$对$u \in C_c^\infty(U)$成立。
2. 存在一个$r > 0$，对所有$u \in C_c^\infty(U)$，其在半径为$r$的球内的支撑区域成立，且具有$a(u, u) \ge \frac{a_0}{2} |u|_m^2$。
3. 对每一个$\varepsilon > 0$，都存在一个$C_\varepsilon$，满足$\lVert u \rVert_{H^{m-1}(U)}^2 \le \varepsilon |u|_m^2 + C_\varepsilon \lVert u \rVert^2$，且适用于$u \in C_c^\infty(U)$。
4. 证明存在一个常数$C$，使得$a(u, u) \ge \frac{a_0}{4} |u|_m^2 - C \lVert u \rVert^2$对所有$u \in H_0^m(U)$成立。取光滑函数$\eta_j$，其支撑域很小，并在$\bar U$上满足$\sum_j \eta_j^2 = 1$。
:::

::: exercise exr:ewk-fem-order {level=2 compute=true}
计算$-\Delta u = 1$在步长为$\frac1m$的网格上（$m = 4, 8, 16, 32, 64$）的有限元解的$E_m = \lVert \nabla u_\mathcal{T} \rVert^2$，先在单位正方形上，然后在 L 形区域$(-1, 1)^2 \setminus \big( [0, 1) \times (-1, 0] \big)$上。观察$E_m$相邻增量的比值。如果误差恰好是$h$阶，那么根据@thm:ewk-fem的第 2 部分，你预期得到哪个比值？对于 L 形区域，你得出什么结论？
:::

::: exercise exr:ewk-lean-energy {level=2 lean=true}
在Lean中证明不等式@eq:ewk-young，以及由它推导出@lem:ewk-energy的步骤：若$a_0 > 0$和$a_0 G^2 - B G m \le a$对实数成立，则$\frac{a_0}{2} G^2 \le a + \frac{B^2}{2 a_0} m^2$成立。
:::

## 谈谈它

- 朋友说：“弱解只是近似解。” 你如何回答？
- 哪些边界条件属于空间，哪些来自方程？通过梁和墙找出规律。
- 为什么唯一性足以保证存在性是件好事？对于那些不是“恒等式加紧致项”形式的、未知量为无穷多个的方程，这一点在哪里失效？
- 项目：使用两种材料的板材搭建一堵墙，例如木材和泡沫。用廉价传感器测量接缝处的温度，并求出导热系数的商。
