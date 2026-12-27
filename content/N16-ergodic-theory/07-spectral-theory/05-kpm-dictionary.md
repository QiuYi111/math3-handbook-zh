---
title: 词典
---

点质量的系数保持不变，而勒贝格测度的系数从$n = 1$起等于$0$。由Wiener定理可知，$\lvert \hat\sigma(n) \rvert^2$的平均值只能看到点质量，看不到别的。若点$x$满足$\sigma(\{x\}) > 0$，则称它为$\sigma$的一个*原子*。有限测度至多有可数个原子。

::: theorem thm:kpm-wiener (维纳)
设$\sigma$是定义在$\mathbb{T}$上的有限Borel测度。

1. 对每一个$a \in \mathbb{T}$，都有$\frac1N \sum_{n=0}^{N-1} e^{-2\pi i n a} \, \hat\sigma(n) \to \sigma(\{a\})$。
2. $\frac1N \sum_{n=0}^{N-1} \lvert \hat\sigma(n) \rvert^2 \to \sum_x \sigma(\{x\})^2$，其中求和取遍$\sigma$的所有原子。
:::

::: proof
设 $D_N(t) = \frac1N \sum_{n<N} e^{2\pi i n t}$。则 $\lvert D_N \rvert \le 1$ 且 $D_N(0) = 1$。对于 $t \ne 0$ 在 $\mathbb{T}$ 中，几何级数给出 $\lvert D_N(t) \rvert \le \frac{2}{N \lvert 1 - e^{2\pi i t} \rvert} \to 0$。因此 $D_N$ 在每一点趋于 $1_{\{0\}}$。

1. 第1部分中的均值是$\int D_N(x - a) \, d\sigma(x)$。由控制收敛定理，它趋于$\sigma(\{a\})$。
2. 由@thm:fub-fubini$\lvert \hat\sigma(n) \rvert^2 = \int \int e^{2\pi i n(x - y)} \, d\sigma(x) \, d\sigma(y)$可知。因此，均值是$D_N(x - y)$在$\sigma \times \sigma$上的积分。由控制收敛定理，它趋近于对角线的测度，即$\int \sigma(\{y\}) \, d\sigma(y) = \sum_y \sigma(\{y\})^2$。
:::

所以，$\sigma$没有原子当且仅当$\lvert \hat\sigma(n) \rvert^2$的均值趋于$0$。由@lem:wmx-density-one，这表明$\hat\sigma(n) \to 0$按密度成立。

::: example ex:kpm-wiener (两个原子与一个密度)
设$\sigma = 0.3 \, \delta_{0.2} + 0.2 \, \delta_{\sqrt2 - 1} + 0.5 \, \rho$，其中$\rho$的系数为$0.9^{\lvert n \rvert}$。则$\hat\sigma(n) = 0.3 e^{0.4 \pi i n} + 0.2 e^{2\pi i n(\sqrt2 - 1)} + 0.5 \cdot 0.9^{\lvert n \rvert}$。$\lvert \hat\sigma(n) \rvert^2$的平均值趋于$0.3^2 + 0.2^2 = 0.13$（@fig:kpm-atoms）。
:::

::: figure fig:kpm-atoms {fig=n16-kpm-atoms width=0.9}
$\lvert \hat\sigma(n) \rvert^2$与@ex:kpm-wiener（灰点）及其在$0 \le n < N$上的平均值（实线）。虚线的值为$0.13$。
:::

## 系统的性质

::: proposition prop:kpm-dictionary (词典)
设一个系统给定，无论是否可逆，无论是否为标准形式。对于$a \in \mathbb{T}$，令$P_a$为$L^2(\mu)$在闭子空间$\{ h : Uh = e^{2\pi i a} h \}$上的投影。

1. 对于所有 $f \in L^2(\mu)$，都有 $\sigma_f(\{a\}) = \lVert P_a f \rVert^2$。因此，$e^{2\pi i a}$是特征值当且仅当某个 $\sigma_f$在 $a$处有原子。
2. $T$是遍历的，当且仅当对一切$f \in L^2(\mu)$都有$\sigma_f(\{0\}) = \big\lvert \int f \, d\mu \big\rvert^2$。
3. $T$是弱混合的，当且仅当对每个满足$\int f \, d\mu = 0$的$f \in L^2(\mu)$，$\sigma_f$都没有原子。
4. $T$是混合的，当且仅当对每个满足$\int f \, d\mu = 0$的$f \in L^2(\mu)$，当$n \to \infty$时都有$\hat\sigma_f(n) \to 0$。
:::

