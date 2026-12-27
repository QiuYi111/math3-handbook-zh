---
title: 答案与解法
---

## 自我检测

::: answer chk:tfrq-opening
1. 对于$r(t) = f(-t)$，有$\hat r(\xi) = \hat f(-\xi)$。因此只有当$|\hat f(-\xi)| = |\hat f(\xi)|$时模才相等。这对实$f$成立，但对所有复$f$不成立。
2. 第二个信号的变换是第一个信号变换的$(-1)^k$倍，所以两者的模相等。
3. $\frac{1}{\sqrt{4000}} = 0.0158$秒，约$16$毫秒。
:::

::: answer chk:tfrq-stft
1. $\lVert f \rVert^2 \lVert g \rVert^2 = 4$.
2. 两个正交的，带有$\langle g, h \rangle = 0$，例如一个偶窗和一个奇窗。
3. $\frac{1}{4\pi \cdot 0.005} = 15.9$ 赫兹
:::

::: answer chk:tfrq-discrete
1. $8$个片段，每个有$4$个数，共$32$个数。
2. 是，取$C = 1$。但这些片段不重叠，所以表格一变，片段边界处就会出现跳跃。
3. $\Phi(-x) = -\Phi x$与$\Phi x$有相同的模。
:::

::: answer chk:tfrq-frames
1. 是。平方和为$2x^2 + y^2$，所以最好的界是$1$和$2$，且帧不是紧的。
2. $\tilde\varphi_n = \frac12 \varphi_n$.
3. 因数是$\frac{11 - 9}{11 + 9} = \frac{1}{10}$，所以需要$6$步。
:::

::: answer chk:tfrq-gabor
1. 三个平移窗口在每一处都重叠，所以$G = 3$。这是紧帧，紧界为$A = \frac3b$。
2. $200$个时刻和$2$个频率，所以约为$400$。这里$ab = \frac12$，方框的面积为$200$。
3. 高斯函数在任何有界区间之外都不为$0$。
:::

::: answer chk:tfrq-balian-low
1. $\frac{100}{\pi^2} = 10.13$，因为 $\sin 200\pi = 0$。
2. 此时$ab = \frac12$，该系是紧帧，但不是正交归一基。
3. 在$\langle u, v \rangle$的帕塞瓦尔恒等式中。
:::

::: answer chk:tfrq-mdct
1. $w[0] = w[1]$ 和 $2w[0]^2 = 1$，所以 $w[0] = \pm\frac{1}{\sqrt2}$。
2. $(M + 1) N$。多出的$N$来自两端。
3. 损失的能量是 $478 - 7.072^2 - 20.038^2 = 26.5$，因此范数是 $5.14$。
:::

::: answer chk:tfrq-chirp
1. $f = \frac12 \cos(2\pi \cdot 105 t) + \frac12 \cos(2\pi \cdot 95 t)$，所以$f_+ = \cos(10\pi t) \, e^{200\pi i t}$。在$\cos(10\pi t) \ne 0$的地方，瞬时频率为$100$赫兹。
2. 对于高斯窗，$\sigma = \frac{1}{\sqrt{400\pi}} = 28.2$毫秒。
3. 对于$u$，积分中的乘积是$e^{2\pi i \xi_0 s}$乘以$f$在$x - x_0$处的乘积。这一因子把$\xi$移到$\xi - \xi_0$。
:::

## 解法

::: solution exr:tfrq-count
第$m$段结束于样本$64m + 255$，而这个样本号不能超过$7999$。因此$m \le 121$，共有$122$段。频率间隔为$\frac{8000}{256} = 31.25$赫兹。
:::

::: solution exr:tfrq-tone-window
这里 d = $d = 10$赫兹，所以@eq:tfrq-tones要求$\sigma > \frac{1}{20\pi} = 15.9$毫秒。在这一极限下，频率的展宽为$\frac{1}{4\pi\sigma} = 5$赫兹，是音调间距的一半。这个方框的半边长是$15.9$毫秒和$5$赫兹。
:::

