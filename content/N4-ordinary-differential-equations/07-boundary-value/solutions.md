---
title: 答案与解法
---

## 自我检测

::: answer chk:bvp-problems
1. $y'' = 0$的解为$y = c_1 t + c_2$。条件$y(0) = 1$给出$c_2 = 1$，以及$y'(1) = c_1 = 2$。所以$y = 2t + 1$。
2. 条件$y(0) = 0$使$y = c \sin 2t$成立，当且仅当$\sin 2b \ne 0$成立，即$b$不是$\frac{\pi}{2}$的倍数时，$y(b) = c \sin 2b = 1$有且仅有一个解$c$。对于这些倍数，则无解。
3. 它们并未分离，因为每种情况都涉及两个端点：$B_1 y = y(0) - y(1)$和$B_2 y = y'(0) + y'(1)$。
:::

::: answer chk:bvp-alternative
1. 齐次问题的解为$c \sin \omega t$，其中$\sin \omega \pi = 0$，因此第二种情况恰好当$\omega$为正整数时成立。
2. 由@prop:bvp-solvability取$z = \sin t$可知，只有当$\int_0^\pi t \sin t \, dt = 0$成立时才有解。这个积分等于$\big[ -t \cos t + \sin t \big]_0^\pi = \pi$，所以没有解。
3. $y'' = 0$的解为$c_1 t + c_2$，且在两端都有$y' = c_1 = 0$，所以解只能是常数。若$y$满足这些条件且解$y'' = g$，则$\int_0^1 g \, dt = y'(1) - y'(0) = 0$。
:::

::: answer chk:bvp-green
1. 对于$g(s) = s$，
$$ y(t) = (1 - t) \int_0^t s^2 \, ds + t \int_t^1 (1 - s) s \, ds = \frac{(1 - t) t^3}{3} + t \Big( \frac16 - \frac{t^2}{2} + \frac{t^3}{3} \Big) = \frac{t - t^3}{6} , $$
和 $y(\frac12) = \frac{1}{16}$。
2. 由@ex:bvp-green-tent结合$a = 0$，在$t \le s$时$b = 2$为$G_0(t, s) = \frac12 t (2 - s)$，在$s \le t$时为$\frac12 s (2 - t)$。$t$的斜率在$s$左侧为$\frac12 (2 - s)$，右侧为$-\frac{s}{2}$，两者之差为$-1$。
3. 一般不成立。由阿贝尔公式，$y'' + t y' = 0$的朗斯基行列式为$W(s) = W(0) e^{-s^2/2}$；交换$t$与$s$时$G(t, s) = u(\min) v(\max) / W(s)$会改变，因为在$[0, 1]$中当$s \ne t$时$W(s) \ne W(t)$。乘以$P = e^{t^2/2}$得到自伴形式$(e^{t^2/2} y')' = e^{t^2/2} g$，其@prop:bvp-green-symmetric是对称的。
:::

::: answer chk:bvp-maximum
1. $y = t^2$有$y'' = 2 \ge 0$，且在$0$处取得最小值。该定理是关于极值的。应用于$-y$时，就需要$y'' \le 0$。
2. 这里$q = e^t \ge 0$，$g = 1 \ge 0$，故由@prop:bvp-green-sign得$y \ge 0$。在$K = 1$和$b - a = 1$下，界@eq:bvp-max-bound给出$y \le \frac18$。
3. 由此得$\gamma + p > 0$，所以$z'' + p z' = \gamma (\gamma + p) e^{\gamma(t - c)} > 0$，这正是$t_1$处出现矛盾所需的严格不等式。
:::

::: answer chk:bvp-eigen
1. 由@prop:bvp-dirichlet-eigen与$L = 2$：$\lambda_n = \frac{n^2 \pi^2}{4}$对$n \ge 1$，其特征函数为$\sin \frac{n\pi t}{2}$。
2. 证明中的分部积分法可行：由于$y y'$在两端都为零，故$\lambda > 0$。再由$y = \sin \mu t$与$\lambda = \mu^2$得$y'(1) = \mu \cos \mu = 0$，由此得$\mu = (n - \frac12)\pi$。因此对$n \ge 1$，$\lambda_n = (n - \frac12)^2 \pi^2$成立，特征函数为$\sin (n - \frac12)\pi t$。
3. $b_1 = 2 \int_0^1 \sin \pi t \, dt = \frac{4}{\pi}$.
:::

