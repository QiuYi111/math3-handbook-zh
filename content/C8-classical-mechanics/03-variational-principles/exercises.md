---
title: 练习
---

::: exercise exr:varp-lines {level=1}
曲线图 $y(x)$（$a \le x \le b$）的长度为 $\int_a^b \sqrt{1 + y'^2} \, dx$。写出它的欧拉-拉格朗日方程，并证明 $C^2$ 解都是形如 $y = mx + c$ 的函数。
:::

::: exercise exr:varp-oscillator-equation {level=1}
写出$L = \frac12 v^2 - \frac12 x^2$的欧拉-拉格朗日方程及其第一积分@eq:varp-beltrami。对于哪些$T > 0$，存在满足$x(0) = 0$和$x(T) = 1$的驻定曲线？这样的曲线共有几条？
:::

::: exercise exr:varp-beltrami {level=1}
证明@prop:varp-beltrami。首先证明恒等式@eq:varp-beltrami-identity。
:::

::: exercise exr:varp-total-derivative {level=1}
设 $F(q, t)$ 是定义在$\mathbb{R}^n \times \mathbb{R}$上的$C^2$ 函数，并设 $\tilde{L} = L + \sum_i \frac{\partial F}{\partial q^i} v^i + \frac{\partial F}{\partial t}$。证明 $L$ 与 $\tilde{L}$ 有相同的驻定曲线。不必计算欧拉-拉格朗日方程。
:::

::: exercise exr:varp-catenary {level=2}
在条件 $y > 0$ 下，用 $L = y\sqrt{1 + y'^2}$ 的欧拉-拉格朗日方程推导 @eq:varp-catenary。并利用 $c > 0$ 证明，每个解都是某条悬链线 $y = c\cosh((x - x_0)/c)$ 的一段。
:::

::: exercise exr:varp-half-circles {level=2}
求所有满足 $y(x) > 0$ 的驻定曲线与 $\int \sqrt{1 + y'^2}\,/y \, dx$。证明它们是以 $x$ 轴上的点为圆心的圆弧。
:::

::: exercise exr:varp-fundamental {level=2}
证明@lem:varp-fundamental。取某个 $i$ 和一个满足 $a < t_0 < b$ 的 $t_0$，使 $f^i(t_0) \ne 0$ 成立，并利用 bump 函数 @eq:pou-bump-rn。
:::

::: exercise exr:varp-great-circles {level=2}
在单位球面上，一条曲线由经度 $\varphi(\theta)$ 表示为余纬 $\theta \in (0, \pi)$ 的函数。它的长度为 $\int \sqrt{1 + \sin^2\theta \, \varphi'^2} \, d\theta$。证明这些驻定曲线位于过球心的平面内。
:::

::: exercise exr:varp-tautochrone {level=2 source=huygens1673}
一颗珠子从摆线$x = r(\theta - \sin\theta)$、$y = r(1 - \cos\theta)$ 上参数为$\theta_0 \in [0, \pi)$的点由静止开始运动。证明对每个$\theta_0$，珠子都在时间$\pi\sqrt{r/g}$后到达最低点$\theta = \pi$。作代换$w = \cos(\theta/2)$。
:::

::: exercise exr:varp-snell {level=2}
证明@prop:varp-snell。说明时间$T(x)$是严格凸的，并考察$T'(0)$和$T'(d)$的符号。
:::

::: exercise exr:varp-short-minimum {level=3}
证明 @prop:varp-short-minimum。对于 $k \ge 1$，设 $b_k = \frac2T\int_0^T h\sin\frac{k\pi t}{T} \, dt$。

1. 用$b_k$表示 $h'$ 的余弦系数，并对$h'$使用贝塞尔不等式（@prop:cip-bessel）。
2. 证明 $\int_0^T h^2 \, dt = \frac T2\sum_k b_k^2$ 与 @cor:sw-trigonometric。将 $h$ 延拓为周期为 $2T$ 的奇函数。
3. 比较两个和，并分三种情况讨论。
:::

::: exercise exr:varp-hamilton-principle {level=3}
证明 @thm:varp-hamilton-principle。在 $[a, b]$ 上取分割 $a = t_0 < t_1 < \dots < t_k = b$，使得 $\gamma$ 把每个 $[t_{i-1}, t_i]$ 都映到一个坐标图域中。证明在 $t_1, \dots, t_{k-1}$ 处的边界项互相抵消，尽管所用的坐标图不同。
:::

::: exercise exr:varp-jacobi-metric {level=3}
证明 @thm:varp-jacobi-metric。对一个变分 $\gamma_s$，令 $A = \sqrt{2(E - U(\gamma_s))}$ 和 $B = \lvert\gamma_s'\rvert_g$。将 $\partial_s(AB)$ 与 $\partial_s\big(\frac12(A^2 + B^2)\big)$ 在 $s = 0$ 处比较。
:::

::: exercise exr:varp-isoperimetric-circle {level=3}
设 $(x, y)$ 是平面内起点和终点都为 $P$ 的闭合正则$C^2$曲线，长度为 $\ell$。它的有向面积为 $A = \oint y \, dx$，简单曲线沿顺时针方向绕行时为正（@prop:area-line-integral）。

1. 设该曲线在通过$P$、长度为$\ell$的所有闭合曲线中，使$A$取驻值。用@prop:varp-isoperimetric证明：它是绕行一圈或更多圈的圆。
2. 证明$\ell^2 \ge 4\pi A$，当且仅当曲线是顺时针绕行一圈的圆时取等号。把曲线切成两段，每段长度为$\ell/2$，并对每段使用@prop:varp-semicircle。
:::

::: exercise exr:varp-bernoulli {level=4 source=bernoulli1696}
1696年，约翰·伯努利提出了最速降线问题。1697年，他[@bernoulli1697]发表了自己的解法，用的是光的折射。牛顿的构造方法也出现了，但没有署名[@newton1697]。

1. 这种介质由薄的水平层组成。在深度为$y$的层中，光的速为$\sqrt{2gy}$。证明沿一条光线，$\sin\alpha/\sqrt y$ 在所有层中都相同；其中$\alpha$ 是光线与竖直方向的夹角。对于在薄层极限下的光滑光线 $y(x)$，证明 $y(1 + y'^2) = 2r$，其中$r$ 是常数。
2. 代入$y = r(1 - \cos\theta)$，可知从原点出发的光线是摆线。
3. 从$A$出发，在过$A$的水平线上，画出任一摆线的一个拱。$AB$ 与这个拱相交于$Q$。然后，把该拱从$A$按比例$AB/AQ$缩放。证明这样得到的是到$B$的最速降线。
4. 光学论证未证明@prop:varp-brachistochrone的哪一部分？
:::

::: exercise exr:varp-euler {level=4 source=euler1744b}
在著作的第二个附录中，欧拉考虑平面内一个物体，它的速度 $v$ 只取决于所在位置，并让 $\int v \, ds$ 取最小值 [@euler1744b，附录 II]。设单位质量物体在中心场中运动，满足 $v(r) = \sqrt{2(E - U(r))} > 0$。

1. 写出轨道 $r(\theta)$ 的积分。用 @prop:varp-beltrami 证明：在驻定曲线上，$v\,r^2/\sqrt{r^2 + r'^2}$ 是常数。
2. 设$P$是中心到轨道切线的距离。证明$vP$是常数。这是欧拉关于中心力的结果。把它与面积定律作比较。
3. 求 $U = -1/r$ 情形下的轨道，且在这条轨道上只在孤立点处 $r' = 0$；求第 1 部分中满足 $u = 1/r$ 的轨道。
4. 欧拉指出，在有阻力的介质中该原理不成立。哪个假设不成立？用沿路径的阻力$-kv$来说明。
:::

::: exercise exr:varp-compute {level=2 compute=true}
取满足 $q'' = -\sin q$、初始条件$q(0) = 0$ 和$q(2) = 1$ 的单摆。

1. 求离散作用量在 `DiscretePath` 下、$n = 20$ 和 $n = 200$ 时的驻点。给出 $q(1)$ 和初速度 $v_h = (q_1 - q_0)/h + \frac h2\sin q_0$。
2. 用 `Shoot` 通过打靶法（@prop:bvp-shooting）求运动的初速度，并进行比较。
3. 证明这条曲线是两端点之间作用量最小的唯一曲线。
:::

::: exercise exr:varp-lean-stationary {level=2 lean=true}
在 Lean 中证明：泛函的极小值是驻定的。这里`S`是曲线（实向量空间中的元素）上的函数，`h`是一个方向。Mathlib 中有`IsLocalMin.hasDerivAt_eq_zero`。

```lean
example {E : Type*} [AddCommGroup E] [Module ℝ E]
    (S : E → ℝ) (q h : E) (d : ℝ)
    (hmin : IsLocalMin (fun s : ℝ => S (q + s • h)) 0)
    (hd : HasDerivAt (fun s : ℝ => S (q + s • h)) d 0) :
    d = 0 := by
  sorry
```
:::