::: solution exr:tfrq-mercedes
$f = (x, y)$的系数是$x$和$-\frac x2 \pm \frac{\sqrt3}{2} y$。后两个的平方和为$\frac{x^2}{2} + \frac{3y^2}{2}$，所以三个加起来是$\frac32 (x^2 + y^2)$。对$f = (2, 1)$，系数是$2$和$-1 \pm \frac{\sqrt3}{2}$，由@eq:tfrq-tight
$$ (2, 1) = \frac43 \varphi_1 + \frac{\sqrt3 - 2}{3} \varphi_2 - \frac{\sqrt3 + 2}{3} \varphi_3 . $$
查验：第一个是$\frac43 + \frac{2}{3} = 2$，第二个是$\frac{\sqrt3}{2} \cdot \frac{2\sqrt3}{3} = 1$。
:::

::: solution exr:tfrq-overlap-add
逆离散变换给出$x_m[j] = x[j + mH] \, w[j]$（$0 \le j < N$≤ j < N），而对其他$j$两边都是$0$。取$j = n - mH$，
$$ \sum_{m} v[n - mH] \, x_m[n - mH] = \sum_{m} v[n - mH] \, w[n - mH] \, x[n] = C \, x[n] . $$
对于$H > N$某些$n$并不落在任何一块中。那么和@eq:tfrq-cola就在$0$那里，因此包含$C \ne 0$的条件已经迫使$H \le N$。
:::

::: solution exr:tfrq-hann-third
在每个位置，三个窗重叠，夹角为$\alpha_j = \theta + \frac{2\pi j}{3}$、$j = 0, 1, 2$。$\cos \alpha_j$与$\cos 2\alpha_j$之和为$0$，因为$e^{2\pi i j/3}$与$e^{4\pi i j/3}$相加等于$0$。所以窗之和为$3 \cdot \frac12 = \frac32$，由@eq:tfrq-hann-square可知，平方和为$3 \cdot \frac38 = \frac98$。对于$H = \frac N2$，夹角为$\theta$和$\theta + \pi$。窗之和仍保持不变，等于$1$，但$\cos 2\alpha_j$这些项不抵消，平方和为$\frac34 + \frac14 \cos 2\theta$。
:::

::: solution exr:tfrq-three-vectors
平方和为$x^2 + (x + y)^2 + (x - y)^2 = 3x^2 + 2y^2$。因此$\Phi^* \Phi$是对角矩阵，对角元为$3$和$2$。最优界是$2$和$3$，对偶框架为$(\frac13, 0)$、$(\frac13, \frac12)$、$(\frac13, -\frac12)$。
:::

::: solution exr:tfrq-triangle-window
支撑的长度为$2 = \frac1b$。当$0 \le t \le 1$时，窗在$0$和$1$处非零，因此$G(t) = (1 - t)^2 + t^2$，并以周期$1$延拓。它介于$\frac12$（在$t = \frac12$处）与$1$之间。所以最优界是$A = \frac{1}{2b} = 1$和$B = \frac1b = 2$。对偶窗为$\tilde g = \frac{g}{2G}$，即当$|t| \le 1$时等于$\frac{1 - |t|}{2(1 - |t|)^2 + 2t^2}$。
:::

::: solution exr:tfrq-density
由托内利定理，$\int_0^a G(t) \, dt = \sum_n \int_0^a |g(t - na)|^2 \, dt = \lVert g \rVert^2$。该定理给出$bA \le G \le bB$几乎处处成立，在$[0, a]$上积分得$abA \le \lVert g \rVert^2 \le abB$。对于标准正交基，$A = B = 1$且$\lVert g \rVert = 1$，因此$ab = 1$。
:::

::: solution exr:tfrq-envelope
有$\hat f(\xi) = \frac12 \hat u(\xi - \nu) + \frac12 \hat u(\xi + \nu)$。当$\xi > 0$时，第二项为$0$，因为$\xi + \nu > \nu$。当$\xi < 0$时，第一项为$0$。因此，$f_+$的变换（当$\xi > 0$时等于$2\hat f(\xi)$，当$\xi < 0$时等于$0$）几乎处处等于$\hat u(\xi - \nu)$。这是$u(t) e^{2\pi i \nu t}$的变换。由于$u$是实的且光滑，@eq:tfrq-instantaneous在$u(t) \ne 0$的地方给出$\nu_f(t) = \nu$。
:::

