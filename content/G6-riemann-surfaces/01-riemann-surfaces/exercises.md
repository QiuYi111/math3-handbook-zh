---
title: 练习
---

::: exercise exr:rsurf-sphere-transition {level=1}
在$\mathbb{P}^1$上取图卡 $\varphi_0(z) = z$（定义在$\mathbb{C}$上）和 $\varphi_1(z) = 1/z$（定义在$\mathbb{P}^1 \setminus \{ 0 \}$上），并取 $\varphi_1(\infty) = 0$。

1. 求$\mathbb{C} \setminus \{ 0 \}$在两个图卡下的像，以及过渡映射 $\varphi_1 \circ \varphi_0^{-1}$。
2. 证明它是全纯的，且其逆也全纯。
3. 证明$\mathbb{C}$上的图卡 $\bar{z}$与图卡 $1/z$不相容。
:::

::: exercise exr:rsurf-liouville {level=1}
设$f$是在$\mathbb{P}^1$上的全纯函数。

1. 证明$f$在$\mathbb{C}$上有界，由$\mathbb{P}^1$的紧致性。
2. 由利奥维尔定理（@thm:cif-liouville）推导出$f$为常数，无需@thm:rsurf-compact-constant。
:::

::: exercise exr:rsurf-order-rational {level=1}
设$f(z) = (z^2 - 1)/z^3$在$\mathbb{P}^1$上。

1. 求$\operatorname{ord}_p f$在每个不满足 $0$ 的点 $p \in \mathbb{C}$ 处的值。
2. 在图卡 $w = 1/z$ 中求$\operatorname{ord}_\infty f$。
3. 验证阶数相加等于$0$，如@eq:rsurf-sphere-orders所述。
:::

::: exercise exr:rsurf-torus-orders {level=1}
设 $\Lambda = \mathbb{Z} \omega_1 + \mathbb{Z} \omega_2$，并设 $\wp$ 为魏尔斯特拉斯函数（@def:ell-wp），它是 $\mathbb{C}/\Lambda$ 上的亚纯函数。

1. 求 $\operatorname{ord}_{[0]} \wp$ 和 $\operatorname{ord}_{[0]} \wp'$。
2. 证明$\wp'$是奇函数，并推知它在三个半周期处为零。求出这些点处的阶数（@prop:ell-distinct-roots）。
3. 验证$\wp'$在$\mathbb{C}/\Lambda$上各阶之和为 $0$。
:::

::: exercise exr:rsurf-circle {level=2}
设 $C = \{ x^2 + y^2 = 1 \} \subset \mathbb{C}^2$。

1. 证明$C$是一条光滑的仿射平面曲线。
2. 证明$(x, y) \mapsto x + i y$是$C$到$\mathbb{C} \setminus \{ 0 \}$的双射，逆映射为 $t \mapsto ((t + t^{-1})/2, (t - t^{-1})/(2 i))$。
3. 由此推出$C$与$\mathbb{C} \setminus \{ 0 \}$双全纯等价。
:::

::: exercise exr:rsurf-fermat {level=2}
设$C$为费马曲线$x^d + y^d = z^d$，满足$d \ge 2$和$\zeta = e^{2 \pi i/d}$。

1. 直接求出它的奇点，以及它在无穷远处的 $d$ 个点。
2. 证明：对每个满足 $x^d \neq 1$ 的 $x$，仿射曲线上有 $d$ 个点，形如 $(x, \zeta^k y)$。
3. 沿围绕 $x = 1$ 的小环路将 $y$ 延拓一周，并证明它回到 $\zeta y$。由此推出$C$是连通的。
:::

::: exercise exr:rsurf-infinity {level=2}
设$h$为一个次数为$n \ge 1$且根互异的多项式，设$C$为仿射曲线$y^2 = h(x)$。

