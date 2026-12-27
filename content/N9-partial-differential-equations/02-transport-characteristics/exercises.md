---
title: 练习
---

::: exercise exr:pfo-gauss-shift {level=1}
用$u(x, 0) = e^{-x^2}$解$u_t + 3u_x = 0$。在时间$t = 2$时，最大值出现在何处？它有多大？
:::

::: exercise exr:pfo-growth-line {level=1}
在平面上解$u_x + 2u_y = u$，使用$u(x, 0) = x$。将解代入方程检验。
:::

::: exercise exr:pfo-linear-field {level=1}
求$u_t + xu_x = 0$的特征曲线，并在$(x, t)$平面中绘制它们。利用$u(x, 0) = g(x)$和$g \in C^1(\mathbb{R})$解该方程。当$x$固定时，$\lim_{t \to \infty} u(x, t)$是多少？
:::

::: exercise exr:pfo-tanh {level=1}
设 $u_t + uu_x = 0$ 与 $u(x, 0) = -\tanh x$。求解的断裂时间及解发生断裂的位置。
:::

::: exercise exr:pfo-hyperbolas {level=2}
考虑 $xu_x - yu_y = 0$ 与 $u(x, x) = x^2$。

1. 求特征线，并在开象限$x > 0$、$y > 0$中解该问题。证明该解在该处是唯一的。
2. 证明$u = xy$和$u = xy + \min(xy, 0)^2$是整个平面上的两个$C^1$解。为何这不与第1部分矛盾？
:::

::: exercise exr:pfo-source {level=2}
完成@prop:pfo-source的证明：证明函数@eq:pfo-source-solution在$\mathbb{R}^n \times [0, \infty)$上属于类$C^1$，且满足@eq:pfo-source。
:::

::: exercise exr:pfo-quasilinear-line {level=2}
用$u(x, x) = \frac x2$解$uu_x + u_y = 1$。在直线$y = x$上哪些点的数据与特征线相切？求最大的$c$，使得你的公式对$y < c$给出解。
:::

::: exercise exr:pfo-only-zero {level=2}
设$u$在闭圆盘$x^2 + y^2 \le 1$上属于类$C^1$，且满足$xu_x + yu_y = -u$。证明$u = 0$。在圆盘去中心后的区域内，哪些函数满足该方程？
:::

::: exercise exr:pfo-square-integral {level=2}
设$b$如@thm:pfo-transport中所述，且满足$\operatorname{div} b = 0$；设$u$是对$g \in C^1(\mathbb{R}^n)$带紧支集的解。证明$\int_{\mathbb{R}^n} u(x, t)^2 \, dx$与$t$无关。对于哪些连续函数$h$，你的证明也适用于$\int h(u) \, dx$？
:::

::: exercise exr:pfo-characteristic-data {level=3}
设$a \in \mathbb{R}^2$满足$a \ne 0$，设$c \in \mathbb{R}$，并设$L = \{x_0 + sa : s \in \mathbb{R}\}$。给定一个$C^1$函数$g(s)$。考虑$a \cdot \nabla u + cu = 0$在$\mathbb{R}^2$上的$C^1$解，且对所有$s$有$u(x_0 + sa) = g(s)$。证明：若$g' + cg = 0$，则有无穷多个解；否则没有解。
:::

::: exercise exr:pfo-cube-root {level=3}
设$u_t + uu_x = 0$，其中$g \in C^3(\mathbb{R})$有界，且$T = -1/\min g'$为有限正数。假设$g'(\xi) = -\frac1T$只在孤立点处成立，$\xi_0$是其中之一，并且$g'''(\xi_0) > 0$。令$x^* = \xi_0 + Tg(\xi_0)$。

1. 证明$\Phi_T'(\xi_0) = \Phi_T''(\xi_0) = 0$和$\Phi_T'''(\xi_0) = Tg'''(\xi_0)$，并且$\Phi_T$是$\mathbb{R}$的双射。因此$u(x, T) = g(\Phi_T^{-1}(x))$有定义。
2. 证明当 $x \to x^*$时，
$$ u(x, T) - g(\xi_0) = -\frac1T \Big( \frac{6 (x - x^*)}{T g'''(\xi_0)} \Big)^{1/3} (1 + o(1)) . $$
3. 计算$g(x) = \frac{1}{1 + x^2}$时的值，并用同样的方法计算$g(x) = \sin x$在$x = \pi$附近的轮廓。
:::

::: exercise exr:pfo-two-transports {level=3}
设$c > 0$，设$u \in C^2(\mathbb{R} \times [0, \infty))$满足$u_{tt} = c^2 u_{xx}$，其中$u(x, 0) = g(x)$和$u_t(x, 0) = h(x)$，其中$g \in C^2(\mathbb{R})$和$h \in C^1(\mathbb{R})$。

1. 证明 $v = u_t + cu_x$ 满足一个传输方程，并求出 $v$。
2. 用@prop:pfo-source解$u_t + cu_x = v$，并证明
$$ u(x, t) = \frac{g(x + ct) + g(x - ct)}{2} + \frac{1}{2c} \int_{x - ct}^{x + ct} h(y) \, dy . $$
:::

::: exercise exr:pfo-population {level=3}
证明@prop:pfo-population的第3部分和第4部分。对于第4部分，设$v = u - c_1 e^{r_0 t}w_0(a)$，证明$D(t) = v(0, t)$满足$D(t) \ge \int_0^t \beta(a) S(a) D(t - a) \, da$，并估计$\max(-D, 0)$。
:::