::: solution exr:tfrq-sine-window
取$\alpha_n = \frac{\pi(n + 1/2)}{2N}$，有$\alpha_{2N-1-n} = \pi - \alpha_n$，所以$w[2N - 1 - n] = w[n]$。又$\alpha_{n+N} = \alpha_n + \frac\pi2$，所以$w[n + N] = \cos \alpha_n$，平方加起来为$1$。

一般情况下，对$0 \le n < N$取$w[n] = \sin \beta[n]$，并按对称性延拓。于是$w[n + N] = w[N - 1 - n] = \sin \beta[N - 1 - n]$。由关于$\beta$的条件，它等于$\cos \beta[n]$，平方加起来为$1$。$\beta[n] = \alpha_n$这些数是正弦窗。
:::

::: solution exr:tfrq-frame-algorithm
设$T = \Phi^* \Phi$，$R = I - \frac{2}{A + B} T$，$\rho = \frac{B - A}{B + A}$。因为$h = Tu$，一步得到$u - u_{k+1} = u - u_k - \frac{2}{A + B} T(u - u_k) = R (u - u_k)$。由@eq:tfrq-frame，$\langle f, Rf \rangle$介于$(1 - \frac{2B}{A + B}) \lVert f \rVert^2 = -\rho \lVert f \rVert^2$与$\rho \lVert f \rVert^2$之间。算子$R$是自伴的，所以由@prop:sptr-numerical-norm得$\lVert R \rVert \le \rho$。取$u_0 = 0$得$\lVert u - u_K \rVert = \lVert R^K u \rVert \le \rho^K \lVert u \rVert$。对满足$A = B$的紧框架，有$\rho = 0$，且一步就精确。如果对所有$h$一步都精确，那么$R = 0$，所以$T = \frac{A + B}{2} I$，框架是紧的。
:::

::: solution exr:tfrq-chirp
由@eq:tfrq-chirp-stft，取$\eta = \xi - cx$，当$k(s) = e^{-\pi z s^2}$时$|V_{g_\sigma} f| = (2\pi\sigma^2)^{-1/4} |\hat k(\eta)|$，且$z = \frac{1}{4\pi\sigma^2} - ic$。由@exr:tdis-chirp得$\hat k(\eta) = z^{-1/2} e^{-\pi \eta^2/z}$，所以$|\hat k(\eta)|^2$是$e^{-2\pi \eta^2 \operatorname{Re}(1/z)}$的倍数。取$p = \frac{1}{4\pi\sigma^2}$得$\operatorname{Re} \frac1z = \frac{p}{p^2 + c^2}$。这是方差的一种常见形态
$$ \frac{1}{4\pi \operatorname{Re}(1/z)} = \frac{p}{4\pi} + \frac{c^2}{4\pi p} = \frac{1}{16\pi^2\sigma^2} + c^2 \sigma^2 . $$
由普朗歇尔定理，它在$\eta$上的积分等于$\int |g_\sigma|^2 = 1$，所以它就是密度。

固定$\xi$时，变量$\eta = \xi - cx$关于$x$的斜率是$-c$。所以$x$中的标准差等于脊[ridge]的标准差除以$|c|$，即$\frac{1}{16\pi^2 c^2 \sigma^2} + \sigma^2$的平方根。在同一个$\sigma^2 = \frac{1}{4\pi|c|}$处最小，其值为$\frac{1}{\sqrt{2\pi|c|}}$。
:::

::: solution exr:tfrq-marginals
固定$x$。函数$k(s) = f(x + \frac s2) \overline{f(x - \frac s2)}$属于$\mathcal{S}(\mathbb{R})$，且$W_f(x, \cdot) = \hat k$。由反演定理（@thm:ftr-inversion），$\int \hat k(\eta) \, d\eta = k(0) = |f(x)|^2$。

对于第二个边缘分布，在关于$y$和$s$的二重积分中作代换$u = y + \frac s2$、$v = y - \frac s2$。行列式的绝对值为$1$，且$s = u - v$。$|f(u)| |f(v)|$的积分有限，所以由富比尼定理
$$ \int_{\mathbb{R}} W_f(y, \xi) \, dy = \iint f(u) \, \overline{f(v)} \, e^{-2\pi i (u - v) \xi} \, du \, dv = \hat f(\xi) \, \overline{\hat f(\xi)} . $$
对第一边缘分布关于$x$积分，得$\lVert f \rVert^2$。
:::

