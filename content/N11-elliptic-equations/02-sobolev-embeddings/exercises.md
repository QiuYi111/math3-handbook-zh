---
title: 练习
---

::: exercise exr:esm-pairs {level=1}
计算$p^*$在$(n, p) = (2, 1)$、$(3, 1)$、$(3, 2)$、$(4, 2)$和$(5, 3)$处的值。在维数$n$下，哪些$p$满足$p^* = 2$？
:::

::: exercise exr:esm-holder-plane {level=1}
莫雷不等式对$W^{1,4}(\mathbb{R}^2)$给出的 Hölder 指数是多少？对于利普希茨区域$U \subset \mathbb{R}^2$，$W^{2,4}(U)$属于哪个空间$C^{m,\gamma}(\bar U)$？
:::

::: exercise exr:esm-h1-space {level=1}
找出所有满足$H^1(\mathbb{R}^3) \subset L^q(\mathbb{R}^3)$的$q \ge 1$。对其余每个$q$，给出一个属于$H^1(\mathbb{R}^3)$但不属于$L^q(\mathbb{R}^3)$的函数。
:::

::: exercise exr:esm-interval {level=1}
求当$U = (0, L)$时$\lVert u - u_U \rVert_{L^2(U)} \le C \lVert u' \rVert_{L^2(U)}$中的最佳常数$C$，并给出一个非常数函数，使等号成立。
:::

::: exercise exr:esm-box {level=2}
1. 证明对边长分别为$a_1, \dots, a_n$的长方体，@eq:esm-shadows中的等号成立。
2. 计算$\mathbb{R}^3$中单位球的等号两边。
:::

::: exercise exr:esm-plane {level=2}
设 $u \in C_c^1(\mathbb{R}^2)$。不使用Loomis和Whitney引理证明 $\int u^2 \, dx \le \frac14 \int |\partial_1 u| \, dx \int |\partial_2 u| \, dx$。推导出 $\lVert u \rVert_{L^2} \le \frac{1}{2\sqrt2} \lVert \nabla u \rVert_{L^1}$。
:::

::: exercise exr:esm-strip {level=2}
设$S = \mathbb{R} \times (0, 1)$。证明当$u \in H_0^1(S)$时，$\lVert u \rVert_{L^2(S)} \le \frac1\pi \lVert \nabla u \rVert_{L^2(S)}$成立；当$2 \le q < \infty$时，$H_0^1(S)$属于$L^q(S)$。再证明这些嵌入都不是紧嵌入。
:::

::: exercise exr:esm-nash {level=2}
设 $n \ge 3$。证明纳什不等式对定义在 $\mathbb{R}^n$上的检验函数成立：
$$ \lVert u \rVert_{L^2}^{1 + 2/n} \le K_{n,2} \, \lVert \nabla u \rVert_{L^2} \, \lVert u \rVert_{L^1}^{2/n} . $$
验证两边以相同方式缩放。
:::

::: exercise exr:esm-zero-set {level=2}
证明 @prop:esm-zero-set。
:::

::: exercise exr:esm-differentiable {level=3}
设$p > n$，并设$u \in W^{1,p}(\mathbb{R}^n)$连续。

1. 证明：当$r \to 0$时，对几乎所有$x$，$r^{-n} \int_{B_r(x)} |\nabla u(z) - \nabla u(x)|^p \, dz \to 0$成立。
2. 对于这样的$x$，在$x$附近对$w(y) = u(y) - u(x) - \nabla u(x) \cdot (y - x)$应用莫雷不等式。由此得出：$u$在$x$处按经典意义可微，其梯度为$\nabla u(x)$。
:::

::: exercise exr:esm-radial {level=3}
设 $n \ge 2$，设 $H$为$H^1(\mathbb{R}^n)$中径向检验函数的闭包。

1. 对于$u \in H$，证明：对几乎所有$x$，$|x|^{n-1} u(x)^2 \le \frac{2}{n \omega_n} \lVert u \rVert_{L^2} \lVert \nabla u \rVert_{L^2}$成立。
2. 证明当$2 < q < 2^*$时嵌入$H \to L^q(\mathbb{R}^n)$是紧的，其中当$n = 2$时$2^* = \infty$。
3. 对称性阻断了哪种失去紧致性的途径？嵌入对于$q = 2$是紧致的吗？
:::

::: exercise exr:esm-convex {level=3}
设$K \subset \mathbb{R}^n$是开集、有界且凸，直径为$d$，并设$1 \le p < \infty$。证明对$u \in W^{1,p}(K)$，$\lVert u - u_K \rVert_{L^p(K)} \le 2^{n/p} d \, \lVert \nabla u \rVert_{L^p(K)}$成立。从光滑$u$的$|u(x) - u(y)|^p \le d^p \int_0^1 |\nabla u(x + t(y - x))|^p \, dt$出发，说明只需考虑$t \ge \frac12$，然后把$z = x + t(y - x)$换成$y$。
:::

