---
title: 答案与解法
---

## 自我检测

::: answer chk:dep-gronwall
1. @thm:dep-gronwall与$\alpha = 2$和$\beta = 3$相乘得$u(t) \le 2e^{3t}$，因此$u(1) \le 2e^3 \approx 40.2$。
2. 假设是$u(t) \le 0 + \int_0^t (u(s) + 1) \, ds$，所以$C = 0$，$L = 1$和$\varepsilon = 1$，并且$u(t) \le e^t - 1$。
3. $u(t) = C e^{L(t - a)}$ 满足假设且取等号，等于该界。
:::

::: answer chk:dep-continuous
1. 由@eq:dep-two-starts可知，距离最多为$10^{-6} e^6 \approx 4.0 \cdot 10^{-4}$。
2. 由@eq:dep-continuous知，起始相等时，最多为$10^{-3}(e^2 - 1) \approx 6.4 \cdot 10^{-3}$。
3. 在最大区间末尾附近，经过附近点的解可能更早停止，如$x' = x^2$所示。紧致区间给出紧致管状区域，其上有利普希茨常数和有限因子$e^{L(t_1 - t_0)}$。
:::

::: answer chk:dep-variational
1. 这里 $f'(x) = 2x$，所以 $X' = \frac{2}{1 - t} X$，其中 $X(0) = 1$。解为 $X(t) = (1 - t)^{-2}$，定义在 $(-\infty, 1)$ 上。
2. $X(t) = e^{(t - t_0) A}$，其中常数矩阵为 $A = D\mathbf{f}(\mathbf{x}^*)$。
3. 矩阵 $A(t)$ 只依赖于已知解 $\mathbf{x}$，未知的 $X$ 只通过乘积 $A(t)X$ 出现。
:::

::: answer chk:dep-differentiable
1. $z = \partial_\mu e^{\mu t} = t e^{\mu t}$。这里 $D_x f = \mu$ 且 $D_\mu f = x = e^{\mu t}$，并有 $z' = e^{\mu t} + \mu t e^{\mu t} = \mu z + x$，其中 $z(0) = 0$。
2. 不对。函数$x^{1/3}$在$0$处不可导，甚至在那里不是局部利普希茨的。经过$0$有许多解，所以$0$附近没有流。
3. 第一步需要一个 $\rho$，对所有 $t \in [t_0, t_1]$ 以及以 $\mathbf{x}(t)$ 为中心的球内所有点都成立；第二步需要 $A_k \to A$ 关于 $t$ 一致成立。连续性对每个 $t$ 给出一个 $\rho$，而不是对所有 $t$ 给出同一个。
:::

::: answer chk:dep-liouville
1. $\operatorname{tr} A = -3$，所以由 @eq:dep-det-exp 得 $\det e^{tA} = e^{-3t}$。
2. 散度是$\partial y/\partial x + \partial(x - x^3 - y)/\partial y = -1$，因此流不保持面积。由@prop:dep-volume可知，单位正方形在$t = 2$时的像的面积为$e^{-2} \approx 0.135$。
3. 由@eq:dep-liouville可知，它是实数的指数。
:::

::: answer chk:dep-one-step
1. 阶数是$2$。由@eq:dep-global-error可知，界缩小为原来的 1/$10^2 = 100$。
2. 由$p = 1$、$C = 2$和$\Lambda = 2$，界@eq:dep-global-error为$\frac{2h}{2}(e^2 - 1) = (e^2 - 1)h \approx 6.4h$。
3. 它比较用 $n$、$2n$ 和 $4n$ 步运行得到的终值。若误差约为 $\mathbf{C}h^p$，则两个差值之比为 $2^p$，精确解被消去。
:::

