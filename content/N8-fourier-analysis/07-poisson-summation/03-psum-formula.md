---
title: 泊松求和公式
---

周期化 $f_{\mathrm{per}}$ 的系数为 $\hat f(k)$。若它的傅里叶级数在每一点都收敛于它，就可以取 $x = 0$ 对两者求值。

::: theorem thm:psum-poisson (泊松求和公式)
设$f$在$\mathbb{R}$上连续，并设$C, \delta > 0$满足：对所有实数$x$和$\xi$
$$ |f(x)| \le \frac{C}{(1 + |x|)^{1 + \delta}} \quad \text{and} \quad |\hat f(\xi)| \le \frac{C}{(1 + |\xi|)^{1 + \delta}} . $$ {#eq:psum-decay}
则对每一个 $x \in \mathbb{R}$
$$ \sum_{n \in \mathbb{Z}} f(x + n) = \sum_{k \in \mathbb{Z}} \hat f(k) \, e^{2\pi i k x} , $$ {#eq:psum-poisson}
且两个级数都绝对收敛。特别是，
$$ \sum_{n \in \mathbb{Z}} f(n) = \sum_{k \in \mathbb{Z}} \hat f(k) . $$ {#eq:psum-poisson-zero}
这对每一个$f \in \mathcal{S}(\mathbb{R})$都成立。
:::

::: proof
由第一个估计，$f$可积。由@prop:psum-periodization-coefficients，@eq:psum-poisson 的左边绝对收敛于一个连续函数$f_{\mathrm{per}}$，其系数为$\hat f(k)$。由第二个估计，$\sum_k |\hat f(k)| < \infty$。因此@thm:fser-absolute-convergence适用于连续函数$f_{\mathrm{per}}$：它的傅里叶级数一致收敛于它。这就是@eq:psum-poisson，再由$x = 0$得@eq:psum-poisson-zero。

若$f \in \mathcal{S}(\mathbb{R})$，则由@thm:ftr-schwartz-invariant得$\hat f \in \mathcal{S}(\mathbb{R})$，且两个函数都满足@eq:psum-decay，其中$\delta = 1$。
:::

::: lean thm:psum-poisson
:::

恒等式@eq:psum-poisson就是**泊松求和公式**。高斯的情形就是 N5 对其 theta 函数所陈述的事实，第7.4节还会回到这一点。

::: proposition prop:psum-coth (第3.4节的一个和) {lean="none: Mathlib has the series of the cotangent but not this sum in terms of coth"}
$$ \sum_{n \in \mathbb{Z}} \frac{1}{1 + n^2} = \pi \coth \pi = 3.1533481\ldots $$ {#eq:psum-coth}
所以当$s = 1$时，@thm:ltwo-sobolev-embedding中的常数$C_1$为$(\pi \coth \pi)^{1/2} = 1.7757669\ldots$
:::

::: proof
函数$f(x) = \frac{1}{1 + x^2}$连续，且满足$f(x) \le \frac{2}{(1 + |x|)^2}$，并由@ex:ftr-four得$\hat f(\xi) = \pi e^{-2\pi|\xi|}$。因此@eq:psum-poisson-zero适用，而几何级数$\sum_k \pi e^{-2\pi|k|}$已在第7.1节中求和。第3.4节有$C_1^2 = \sum_n \frac{1}{1 + n^2}$。
:::

## 一个使公式失效的函数

没有衰减@eq:psum-decay时，公式可能失效，即使$f$连续且可积，并且两个级数都绝对收敛。

::: example ex:psum-failure (两个和都收敛，但它们不相等)
选取点$x_j \in (0, 1)$、$j \in \mathbb{Z}$，从$0$增加到$1$：令 $x_j = 2^{j-1}$（$j \le 0$），令 $x_j = 1 - 2^{-j-1}$（$j \ge 0$）。令$T_j$是以$[0, 1]$为底的帐篷函数，满足 $T_j(x_j) = 1$，在$(x_{j-1}, x_{j+1})$之外为零，并在相邻点之间是线性的。在$(0, 1)$上，各帐篷函数之和为$1$。把第$j$个帐篷函数放在区间$[j, j + 1]$上：令 $f(x) = T_j(x - j)$（$j \le x \le j + 1$）。每个$T_j$在$0$附近和$1$附近都为零，所以$f$在$\mathbb{R}$上连续，且对每个整数$n$都有 $f(n) = 0$。还有$f \ge 0$和$\int f = \sum_j \int_0^1 T_j = 1$。当 $0 < x < 1$ 时，$f_{\mathrm{per}}(x) = \sum_j T_j(x) = 1$。由@prop:psum-periodization-coefficients，$\hat f(0) = 1$，且对$k \ne 0$有 $\hat f(k) = 0$。所以$\sum_n f(n) = 0$和$\sum_k \hat f(k) = 1$。函数$f$的峰高总是$1$，无论它离得多远，因此@eq:psum-decay的第一个估计不成立。
:::

@exr:psum-poisson-variation给出了另一个充分条件，它假设$f'$满足一定条件，以代替对$\hat f$的估计。

## 梯形法则

设$f$满足@eq:psum-decay，并设$h > 0$。函数$g(x) = h f(hx)$也满足这样的估计，且由@prop:ftr-rules得$\hat g(\xi) = \hat f(\xi/h)$。所以
$$ h \sum_{n \in \mathbb{Z}} f(nh) = \sum_{k \in \mathbb{Z}} \hat f\Big( \frac kh \Big) = \int_{-\infty}^{\infty} f(x) \, dx + \sum_{k \ne 0} \hat f\Big( \frac kh \Big) . $$ {#eq:psum-trapezoid}
左边是步长为$h$的整条直线上的梯形和。它的误差是$\hat f$在$\pm\frac1h, \pm\frac2h, \dots$处的值之和，当$\hat f$衰减得快时误差很小。对$f(x) = e^{-\pi x^2}$，误差为$2 e^{-\pi/h^2} + 2 e^{-4\pi/h^2} + \cdots$：对$h = \frac12$为$7.0 \cdot 10^{-6}$，对$h = \frac14$为$3 \cdot 10^{-22}$。这正是第5.4节和第5.7节观察到的精度。对$\xi$处的变换，将@eq:psum-trapezoid应用于$f(x) e^{-2\pi i x\xi}$，其误差项为$\hat f(\xi + \frac kh)$。

对于$f(x) = e^{-|x|}$，误差为$\sum_{k \ne 0} \frac{2h^2}{h^2 + 4\pi^2 k^2}$，接近$\frac{4h^2}{4\pi^2} \cdot \frac{\pi^2}{6} = \frac{h^2}{6}$，如@exr:ftr-trapezoid所示。$0$处的角使$\hat f$只按$\xi^{-2}$衰减。

## $\mathbb{R}^n$中的格

对于可逆的实 $n \times n$ 矩阵 $A$，由 $A$ 的各列做整数组合得到的集合 $L = A\mathbb{Z}^n$ 是 $\mathbb{R}^n$ 中的格。它的单元 $A[0, 1)^n$ 的体积为 $\operatorname{vol}(L) = |\det A|$。若 $A\mathbb{Z}^n = B\mathbb{Z}^n$，则 $A^{-1}B$ 及其逆 $B^{-1}A$ 的元素都是整数。它们的行列式都是整数，乘积为 $1$，所以 $|\det A| = |\det B|$，且 $\operatorname{vol}(L)$ 只依赖于 $L$。

::: definition def:psum-lattice-dual (对偶格)
设$L$是$\mathbb{R}^n$中的一个格点群。$L$的**对偶格点群**是
$$ L^* = \{ w \in \mathbb{R}^n : w \cdot v \in \mathbb{Z} \text{ for all } v \in L \} . $$ {#eq:psum-lattice-dual}
:::

::: lean def:psum-lattice-dual
:::

对于$L = A\mathbb{Z}^n$，对$w$的条件是对所有$m \in \mathbb{Z}^n$都有 $w \cdot Am = (A^{\mathsf T} w) \cdot m \in \mathbb{Z}$。这也就是说$A^{\mathsf T} w \in \mathbb{Z}^n$。所以
$$ L^* = A^{-\mathsf T} \mathbb{Z}^n, \qquad \operatorname{vol}(L^*) = \frac{1}{\operatorname{vol}(L)}, \qquad (L^*)^* = L . $$ {#eq:psum-dual-matrix}
向量$w \in L^*$是波$e^{2\pi i w \cdot x}$在$L$的每一次平移下保持不变的频率。

::: example ex:psum-hexagonal (六边形格)
设$L$由$(1, 0)$和$(\frac12, \frac{\sqrt3}{2})$张成，因此$\operatorname{vol}(L) = \frac{\sqrt3}{2} = 0.8660$。矩阵$A^{-\mathsf T}$的列是$(1, -\frac{1}{\sqrt3})$和$(0, \frac{2}{\sqrt3})$。两者长度都是$\frac{2}{\sqrt3} = 1.1547$，它们之间的夹角为$120^\circ$。所以$L^*$仍是六边形的，放大了$\frac{2}{\sqrt3}$倍，并旋转了$30^\circ$。@fig:psum-lattice画出了两者。
:::

::: figure fig:psum-lattice {fig=n8-psum-lattice width=0.9}
(a) 六边形格$L$，其一个单元的面积为$0.8660$。(b) 它的对偶$L^*$，其一个单元的面积为$1.1547$。$L^*$的最短向量垂直于$L$的各列，其长度$1.1547$是各列之间距离$0.8660$的倒数。
:::

::: theorem thm:psum-lattice (格上的泊松求和) {lean="none: Mathlib has Poisson summation on the line only, not for a lattice in Rn"}
设$L$是$\mathbb{R}^n$中的格点。设$f$在$\mathbb{R}^n$上连续，且满足$|f(x)| \le C (1 + |x|)^{-n-\delta}$与$|\hat f(\xi)| \le C (1 + |\xi|)^{-n-\delta}$，对某个$C, \delta > 0$。则对任意$x \in \mathbb{R}^n$
$$ \sum_{v \in L} f(x + v) = \frac{1}{\operatorname{vol}(L)} \sum_{w \in L^*} \hat f(w) \, e^{2\pi i w \cdot x} , $$ {#eq:psum-lattice}
且两个级数都绝对收敛。这对每一个$f \in \mathcal{S}(\mathbb{R}^n)$都成立。
:::

::: proof
首先考虑 $L = \mathbb{Z}^n$。满足 $\max_j |m_j| = r$ 的 $m \in \mathbb{Z}^n$ 的个数至多是 $r^{n-1}$ 的常数倍，因此 $\sum_m (1 + |m|)^{-n-\delta} < \infty$。如同 @prop:psum-periodization-coefficients，$F(x) = \sum_{m \in \mathbb{Z}^n} f(x + m)$ 在 $[0, 1]^n$ 上一致收敛到一个连续函数，该函数对每个变量的周期都是 $1$，且其系数对 $k \in \mathbb{Z}^n$ 为 $\int_{[0, 1]^n} F(x) e^{-2\pi i k \cdot x} \, dx = \hat f(k)$。级数 $G(x) = \sum_k \hat f(k) e^{2\pi i k \cdot x}$ 也一致收敛，依据是 $\hat f$ 的界。逐项积分表明 $G$ 具有相同的系数。因此 $D = F - G$ 是连续的且具有周期性，其所有系数均为 $0$。我们对 $n$ 作归纳来证明 $D = 0$。当 $n = 1$ 时，这就是 @thm:fser-uniqueness。当 $n > 1$ 时，写成 $x = (x_1, x')$ 并固定 $k' \in \mathbb{Z}^{n-1}$。函数 $x_1 \mapsto \int_{[0, 1]^{n-1}} D(x_1, x') e^{-2\pi i k' \cdot x'} \, dx'$ 是连续的且具有周期性，由富比尼定理，它的系数 $D$ 的系数，因此均为 $0$。由 $n = 1$ 的情形可知，对每个 $x_1$，它为 $0$。因此，对每个固定的 $x_1$，$D(x_1, \cdot)$ 的所有系数均为 $0$，由归纳假设得 $D(x_1, \cdot) = 0$。

现在设 $L = A\mathbb{Z}^n$ 和 $g(y) = f(Ay)$。由 @prop:ftr-rules 得 $\hat g(\eta) = |\det A|^{-1} \hat f(A^{-\mathsf T} \eta)$。由于 $|y| \le \lVert A^{-1} \rVert \, |Ay|$，同理对 $A^{-\mathsf T}$，函数 $g$ 和 $\hat g$ 满足同样形式的界。第一种情形，在 $y = A^{-1}x$ 处，给出
$$ \sum_{m \in \mathbb{Z}^n} f(x + Am) = \frac{1}{|\det A|} \sum_{k \in \mathbb{Z}^n} \hat f(A^{-\mathsf T} k) \, e^{2\pi i k \cdot A^{-1} x} . $$
这里 $k \cdot A^{-1}x = (A^{-\mathsf T} k) \cdot x$，而 $w = A^{-\mathsf T} k$ 遍历 $L^*$。
:::

右边的 $w = 0$ 项等于 $\int f$ 除以一个基本区域的体积。

::: check chk:psum-formula
1. 设 $f(x) = e^{-\pi x^2}$ 和 $L = 2\mathbb{Z}$。在 $x = 0$ 处写出 @eq:psum-lattice 的两边，并计算到小数点后五位。
2. 取 $x = \frac12$ 代入 @eq:psum-poisson。$\sum_k (-1)^k \hat f(k)$ 给出 $f$ 的和是多少？
3. 在@ex:psum-failure中，级数$\sum_k \hat f(k) e^{2\pi i k x}$对每一个$x$都收敛。对于哪些$x$，@eq:psum-poisson成立？
:::
