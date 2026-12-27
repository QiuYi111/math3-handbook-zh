---
title: 答案与解法
---

## 自我检测

::: answer chk:cif-formula
1. 点$\pi$在圆$|\zeta| = 3$内部，因此第一个积分是$2\pi i \cos \pi = -2\pi i$。点$4$在圆外部，因此第二个积分是$0$。
2. 函数$z^2$在单位圆上的取值相同。由@eq:cif-formula，圆内的值只取决于圆上的值，所以$f(z) = z^2$对$|z| < 1$成立。因此$f(0) = 0$，$f(1/2) = 1/4$。
3. 对于$z = e^{it}$，$\cos z = \cos(\cos t) \cosh(\sin t) - i \sin(\cos t) \sinh(\sin t)$。由@prop:cif-mean-value，$\cos z$在单位圆上的平均值为$\cos 0 = 1$。取实部。
:::

::: answer chk:cif-taylor
1. 极点是$1$和$2$。在$0$处，半径是$1$。在$3i$处，半径是$|3i - 1| = \sqrt{10}$。在$1.5$处，半径是$0.5$。
2. 由@eq:cif-derivatives与$n = 4$，积分等于$2\pi i \cos^{(4)}(0)/4! = \pi i/12$。
3. $D(0, r)$上的全纯函数由@cor:cif-smooth可知具有各阶导数；在$(-r, r)$上，它的复导数就是沿实轴的实导数。函数$|x|^3$在$x > 0$时有三阶导数$6$，在$x < 0$时有三阶导数$-6$，所以它在$0$处没有三阶导数。
:::

::: answer chk:cif-liouville
1. 由$M = 5$和$r = 2$，得@eq:cif-estimates推出$|f'(0)| \le 5/2$、$|f''(0)| \le 2 \cdot 5/4 = 5/2$和$|f^{(10)}(0)| \le 10! \cdot 5/2^{10} = 17718.75$。
2. 由@prop:cif-polynomial-growth可知，$f$是次数至多为$2$的多项式。这些估计也给出$|a_2| \le 1$和$|a_0| \le 3$。例：$f(z) = z^2$和$f(z) = 1 + z^2$。
3. 函数$1/f$是整函数，因为$f$没有零点，且$|1/f| \le 1$。由@thm:cif-liouville可知它为常数，所以$f$是常数。
:::

::: answer chk:cif-morera
1. 在紧集$K \subseteq \mathbb{D}$上，对某个$\rho$有$|z| \le \rho < 1$，所以$|z^n| \le \rho^n \to 0$在$K$上一致成立。在$\mathbb{D}$上的极限是$0$。在$\bar{\mathbb{D}}$上，这个序列在$z = -1$处甚至不收敛。
2. 在$\bar{\mathbb{D}}$上，各项的模至多为$1/n^2$，所以由@prop:cps-m-test该级数在这里一致收敛。由@thm:cif-weierstrass，其和函数在$\mathbb{D}$上全纯；由@cor:cif-series，它的导数是$\sum_{n \ge 1} z^{n - 1}/n$。
3. 该定理讨论的是$\mathbb{C}$的开集上的全纯函数。级数$\sum 2^{-n} \cos(4^n z)$在每个满足$\operatorname{Im} z \ne 0$的$z$处发散，因为$e^{4^n |\operatorname{Im} z|}/2$的增长像$|\cos(4^n z)|$。在$\mathbb{R}$上一致收敛并不能说明导数的情况，而这个$f$在任何点都没有导数。
:::

::: answer chk:cif-zeros
1. 阶分别是$3$、$3$和$4$，来自$z^2 (e^z - 1) = z^3 + \dots$、$\sin z - z = -z^3/6 + \dots$和$\cos(z^2) - 1 = -z^4/2 + \dots$。
2. 不对。在$1/n$这些点上，$n$取偶数值，$f(1/n) = 1/n$，所以由@thm:cif-identity有$f(z) = z$。但这样就有$f(1/3) = 1/3 \ne -1/3$。
3. 函数$f$和$z^3$在$[0, 1]$上相同，而这个集合在区域$\mathbb{C}$中有极限点。所以$f(z) = z^3$，且$f(i) = -i$。
:::