::: proof
1. 算子$V = e^{-2\pi i a} U$是压缩算子，它的不动向量是满足$Uh = e^{2\pi i a}h$的$h$。由@thm:bkh-von-neumann得$\frac1N \sum_{n<N} V^n f \to P_a f$。与$f$作内积得$\frac1N \sum_{n<N} e^{-2\pi i n a} \, \hat\sigma_f(n) \to \langle P_a f, f \rangle = \lVert P_a f \rVert^2$。由@thm:kpm-wiener可知极限为$\sigma_f(\{a\})$。
2. 若$T$是遍历的，则$P_0 f$是常数$\int f \, d\mu$。反之，设$f \in L^2(\mu)$不变，并减去一个常数，使$\int f \, d\mu = 0$。则$\lVert f \rVert^2 = \lVert P_0 f \rVert^2 = \sigma_f(\{0\}) = 0$。因此，$L^2$中的每个不变函数都是常数，由@thm:mps-ergodic-forms可知$T$是遍历的。
3. 设$T$是弱混合的，且$\int f \, d\mu = 0$。由@thm:wmx-eigenfunctions，每个$P_a f$都是常数$c$。由于$U1 = 1$，只有当$c \ne 0$时这才能成立，而且仅对$a = 0$成立。但$\langle P_0 f, 1 \rangle = \langle f, 1 \rangle = 0$，所以那里也有$c = 0$，从而$\sigma_f$无原子。现在设$T$不是弱混合的，并设$h$是一个非常值特征函数。若它的特征值不是$1$，则$h$与常数正交，且$\sigma_h$是点质量。若它的特征值是$1$，则取$h - \int h \, d\mu$。
4. 若$T$是混合的，则由@prop:wmx-dense-family得$\langle U^n f, f \rangle \to 0$。反之，设$A \in \mathcal{B}$且$f = 1_A - \mu(A)$。则对每个$A$都有$\hat\sigma_f(n) = \mu(A \cap T^{-n}A) - \mu(A)^2 \to 0$，由@prop:wmx-renyi可知$T$是混合的。
:::

第1部分与@thm:kpm-wiener给出了$\langle U^n f, f \rangle \to 0$按密度成立的第二个证明，如@eq:wmx-weak-functions中那样，只要每个特征函数都是常数且$\int f \, d\mu = 0$成立。@thm:wmx-eigenfunctions的证明用到了紧算子。这里起作用的是平均遍历定理。

::: example ex:kpm-dictionary (六个例子)
- *无理旋转。* 对$f = e_1$，测度为$\delta_\alpha$。它在$0$处没有原子。$\alpha$处的原子表明该旋转不是弱混合的。
- *倍增映射、双侧伯努利移位和猫映射。* 由@ex:kpm-first-measures，对某些函数$f$有$\sigma_f = m$。@sec:kpm-lebesgue对每个满足$\int f \, d\mu = 0$的$f$，都找出了密度。
- *马尔可夫移位。* @ex:kpm-markov的测度具有密度，且移位是混合的。
- *Chacon映射。* 它是弱混合的，但不是混合的（@thm:wmx-chacon）。对塔$1$的第$A$层和$f = 1_A - m(A)$，测度$\sigma_f$没有原子。但该定理的证明给出：对所有满足$n \ge 1$的高度$h_n$，都有$\hat\sigma_f(h_n) \ge \frac{2}{27} - \frac{4}{81} = \frac{2}{81}$，因此它的系数不趋于$0$。
:::

若$\sigma_f$具有密度，则$\hat\sigma_f(n) \to 0$（@exr:kpm-riemann-lebesgue）。所以，一个系统是混合的，当且仅当对每个积分为$0$的$f$，$\sigma_f$都具有密度。对一般的酉算子，逆命题不成立（@exr:kpm-wiener-wintner）。

::: check chk:kpm-dictionary
1. 若$\mathbb{T}$上的测度对所有$n$都有$\lvert \hat\sigma(n) \rvert = 1$，你能对它说什么？
2. 设$T$是平移$\frac14$的旋转，且$f = 1_{[0, 1/4)}$。求$\sigma_f(\{0\})$。它等于$\big( \int f \, dm \big)^2$吗？
3. 为什么@prop:kpm-dictionary的第二部分需要全部的$f$，而不是仅需其中一项？
:::