::: answer chk:dep-step-control
1. Heun 方法具有$p = 2$，因此两步的误差约为$3 \cdot 10^{-6}/(2^2 - 1) = 10^{-6}$。
2. 该步被拒绝，因为$\mathrm{est} > \mathrm{tol}$。因子是$0.9 \cdot 32^{-1/5} = 0.9/2 = 0.45$，因此求解器从同一点尝试步长$0.45h$。
3. 步长受稳定性限制，而非精度。对于线性部分$-50y$，每步将误差乘以$R(-50h)$，而$|R(-50h)| \le 1$需要$50h \le 3.3$，因此$h \le 0.066$。
:::

::: answer chk:dep-sensitive
1. 由$x = y = \sqrt{72}$与$z = 27$得：$x' = 10 \cdot 0 = 0$，$y' = \sqrt{72}(28 - 27) - \sqrt{72} = 0$及$z' = 72 - \tfrac83 \cdot 27 = 0$。
2. 误差$10^{-6} e^{0.9t}$当$t = \ln(10^5)/0.9 \approx 12.8$时达到$0.1$。取$10^{-12}$时，时间为$\ln(10^{11})/0.9 \approx 28.1$。再增加六位数字只多给出约$15$个单位时间。
3. 不对。旋转的流是平面的旋转，因此对所有 $t \ge 0$ 都有$\lVert \varphi_t(\boldsymbol{\eta}) - \varphi_t(\boldsymbol{\xi}) \rVert = \lVert \boldsymbol{\eta} - \boldsymbol{\xi} \rVert$。对于给定的 $\delta > 0$，取 $\varepsilon = \delta$：每个满足 $\lVert \boldsymbol{\eta} - \boldsymbol{\xi} \rVert < \varepsilon$ 的 $\boldsymbol{\eta}$ 都保持在$\varphi_t(\boldsymbol{\xi})$的$\delta$以内，因此没有 $\delta$ 具有@def:dep-sensitive的性质。
:::

## 练习题

::: solution exr:dep-gronwall-2u
@thm:dep-gronwall取$\alpha = 1$和$\beta = 2$时给出$u(t) \le e^{2t}$。函数$u = e^{2t}$取等号，因为$1 + \int_0^t 2e^{2s} \, ds = e^{2t}$。函数$u = 0$满足假设，因为$0 \le 1$。该定理只给出上界。
:::

::: solution exr:dep-variational-square
沿$x(t) = \xi/(1 - t\xi)$，变分方程是$X' = 2x(t) X = \frac{2\xi}{1 - t\xi} X$，$X(0) = 1$。由于$\int_0^t \frac{2\xi}{1 - s\xi} \, ds = -2\log(1 - t\xi)$，$X(t) = (1 - t\xi)^{-2}$。直接计算，$\partial_\xi \frac{\xi}{1 - t\xi} = \frac{(1 - t\xi) + t\xi}{(1 - t\xi)^2} = (1 - t\xi)^{-2}$，是同一个函数，在解存在的区间上成立。
:::

::: solution exr:dep-divergence
1. $\operatorname{div} = \partial y/\partial x + \partial(-x^3)/\partial y = 0$。对每个方程$x'' = g(x)$，流保持面积。
2. $\operatorname{div} = (1 - y) + (-1 + x) = x - y$ 不等于 $0$，因此流不保持面积：在 $x > y$ 附近面积增大，在 $x < y$ 附近面积缩小。
3. $\operatorname{div} = -1 - 2 = -3$。面积缩小为$e^{-3t}$倍。
:::

::: solution exr:dep-linear-lambda
解为$(\xi e^{-t}, \eta e^{\lambda t})$，对$(\xi, \eta)$的导数为$\begin{bmatrix} e^{-t} & 0 \\ 0 & e^{\lambda t} \end{bmatrix}$，对$\lambda$的导数为$\mathbf{z} = (0, t\eta e^{\lambda t})$。在@eq:dep-parameter-variational中，有$D_{\mathbf{x}} \mathbf{f} = \begin{bmatrix} -1 & 0 \\ 0 & \lambda \end{bmatrix}$和$D_\lambda \mathbf{f} = (0, y)$。因此$z_1' = -z_1$，由$z_1(0) = 0$得$z_1 = 0$，而$z_2' = \lambda z_2 + \eta e^{\lambda t}$、$z_2(0) = 0$由$z_2 = t\eta e^{\lambda t}$解出，因为$z_2' = \eta e^{\lambda t} + \lambda t \eta e^{\lambda t}$。
:::

