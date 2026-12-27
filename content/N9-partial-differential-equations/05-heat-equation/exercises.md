---
title: 练习
---

::: exercise exr:pht-kernel-solves {level=1}
设 $n = 1$。由 @eq:pht-kernel 计算 $\partial_t K_t(x)$ 和 $\partial_x^2 K_t(x)$，并验证它们相等。对于哪些 $x$，位置 $x$ 处的温度会在时刻 $t$ 升高？
:::

::: exercise exr:pht-polynomial {level=1}
求$n = 1$的解，初值分别为$x^2$、$x^3$和$x^4$，这些解都是关于$x$和$t$的多项式。根据@cor:pht-well-posed，为什么每个解都等于@eq:pht-solution？
:::

::: exercise exr:pht-gaussian-width {level=1}
设$g(x) = e^{-|x|^2}$，定义在$\mathbb{R}^3$上。求$u$，满足@lem:pht-gaussian-data。在什么时刻，最大值降到$\frac18$？验证在$\mathbb{R}^3$上的积分保持不变。
:::

::: exercise exr:pht-half-time {level=1}
在热层@eq:pht-layer中，找出中心温度为$\frac12$时的时刻。使用$\operatorname{erf}(0.47694) = 0.5$。如果该层变为$|x| < b$，这个时间会如何变化？
:::

::: exercise exr:pht-semigroup {level=2}
不用傅里叶变换证明$K_s * K_t = K_{s+t}$。在指数$-\frac{|x - y|^2}{4s} - \frac{|y|^2}{4t}$中对$y$配成完全平方。
:::

::: exercise exr:pht-decay {level=2}
证明 @prop:pht-decay。第3部分中，把 $t^{n/2}(u - mK_t)$ 写成在 $y$ 上的一个积分，并利用 $e^{-|z|^2/4}$ 的梯度有界。
:::

::: exercise exr:pht-reaction {level=2}
设$c$为一个实数。

1. 把$u_t = u_{xx} + cu$在$\mathbb{R}$上的解写成一个因子的形式，这个因子与$t$有关；初值$g$要有界且连续。
2. 细菌在区间$0 < x < L$上以速率$c > 0$生长，以扩散率$1$扩散，并在两端死亡。对于哪些$L$，种群$e^{\mu t} \sin \frac{\pi x}{L}$会增长？
:::

::: exercise exr:pht-drift {level=2}
用移动坐标系$u(x, t) = v(x + bt, t)$求解$u_t = u_{xx} + bu_x$，定义在$\mathbb{R}$上，初值有界连续。若$g(x) = e^{-x^2}$，在时刻$t$时最大值在哪里？
:::

::: exercise exr:pht-odd {level=2}
设$g$在$\mathbb{R}$上有界且连续，并设$u = K_t * g$。

1. 证明：若 $u(\cdot, t)$ 为奇数则 $g$ 为奇数，若 $g$ 为偶数则其为偶数。
2. 为端点绝热的半直线$u_x(0, t) = 0$找出一个类似@eq:pht-half-line的公式，并证明。
3. 半直线$x > 0$的端点绝热。初始温度为：当$x < 1$时，温度为$1$；当$x > 1$时，温度为$0$。求端点处的温度。
:::

::: exercise exr:pht-explicit {level=3}
证明 @prop:pht-explicit。

1. 证明第1部分。然后对满足$E_0^k = E_N^k = 0$、$E_j^{k+1} = \lambda E_{j-1}^k + (1 - 2\lambda)E_j^k + \lambda E_{j+1}^k + r_j^k$和$|r_j^k| \le r$的数$E_j^k$，证明$\max_j |E_j^k| \le \max_j |E_j^0| + kr$。
2. 将精确解代入方案，并利用泰勒公式对一步的误差进行估计。推导第2部分。
3. 证明第3部分。
:::

::: exercise exr:pht-ancient {level=3}
设$u$是方程$u_t = u_{xx}$在区间$\mathbb{R} \times (-\infty, 0]$上的有界解，且具有连续的$u_t, u_x, u_{xx}$阶导数。

1. 对每个$\tau > 0$，用@thm:pht-growth把$u(\cdot, t)$写成$K_\tau * u(\cdot, t - \tau)$。
2. 证明 $u$ 是常数。
3. 找出在$\mathbb{R} \times (-\infty, 0]$上为正且非常数的解。
:::

::: exercise exr:pht-periodic {level=3}
设$g$在$\mathbb{R}$上连续，周期为$1$。设$m = \int_0^1 g \, dy$，并设$u = K_t * g$。证明
$$ |u(x, t) - m| \le \frac{1}{\sqrt{\pi t}} \max |g| . $$
将$u$表示为一个周期上的积分，使用核函数$\sum_{j \in \mathbb{Z}} K_t(x - y + j)$，并将此和与$\int_{\mathbb{R}} K_t = 1$进行比较。当$t$较大时，该界是否是紧的？
:::