::: answer chk:bvp-nonlinear
1. $f(t, y) = \frac12 \sin y + t$满足$|f_y| \le \frac12$，故$L = \frac12$，$\kappa = \frac{1}{2 \cdot 8} = \frac{1}{16} < 1$。@thm:bvp-nonlinear对任意端值恰好给出一个解。
2. $2 \arctan y$的导数为$\frac{2}{1 + y^2} \le 2$，故$L = 2$，条件是$\frac{2 b^2}{8} < 1$，即$b < 2$。由于$2 \arctan y$递增，单调性论证在每个区间上给出唯一性，但不保证存在性。
3. 利用$\ell = 0$和$f(s, 1) = 1$，得$T y_0(t) = -\int_0^1 G_0(t, s) \, ds = -\frac12 t (1 - t)$。
:::

::: answer chk:bvp-numerics
1. $y(t; m) = m \sinh t$，所以$F(m) = m \sinh 1 - 1$。由$F(0) = -1$和$F(1) = \sinh 1 - 1$，割线步给出$m_2 = 1 - \frac{\sinh 1 - 1}{\sinh 1} = \frac{1}{\sinh 1} = 0.85092$，即精确斜率。
2. 这些方程是$2 y_1 - y_2 = \frac{1}{16}$、$-y_1 + 2 y_2 - y_3 = \frac{1}{16}$和$-y_2 + 2 y_3 = \frac{1}{16}$，解为$y_1 = y_3 = \frac{3}{32}$、$y_2 = \frac18$。这些是$\frac12 t(1 - t)$的精确值，因为$y'''' = 0$。
3. 它被$100$除。
:::

## 练习题

::: solution exr:bvp-simple
1. $y = \frac12 t^2 + c_1 t + c_2$，其中$c_2 = 0$，$\frac12 + c_1 = 0$，所以$y = \frac12 t (t - 1)$。它是$-1$乘以$\int_0^1 G_0(t, s) \, ds = \frac12 t(1 - t)$，理应如此，因为$-y = \frac12 t(1-t)$是$-y'' = 1$的解。
2. $y(0) = 0$给出$c_2 = 0$，且$y'(1) = 1 + c_1 = 0$给出$y = \frac12 t^2 - t$。
3. $y'(0) = c_1 = 0$，然后 $y'(1) = 1 \ne 0$。齐次问题有常数解，因此问题属于@thm:bvp-alternative的第二种情况，且@chk:bvp-alternative、$\int_0^1 1 \, dt = 0$的条件不成立。
:::

::: solution exr:bvp-which
1. $y(0) = 0$留下$y = c \sin t$，且$y'(\pi) = -c = 1$。恰好一个解：$y = -\sin t$。
2. $y'(0) = 0$留下$y = c \cos t$，且$y'(\pi) = -c \sin \pi = 0 \ne 1$。无解。
3. $y(0) = 1$给出$y = \cos t + c \sin t$，且$y(\frac{\pi}{2}) = c = 0$。恰好一个解：$y = \cos t$。
4. $y(0) = 0$留下$y = c \sin 2t$，它对每个$c$都在$\pi$处为零。有无穷多解。
:::

::: solution exr:bvp-neumann
1. 解为 $y = c_1 \cosh \mu t + c_2 \sinh \mu t$。则 $y'(0) = c_2 \mu = 0$得 $c_2 = 0$，且 $y'(\pi) = c_1 \mu \sinh \mu\pi = 0$得 $c_1 = 0$，因为 $\sinh \mu \pi > 0$。
2. 当$\lambda = 0$时，满足两端条件$y' = 0$的解$c_1 t + c_2$是常数函数。当$\lambda = \mu^2 > 0$时，$y'(0) = 0$留下$y = c \cos \mu t$，而$y'(\pi) = -c \mu \sin \mu \pi = 0$要求$\mu = n$。所以对$n \ge 0$，特征值为$n^2$，特征函数为$\cos nt$，与@prop:bvp-dirichlet-eigen中$L = \pi$的情形相同。
:::

::: solution exr:bvp-cable
1. $y' = \sinh\big( k(t - t_0) \big)$和$y'' = k \cosh\big( k(t - t_0) \big)$。由于$1 + \sinh^2 = \cosh^2$和$\cosh > 0$，$k \sqrt{1 + y'^2} = k \cosh\big( k(t - t_0) \big) = y''$。
2. 由对称性 $t_0 = 0$，且 $\cosh 1 + c = 2$得 $c = 2 - \cosh 1 = 0.45692$。最低点为 $(0, 1 + c) = (0, 1.45692)$。
3. 方程为$\cosh(1 + t_0) + c = 0$和$\cosh(1 - t_0) + c = 1$。两式之差为$\cosh(1 - t_0) - \cosh(1 + t_0) = -2 \sinh 1 \sinh t_0 = 1$，所以$\sinh t_0 = -\frac{1}{2 \sinh 1}$，$t_0 = -0.41357$。于是$c = -\cosh(1 + t_0) = -1.17694$。最低点在$t_0$，位于较低立柱一侧。
:::

::: solution exr:bvp-green-mixed
1. $y = c_1 t + c_2$与$y(0) = c_2 = 0$和$y'(1) = c_1 = 0$。
2. 对于$L y = y''$，构造给出$u = -t$和$v = 1$；取$u = t$。则$W = u v' - u' v = -1$，由@eq:bvp-green-formula得$-t$（当$t \le s$时）和$-s$（当$s \le t$时），即$-\min(t, s)$。$-y''$的格林函数为$\min(t, s)$。
3. $y(t) = \int_0^t s \, ds + \int_t^1 t \, ds = \frac{t^2}{2} + t(1 - t) = t - \frac{t^2}{2}$。它是@exr:bvp-simple第二问答案的$-1$倍，因为那里的方程是$y'' = 1$。
:::

::: solution exr:bvp-green-helmholtz
1. 对于$L y = y'' - y$取$u = \sinh t$与$u(0) = 0$，再取$v = \sinh(1 - t)$与$v(1) = 0$。然后
$$ W = u v' - u' v = -\sinh t \cosh(1 - t) - \cosh t \sinh(1 - t) = -\sinh 1 . $$
由@eq:bvp-green-formula得$-\frac{\sinh t \sinh(1 - s)}{\sinh 1}$（当$t \le s$时），而$-y'' + y$的格林函数是它的$-1$倍，即所给公式。
2. 对于$0 \le t, s \le 1$，两个因子$\sinh \min(t, s)$和$\sinh(1 - \max(t, s))$都至少为$0$，因此$G \ge 0$。当$t$和$s$互换时，公式不变。
3. 常数$1$是一个特解，通解为$1 + c_1 \cosh(t - \frac12) + c_2 \sinh(t - \frac12)$。关于$\frac12$的对称性给出$c_2 = 0$，而由$y(0) = 0$得$c_1 = -1/\cosh \frac12$。同一函数也可由$\int_0^1 G(t, s) \, ds$得出。
:::

::: solution exr:bvp-shooting-linear
1. 函数$t$满足该方程，所以$y(t; m) = t + (m - 1) \sin t$，它满足$y(0) = 0$和$y'(0) = m$。进而$F(m) = 1 + (m - 1) \sin 1 - 2 = (m - 1) \sin 1 - 1$。
2. $F(m) = 0$给出$m = 1 + \frac{1}{\sin 1} = 1 + 1.18840 = 2.18840$。
3. $F(0) = -\sin 1 - 1$，$F(1) = -1$，所以$m_2 = 1 - (-1) \frac{1 - 0}{-1 + \sin 1 + 1} = 1 + \frac{1}{\sin 1}$。方程是线性的，所以由@prop:bvp-shooting，$F$是仿射的，割线是$F$的图像。
:::

::: solution exr:bvp-tridiagonal-small
1. 取$h^2 = \frac{1}{16}$和$g(t_i) = \frac{i}{4}$，方程为
$$ 2 y_1 - y_2 = \tfrac{1}{64} , \qquad -y_1 + 2 y_2 - y_3 = \tfrac{2}{64} , \qquad -y_2 + 2 y_3 = \tfrac{3}{64} . $$
消元得到 $m_1 = 2$, $x_1 = \frac{1}{128}$; $c_1 = -\frac12$, $m_2 = \frac32$, $x_2 = \frac{5}{192}$; $c_2 = -\frac23$, $m_3 = \frac43$, $x_3 = \frac{7}{128}$。回代得 $y_3 = \frac{7}{128}$, $y_2 = \frac{5}{192} + \frac23 \cdot \frac{7}{128} = \frac{1}{16}$ 和 $y_1 = \frac{1}{128} + \frac12 \cdot \frac{1}{16} = \frac{5}{128}$。
2. 精确解为$y = \frac16 (t - t^3)$，由@chk:bvp-green给出，并满足$y(\frac14) = \frac{5}{128}$、$y(\frac12) = \frac{8}{128}$和$y(\frac34) = \frac{7}{128}$。@thm:bvp-finite-difference的证明用$M_4 = \max |y''''|$估计误差，这里$y'''' = 0$。差商@eq:bvp-central-difference对三次多项式是精确的，所以精确值满足该方程组。
:::

::: solution exr:bvp-solvability
1. $\int_0^\pi \sin 2t \sin t \, dt = \int_0^\pi 2 \sin^2 t \cos t \, dt = \big[ \frac23 \sin^3 t \big]_0^\pi = 0$。函数$-\frac13 \sin 2t$满足$y'' + y = \frac43 \sin 2t - \frac13 \sin 2t = \sin 2t$，且在$0$和$\pi$处为零；解是该函数加上$\sin t$的倍数。
2. $\int_0^\pi \sin^2 t \, dt = \frac{\pi}{2} \ne 0$.
3. $\int_0^\pi (t - \frac{\pi}{2}) \sin t \, dt = \pi - \frac{\pi}{2} \cdot 2 = 0$，所以存在解。函数$t - \frac{\pi}{2} + A \cos t$满足该方程，且$y(0) = 0$给出$A = \frac{\pi}{2}$；然后$y(\pi) = \frac{\pi}{2} - \frac{\pi}{2} = 0$。解为$t - \frac{\pi}{2} + \frac{\pi}{2} \cos t + c \sin t$。
:::

::: solution exr:bvp-compute
1. 经过$4000$阶龙格-库塔步长，$F$在$-36$与$-35$之间及$-9$与$-8$之间变号，割线法得到斜率$-8.0000000$和$-35.858549$。前者与精确解的$y'(0) = -8$一致。
2. 取$M_4 = \max |y''''| = 1$时，界为$\frac{h^2}{96}$。最大误差依次为$8.53 \cdot 10^{-5}$、$2.13 \cdot 10^{-5}$、$5.34 \cdot 10^{-6}$和$1.33 \cdot 10^{-6}$，分别对应$n = 10, 20, 40, 80$，均低于界$1.04 \cdot 10^{-4}$、$2.60 \cdot 10^{-5}$、$6.51 \cdot 10^{-6}$和$1.63 \cdot 10^{-6}$，相邻误差之比为$4.0$。
3. 用$100$步龙格-库塔打靶法得$y(\frac12) = 0.1131811$，接近精确值$1 - 1/\cosh\frac12 = 0.11318112$，误差约为$2 \cdot 10^{-11}$，来自方法的四阶精度。取$n = 80$的有限差分法在该处误差约为$10^{-6}$。对此问题，相同工作量下打靶法更精确；而有限差分法可推广到打靶法不稳定的问题，如@pit:bvp-shooting-unstable。
:::

