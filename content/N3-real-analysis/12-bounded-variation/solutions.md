---
title: 答案与解法
---

## 自我检测

::: answer chk:bv-variation
1. 该函数在$[-1, 0]$上从$1$递减到$0$，在$[0, 2]$上从$0$递增到$4$。由@prop:bv-additive，$V_{-1}^{2}(f) = 1 + 4 = 5$。
2. 每个划分都给出 $V(f, P) = 1$，因此 $V_0^2(f) = 1$。对于 $g$，包含 $1$ 的一个划分给出 $|3 - 0| + |1 - 3| = 5$。添加点 $1$ 并不会使 $V(g, P)$ 变小，因此 $V_0^2(g) = 5$。
3. 若$f$为常数，则每个和都为$0$。若$V_a^b(f) = 0$，取划分$\{a, x, b\}$，则对每个$x$都有$|f(x) - f(a)| \le 0$。
:::

::: answer chk:bv-jordan
1. 该函数在 $2$ 上下降 $[0, \pi]$，再在 $2$ 上上升 $[\pi, 2\pi]$。因此在 $v = 1 - \cos x$ 上为 $[0, \pi]$，且在 $v = 3 + \cos x$ 上为 $[\pi, 2\pi]$。然后 @eq:bv-jordan 产生 $p = 0$ 和 $n = 1 - \cos x$ 在 $[0, \pi]$ 上，以及 $p = 1 + \cos x$ 和 $n = 2$ 在 $[\pi, 2\pi]$ 上。
2. 一种方法是取$g = x^2$和$h = 2x$，二者在$[0, 3]$上都递增。约当分解是另一种方法：在$[0, 1]$上$p = 0$，在$[1, 3]$上$p = (x - 1)^2$；在$[0, 1]$上$n = 2x - x^2$，在$[1, 3]$上$n = 1$。
3. 变差函数在$[0, 1)$上为$v = 0$，在$[1, 2]$上为$v = 1$。$v$和$f$都在$1$处有跳跃，正如@prop:bv-variation-continuous所述。
:::

::: answer chk:bv-jumps
1. 函数在$1$处跳跃$1$，还分别在$2$和$3$处跳跃，其中$f(3^+) = f(3) = 6$且$f(3^-) = 5$。跳跃函数是$J = \lfloor x \rfloor$，连续部分是$x$。
2. $\frac14$的数字为$0, 2, 0, 2, \dots$，所以由@prop:bv-cantor-function的第3部分得$c(\frac14) = \sum_{k \ge 1} 2^{-2k} = \frac13$。
3. 令$d(x) = 1 - c(1 - x)$，则$d \in F$。当$x \le \frac13$时，有$1 - x \ge \frac23$，由@eq:bv-cantor-equation得$d(x) = 1 - \frac12 - \frac12 c(1 - 3x) = \frac12 d(3x)$。另外两种情况同理，所以$T d = d$；又因为不动点唯一，所以$d = c$。
:::

::: answer chk:bv-stieltjes
1. 由@prop:bv-step-integrator可知，该积分等于$1 \cdot 1 = 1$。
2. 由@prop:bv-smooth-integrator，$\int_0^{\pi/2} \cos^2 x \, dx = \frac{\pi}{4}$。
3. 每个和都是$\sum \Delta \alpha_i = \alpha(b) - \alpha(a)$。这对每个$\alpha$都成立，无论它是否递增。
:::

::: answer chk:bv-existence
1. @eq:bv-parts给出$\int_0^3 \lfloor x \rfloor \, dx = 3 \cdot 3 - 0 - \int_0^3 x \, d\lfloor x \rfloor = 9 - 6 = 3$，即$0 + 1 + 2$。
2. 由@prop:bv-rs-bound的第1部分，该积分至多为$\lVert \sin(e^x) \rVert_\infty V_0^1(\alpha) \le 1 \cdot 2$。
3. 在$[-1, 0]$上积分器是$-x$，在$[0, 1]$上是$x$。所以积分是$\int_{-1}^0 (-x) \, dx + \int_0^1 x \, dx = 1$。用分部积分，它是$1 \cdot 1 - (-1) \cdot 1 - \int_{-1}^1 |x| \, dx = 2 - 1 = 1$。
:::

