---
title: 答案与解法
---

## 自我检测

::: answer chk:psum-examples
1. $\hat f(\xi) = \frac{4\pi}{4\pi^2 + 4\pi^2 \xi^2} = \frac{1}{\pi(1 + \xi^2)}$。两个和分别是$\sum_n e^{-2\pi|n|} = \coth \pi$和$\sum_k \frac{1}{\pi(1 + k^2)}$，第一个例子把两边互换了。
2. 两者都是 $\sum_n e^{-\pi n^2} = 1 + 2e^{-\pi} + 2e^{-4\pi} + \cdots = 1.086435$。
3. 只有$n = 0$落在区间内，所以第一个和是$1$。由@ex:ftr-four，当$k \ne 0$且$\hat f(0) = 1$时，$\hat f(k) = \frac{\sin \pi k}{\pi k} = 0$。第二个和也是$1$。
:::

::: answer chk:psum-periodization
1. 在$[0, \frac12)$上$f_{\mathrm{per}} = 3$，从$n = 0, 1, 2$可得；在$[\frac12, 1)$上$f_{\mathrm{per}} = 2$。平均值为$\frac52 = \int f = \hat f(0)$。
2. 由@prop:ftr-rules，$c_k(g_{\mathrm{per}}) = \hat g(k) = e^{-2\pi i k h} \hat f(k)$。
3. 右边是$\frac{1 - r}{1 + r}$$r = e^{-2\pi y} \to 0$，所以极限是$1$。核函数$q_y$的积分为$1$，并且越来越平坦，所以它在点$\frac12 + n$处的值之和几乎等于它的积分。
:::

::: answer chk:psum-formula
1. $L^* = \frac12 \mathbb{Z}$和$\operatorname{vol}(L) = 2$，所以$\sum_n e^{-4\pi n^2} = \frac12 \sum_k e^{-\pi k^2/4}$。两者都是$1.00001$。
2. $\sum_n f(n + \frac12) = \sum_k (-1)^k \hat f(k)$.
3. 对每个$x$，右边都是$1$。当$x$不是整数时，左边是$1$；当它是整数时，左边是$0$。所以该公式恰好当$x \notin \mathbb{Z}$时成立。
:::

::: answer chk:psum-theta
1. $\vartheta(4) = 1 + 2e^{-4\pi} = 1.000007$，且$\vartheta(\frac14) = \sqrt4 \, \vartheta(4) = 2.000014$。
2. 取$f(x) = t^{-1/2} e^{-\pi x^2/t}$和$\hat f(\xi) = e^{-\pi t\xi^2}$，以及$x = \frac12$。
3. 平移$2i$会使第$n$项乘以$e^{-2\pi i n^2} = 1$。
:::

::: answer chk:psum-zeta
1. 该因子是$\frac{(1 + i) \cdot 2}{2}$，所以$G(8) = (1 + i)\sqrt8 = 2\sqrt2 \, (1 + i)$。模$8$的平方剩余是$0, 1, 4, 1, 0, 1, 4, 1$，而$2 + 4e^{\pi i/4} + 2e^{\pi i} = 4e^{\pi i/4}$是同一个数。
2. $\vartheta(t)^2 = t^{-1} \vartheta(\frac1t)^2$，所以幂是$t^{-1}$。
3. $|G(N)|^2 = \frac{2 \, |1 + i^{-N}|^2}{4} N$，且$|1 + i^{-N}|^2$在$N$为$1, 0, 3, 2$模$4$时等于$2, 4, 2, 0$。
:::

::: answer chk:psum-sampling
1. 这里 $\frac W2 = 3400$，所以每秒 $W = 6800$ 个样本。
2. $7 - 10 = -3$，因此频率$-3$。
3. 变换是三角形$\Lambda$，它恰好对应于$0$的$|\xi| \ge 1$。因此奈奎斯特速率是$2$。通过$W = 2$，采样值变为$\operatorname{sinc}(\frac n2)^2$，并且$\int \operatorname{sinc}^4 = \frac12 \sum_n \operatorname{sinc}(\frac n2)^4 = \int \Lambda^2 = \frac23$。和$\frac43$的值也出现在@exr:psum-zeta-four中。
:::