::: solution exr:dep-initial-time
对每个接近$0$的$s$，经过$(t_0 + s, \mathbf{x}(t_0 + s; t_0, \boldsymbol{\xi}))$的解都是同一个解，由唯一性可知：
$$ \mathbf{x}\big(t; t_0 + s, \mathbf{x}(t_0 + s; t_0, \boldsymbol{\xi})\big) = \mathbf{x}(t; t_0, \boldsymbol{\xi}) . $$
右边不依赖于$s$。由@thm:dep-differentiable应用于系统$\tau' = 1$，左边关于$s$属于类$C^1$。在$s = 0$处用链式法则求导：
$$ \frac{\partial \mathbf{x}}{\partial t_0}(t; t_0, \boldsymbol{\xi}) + X(t) \, \mathbf{f}(t_0, \boldsymbol{\xi}) = \mathbf{0} , $$
因为$\mathbf{x}(t_0 + s; t_0, \boldsymbol{\xi})$关于$s$在$0$处的导数为$\mathbf{f}(t_0, \boldsymbol{\xi})$，而关于初值的导数为$X(t)$。对于$x' = tx$，解为$\xi e^{(t^2 - t_0^2)/2}$。它关于$t_0$的导数为$-t_0 \xi e^{(t^2 - t_0^2)/2}$，且$X(t) = e^{(t^2 - t_0^2)/2}$，$f(t_0, \xi) = t_0 \xi$，正如公式所述。
:::

::: solution exr:dep-volume-rate
设$v(t) = \operatorname{vol} \varphi_t(D)$。当两边都有定义时，由群性质得$\varphi_{t + s}(D) = \varphi_s(\varphi_t(D))$，因此由@prop:dep-volume应用于紧集$\varphi_t(D)$，
$$ v(t + s) = \int_{\varphi_t(D)} \exp\Big( \int_0^s \operatorname{div} \mathbf{f}(\varphi_r(\boldsymbol{\eta})) \, dr \Big) \, d\boldsymbol{\eta} . $$
对于小的 $|s|$，被积函数是 $1 + s \operatorname{div} \mathbf{f}(\boldsymbol{\eta}) + R(s, \boldsymbol{\eta})$ 加上$|R(s, \boldsymbol{\eta})| \le \epsilon(s) |s|$，其中$\epsilon(s) \to 0$在紧集 $\varphi_t(D)$ 上一致成立，这由$\operatorname{div} \mathbf{f}$和流的均匀连续性保证。因此$\big(v(t + s) - v(t)\big)/s \to \int_{\varphi_t(D)} \operatorname{div} \mathbf{f}$。
:::

::: solution exr:dep-rk4-lipschitz
设$d = \lVert \mathbf{u} - \mathbf{v} \rVert$，并设$\mathbf{s}_i$和$\tilde{\mathbf{s}}_i$分别为从$\mathbf{u}$和$\mathbf{v}$出发的斜率。则$\lVert \mathbf{s}_1 - \tilde{\mathbf{s}}_1 \rVert \le Ld$，且
$$ \lVert \mathbf{s}_2 - \tilde{\mathbf{s}}_2 \rVert \le L\big(d + \tfrac12 h Ld\big) , \quad \lVert \mathbf{s}_3 - \tilde{\mathbf{s}}_3 \rVert \le Ld\big(1 + \tfrac12 hL + \tfrac14 h^2L^2\big) , \quad \lVert \mathbf{s}_4 - \tilde{\mathbf{s}}_4 \rVert \le Ld\big(1 + hL + \tfrac12 h^2L^2 + \tfrac14 h^3L^3\big) . $$
加权和$\tfrac16(1 \cdot \mathbf{s}_1 + 2\mathbf{s}_2 + 2\mathbf{s}_3 + \mathbf{s}_4)$给出
$$ \tfrac16 Ld \big( 6 + 3hL + h^2L^2 + \tfrac14 h^3L^3 \big) = Ld \big( 1 + \tfrac12 hL + \tfrac16 h^2L^2 + \tfrac1{24} h^3L^3 \big) . $$
:::