::: answer chk:bv-uses
1. 当$x < 1$时$F(x) = 0$，当$k \le x < k + 1$且$k = 1, \dots, 5$时$F(x) = k/6$，当$x \ge 6$时$F(x) = 1$。由@prop:bv-step-integrator，$\int_0^6 x \, dF = (1 + 2 + \dots + 6)/6 = \frac72$。
2. 这里，当$\lfloor x \rfloor$为奇数时$A(x) = 1$，为偶数时$A(x) = 0$，且$f'(x) = -1/x^2$。因此由@eq:bv-abel得$\sum_{n = 1}^N (-1)^{n+1}/n = A(N)/N + \int_1^N A(x)/x^2 \, dx$，并且$0 \le A(N)/N \le 1/N$。
3. 左边是$\frac12$，右边是$0 \cdot \xi + 1 \cdot (1 - \xi)$。所以$\xi = \frac12$。
:::

::: answer chk:bv-riesz
1. 取$\alpha(0) = 0$，当$0 < t < 1$时取$\alpha(t) = 1 + t$，当$1 \le t \le 2$时取$\alpha(t) = t - 1$。在$0$处大小为$1$的跳跃贡献$f(0)$，在$1$处大小为$-2$的跳跃贡献$-2 f(1)$，斜率为$1$的部分贡献$\int_0^2 f$。所以$\lVert \Lambda \rVert \le V_0^2(\alpha) = 1 + 2 + 2 = 5$。令$f_k = 1$，但在$[1 - 1/k, 1 + 1/k]$上例外：那里它线性下降到$1$处的$-1$，然后回升。于是$\lVert f_k \rVert_\infty = 1$且$\Lambda(f_k) \ge 5 - 2/k$。所以$\lVert \Lambda \rVert = 5$。
2. 当$t > a$时，我们有$h_{t, n}(a) = 1$。所以$\alpha(a) = 0$，且当$a < t \le b$时$\alpha(t) = 1$：在$a$处有一次大小为$1$的跳跃。
3. 线性性就是指导数的线性。令$f_n(x) = \sin(n x)/n$，则$\lVert f_n \rVert_\infty \le 1/n$且$f_n'(0) = 1$，所以不存在满足$|f'(0)| \le C \lVert f \rVert_\infty$的界。
:::

## 练习题

::: solution exr:bv-variations
1. 导数$\cos x - \sin x$在$\frac{\pi}{4}$和$\frac{5\pi}{4}$处为零。函数从$1$上升到$\sqrt2$，下降至$-\sqrt2$，再上升到$1$。因此$V = (\sqrt2 - 1) + 2\sqrt2 + (1 + \sqrt2) = 4\sqrt2$。
2. 在每一个$[k, k + 1)$上，它上升$1$；在$1$、$2$和$3$时，它下降$1$。因此$V = 6$。
3. 划分$\{-1, 0, 1\}$给出$2$，且该函数递增，$f(1) - f(-1) = 2$。所以$V = 2$。
4. 选取$m$段，使各段端点依次为有理数和无理数交替。于是$V(f, P) = m$，所以$V = \infty$。
5. 由于$f \ge 0$，每一项都满足$|f(x_i) - f(x_{i-1})| \le f(x_i) + f(x_{i-1})$。因此$V(f, P) \le f(0) + f(1) + 2 \sum_{0 < i < m} f(x_i) \le 1 + 2 \sum_{n \ge 2} n^{-2}$。对每个$n < N$，在$\frac1{n+1}$与$\frac1n$之间放一个无理点，并在$\frac1N$之前放$0$，这样的划分给出$V(f, P) = 1 + 2 \sum_{n = 2}^{N} n^{-2}$。所以$V = 1 + 2 \sum_{n \ge 2} n^{-2} = \frac{\pi^2}{3} - 1$，由欧拉求和$\sum n^{-2} = \frac{\pi^2}{6}$。
:::

::: solution exr:bv-rs-examples
1. $\int_0^2 x^2 \cdot 3x^2 \, dx = \frac{96}{5}$.
2. 阶梯部分在$1$、$1$、$2$和$3$处有跳跃，给出$1 + 2 + 3 = 6$。平滑部分给出$\int_0^3 x \, dx = \frac92$。积分是$\frac{21}{2}$。
3. 在$0$处断开，以@prop:bv-rs-additive：$-\int_{-1}^0 e^x \, dx + \int_0^1 e^x \, dx = -(1 - e^{-1}) + (e - 1) = e + e^{-1} - 2$。
4. 积分器是$x$减去一个阶跃函数，该函数在$1$和$2$处各有大小为$1$的跳跃。因此，积分是$\int_0^2 x^2 \, dx - (1 + 4) = \frac83 - 5 = -\frac73$。
:::

