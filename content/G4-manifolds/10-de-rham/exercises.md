---
title: 练习
---

::: exercise exr:drc-two-circles {level=1}
设$M$为两个圆的不交并。求$H^0(M)$和$H^1(M)$，并分别给出它们的一组基，每个基元写成显式形式的类。
:::

::: exercise exr:drc-winding-twice {level=1}
设 $\gamma(t) = (\cos 2t, \sin 2t)$对于 $t \in [0, 2\pi]$，是位于 $\mathbb{R}^2 \setminus \{0\}$中绕原点两周的闭合路径。从定义出发计算 $\int_\gamma d\theta$。然后设 $\omega$是定义在 $\mathbb{R}^2 \setminus \{0\}$上的闭合 $1$形式，且满足 $\int_{S^1} \omega = 1$。求 $\int_\gamma \omega$，无需计算。
:::

::: exercise exr:drc-circle-cube {level=1}
设$F(z) = z^3$在单位圆上。求$\deg F$有两种方法：一是用@eq:drc-degree与$\omega = d\theta$相乘，二是通过计算$1$的原像及其符号来求得。
:::

::: exercise exr:drc-punctured-plane {level=2}
不用@ex:drc-punctured，改用半平面上的原函数公式@eq:drc-ray-primitive来证明$H^1(\mathbb{R}^2 \setminus \{0\}) \cong \mathbb{R}$。

1. 设$\omega$是$\mathbb{R}^2 \setminus \{0\}$上的闭$1$形式，且$\int_{S^1} \omega = 0$。设$P(r, t) = (r\cos t, r\sin t)$定义在$(0, \infty) \times \mathbb{R}$上。证明：存在函数$g$满足$P^*\omega = dg$，其中@thm:drc-poincare-lemma。
2. 证明$g(r, t + 2\pi) = g(r, t)$，从而$g$是某个函数$f$的拉回，且$df = \omega$。
3. 由此得出$[\omega] \mapsto \int_{S^1} \omega$是同构。
:::

::: exercise exr:drc-antipodal-s2 {level=2}
设$a$为$S^2$上的对径映射，并设$\sigma = x \, dy \wedge dz + y \, dz \wedge dx + z \, dx \wedge dy$是它限制在$S^2$上得到的。

1. 证明$a^*\sigma = -\sigma$，并得出$\deg a = -1$，其中包含@eq:drc-degree。
2. 再用@prop:drc-degree-count在正则值$(0, 0, 1)$处求$\deg a$。
:::

::: exercise exr:drc-torus-mv {level=2}
用@prop:drc-torus的证明中第4部分所用的覆盖的Mayer-Vietoris序列，计算$H^1(T^2)$。求$0 \to H^0(T^2) \to \mathbb{R}^2 \to \mathbb{R}^2 \to H^1(T^2) \to \mathbb{R}^2 \to \mathbb{R}^2$部分中每个映射的秩，并证明$\dim H^1(T^2) = 2$。
:::

::: exercise exr:drc-poincare-one {level=2}
设$U \subseteq \mathbb{R}^n$是开集，并且关于$0$是星形的，$\omega = \sum_i a_i \, dx^i$是$U$上的闭$1$形式。按@eq:drc-ray-primitive定义$f(x) = \int_0^1 \sum_i a_i(tx) \, x^i \, dt$。

1. 在积分号下求导，并用$\partial_j a_i = \partial_i a_j$证明$\partial_j f(x) = \int_0^1 \frac{d}{dt} \big( t \, a_j(tx) \big) \, dt = a_j(x)$。
2. 对$\mathbb{R}^2$上的$\omega = 2xy \, dx + x^2 \, dy$，计算$f$。
3. 证明：对于去掉射线$\{(x, 0) : x \le 0\}$的平面上的$d\theta$，该公式不成立；这个平面关于$(1, 0)$是星形的，但不关于$0$是星形的。给出该平面上的一个正确原函数。
:::

::: exercise exr:drc-klein {level=3}
克莱因瓶$K$是$T^2$在映射$g(\theta, \varphi) = (\theta + \pi, -\varphi)$下的商空间，这个映射没有不动点，且$g \circ g = \mathrm{id}$。

1. 证明商映射$T^2 \to K$的类似结论@lem:drc-invariant。
2. 用@prop:drc-torus中给出的基，求$g^*$在$H^1(T^2)$和$H^2(T^2)$上的矩阵。
3. 推得$K$的贝蒂数为$1, 1, 0$，且$K$不可定向。
:::

::: exercise exr:drc-points-removed {level=3}
设$p_1, \dots, p_m$为$\mathbb{R}^n$中的互异点，满足$n \ge 2$。

1. 对$m$用归纳法，借助Mayer-Vietoris，证明$H^{n-1}(\mathbb{R}^n \setminus \{p_1, \dots, p_m\}) \cong \mathbb{R}^m$，并证明其他正次数的群都是$0$。
2. 对$n = 2$，证明去掉平面中$m$个点的闭$1$形式是恰当的，当且仅当它沿每个点周围各取的$m$个小圆的积分都是$0$。
:::