::: solution exr:tfrq-unit-tight
设$e_1, \dots, e_d$为标准基。对每个$e_i$，框架公式给出$Ad = \sum_i \sum_j |\langle \varphi_j, e_i \rangle|^2 = \sum_j \lVert \varphi_j \rVert^2 = n$。对$f = \varphi_i$，它给出$\sum_j |\langle \varphi_j, \varphi_i \rangle|^2 = \frac nd$，对$i$求和得$\frac{n^2}{d}$。

一般地，设$T = \Phi^* \Phi$的特征值为$\lambda_1, \dots, \lambda_d \ge 0$。那么$\sum_i \lambda_i = \operatorname{tr} T = \operatorname{tr} \Phi\Phi^* = n$，且$\sum_{i, j} |\langle \varphi_i, \varphi_j \rangle|^2 = \operatorname{tr} (\Phi\Phi^*)^2 = \operatorname{tr} T^2 = \sum_i \lambda_i^2$。由柯西-施瓦茨不等式，它至少为$\frac1d \big( \sum_i \lambda_i \big)^2 = \frac{n^2}{d}$。当所有$\lambda_i$都相等时取等号，也就是紧框架的情形。
:::

::: hint exr:tfrq-painless-report
取$g(t) = \sin \big( \frac\pi2 \nu(\frac t\lambda) \big)$用于$t \le a$，$g(t) = \cos \big( \frac\pi2 \nu(\frac{t - a}{\lambda}) \big)$用于$t \ge a$。因为$\lambda \le a$，在每个位置最多有两个平移后的窗重叠，而在重叠处，平方函数是同一角度的$\sin^2$和$\cos^2$。所以$G = 1$且$A = \frac1b$。在$t = \lambda$附近和在$t = a$附近，窗是常数，因为$\nu$是常数，所以各部分光滑衔接。当$ab \to 1$时，$\lambda \to 0$，两侧变陡，窗趋于矩形。
:::

::: hint exr:tfrq-hudson
1. 对这个$g$，函数$W_g$处处为正。如果$W_f \ge 0$且$W_f$不是几乎处处等于$0$，那么@eq:tfrq-smoothing的右边为正。
2. 配方得$V_g f(x, \xi) = e^{-\pi x^2} F(x - i\xi)$。由柯西-施瓦茨不等式，得到$|F(z)| \le C e^{\pi (\operatorname{Re} z)^2}$，所以阶至多为$2$。
3. 一个没有零点且阶至多为$2$的整函数是$e^q$，其中多项式$q$的次数至多为$2$。在虚轴上，$F(-i\xi)$是$f(t) e^{-\pi t^2}$的变换，所以当$|\xi| \to \infty$时它趋于$0$。因此$q(-i\xi)$有一个实部为负的二次部分。逆变换表明$f(t) e^{-\pi t^2}$是高斯函数，而$f \in L^2(\mathbb{R})$给出$\operatorname{Re} \alpha > 0$。
:::

::: solution exr:tfrq-compute
结果取决于随机数。使用生成器$s \leftarrow 1664525 s + 1013904223 \bmod 2^{32}$、数值$\frac{s}{2^{31}} - 1$和种子$1, \dots, 10$，包`timefreq`的测试给出
$$ 0.0062, \ 0.1357, \ 0.1831, \ 0.0014, \ 0.1600, \ 0.2531, \ 0.1978, \ 0.2511, \ 0.2336, \ 0.0017 . $$
种子为$1$、$4$和$10$的运行趋近于$\pm x$，其余七次运行停在错误的记录处。所有运行中误差从不上升。
:::

::: solution exr:tfrq-lean
$\sqrt3$的平方是$3$，其余部分是一个多项式恒等式。

```lean
import Mathlib.Analysis.Real.Sqrt
import Mathlib.Tactic.LinearCombination

example (x y : ℝ) :
    x ^ 2 + (-x / 2 + √3 / 2 * y) ^ 2 + (-x / 2 - √3 / 2 * y) ^ 2
      = 3 / 2 * (x ^ 2 + y ^ 2) := by
  have h : √3 ^ 2 = (3 : ℝ) := Real.sq_sqrt (by norm_num)
  linear_combination y ^ 2 / 2 * h
```
:::