::: answer chk:psum-link-c1
1. $c_5 = c_{-5} = \frac12$. 由于 $5 = 1 + 4$ 和 $-5 = -1 - 4$，$\tilde c_1 = \tilde c_{-1} = \frac12$ 以及 $p(x) = \cos x$。
2. 左边是$a(0) + a(2) = 1 + 3 = 4$。右边是$\hat a(0) = 10$和$\hat a(2) = 1 - 2 + 3 - 4 = -2$，以及$\frac12 (10 - 2) = 4$。
:::

## 解法

::: solution exr:psum-exp
对于$0 \le x \le 1$，项$n \ge 0$相加之和为$\frac{e^{-x}}{1 - e^{-1}}$，项$n \le -1$为$e^{x - |n|}$，其和为$\frac{e^{x-1}}{1 - e^{-1}}$。将分子和分母同乘以$e^{1/2}$：总和为$\frac{e^{1/2 - x} + e^{x - 1/2}}{e^{1/2} - e^{-1/2}} = \frac{\cosh(x - 1/2)}{\sinh(1/2)}$。接着看$\int_0^1 e^{-x} e^{-2\pi i k x} \, dx = \frac{1 - e^{-1}}{1 + 2\pi i k}$和$\int_0^1 e^{x-1} e^{-2\pi i k x} \, dx = \frac{1 - e^{-1}}{1 - 2\pi i k}$。所以$c_k(f_{\mathrm{per}}) = \frac{1}{1 + 2\pi i k} + \frac{1}{1 - 2\pi i k} = \frac{2}{1 + 4\pi^2 k^2}$，由@ex:ftr-four可知它等于$\hat f(k)$。
:::

::: solution exr:psum-dual-lattice
1. $\operatorname{vol}(L) = |1 \cdot 1 - 0 \cdot \frac12| = 1$。$L^*$的一组基$(1, -\frac12)$、$(0, 1)$的内积为$(1, 0) \cdot (1, -\frac12) = 1$、$(\frac12, 1) \cdot (1, -\frac12) = 0$、$(1, 0) \cdot (0, 1) = 0$和$(\frac12, 1) \cdot (0, 1) = 1$。
2. $(x, y) \mapsto (-y, x)$ 将 $(1, 0)$ 变为 $(0, 1)$，将 $(\frac12, 1)$ 变为 $(-1, \frac12) = -(1, -\frac12)$。因此，它将 $L$ 的一组基变为 $L^*$ 的一组基。由 @thm:ftr-gaussian、$\hat f(\xi) = \frac1t e^{-\pi|\xi|^2/t}$ 以及一次变换保持长度可知，$\sum_{v \in L} e^{-\pi t|v|^2} = \frac1t \sum_{v \in L} e^{-\pi|v|^2/t}$。
:::

::: solution exr:psum-nyquist
频率是$100$和$150$赫兹，因此奈奎斯特速率是$300$。在每秒$250$个采样时，频率$150$会折叠到$150 - 250 = -100$：在$t = \frac{n}{250}$时，$\sin(300\pi t) = \sin(300\pi t - 2\pi n) = \sin(-200\pi t)$。所以$\cos(200\pi t) - \sin(200\pi t)$具有相同的采样点。信号的两个波形再也无法区分。
:::

::: solution exr:psum-coth-a
1. $f(x) = \frac{1}{a^2 + x^2} = \frac{1}{a^2} \cdot \frac{1}{1 + (x/a)^2}$由@prop:ftr-rules得知$\hat f(\xi) = \frac\pi a e^{-2\pi a|\xi|}$。两个函数都满足@eq:psum-decay。$\hat f(k)$的和为$\frac\pi a \cdot \frac{1 + e^{-2\pi a}}{1 - e^{-2\pi a}} = \frac\pi a \coth \pi a$。
2. $2 \sum_{n \ge 1} \frac{1}{a^2 + n^2} = \frac\pi a \coth \pi a - \frac{1}{a^2}$。由 $\coth y = \frac1y + \frac y3 + O(y^3)$，右边为 $\frac{\pi^2}{3} + O(a^2)$。当 $a$ 减小到 $0$ 时，左边递增到 $2 \sum \frac{1}{n^2}$。所以 $\sum \frac{1}{n^2} = \frac{\pi^2}{6}$。
:::

