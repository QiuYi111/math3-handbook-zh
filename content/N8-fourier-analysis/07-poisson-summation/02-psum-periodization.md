---
title: 周期化
---

将直线缠绕在圆周上。相差整数圈的点落在同一位置，其数值相加。

本章使用长度为 $1$ 的圆 $\mathbb{R}/\mathbb{Z}$，引入变量 $x$，因为此时整数就是关键的点。前四章使用的是角度 $\theta = 2\pi x$。周期为 $1$ 的函数 $F$ 等于周期为 $2\pi$ 的函数 $\theta \mapsto F(\frac{\theta}{2\pi})$，且 $e^{in\theta}$ 变为 $e^{2\pi i n x}$。由 @def:fser-fourier-coefficient 可知，第 $k$ 个系数是
$$ c_k(F) = \int_0^1 F(x) e^{-2\pi i k x} \, dx , $$ {#eq:psum-coefficient}
圆上的平均值为 $\int_0^1 F$。通过这一变量替换，第1至第4章的每一个定理都适用于周期为 $1$的函数。在第7.2至第7.6节中，符号 $\hat f$仅表示直线上的变换。

::: definition def:psum-periodization (周期化)
设 $f \in L^1(\mathbb{R})$。$f$的**周期化**是周期为 $1$的函数
$$ f_{\mathrm{per}}(x) = \sum_{n \in \mathbb{Z}} f(x + n) , $$ {#eq:psum-periodization}
在级数绝对收敛的每一个 $x$ 处有定义。
:::

::: lean def:psum-periodization
:::

盒子 $f = \mathbf{1}_{[0, 1)}$ 处处包含 $f_{\mathrm{per}} = 1$：每个 $x$ 恰好有一个 $n$ 与 $x + n \in [0, 1)$。三角形 $\Lambda(x) = \max(1 - |x|, 0)$ 也包含 $\Lambda_{\mathrm{per}} = 1$，因为对于 $0 \le x < 1$，非零的两项是 $1 - x$ 和 $x$。因此，不同的函数可以具有相同的周期化。

@fig:psum-periodization 显示了两个积分的高斯函数 $1$。对于较宽的那个，几乎保留不了形状。下一个命题说明了剩下的是什么：$\hat f$ 在整数处的取值。

::: figure fig:psum-periodization {fig=n8-psum-periodization width=0.95}
高斯函数$f(x) = \frac1\sigma e^{-\pi x^2/\sigma^2}$（虚线）及其周期化（实线）。(a) $\sigma = 0.2$：平移后的副本几乎不重叠，且$f_{\mathrm{per}}$是一排高度为$5$的独立突起。(b) $\sigma = 1$：副本发生重叠，且$f_{\mathrm{per}}$介于$0.9136$与$1.0864$之间。
:::

::: proposition prop:psum-periodization-coefficients (周期化系数) {lean="none: Mathlib has Poisson summation for Schwartz functions but no periodization of an L1 function"}
设 $f \in L^1(\mathbb{R})$。

1. 级数@eq:psum-periodization对几乎每一个$x$绝对收敛，且$\int_0^1 |f_{\mathrm{per}}| \le \lVert f \rVert_1$。
2. 对每一个$k \in \mathbb{Z}$，都有$c_k(f_{\mathrm{per}}) = \hat f(k)$。
3. 假设$f$连续，且$|f(x)| \le C (1 + |x|)^{-1-\delta}$对某个$C, \delta > 0$及所有$x$成立。则该级数在每一个$x$处绝对收敛，并在$[0, 1]$上一致收敛，且$f_{\mathrm{per}}$连续。
:::

::: proof
第一部分：根据托内利定理（@thm:fub-tonelli），
$$ \int_0^1 \sum_{n \in \mathbb{Z}} |f(x + n)| \, dx = \sum_{n \in \mathbb{Z}} \int_n^{n+1} |f(y)| \, dy = \lVert f \rVert_1 < \infty . $$
绝对值之和对于几乎每一个$x$都是有限的，并且它界定了$|f_{\mathrm{per}}|$。

第2部分：函数$\sum_n |f(x + n)|$在$[0, 1]$上可积，并且有界于所有部分和。由控制收敛定理（@thm:mct-dominated），和与积分可以交换顺序。由于$e^{-2\pi i k x} = e^{-2\pi i k (x + n)}$，
$$ c_k(f_{\mathrm{per}}) = \sum_{n \in \mathbb{Z}} \int_0^1 f(x + n) e^{-2\pi i k (x + n)} \, dx = \sum_{n \in \mathbb{Z}} \int_n^{n+1} f(y) e^{-2\pi i k y} \, dy = \hat f(k) . $$

第三部分：对于$0 \le x \le 1$我们有$|x + n| \ge |n| - 1$，因此$|f(x + n)| \le C |n|^{-1-\delta}$成立于$n \ne 0$。这些界具有有限和。该级数在$[0, 1]$上一致收敛，而连续函数的一致极限是连续的。将$x$整体平移一个整数仅是重新排列项，因此在每一个有界区间上同样成立。
:::

第2部分的证明需要$e^{-2\pi i k x}$在$x$和$x + n$处取相同值，因此仅对整数频率成立。在整数之间，$\hat f$会丢失：方框$\mathbf{1}_{[-1/2, 1/2]}$和三角形$\Lambda$的变换不同，$\frac{\sin \pi\xi}{\pi\xi}$及其平方在每一个整数处相等。

## 热核是正的

第4.6节通过傅里叶级数定义了圆上的热核，$H_t(\theta) = \sum_n e^{-n^2 t} e^{in\theta}$。该级数并未显式展示$H_t > 0$，第4.6节中的证明是通过热方程完成的。周期化可立即得出这一结论。

::: proposition prop:psum-heat-positive (热核作为高斯函数的和) {lean="none: Mathlib has no heat kernel on the circle"}
对于 $t > 0$及每一个实数 $\theta$，
$$ H_t(\theta) = \sqrt{\frac{\pi}{t}} \, \sum_{k \in \mathbb{Z}} e^{-(\theta - 2\pi k)^2/(4t)} . $$ {#eq:psum-heat}
特别是 $H_t(\theta) > 0$。
:::

::: proof
设 $g(x) = \sqrt{\pi/t} \; e^{-\pi^2 x^2/t}$。这是 $\sqrt{\pi/t} \; e^{-\pi\delta x^2}$，取 $\delta = \frac{\pi}{t}$，因此由 @thm:ftr-gaussian 得 $\hat g(\xi) = \sqrt{\pi/t} \, \sqrt{t/\pi} \; e^{-t\xi^2} = e^{-t\xi^2}$。由 @prop:psum-periodization-coefficients 知，$g_{\mathrm{per}}$ 的傅里叶系数为 $e^{-k^2 t}$。它们的和是有限的，故由 @thm:fser-absolute-convergence，$g_{\mathrm{per}}$ 的傅里叶级数在每一点都收敛于它，且 $g_{\mathrm{per}}(x) = \sum_k e^{-k^2 t} e^{2\pi i k x} = H_t(2\pi x)$。令 $x = \frac{\theta}{2\pi}$。则 $\frac{\pi^2 (x + n)^2}{t} = \frac{(\theta + 2\pi n)^2}{4t}$，而由 $n = -k$ 得 @eq:psum-heat。每一项都是正的。
:::

高斯函数$\frac{1}{\sqrt{4\pi t}} e^{-x^2/(4t)}$是直线上的热核（@exr:ftr-heat）。在圆上，绕行$k$圈的热量被累加，如@fig:psum-heat所示。这个因子比$2\pi$大，因为 $H_t$ 在圆上的平均值是$1$，而不是它的积分。

::: figure fig:psum-heat {fig=n8-psum-heat width=0.85}
热核$H_1$在$[-\pi, \pi]$（实线）上，表示为高斯函数$\sqrt\pi \, e^{-(\theta - 2\pi k)^2/4}$的和，其中$k = -1, 0, 1$（虚线）。在$\theta = 0$处，中间的高斯函数给出 $1.77245$ 中的$H_1(0) = 1.77264$。在$\theta = \pi$处，两个高斯函数各贡献$0.15031$，合起来为$H_1(\pi) = 0.30063$。
:::

当$t$较大时，傅里叶级数只需少数项；当$t$较小时，高斯函数之和只需少数项。在$t = 0.1$和$\theta = \pi$处，傅里叶级数的各项大小可达$1$，它们相互抵消，得到大小为$10^{-10}$的值。高斯函数之和用两项（@exr:psum-heat-small）就得到这个值。

## 泊松核

将同样的步骤应用于柯西密度，可得到圆盘的泊松核。对于 $y > 0$，令 $q_y(x) = \frac{y}{\pi(x^2 + y^2)}$ 表示上半平面在高度 $y$ 处的泊松核。它等于 $\frac1y C(\frac xy)$，其中包含柯西密度 $C$，因此 $\hat q_y(\xi) = e^{-2\pi y|\xi|}$ 由 @ex:ftr-four 和 @prop:ftr-rules 得出。当 $r = e^{-2\pi y}$ 时，周期化系数为 $r^{|k|}$，而 $P_r$ 的系数为 @prop:fejr-poisson-good。因此，在每一个 $x$ 处，
$$ \sum_{n \in \mathbb{Z}} \frac{y}{\pi \big( (x + n)^2 + y^2 \big)} = \sum_{k \in \mathbb{Z}} r^{|k|} e^{2\pi i k x} = \frac{1 - r^2}{1 - 2r \cos 2\pi x + r^2} . $$ {#eq:psum-poisson-kernel}
映射$z \mapsto e^{2\pi i z}$把半平面绕到不含圆心的圆盘上，并把高度$y$映为半径$r$。

::: check chk:psum-periodization
1. 设 $f = \mathbf{1}_{[0, 5/2)}$。求 $f_{\mathrm{per}}$ 在 $[0, 1)$ 上的值，并验证 $c_0(f_{\mathrm{per}}) = \hat f(0)$。
2. 设$f \in L^1(\mathbb{R})$和$g(x) = f(x - h)$。用$\hat f(k)$表示$c_k(g_{\mathrm{per}})$。
3. 将$x = \frac12$代入@eq:psum-poisson-kernel，并令$y \to \infty$。极限是多少？为什么？
:::