::: exercise exr:drc-genus-two {level=3}
设$\Sigma_2$为亏格为$2$的曲面，它是两个开集$U$和$V$的并集，每个开集都是去掉一个闭盘的环面，其中$U \cap V$是一个开环带。

1. 证明去掉一点的环面的贝蒂数是$1, 2, 0$。把环面看成去掉一点的环面与一个小圆盘的并，对它们用Mayer-Vietoris。
2. 证明去掉一个闭圆盘的环面与去掉一点的环面有相同的上同调群。
3. 对$\Sigma_2 = U \cup V$使用Mayer-Vietoris，证明$b_1(\Sigma_2) = 4$和$b_2(\Sigma_2) = 1$。你可以使用$H^2(\Sigma_2) \ne 0$（@thm:drc-top-cohomology的第1部分，因为$\Sigma_2$是可定向的）。
:::

::: exercise exr:drc-fixed-points {level=3}
设$F \colon S^n \to S^n$是光滑映射。

1. 若对所有$x$都有$F(x) \ne x$，证明$F$同伦于对径映射，同伦沿大圆从$F(x)$到$-x$进行。由此得出$\deg F = (-1)^{n+1}$。
2. 若 $F(x) \ne -x$ 对所有 $x$ 成立，则 $\deg F = 1$。
3. 设$n$为偶数。证明：对$F$，存在一点使$F(x) = x$，或存在一点使$F(x) = -x$。
:::

::: exercise exr:drc-derham1931 {level=4 source=derham1931}
德·拉姆的学位论文证明了关于闭流形的两个命题[@derham1931]。第一，闭形式若在所有循环上的积分都是$0$，则为恰当形式。第二，给定$k$维循环的一组基上的数值，存在一个闭$k$形式，在这些循环上的积分恰为这些数值。

1. 证明这两个命题合起来说明德拉姆映射@eq:drc-de-rham-map是单射且满射。
2. 在$T^2$上，求一个闭$1$形式，使其在$a$上的积分为$c_1$，在$b$上的积分为$c_2$。用@prop:drc-torus检验第一个命题。
3. 在$S^2$上，每条闭曲线都界定一块区域。这两个命题对$S^2$上的闭$1$形式说明了什么？直接用Mayer-Vietoris证明。
:::

::: exercise exr:drc-bott1982 {level=4 source=bott1982}
Bott和Tu用对好的覆盖作一次归纳，证明了有限性、对偶性和Künneth公式[@bott1982，第5节]。

1. 设$M$有有限的好覆盖。对开集的个数作归纳，证明每个$H^k(M)$都是有限维的。对$U_1 \cup \dots \cup U_{m-1}$和$U_m$使用@eq:drc-mayer-vietoris，并证明它们的交集有一个由$m - 1$个集合组成的好覆盖。
2. 设$H^1_c(\mathbb{R})$是$\mathbb{R}$上具有紧支集的闭$1$形式模掉$f$具有紧支集的形式$df$。证明$\int_{\mathbb{R}}$是同构$H^1_c(\mathbb{R}) \cong \mathbb{R}$。
3. 说明为什么$H^1_c(\mathbb{R}) \ne H^1(\mathbb{R})$，以及两对偶对中哪一对按@eq:drc-poincare-pairing与$H^0(\mathbb{R})$配对。
:::

::: exercise exr:drc-compute-betti {level=2 compute=true}
该包`examples/G4/cohomology`通过@alg:drc-betti计算贝蒂数。

1. 用测试辅助函数`grid`在$3 \times 4$个方格上构造环面和克莱因瓶（测试用的是$3 \times 3$和$4 \times 4$），并计算它们的贝蒂数，分别取两个域。
2. 正八面体有$6$个顶点$\pm e_1, \pm e_2, \pm e_3$和$8$个三角形。计算它的贝蒂数，并与四面体的贝蒂数比较。
3. 计算$4$-单纯形的边界的贝蒂数；它是$S^3$的一个三角剖分。
:::

::: exercise exr:drc-compute-degree {level=2 compute=true}
使用@alg:drc-degree中的`Degree`。

1. 对两个正则值，计算$z \mapsto z^2 \bar{z}$和$z \mapsto (z^3 - 1)/(z^2 + 4)$的度数，并列出各原像及其符号。
2. 设$F(z) = z + 0.1 / \bar{z}$，它是$S^2$上的光滑映射，且$F(0) = \infty$。计算在$w = 3$、$w = 1 + 2i$和$w = 0.5i$处的有符号计数。用$\infty$的原像解释这三个结果。
:::

::: exercise exr:drc-lean {level=2 lean=true}
在$0$次上同调中，@prop:drc-h0说：在连通开集上、导数为$0$的函数是常数。在Mathlib里，这就是`IsOpen.is_const_of_deriv_eq_zero`。用它证明下面的命题。

```lean
example (f : ℝ → ℝ) (s : Set ℝ) (hs : IsOpen s) (hc : IsPreconnected s)
    (hf : DifferentiableOn ℝ f s) (h0 : ∀ x ∈ s, deriv f x = 0) {x y : ℝ}
    (hx : x ∈ s) (hy : y ∈ s) : f x = f y := by
  sorry
```
:::

::: lean exr:drc-lean
:::
