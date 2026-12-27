---
title: 练习
---

::: exercise exr:psum-exp {level=1}
设$f(x) = e^{-|x|}$。证明：当$0 \le x \le 1$时，$f_{\mathrm{per}}(x) = \frac{\cosh(x - 1/2)}{\sinh(1/2)}$成立（对两个等比级数求和）。由此公式计算$c_k(f_{\mathrm{per}})$，并与@prop:psum-periodization-coefficients比较。
:::

::: exercise exr:psum-dual-lattice {level=1}
设$L$是$\mathbb{R}^2$中由$(1, 0)$和$(\frac12, 1)$张成的格。

1. 求 $\operatorname{vol}(L)$，并找出 $L^*$ 的一组基。检验基向量之间的四个点积。
2. 证明$L^*$是$L$旋转$90^\circ$得到的。@thm:psum-lattice对$f(x) = e^{-\pi t|x|^2}$说了什么？
:::

::: exercise exr:psum-nyquist {level=1}
求$\cos(200\pi t) + \sin(300\pi t)$的奈奎斯特速率（以秒为单位的$t$）。该信号每秒采样$250$次。找出一个频率的模长不超过$125$的波之和，使其样本相同。
:::

::: exercise exr:psum-coth-a {level=2}
设 $a > 0$。

1. 证明 $\sum_{n \in \mathbb{Z}} \frac{1}{a^2 + n^2} = \frac{\pi}{a} \coth \pi a$。
2. 减去项$n = 0$，令$a \to 0$，推得$\sum_{n \ge 1} \frac{1}{n^2} = \frac{\pi^2}{6}$。
:::

::: exercise exr:psum-zeta-four {level=2}
设$g = \Lambda * \Lambda$，其中$\Lambda$是三角形，于是$\hat g(\xi) = \operatorname{sinc}(\xi)^4$。对$f(x) = 2g(2x)$应用泊松求和公式，利用$g(0) = \frac23$，求出$\sum_{k \ge 1} \frac{1}{k^4}$。
:::

::: exercise exr:psum-fejer {level=2}
设$N \ge 1$为整数，且$f(x) = N \operatorname{sinc}(Nx)^2$。证明$f_{\mathrm{per}}(x)$是费耶核$\sum_{|k| < N} \big( 1 - \frac{|k|}{N} \big) e^{2\pi i k x}$。由情形$N = 1$推出：当$x \notin \mathbb{Z}$时，$\sum_{n \in \mathbb{Z}} \frac{1}{(x + n)^2} = \frac{\pi^2}{\sin^2 \pi x}$成立，并求出$\sum_{n \in \mathbb{Z}} \frac{1}{(2n + 1)^2}$。
:::

::: exercise exr:psum-heat-small {level=2}
1. 证明 $H_t(\pi) = 2\sqrt{\pi/t} \, \sum_{k \ge 0} e^{-(2k+1)^2 \pi^2/(4t)}$，并计算 $H_{0.1}(\pi)$，保留三位有效数字。
2. 证明 $0 < H_t(\theta) - \sqrt{\pi/t} \; e^{-\theta^2/(4t)} \le H_t(\pi)$ 对于 $|\theta| \le \pi$。
3. 一台拥有十六位数字精度（16 位）的计算机对$H_{0.1}(\pi)$的傅里叶级数求和。它能达到多少位正确的数字？
:::

::: exercise exr:psum-gauss-small {level=2}
手算求$G(3)$。对于$p = 7$，令$\eta = \zeta + \zeta^2 + \zeta^4$等于$\zeta = e^{2\pi i/7}$。求$\eta + \overline\eta$和$\eta\overline\eta$，确定$\operatorname{Im} \eta$的符号，并求$G(7)$。将两者与@prop:psum-gauss-sum比较。
:::

::: exercise exr:psum-sine-own {level=2}
设 $f(x) = A \sin(2\pi\nu x + \varphi)$ 与 $\nu > 0$，在点 $\frac nW$ 处取样。

1. 求$W = \nu$情形下的样本，即该波本身的频率。它们说明了什么？
2. 找出$W = 2\nu$的样本，给出两个频率为$\nu$但样本相同的不同波形。
3. 设$W > 2\nu$。证明$f(0)$和$f(\frac1W)$确定$A \sin\varphi$和$A \cos\varphi$，从而确定该波。
:::

