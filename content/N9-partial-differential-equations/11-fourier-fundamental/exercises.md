---
title: 练习
---

::: exercise exr:pfs-symbols {level=1}
给出$\frac{d}{dx} + 2$在$\mathbb{R}$上的符号及其实零点，$\Delta^2$在$\mathbb{R}^n$上的符号及其实零点，$\partial_x\partial_y$和$\partial_x + i\partial_y$在$\mathbb{R}^2$上的符号及其实零点，以及$i\partial_t + \Delta$和$\partial_t^2 - \Delta + \mu^2$在$\mathbb{R}^n \times \mathbb{R}$上（$\mu > 0$）的符号及其实零点。$t$的对偶变量是$\tau$。
:::

::: exercise exr:pfs-first-order {level=1}
设$a \in \mathbb{R}$。求$\frac{d}{dx} + a$的支撑在$[0, \infty)$中的基本解，以及支撑在$(-\infty, 0]$中的基本解。其中哪些是缓增的？
:::

::: exercise exr:pfs-third-order {level=1}
求$u_t + u_{xxx} = 0$在直线上的色散关系、相速度和群速度。波包向哪个方向移动？
:::

::: exercise exr:pfs-heat-semigroup {level=1}
写出$K_t$的变换。利用它证明$\int K_t \, dx = 1$和$K_s * K_t = K_{s+t}$对于$s, t > 0$成立。
:::

::: exercise exr:pfs-exponential {level=2}
设$a > 0$。求$\frac{d^2}{dx^2} - a^2$在$\mathbb{R}$上在$\pm\infty$处趋于$0$的基本解，以及支撑在$[0, \infty)$中的基本解。它们相差什么？
:::

::: exercise exr:pfs-heat-proof {level=2}
用$x$中的变换证明@prop:pfs-heat的第1部分，方法如@thm:pfs-wave的证明中第5步和第6步。
:::

::: exercise exr:pfs-complex {level=2}
不用对数证明$E = \frac{1}{2\pi(x + iy)}$满足$(\partial_x + i\partial_y)E = \delta$。使用极坐标。
:::

::: exercise exr:pfs-difference {level=2}
1. 证明$P(\partial)$的两个基本解之差是$P(\partial)u = 0$的一个解，并且每个这样的$u$都能这样得到。求$\frac{d^2}{dx^2}$的所有基本解。
2. 证明：对$\partial_t - \Delta$，@eq:pfs-heat的$E$是唯一的缓增前向基本解。两个这样的解之差的变换，其支撑是什么？
:::

::: exercise exr:pfs-tensor {level=2}
设$E_1$和$E_2$是$\mathbb{R}$上的局部可积函数，且满足$P_1(\frac{d}{dx})E_1 = \delta$和$P_2(\frac{d}{dx})E_2 = \delta$。证明$E_1(x)E_2(y)$是$P_1(\partial_x)P_2(\partial_y)$在$\mathbb{R}^2$上的基本解。求出一个$\partial_x\partial_y$的基本解。
:::

::: exercise exr:pfs-laplace-proof {level=3}
证明@prop:pfs-laplace的第2部分。研究$m(t) = \int K_t\varphi \, dx$，其中$\varphi$是测试函数。
:::

::: exercise exr:pfs-bilaplacian {level=3}
证明$-\frac{|x|}{8\pi}$是$\Delta^2$在$\mathbb{R}^3$上的基本解。在$\mathbb{R}^5$上求一个形如$c|x|^{-1}$的径向基本解。
:::

::: exercise exr:pfs-three-weights {level=3}
设 $m = 2$ 成立（见@lem:pfs-weights）。

1. 用计算验证三个和，并证明$\sum_j a_j\lambda_j^3 = \lambda_0 + \lambda_1 + \lambda_2$。
2. 对$\frac{d^2}{dx^2}$使用@eq:pfs-wagner，取$\eta = 1$，并取正的$\lambda_j$。你得到哪个基本解？
:::

::: exercise exr:pfs-plane-wave {level=3}
不用球面证明$n = 2$时@thm:pfs-wave的第1部分：把$\xi$转到第一坐标轴上，先对$x_2$积分。然后把$u_{tt} = \Delta u$在$\mathbb{R}^2$上、满足$u = g$、$u_t = h$在$t = 0$时成立、对$t > 0$有$g, h \in \mathcal{S}(\mathbb{R}^2)$的解写成积分。
:::