::: solution exr:bv-jumps-example
1. 这里 $f(1^-) = 1$、$f(1) = 2$ 和 $f(1^+) = 3$，因此唯一的跳跃是 $\sigma(1) = 2$。跳跃函数在 $[0, 1)$ 上为 $J = 0$，在 $J(1) = f(1) - f(1^-) = 1$ 和 $J = 2$ 上为 $(1, 2]$。连续部分是 $f - J = x$。
2. 对于$y < x$，$f(x) - f(y) = \sum_{k \colon y < r_k \le x} 2^{-k} \ge 0$。固定一个点$z$和$N$。只有有限多个$r_1, \dots, r_N$位于$[0, 1]$内，因此当$y < z < x$接近$z$时，区间$(y, x]$不包含其中任何一点，除非$z$本身满足$z = r_k$与$k \le N$。那么$f(x) - f(y)$至多为$2^{-N}$，加上$2^{-k}$若$z = r_k$成立。令$N \to \infty$可得$\sigma(r_k) = 2^{-k}$和$\sigma(z) = 0$对无理数$z$成立。由于$f(0) = 0$，跳跃函数是$J(x) = \sum_{r_k \le x} 2^{-k} = f(x)$，且$f - J = 0$。该函数是一个纯跳跃函数，在每个有理数处有跳跃$(0, 1]$。
:::

::: solution exr:bv-algebra
1. $|f(x) g(x) - f(y) g(y)| \le |f(x)| \, |g(x) - g(y)| + |g(y)| \, |f(x) - f(y)|$。在$P$的各段上求和，再取上确界。
2. $|1/g(x) - 1/g(y)| = |g(y) - g(x)| / |g(x) g(y)| \le |g(x) - g(y)|/m^2$.
3. 由@exr:bv-lipschitz-composition可知，$|f - g|$有界变差，且$BV[a, b]$是向量空间。
4. 设$f_n = f$在$[1/n, 1]$上，且$f_n = f(1/n)$在$[0, 1/n]$上。则$f_n$在$[0, 1/n]$上为常数，并在$[1/n, 1]$上有连续导数，因此$f_n \in BV[0, 1]$。由于$|f(x)| \le x$，得$\lVert f - f_n \rVert_\infty \le 2/n$。
:::

::: solution exr:bv-lipschitz-composition
1. $|\varphi(f(x_i)) - \varphi(f(x_{i-1}))| \le L |f(x_i) - f(x_{i-1})|$。求和，再取上确界。函数$|y|$和$y^2$在有界区间$[-B, B]$上是利普希茨的，该区间包含$f$的取值，常数为$1$和$2B$。
2. 对于$x > 0$，N1的规则给出导数。在$0$处，商$f(h)/h = h \sin(1/h^2)$趋于$0$。在点$y_k = ((k + \frac12)\pi)^{-1/2}$处有$f(y_k) = (-1)^k/((k + \frac12)\pi)$，因此和@ex:bv-xsin中一样，变差至少为$\sum_k 1/((k + \frac12)\pi) = \infty$。
3. 对$x \ne 0$和$g'(0) = 0$，有$g'(x) = 2x \sin^2(1/x) - \sin(2/x)$，所以$|g'| \le 3$，且$g$是利普希茨的。平方根函数是递增的。但$(h \circ g)(x) = x |\sin(1/x)|$在$x_k$处取值$x_k = 1/((k + \frac12)\pi)$，在$1/(k\pi)$处取值$0$，因此它的变差至少为$\sum_k x_k = \infty$。
:::

::: solution exr:bv-jordan-examples
1. $v(x) = x + 1$。于是$p = \frac12 (x + 1 + |x| - 1) = \max(x, 0)$和$n = \frac12 (x + 1 - |x| + 1) = 1 + \min(x, 0)$。
2. 函数在$[-2, -1]$上从$-2$上升到$2$，在$[-1, 1]$上下降到$-2$，在$[1, 2]$上上升到$2$。因此在这三个区间上分别为$v = f + 2$、$6 - f$和$10 + f$。于是$p = f + 2$、$4$、$f + 6$，以及$n = 0$、$2 - f$、$4$。
3. 这里在$[-1, 0)$上$v = 0$，在$(0, 1]$上$v(0) = 1$和$v = 2$。因此在$[-1, 0)$上$p = 0$，在$[0, 1]$上$p = 1$；而$n = 0$在$[-1, 0]$上，$n = 1$在$(0, 1]$上。两者都在$0$处不连续，只是不连续的方向不同，并且$p - n = f$。
:::