::: exercise exr:pht-mean-value {level=3}
设$u$是方程$u_t = \Delta u$在$\mathbb{R}^n \times \mathbb{R}$原点附近的一个光滑解。对于$s < 0$，令$k(y, s) = K_{-s}(y)$；对于小的$r > 0$，令$E(r)$为所有满足$s < 0$和$k(y, s) > r^{-n}$的$(y, s)$的集合。证明
$$ u(0, 0) = \frac{1}{4r^n} \iint_{E(r)} u(y, s) \, \frac{|y|^2}{s^2} \, dy \, ds . $$ {#eq:pht-mean-value}

1. 描述$E(r)$，并证明它位于$-\frac{r^2}{4\pi} < s < 0$中。
2. 设 $w = \log k$ 和 $\psi = w + n\log r$。证明 $w_s + \Delta w = -|\nabla w|^2$ 和 $|\nabla w|^2 = \frac{|y|^2}{4s^2}$。
3. 设 $I(r) = \iint_{E(r)} u |\nabla w|^2 \, dy \, ds$。在 $y$ 和 $s$ 中分部积分，以证明 $I(r) = \iint_{E(r)} u \, \psi \, |\nabla w|^2 \, dy \, ds$。
4. 推导出$I'(r) = \frac nr I(r)$，并完成证明。
:::

::: exercise exr:pht-slow {level=3}
设$g(x) = \cos \sqrt{\log(1 + x^2)}$在$\mathbb{R}$和$u = K_t * g$上。

1. 证明 $u(0, t) = \int_{\mathbb{R}} K_1(y) \, g(\sqrt t \, y) \, dy$。
2. 证明 $u(0, t) - g(\sqrt t) \to 0$ 等于 $t \to \infty$。由此可得 $u(0, t)$ 不存在极限。
3. 为何这不与@prop:pht-decay或@exr:pht-periodic相矛盾？
:::

::: exercise exr:pht-widder {level=4 source=widder1944}
威德1944年的论文表明：一个永不为负的温度由初始值唯一确定。设$u \ge 0$在$\mathbb{R} \times [0, T]$上连续，满足$u_t = u_{xx}$，且在$0 < t \le T$时具有连续导数$u_t, u_x, u_{xx}$。

1. 设$0 \le t < t + s \le T$。证明$\int_{\mathbb{R}} K_s(x - y) u(y, t) \, dy \le u(x, t + s)$。首先在某个大区间外把$u(\cdot, t)$截去，再在长圆柱上进行比较。
2. 推出$u - K_t * u(\cdot, 0)$满足$\ge 0$且初始值为$0$。因此只需证明：若$u(\cdot, 0) = 0$，则$u = 0$。
3. 设 $u(\cdot, 0) = 0$ 和 $w(x, t) = \int_0^t u(x, s) \, ds$。证明 $w_t = w_{xx} = u$，所以 $w$ 在 $x$ 中是凸的。
4. 对$w$用第1部分，并利用凸性，对$t \le T - s$用$Ce^{(|x| + 1)^2/(4s)}$来估计$w(x, t)$。推出$u = 0$。
5. 季霍诺夫的解满足初始值$0$，且不$0$。定理对它说明了什么？
:::

::: exercise exr:pht-tychonoff-1935 {level=4 source=tychonoff1935b}
季霍诺夫1935年的论文寻找使解唯一的那些函数组成的最大类。设$p > 1$，且当$t > 0$时$\varphi_p(t) = e^{-1/t^p}$，当$t \le 0$时$\varphi_p(t) = 0$。

1. 证明存在数$\theta \in (0, 1)$，使得对所有$k \ge 0$和$t > 0$，有$|\varphi_p^{(k)}(t)| \le k! (\theta t)^{-k} e^{-1/(2t^p)}$。
2. 证明@eq:pht-tychonoff（其中用到$\varphi_p$）是$\mathbb{R}^2$上的解，且满足$|u(x, t)| \le \exp\big( C|x|^{2p/(p-1)} \big)$。
3. 设 $\varepsilon > 0$。证明在满足 $|u| \le Be^{b|x|^{2 + \varepsilon}}$ 的解的类中，唯一性不成立。
4. 该论文也讨论了半直线。设$u$为$x > 0$$0 < t \le T$在$u_t$$u_{xx}$连续时的解，且在$x \ge 0$$0 \le t \le T$上连续，其中$u(x, 0) = 0$$u(0, t) = 0$$|u| \le Ae^{ax^2}$连续。证明$u = 0$。
:::

::: exercise exr:pht-orders {level=2 compute=true}
在$(0, 1)$上使用@alg:pht-schemes，以$N = 16, 32, 64, 128$为条件，直到时间$t = \frac18$。初始值$\sum_m b_m \sin m\pi x$的精确解为$\sum_m b_m e^{-m^2 \pi^2 t} \sin m\pi x$。

1. 取初始值$x(1 - x)$。求$\lambda = 0.4$和$\lambda = \frac16$时显式格式在$h$中的阶数，以及$\lambda = 0.4$和$\tau = h$时隐式格式的阶数。
2. 取起点$1$，在其他位置取$\frac14 \le x \le \frac34$和$0$，首先在跳跃点的两个网格点处取值$1$，然后取值$\frac12$。$\lambda = 0.4$和$\lambda = \frac16$的阶数会如何变化？
:::

::: exercise exr:pht-lean-mass {level=1 lean=true}
在 Lean 中使用 Mathlib，证明一维热核对每一个 $t > 0$都有积分 $1$。使用 `integral_gaussian`。
:::

## 谈谈它

- 开尔文的算术是对的，但他的答案差了近$50$倍。他的哪些假设可以在1862年检验？
- 给朋友讲一讲：为什么墙的厚度变为两倍，所需时间要变为四倍？如果一块肉在每个方向上的长度是另一块的一半，并且这块小的需要一小时，那么大的需要多长时间？
- 季霍诺夫的杆没有原因就变热了。这是关于热的，还是关于方程的？
- 项目：在沙子锅中测量表面及两个深度处的温度，当灯每十分钟开关一次时，测定沙子的扩散系数，从衰减现象中求得，再从延迟现象中求得。
