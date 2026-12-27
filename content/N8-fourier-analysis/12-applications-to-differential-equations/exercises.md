---
title: 练习
---

::: exercise exr:fpde-gaussian {level=1}
用$u(x, 0) = e^{-\pi x^2}$在$\mathbb{R}$上解$u_t = u_{xx}$。求$u(\cdot, t)$的高和面积。
:::

::: exercise exr:fpde-standing {level=1}
使用达朗贝尔公式求解$f(x) = \sin x$和$g = 0$。将解表示为乘积形式，并找出永不移动的点。
:::

::: exercise exr:fpde-hyperbolic {level=1}
求$\frac{\partial^2}{\partial x^2} - \frac{\partial^2}{\partial y^2}$在$\mathbb{R}^2$上的乘子。它在何处消失？
:::

::: exercise exr:fpde-moments {level=2}
证明$\int x_j K_t(x) \, dx = 0$和$\int |x|^2 K_t(x) \, dx = 2nt$在$\mathbb{R}^n$上成立。在时间$t$时，来自原点的热扩散了多远？
:::

::: exercise exr:fpde-one-wave {level=2}
设$n = 1$，设$f \in \mathcal{S}(\mathbb{R})$为实数且$g = f'$。证明波动方程的解是一个向左传播的波。比较其能量的两部分。
:::

::: exercise exr:fpde-plane-box {level=2}
设 $f = \mathbf{1}_{[-1, 1]}$ 和 $u(x, y) = (P_y * f)(x)$。

1. 用反正切表示$u$，并求$u(0, 1)$。
2. 求$u(1, y)$当$y \to 0$趋近时的极限。
:::

::: exercise exr:fpde-double-pole {level=2}
在 $\mathcal{S}'(\mathbb{R})$ 中解 $-u'' + u = e^{-|x|}$。$u$ 何时连续可微？
:::

::: exercise exr:fpde-multiplier-norm {level=2}
设$m$有界且可测。证明$T_m$在$L^2(\mathbb{R}^n)$上的范数为$\lVert m \rVert_\infty$。何时$T_m$是酉算子？
:::

::: exercise exr:fpde-backward {level=2}
设$f_k(x) = e^{-k} \cos(2\pi k x)$，其中$k = 1, 2, \dots$。求$u_t = u_{xx}$在$-1 \le t \le 0$上满足$u_k(x, 0) = f_k(x)$的有界解$u_k$。证明$f_k$及其所有导数都一致趋于$0$，同时对每个$t < 0$都有$\sup_x |u_k(x, t)| \to \infty$。
:::

::: exercise exr:fpde-large-time {level=3}
设$f \in L^1(\mathbb{R}^n)$，且$M = \int f$。证明当$t \to \infty$时，$\lVert K_t * f - M K_t \rVert_1 \to 0$。在什么意义上，热传导会忘记一切，只保留其总量？
:::

::: exercise exr:fpde-plane-growth {level=3}
设$u$在$y \ge 0$上连续，在$y > 0$上调和，且满足$u(x, 0) = 0$。假设$|u(x, y)| \le C (1 + |x| + y)^a$成立，其中$a < 1$。证明$u = 0$。因此@thm:fpde-half-plane有更大的唯一性类。
:::

::: exercise exr:fpde-poisson-regularity {level=3}
设$u \in L^2(\mathbb{R}^n)$，且对某个$s \in \mathbb{R}$有$\Delta u \in H^s(\mathbb{R}^n)$。证明$u \in H^{s + 2}(\mathbb{R}^n)$。举例说明仅有$u \in \mathcal{S}'(\mathbb{R}^n)$是不够的。
:::

::: exercise exr:fpde-decay {level=3}
设$u$是自由薛定谔方程在初值$f$下的解。

1. 设 $f \in L^1 \cap L^2$ 和 $2 \le p \le \infty$。证明 $\lVert u(t) \rVert_p \le (4\pi|t|)^{-n(\frac12 - \frac1p)} \lVert f \rVert_1^{1 - \frac2p} \lVert f \rVert_2^{\frac2p}$。
2. 设$f \in L^2(\mathbb{R}^n)$，且$R > 0$。证明当$|t| \to \infty$时，$\int_{|x| \le R} |u(x, t)|^2 \, dx \to 0$。
:::

::: exercise exr:fpde-kirchhoff {level=3}
设 $f, g \in \mathcal{S}(\mathbb{R}^3)$ 和 $t > 0$。证明 $e^{2\pi i y \cdot \xi}$ 在球面 $|y| = t$ 上的平均值为 $\frac{\sin(2\pi t|\xi|)}{2\pi t|\xi|}$。由 @thm:fpde-wave 推出 @eq:fpde-kirchhoff。
:::

::: exercise exr:fpde-fourier-line {level=4 source=fourier1822}
设$f$在$\mathbb{R}$上连续，且对某个$A, a > 0$有$|f(x)| \le A e^{ax^2}$。证明傅里叶积分
$$ u(x, t) = \frac{1}{\sqrt\pi} \int_{-\infty}^\infty f \big( x + 2\sqrt t \, q \big) \, e^{-q^2} \, dq $$
在$0 < t < \frac{1}{4a}$时收敛，在该范围内满足$u_t = u_{xx}$，并且当$(x, t) \to (x_0, 0)$时$u(x, t) \to f(x_0)$。证明时间$\frac{1}{4a}$不能改进。
:::

::: exercise exr:fpde-tychonoff {level=4 source=tychonoff1935b}
设$g(t) = e^{-1/t^2}$在$t > 0$时取值，且$g(t) = 0$在$t \le 0$时取值。证明
$$ u(x, t) = \sum_{k=0}^\infty \frac{g^{(k)}(t)}{(2k)!} \, x^{2k} $$
在$\mathbb{R}^2$上具有各阶导数，满足$u_t = u_{xx}$，在$t \le 0$时为零，但在$t > 0$时不为零。提示：在以$t$为中心、半径为$\theta t$的圆周上使用柯西估计（其中$\theta > 0$是一个固定的小量），来估计$g^{(k)}(t)$，使其不超过$\frac{k!}{(\theta t)^k} e^{-1/(2t^2)}$。
:::

::: exercise exr:fpde-heat-compute {level=2 compute=true}
运行@alg:fpde-heat，取$f(x) = e^{-\pi x^2}$、$t = 1$，并分别取$L = 8$、$16$、$24$以及$N = 128$、$256$、$512$。与@exr:fpde-gaussian的解比较。用距离$L$处的$f$的复制来解释最大误差的大小。
:::

::: exercise exr:fpde-lean {level=2 lean=true}
在 Lean 中表述：定义在 $\mathbb{R}^n$ 上的 Schwartz 函数的拉普拉斯算子是 $-(2\pi)^2$ 乘以具有乘子 $|\xi|^2$ 的算子作用于该函数。从 Mathlib 中证明它。
:::

## 谈谈它

- 向朋友解释：为什么一滴墨水会扩散开，而声音却能传过来？只使用高频处的两个因子。
- 与小组讨论：热传导方程在远处立即给出非零温度。这是模型的缺陷吗？
- 用自己的话讲出主要思想：为什么常系数方程就是对每个频率的一个小方程？
- 项目：使用$k = 0$、$1$和$2$运行波包。在若干时刻测量其中心和宽度，并与@ex:fpde-packet进行比较。