::: exercise exr:pfs-liouville {level=3}
1. 设$P(\partial)$在$\mathbb{R}^n$上的符号除可能的$\xi = 0$外没有实零点。证明$P(\partial)u = 0$的每个缓增解都是多项式。
2. 设$u$在$\mathbb{R}^n$上为调和函数，且满足$|u(x)| \le C(1 + |x|)^N$。证明$u$是次数不超过$N$的多项式。
:::

::: exercise exr:pfs-malgrange1956 {level=4 source=malgrange1956}
Malgrange 和 Ehrenpreis [@ehrenpreis1954] 的最初证明，都从对$P(\partial)\varphi$的一个估计出发，并使用 Hahn–Banach 定理。下面就是这样一个估计。设$P$的次数为$m$，且对某个$\eta \in \mathbb{R}^n$有$P_m(\eta) \ne 0$。

1. 设$p(z)$是一元$m$次多项式，首项系数为$a$；设$F$在$\mathbb{C}$上全纯。证明$|aF(0)| \le \frac{1}{2\pi} \int_0^{2\pi} |p(e^{i\theta})F(e^{i\theta})| \, d\theta$。多项式$z^m \, \overline{p(1/\bar z)}$在单位圆上与该多项式模相等。
2. 设$\varphi \in C_c^\infty(\mathbb{R}^n)$在$|x| > R$时为$0$。对$p(z) = P(2\pi i\xi + z\eta)$和$F(z) = \int \varphi(x) e^{-(2\pi i\xi + z\eta) \cdot x} \, dx$应用第1部分，并证明$|P_m(\eta)| \, \lVert\varphi\rVert_{L^2} \le e^{|\eta|R} \, \lVert P(\partial)\varphi \rVert_{L^2}$。
3. 设$U$有界且开，且$f \in L^2(U)$。对$P(-\partial)$用第2部分，求出分布意义下满足$P(\partial)u = f$的$u \in L^2(U)$。
:::

::: exercise exr:pfs-lewy1957 {level=4 source=lewy1957}
设$z = x + iy$和$L = \partial_x + i\partial_y - 2iz\partial_t$在$\mathbb{R}^3$上。假设$u$在$0$及$Lu = \psi'(t)$处属于$C^1$类，其中$\psi$是$C^1$类的实函数。

1. 对小的$r > 0$，令$V(r^2, t) = \int_{|z| = r} u(x, y, t) \, dz$。证明：当$s = r^2$时，$V_s = i\pi\psi' + iV_t$成立。
2. 证明$V + \pi\psi$在$t + is$内全纯，且在$s > 0$上连续，并在$s = 0$处取实值。由反射可得$\psi$在$0$附近解析。
3. 找出一个光滑的$f$，使方程$Lu = f$在$0$附近没有$C^1$类的解。
:::

::: exercise exr:pfs-period {level=2 compute=true}
用@alg:pfs-spectral求解热方程，取$g = e^{-x^2}$，并取$N = 256$和$t = 1$。

1. 计算$\ell = 8, 12, 16, 20$在网格上的最大误差，并与@eq:pfs-period-error比较。
2. 计算$\ell = 8$时$x = 0$处的误差。它是由哪些副本造成的？
3. 要算到$t = 4$，并使误差低于$10^{-6}$，周期应取多大？
:::

::: exercise exr:pfs-lean {level=2 lean=true}
在 Lean 的 Mathlib 中，设$x$、$y$和$z$是三个不同的实数。证明$m = 2$时@lem:pfs-weights的权重之和为$0$。使用`field_simp`和`ring`。
:::

## 谈谈它

- 两人找到同一个算子的不同基本解。他们如何验证各自的解？应选用哪一个？
- 热量处处同时到达，而声音则不会。你在$E$和$W$的图片中哪里能看到这一点？
- 石头扔进池里，为什么会产生波长不同的环形波纹，而溅起时本身并没有波长？
- 项目：录制十秒弹簧或长金属丝被敲击一次后的声音。用短时变换画出时间—频率图。找出每个频率到达的时间，并把群速度与模型$u_{tt} + a^2 u_{xxxx} = 0$比较。