::: answer chk:cif-maximum
1. $|e^{x + iy}| = e^x$，所以最大值是$e$，在右边缘的每个点$1 + iy$处取得。
2. 由@cor:cif-maximum-boundary，在$\bar{\mathbb{D}}$上$|f| \le 1$。所以$|f|$在内部点$0$处取得最大值，由@thm:cif-maximum-modulus，$f$是常数，其值为$f(0) = 1$。
3. 取$f(z) = z$。它的模在$0$处取最小值$0$。该推论需要$f$没有零点，且$f(0) = 0$。
:::

::: answer chk:cif-general
1. 不对。点$1$不在$U$中，且$n(\Gamma', 1) = 1 - 0 = 1$。对在$U$上全纯的$f(z) = 1/(z - 1)$，有$\oint_{\Gamma'} f = 2\pi i - 0 \ne 0$。
2. 取$U = \mathbb{C} \setminus \{0\}$和$\Gamma = C(0, 5) - C(0, 1)$。不在$U$中的点只有$0$，且$n(\Gamma, 0) = 1 - 1 = 0$。所以$\oint_\Gamma f = 0$，这正是要证明的结论。
3. 第二步得到$U \cup V = \mathbb{C}$。没有它，$\varphi$在整个平面上都没有定义，Liouville定理就用不上。
:::

::: answer chk:cif-computing
1. 这些点是$1$和$-1$，且$f = 1$在这两点都成立。所以$\tilde a_0 = (1 + 1)/2 = 1$和$\tilde a_1 = (1 - 1)/2 = 0$。真正的$a_0$是$0$：系数$a_2 = 1$与$a_0$混叠，正如@eq:cif-aliasing在$j = 1$时所说。
2. 这里$a_m = 2^{-m-1}$，所以由@eq:cif-aliasing，$a_0$中的误差是$\sum_{j \ge 1} 2^{-jN - 1} = 1/(2(2^N - 1))$。当$2^N > 5 \cdot 10^9 + 1$时，它小于$10^{-10}$，所以从$N = 33$开始成立。
3. 由@eq:cif-rounding，相对于$a_{20} = 1/20!$的舍入误差约为$\varepsilon \, e^{0.1} \, 20!/0.1^{20} \approx 3 \cdot 10^{22}$。结果全是噪声。
:::

## 练习题

::: solution exr:cif-integrals
1. 函数$\zeta e^\zeta$是整函数，且$1$位于圆内。由@eq:cif-formula可知，该积分等于$2\pi i \cdot 1 \cdot e = 2\pi i e$。
2. 由@eq:cif-derivatives与$f = \sin$、$z = 0$及$n = 3$，该积分等于$2\pi i \sin'''(0)/3! = -2\pi i/6 = -\pi i/3$。
3. 写成$\frac{1}{(\zeta - 1)(\zeta - 2)} = \frac{1}{\zeta - 2} - \frac{1}{\zeta - 1}$。在$|\zeta| = 3$上，两个点都在圆内，积分是$2\pi i - 2\pi i = 0$。在$|\zeta| = 3/2$上，函数$1/(\zeta - 2)$在包含该圆的一个圆盘上全纯，所以它的积分是$0$，总积分是$-2\pi i$。
:::

::: solution exr:cif-radii
每种情况下，@thm:cif-analytic给出的半径至少等于到最近的函数不解析点的距离。半径不会更大，因为幂级数的和在收敛圆盘上连续，而函数在该点趋向$\infty$。

1. $\cos(x + iy) = \cos x \cosh y - i \sin x \sinh y$。要有零点必须$\cos x = 0$，因为$\cosh y > 0$。于是$\sin x = \pm 1$，所以$\sinh y = 0$且$y = 0$。因此$\cos$的零点是实点$\pi/2 + k\pi$，半径是$\pi/2$。
2. $1 + z + z^2$的零点是$-\frac12 \pm \frac{\sqrt 3}{2} i$，它们到$1$的距离都是$\sqrt{9/4 + 3/4} = \sqrt 3$。半径是$\sqrt 3$。
3. 极点是$\pm 2i$，它们到$1 + i$的距离分别是$|1 - i| = \sqrt 2$和$|1 + 3i| = \sqrt{10}$。半径是$\sqrt 2$。
:::

::: solution exr:cif-estimates-examples
1. 由@eq:cif-estimates与$n = 3$、$r = 2$及$M_r \le 10$得：$|f'''(0)| \le 3! \cdot 10/8 = 7.5$。
2. 对每个$r > 0$，$M_r \le e^r$，所以$|f^{(n)}(0)| \le n! \, e^r/r^n$。函数$r - n \ln r$在$r = n$处取最小值，取这个值得到$n! \, e^n/n^n$。
:::

