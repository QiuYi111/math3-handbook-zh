---
title: 练习
---

::: exercise exr:rgeo-cone {level=1}
在$\mathbb{R}^3$中，去掉尖点的锥面展开后是一个角为$\beta < 2\pi$的平面扇形，其两边粘合在一起。

1. 描述不会碰到尖点的测地线。证明这样的测地线在扇形中穿过的部分总角度为$\pi$。
2. 当 $\beta = 200^\circ$、 $90^\circ$ 和 $50^\circ$ 时，它各多久与自己相交一次？
:::

::: exercise exr:rgeo-half-circle {level=1}
求半平面中从$(0, 1)$到$(1, 1)$的测地线及其长度。
:::

::: exercise exr:rgeo-parallels {level=1}
对度量 $dr^2 + f(r)^2 d\theta^2$，哪些圆 $r = \text{const}$ 是测地线？对于 $f = 2 + \cos r$ 的环面和 $f = \sqrt{1 + r^2}$ 的悬链面，分别列出它们。
:::

::: exercise exr:rgeo-product {level=1}
证明：乘积 $M \times N$ 的测地线，是由 $M$ 的一条测地线与 $N$ 的一条测地线组成的一对。 $S^2 \times \mathbb{R}$ 的测地线是什么？其中哪些是闭曲线？
:::

::: exercise exr:rgeo-cylinder {level=2}
1. 证明 $\mathbb{R}^3$ 中的圆柱面 $x^2 + y^2 = \rho^2$ 的单射半径为 $\pi\rho$。
2. 设 $M = \mathbb{R} \times S^1$，其度量为 $dr^2 + e^{-2r} d\theta^2$。证明所有测地线都对所有时间有定义，并且 $\operatorname{inj}(r, \theta) \le \pi e^{-r}$。所以 $\operatorname{inj}(M) = 0$。

2 的提示：反射 $\theta \mapsto -\theta$ 固定 $(r, 0)$ 和 $(r, \pi)$。
:::

::: exercise exr:rgeo-reparametrize {level=2}
设 $c \colon I \to M$ 是处处满足 $c' \ne 0$ 的曲线。

1. 证明：对于测地线 $\gamma$ 和函数 $\tau$，满足 $\tau' > 0$ 时， $c = \gamma \circ \tau$ 成立，当且仅当 $I$ 上存在函数 $\lambda$ 使得 $D_t c' = \lambda c'$。
2. 求半平面内半圆 $c(t) = (\cos t, \sin t)$、 $0 < t < \pi$ 的 $\lambda$。
:::

::: exercise exr:rgeo-parallel-gradient {level=2}
设 $f$ 是连通 $M$ 上的光滑函数，且它的梯度平行。