::: solution exr:psum-zeta-four
$g$在$(-2, 2)$之外为$0$，所以$\sum_n f(n) = 2 \sum_n g(2n) = 2g(0) = \frac43$，其中$g(0) = \int \Lambda^2 = \frac23$。由@prop:ftr-rules得$\hat f(\xi) = \hat g(\frac\xi2) = \operatorname{sinc}(\frac\xi2)^4$。因此$f$满足@eq:psum-decay。在$k = 0$处它为$1$，在另一个偶数$k$处为$0$，在奇数$k$处为$\frac{16}{\pi^4 k^4}$。该公式给出$\frac43 = 1 + \frac{32}{\pi^4} \sum_{k \text{ odd}, \, k > 0} \frac{1}{k^4}$，所以关于奇数$k$的和为$\frac{\pi^4}{96}$。偶数$k$贡献整个和的$\frac{1}{16}$。因此$\sum \frac{1}{k^4} = \frac{16}{15} \cdot \frac{\pi^4}{96} = \frac{\pi^4}{90}$。
:::

::: solution exr:psum-fejer
$\operatorname{sinc}^2$的变换为$\Lambda$，因此$\hat f(\xi) = \Lambda(\frac\xi N)$。两个函数都满足@eq:psum-decay，且@eq:psum-poisson是结论。对于$N = 1$，仅剩下$k = 0$，且$\sum_n \frac{\sin^2 \pi(x + n)}{\pi^2 (x + n)^2} = 1$。此处$\sin^2 \pi(x + n) = \sin^2 \pi x$，由此得到该公式。在$x = \frac12$处它表示为$\sum_n \frac{4}{(2n + 1)^2} = \pi^2$，所以$\sum_n \frac{1}{(2n + 1)^2} = \frac{\pi^2}{4}$。
:::

::: solution exr:psum-heat-small
1. 在@eq:psum-heat中，$\theta = \pi$处的数字$\pi - 2\pi k$是$\pi$的奇数倍，每个$\pm(2k + 1)\pi$仅出现一次。对于$t = 0.1$，项$k = 0$给出$2\sqrt{10\pi} \, e^{-5\pi^2/2} = 2.16 \cdot 10^{-10}$，下一项则小$e^{-20\pi^2}$倍。
2. 差是关于$k \ne 0$的和，且为正。对于$|\theta| \le \pi$，$|\theta - 2\pi k| \ge (2|k| - 1)\pi$。所以总和至多为$2\sqrt{\pi/t} \, \sum_{k \ge 1} e^{-(2k-1)^2\pi^2/(4t)} = H_t(\pi)$。
3. $n = 0$项为$1$，因此部分和在$10^{-16}$附近产生误差。结果接近$2 \cdot 10^{-10}$，因此最多仅有六位数字是正确的。
:::

::: solution exr:psum-gauss-small
$G(3) = 1 + 2e^{2\pi i/3} = i\sqrt3$。对于$p = 7$，$\overline\eta = \zeta^6 + \zeta^5 + \zeta^3$。所以$\eta + \overline\eta = -1$，即所有幂$\zeta, \dots, \zeta^6$之和。在乘积$\eta\overline\eta$的九项中，三项为$1$，其余各项各出现$\zeta, \dots, \zeta^6$一次，所以$\eta\overline\eta = 3 - 1 = 2$。因此$\eta$是$X^2 + X + 2$的根，即$\eta = \frac{-1 \pm i\sqrt7}{2}$。现在$\operatorname{Im} \eta = \sin \frac{2\pi}{7} + \sin \frac{4\pi}{7} - \sin \frac\pi7 > 0$，因为$\sin \frac{2\pi}{7} > \sin \frac\pi7$。符号为$+$。平方$n^2$模$7$在$n = 1, \dots, 6$时为$1, 4, 2, 2, 4, 1$，所以$G(7) = 1 + 2\eta = i\sqrt7$。两者都与命题相符，因为$3$和$7$模$4$都为$3$。
:::

::: solution exr:psum-sine-own
1. $f(\frac n\nu) = A \sin(2\pi n + \varphi) = A \sin \varphi$ 对应每一个 $n$。样本显示一个常量。
2. $f(\frac{n}{2\nu}) = (-1)^n A \sin \varphi$ 中的波形与 $\varphi$ 和 $\pi - \varphi$ 具有相同的样本，除非满足 $\cos \varphi = 0$，否则它们是不同的。对于 $\varphi = 0$，所有样本都是 $0$。
3. $f(0) = A \sin \varphi$，以及 $f(\frac1W) = A \cos \varphi \, \sin \frac{2\pi\nu}{W} + A \sin \varphi \, \cos \frac{2\pi\nu}{W}$。由于 $0 < \frac{2\pi\nu}{W} < \pi$，因子 $\sin \frac{2\pi\nu}{W}$不是 $0$，我们可以解出 $A \cos \varphi$。然后 $f(x) = A \cos \varphi \, \sin 2\pi\nu x + A \sin \varphi \, \cos 2\pi\nu x$。
:::