::: solution exr:cif-growth
由@eq:cif-estimates，对每个$r > 0$有$|a_n| \le (1 + r^{3/2})/r^n$。当$r \to \infty$时，对$n \ge 2$，右边趋于$0$，所以$a_n = 0$。由@thm:cif-analytic，在$0$处的泰勒级数在$\mathbb{C}$上收敛到$f$，所以$f(z) = a_0 + a_1 z$。最后，$|a_0| = |f(0)| \le 1$。
:::

::: solution exr:cif-uniqueness
1. 函数$z^2$具有这个性质。它是唯一的：两个这样的函数在集合$\{1/n\}$上相同，这个集合在$\mathbb{D}$中有极限点$0$，所以由@thm:cif-identity，它们在$\mathbb{D}$上相同。
2. 不存在这样的点。在点$1/(2n)$上，函数值应为$2z$，所以$f(z) = 2z$由@thm:cif-identity可得。于是$f(1/(2n - 1)) = 2/(2n - 1)$，而这不是$1/n$。
3. 函数$f = 0$具有这一性质，且是唯一的。假设$f \ne 0$。由连续性得$f(0) = \lim f(1/n) = 0$。该圆盘是连通的，因此由@thm:cif-identity可知，点$0$处的零点具有有限阶数$k \ge 1$，且$f(z) = z^k g(z)$成立，其中$g$是全纯的，且$g(0) \ne 0$（@prop:cif-factor）。则$n^k |f(1/n)| = |g(1/n)| \to |g(0)| > 0$。但$n^k |f(1/n)| \le n^k e^{-n} \to 0$，矛盾。
:::

::: solution exr:cif-max-disc
对于$f(z) = z^2 - 1$，最大值位于圆上，由@cor:cif-maximum-boundary可知。存在$|e^{2it} - 1| = |e^{it} - e^{-it}| = 2 |\sin t|$，最大值为$2$，在$t = \pm \pi/2$处取得。因此最大值为$2$，仅在$\pm i$处取得，因为$f$不是常数。最小值为$0$，在$\pm 1$处取得。

对于$f(z) = e^{z^2}$，$|f(x + iy)| = e^{x^2 - y^2}$。在圆上这是$e^{\cos 2t}$。最大值是$e$，出现在$\pm 1$。函数没有零点，因此由@cor:cif-minimum-modulus可知最小值也位于圆上。它是$e^{-1}$，出现在$\pm i$。
:::

::: solution exr:cif-series
由$\sin(x + iy) = \sin x \cosh y + i \cos x \sinh y$得$|\sin(x + iy)|^2 = \sin^2 x + \sinh^2 y \le \cosh^2 y$，以及$\cosh y \le e^{|y|}$。设$0 < c < \ln 2$和$|\operatorname{Im} z| \le c$。则$|2^{-n} \sin(nz)| \le (e^c/2)^n$，以及$e^c/2 < 1$。由@prop:cps-m-test知，级数在闭带状区域$|\operatorname{Im} z| \le c$上一致收敛。每个紧集$K \subseteq S$都包含于这样的带状区域中，因为$|\operatorname{Im} z|$在$K$上取最大值，且该最大值小于$\ln 2$。因此级数在$S$上局部一致收敛，且$F$由@thm:cif-weierstrass可知是全纯的。由@cor:cif-series得$F'(z) = \sum_{n \ge 1} n 2^{-n} \cos(nz)$。
:::