::: solution exr:bvp-lean
这两个积分都是$\frac{1}{16}$。对于第一个积分，`intervalIntegral.integral_div`提取因子$\frac12$，而`integral_id`得到$\int_0^{1/2} s \, ds = \frac18$。对于第二个积分，`intervalIntegral.integral_sub`将$1 - s$拆开，这要求两个函数都可积，由连续性可知，而`intervalIntegral.integral_const`处理常数项。然后`norm_num`完成运算。该文件已与Mathlib核对。

```lean
theorem bvp_tent :
    (∫ s in (0:ℝ)..(1/2), s / 2) + (∫ s in (1/2:ℝ)..1, (1 - s) / 2) = 1 / 8 := by
  have h1 : ∫ s in (0:ℝ)..(1/2), s / 2 = 1 / 16 := by
    rw [intervalIntegral.integral_div, integral_id]
    norm_num
  have h2 : ∫ s in (1/2:ℝ)..1, (1 - s) / 2 = 1 / 16 := by
    rw [intervalIntegral.integral_div, intervalIntegral.integral_sub, integral_id,
      intervalIntegral.integral_const]
    · norm_num
    · exact continuous_const.intervalIntegrable _ _
    · exact continuous_id.intervalIntegrable _ _
  rw [h1, h2]
  norm_num
```
:::