::: solution exr:dep-euler-local
精确解为$e^t$，所以$\tau(t, h) = e^{t + h} - e^t - he^t = e^t(e^h - 1 - h)$，约为$\tfrac12 e^t h^2$。该方法给出$y_k = (1 + h)^k$，在$t = 1$时有$k = N = 1/h$，所以误差为$e - (1 + h)^{1/h}$。由于$\tfrac1h \log(1 + h) = 1 - \tfrac12 h + O(h^2)$，有$(1 + h)^{1/h} = e \cdot e^{-h/2 + O(h^2)} = e - \tfrac12 eh + O(h^2)$。对于$h = 0.01$，误差为$0.01347$，且$\tfrac12 eh = 0.01359$。由@thm:dep-global-error取$\Lambda = 1$和$C = \tfrac12 e^{1 + h}$得约$\tfrac12 e(e - 1) h \approx 2.3h$，它比真值$1.36h$大不到$2$倍。
:::

::: solution exr:dep-heun-global
$\Phi(t, y, h) = \tfrac12\big(-y - (y - hy)\big) = -y(1 - \tfrac12 h)$，所以$\Lambda = 1 - \tfrac12 h \le 1$，我们可以取$\Lambda = 1$。精确解为$e^{-t}$，且$\tau(t, h) = e^{-t}\big(e^{-h} - 1 + h - \tfrac12 h^2\big)$。由泰勒定理得$|e^{-h} - 1 + h - \tfrac12 h^2| \le \tfrac16 h^3$，所以$|\tau| \le \tfrac16 h^3$，其中$p = 2$和$C = \tfrac16$。在$t = 1$处的界在$h = 0.1$时为$\tfrac{h^2}{6}(e - 1) \approx 2.9 \cdot 10^{-3}$。该方法给出$y_{10} = 0.905^{10} = 0.368541$，而$e^{-1} = 0.367879$，所以真实误差为$6.6 \cdot 10^{-4}$，约为该界的四分之一。
:::

::: solution exr:dep-damped
系统 $x' = v$、$v' = -kx - cv$ 的矩阵为 $\begin{bmatrix} 0 & 1 \\ -k & -c \end{bmatrix}$，其迹为 $-c$。由 @eq:dep-det-exp，得 $\det D\varphi_t = e^{-ct}$。圆盘在 $t = 4$ 处的面积为 $e^{-0.5 \cdot 4} = e^{-2} \approx 0.135$，对每一个 $k$ 成立。刚度 $k$ 改变图像的形状，但不改变其面积。
:::

::: solution exr:dep-second-variation
由@cor:dep-ck可知，$x$在$(t, \xi)$中属于$C^2$类，且混合偏导数可交换。对$X' = f'(x) X$在$\xi$中求导：$Y' = f''(x) X \cdot X + f'(x) Y$。初始值$X(0; \xi) = 1$与$\xi$无关，因此$Y(0) = 0$。对于$f(x) = x^2$，有$Y = \partial_\xi (1 - t\xi)^{-2} = 2t(1 - t\xi)^{-3}$。它在$t$中的导数为$\frac{2 + 4t\xi}{(1 - t\xi)^4}$，且$2xY + 2X^2 = \frac{4t\xi}{(1 - t\xi)^4} + \frac{2}{(1 - t\xi)^4}$，两者相同。
:::