1. 对 $n = 2m - 1$ 和 $n = 2m$，令 $u = 1/x$，$v = y/x^m$。求 $(u, v)$ 中把 $C$ 延拓到 $x = \infty$ 上的曲线。
2. 证明当 $n$ 为奇数时它增加一个点，当 $n$ 为偶数时增加两个点。
3. 证明黏合空间是豪斯多夫空间。将添加的点彼此分开，并与$C$中的点分开。
:::

::: exercise exr:rsurf-compact-onto {level=2}
设$F \colon X \to Y$为全纯映射，其中$X$是紧的。

1. 利用@thm:rsurf-local-normal-form，不使用@thm:rsurf-open-mapping，证明当$F$不为常数时，$F(X)$在$Y$中是开集。
2. 推得$F$是满射或常数函数，且$Y$因此是紧致的。
3. 证明：紧黎曼曲面上的非常值亚纯函数必有零点和极点。
:::

::: exercise exr:rsurf-klein-points {level=2}
设$C$为克莱因四次曲线$x^3 y + y^3 z + z^3 x = 0$。

1. 求它在无穷远直线$z = 0$上以及在直线$x = 0$和$y = 0$上的点。
2. 手算它在$\mathbb{F}_2$和$\mathbb{F}_3$上的点数，并与@alg:rsurf-singular对照。
3. 证明$(x : y : z) \mapsto (y : z : x)$将$C$映射到自身。
:::

::: exercise exr:rsurf-pole-orders {level=2}
设$X$为第1.7节中的紧致曲面$y^2 = x^5 - 1$，其中点 $\infty$ 位于 $x = \infty$ 上方。

1. 在点$(1, 0)$处，使用@eq:rsurf-branch-chart求出$\operatorname{ord}_{(1, 0)} (x - 1)$和$\operatorname{ord}_{(1, 0)} y$。
2. 在$\infty$处，用@eq:rsurf-second-chart中的图卡 $v$ 证明$\operatorname{ord}_\infty x = -2$和$\operatorname{ord}_\infty y = -5$。
3. 对满足 $j \le 1$ 的函数 $x^i y^j$，在$\infty$处会出现哪些极点阶数？
:::

::: exercise exr:rsurf-irreducible {level=3}
本题完成@thm:rsurf-projective-curve。设$C$为由$F$给出的光滑射影平面曲线。

1. 证明从$C \cap U_z$的图卡 $x/z$到$C \cap U_x$的图卡 $z/x$的过渡映射为 $t \mapsto 1/t$（在两个图卡上都成立时）。
2. 设$F = G H$，其中$G$和$H$是正次齐次多项式。证明$F$及其偏导数在$G$与$H$的每个公共零点处都为零。
3. 线性变换坐标后，对 $z$ 用结式，证明 $x, y, z$ 中两个正次齐次多项式在 $\mathbb{P}^2$ 中有公共零点。由此推出$F$不可约。
:::

::: exercise exr:rsurf-klein-mod-p {level=3}
设 $F = x^3 y + y^3 z + z^3 x$，设 $p$为质数。

1. 在特征为 $p$ 的代数闭域上重复@prop:rsurf-fermat-klein-smooth的证明，并证明当 $p \neq 2, 7$ 时，$F_x$、$F_y$和$F_z$除 $0$ 外没有公共零点。
2. 验证$(1 : 2 : 4)$是$F$及其偏导数模$7$的公共零点。
3. 证明$(x : y : z) \mapsto (y : z : x)$在模 $7$ 意义下固定$(1 : 2 : 4)$。
:::

::: exercise exr:rsurf-aut-c {level=3}
本题用第二种方法求$\operatorname{Aut}(\mathbb{C})$。设$F$是$\mathbb{C}$的自同构。

1. 证明当 $|z| \to \infty$ 时有 $|F(z)| \to \infty$。利用闭圆盘$F^{-1}$原像的紧致性。
2. 利用@thm:laur-riemann-removable作用于$1/F(1/w)$，可推得$F$可延拓为一个全纯映射$\mathbb{P}^1 \to \mathbb{P}^1$，且满足$F(\infty) = \infty$。
3. 由@prop:rsurf-meromorphic-maps和@prop:rsurf-sphere-functions证明$F$是多项式。再由@thm:rsurf-local-normal-form推出$F(z) = a z + b$，其中$a \neq 0$。
:::