::: solution exr:cif-zeta-series
每一项$n^{-z} = e^{-z \ln n}$都是整函数，且$|n^{-z}| = n^{-\operatorname{Re} z}$。设$c > 1$。在半平面$\operatorname{Re} z \ge c$上，各项的绝对值至多为$n^{-c}$，而$\sum n^{-c}$收敛，因此该级数由@prop:cps-m-test可知在此处一致收敛。$\operatorname{Re} z > 1$内的每个紧集都包含于这样的半平面中，因为$\operatorname{Re} z$在该紧集上取到最小值。由@thm:cif-weierstrass知，$\zeta$是全纯的；由@cor:cif-series知，其导数是各项导数之和$-(\ln n) \, n^{-z}$。
:::

::: solution exr:cif-real-part-bounded
1. 函数$g = e^f$是整函数，且$|g| = e^{\operatorname{Re} f} \le 1$。由@thm:cif-liouville可知，$g$为常数。因此$0 = g' = f' e^f$；又因为$e^f$没有零点，所以$f' = 0$。由@thm:hol-zero-derivative可知，$f$为常数。
2. 函数$g = 1/(f - w)$是整函数，因为$f$从不取值$w$，且$|g| \le 1/\delta$，因为$|f - w| \ge \delta$。所以$g$是常数，$f = w + 1/g$也是常数。
:::

::: solution exr:cif-periodic
函数$f$在紧致正方形$Q = [0, 1] \times [0, 1]$上连续，所以对某个$M$，有$|f| \le M$在$Q$上成立。这两个方程还给出$f(z - 1) = f(z)$和$f(z - i) = f(z)$。对于$z = x + iy$，点$z - \lfloor x \rfloor - i \lfloor y \rfloor$位于$Q$中，且$f$在那里的值与在$z$处的值相同。所以$|f| \le M$在$\mathbb{C}$上成立，且由@thm:cif-liouville可知$f$为常数。
:::

::: solution exr:cif-coefficients-compute
Go程序给出了这些相对误差。它们在$a_{10}$和$a_{20}$中保留两位数字时相同，除了第一行。

| $r$ | $N = 32$ | $N = 64$ | $N = 128$ |
|---|---|---|---|
| $0.3$ | $9.0 \cdot 10^{-11}$ | $1.2 \cdot 10^{-13}$ 和 $1.2 \cdot 10^{-10}$ | $8.6 \cdot 10^{-14}$ 和 $8.9 \cdot 10^{-11}$ |
| $0.5$ | $1.1 \cdot 10^{-3}$ | $1.3 \cdot 10^{-6}$ | $1.7 \cdot 10^{-12}$ |
| $0.6$ | $0.63$ | $0.18$ | $0.023$ |

对于$r = 0.3$和$N \ge 64$，两个数对应于$a_{10}$和$a_{20}$。

由@eq:cif-aliasing得$\tilde a_n - a_n = \sum_{j \ge 1} a_{n + jN} r^{jN}$。比奈公式给出$F_m \approx \varphi^m/\sqrt 5$，因此$a_{n + jN}/a_n \approx \varphi^{jN}$，相对误差约为
$$ \sum_{j \ge 1} (r\varphi)^{jN} = \frac{q^N}{1 - q^N}, \qquad q = r \varphi , $$
这与$n$无关。当$r = 0.5$时，$q \approx 0.809$且$q^{64} \approx 1.3 \cdot 10^{-6}$。当$r = 0.6$时，$q \approx 0.971$，误差下降缓慢。当$r = 0.3$且$N \ge 64$时，混叠误差低于$10^{-20}$，剩下的是舍入误差@eq:cif-rounding：约为$\varepsilon \cdot 1.6 \cdot 0.3^{-n}/a_n$，在$a_{20}$中比在$a_{10}$中更大。
:::