::: exercise exr:pfo-spread {level=3}
设$0 < \lambda < 1$，设$U_j^k$由迎风格式从$U_j^0 = 1$（当$j \le 0$时）和$U_j^0 = 0$（当$j > 0$时）算出。设$w_m = \binom km \lambda^m (1 - \lambda)^{k-m}$，设$N = k\lambda$为整数，并设$\sigma^2 = k\lambda(1 - \lambda)$。

1. 证明$U_j^k = \sum_{m \ge j} w_m$，且对$s \in \mathbb{R}$有$\sum_m w_m e^{(m - N)s} = \big( \lambda e^{(1 - \lambda)s} + (1 - \lambda)e^{-\lambda s} \big)^k$。得出$\sum_m (m - N)^2 w_m = \sigma^2$和$\sum_m (m - N)^4 w_m \le 3\sigma^4 + \sigma^2$。
2. 设$u_j = 1$为$j \le N$，$u_j = 0$为$j > N$的精确值。证明$h \sum_j |U_j^k - u_j| = h \sum_m |m - N| w_m$。
3. 证明此误差最多为$\sqrt{(1 - \lambda)bt_k h}$，且若满足$\sigma \ge 1$，则至少为该数值的一半。
:::

::: exercise exr:pfo-lagrange1779 {level=4 source=lagrange1779}
拉格朗日解了方程 $Pu_x + Qu_y = R$，其中 $P, Q, R$ 是关于 $C^1$ 的 $(x, y, u)$ 类函数，且依赖于 $(P, Q) \ne (0, 0)$，通过两个积分。这些是关于 $(x, y, z)$ 的 $\varphi, \psi$ 函数，属于 $C^1$ 类。
$$ P\varphi_x + Q\varphi_y + R\varphi_z = 0 , \qquad P\psi_x + Q\psi_y + R\psi_z = 0 . $$

1. 设$G \in C^1(\mathbb{R}^2)$和$W(x, y, z) = G(\varphi, \psi)$。设$u$是一个$C^1$函数，在这些点处满足$W(x, y, u(x, y)) = 0$和$W_z \ne 0$。证明$u$满足该方程。
2. 设$u$为一个$C^1$解。证明函数$\varphi(x, y, u(x, y))$和$\psi(x, y, u(x, y))$关于$(x, y)$的雅可比行列式为$0$。因此二者互不独立。
3. 在$x > 0$上用积分$\varphi = \frac yx$和$\psi = z - xy$解$xu_x + yu_y = 2xy$。证明你已找到该处的全部$C^1$解。
:::

::: exercise exr:pfo-courant1928 {level=4 source=courant1928}
考虑 $u_t + bu_x = 0$ 与 $b > 0$，以及形式为的方案
$$ U_j^{k+1} = \alpha U_{j-1}^k + \beta U_j^k + \gamma U_{j+1}^k , \qquad U_j^0 = g(jh) , $$
其中$\alpha, \beta, \gamma$只依赖于$\lambda = \frac{b\tau}{h}$，且$\lambda$固定，而$h \to 0$。

1. 设 $\lambda > 1$。对每一个这样的方案和每一个 $t > 0$，找出一个具有紧支集的 $g \in C^\infty(\mathbb{R})$ 以及一个序列 $h_i \to 0$，使得在 $(0, t)$ 处的计算值不收敛于 $u(0, t)$。
2. 设$0 < \lambda \le 1$。证明中心格式不存在一个数$C$（不依赖于$k$和数据）使得界$\sup_j |U_j^k| \le C \sup_j |U_j^0|$成立。所以条件$\lambda \le 1$不能保证稳定。
3. 设 $0 < \lambda \le 1$，且设 $g$有界且一致连续。证明迎风格式一致收敛：$\sup_j |U_j^k - u(jh, t_k)| \to 0$当 $h \to 0$趋于无穷时，对 $t_k \le t_{\max}$一致成立。
:::

::: exercise exr:pfo-order {level=2 compute=true}
用$b = 1$编程实现迎风格式，处理包含移动轮廓的区间。对于$\lambda = 0.8$和$\lambda = 0.5$以及$h = \frac{1}{20}, \frac{1}{40}, \dots, \frac{1}{320}$，在$t = 1$处计算$g(x) = e^{-4x^2}$的最大误差。同时计算$h \sum_j |U_j - u_j|$在步长$g = 1$下的值，以及$x \le 0$在$g = 0$处的值，对应$x > 0$。当$h$减半时，每个误差缩小多少倍？与@thm:pfo-upwind和@exr:pfo-spread比较。
:::

::: exercise exr:pfo-lean {level=2 lean=true}
在Lean中用Mathlib陈述并证明：若$g \colon \mathbb{R} \to \mathbb{R}$可微，且$u(x, t) = g(x - bt)$，则$u_t + bu_x = 0$在每一点成立。
:::

## 讨论

- 教一位同学：为什么当$b > 0$时$g(x - bt)$向右移动，而不用$g$的公式。然后让同学解释：为什么$u_t + uu_x = 0$的解会改变形状，尽管每个值都保持不变。
- 一份交通报告指出，交通堵塞的末端向后移动，而每辆汽车都向前行驶。本章中的哪一个方程可以描述这种情况？$a(u)$的符号必须是什么？
- 中心差商比单侧差商能更好地逼近$u_x$，但由它建立的格式却会失效。你该如何向工程师解释，除了精度之外还需要什么？
- 项目：对一条长路上密度为$\rho$、速度为$v(\rho) = 1 - \rho$的汽车写出平衡律。选择一个光滑的初始密度，使其上升到一个密集区域。用@thm:pfo-breaking预测爆破时间，画出特征线，并与迎风格式的计算结果比较；迎风格式根据速度$a(\rho)$的符号选择方向。
