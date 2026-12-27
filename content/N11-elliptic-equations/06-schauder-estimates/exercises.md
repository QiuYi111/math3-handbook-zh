---
title: 练习
---

除非另有说明，$0 < \gamma < 1$；并且 $J$ 是振荡积分 @eq:esc-oscillation。

::: exercise exr:esc-root {level=1}
证明 $[\, |x|^\gamma \,]_\gamma = 1$ 在 $\mathbb{R}^n$ 上成立。对于哪些数对 $x$、$y$，半范数中的商等于 $1$？
:::

::: exercise exr:esc-log {level=1}
设 $u(x) = x \log |x|$ 定义在 $[-1, 1]$ 上，且 $u(0) = 0$。证明对每个 $\gamma < 1$，$u$ 属于 $C^{0,\gamma}$，但不属于 $C^{0,1}$。利用对每个 $p < \infty$，$u'$ 属于 $L^p$ 这一事实。
:::

::: exercise exr:esc-composition {level=1}
设 $u \in C^{0,\gamma}(\bar U)$ 且 $f \in C^{0,\beta}(\mathbb{R})$，其中 $0 < \beta \le 1$。证明 $f(u)$ Hölder 连续，指数为 $\beta\gamma$，并给出其半范数的上界。举一个例子，说明更大的指数不可能。
:::

::: exercise exr:esc-not-dense {level=1}
设$u = |x|^\gamma$在$[-1, 1]$上，且设$v \in C^1[-1, 1]$。证明$[u - v]_\gamma \ge 1$。这说明$C^{0,\gamma}$中的光滑函数具有什么性质？
:::