::: solution exr:cif-lean
引理`Differentiable.apply_eq_apply_of_bounded`是Mathlib中的利奥维尔定理：在$\mathbb{C}$上可微且值域有界的函数，在任意两点处取值相同。值域的有界性来自`isBounded_iff_forall_norm_le`。代数基本定理是`Complex.exists_root`。该代码已用Lean和Mathlib验证。

```lean
import Mathlib

example (f : ℂ → ℂ) (hf : Differentiable ℂ f) (M : ℝ)
    (hM : ∀ z, ‖f z‖ ≤ M) : ∃ c, ∀ z, f z = c :=
  ⟨f 0, fun z => hf.apply_eq_apply_of_bounded
    (isBounded_iff_forall_norm_le.2 ⟨M, by rintro _ ⟨x, rfl⟩; exact hM x⟩) z 0⟩

example (p : Polynomial ℂ) (hp : 0 < p.degree) : ∃ z, p.IsRoot z :=
  Complex.exists_root hp
```
:::

::: solution exr:cif-mean-square
1. 在圆上，$f(r e^{it}) = \sum_n a_n r^n e^{int}$，且$\sum_n |a_n| r^n$收敛，因为$r$小于收敛半径。所以双级数
$$ |f(r e^{it})|^2 = \sum_{m, n} a_m \bar a_n r^{m + n} e^{i(m - n)t} $$
上文提到的双级数在$t$上一致收敛，可以逐项积分。$e^{i(m - n)t}$在$[0, 2\pi]$上的积分，当$m = n$时是$2\pi$，否则是$0$。
2. 求和中的每一项至多是这个和，而$|f|^2$的平均值至多为$\max_{C(0, r)} |f|^2$。
3. 设$M = |f(0)| = |a_0|$。对每个$r < R$，第1部分给出$\sum_n |a_n|^2 r^{2n} \le M^2 = |a_0|^2$。所以对$n \ge 1$有$a_n = 0$，并且在$D(0, R)$上$f = a_0$。
:::

::: solution exr:cif-poisson
设$f$在$D(0, R)$上全纯，且满足$R > 1$。令$\zeta = e^{it}$，则有$d\zeta = i \zeta \, dt$和$\bar \zeta = 1/\zeta$。柯西公式表示为
$$ f(z) = \frac{1}{2\pi} \int_0^{2\pi} f(\zeta) \, \frac{\zeta}{\zeta - z} \, dt . $$
函数$\zeta \mapsto f(\zeta) \bar z/(1 - \bar z \zeta)$在圆盘$|\zeta| < \min(R, 1/|z|)$上全纯，这个圆盘包含闭单位圆盘（当$z = 0$时，它是$0$）。由@thm:cint-cauchy-disc可知，它沿圆周的积分是$0$：
$$ 0 = \frac{1}{2\pi} \int_0^{2\pi} f(\zeta) \, \frac{\bar z \zeta}{1 - \bar z \zeta} \, dt = \frac{1}{2\pi} \int_0^{2\pi} f(\zeta) \, \frac{\bar z}{\bar \zeta - \bar z} \, dt . $$
把两个方程相加。取$|\zeta| = 1$时，
$$ \frac{\zeta}{\zeta - z} + \frac{\bar z}{\bar \zeta - \bar z} = \frac{\zeta (\bar \zeta - \bar z) + \bar z (\zeta - z)}{|\zeta - z|^2} = \frac{1 - |z|^2}{|\zeta - z|^2} . $$
:::

::: solution exr:cif-real-on-real
由@thm:cif-analytic，$f(z) = \sum_n a_n z^n$对所有$z$成立，且满足$a_n = f^{(n)}(0)/n!$。在实轴上，复导数是实差商的极限，因此$f$在轴上的导数为实数，且每个$a_n$均为实数。在任一实点$c$处，系数也具有相同性质。所以$f(\bar z) = \sum_n a_n \bar z^n = \overline{\sum_n a_n z^n} = \overline{f(z)}$。

第二个证明使用了@thm:cif-identity：函数$g(z) = \overline{f(\bar z)}$是整函数，因为其在$z$处的差商是$f$在$\bar z$处差商的共轭。它与$f$在$\mathbb{R}$上一致，所以$g = f$。
:::