::: exercise exr:esm-iso-constant {level=3}
1. 将@eq:esm-isoperimetric中的常数除以最佳常数@eq:esm-ball-quotient。计算$n = 2$和$n = 3$的该比值，并求$n \to \infty$的极限。
2. 再仔细推导一遍，证明$|E|^{(n-1)/n} \le \frac12 \prod_{i=1}^n \big( \int_{\partial E} |\nu_i| \, dS \big)^{1/n}$。对于哪种简单几何体，此式成立？
:::

::: exercise exr:esm-trudinger-sharp {level=3}
对于$k \ge 2$，设$w_k(x) = (n \omega_n \log k)^{-1/n} \min \big( \log \frac{1}{|x|}, \log k \big)$在$\mathbb{R}^n$的单位球上，$n \ge 2$。

1. 证明$w_k \in W_0^{1,n}(B_1)$和$\lVert \nabla w_k \rVert_{L^n} = 1$。
2. 设$\beta > \frac{n}{n-1}$和$c > 0$。证明$\int_{B_1} \exp(c \, w_k^\beta) \, dx$在$k$中无界。
3. 设$\beta = \frac{n}{n-1}$。对于哪些$c$，同样的论证表明这些积分无界？
:::

::: exercise exr:esm-talenti {level=4 source=talenti1976}
Talenti利用等周不等式表明，若$u$是$|x|$的递减函数，则@eq:esm-best-constant中的上确界不变。暂且接受这一结论，令$n = 3$。设$u \ge 0$是这样的函数：利普希茨连续、具有紧支集，且不为$0$。

1. 令$u(r) = e^{-s/2} v(s)$，其中$r = e^s$。证明$\int |\nabla u|^2 \, dx = 4\pi A$和$\int u^6 \, dx = 4\pi B$，其中$A = \int_{\mathbb{R}} (v'^2 + \frac14 v^2) \, ds$且$B = \int_{\mathbb{R}} v^6 \, ds$。
2. 设$m = \max v$。对$g(t) = \frac t2 \sqrt{1 - t^4/m^4}$使用$v'^2 + g(v)^2 \ge 2 |v'| \, g(v)$来证明$A \ge \frac{B}{4m^4} + \frac{\pi m^2}{4}$。
3. 得出$A^3 \ge \frac{27 \pi^2}{256} B$，并与$S_3$比较。在第2部分中，对于哪个$v$成立等号？
:::

::: exercise exr:esm-rellich {level=4 source=rellich1930}
Rellich于1930年证明了他的定理，早于Kolmogorov和Riesz的定理。用小立方体上的平均值来证明它。设$U$有界，且$(u_j)$在$H_0^1(U)$中有界，并以$0$方式延拓。

1. 设$Q$为边长为$h$的立方体。证明$\int_Q u^2 \, dx \le h^{-n} \big( \int_Q u \, dx \big)^2 + 2^n n h^2 \int_Q |\nabla u|^2 \, dx$对$u \in H^1(Q)$成立。使用@exr:esm-convex。
2. 找出一个子列，使得对所有边长为$h = 1, \frac12, \frac14, \dots$的网格的立方$Q$，$\int_Q u_j \, dx$收敛。
3. 证明这个子列在 $L^2(U)$中收敛。
:::

::: exercise exr:esm-compute-dumbbell {level=2 compute=true}
两个单位正方形由一条长度为$1$、宽度为$w$的走廊连接。对$w = \frac14, \frac18, \frac1{16}$、边长为$\frac{1}{64}$的单元格，计算首个Neumann特征值$\lambda > 0$，以及Poincaré-Wirtinger不等式的常数$\lambda^{-1/2}$。与@eq:esm-dumbbell比较。$\frac{\lambda}{2w}$是否趋于一个极限？
:::

::: exercise exr:esm-lean-exponent {level=2 lean=true}
由@eq:esm-scaling，$u(rx)$的两个范数之商在梯度一侧含有因子$r^{1 - n/p + n/q}$。在Lean的Mathlib中，设`n p q : ℝ`，其中`0 < p`、`p < n`和`0 < q`。证明`1 - n / p + n / q = 0 ↔ q = n * p / (n - p)`。使用`field_simp`。
:::

## 讨论

- 向一位朋友解释：为什么细尖峰在空间中代价小，在直线上代价大。
- 你会向只有两分钟的人展示@thm:esm-sobolev证明中的哪一步？
- 用紧致性证明得到一个常数而没有具体数值。在什么情况下这对你足够？在什么情况下不够？
- 项目：用纸板搭建两个房间和一条走廊，用灯加热其中一个房间，并测量两个房间的温度。走廊宽度变化时，达到平衡所需的时间如何变化？