::: exercise exr:rsurf-triangulable {level=3}
设$X$为一个紧致黎曼面。

1. 证明$X$的坐标系是一个光滑坐标系，且解析坐标图的逆是一个光滑参数化。
2. 使用@thm:pou-triangulation为$X$构造一个有限三角形的剖分。
3. 证明每个三角形都能用@prop:rsurf-orientable的定向来定向，并与相邻三角形一致。由此推出由@lem:cw-one-polygon得到的$X$是可定向的。
:::

::: exercise exr:rsurf-rado {level=4 source=rado1925}
本题概述拉多定理：每个黎曼面$X$都有可数基。

1. 设$Y$是连通豪斯多夫空间，局部同胚于$\mathbb{R}^2$，设$f \colon Y \to \mathbb{C}$是连续映射，其纤维是离散的。证明$Y$有可数基。取这样一族集合：有理圆盘原像中具有可数基的连通分支。证明这族集合可数。
2. 设$D \subset X$是闭坐标圆盘。由第9章的佩龙方法，取一个在$X \setminus D$上不恒定的调和函数$u$。
3. 形式$\partial u$是全纯微分。在$X \setminus D$的万有覆盖上对其积分，得到全纯函数，并应用第1部分。由此推出$X$有可数基。
:::

::: exercise exr:rsurf-polynomial-inverse {level=4 source=forster1981}
设$P$是次数为 $n \ge 2$ 的多项式，设$X$是$\mathbb{C}^2$中由 $P(w) = z$ 给出的曲线。

1. 证明$X$光滑，且$(z, w) \mapsto w$是双全纯映射 $X \to \mathbb{C}$。在$X$上，$P$的逆映射是函数$w$。
2. 证明映射$(z, w) \mapsto z$在每个不是临界值的 $z$ 上有$n$个原像$P(w_0)$，其中$P'(w_0) = 0$。
3. 设$P'$在$w_0$处有 $k - 1$ 阶零点。证明在$(P(w_0), w_0)$附近，$w - w_0$是$(z - P(w_0))^{1/k}$的幂级数。
4. 对$P(w) = w^3 - 3 w$，求临界值，并证明绕其中一个临界值的环会交换$w$的三个值中的两个。
:::

::: exercise exr:rsurf-compute {level=2 compute=true}
使用 Go 包 `continuation`，或在 @alg:rsurf-continue之后编写自己的程序，用于 $F = y^2 - x^5 + 1$。

1. 从$x = 1/2$出发，取$y_0 = i \sqrt{31/32}$。沿圆 $|x - 1| = 1/2$ 绕一周，跟踪$y$的变化，报告它回到$y_0$还是$- y_0$。
2. 从$x = 2$出发，取$y_0 = \sqrt{31}$，沿圆 $|x| = 2$ 绕一周，跟踪$y$的变化；该圆绕过全部五个根。
3. 用1.6节的分支点和1.7节的无穷远点，解释两个答案。
:::

::: exercise exr:rsurf-lean {level=2 lean=true}
在维度为$1$的紧连通复流形上，全纯函数是常数，正如@thm:rsurf-compact-constant所述。用`MDifferentiable.exists_eq_const_of_compactSpace`在Lean中证明它。

```lean
import Mathlib.Geometry.Manifold.Complex

open scoped Manifold

example {M : Type*} [TopologicalSpace M] [ChartedSpace ℂ M] [IsManifold 𝓘(ℂ) 1 M]
    [CompactSpace M] [ConnectedSpace M] (f : M → ℂ) (hf : MDifferentiable 𝓘(ℂ) 𝓘(ℂ) f) :
    ∃ c : ℂ, ∀ x, f x = c := by
  sorry
```
:::