::: solution exr:bvp-periodic
1. 所有解$c_1 \cos t + c_2 \sin t$的$y'' + y = 0$具有周期$2\pi$，因此满足两个条件。
2. 若$y$是解，且$z$取$\cos t$或$\sin t$，则$\int_0^{2\pi} g z \, dt = \big[ y' z - y z' \big]_0^{2\pi} = 0$，因为$y$、$y'$、$z$和$z'$在$0$和$2\pi$处取相同的值。反过来，方程的解正是$y_p + c_1 \cos t + c_2 \sin t$。含$c_1$和$c_2$的项满足条件，因此解存在当且仅当$y_p(2\pi) = y_p(0) = 0$和$y_p'(2\pi) = y_p'(0) = 0$。这里
$$ y_p(2\pi) = \int_0^{2\pi} \sin(2\pi - s) g(s) \, ds = -\int_0^{2\pi} g \sin s \, ds , \qquad y_p'(2\pi) = \int_0^{2\pi} g \cos s \, ds , $$
这给出了条件。
3. 两个积分在$g = \cos 2t$处都为零，且$-\frac13 \cos 2t$是一个周期解。解为$-\frac13 \cos 2t + c_1 \cos t + c_2 \sin t$。
:::

::: solution exr:bvp-maximum-q
1. $y'' + y = 0 \ge 0$，且$\sin t$在$\frac{\pi}{2} \in (0, \pi)$处取得最大值$1$，且不为常数。
2. 令$C = \cos \frac{\omega\pi}{2} = \cos \frac{3\pi}{4} = -\frac{1}{\sqrt 2}$。则$-y'' = \frac{1}{C} \cos\big( \omega(t - \frac{\pi}{2}) \big)$与$-\omega^2 y = -\frac{1}{C} \cos\big( \omega(t - \frac{\pi}{2}) \big) + 1$，二者之和为$1$。在$t = 0$和$t = \pi$处，余弦值为$\cos(\mp \frac{\omega\pi}{2}) = C$，因此$y = 0$。在中点$y(\frac{\pi}{2}) = \frac49 (-\sqrt2 - 1) = -1.073 < 0$处，尽管有$g = 1 \ge 0$。
3. 在证明的第一部分，对$(\alpha, \beta)$中的点有$e'' \ge q e$；而由$q < 0$和$e > 0$可得右边为负。因此$e'' \ge 0$不成立，@thm:bvp-maximum不能应用。
:::

