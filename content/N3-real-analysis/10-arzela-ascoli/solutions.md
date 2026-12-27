---
title: 答案与解法
---

## 自我检查

::: answer chk:asc-equicontinuous
1. 是的。对于常值函数，$|f(x) - f(x')| = 0$，所以每个$\delta$都能适用于每个$\varepsilon$，该函数族是一致等度连续的。它不有界，甚至在某一点处也是有界的（不对）：常值函数取遍所有实数值。
2. 第一组是，因为$|cx - cx'| \le 3|x - x'|$，且$\delta = \varepsilon/3$适用于所有$c$。第二组在$0$处不等度连续。对任意$\delta > 0$，点$x = \delta/2$和$c = 4\varepsilon/\delta$给出$|cx - c \cdot 0| = 2\varepsilon$。
3. 我们对每个$n$都有$|x/n - x'/n| \le |x - x'|$，所以$\delta = \varepsilon$适用于整个族。函数$f_1(x) = x$在$\mathbb{R}$上无界。
:::

::: answer chk:asc-bounded
1. 两者都是。每个值都在$[-1, 1]$中，所以该函数族一致有界，从而也逐点有界。
2. 仅在$x = 0$处有界，因为$nx \to \infty$在$x > 0$处成立。所以它不是逐点有界。它在$0$处不等度连续：对于任意$\delta > 0$，点$x = 1/n < \delta$给出$|f_n(x) - f_n(0)| = 1$。
3. 在每一点处，界$M_x = \sup_f |f(x)|$都存在，但无穷多个有限数$M_x$的上确界可能是无穷，例如@ex:asc-pointwise-not-uniform中的帐篷函数。证明中只用有限个点$x_i$，这些点上$M_i$的最大值是有限的。
:::

::: answer chk:asc-theorem
1. 是的。从$[0, 2\pi]$到$C[0, 2\pi]$的映射$c \mapsto \sin(\cdot + c)$满足$\lVert \sin(\cdot + c) - \sin(\cdot + c') \rVert_\infty \le |c - c'|$，所以它是连续的。由于$\sin(x + c)$在$c$中具有周期$2\pi$，该集合是紧区间$[0, 2\pi]$的像，因而是紧的。阿泽拉-阿斯科利定理也说明它是相对紧的，因为它被$1$所界，且斜率至多为$1$。
2. 不是。函数$\sin(cx)$在$x = \pi/(2c)$处的值为$1$，当$c \to \infty$时它趋于$0$，而它在$0$处的值为$0$。所以该集合在$0$处不等度连续，由@thm:asc-arzela-ascoli它就（知道它）不是相对紧的。
3. 在选择$N$时，每个点$d_i$对应自身的$N_i$，而$N = \max_i N_i$存在是因为点的个数是有限的。对于无穷多个点，数值$N_i$可能无界。
:::

::: answer chk:asc-peano
1. 在$R = [0, 1] \times [-1, 1]$上我们有$M = \max (1 + y^2) = 2$，所以$h = \min(1, \tfrac12) = \tfrac12$。解$\tan t$存在到$\pi/2$，因此该定理在此给出的结论比实际情况小。
2. 步骤是 $\tau = 1$。然后 $y_1 = 1 + \sqrt{1} = 2$ 和 $y_2 = 2 + \sqrt2 \approx 3.414$。解 $(\tfrac{t}{2} + 1)^2$ 在 $t = 2$ 处的值为 $4$。
3. 由于$f(t, 0) = \sqrt{0} = 0$，从$y_i = 0$出发的每个欧拉步都给出$y_{i+1} = 0$，而每个折线都是零函数。该定理给出一个解，这里就是$y = 0$，但并未声称找出所有解。
:::

::: answer chk:asc-compact-operators
1. 是的。它的值域是由$(1, 0, 0, \dots)$的倍数构成的直线，所以它的秩为$1$，而有限秩算子是紧的（@ex:asc-compact-operators）。
2. 这里$(Tf)(x) = x \int_0^1 y f(y) \, dy$，所以值域是由函数$x$的倍数构成的直线。该算子的秩为$1$，由@ex:asc-compact-operators的第1部分可知它是紧的。
3. 不是。右移算子$S$保持范数，所以单位向量的像$S e_n = e_{n+1}$满足：当$n \ne m$时，有$\lVert S e_n - S e_m \rVert_2 = \sqrt2$。没有子列收敛，尽管$(e_n)$有界。
:::

::: answer chk:asc-uses
1. 第一组由@prop:asc-c0-compact相对紧：它的每个序列都有$|x_n| \le 1/n$，所以该组被$1$所界，且它在$N$之后的尾部小于$1/N$。它不是闭的，因为它的元素收敛到$(1, \tfrac12, \tfrac13, \dots)$。第二组有界，但它在位置$k$和$k + 1$处取值为$1$的元素，在每个$N < k$之后的尾部大小为$1$。所以它不是相对紧的。
2. 每一步都有一段水平线段和一段竖直线段，长度都是$1/m$，所以总长度是$m \cdot 2/m = 2$。离对角线最远的点是对角线外的角点，距离为$1/(m\sqrt2)$。
3. 在证明$\Gamma$是闭集时：一致极限的值$\gamma(t) = \lim_j \gamma_j(t)$落在$K$中，因为$K$是闭的。若不然，极限曲线可能经过一个缺失的边界点而离开$K$。
:::

## 习题

::: solution exr:asc-equicontinuous-or-not
1. 在$[0, \tfrac12]$上我们有$|f_n'(x)| = n x^{n-1} \le n 2^{1-n} \le 1$。所以该函数族的利普希茨常数为$1$，由@prop:asc-lipschitz-family知它是一致等度连续的。它在每一点都等度连续。
2. 设$x \in [0, \pi]$，$n \ge 2$，且假设$x \le \pi/2$。点$x + \frac{\pi}{2n}$和$x + \frac{\pi}{n}$都在$[0, \pi]$中。取$s = \sin nx$和$c = \cos nx$，则$f_n$在$x$、$x + \frac{\pi}{2n}$和$x + \frac{\pi}{n}$处的值分别为$s$、$c$和$-s$。若$|s| \ge \tfrac12$，则首尾两个值之差为$2|s| \ge 1$。否则$|c| \ge \sqrt3/2$，且前两个值之差至少为$\sqrt3/2 - \tfrac12 > \tfrac13$。对$x > \pi/2$，用点$x - \frac{\pi}{2n}$和$x - \frac{\pi}{n}$，对应的值为$-c$和$-s$。所以在$x$的距离$\pi/n$以内，函数$f_n$与$f_n(x)$之差超过$\tfrac13$。对$\varepsilon = \tfrac13$，没有$\delta$能适用于所有$n$，且该函数族在任一点都不等度连续。
3. 设$x > 0$。对$t \ge x/2$，我们有$f_n'(t) = n/(1 + n^2 t^2) \le 1/(n t^2) \le 4/x^2$。所以在$[x/2, \infty)$上，所有$f_n$的利普希茨常数都是$4/x^2$，该函数族在$x$处等度连续。情形$x < 0$由对称性相同。在$0$处该函数族不等度连续，因为$f_n(1/n) = \arctan 1 = \pi/4$且$f_n(0) = 0$。所以它不是一致等度连续的。
:::

::: solution exr:asc-lipschitz-bound
1. 我们有$f_c'(x) = 1/(2\sqrt{x + c}) \le 1/(2\sqrt{c}) \le \tfrac12$，所以由中值定理，所有$f_c$的利普希茨常数为$\tfrac12$。更小的常数不行，因为当$t \to 0$时$(\sqrt{1 + t} - 1)/t \to \tfrac12$。
2. 设$u \ge v \ge 0$。则$(\sqrt{v} + \sqrt{u - v})^2 = u + 2\sqrt{v(u - v)} \ge u$，所以$\sqrt{u} - \sqrt{v} \le \sqrt{u - v}$。因此$|\sqrt{x + c} - \sqrt{x' + c}| \le \sqrt{|x - x'|}$，且$\delta = \varepsilon^2$适用于所有$c > 0$。函数$\sqrt{x + c}$在$[0, 1]$上的利普希茨常数$L$必须满足$L \ge 1/(2\sqrt{c})$，即在$0$处的斜率。当$c \to 0$时它无界。
3. 在$[0, 1]$上我们有$|p'(x)| \le \sum_{k = 1}^{d} k |a_k| \le d(d + 1)/2$。所以$d(d + 1)/2$是一个公共的利普希茨常数。
:::

::: solution exr:asc-sin-nx
1. 展开平方。我们有$\int_0^{2\pi} \sin^2 nx \, dx = \pi$，且当$n \ne m$时有$\int_0^{2\pi} \sin nx \sin mx \, dx = \tfrac12 \int_0^{2\pi} (\cos(n - m)x - \cos(n + m)x) \, dx = 0$。所以积分是$\pi + \pi - 0 = 2\pi$。
2. 该积分至多为$2\pi \lVert \sin nx - \sin mx \rVert_\infty^2$，所以范数至少为$1$。一致收敛的子列将是关于上确界范数的柯西列，这是不可能的。
3. 该集合被$1$所界。设集合中的序列$(g_j)$在$C[0, 2\pi]$中收敛。它是柯西列，所以当$j, k \ge N$时$\lVert g_j - g_k \rVert_\infty < 1$。由第2部分，当$j \ge N$时$g_j = g_N$，且极限$g_N$属于该集合。所以该集合是闭的。序列$(\sin nx)$没有收敛子列，所以该集合不是紧的。
:::

::: solution exr:asc-convergent-equicontinuous
1. 设 $\varepsilon > 0$，取 $N$ 与 $\lVert f_n - f \rVert_\infty < \varepsilon/3$ 作为 $n \ge N$。有限个函数 $f_1, \dots, f_{N-1}, f$ 根据 @thm:mcont-heine-cantor 是一致连续的，因此当 $d(x, y) < \delta$ 成立时，对每个函数都存在一个 $\delta > 0$ 满足 $|g(x) - g(y)| < \varepsilon/3$。对于 $n \ge N$ 和 $d(x, y) < \delta$，
$$ |f_n(x) - f_n(y)| \le |f_n(x) - f(x)| + |f(x) - f(y)| + |f(y) - f_n(y)| < \varepsilon . $$
2. $S = \{ f \} \cup \{ f_n : n \ge 1 \}$中的每个序列要么某个值取到无穷多次，要么有子列由$f_n$组成、下标趋于无穷并收敛到$f$。所以$S$是紧的，由@thm:asc-arzela-ascoli它是等度连续的。等度连续族的子集仍等度连续，而在紧空间$K$上，由@thm:asc-uniform-equicontinuity它也是一致等度连续的。
3. 我们有$f_n(0) = 0$，并且对$x > 0$，只要$2/n < x$就有$f_n(x) = 0$。所以在每一点都有$f_n \to 0$。但$f_n(1/n) = 1$，所以$\lVert f_n \rVert_\infty = 1$，收敛不是一致的。由于$1/n \to 0$且$f_n(1/n) - f_n(0) = 1$，该函数族在$0$处不等度连续。
:::

::: solution exr:asc-unit-ball
1. 不同$n$对应的区间$[\frac{1}{n+1}, \frac1n]$最多仅在端点处相交，此时两个帐篷都消失。在$f_n$的顶端有$f_n = 1$和$f_m = 0$，因此$\lVert f_n - f_m \rVert_\infty \ge 1$。所有值均位于$[0, 1]$内，所以距离为$1$。$(f_n)$的任意子列都不是柯西列，因此$B$不是序列紧致的，也不是紧致的。
2. 帐篷$f_n$在$0$处消失，在距离$0$小于$1/n$的点处取值为$1$，因此$B$在$0$处不等度连续。在每个点$x_0 \in [0, 1]$处也是如此：函数$\max(0, 1 - n|x - x_0|)$属于$B$，在$x_0$处取值为$1$，在$[0, 1]$中距离为$1/n$的点处取值为$0$。因此$B$在任何一点都不等度连续。
3. 称这个集合为$L$。每个$f \in L$都满足$|f(x)| = |f(x) - f(0)| \le x \le 1$。这个函数族的利普希茨常数为$1$，因此是等度连续的。$L$中函数的一致极限在$0$处为零，并满足$|f(x) - f(y)| \le |x - y|$，因为这两个条件在每一点上都传递到极限。所以$L$是闭的、有界的且等度连续的，由@thm:asc-arzela-ascoli可知它是紧的。
:::

::: solution exr:asc-sqrt-solutions
1. 由于$y' = \sqrt{|y|} \ge 0$，中值定理给出：对$s \le t$有$y(s) \le y(t)$。集合$Z$是闭集，因为$y$连续，且$0 \in Z$。若$s < u < t$且$s, t \in Z$，则$0 = y(s) \le y(u) \le y(t) = 0$，因此$u \in Z$。所以$Z$是一个闭区间$[c_1, c_2]$，其中$-\infty \le c_1 \le 0 \le c_2 \le \infty$。
2. 当$y > 0$时，链式法则给出$(2\sqrt{y})' = y'/\sqrt{y} = \sqrt{y}/\sqrt{y} = 1$。当$y < 0$时，它给出$(2\sqrt{-y})' = -y'/\sqrt{-y} = -1$。
3. 当$t > c_2$时，我们有$y(t) \ge 0$和$t \notin Z$，所以$y(t) > 0$。由第2部分可知，$2\sqrt{y(t)} = t + C$在$(c_2, \infty)$上成立。令$t \to c_2$，得到$C = -c_2$，所以$y(t) = \tfrac14 (t - c_2)^2$。同理，当$t < c_1$时有$y(t) < 0$和$2\sqrt{-y(t)} = c_1 - t$，所以$y(t) = -\tfrac14 (t - c_1)^2$。在$Z$上有$y = 0$，由此得到@eq:asc-sqrt-solutions。
:::

::: solution exr:asc-euler-compute
程序`examples/N3/peano`在$t = 2$处给出以下终值，最后一列是解的终值。

| $k$ | $m = 10$ | $m = 160$ | $m = 20480$ | 真解 |
| --- | --- | --- | --- | --- |
| 2 | 0.973525 | 1.193618 | 1.209871 | 1.21 |
| 4 | 0.649322 | 0.991332 | 1.019872 | 1.0201 |
| 6 | 0.530902 | 0.960634 | 1.001663 | 1.002001 |
| 8 | 0.462420 | 0.949274 | 0.999751 | 1.0002 |
| 10 | 0.415399 | 0.942457 | 0.999466 | 1.00002 |
| 12 | 0.380156 | 0.937580 | 0.999368 | 1.000002 |

1. 对每个$k$，多边形都收敛到解，但$k$越大，收敛越慢。经过$20480$步时，当$k = 2$时误差约为$10^{-4}$，当$k = 12$时误差约为$6 \cdot 10^{-4}$。
2. 映射$y \mapsto y + \tau \sqrt{y}$在$[0, \infty)$上递增，因此具有$m$步的多边形的终点值是$y(0)$的连续递增函数。由$y(0) = 0$可知，该终点值为$0$。因此，对于固定的$m$，当$k \to \infty$时，终点值降到$0$。就步骤而言：从$10^{-k}$出发的第一步只增加$\tau \, 10^{-k/2}$，多边形在上升之前有若干步接近$0$。而解立即上升，因为$\sqrt{y}$从起点起每单位时间增加$\tfrac12$。
3. $(10^{-k/2} + \tfrac{t}{2})^2$的解收敛到$\tfrac14 t^2$，即具有$c_2 = 0$的解，它是$t \ge 0$的最大解。
:::

::: solution exr:asc-pointwise-uniform
1. 设$x \in K$和$\varepsilon > 0$，并取$\delta$，使得当$d(x, y) < \delta$时，对所有$n$都有$|f_n(y) - f_n(x)| < \varepsilon$。令$n \to \infty$，得到$|f(y) - f(x)| \le \varepsilon$对$d(x, y) < \delta$成立。所以$f$在$x$处连续。
2. @exr:asc-convergent-equicontinuous 的帐篷在 $[0, 1]$ 的每个点（一个稠密集）上收敛到 $0$，但不是一致收敛的。它们在 $0$ 处不等连续，因此引理不适用，其结论也失效。
3. 函数$\arctan$的利普希茨常数为$1$，因此该函数族一致等度连续。对每个$x$，有$\arctan(x - n) \to -\pi/2$。但$f_n(n) = 0$，所以$\sup_x |f_n(x) + \pi/2| \ge \pi/2$，收敛不一致。空间$\mathbb{R}$不是紧的。
4. 由@prop:asc-uniform-bound和@thm:asc-arzela-ascoli，$(f_n)$的每个子列都有一个一致收敛的子列，由假设其极限为$f$。假设$f_n \not\to f$一致成立。则存在$\varepsilon > 0$和一个子列，使得对所有$k$有$\lVert f_{n_k} - f \rVert_\infty \ge \varepsilon$。再取这个子列的一个子列，它一致收敛到$f$，矛盾。
:::

::: solution exr:asc-lean
引理`LipschitzWith.uniformEquicontinuous`以该函数族、常数以及每个成员的利普希茨界为参数。

```lean
import Mathlib

theorem lipschitz_family_uniformEquicontinuous {ι : Type*} (f : ι → ℝ → ℝ)
    (K : NNReal) (h : ∀ i, LipschitzWith K (f i)) : UniformEquicontinuous f :=
  LipschitzWith.uniformEquicontinuous f K h

example : UniformEquicontinuous (fun (_ : ℕ) => Real.sin) :=
  lipschitz_family_uniformEquicontinuous _ 1 fun _ => Real.lipschitzWith_sin

#check @BoundedContinuousFunction.arzela_ascoli
```

定理`BoundedContinuousFunction.arzela_ascoli`考虑一个紧致拓扑空间$\alpha$，一个度量空间$\beta$，一个紧致集合$s \subseteq \beta$以及一个取值于$s$的有界连续映射集合$A$$\alpha \to \beta$。若$A$是等度连续的，则$A$的闭包是紧致的。对于$\beta = \mathbb{R}$和$s = [-C, C]$，这正是@thm:asc-arzela-ascoli中从(2)到(1)的步骤。Mathlib 不需要在$\alpha$上定义度量，其值可以取任意度量空间中的元素，如@exr:asc-compact-range所示。
:::

::: solution exr:asc-total-boundedness
1. 由于$|f(d_i)| \le C$，每个$j_i$都是$-C/\varepsilon - 1$与$C/\varepsilon$之间的整数。因此至多出现$(2C/\varepsilon + 2)^p$个元组。
2. 设$f, g \in A$有相同的元组。则$f(d_i)$和$g(d_i)$落在同一区间$[j_i \varepsilon, (j_i + 1)\varepsilon)$内，所以$|f(d_i) - g(d_i)| < \varepsilon$。对$x \in K$，取$i$使得$d(x, d_i) < \delta$。则
$$ |f(x) - g(x)| \le |f(x) - f(d_i)| + |f(d_i) - g(d_i)| + |g(d_i) - g(x)| < 3\varepsilon . $$
3. 对每个出现的元组，从$A$中选一个函数。这有限个函数构成$A$的一个$3\varepsilon$-网。由于$\varepsilon$是任意的，$A$是完全有界的；又因$C(K)$是完备的，由@prop:asc-relatively-compact知$A$是相对紧的。
:::

::: solution exr:asc-tonelli
1. 在$[a, a + \tau]$上有$y_m = y_0$。设$y_m$在$[a, a + j\tau]$上有定义且连续，取值于$[y_0 - r, y_0 + r]$。对$t \in [a + j\tau, a + (j + 1)\tau]$，积分只用到$s \le t - \tau \le a + j\tau$，因此它定义了$y_m(t)$。由于$|f| \le M$在$R$上成立，得到$|y_m(t) - y_0| \le M(t - \tau - a) \le Mh \le r$，所以取值仍在区间内，归纳得以继续。对$s, t \in J$，被积函数以$M$为界，所以$|y_m(t) - y_m(s)| \le M |t - s|$。
2. 函数$y_m$以$|y_0| + r$为界，利普希茨常数为$M$。由@thm:asc-arzela-ascoli，子列$y_{m_k}$一致收敛于某个$y \in C(J)$。对所有$t \in J$，
$$ \Big| y_m(t) - y_0 - \int_a^t f(s, y_m(s)) \, ds \Big| \le M\tau = \frac{Mh}{m} , $$
因为两个积分之差等于一个长度至多为$\tau$的区间上的积分。如同@thm:asc-peano的证明一样，由$f$在$R$上的一致连续性，$f(s, y_{m_k}(s)) \to f(s, y(s))$一致成立。取极限得$y(t) = y_0 + \int_a^t f(s, y(s)) \, ds$，由@lem:ode-integral-equation知$y$是该问题的解。
3. 由于$f(t, 0) = 0$，$f(s, 0)$的积分是$0$，且由归纳法可知每个$y_m$都是$0$。极限即为解$y = 0$。
:::

::: solution exr:asc-volterra-compact
1. 对$\lVert f \rVert_\infty \le 1$，有$|Vf(x) - Vf(x')| \le |x - x'|$和$Vf(0) = 0$，所以$|Vf| \le 1$。因此单位球的像有界且等度连续，由@thm:asc-arzela-ascoli知它相对紧。所以$V$是紧的。
2. 假设$|V^{n-1} f(t)| \le \frac{t^{n-1}}{(n-1)!} \lVert f \rVert_\infty$。则$|V^n f(x)| \le \int_0^x \frac{t^{n-1}}{(n-1)!} \, dt \, \lVert f \rVert_\infty = \frac{x^n}{n!} \lVert f \rVert_\infty$。所以$\lVert V^n \rVert \le 1/n!$，而由$f = 1$得$V^n 1 = x^n/n!$，其范数为$1/n!$。
3. 值域包含每个$k \ge 0$对应的$V(x^k) = x^{k+1}/(k + 1)$，且这些函数线性无关。所以$V$不是有限秩的。映射$L_m$是线性的，其值是$m + 1$个帽函数的和，且$\lVert L_m g \rVert_\infty \le \lVert g \rVert_\infty$。所以$L_m V$是有界有限秩算子。设$\lVert f \rVert_\infty \le 1$，于是$g = Vf$的利普希茨常数为$1$。对$x \in [j/m, (j + 1)/m]$，值$L_m g(x)$介于$g(j/m)$与$g((j + 1)/m)$之间，它们与$g(x)$的距离都不超过$1/m$。所以$\lVert L_m V - V \rVert \le 1/m \to 0$。
:::

::: solution exr:asc-lp-compact
1. 设 $\lVert x \rVert_p \le C$ 对应 $x \in A$，且设 $\varepsilon > 0$。取 $N$，其尾部小于 $\varepsilon^p$，并设 $P_N x = (x_1, \dots, x_N, 0, 0, \dots)$。集合 $P_N(A)$ 在一个 $N$ 维子空间中是有界的，因此由 @cor:nsp-finite-dim 可知它是完全有界的。取它的有限 $\varepsilon$-网 $\{ z_1, \dots, z_q \}$。对每个 $x \in A$，选取 $j$ 满足 $\lVert P_N x - z_j \rVert_p < \varepsilon$。则 $\lVert x - z_j \rVert_p \le \lVert P_N x - z_j \rVert_p + \lVert x - P_N x \rVert_p < 2\varepsilon$。所以 $A$ 是完全有界的。空间 $\ell^p$ 是完备的，因此由 @prop:asc-relatively-compact 可知 $A$ 是相对紧致的。
2. 相对紧集是完全有界的，因此有界。取$A$在$\ell^p$中的一个有限$\varepsilon$-网$\{ y^1, \dots, y^q \}$。对每个$y^j$，有某个$N_j$使$\sum_{n > N_j} |y^j_n|^p < \varepsilon^p$，令$N = \max_j N_j$。对$x \in A$，取$j$使$\lVert x - y^j \rVert_p < \varepsilon$。对$N$之后的分量应用闵可夫斯基不等式，得$(\sum_{n > N} |x_n|^p)^{1/p} < \varepsilon + \varepsilon = 2\varepsilon$。
3. 它是紧的。记该集合为$E$。对$x \in E$，有$\sum x_n^2 \le \sum n x_n^2 \le 1$和$\sum_{n > N} x_n^2 \le \frac1N \sum_{n > N} n x_n^2 \le \frac1N$。所以$E$有界且尾部一致地小，由第1部分知它相对紧。若$x^{(j)} \to x$在$\ell^2$中，且$x^{(j)} \in E$，则各项收敛，所以对每个$N$有$\sum_{n \le N} n x_n^2 \le 1$，且$x \in E$。所以$E$是闭集，因而是紧的。
:::

::: solution exr:asc-no-inverse
1. 在$y = x$处将积分拆开：
$$ u(x) = (1 - x) \int_0^x y f(y) \, dy + x \int_x^1 (1 - y) f(y) \, dy . $$
乘积法则与微积分基本定理给出 $u'(x) = -\int_0^x y f(y) \, dy + \int_x^1 (1 - y) f(y) \, dy$，因为含有 $f(x)$ 的项相互抵消。于是得到 $u''(x) = -x f(x) - (1 - x) f(x) = -f(x)$。此外还有 $u(0) = u(1) = 0$。若 $Tf = 0$，则 $f = -(Tf)'' = 0$，因此 $T$ 是单射的。
2. 函数$v = \sin(n\pi x)/(n\pi)^2$满足$-v'' = f_n$和$v(0) = v(1) = 0$。差值$w = Tf_n - v$具有$w'' = 0$和$w(0) = w(1) = 0$，所以$w = 0$。因此$T f_n = f_n/(n\pi)^2$。
3. 代入$g_n = g + f_n/(n\pi)^2 = T(f + f_n)$。则$\lVert g_n - g \rVert_\infty = 1/(n\pi)^2 \to 0$，但$T h = g_n$和$T h = g$的解$f + f_n$和$f$之间的距离为$\lVert f_n \rVert_\infty = 1$。因此，逆映射$Tf \mapsto f$在$T$的像集上的任何一点$g$都不连续，且无界。
:::

::: solution exr:asc-peano-rn
1. 在 $\mathbb{R}^n$ 上使用欧几里得范数 $|\cdot|$。@lem:asc-euler-polygons 的归纳证明逐字成立：若 $|y_i - y_0| \le M(t_i - a) \le Mh \le r$，则 $(t_i, y_i) \in R$，因此 $|f(t_i, y_i)| \le M$ 且 $|y_{i+1} - y_0| \le M(t_{i+1} - a)$。这些多边形的取值位于球内，并满足 $|\varphi_m(t) - \varphi_m(s)| \le M |t - s|$。
2. 这些多边形构成 $C([a, a + h], \mathbb{R}^n)$ 中一个具有同一利普希茨常数的有界集。由取值于 $\mathbb{R}^n$ 的 @thm:asc-arzela-ascoli，存在一个子列一致收敛于某个 $\varphi$。然后对每个坐标应用 @thm:asc-peano 的证明。分段函数 $g_m$ 由 $f$ 在紧集 $R$ 上的一致连续性，一致收敛于 $f(s, \varphi(s))$，且 $\varphi$ 满足积分方程。对每个坐标应用 @lem:ode-integral-equation，可知 $\varphi$ 是该问题的解。
3. 设$|f| \le M$在$[a, b] \times \mathbb{R}^n$上，取$\alpha = b - a$和$r = M(b - a)$，或在$M = 0$成立时取$r = 1$。则$h = \min(\alpha, r/M) = b - a$对$M > 0$成立，且$h = \alpha = b - a$对$M = 0$成立，第二部分给出在整个$[a, b]$上的解。
:::

::: solution exr:asc-compact-range
1. 设$(f_n)$是$C(X, Y)$中的柯西列。对每个$x$，序列$(f_n(x))$是$Y$中的柯西列，且由@prop:cpt-sequential-complete可知$Y$是完备的。设$f(x)$为其极限。若$d(f_n, f_k) < \varepsilon$对$n, k \ge N$成立，则令$k \to \infty$可得$d_Y(f_n(x), f(x)) \le \varepsilon$对所有$x$成立。所以$f_n \to f$一致收敛，且由@thm:nsp-uniform-limit可知$f$连续。
2. 假设$\overline{A}$是紧集。设$\varepsilon > 0$，取$A$的一个有限$\varepsilon/3$-网$g_1, \dots, g_q$。每个$g_j$都一致连续，因此存在一个$\delta$，使得当$d(x, x') < \delta$时，对所有$j$都有$d_Y(g_j(x), g_j(x')) < \varepsilon/3$。对$f \in A$，选取$j$满足$d(f, g_j) < \varepsilon/3$。三步可得$d_Y(f(x), f(x')) < \varepsilon$。所以$A$是等度连续的。反之，设$A$是等度连续的，设$A$中的序列$(f_n)$。由@prop:cpt-separable可知，空间$X$有可数稠密子集$D$。$Y$中的每个序列都有收敛子列，因此由@prop:asc-diagonal的对角线法可知，存在一个在$D$每个点上都收敛的子列。@lem:asc-dense-convergence的证明中，用$|\cdot|$代替$d_Y$，表明该子列在$C(X, Y)$中是柯西列。由第1部分可知它收敛，因此由@prop:asc-relatively-compact可知$A$是相对紧的。
3. 这里 $X = Y = [0, 1]$，且该集合的利普希茨常数为 $1$，因此由第2部分可知它是等度连续的且相对紧。它是闭集，因为利普希茨界可逐点传递到极限。所以它是紧的，且由 @thm:mcont-extreme-value可知，其上的连续函数能达到最大值。
:::