::: solution exr:dep-order-compute
测试程序`TestOrderRoot`对软件包`rk`进行两项计算。对于摆，$n = 50, 100, 200, 400$给出实测阶数$3.873$、$3.944$、$3.973$和$3.987$，它们趋于$4$。对于$y' = \sqrt{t}$，每个$n$都给出$1.500$。该场在$t = 0$处不可微，因此@def:dep-order的阶数条件不成立。第一步的精确增量为$\tfrac23 h^{3/2}$，而该方法给出$\tfrac16 h \big(0 + 4\sqrt{h/2} + \sqrt{h}\big) \approx 0.638\, h^{3/2}$。所以仅第一步就产生约$0.029\, h^{3/2}$的误差，而全局误差的阶为$h^{3/2}$。
:::

::: solution exr:dep-lean
第一个命题是带有$\delta = 1$、$K = 2$和$\varepsilon = 0$的 Mathlib 界；`gronwallBound_ε0`将该界求值为$e^{2x}$。第二个命题以常数序列$c_k = h$和$b_k = C$应用`discrete_gronwall`。该文件已对照 Mathlib 检查。

```lean
open Set Real
theorem dep_gronwall (f f' : ℝ → ℝ) (b : ℝ)
    (hf : ContinuousOn f (Icc 0 b))
    (hf' : ∀ x ∈ Ico 0 b, HasDerivWithinAt f (f' x) (Ici x) x)
    (h0 : ‖f 0‖ ≤ 1) (hb : ∀ x ∈ Ico 0 b, ‖f' x‖ ≤ 2 * ‖f x‖) :
    ∀ x ∈ Icc 0 b, ‖f x‖ ≤ exp (2 * x) := by
  intro x hx
  have h := norm_le_gronwallBound_of_norm_deriv_right_le (δ := 1) (K := 2) (ε := 0)
    hf hf' h0 (fun y hy => by simpa using hb y hy) x hx
  simpa [gronwallBound_ε0] using h

theorem dep_discrete (u : ℕ → ℝ) (h C : ℝ) (hh : 0 ≤ h) (hC : 0 ≤ C) (u0 : u 0 = 0)
    (hu : ∀ n, u (n + 1) ≤ (1 + h) * u n + C) (n : ℕ) :
    u n ≤ n * C * exp (n * h) := by
  have := discrete_gronwall (u := u) (c := fun _ => h) (b := fun _ => C) (n₀ := 0)
    (by simp [u0]) (fun k _ => hu k) (fun _ _ => hh) (fun _ _ => hC) (Nat.zero_le n)
  simpa [u0, Finset.sum_const, Nat.card_Ico, nsmul_eq_mul] using this
```
:::

::: solution exr:dep-gronwall-zero
@thm:dep-gronwall与$\alpha = 0$相加得$u \le 0$，因此$u = 0$。关于唯一性，设$\mathbf{x}$和$\mathbf{y}$在$[t_0, t_1]$上解同一个问题。它们的图像构成$U$中的一个紧子集，且@lem:exu-compact-lipschitz在该子集上给出一个常数$L$。积分方程给出$\lVert \mathbf{x}(t) - \mathbf{y}(t) \rVert \le \int_{t_0}^t L \lVert \mathbf{x}(s) - \mathbf{y}(s) \rVert \, ds$，所以$\mathbf{x} = \mathbf{y}$在$[t_0, t_1]$上成立。向左的区间在时间反向后保持不变。
:::