::: solution exr:bvp-monotone
1. 设$y$和$z$为解，$e = y - z$，因此$e(a) = e(b) = 0$和$e'' = f(t, y) - f(t, z)$。在$e > 0$处有$y > z$，所以$e'' \ge 0$。若$e$取正值，则取该点周围满足$e > 0$的最大区间$(\alpha, \beta)$：函数$e$在此区间上是凸的，且$e(\alpha) = e(\beta) = 0$，于是$e \le 0$，矛盾。同样，$e$不取负值，因此$y = z$。
2. $y^3$ 和 $2 \arctan y$ 都是递增的，因此每个问题在每个区间上至多有一个解。
3. 这里$f = \frac32 y^2$在$y < 0$时递减。两个解的差$e$在$(0, 1)$上为正，因为第二个解位于第一个解之下。在第二个解为负且$|z| > |y|$的地方，有$y^2 < z^2$，所以$e'' = \frac32 (y^2 - z^2) < 0$，凸性不成立。
:::

::: solution exr:bvp-green-trace
1. $\int_0^1 t (1 - t) \, dt = \frac12 - \frac13 = \frac16$.
2. 由@eq:bvp-sine-coefficient和$G_0$的对称性，再根据@eq:bvp-green-eigen，系数为$2 \int_0^1 G_0(t, s) \sin (n\pi s) \, ds = \frac{2 \sin n\pi t}{n^2 \pi^2}$。
3. 当$s = t$时，一致收敛允许逐项积分，且$\int_0^1 2 \sin^2 n\pi t \, dt = 1$。因此$\frac16 = \sum_{n \ge 1} \frac{1}{n^2 \pi^2}$，从而$\sum_n \frac{1}{n^2} = \frac{\pi^2}{6}$。
:::

::: solution exr:bvp-fourier-tent
1. 取$c = n\pi$，分部积分一次得$\int_0^1 t(1 - t) \sin ct \, dt = \frac1c \int_0^1 (1 - 2t) \cos ct \, dt$，因为边界项为零。再积分一次得$\frac{1}{c^2} \big[ (1 - 2t) \sin ct \big]_0^1 + \frac{2}{c^2} \int_0^1 \sin ct \, dt = \frac{2 (1 - \cos c)}{c^3}$。由$\cos n\pi = (-1)^n$得$b_n = \frac{4 (1 - (-1)^n)}{n^3 \pi^3}$。
2. 在$t = \frac12$处，对$n = 1, 3, 5, \dots$中的【n】，$\sin \frac{n\pi}{2}$取$1, -1, 1, \dots$，所以$\frac14 = \frac{8}{\pi^3} \big( 1 - \frac{1}{3^3} + \frac{1}{5^3} - \cdots \big)$。
3. 前$10$项的和是$0.968885$，且$\frac{\pi^3}{32} = 0.968946$。误差小于第一个被省略的项$\frac{1}{21^3} = 0.000108$，因为每个递减的交错级数都满足此性质。
:::