::: exercise exr:psum-poisson-variation {level=3}
设$f$在$\mathbb{R}$上连续可微，且满足$f, f' \in L^1(\mathbb{R})$。对$\hat f$无任何假设。

1. 证明 $|f(x)| \le \int_n^{n+1} (|f| + |f'|)$ 对于 $n \le x \le n + 1$。推得 $\sum_n f(x + n)$ 在 $[0, 1]$ 上绝对且一致收敛。
2. 证明 $|f_{\mathrm{per}}(b) - f_{\mathrm{per}}(a)| \le \int_a^b \sum_n |f'(x + n)| \, dx$，因此 $f_{\mathrm{per}}$在 $[0, 1]$上具有有界变差。
3. 得出 $\sum_n f(n) = \lim_{K \to \infty} \sum_{|k| \le K} \hat f(k)$。
:::

::: exercise exr:psum-theta-hermite {level=3}
1. 设 $f \in \mathcal{S}(\mathbb{R})$，并设 $\hat f = \lambda f$ 和 $\lambda \ne 1$。证明 $\sum_n f(n) = 0$。
2. 由@exr:ftr-derivative-gaussian可知，$h(x) = (x^2 - \frac{1}{4\pi}) e^{-\pi x^2}$有$\hat h = -h$。推得$\vartheta'(1) = -\frac14 \vartheta(1)$。
3. 证明$\varphi(u) = e^{u/2} \vartheta(e^{2u})$是$u \in \mathbb{R}$的偶函数，并从$\varphi'(0) = 0$再次证明第2部分。
:::

::: exercise exr:psum-lattice-theta {level=3}
对于格点$L$在$\mathbb{R}^n$和$\operatorname{Re} z > 0$中，设$\vartheta_L(z) = \sum_{v \in L} e^{-\pi z|v|^2}$。

1. 证明：当$t > 0$时，$\vartheta_{L^*}(\frac1t) = \operatorname{vol}(L) \, t^{n/2} \, \vartheta_L(t)$。由此推出：当$t \to 0$时，$t^{n/2} \vartheta_L(t) \to \frac{1}{\operatorname{vol}(L)}$。
2. 设 $L^* = L$，且对每一个 $v \in L$，$|v|^2$为一个偶整数。证明 $\vartheta_L(\frac{1}{z + i}) = (\sqrt{z + i})^n \, \vartheta_L(z)$。
3. 映射$z \mapsto \frac{1}{z + i}$三次应用后得到恒等变换，且它保持$e^{-\pi i/6}$不变。由第2部分推知，$n$是$8$的倍数。
:::

::: exercise exr:psum-oversampling {level=3}
设$f$连续且带限于$[-\frac12, \frac12]$，且设$W > 1$。设$\hat\kappa$在$[-\frac12, \frac12]$上为$1$，在$|\xi| \ge W - \frac12$处为$0$，其余部分线性插值。

1. 证明$\kappa(x) = W \operatorname{sinc}(Wx) \operatorname{sinc}((W - 1)x)$，通过将$\hat\kappa$表示为两个矩形函数的卷积。
2. 证明$f(x) = \frac1W \sum_n f(\frac nW) \, \kappa(x - \frac nW)$，且该级数绝对收敛。
3. 对固定的$x$，将有限和$|n| \le N$与@eq:psum-sampling相比。证明误差为$O(N^{-3/2})$，而@eq:psum-sampling的论证只给出$O(N^{-1/2})$。
:::

::: exercise exr:psum-zeta-general {level=3}
设$f \in \mathcal{S}(\mathbb{R})$为偶函数，并设$M_f(s) = \int_0^\infty f(t) t^{s-1} \, dt$，其中$\operatorname{Re} s > 0$。

1. 对于$\operatorname{Re} s > 1$证明$\zeta(s) M_f(s) = \int_0^\infty \sum_{n \ge 1} f(nt) \, t^{s-1} \, dt$。
2. 将$\sum_n f(nt) = \frac1t \sum_k \hat f(\frac kt)$应用于$(0, 1)$以证明
$$ \zeta(s) M_f(s) = \int_1^\infty \sum_{n \ge 1} \big( f(nt) t^{s-1} + \hat f(nt) t^{-s} \big) \, dt + \frac{\hat f(0)}{2(s - 1)} - \frac{f(0)}{2s} . $$
3. 推导出 $\zeta(s) M_f(s) = \zeta(1 - s) M_{\hat f}(1 - s)$ 对于 $0 < \operatorname{Re} s < 1$。$f(x) = e^{-\pi x^2}$给出什么？
:::

::: exercise exr:psum-shannon {level=4 source=shannon1949b}
香农定理1指出，一个时间函数，若其频率不超过$F$周/秒，则由相隔$\frac{1}{2F}$秒的各点处的函数值唯一确定。

1. 由@thm:psum-sampling推导出该结果。说明香农论证所涵盖的函数类型，并指出其中使用了$\hat f$在带宽外为零这一性质。
2. 仅当$\frac{n}{2F}$中满足$1 \le n \le 2FT$的样本不同于$0$时，这些样本才不为零，其中$2FT$为整数。证明这些函数构成一个维数为$2FT$的空间，且$\int |f|^2$等于$\frac{1}{2F}$乘以样本向量到$0$的距离的平方。
3. 香农补充说，$f$和$f'$在其他每个采样点处的值就足够了，但未给出证明。证明这一点。
:::

::: exercise exr:psum-jacobi {level=4 source=jacobi1829}
雅可比理论使用三个theta级数。对于$t > 0$，令$\vartheta_3 = \vartheta$、$\vartheta_2(t) = \sum_n e^{-\pi (n + 1/2)^2 t}$和$\vartheta_4(t) = \sum_n (-1)^n e^{-\pi n^2 t}$。

1. 证明 $\vartheta_4(\frac1t) = \sqrt t \, \vartheta_2(t)$。
2. 按$m + n$的奇偶性，对$\vartheta_3(t)^2$和$\vartheta_4(t)^2$中的$(m, n)$进行分类。证明$\vartheta_3(t)^2 + \vartheta_4(t)^2 = 2\vartheta_3(2t)^2$和$\vartheta_3(t)^2 - \vartheta_4(t)^2 = 2\vartheta_2(2t)^2$。用同样的方法证明$\vartheta_2(t)^2 = 2\vartheta_2(2t) \vartheta_3(2t)$。
3. 推导雅可比恒等式 $\vartheta_3^4 = \vartheta_2^4 + \vartheta_4^4$。
:::

::: exercise exr:psum-theta-compute {level=2 compute=true}
编写一个程序，用其级数中$|n| \le N$的项计算$\vartheta(t)$，并用$|n| \le N'$的项计算$t^{-1/2} \vartheta(\frac1t)$。对于$t = 0.01$、$0.1$和$1$，找出使误差低于$5 \cdot 10^{-10}$的最小$N$和$N'$。在$t = 0.01$处，打印两个和所给出的$\vartheta(t)$和$\sqrt t \, \vartheta(t)$。
:::

::: exercise exr:psum-lean {level=2 lean=true}
Mathlib 将 theta 函数的变换律记为 `Real.tsum_exp_neg_mul_int_sq`：对于`0 < a`，它把`Real.exp (-π * a * n ^ 2)`在整数上的和写成`1 / a ^ (1 / 2 : ℝ)`乘以`Real.exp (-π / a * n ^ 2)`的和。在 Lean 中陈述并证明形式$\sqrt a \, \sum_n e^{-\pi a n^2} = \sum_n e^{-\pi n^2/a}$，其中`√a`。
:::

## 谈谈它

- $\mathbb{Z}$中的点无法区分频率为$k$的波与常数。向同学解释，仅凭这一点，就能理解泊松求和公式、梯形法则和频率折叠。
- 在一部电影中，汽车的轮子看起来似乎在倒转。可以用@cor:psum-aliasing来解释这一现象。
- 项目：记录或计算一个已知最高频率的信号。以高于和低于其奈奎斯特速率对其进行采样，利用@alg:psum-sampling重建该信号，并展示结果。