::: exercise exr:esc-product-laplacian {level=2}
设 $H$ 是 $\mathbb{R}^n$ 上的调和多项式，关于 $m$ 齐次，且设 $g$ 在 $(0, \infty)$ 上属于 $C^2$ 类。证明
$$ \Delta \big( H(x) \, g(r) \big) = H(x) \Big( g''(r) + \frac{n - 1 + 2m}{r} \, g'(r) \Big) , \qquad r = |x| . $$
推导@eq:esc-product-laplacian。然后对每一个$n \ge 2$，找出一个依赖于所有$n$变量的函数，其拉普拉斯算子连续，但二阶导数无界。
:::

::: exercise exr:esc-no-solution {level=2}
设$f$是@prop:esc-counterexample的连续函数。证明对任意$\rho > 0$，不存在在$B_\rho$上属于类$C^2$的函数$v$，使得$-\Delta v = f$成立。
:::

::: exercise exr:esc-interpolation-line {level=2}
设$I$为长度至少为$\delta > 0$的区间，且设$u \in C^{2,\gamma}(\bar I)$。写出$M_k = \sup_I |u^{(k)}|$。

1. 证明 $M_1 \le \frac2\delta M_0 + \delta M_2$ 和 $M_2 \le \frac2\delta M_1 + \delta^\gamma [u'']_\gamma$。
2. 推出 $M_2 \le \frac{32}{\delta^2} M_0 + 2 \delta^\gamma [u'']_\gamma$。
:::

::: exercise exr:esc-liouville {level=2}
设$A$为一个常数对称正定矩阵，且$u \in C^2(\mathbb{R}^n)$满足$\sum_{i,j} a_{ij} \, \partial_{ij} u = 0$和$|u(x)| \le K (1 + |x|)^{2 + \beta}$，并满足$0 < \beta < 1$。证明$u$是次数不超过$2$的多项式。首先说明在此情形下，@eq:esc-interior-scaled对所有$R > 0$成立。
:::

::: exercise exr:esc-harmonic-decay {level=2}
设 $n \ge 2$，且设 $v$ 在 $B_R$ 和 $L^2(B_R)$ 中为调和函数。证明 @eq:esc-decay，两个不等式中都取 $C = 1$。

1. 证明 $v^2$ 是次调和的，并推出 $r^{-n} \int_{B_r} v^2 \, dx$ 关于 $r$ 递增。
2. 设 $w = v - v(0)$，且设 $s(r)$ 是 $w(r\theta)^2$ 在单位球面上的积分。证明 $s'(r) = 2 r^{1-n} \int_{B_r} |\nabla v|^2 \, dx$，并证明 $\frac{s(r)}{r^2}$ 递增。
3. 证明$r^{-n-2} J(v, B_r)$是递增的。对于哪些$v$它是常数？
:::

::: exercise exr:esc-uniqueness-needed {level=2}
设$U$和$L$如@thm:esc-global所述，不对$c$的符号作限制。

1. 设 $u_1 \in C^{2,\gamma}(\bar U)$, $u_1 \ne 0$，其中 $L u_1 = 0$在 $U$中，$u_1 = 0$在 $\partial U$上。证明对于每一个 $C$，去掉项 $\sup_U |u|$后的 @eq:esc-global是假的。
2. 假设$u = 0$是$C^{2,\gamma}(\bar U)$中唯一满足$Lu = 0$及边界值$0$的函数。证明可以省略该项，此时常数依赖于$L$。
:::

::: exercise exr:esc-dini {level=3}
设 $f$ 在 $B_1$ 上连续，且 $|f(x) - f(y)| \le \omega(|x - y|)$，其中 $\omega$ 在 $(0, 2)$ 和 $\int_0^1 \frac{\omega(r)}{r} \, dr < \infty$ 上递增。设 $u \in H^1(B_1)$ 是 $-\Delta u = f$ 的弱解。证明 $u$ 在 $B_1$ 上属于 $C^2$ 类。

1. 证明在 $B_1$ 中，对于以 $x_0$ 为共同中心的球，$J(D^2 u, B_r) \le C \big( \frac rR \big)^{n+2} J(D^2 u, B_R) + C R^n \omega(R)^2$ 成立。
2. 设 $h_k$ 是 $J(D^2 u, B_{\theta^k R}) / |B_{\theta^k R}|$ 的根。选取 $\theta$ 使 $h_{k+1} \le \frac12 h_k + C \omega(\theta^k R)$ 成立，并证明 $\sum_k h_k$ 收敛。
3. 证明当 $x_0$ 在紧集中时，$D^2 u$ 在球 $B_{\theta^k R}(x_0)$ 上的平均值一致收敛。
:::

::: exercise exr:esc-fredholm {level=3}
证明 @cor:esc-fredholm。设 $\sigma \ge 0$ 是一个常数，满足 $c + \sigma \ge 0$，并设 $S$ 是 $L + \sigma$ 在零边界条件下的解算子。证明 $S$ 是 $Y = C^{0,\gamma}(\bar U)$ 上的紧算子，把问题写成 $u - \sigma S u = S f$，并使用 @thm:fred-alternative。
:::

::: exercise exr:esc-strong {level=3}
设 $a_{ij} = a_{ji}$ 和 $f$ 属于 $C^{0,\gamma}(\bar B_1)$，且 $A \xi \cdot \xi \ge a_0 |\xi|^2$。设 $u \in H^2(B_1)$ 几乎处处满足 $-\sum_{i,j} a_{ij} \, \partial_{ij} u = f$。证明在一个零测集上修改后，$u \in C^{2,\gamma}(\bar B_{1/2})$ 成立。依照 @thm:esc-divergence 的证明中的三个步骤，用 $D^2 u$ 代替 $\nabla u$。
:::

::: exercise exr:esc-neumann {level=3}
设 $v \in H^1(B_R^+)$ 对所有在边界圆弧部分附近为零的 $\varphi \in H^1(B_R^+)$ 满足 $\int_{B_R^+} \nabla v \cdot \nabla \varphi \, dx = 0$。这是 $\Delta v = 0$ 在平直边上的弱形式，边界条件是 $\partial_n v = 0$。

1. 证明偶延拓$v(x', -x_n) = v(x', x_n)$在$B_R$中是调和的。
2. 设 $J'(\nabla v, E) = \sum_{i<n} J(\partial_i v, E) + \int_E |\partial_n v|^2 \, dx$。证明 $J'(\nabla v, B_r^+) \le C \big( \frac rR \big)^{n+2} J'(\nabla v, B_R^+)$。
3. 设$f \in C^{0,\gamma}(\bar B_1^+)$，且设$u \in C^2(\bar B_1^+)$在平坦侧满足$-\Delta u = f$和$\partial_n u = 0$。为了得到相同的估计，证明@lem:esc-half-ball时必须做哪些修改？
:::

::: exercise exr:esc-potential {level=4 source=schauder1934}
Schauder 研究的是势，而不是球上的积分。这是核心估计。设 $n \ge 2$、$f \in C_c^\infty(\mathbb{R}^n)$ 和 $u = \Phi * f$，其中 $\Phi$ 是 $-\Delta$ 的基本解。设 $K = \partial_{ij} \Phi$ 在 $0$ 之外。

1. 证明 $K$ 是 $-n$ 次齐次的，并且在绕 $0$ 的每个球面上的积分为 $0$。
2. 证明 $\displaystyle \partial_{ij} u(x) = \lim_{R \to \infty} \int_{B_R(x)} K(x - y) \big( f(y) - f(x) \big) \, dy - \frac{\delta_{ij}}{n} f(x)$。
3. 证明 $[D^2 u]_\gamma \le C [f]_\gamma$，其中 $C$ 只依赖于 $n$ 和 $\gamma$。对于距离为 $\rho$ 的两点，在半径 $2\rho$ 处把积分分开。$\gamma > 0$ 和 $\gamma < 1$ 在哪里起作用？
:::

::: exercise exr:esc-kellogg {level=4 source=kellogg1931}
Kellogg 研究了调和函数在边界处的导数。下面是他对单位圆盘提出的问题。设 $g$ 是单位圆上的函数，满足 $[g]_\gamma < \infty$，并设 $u$ 是圆盘内以 $g$ 为边界值的调和函数。设 $F$ 在圆盘内全纯，实部为 $u$，并设 $d = 1 - |z|$。

1. 用泊松公式证明$|F'(z)| = |\nabla u(z)| \le C [g]_\gamma \, d^{\gamma - 1}$。
2. 在圆盘内推导$|F(z) - F(z')| \le C [g]_\gamma |z - z'|^\gamma$。
3. 设 $g$ 属于 $C^2$ 类，且 $[g'']_\gamma < \infty$。证明 $D^2 u$ 在圆盘上 Hölder 连续，指数为 $\gamma$。
:::

::: exercise exr:esc-gradient-exponent {level=2 compute=true}
在单位圆盘中设$A = (1 + r^{1/2}) I$。方程$\operatorname{div}(A \nabla u) = 0$有解$u = g(r) \cos \theta$，满足$g(r) = r \sum_{j \ge 0} \alpha_j r^{j/2}$和$\alpha_0 = 1$。

1. 求 $\alpha_j$ 的递推关系。$\alpha_1$ 对 $\nabla u$ 在 $0$ 处的指数说了什么？
2. 对 $k = 2, 4, \dots, 12$，计算 $\partial_1 u$ 的 `Exponent`。对于 $k = 4$ 的值，你能信任到什么程度？
:::

::: exercise exr:esc-lean-scales {level=2 lean=true}
在 Lean 中证明@lem:esc-iteration中的递推。设$0 \le \theta < \sigma$和$B \ge 0$，且对所有$k$有$y_{k+1} \le \theta y_k + B \sigma^k$，其中$y_0 \ge 0$。则对所有$k$有$y_k \le \big( y_0 + \frac{B}{\sigma - \theta} \big) \sigma^k$。
:::

## 谈谈它

- 连续性是一个自然的条件，而霍尔德连续性看起来是人为的。为什么方程更青睐后者？
- 先验估计是对可能不存在的函数进行证明的。在数学其他领域，还有哪里是先列出一个对象的性质，然后再找到这个对象的？
- 冻结一个系数是一种小规模的建模方法。物理学或经济学中有哪些模型是以这种方式被冻结的？它们在什么情况下会失效？
- 项目：录制一段声音或温度曲线，并在多个时间尺度上，利用到均值的均方距离来测量其霍尔德指数。是否存在一个统一的指数？