1. 证明：对每条测地线 $\gamma$， $f(\gamma(t)) = f(\gamma(0)) + t \, df(\gamma'(0))$ 成立。
2. 设 $f$ 不是常数。证明 $f$ 的每个水平集都是全测地子流形。
3. 证明：若 $M$ 紧致，则 $f$ 是常数。
:::

::: exercise exr:rgeo-nearest {level=2}
设$S \subset M$为嵌入子流形，且$p \notin S$。假设$q \in S$是距$p$最近的点，且$d(p, q) < \operatorname{inj}(p)$。

1. 证明从$p$到$q$的最短测地线在$q$处与$S$垂直。
2. 找出抛物线$y = x^2$上距离$(0, 1)$最近的所有点，以及从$(0, 1)$出发并与抛物线相交成直角的所有直线。
:::

::: exercise exr:rgeo-one-parameter {level=2}
再证明一次@prop:rgeo-lie-group，不使用$\nabla$的公式。

1. 设 $X$ 是基灵场，其长度 $|X|$ 为常数。证明 $X$ 的积分曲线是测地线。
2. 证明：使$G$上的双不变度量保持不变的左不变向量场，正是这样的向量场。
:::

::: exercise exr:rgeo-affine {level=3}
设$\varphi \colon M \to N$是将连通流形$M$上的李维-奇维塔联络映射到流形$N$上的李维-奇维塔联络的微分同胚：$d\varphi(\nabla_X Y) = \nabla_{d\varphi X} (d\varphi Y)$。假设$d\varphi_p$在一点$p$处保持内积。证明$\varphi$是等距变换。给出一个例子，其中最后条件不成立，且$\varphi$不是等距变换。
:::

::: exercise exr:rgeo-isometry-groups {level=3}
用@thm:rgeo-isometry-rigidity求出所有等距变换。

1. $\mathbb{R}^n$的每个等距变换都具有$x \mapsto Ax + b$的形式，其中$A \in \mathrm{O}(n)$。
2. $S^n$的每个等距变换，都是$\mathrm{O}(n + 1)$中某个元素的限制。
3. $\mathbb{H}^n$的每个等距变换，都是$\mathbb{R}^{n,1}$中某个线性映射的限制，该线性映射保持洛伦兹形式和单叶$\mathbb{H}^n$。
:::

::: exercise exr:rgeo-point-symmetry {level=3}
设$p$为$S^n$或$\mathbb{CP}^n$上的点。

1. 求等距$s_p$，满足$s_p(p) = p$，且在$p$处的导数为$-1$。为什么只有一个？
2. 求$s_p$的不动点，并求各连通分量的维数。
3. 假设连通的$M$在每一点都有这样的等距变换。证明$\mathcal{E} = TM$：每条测地线对所有时间都有定义。
:::

::: exercise exr:rgeo-euler {level=3}
设$E_1, E_2, E_3$为$\mathrm{SO}(3)$上的左不变场，满足$[E_1, E_2] = E_3$、$[E_2, E_3] = E_1$和$[E_3, E_1] = E_2$。对正数$I_1, I_2, I_3 > 0$，取使它们彼此正交、且$|E_i|^2 = I_i$的度量。设$\gamma' = \sum_i \omega_i(t) E_i$沿曲线$\gamma$。

1. 证明：对左不变场$X$和$Y$，有$\langle \nabla_X X, Y \rangle = \langle [Y, X], X \rangle$。
2. 证明$\gamma$是测地线当且仅当
$$ I_1 \omega_1' = (I_2 - I_3) \, \omega_2 \omega_3 , \qquad I_2 \omega_2' = (I_3 - I_1) \, \omega_3 \omega_1 , \qquad I_3 \omega_3' = (I_1 - I_2) \, \omega_1 \omega_2 . $$
这是在无外力矩作用下转动的刚体的欧拉方程。$I_i$是它的主转动惯量。
3. 证明$\sum I_i \omega_i^2$和$\sum I_i^2 \omega_i^2$为常数。当三个数$I_i$互不相等时，对于哪些$X$，$\exp(tX)$是一条测地线？
:::

::: exercise exr:rgeo-distance {level=3}
距离$d$决定度量。

1. 设曲线$c$满足$c(0) = p$和$c'(0) = v$。在法坐标中证明：当$t \to 0$时，$d(p, c(t))/|t| \to |v|$。
2. 证明$f(q) = \frac12 d(p, q)^2$在$p$附近是光滑的，并且$\operatorname{Hess} f$在$p$处是$T_pM$上的内积。
:::

::: exercise exr:rgeo-ellipsoid-jacobi {level=4 source=jacobi1866}
雅可比定理@jacobi1866：椭球面的测地线可通过积分求得。设$a > b > c > 0$。在椭球面$\frac{x^2}{a} + \frac{y^2}{b} + \frac{z^2}{c} = 1$上使用坐标$u \in (b, a)$和$v \in (c, b)$，其中
$$ x^2 = \frac{a (a - u)(a - v)}{(a - b)(a - c)} , \qquad y^2 = \frac{b (u - b)(b - v)}{(a - b)(b - c)} , \qquad z^2 = \frac{c (u - c)(v - c)}{(a - c)(b - c)} . $$

1. 证明该度量为$(u - v)\big( A(u) \, du^2 + B(v) \, dv^2 \big)$，其中
$$ A(u) = \frac{u}{4 (a - u)(u - b)(u - c)} , \qquad B(v) = \frac{v}{4 (a - v)(b - v)(v - c)} . $$
2. 设$\gamma$是该度量下满足$u > v$的单位速度测地线。证明$\kappa = u - (u - v)^2 A \, u'^2$是常数，且$\kappa = v + (u - v)^2 B \, v'^2$。
3. 证明沿$\gamma$有$\sqrt{A/(u - \kappa)} \, du = \pm \sqrt{B/(\kappa - v)} \, dv$，其中$u' \ne 0$且$v' \ne 0$。因此变量可分离。
:::

::: exercise exr:rgeo-all-closed {level=4 source=besse1978}
有些球面既不是圆的，又只有闭测地线@besse1978。设$h \colon [-1, 1] \to (-1, 1)$为满足$h(1) = 0$的光滑奇函数。在$S^2$上，当$0 < r < \pi$时，取
$$ g = (1 + h(\cos r))^2 dr^2 + \sin^2 r \, d\theta^2 . $$

1. 证明$g$可延拓为$S^2$上的光滑度量。
2. 证明$c = \sin^2 r \, \theta'$沿测地线为常数。设$0 < |c| < 1$、$1$。$r$在哪些值之间升降？
3. 计算从$r$的一个极小值到下一个极大值期间，$\theta$的变化量与弧长。由此得出：所有测地线都是闭的，长度为$2\pi$。
4. 计算$h(x) = \frac12 (x - x^3)$在赤道和极点处的高斯曲率。
:::

::: exercise exr:rgeo-twenty-pairs {level=2 compute=true}
取半轴为$1$、$1.5$和$2$的椭球，其中第三个轴通过两极。对$i = 1, \dots, 20$，令$\{t\}$为$t$的小数部分，并取坐标为
$$ p = \Big( \frac{\pi}{3} \big( 1 + \{i \sqrt2 + \tfrac12\} \big) , \, 2\pi \{i \sqrt3 + \tfrac12\} \Big) , \qquad q = \Big( \frac{\pi}{3} \big( 1 + \{i \sqrt5 + \tfrac12\} \big) , \, \theta(p) + \pi \{i \sqrt7 + \tfrac12\} \Big) . $$
这个包有`Ellipsoid`、`Shoot`和`Shortest`。

1. 用十个初始方向作射击法，找出由$p$到$q$的最短测地线。再用$q$，也取$\theta - 2\pi$。为什么？
2. 该程序对$d(p, q)$证明了什么，又未证明什么？
:::

::: exercise exr:rgeo-lean {level=2 lean=true}
在$\mathbb{R}^n$中，设$v$为曲线的速度，$a$为其加速度。在 Lean 中证明：若对一切$t$，$a(t)$与$v(t)$都正交，则$|v|$为常数。

```lean
example {n : ℕ} (v a : ℝ → EuclideanSpace ℝ (Fin n)) (hv : ∀ t, HasDerivAt v (a t) t)
    (h : ∀ t, inner ℝ (v t) (a t) = 0) (t : ℝ) : ‖v t‖ = ‖v 0‖ := by
  sorry
```
:::