::: solution exr:bvp-green-paper
1. 在第5篇文献中，格林考虑一个“与大地相通”的导电面，因此其电势为$0$，另有一个位于$p$的单位电荷。该电荷在表面上感应出电荷密度。$U$是点电荷与感应电荷的总电势：它在$p$附近的行为像$\frac1r$，且在表面上为零。由他关于两个函数的定理，可得到在$p$处的$V$为表面上$\bar V$乘以感应密度的积分，符号取其公式（6）的符号。电荷密度是$U$法向导数的倍数。
2. 设$z = G_0(\cdot, s)$。在$[0, s]$上和在$[s, 1]$上都有$z'' = 0$，因此$y'' z - y z'' = (y' z - y z')'$在这两段上的积分是
$$ -\int_0^1 g z \, dt = \big[ y' z - y z' \big]_0^{s^-} + \big[ y' z - y z' \big]_{s^+}^1 . $$
当$z(0) = z(1) = 0$时，$z$在$s$处连续，且跃变为$z'(s^+) - z'(s^-) = -1$，右边为$-y(s) + \alpha z'(0) - \beta z'(1)$。因此$y(s) = \int_0^1 G_0(t, s) g(t) \, dt + \alpha z'(0) - \beta z'(1)$，其中$z'(0) = 1 - s$，$z'(1) = -s$。
3. $G_0(\cdot, s)$起$U$的作用：它在边界$\{0, 1\}$处为零，并在$s$处具有一维问题中的奇性——该点是角点，其跳跃$-1$替代了$\frac1r$。导数$z'(0)$和$-z'(1)$是两个边界点处沿内法线方向的导数。边界值$\alpha$、$\beta$以它们为权重进入，正如$\bar V$以$U$的法向导数为权重进入。
:::

::: solution exr:bvp-bratu-paper
1. 令$c = \cosh \frac{\theta}{4}$，$x = (t - \frac12) \frac{\theta}{2}$。则$u = -2 \ln \cosh x + 2 \ln c$，$u' = -\theta \tanh x$，$u'' = -\frac{\theta^2}{2} \cosh^{-2} x$。又$e^u = c^2 \cosh^{-2} x$，所以$u'' + \lambda e^u = \cosh^{-2} x \big( \lambda c^2 - \frac{\theta^2}{2} \big)$；当$\theta^2 = 2 \lambda c^2$时，它等于$0$。在$t = 0$和$t = 1$处，$\cosh x = c$，所以$u = 0$。
2. 过点$0$的直线$\frac{\theta}{\sqrt{2\lambda}}$在与凸曲线$\cosh \frac{\theta}{4}$相切时，函数值和斜率相等：$\frac{\theta}{\sqrt{2\lambda}} = \cosh \frac{\theta}{4}$和$\frac{1}{\sqrt{2\lambda}} = \frac14 \sinh \frac{\theta}{4}$。两边相除得$\frac{\theta}{4} \tanh \frac{\theta}{4} = 1$。牛顿法给出$x = 1.199679$，因此$\theta_c = 4.798715$和$\lambda_c = \frac{\theta_c^2}{2 \cosh^2 x} = 3.513831$。
3. $\sqrt{\lambda_c} = 1.874521$是Bratu的$1.8745$。如果$u$在$u'' + \lambda e^u = 0$上满足$[0, b]$，则$w(\tau) = u(b\tau)$具有$w'' = b^2 u''$，因此$w'' + \lambda b^2 e^w = 0$在$[0, 1]$上成立。对于$\lambda b^2 \le \lambda_c$，在$[0, b]$上存在解，即$\lambda \le \frac{1.8745^2}{b^2}$。
4. 经$400$步，牛顿法从$y = 0$收敛至下解，收敛速率为$u(\frac12) = 0.14054$，从$4 \sin \pi t$收敛至上解，收敛速率为$u(\frac12) = 4.091$，与表格中网格精度一致。
:::
