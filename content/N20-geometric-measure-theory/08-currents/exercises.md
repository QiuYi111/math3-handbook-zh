---
title: 练习
---

$S$是单位圆，$D$是$\mathbb{R}^2$中的闭单位圆盘，两者均具有通常的方向。

::: exercise exr:curr-triple-segment {level=1}
设 $|p - q| = 2$ 和 $T = 3 [\![p, q]\!]$。求 $\partial T$、$\mathbf{M}(T)$ 和 $\mathbf{M}(\partial T)$。给出另一个具有相同边界的整数流，并比较其质量。
:::

::: exercise exr:curr-boundary-twice {level=1}
证明对每一个电流$T$，都有$\partial \partial T = 0$和$\operatorname{supp} \partial T \subset \operatorname{supp} T$。
:::

::: exercise exr:curr-half-discs {level=1}
设$D^+$和$D^-$分别为$D$和$T^\pm = \partial [\![D^\pm]\!]$的上半部分和下半部分，求$T^+$、$T^-$、$T^+ + T^-$和$T^+ - T^-$的质量。
:::

::: exercise exr:curr-comass-one-form {level=1}
计算$\omega = x \, dy - y \, dx$在$\mathbb{R}^2$上每一点的共质量。得出：在$D$中长度为$\ell$的闭合曲线满足$\big| \int \omega \big| \le \ell$。当一条曲线仅运行一次时，等式在什么情况下成立？
:::

::: exercise exr:curr-comass-four {level=2}
设 $\varphi = \lambda \, dx^1 \wedge dx^2 + \mu \, dx^3 \wedge dx^4$ 与 $\lambda \ge \mu > 0$。用坐标证明 $\varphi$ 的共质量为 $\lambda$。求出在哪些平面上，$\lambda$ 的值被取到，对于 $\lambda > \mu$ 和 $\lambda = \mu$。
:::

::: exercise exr:curr-infinite-mass {level=2}
设$T(g \, dx) = g'(0)$在$\mathbb{R}$上。

1. 证明$T \in \mathcal{D}_1(\mathbb{R})$有无限质量。求$\partial T$。
2. 求有限质量的电流 $T_j \to T$。@eq:curr-lsc对$\mathbf{M}(T_j)$说了什么？
:::

::: exercise exr:curr-semicontinuity {level=2}
将$T_j \to T$代入$\mathcal{D}_m(U)$，所有质量均为有限值。

1. 证明对每一个开集$V \subset U$都成立$\lVert T \rVert(V) \le \liminf_j \lVert T_j \rVert(V)$。给出一个关于$T_j \ne 0$且严格不等式的例子。
2. 设 $\mathbf{M}(T_j) \to \mathbf{M}(T)$。证明 $\lVert T_j \rVert \to \lVert T \rVert$在弱*意义下成立。
:::

::: exercise exr:curr-constant-map {level=2}
设$T \in \mathcal{D}_m(\mathbb{R}^n)$具有紧支集，且设$f \colon \mathbb{R}^n \to \mathbb{R}^p$。

1. 求常值映射$f = c$的$f_\# T$。
2. 证明：若 $f$ 平滑且在每一点处 $Df$ 的秩低于 $m$，则 $f_\# T = 0$ 成立。
3. 设$m \ge 1$，设$T$为正常，且设$f$为利普希茨型，满足$\mathcal{H}^m(f(\operatorname{supp} T)) = 0$。证明$f_\# T = 0$。
:::

::: exercise exr:curr-cone-circle {level=2}
设平面$x_3 = 0$中的$\mathbb{R}^3$的$T = [\![S]\!]$。计算$C_a(T)$及其质量，对于$a = 0$，对于$a = (0, 0, h)$，以及对于$a = (\frac12, 0, 0)$。与@cor:curr-cone比较。
:::

::: exercise exr:curr-circle-constancy {level=2}
设 $T \in \mathcal{D}_1(\mathbb{R}^2)$ 具有有限质量，支撑在 $S$ 和 $\partial T = 0$ 上。

1. 证明：对每个 $1$-形式 $\eta$，有 $T(g \eta) = 0$；对每个函数 $\varphi$，有 $T(\varphi \, dg) = 0$，其中 $g(x) = |x|^2 - 1$。
2. 证明：对实数 $c$，有 $T = c \, [\![S]\!]$。
3. 证明：没有有限质量时，第2部分不成立。观察 $\partial R$ 上的 $R(\varphi \, dx \wedge dy) = \int_S \varphi \, d\mathcal{H}^1$。
:::