::: hint exr:psum-poisson-variation
1. 有一个$y \in [n, n + 1]$与$|f(y)| \le \int_n^{n+1} |f|$，以及$|f(x) - f(y)| \le \int_n^{n+1} |f'|$。这些界限相加得到$\lVert f \rVert_1 + \lVert f' \rVert_1$。
2. 将$f(b + n) - f(a + n)$表示为$f'$的积分，对$n$求和，并使用@thm:fub-tonelli。变分至多为$\lVert f' \rVert_1$。
3. $f_{\mathrm{per}}$是连续且有界变差的。将@thm:fejr-jordan分别应用于$x = 0$的实部和虚部。
:::

::: solution exr:psum-theta-hermite
1. 由@eq:psum-poisson-zero，$\sum_n f(n) = \sum_k \hat f(k) = \lambda \sum_n f(n)$。由于$\lambda \ne 1$，此和为$0$。
2. 由$\lambda = -1$、$\sum_n n^2 e^{-\pi n^2} = \frac{1}{4\pi} \vartheta(1)$。$\vartheta$的级数可以逐项求导，因此$\vartheta'(1) = -\pi \sum_n n^2 e^{-\pi n^2} = -\frac14 \vartheta(1)$。
3. 由@eq:psum-theta与$t = e^{2u}$，得$\varphi(-u) = e^{-u/2} \vartheta(e^{-2u}) = e^{-u/2} e^u \vartheta(e^{2u}) = \varphi(u)$。所以$0 = \varphi'(0) = \frac12 \vartheta(1) + 2\vartheta'(1)$。
:::

::: hint exr:psum-lattice-theta
1. 使用@thm:psum-lattice代替$e^{-\pi t|x|^2}$，使用$\vartheta_{L^*}(\frac1t) \to 1$作为$t \to 0$。
2. $\operatorname{vol}(L) = 1$，因为它等于$\operatorname{vol}(L^*)$。将第1部分推广到$\operatorname{Re} z > 0$，通过@thm:cif-identity，其中$(\sqrt z)^n$适用于$t^{n/2}$。然后使用$\vartheta_L(z + i) = \vartheta_L(z)$。
3. 设 $z_1 = \frac{1}{z + i}$ 和 $z_2 = \frac{1}{z_1 + i}$。三步得 $\vartheta_L(z) = P(z)^n \vartheta_L(z)$，其中含 $P(z) = \sqrt{z + i} \sqrt{z_1 + i} \sqrt{z_2 + i}$。验证 $z z_1 z_2 = -i$，因此 $P^2 = i$。$P$ 连续，故为常数，且在 $z = e^{-\pi i/6}$ 处其值为 $(e^{\pi i/12})^3 = e^{\pi i/4}$。现在取 $z > 0$，其中 $\vartheta_L(z) > 0$。不取不动点：$\vartheta_L$ 在那里可为 $0$。
:::

::: hint exr:psum-oversampling
1. 这些函数在$[-\frac W2, \frac W2]$上为$\mathbf{1}$，在$[-\frac{W-1}{2}, \frac{W-1}{2}]$上为$\frac{1}{W-1}$。
2. 级数$\frac1W \sum_n f(\frac nW) e_n$是级数$\hat f$以周期$W$进行扩展，通过@eq:psum-band-series得到。它对$\frac12 < |\xi| < W - \frac12$是$0$。因此其与$\hat\kappa$的乘积为$\hat f$。逐项逆变换。
3. 对于$|n| > N \ge 2W|x|$我们有$|\kappa(x - \frac nW)| \le \frac{C}{n^2}$，但仅有$|\operatorname{sinc}(Wx - n)| \le \frac{C}{|n|}$。使用柯西-施瓦茨不等式和@eq:psum-sampling-energy。
:::