::: solution exr:bv-power-sine
1. 在点$x_k = 1/((k + \frac12)\pi)$处有$|f_a(x_k)| = x_k^a \ge x_k$，符号交替。如同@ex:bv-xsin所示，变化量至少为$\sum_k x_k = \infty$。
2. 在$[\varepsilon, 1]$上，$f_a'(x) = a x^{a-1} \sin(1/x) - x^{a-2} \cos(1/x)$，因此$|f_a'(x)| \le a x^{a-1} + x^{a-2}$。由@eq:bv-variation-integral得$V_\varepsilon^1(f_a) \le \int_0^1 (a x^{a-1} + x^{a-2}) \, dx = 1 + 1/(a - 1)$。一个具有第一个内点$\varepsilon$的划分最多有$|f_a(\varepsilon)| + V_\varepsilon^1(f_a) \le 2 + 1/(a - 1)$个。
3. 在点$1/(2k\pi)$处导数为$-(2k\pi)^{2-a}$，在$a < 2$下无界。常数为$L$的利普希茨函数在其可微处具有$|f'| \le L$。
:::

::: solution exr:bv-floor-integral
1. 积分器在$1, \dots, n$处跃变$1$，@prop:bv-step-integrator得到$1 + 2 + \dots + n$。
2. 由@eq:bv-parts得$\int_0^n \lfloor x \rfloor \, dx = n \cdot n - \frac{n (n + 1)}{2} = \frac{n (n - 1)}{2}$，而直接计算得到的$\sum_{k = 0}^{n - 1} k$也相同。
3. 取$S = \sum_{k = 1}^{n} k^2$，阶跃公式给出$S$。分部积分得$n^3 - \int_0^n \lfloor x \rfloor \, 2x \, dx = n^3 - \sum_{k = 0}^{n - 1} k (2k + 1) = n^3 - 2 (S - n^2) - \frac{n(n - 1)}{2}$。因此$3S = n^3 + \frac32 n^2 + \frac12 n$，且$S = n (n + 1)(2n + 1)/6$。
:::

::: solution exr:bv-cantor-integrals
1. 分部积分得 $m_1 = 1 \cdot c(1) - 0 - \int_0^1 c \, dx$。对称性给出 $\int_0^1 c(x) \, dx = \int_0^1 (1 - c(x)) \, dx$，因此得 $\int_0^1 c = \frac12$ 和 $m_1 = \frac12$。
2. 这些是固定点 $c = Tc$ 的 @eq:bv-cantor-equation 的第一和第三种情况。
3. 在$[\frac13, \frac23]$上，积分器为常数。映射$\varphi(u) = u/3$和第2部分得到$\int_0^{1/3} x^2 \, dc = \int_0^1 \frac{u^2}{9} \, d\big( \tfrac12 c(u) \big) = \frac{1}{18} m_2$。映射$\varphi(u) = \frac{2 + u}{3}$给出$\int_{2/3}^1 x^2 \, dc = \frac{1}{18} \int_0^1 (2 + u)^2 \, dc = \frac{1}{18} (4 + 4 m_1 + m_2)$。相加，并代入$m_1 = \frac12$：$\frac{16}{18} m_2 = \frac{6}{18}$，因此$m_2 = \frac38$。
:::

::: solution exr:bv-compute
1. 误差如下。

| $n$ | $\theta = 0$ | $\theta = \frac12$ | $\theta = 1$ |
|---|---|---|---|
| $300$ | $-0.0075$ | $-0.0025$ | $0.0025$ |
| $3000$ | $-0.00075$ | $-0.00025$ | $0.00025$ |
| $30000$ | $-0.000075$ | $-0.000025$ | $0.000025$ |

