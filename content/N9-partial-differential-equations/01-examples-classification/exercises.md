---
title: 练习
---

::: exercise exr:pcl-six-equations {level=1}
找出每个方程的阶数，并说明它是线性、半线性、拟线性还是完全非线性。取最小的类别。

1. $u_t + x u_x = u$
2. $u_{xx} + u_{yy} = \sin u$
3. $u_t + u_{xxx} = 0$
4. $(1 + u_y^2) u_{xx} - 2 u_x u_y u_{xy} + (1 + u_x^2) u_{yy} = 0$
5. $u_{xx} u_{yy} - u_{xy}^2 = 1$
6. $u_x^2 + u_y^2 = u$
:::

::: exercise exr:pcl-type-constant {level=1}
求$u_{xx} + 4u_{xy} + u_{yy} = 0$的类型和特征线。再写出它在平面上所有属于$C^2$类的解。
:::

::: exercise exr:pcl-mixed-derivative {level=1}
求所有满足$u_{xy} = 0$的函数$u \in C^2(\mathbb{R}^2)$。再在$f$和$g$属于$C^2$类且满足$f(0) = g(0)$的条件下，求出满足$u(x, 0) = f(x)$和$u(0, y) = g(y)$的解。
:::

::: exercise exr:pcl-heat-solution {level=1}
证明 $u(x, t) = e^{-t} \sin x$ 满足热方程 $u_t = u_{xx}$。对哪些实数 $a$ 和 $b$，函数 $e^{at} \cos bx$ 满足该方程？
:::

::: exercise exr:pcl-parabolic-form {level=2}
1. 求$u_{xx} - 2u_{xy} + u_{yy} = u_x$的标准形式，其中$\eta = x$。
2. 将$v = e^{\eta/2 - \xi/4} w$代入结果中，并证明$w$满足热方程$w_\xi = w_{\eta\eta}$。
:::

::: exercise exr:pcl-hyperbolic-form {level=2}
求$u_{xx} - x^2 u_{yy} = 0$在$x > 0$时的特征线和标准形式。把低阶项的系数写成$\xi$和$\eta$的函数。
:::

::: exercise exr:pcl-invariant {level=2}
1. 证明@prop:pcl-invariant中的公式$B^2 - AC = (\xi_x \eta_y - \xi_y \eta_x)^2 (b^2 - ac)$，无需使用矩阵：将左边展开，并合并含有$a^2$、$ab$、$ac$、$b^2$、$bc$和$c^2$的项。
2. 证明：若@eq:pcl-second-order在某点为椭圆型，则$Q(p, q) = 0$的唯一实解为$(0, 0)$。由此再次推出：变量替换保持椭圆型方程的椭圆性。
:::

::: exercise exr:pcl-variable-conduction {level=2}
在杆中，傅里叶定律的系数$\lambda$取决于位置：$\lambda = \lambda(x) > 0$属于$C^1$类，而$\kappa > 0$是常数。

1. 由平衡定律推导出方程 $\kappa u_t = (\lambda u_x)_x$。它的类型是什么？
2. 找出在$[0, 1]$中不依赖于$t$且满足$u(0) = 0$、$u(1) = 1$的解，并对$\lambda(x) = 1 + x$进行计算。
:::

::: exercise exr:pcl-backward-heat {level=2}
设 $T > 0$。考虑 $u_t = u_{xx}$ 对于 $x \in \mathbb{R}$ 和 $0 < t < T$，末端给定温度 $u(x, T) = g(x)$。

1. 求 $u_n$ 对于 $g_n(x) = \frac1n \sin nx$ 的解，以及 $u_n(\cdot, 0)$ 在 $T = 1$ 和 $n = 10$ 下的大小。
2. 证明该问题对于数据和解的上确界范数不是适定的。
3. 找出数据 $g_n$，使得所有导数一致地趋近于 $0$，并得出相同的结论。
:::

::: exercise exr:pcl-cauchy-data {level=3}
对曲面$S = \{ \varphi = 0 \}$（其中$\varphi \in C^2$，$\nabla \varphi \ne 0$）证明@prop:pcl-cauchy-data。

1. 第一问中，设$z = u - w$，设$H$为$z$在$P$处的二阶导数矩阵。证明：对$S$在$P$处的任一切向量$\tau$，有$H\tau = 0$；并对某个数$\mu$，有$H = \mu \nu \nu^{\mathsf T}$。
2. 第二部分使用$z = \varphi^2$。
:::

::: exercise exr:pcl-light-cone {level=3}
考虑在$\mathbb{R}^n \times \mathbb{R}$中的波动方程$u_{tt} = c^2 \Delta u$。

1. 设$c = 1$。证明曲面是特征曲面当且仅当在其每一点处，切平面与$t$轴成$45$度角。一般$c$时的角度是多少？
2. 证明曲面$t = \psi(x)$是特征曲面当且仅当$|\nabla \psi| = \frac1c$。在$x \ne 0$时，求只依赖于$|x|$的解$\psi$。
:::

::: exercise exr:pcl-shift-series {level=3}
设$u_0$在$|x| < R$内的$\mathbb{C}$上全纯且有界，并考虑$u_t = u_x$、$u(0, x) = u_0(x)$。