::: hint exr:psum-zeta-general
1. $\int_0^\infty f(nt) t^{s-1} \, dt = n^{-s} M_f(s)$。和与积分通过@thm:fub-tonelli和@thm:mct-dominated交换次序。
2. 由于$f$和$\hat f$是偶函数，故$\sum_{n \ge 1} f(nt) = \frac1t \sum_{k \ge 1} \hat f(\frac kt) + \frac{\hat f(0)}{2t} - \frac{f(0)}{2}$。将$t = \frac1u$代入第一项在$(0, 1)$上的积分中。
3. $(1, \infty)$的积分在整个$s$上是整函数，因此该公式对$\operatorname{Re} s > 0$和$s \ne 1$成立，依据@thm:cif-identity。其右边在$f$与$\hat f$互换时不变，且$s$变为$1 - s$。对于高斯函数$M_f(s) = \frac12 \pi^{-s/2} \Gamma(\frac s2)$，结果为$\Lambda(s) = \Lambda(1 - s)$。
:::

::: hint exr:psum-shannon
1. 取 $W = 2F$。香农将 $f$ 表示为带通区域上的积分，并将其样本视为 $\hat f$ 在该区域的傅里叶系数。这涵盖了 $L^2$ 中的带限函数。它不涵盖波 $\sin 2\pi F x$。
2. 这些函数可由任意数 $a_n$ 作 $\sum_{n=1}^{2FT} a_n \operatorname{sinc}(2Fx - n)$。使用 @eq:psum-sampling-energy。
3. 设$f$和$f'$在点$\frac{2n}{W}$处取值为$0$。$f'$的变换是$2\pi i \xi \hat f(\xi)$。将两组样本值都写成$[0, \frac W2]$上的傅里叶系数，做法是把点$\xi$和$\xi - \frac W2$处的值相加。因此对几乎每个$\xi \in [0, \frac W2]$，都有$\hat f(\xi) + \hat f(\xi - \frac W2) = 0$和$\xi \hat f(\xi) + (\xi - \frac W2) \hat f(\xi - \frac W2) = 0$。该方程组的行列式为$-\frac W2$。
:::

::: hint exr:psum-jacobi
1. 在$x = \frac12$处使用@eq:psum-poisson，如同第7.4节的检查题。
2. 若$m + n$为偶数，令$m = a + b$、$n = a - b$，于是$m^2 + n^2 = 2a^2 + 2b^2$。若为奇数，则$a$和$b$都属于$\mathbb{Z} + \frac12$。对$\vartheta_2(t)^2$，$a$和$b$中一个是整数，另一个在$\mathbb{Z} + \frac12$中。
3. $\vartheta_3^4 - \vartheta_4^4$是平方和与平方差的乘积。
:::

::: solution exr:psum-theta-compute
第一个和的误差是$2 \sum_{n > N} e^{-\pi n^2 t}$，第二个和的误差是把其中的$\frac1t$换成$N'$后，再乘以$t^{-1/2}$。程序包中的测试`TestThetaTerms`找出最小的数：

| $t$ | $N$ | $N'$ | $\vartheta(t)$ |
| --- | --- | --- | --- |
| 0.01 | 26 | 0 | 10.0000000000 |
| 0.1 | 8 | 0 | 3.1622776602 |
| 1 | 2 | 2 | 1.0864348112 |

在$t = 0.01$处，两个和分别给出$\vartheta(t) = 10$和$\sqrt t \, \vartheta(t) = 1$，精确到小数点后九位；其中前者用$53$项算出，后者只用一项算出。
:::

::: solution exr:psum-lean
把$\sqrt a$写成以`Real.sqrt_eq_rpow`为底的幂$a^{1/2}$，套用法则，再约去$\sqrt a \ne 0$。

```lean
import Mathlib

open Real

theorem sqrt_mul_tsum_exp {a : ℝ} (ha : 0 < a) :
    √a * ∑' n : ℤ, Real.exp (-π * a * (n : ℝ) ^ 2) =
      ∑' n : ℤ, Real.exp (-π / a * (n : ℝ) ^ 2) := by
  have h : √a ≠ 0 := (Real.sqrt_pos.2 ha).ne'
  rw [Real.tsum_exp_neg_mul_int_sq ha, ← Real.sqrt_eq_rpow, ← mul_assoc,
    mul_one_div_cancel h, one_mul]
```

代码已用 Lean 4.36.0 和 Mathlib 检验过。
:::