点$0$是网格点。在$0$处的跳跃$\frac12$落在区间$[-h, 0]$内，该区间的标签$-(1 - \theta) h$带来误差$-\frac12 (1 - \theta) h$。密度部分是$\frac12 x$在$[0, 1]$上的黎曼和，误差为$\frac12 (\theta - \frac12) h$。总计为$(\theta - \frac34) h$。

2. 由于$c$的对称性，对每个$n = 3^k$，中点标签给出的$m_1 = 0.5$只差舍入误差。对于$m_2$，中点和分别为$0.374981$、$0.3749998$和$0.374999997$。左端点和右端点和与$m_1$的偏差分别为$0.0062$、$0.00069$和$0.000076$，接近$\frac12 h$。
3. 差值分别为$0.049167$、$0.0049917$和$0.00049992$。它们都低于$1/N$，接近$1/(2N)$。
:::

::: solution exr:bv-lean
`LocallyBoundedVariationOn f s`的定义是`a`、`b`的函数，且包含`a ∈ s`与`b ∈ s`的证明。对于`s = Icc a b`，集合`s ∩ Icc a b`是`Icc a b`，而`Set.inter_self`消除了交集。

```lean
import Mathlib

open Set

theorem monotone_bv (f : ℝ → ℝ) {a b : ℝ} (hab : a ≤ b)
    (hf : MonotoneOn f (Icc a b)) : BoundedVariationOn f (Icc a b) := by
  have h := hf.locallyBoundedVariationOn a b ⟨le_rfl, hab⟩ ⟨hab, le_rfl⟩
  rwa [inter_self] at h

theorem monotone_variation (f : ℝ → ℝ) {a b : ℝ} (hab : a ≤ b)
    (hf : MonotoneOn f (Icc a b)) :
    eVariationOn f (Icc a b) = ENNReal.ofReal (f b - f a) := by
  have h := hf.eVariationOn_eq (a := a) (b := b) ⟨le_rfl, hab⟩ ⟨hab, le_rfl⟩
  rwa [inter_self] at h

theorem lipschitz_bv (f : ℝ → ℝ) {C : NNReal} {a b : ℝ} (hab : a ≤ b)
    (hf : LipschitzOnWith C f (Icc a b)) : BoundedVariationOn f (Icc a b) := by
  have h := hf.locallyBoundedVariationOn a b ⟨le_rfl, hab⟩ ⟨hab, le_rfl⟩
  rwa [inter_self] at h
```
:::

::: solution exr:bv-jordan-minimal
1. 设 $x < y$。对 $[x, y]$ 的每一个划分，都有 $|\Delta f_i| \le \Delta g_i + \Delta h_i$，因此 $V_x^y(f) \le (g(y) - g(x)) + (h(y) - h(x))$。在 $v(y) - v(x) = V_x^y(f)$（@prop:bv-additive） 和 @eq:bv-jordan 的条件下，
$$ \begin{aligned} p(y) - p(x) &= \tfrac12 \big( V_x^y(f) + f(y) - f(x) \big) \\ &\le \tfrac12 \big( (g(y) - g(x)) + (h(y) - h(x)) + (g(y) - g(x)) - (h(y) - h(x)) \big) , \end{aligned} $$
即$g(y) - g(x)$。因此$g - p$递增，$h - n = g - p - f(a)$也递增。
2. 第一部分结合$x = a$和$y = b$得到$V_a^b(f) \le (g(b) - g(a)) + (h(b) - h(a))$。配对$(p, n)$产生等式，因为$p(b) + n(b) = v(b)$和$p(a) = n(a) = 0$。
:::

::: solution exr:bv-common-discontinuity
1. 设$1$位于某一段$[x_{j-1}, x_j]$内，且$x_{j-1} < 1 < x_j$。则$\Delta \alpha_j = 1$，其他各段满足$\Delta \alpha_i = 0$，且$S = f(t_j)$。标签$t_j = x_{j-1}$给出$0$，标签$t_j = x_j$给出$1$。对任意网格都存在这样的划分，因此这些和没有极限。
2. 若$1 = x_j$，则唯一满足$\Delta \alpha_i \ne 0$的段是$[x_{j-1}, 1]$，其中$f = 0$。所以每个和都是$0$。
3. 设$\delta$在@def:bv-rs-integral中属于$\varepsilon$，并设$P_\varepsilon$的网格小于$\delta$。$P_\varepsilon$的每个加细的网格都小于$\delta$，因此它的和与积分相差不超过$\varepsilon$。
:::