::: solution exr:cif-polynomial-bound
设$p(z) = c_0 + c_1 z + \dots + c_n z^n$。则$q(z) = z^n p(1/z) = c_0 z^n + \dots + c_n$是多项式。当$|z| = 1$时，$|q(z)| = |p(1/z)| \le M$，因为$|1/z| = 1$。由@cor:cif-maximum-boundary可知，对$|w| \le 1$有$|q(w)| \le M$。当$|z| \ge 1$时，令$w = 1/z$。则$|p(z)| = |q(w)|/|w|^n \le M |z|^n$。
:::

::: solution exr:cif-general-derivatives
设$F(z) = \frac{1}{2\pi i} \oint_\Gamma \frac{f(\zeta)}{\zeta - z} \, d\zeta$，其中$z \notin \Gamma^*$。固定$z_0 \in U \setminus \Gamma^*$，并令$d > 0$足够小，使得$D(z_0, d) \subseteq U$且$d \le \operatorname{dist}(z_0, \Gamma^*)$。当$|z - z_0| \le d/2$且$\zeta \in \Gamma^*$时，
$$ \frac{1}{\zeta - z} = \sum_{k = 0}^{\infty} \frac{(z - z_0)^k}{(\zeta - z_0)^{k + 1}} , $$
各项至多为 $2^{-k}/d$，因此该级数在 $\Gamma^*$上一致收敛。由 @prop:cint-uniform-limit可知，可逐项积分：
$$ F(z) = \sum_{k = 0}^{\infty} c_k (z - z_0)^k, \qquad c_k = \frac{1}{2\pi i} \oint_\Gamma \frac{f(\zeta)}{(\zeta - z_0)^{k + 1}} \, d\zeta . $$
所以由@prop:cps-coefficients得$F^{(k)}(z_0) = k! \, c_k$。另一方面，由@thm:cif-general-formula得$F(z) = n(\Gamma, z) f(z)$在$D(z_0, d)$上成立，并且该指数在这个圆盘上是常数。所以$F^{(k)}(z_0) = n(\Gamma, z_0) f^{(k)}(z_0)$。
:::

::: solution exr:cif-dixon-lemma
1. 设$K \subseteq U$是紧集。集合$\Gamma^* \times K$是紧集，且位于$U \times U$中，而$g$由@lem:cif-difference-quotient可知在其中连续。由@thm:mcont-heine-cantor可知它一致连续。设$h(z) = \frac{1}{2\pi i} \oint_\Gamma g(\zeta, z) \, d\zeta$。对闭圆盘$K \subseteq U$中的$z, z_0$，由@thm:cint-estimate得
$$ |h(z) - h(z_0)| \le \frac{L(\Gamma)}{2\pi} \max_{\zeta \in \Gamma^*} |g(\zeta, z) - g(\zeta, z_0)| , $$
当$z \to z_0$时，它趋于$0$。所以$h$是连续的。
2. 设$T \subseteq U$是闭三角形。在紧区间上对$\partial T$的各边和$\Gamma$的各光滑段作参数化。二重积分的被积函数在任意两个这样的区间的乘积上连续。由@thm:fubini-box得
$$ \oint_{\partial T} h(z) \, dz = \frac{1}{2\pi i} \oint_\Gamma \Big( \oint_{\partial T} g(\zeta, z) \, dz \Big) d\zeta . $$
对每个$\zeta$，函数$z \mapsto g(\zeta, z)$在$U$上连续，在$\zeta$之外全纯，因此由@thm:cint-goursat可知内积分为$0$。由@thm:cif-morera可知，$h$是全纯的。
3. 对于逆命题，设 $a \notin U$。函数 $1/(z - a)$在 $U$上是全纯的，其沿 $\Gamma$的积分等于 $2\pi i \, n(\Gamma, a)$。因此，若 $\oint_\Gamma f = 0$对所有在 $U$上全纯的函数 $f$成立，则 $n(\Gamma, a) = 0$。
:::