1. 写出级数@eq:pcl-exponential-series，求出它的和，以及它收敛所需的$t$的取值范围。
2. 设$u_0(x) = \frac{1}{1 - x}$。求所有$t \in \mathbb{C}$，使级数在$x$处收敛，其中$|x| < 1$。
3. 与 @thm:pcl-kovalevskaya 中的 $T$ 比较。证明过程中的哪一步丢失了因子 $e$，以及如何避免该方程中这一因子的丢失？
:::

::: exercise exr:pcl-heat-diverges {level=3}
证明在每一个实数$x$处成立@prop:pcl-heat-diverges。

1. 证明$\frac{1}{1 + x^2} = \operatorname{Im} \frac{1}{x - i}$，并利用$x + i = \rho e^{i\theta}$（$0 < \theta < \pi$）推出
$$ u_0^{(2k)}(x) = (2k)! \, \rho^{-2k - 1} \sin \big( (2k + 1) \theta \big) . $$
2. 证明$\sin((2k + 1)\theta)$当$k \to \infty$趋近时，并不趋近于$0$。
3. 由此得出：对每个$t \ne 0$，@eq:pcl-heat-series的各项都无界。
:::

::: exercise exr:pcl-ultrahyperbolic {level=3}
考虑 $u_{x_1 x_1} + u_{x_2 x_2} - u_{y_1 y_1} - u_{y_2 y_2} = 0$ 在 $\mathbb{R}^4$ 中。

1. 哪一个情形适用于@def:pcl-types-n？找出一个特征平面和一个非特征平面。
2. 证明：在平面$y_2 = 0$上给定数据$u$和$u_{y_2}$的柯西问题，在@prop:pcl-hadamard的意义下不是适定的。
3. 本章哪些结论适用于这个方程，哪些关于它的疑问仍留待解决？
:::

::: exercise exr:pcl-majorants {level=4 source=kovalevskaya1875}
兰兰用优级数证明了她的定理。对于幂级数，若对所有$j$和$k$，有$|c_{jk}| \le C_{jk}$，则记作$\sum c_{jk} t^j x^k \ll \sum C_{jk} t^j x^k$。考虑$u_t = a(x) u_x + b(x) u$和$u(0, x) = u_0(x)$，其中$a$、$b$、$u_0$在$|x| < \rho_0$内全纯，并令$0 < \rho < \rho_0$。

1. 证明存在一个$M$，满足$a, b, u_0 \ll \frac{M}{1 - x/\rho}$。
2. 证明：存在唯一一个形式幂级数$u = \sum c_{jk} t^j x^k$解该问题，并且每个$c_{jk}$都是关于$a$、$b$和$u_0$的系数的非负系数多项式。由此推出，若$V$满足$V_t = \frac{M}{1 - x/\rho} (V_x + V)$和$V(0, x) = \frac{M}{1 - x/\rho}$，则$u \ll V$。
3. 将$V = e^{-x} W$和$s = x - \frac{x^2}{2\rho} + Mt$代入。将$V$表示为$x$和$s$的显式函数，并证明它在$(0, 0)$附近是全纯的。由此得出$u$的级数在$(0, 0)$附近收敛。
:::

::: exercise exr:pcl-hadamard-lectures {level=4 source=hadamard1923}
根据阿达马的讲座，问题@eq:pcl-hadamard-problem对大多数数据无解。令$D^+ = \{ (x, y) : x^2 + y^2 < r^2, \ y > 0 \}$、$I = (-r, r)$。设$u$在$D^+$中调和。假设它的阶数不超过$2$的导数都能连续延拓到$D^+ \cup I$上，并且在$I$上有$u(x, 0) = 0$和$u_y(x, 0) = g(x)$。

1. 证明$h = u_y + i u_x$是$z = x + iy$在$D^+$中的全纯函数。
2. 利用反射原理（@thm:harm-schwarz-reflection）证明$g$在$I$上是实解析的。
3. 推得对于$g(x) = |x|^3$，在线的两侧均无解。为何这不与接近$g$的多项式存在解的事实相矛盾？
:::

::: exercise exr:pcl-mach {level=2 compute=true}
马赫数为$M \ge 0$的气体定常流动受到小扰动时，有一个势，满足$(1 - M^2) u_{xx} + u_{yy} = 0$。用网格$M = 0, 0.2, \dots, 2$上的@alg:pcl-type确定类型。在方程为双曲型的地方，求特征线的斜率$\pm m$，以及它们与$x$轴所成的角。当$M \to 1$从上方趋近时，这个角怎样变化？当$M \to \infty$时又怎样变化？
:::

::: exercise exr:pcl-lean-heat {level=2 lean=true}
在 Lean 中借助 Mathlib，证明$u(x, t) = e^{-t} \sin x$满足$u_t = u_{xx}$。用`HasDerivAt`陈述$u_t$、$u_x$和$(u_x)_x$。
:::

## 讨论

- 热方程需要一个函数在$t = 0$，而波动方程需要两个。特征面如何解释这一点？你为方程$u_{ttt} = \Delta u$会要求哪些数据？
- 找一个医学或地质学中的问题：它是不适定的，但仍必须求解。人们会使用哪些额外信息？
- 给一个只学过圆锥曲线和二阶导数的人讲方程的三种类型。用@fig:pcl-conics。
- 项目：在$y$方向的网格上分步求解@eq:pcl-hadamard-problem，取$g = 0$，在某一点误差为$10^{-16}$。画出$y = 1$处的最大值随步长$h$的变化图，并与第1.8节比较。