::: solution exr:bv-cantor-holder
1. 由@eq:bv-cantor-equation归纳，$c$在每个长度为$C_n$的区间上增加$2^{-n}$；由@prop:bv-cantor-function的第2部分，它在间隙上为常数。长度为$3^{-n}$的区间$I$最多与长为$C_n$的两个这类区间相交，因为它们之间的间隙长度至少为$3^{-n}$。因此$c$在$I$上的变化至多为$2 \cdot 2^{-n}$。
2. 设 $0 < |x - y| \le 1$，选取 $n \ge 0$ 满足 $3^{-n-1} < |x - y| \le 3^{-n}$。由于 $3^s = 2$，第一部分给出 $|c(x) - c(y)| \le 2 \cdot 2^{-n} = 2 \cdot 2 \cdot (3^{-n-1})^s < 4 |x - y|^s$。
3. 数字$3^{-n}$在前$n$位有三进制数字$0$，之后是$2$，因此$c(3^{-n}) = 2^{-n} = (3^{-n})^s$。一个界值$K 3^{-nr}$带有$r > s$，当$n$足够大时，小于$3^{-ns}$。
:::

::: solution exr:bv-helly-convergence
1. 对于固定划分$P$，$V(\alpha, P) = \lim_n V(\alpha_n, P) \le M$。
2. 由@prop:bv-rs-additive，$\int_a^b f \, d\beta - S(f, \beta, P, t) = \sum_i \int_{x_{i-1}}^{x_i} (f - f(t_i)) \, d\beta$。在第$i$段$|f - f(t_i)| \le \omega(\delta)$上，因此@prop:bv-rs-bound的第1部分把第$i$项界定为不超过$\omega(\delta) V_{x_{i-1}}^{x_i}(\beta)$。结合@prop:bv-additive求和。
3. 设$\varepsilon > 0$，选取$P$满足$\omega(\delta) M < \varepsilon$。由第2部分和第1部分，$\int f \, d\alpha_n$和$\int f \, d\alpha$与$S(f, \alpha_n, P, t)$及$S(f, \alpha, P, t)$的差都不超过$\varepsilon$。有限和当$n \to \infty$时收敛，因此$\limsup_n \big| \int f \, d\alpha_n - \int f \, d\alpha \big| \le 2 \varepsilon$。
4. 让 $\alpha_n(x) = -n^2 x$ 对应 $[0, \frac1n]$，$\alpha_n(x) = -n^2 (\frac2n - x)$ 对应 $[\frac1n, \frac2n]$，$\alpha_n = 0$ 对应 $[\frac2n, 1]$。然后 $\alpha_n(x) \to 0$ 对应每个 $x$。在 $f(x) = x$ 的情况下，于 $\frac1n$ 和 $\frac2n$ 处分割得到 $\int_0^1 x \, d\alpha_n = -n^2 \cdot \frac{1}{2n^2} + n^2 \cdot \frac{3}{2n^2} = 1$。此处为 $V_0^1(\alpha_n) = 2n$。
:::

::: solution exr:bv-helly
1. $g_n(d)$的值位于$[0, M]$中，因此@prop:asc-diagonal适用于可数集$D$。增函数的极限是增函数，所以$\varphi$在$D$上是增函数。
2. 写出$(g_k)$子列。设$x \in (a, b)$是$G$的一个连续点，且$d < x < d'$满足$d, d' \in D$。则$g_k(d) \le g_k(x) \le g_k(d')$，因此$\varphi(d) \le \liminf g_k(x) \le \limsup g_k(x) \le \varphi(d')$。其中$\varphi(d) = G(d)$且$\varphi(d') \le G(d')$。当$d \uparrow x$和$d' \downarrow x$经过$D$时，两个边界趋于$G(x)$。两端点$a$和$b$位于$D$内。
3. 函数$G$是递增的，因此它至多有可数个间断点。在这些点上，值$g_k(x)$是有界的，且@prop:asc-diagonal给出一个在此处收敛的进一步子列。
4. 由@thm:bv-jordan可知，$f_n = f_n(a) + p_n - n_n$在$p_n$和$n_n$递增且$0 \le p_n, n_n \le v_n(b) \le M$。选取一个子列使得$f_n(a)$收敛，然后选取一个子列使得$p_n$处处收敛，再选取一个子列使得$n_n$处处收敛。沿该子列，$f_n$在每一点都收敛，其极限$f$具有$V_a^b(f) \le M$的性质，如@exr:bv-helly-convergence第一部分所述。
:::