::: solution exr:dep-abel
$(y, y')$的系统有矩阵$A(t) = \begin{bmatrix} 0 & 1 \\ -q & -p \end{bmatrix}$，且$\operatorname{tr} A = -p$。矩阵$X = \begin{bmatrix} y_1 & y_2 \\ y_1' & y_2' \end{bmatrix}$满足$X' = AX$，且$\det X = w$。@lem:dep-det给出$w(t) = w(t_0) \exp\big(-\int_{t_0}^t p\big)$。指数函数永不为$0$，因此$w$恰在$w(t_0) = 0$时为零，之后处处为零。
:::

::: solution exr:dep-variable-steps
如同证明@thm:dep-global-error、$e_{k+1} \le (1 + h_k \Lambda) e_k + C h_k^{p+1} \le (1 + h_k\Lambda) e_k + C h^p h_k$一样。我们断言$e_k \le (Ch^p/\Lambda)(e^{\Lambda(t_k - t_0)} - 1)$。这在$k = 0$中成立。如果它在$k$时成立，那么
$$ e_{k+1} \le \frac{Ch^p}{\Lambda} \Big( (1 + h_k\Lambda)\big(e^{\Lambda(t_k - t_0)} - 1\big) + h_k \Lambda \Big) = \frac{Ch^p}{\Lambda} \Big( (1 + h_k\Lambda) e^{\Lambda(t_k - t_0)} - 1 \Big) , $$
且$1 + h_k \Lambda \le e^{h_k \Lambda}$给出了$k + 1$的结论。自适应求解器选择可变步长，该界仅依赖于最大步长。
:::

::: solution exr:dep-gronwall-paper
对于$M > 0$，@cor:dep-gronwall-affine与$C = 0$，$L = M$和$\varepsilon = A$得出
$$ z(x) \le \frac{A}{M}\big(e^{M(x - x_0)} - 1\big) . $$
因为$e^{s} - 1 = \int_0^s e^r \, dr \le s e^s$对$s \ge 0$成立，此值至多为$A (x - x_0) e^{M(x - x_0)} \le A h e^{Mh}$，这正是该引理。对于$M = 0$，假设直接给出$z(x) \le A(x - x_0) \le Ah$。推论的界更优，在$x = x_0 + h$处好了一个因子$(1 - e^{-Mh})/(Mh) < 1$。

对参数，设$\mathbf{q} = (\mathbf{x}(t; \mu + \Delta\mu) - \mathbf{x}(t; \mu))/\Delta\mu$，并设$\mathbf{z}$满足@eq:dep-parameter-variational。当$\Delta\mu$很小时，它们的积分方程之差是一个很小的项，正如@thm:dep-differentiable证明的第 1 步所示。因此$z = \lVert \mathbf{q} - \mathbf{z} \rVert$满足引理的假设，其中$A$很小，引理使其在整个区间上都很小。因此关于该参数的导数存在，并满足变分方程。
:::

::: solution exr:dep-order-three
取$b = (\tfrac14, 0, \tfrac34)$和$c = (0, \tfrac13, \tfrac23)$：有$\sum b_i = 1$、$\sum b_i c_i = \tfrac34 \cdot \tfrac23 = \tfrac12$、$\sum b_i c_i^2 = \tfrac34 \cdot \tfrac49 = \tfrac13$和$\sum b_i a_{ij} c_j = b_3 a_{32} c_2 = \tfrac34 \cdot \tfrac23 \cdot \tfrac13 = \tfrac16$。这些是阶$3$的四个条件。但$\sum b_i c_i^3 = \tfrac34 \cdot \tfrac8{27} = \tfrac29 \ne \tfrac14$，因此阶$4$的一个条件不成立；由[@hairer1993，第二节第 2 部分]可知，阶数恰为$3$。

对于$y' = \lambda y$和$z = h\lambda$，斜率分别为$\lambda y$、$\lambda y(1 + \tfrac13 z)$和$\lambda y\big(1 + \tfrac23 z + \tfrac29 z^2\big)$。因此$R(z) = 1 + \tfrac14 z + \tfrac34 z\big(1 + \tfrac23 z + \tfrac29 z^2\big) = 1 + z + \tfrac12 z^2 + \tfrac16 z^3$，这是$e^z$的$3$次泰勒多项式。
:::