::: exercise exr:curr-two-points {level=2}
设 $p, q \in \mathbb{R}^n$，且 $|p - q| = d > 0$。证明 $\mathbf{F}([\![q]\!] - [\![p]\!]) = \min(2, d)$。
:::

::: exercise exr:curr-segment-slices {level=2}
设 $T = [\![(-2, 1), (2, 1)]\!]$ 在 $\mathbb{R}^2$ 中，且 $f(x) = |x|$。对 $r \ne 1, \sqrt5$ 和 $\int \mathbf{M}(\langle T, f, r \rangle) \, dr$，计算 $\langle T, f, r \rangle$。与 @sec:curr-slicing 中的两个公式比较。
:::

::: exercise exr:curr-not-rectifiable {level=2}
设 $X \in C_c^\infty(\mathbb{R}^2; \mathbb{R}^2)$，并设 $T(\omega) = \int \langle \omega, X \rangle \, dx$。计算 $\mathbf{M}(T)$、$\partial T$ 和 $\mathbf{M}(\partial T)$。证明 $T$ 仅在 $X = 0$ 时可求长。找出一个向量场 $X \ne 0$，满足 $\partial T = 0$。
:::

::: exercise exr:curr-grid-loops {level=2 compute=true}
设 @eq:curr-grid-price 中的 $N = 1$，并设 $T$ 是边长为 $s \in \{1, 2, \dots\}$ 的正方形的边界，这个正方形由网格中的小方格组成。

1. 证明最小值为 $\min(s^2, 4s)$。
2. 从边长为$6$的正方形中，去掉中心处边长为$2$的正方形。用程序求出这个环的边界的最小值。解释链 $B$。
:::

::: exercise exr:curr-zigzag {level=2}
设 $\gamma_k$ 为 $[0, 1]$ 上函数的图像，它有 $k$ 个齿，斜率为 $\pm 1$，每个齿两端处的值为 $0$。设 $T_k = [\![\gamma_k]\!]$ 从左向右。求极限 $T$、$\mathbf{F}(T_k - T)$ 的一个界，以及 $\lVert T_k \rVert$ 的弱星极限。把它与 $\lVert T \rVert$ 比较。
:::

::: exercise exr:curr-product-mass {level=3}
设 $T \in \mathcal{D}_m(\mathbb{R}^n)$ 具有有限质量。证明 $\mathbf{M}([\![0, 1]\!] \times T) = \mathbf{M}(T)$。先证明：$\xi \in \Lambda_m \mathbb{R}^n$ 的 $\partial_t \wedge \xi \in \Lambda_{m+1}(\mathbb{R} \times \mathbb{R}^n)$ 的质量范数满足 $\lVert \partial_t \wedge \xi \rVert = \lVert \xi \rVert$。
:::

::: exercise exr:curr-lean {level=3 lean=true}
在 Lean 中使用 Mathlib。对实赋范空间上 `(k+1)`-形式上的线性泛函 `T`，用 `ω ↦ T (extDeriv ω)` 定义 `boundary T`。证明：对每个 `k`-形式 `ω`，若它属于 `C^2` 类，则 `boundary (boundary T) ω = 0`；并证明 `boundary T` 在可微形式上是可加的。
:::

::: exercise exr:curr-flat-duality {level=4 source=federer1969}
设 $T \in \mathcal{D}_m(\mathbb{R}^n)$ 具有有限质量且支集紧致。证明
$$ \mathbf{F}(T) = \sup \{ T(\omega) : \omega \in \mathcal{D}^m(\mathbb{R}^n), \ \sup \lVert \omega \rVert \le 1, \ \sup \lVert d\omega \rVert \le 1 \} . $$
将泛函 $(\omega, d\omega) \mapsto T(\omega)$ 延拓到所有无穷远处趋于零的连续形式对。然后使支集紧致。
:::

## 谈谈它

1. 道路地图只显示道路的位置。电流还显示方向和车道。电流的边界对交通说明了什么？
2. $\mathbf{M}(T)$、$\mathbf{M}(\partial T)$ 和 $\mathbf{F}(T)$ 这三个数中，哪些可以跳跃，向哪个方向跳跃？
3. 什么时候相反的片相互抵消是好事，什么时候又会丢掉你想看到的东西？

项目：在方格纸上画两条闭合曲线，作为网格上的链。用程序计算它们差值的平坦范数，针对不同大小的网格进行多次计算。哪些部分被填充，哪些部分被保留？