::: solution exr:bv-riesz
1. 选择$f = 1$得到$\gamma(b) - \gamma(a) = 0$。设$t \in [a, b)$和$t + 1/n \le b$，并写出$h = h_{t, n}$。积分$\int h \, d\gamma$由@thm:bv-rs-exists存在，因此$\int \gamma \, dh$由@thm:bv-parts存在，我们可以沿包含$t$和$t + 1/n$的划分来计算它。在$[t, t + 1/n]$之外的部分贡献为$0$，因为$h$在那里是常数。在内部，$\Delta h_i = -n \Delta x_i$，因此总和是$-n$倍的$\gamma$的黎曼和。函数$\gamma$是两个单调递增函数的差，因此是黎曼可积的（@thm:monotone-integrable），且$\int_a^b \gamma \, dh = -n \int_t^{t + 1/n} \gamma \, dx$。由$h(a) = 1$和$h(b) = 0$，@eq:bv-parts得出
$$ 0 = \int_a^b h \, d\gamma = -\gamma(a) + n \int_t^{t + 1/n} \gamma \, dx . $$
当$n \to \infty$在$\gamma$上关于$[t, t + 1/n]$的平均值趋近于$\gamma(t^+)$时。因此$\gamma(t^+) = \gamma(a)$。
2. 设 $\gamma = \alpha - \beta$。则 $\gamma(a) = 0$ 和 $\gamma$ 在 $(a, b)$ 上从右连续，因此第1部分给出 $\gamma(t) = \gamma(t^+) = 0$ 对于 $a < t < b$，且 $\gamma(b) = \gamma(a) = 0$。
3. 设 $a < t < b$。界 $|h_{s, n} - h_{t, n}| \le n |s - t|$ 给出 $\Lambda(h_{s, n}) \le \Lambda(h_{t, n}) + n |s - t| \Lambda(1)$。由于 $\alpha(s) \le \Lambda(h_{s, n})$，令 $s \downarrow t$ 得到 $\alpha(t^+) \le \Lambda(h_{t, n})$ 对每个 $n$ 成立，因此 $\alpha(t^+) \le \alpha(t)$。该函数是递增的，所以 $\alpha(t^+) = \alpha(t)$。
4. 在@thm:bv-riesz的证明中，根据第3部分，$\alpha^+$和$\alpha^-$都被归一化，因此$\alpha = \alpha^+ - \alpha^-$被归一化，且满足$V_a^b(\alpha) = \lVert \Lambda \rVert$。由第2部分可知，它是唯一的归一化积分器。
:::

::: solution exr:bv-young
1. 在一段中点为$u$的线段$[x, y]$上，和$S_{n+1}$的项为$f(x)(g(u) - g(x)) + f(u)(g(y) - g(u))$，而$S_n$的项为$f(x)(g(y) - g(x))$。差是$(f(u) - f(x))(g(y) - g(u))$。
2. 每一项$2^n$都不超过$K 2^{-(n+1)\beta} \cdot K 2^{-(n+1)\eta} \le K^2 2^{-n(\beta + \eta)}$。因此$|S_{n+1} - S_n| \le K^2 2^{-n(\beta + \eta - 1)}$。这是一个比值小于$1$的几何上界，所以$(S_n)$是柯西序列。
3. 由$f(x_{i-1}) \Delta f_i = \frac12 \big( f(x_i)^2 - f(x_{i-1})^2 \big) - \frac12 (\Delta f_i)^2$得
$$ S_n = \tfrac12 \big( f(1)^2 - f(0)^2 \big) - \tfrac12 \sum_i (\Delta f_i)^2 , $$
以及 $\sum_i (\Delta f_i)^2 \le 2^n K^2 2^{-2n\beta} \to 0$ 对于 $\beta > \frac12$。
4. 由@exr:fs-takagi-modulus与$m = n$，得每个$|\Delta T_i| \le (n + 1) 2^{-n}$。所以$\sum_i (\Delta T_i)^2 \le (n + 1)^2 2^{-n} \to 0$，而第3部分的恒等式给出$S_n \to \frac12 (T(1)^2 - T(0)^2) = 0$，因为$T(0) = T(1) = 0$。
:::
