---
title: 答案与解法
---

## 自我检测

::: answer chk:ent-products
1. 第一个级数由@thm:ent-product-convergence收敛。第二个级数的$P_N = \prod_{n \le N} \frac{n}{n + 1} = \frac{1}{N + 1} \to 0$中没有因子$0$，因此发散。
2. 在$|z| \le r$内取$\sum r/n^2 < \infty$，所以@thm:ent-product-holomorphic适用。零点为$-n^2$，均为单零点。
3. 由@eq:ent-log-derivative可知，$\frac{F'}{F}(z) = \sum_{n \ge 1} \frac{2z}{z^2 - n^2}$属于整数。
:::

::: answer chk:ent-sine
1. 因为$\sin \pi i = i \sinh \pi$，乘积为$\frac{\sinh \pi}{\pi} \approx 3.676$。
2. 将$z$换成$z/\pi$：$\sin z = z \prod_{n \ge 1} (1 - \frac{z^2}{n^2 \pi^2})$。在$z = 3\pi$处，含$n = 3$的因式为$0$。
3. 相对误差接近$x^2/N = 12.25/N$，所以$N \approx 12\,250$。
:::

::: answer chk:ent-weierstrass
1. 这里 $E_1(w) = (1 - w) e^{w} = 1 - \frac{w^2}{2} - \frac{w^3}{3} - \cdots$ 和 $E_2(w) = (1 - w) e^{w + w^2/2}$。
2. 需要$\frac{2(p + 1)}{3} > 1$，所以$p = 1$。
3. 这里$m = 0$，乘积为空，因此等式$f = e^{g}$对整个函数$g$成立。
:::

::: answer chk:ent-mittag-leffler
1. 级数$\sum_{n \ge 1} \frac{1}{(z - n)^2}$成立。它在极点之外局部均匀收敛，可与$\sum 1/n^2$比较得出。
2. 当$|z| \le r$且$n \ge 2r$时，有$|\frac{1}{z - n}| \ge \frac{2}{3n}$，而$\sum \frac{1}{n}$发散。平方项的绝对值至多为$\frac{4}{n^2}$。
3. 写成$\tan z = \frac{\sin z}{\cos z}$。极点是$\cos z$的单零点$(k + \frac{1}{2})\pi$（$k \in \mathbb{Z}$）。
:::

::: answer chk:ent-jensen
1. 左边是$\log |a| + \log \frac{r}{|a|} = \log r$。在圆$|z - a| = \frac{1}{r} |r^2 - \bar a z|$上，调和函数$\log |r^2 - \bar a z|$的平均值为$2 \log r$。因此右边是$\log r$。
2. 由于$n$递增，由@eq:ent-jensen-counting得$n(r) \le \int_r^{er} \frac{n(t)}{t} \, dt \le \log M(er) - \log |f(0)| \le er$。
3. 选取$R > r$，使$g$在$D(0, R)$上无零点，从而$\log |g|$在闭圆盘附近调和。
:::

::: answer chk:ent-order
1. 阶数分别是$1$、$2$和$2$。对于$\sin(z^2)$，有$M(r) \le e^{r^2}$，在$z = re^{i\pi/4}$处的模为$\sinh r^2$。
2. 指数是 $\frac{1}{2}$、$3$ 和 $0$。
3. 如同@prop:ent-zero-count的证明，有$n(r) \log 2 \le \log M(2r) - \log |f(0)| \le 4r^2$。
:::

::: answer chk:ent-hadamard
1. 这里$m = 0$且$p = 1$，关于$\pm a$的因式相乘为$1 - z^2/a^2$。至于正弦，有$g = 0$，所以$\cos \pi z = \prod_{k \ge 1} \big( 1 - \frac{4z^2}{(2k - 1)^2} \big)$。
2. 于是$f = e^{g}$，其中$\deg g \le 1$，其阶为$0$或$1$（@exr:ent-noninteger-proof）。
3. 它是$f(z) = e^{az}$与$a \ne 0$。
:::

::: answer chk:ent-blaschke
1. 这里取$B(z) = e^{i\theta} z \frac{z - 1/2}{1 - z/2}$，满足$B'(0) = -\frac{1}{2} e^{i\theta} > 0$，所以$B(z) = z \frac{1/2 - z}{1 - z/2}$。
2. 映射$B$在$|z| \le R$上对于某个$R > 1$是一致连续的，并且在圆上是$|B| = 1$。
3. 成立，因为$\sum 2^{-n} = 1 < \infty$：这就是具有这些零点的布莱施克乘积@eq:ent-blaschke-infinite。
:::

## 练习题

::: solution exr:ent-products-converge
1. 写成$\frac{n^3 - 1}{n^3 + 1} = \frac{n - 1}{n + 1} \cdot \frac{n^2 + n + 1}{n^2 - n + 1}$。因为$n^2 + n + 1 = (n + 1)^2 - (n + 1) + 1$，第二个分式对消相消：
$$ \prod_{n=2}^{N} \frac{n - 1}{n + 1} = \frac{1 \cdot 2}{N(N + 1)} , \qquad \prod_{n=2}^{N} \frac{n^2 + n + 1}{n^2 - n + 1} = \frac{N^2 + N + 1}{3} . $$
两者的乘积趋近于$\frac{2}{3}$。
2. 模长$|1 + i/n| = (1 + 1/n^2)^{1/2}$的乘积收敛。幅角$\arctan(1/n)$之和为$\infty$，因为$\arctan(1/n) \ge \frac{1}{2n}$。所以部分乘积的模长在$1$与$\sqrt{\sinh(\pi)/\pi}$之间，并绕$0$无限旋转。该乘积发散。
3. 对于$n = 2k$和$2k + 1$，两个因子的乘积是$1 + \frac{1}{\sqrt{2k}} - \frac{1}{\sqrt{2k + 1}} - \frac{1}{\sqrt{2k(2k + 1)}} = 1 - \frac{1}{2k} + O(k^{-3/2})$。这些数在$(0, 1)$中，当$k$较大时成立，而$\frac{1}{2k}$的和发散。因此，部分乘积趋于$0$，乘积也发散。
:::

::: solution exr:ent-zeros-order
1. 零点为$2\pi i k$、$k \in \mathbb{Z}$，均为单零点，因为导数$e^{z}$不等于$0$。阶数为$1$，且$\lambda = 1$。
2. 函数$\sin w$在$w = k\pi$处为零。因此$\sin(z^2)$在$0$处有$2$阶零点，在$\pm \sqrt{k\pi}$和$\pm i \sqrt{k\pi}$处有单零点（$k \ge 1$）。阶数为$2$（@sec:ent-order）。级数$\sum_k 4 (k\pi)^{-s/2}$恰在$s > 2$时收敛，所以$\lambda = 2$。
3. 函数$\cosh \sqrt{z} = \cos(i\sqrt{z})$在$i \sqrt{z} = \pm(k - \frac{1}{2})\pi$时为零，即在$z = -((k - \frac{1}{2})\pi)^2$处为零。零点都是单零点，阶数为$\frac{1}{2}$，与$\cos \sqrt{z}$相同，且$\lambda = \frac{1}{2}$。
4. 零点是$2^n$，均为单零点，且$\lambda = 0$。在$|z| = r$上，有$|1 - z/2^n| \le 1 + r/2^n$。对于$n$中满足$2^n \le r$的至多$\log_2 r + 1$个，有$\log(1 + r/2^n) \le \log 2r$。对其余的$n$，有$\log(1 + r/2^n) \le r/2^n$，加起来至多为$2$。因此$\log M(r) \le (\log_2 r + 1) \log 2r + 2 \le C (\log r)^2$，阶数为$0$。
:::

::: solution exr:ent-jensen-polynomial
这里$p = (z - 1)(z - 2)$且$p(0) = 2$。对于$r = \frac{3}{2}$，@eq:ent-jensen的左边是$\log 2 + \log \frac{3}{2} = \log 3$。右边是$\log |z - 1|$的平均值加$\log |z - 2|$的平均值，即$\log \frac{3}{2} + \log 2 = \log 3$。对于$r = 3$，两个零点都在内部，两边分别为$\log 2 + \log 3 + \log \frac{3}{2} = \log 9$和$\log 3 + \log 3 = \log 9$。

事实：当$|a| > r$时，函数$z - a$在闭圆盘内无零点，且@eq:ent-jensen给出的平均值为$\log |a|$。当$0 < |a| < r$时，它给出$\log |a| + \log \frac{r}{|a|} = \log r$。当$a = 0$时，在圆周上$\log |z| = \log r$。
:::

::: solution exr:ent-dyadic
乘积在$\mathbb{D}$上收敛，因为$\sum |z|^{2^n} < \infty$。由归纳法，$(1 - z) \prod_{n = 0}^{N - 1} (1 + z^{2^n}) = 1 - z^{2^N}$：将$1 - z^{2^{N}}$乘以$1 + z^{2^{N}}$。当$N \to \infty$时，$z^{2^N} \to 0$。展开部分乘积得到$\sum z^{k}$，其中$k$是$2^n$的和，且$n < N$。该公式说明每个$k \ge 0$都恰有一种这样的表示：每个整数都有唯一的二进制展开。
:::

::: solution exr:ent-cos-product
1. 由@eq:ent-sine-product取$2z$，得$\sin 2\pi z = 2\pi z \prod_{m \ge 1} (1 - 4z^2/m^2)$。取到$m = 2N$的部分乘积，分成偶数的$m = 2k$，得因子$1 - z^2/k^2$，以及奇数的$m = 2k - 1$。当$N \to \infty$时，偶数部分趋于$\frac{\sin \pi z}{\pi z}$。因此对非整数的$z$，奇数部分趋于$\frac{\sin 2\pi z}{2 \sin \pi z} = \cos \pi z$。在整数处，两边由@thm:ent-product-holomorphic连续。
2. 右边$z^2$的系数是$-4 \sum_k \frac{1}{(2k - 1)^2}$，如同@sec:ent-sine中的正弦。左边是$-\frac{\pi^2}{2}$。因此该和为$\frac{\pi^2}{8}$。
3. 由@eq:ent-log-derivative，$-\pi \tan \pi z = \sum_k \frac{-8z/(2k - 1)^2}{1 - 4z^2/(2k - 1)^2}$。所以$\pi \tan \pi z = \sum_{k \ge 1} \frac{8z}{(2k - 1)^2 - 4z^2}$。
:::

::: solution exr:ent-order-sum-product
1. 设 $\lambda > \max(\rho_f, \rho_g)$ 和 $\rho_f, \rho_g < \mu < \lambda$。当 $r$ 很大时，$M_{fg}(r) \le M_f(r) M_g(r) \le e^{2r^{\mu}} \le e^{r^{\lambda}}$ 和 $M_{f + g}(r) \le 2e^{r^{\mu}} \le e^{r^{\lambda}}$。
2. 设 $\rho_f > \rho_g$。则 $f = (f + g) + (-g)$，且第一部分得 $\rho_f \le \max(\rho_{f+g}, \rho_g)$。由于 $\rho_f > \rho_g$，这意味着 $\rho_{f + g} \ge \rho_f$。由第一部分可知 $\rho_{f+g} = \rho_f$。
3. 由柯西估计（@thm:cif-estimates），在以$z$为中心、半径为$1$的圆上，对$|z| = r$有$|f'(z)| \le M_f(r + 1)$。因为对$\mu < \lambda$及大的$r$有$e^{(r + 1)^{\mu}} \le e^{r^{\lambda}}$，所以$f'$的阶至多为$\rho_f$。反过来，$|f(z)| \le |f(0)| + r M_{f'}(r)$，故$f$的阶至多为$\rho_{f'}$。
4. 取$f = e^{z}$和$g = 1 - e^{z}$。则$f + g = 1$的阶为$0$。
:::

::: solution exr:ent-blaschke-two
1. 这里$B(z) = e^{i\theta} \frac{(z - 1/2)(z + 1/2)}{(1 - z/2)(1 + z/2)} = e^{i\theta} \frac{z^2 - 1/4}{1 - z^2/4}$。在$0$处值为$-\frac{1}{4} e^{i\theta}$，所以$e^{i\theta} = -1$，且$B(z) = \frac{1/4 - z^2}{1 - z^2/4}$。
2. 我们有$B(z) = \varphi(z^2)$与$\varphi(w) = \frac{1/4 - w}{1 - w/4} = -\varphi_{1/4}(w)$，这是圆盘的一个自同构。
3. 导数为$B'(z) = 2z \varphi'(z^2)$，且$\varphi'$无零点。因此$B' = 0$只在$z = 0$处成立。$\mathbb{D}$中每个$w \ne \frac{1}{4}$都在两点$\pm z$处取到，且$w = \frac{1}{4}$只在$0$处以二重值出现。两种情况下，按重数计的个数都是$2$。
:::

::: solution exr:ent-sinh-product
1. 如同@chk:ent-sine，$\prod (1 + 1/n^2) = \frac{\sinh \pi}{\pi} \approx 3.676$。
2. 取$z = ix$，对实数$x$有$\sinh \pi x = \pi x \prod (1 + x^2/n^2)$，当$x > 0$时各因子为正。取对数并逐项求导，如@eq:ent-log-derivative：$\pi \coth \pi x = \frac{1}{x} + \sum_n \frac{2x}{n^2 + x^2}$。所以
$$ \sum_{n \ge 1} \frac{1}{n^2 + x^2} = \frac{\pi x \coth \pi x - 1}{2x^2} . $$
3. 由于$\pi x \coth \pi x = 1 + \frac{\pi^2 x^2}{3} + O(x^4)$，该极限为$\frac{\pi^2}{6} = \sum 1/n^2$。级数在$x$上一致收敛，因此可以逐项取极限，从而得到@prop:res-basel的第三个证明。
:::

::: solution exr:ent-gamma-preview
1. 各因式为$E_1(-z/n)$。因为$\sum 1/n^2 < \infty$，@thm:ent-weierstrass在$p_n = 1$下适用。因为$\sum 1/n = \infty$，亏格为$1$。零点是$0$和$-n$，均为单零点。
2. 我们有 $G(z) G(-z) = -z^2 \prod (1 + z/n)(1 - z/n) e^{-z/n} e^{z/n} = -z^2 \prod (1 - z^2/n^2) = -\frac{z \sin \pi z}{\pi}$。
3. $G(z - 1)$的零点是满足$z - 1 \in \{0, -1, -2, \dots\}$的点，即$1, 0, -1, \dots$，均为单零点。函数$(z - 1) G(z)$有相同的单零点。所以商有可去奇点且无零点。
:::

::: solution exr:ent-compute-sine
1. 错误$|P_N(z) - \sin \pi z|$是：

| $z$ | $N = 10$ | $N = 100$ | $N = 1000$ | $N = 10^4$ |
|---|---|---|---|---|
| $0.5$ | $0.0241$ | $0.00249$ | $2.50 \cdot 10^{-4}$ | $2.50 \cdot 10^{-5}$ |
| $2.5$ | $0.823$ | $0.0642$ | $0.00627$ | $6.25 \cdot 10^{-4}$ |
| $0.5 + i$ | $1.33$ | $0.144$ | $0.0145$ | $0.00145$ |

2. 这里$|\sin \pi z|$是$1$，$1$和$\cosh \pi = 11.59$。所以$N$乘以相对误差为$0.25$，当$N = 10^4$时$6.25$和$1.25$成立，这些是$|z|^2$的值。
3. 乘以因子$e^{-z^2/N}$后，$N = 100$、$1000$和$10^4$在$z = 0.5$处的误差变为$1.24 \cdot 10^{-5}$、$1.25 \cdot 10^{-7}$和$1.25 \cdot 10^{-9}$，在$z = 0.5 + i$处变为$7.2 \cdot 10^{-4}$、$7.2 \cdot 10^{-6}$和$7.2 \cdot 10^{-8}$。它们像$N^{-2}$那样下降，而不是像$N^{-1}$那样。原因是$\sum_{n > N} n^{-2} = \frac{1}{N} - \frac{1}{2N^2} + O(N^{-3})$。
:::

::: solution exr:ent-lean-euler
第一个陈述是Mathlib中的定理。第二个陈述中，将$\pi \cdot \frac{1}{2}$改写为实数$\pi/2$，并使用$\sin(\pi/2) = 1$。该文件已用`lake env lean`对照计划中的Mathlib进行检查。

```lean
import Mathlib

open Filter Topology

/-- Euler's product for the sine, as Mathlib states it. -/
example (z : ℂ) :
    Tendsto (fun n : ℕ => Real.pi * z * ∏ j ∈ Finset.range n, (1 - z ^ 2 / ((j : ℂ) + 1) ^ 2))
      atTop (𝓝 (Complex.sin (Real.pi * z))) :=
  Complex.tendsto_euler_sin_prod z

/-- At z = 1/2 the partial products tend to sin (π/2) = 1. -/
example :
    Tendsto (fun n : ℕ => Real.pi * (1 / 2 : ℂ) *
        ∏ j ∈ Finset.range n, (1 - (1 / 2 : ℂ) ^ 2 / ((j : ℂ) + 1) ^ 2))
      atTop (𝓝 1) := by
  have h := Complex.tendsto_euler_sin_prod (1 / 2 : ℂ)
  have hs : Complex.sin (Real.pi * (1 / 2 : ℂ)) = 1 := by
    rw [show (Real.pi : ℂ) * (1 / 2 : ℂ) = (Real.pi / 2 : ℝ) by push_cast; ring]
    rw [← Complex.ofReal_sin, Real.sin_pi_div_two]
    simp
  rwa [hs] at h
```
:::

::: solution exr:ent-weierstrass-proof
1. 对于$|z| \le r$，有$\sum_n (r/|a_n|)^{p + 1} = r^{p + 1} \sum_n |a_n|^{-(p + 1)} < \infty$。
2. 对每个$k$，当$n$很大时，$(\log(n + 1))^{-k} \ge \frac{1}{n}$成立，因此$\sum (r/\log(n + 1))^{k}$在$r = 1$时发散。取$p_n = n - 1$，一旦$\log(n + 1) \ge 2r$，该项就不超过$(r/\log(n + 1))^{n} \le 2^{-n}$。
3. 把点$\sqrt{n}$恰好列出$n$次。再对$|a|^{-(p + 1)}$的列表求和$\sum$，得到$\sum_n n \cdot n^{-(p + 1)/2}$。当$\frac{p + 1}{2} - 1 > 1$时该级数收敛，即$p \ge 4$。所以$\prod_{n \ge 1} E_4(z/\sqrt{n})^{n}$就是这样的函数。
:::

::: solution exr:ent-mittag-leffler-proof
1. 满足$\max(|m|, |n|) = k$的点在正方形边界上，共有$8k$个，且$k \le |\omega| \le \sqrt{2} k$。所以$\sum_{\omega \ne 0} |\omega|^{-s}$介于$\sum_k 8k (\sqrt{2} k)^{-s}$与$\sum_k 8k \cdot k^{-s}$之间，两者收敛的条件相同，都是$s > 2$。
2. 对于$|z| \le r$和$|\omega| \ge 2r$，
$$ \Big| \frac{1}{(z - \omega)^2} - \frac{1}{\omega^2} \Big| = \frac{|z| \, |2\omega - z|}{|\omega|^2 |z - \omega|^2} \le \frac{r \cdot 3|\omega|}{|\omega|^2 \cdot |\omega|^2/4} = \frac{12 r}{|\omega|^3} . $$
由第1部分取$s = 3$，用M判别法，级数去掉有限项后在$|z| \le r$上一致收敛，如同@thm:ent-mittag-leffler的证明。极点$\omega$处的多项式$q$是常数$\frac{1}{\omega^2}$，即$\frac{1}{(z - \omega)^2}$在$0$处的第一项泰勒项。第13章研究这个函数。
3. 固定$z$，当$|\omega|$很大时，$|z - \omega| \le 2|\omega|$成立，所以$\frac{1}{|z - \omega|^2} \ge \frac{1}{4|\omega|^2}$成立，再由第1部分得$\sum |\omega|^{-2} = \infty$。
:::

::: solution exr:ent-jensen-proof
1. 当$r < 1$时，函数$1 - z$在$\bar D(0, r)$内没有零点，因此由@eq:ent-jensen得$\int_0^{2\pi} \log |1 - re^{it}| \, dt = 0$。当$\frac{1}{2} \le r \le 1$时，$|1 - re^{it}|^2 = (1 - r)^2 + 4r \sin^2 \frac{t}{2} \ge 2 \sin^2 \frac{t}{2}$，且$|1 - re^{it}| \le 2$。所以$|\log |1 - re^{it}|| \le \log 2 + |\log(\sqrt{2} |\sin \frac{t}{2}|)|$，这是一个可积函数。由控制收敛定理，$r = 1$处的积分为$0$。
2. 设$b_1, \dots, b_k$为圆上的零点，且$f = g \prod_j (z - b_j)$。对$g$应用@eq:ent-jensen。由第1部分缩放后，$\log |re^{it} - b_j|$的平均值为$\log r = \log |b_j|$。所以加上$\sum_j \log |z - b_j|$后两边都增加$k \log r$，而零点$b_j$添加的项为$\log(r/|b_j|) = 0$。
3. 写出$f(z) = c \prod_k (z - a_k)$。$\log |f|$的平均值为$\log |c| + \sum_k \log \max(r, |a_k|)$，依据@exr:ent-jensen-polynomial的事实，第1部分将其推广到$|a_k| = r$。值$\log |f(0)|$等于$\log |c| + \sum_k \log |a_k|$。差值为$\sum_{|a_k| < r} \log \frac{r}{|a_k|}$。
:::

::: solution exr:ent-noninteger-proof
1. 设$g(z) = c z^d + \cdots$，其中$c \ne 0$，且$d \ge 1$。在$|z| = r$上，$|P e^{g}| \le C r^k e^{|c| r^d + C r^{d-1}}$，所以阶至多为$d$。写出$c = |c| e^{i\alpha}$，取$z = re^{-i\alpha/d}$。则当$r$很大时，$\operatorname{Re} g(z) \ge |c| r^d - C r^{d - 1}$且$|P(z)| \ge \delta > 0$。所以$M(r) \ge \delta e^{|c| r^d/2}$，阶至少为$d$。当$d = 0$时，该函数是多项式，阶为$0$。
2. 设$f$只有有限个零点。在@eq:ent-hadamard中乘积有限，每个$E_p(z/a_n)$等于$1 - z/a_n$乘以$e$的幂，再乘以次数至多为$p$的多项式。所以$f = P e^{h}$，其中$P$是多项式，$h$也是多项式。由第1部分，$f$的阶为$\deg h$，是整数。对$w \in \mathbb{C}$，由@exr:ent-order-sum-product和常数的阶为$0 < \rho$，$f - w$的阶也是$\rho$。所以$f - w$有无穷多个零点。
3. 方程$\cos w = 2$成立当且仅当$w = \pm i \operatorname{arccosh} 2 + 2\pi k$，其中$k \in \mathbb{Z}$，且$\operatorname{arccosh} 2 = \log(2 + \sqrt{3}) \approx 1.317$。由于$\cos \sqrt{z}$只依赖于$z = w^2$，解为$z_k = (2\pi k + 1.317 i)^2$，其中$k \in \mathbb{Z}$，每个$k$对应一个解。解有无穷多个，正如@cor:ent-noninteger-order所述。
:::

::: solution exr:ent-hadamard-borel
1. 先考虑$g(0) = 0$和$A = A(R)$。$\operatorname{Re} g$在$|z| = R$上的平均值为$0$，所以$A \ge 0$，且$A = 0$仅对$g = 0$成立。设$A > 0$。当$\operatorname{Re} g \le A$时，点$g$到$0$的距离至少等于到$2A$的距离，因此$h = g/(2A - g)$将$D(0, R)$映射到$\bar{\mathbb{D}}$，且满足$h(0) = 0$。由施瓦茨引理（@thm:conf-schwarz-lemma）在$D(0, R)$上可知，$|h(z)| \le r/R$对$|z| = r$成立。然后由$g = 2Ah/(1 + h)$得到$|g| \le \frac{2A r/R}{1 - r/R} = \frac{2Ar}{R - r}$。对于一般的$g$，将其应用于$g - g(0)$，其实部在$|z| = R$上至多为$A + |g(0)|$。由此得到$|g| \le \frac{2r(A + |g(0)|)}{R - r} + |g(0)|$，这就是上界。
2. 概要：$|E_p(w)| \ge e^{-c|w|^{p+1}}$对$|w| \le \frac{1}{2}$成立，$|E_p(w)| \ge |1 - w| e^{-c|w|^{p}}$对$|w| \ge \frac{1}{2}$成立。把乘积分为两部分：满足$|a_n| \le 2r$的零点项和其他项。在圆盘$D(a_n, |a_n|^{-(\rho + \varepsilon)})$之外，$|1 - z/a_n| \ge |a_n|^{-1 - \rho - \varepsilon}$。这些圆盘的半径之和有限，所以对一列$r \to \infty$，存在避开它们的圆$|z| = r$。用@prop:ent-zero-count汇总这些界，得$\log |P| \ge -r^{\rho + 2\varepsilon}$在这些圆上成立。
3. 商$f/P$是整函数且没有零点，所以$f/P = e^{g}$。在第2部分的圆上，$\operatorname{Re} g = \log |f| - \log |P| \le 2r^{\rho + 2\varepsilon}$。对调和函数$\operatorname{Re} g$用最大值原理，同一界在圆盘上也成立。第1部分取$R = 2r$，得$|g(z)| \le C r^{\rho + 2\varepsilon}$在$|z| = r$上成立。由柯西估计，$g$的泰勒系数$c_k$满足$|c_k| \le C r^{\rho + 2\varepsilon - k} \to 0$，其中$k > \rho + 2\varepsilon$。取$\rho + 2\varepsilon < p + 1$，得$\deg g \le p$。
:::

::: solution exr:ent-quotient-region
1. 若不然，存在$\delta > 0$和无穷多个$n$，满足$\operatorname{dist}(b_n, \mathbb{C} \setminus U) \ge \delta$。这些$b_n$属于集合：由$\bar U$中到$\mathbb{C} \setminus U$的距离至少为$\delta$的点组成。因为$U$有界，该集合紧致，且包含于$U$。因此极点会在$U$中有极限点，这是不可能的。
2. 设$K \subseteq U$为紧集且$\eta = \operatorname{dist}(K, \mathbb{C} \setminus U) > 0$。当$n$很大时，$|b_n - c_n| \le \eta/2$；当$z \in K$时，$|z - c_n| \ge \eta$。所以$w_n = \frac{b_n - c_n}{z - c_n}$满足$|w_n| \le \frac{1}{2}$，由@prop:ent-elementary-bound得$|1 - E_n(w_n)| \le 2^{-n-1}$。每个因子在$U$上全纯，因为$c_n \notin U$。由@thm:ent-product-holomorphic，乘积在$U$上内闭一致收敛。因子$n$在$w_n = 1$时为零，即在$z = b_n$处为零，且零点为单零点。
3. 设$h$为乘积，且$g = fh$。如同@thm:ent-quotient的证明，$g$在$f$的极点处有可去奇点，所以$g$在$U$上全纯，且$f = g/h$。
:::
