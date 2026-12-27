---
title: 答案与解法
---

## 自我检测

::: answer chk:gz-continuation
1. 该函数仅在$1$处不解析，因此收敛半径为$|1 - \frac{i}{2}| = \frac{\sqrt5}{2}$。
2. 不是。两圆的圆心相距$2$，半径均为$1$，所以两个开圆盘不相交，而定义需要$D \cap E \ne \emptyset$。
3. 这里$f(z) = -\operatorname{Log}(1 - z)$，因为两者在$0$处有相同的导数$\frac{1}{1 - z}$和相同的值$0$。函数$\log(1 - z)$沿每条避开$1$的路径都延拓，因此每次延拓都只在$1$处终止。
:::

::: answer chk:gz-monodromy
1. 由@eq:gz-log-path可知，其值为$\int \frac{dz}{z} = 4\pi i$。
2. 其值为 $\exp(\frac12 (\ln 4 + 2\pi i)) = -2$。
3. 对。沿圆周，$\sqrt z$和$\sqrt{z - 1}$各变号一次，所以它们的乘积回到初始值。
:::

::: answer chk:gz-natural-boundary
1. 如果$f(z) = \sum \frac{z^n}{n^2}$能延拓到以$1$为中心的圆盘上，那么在$z \to 1^-$时$z f'(z) = \sum \frac{z^n}{n} = -\operatorname{Log}(1 - z)$应保持有界。但事实并非如此。
2. 极点在$i$和$-i$处。
3. 不是。比值$\frac{(k + 1)^2}{k^2}$趋于$1$，所以不存在固定的$\lambda > 1$满足条件。
:::

::: answer chk:gz-gamma
1. $\Gamma(-\frac12) = \Gamma(\frac12) / (-\frac12) = -2\sqrt\pi$ 和 $\Gamma(-\frac32) = \Gamma(-\frac12) / (-\frac32) = \frac{4\sqrt\pi}{3}$。
2. 由@prop:gz-gamma-residues可知，它为$\frac{(-1)^3}{3!} = -\frac16$。
3. 当$x > 0$时，@eq:gz-euler-integral的被积函数为正。在$(-3, -2)$上，由@eq:gz-gamma-shift取$n = 2$得$\Gamma(x) = \frac{\Gamma(x + 3)}{x (x + 1)(x + 2)}$，分子为正，分母有三个负因子。因此在那里$\Gamma < 0$。
:::

::: answer chk:gz-gamma-product
1. 当$z = 1$时，该分式为$\frac{n! \, n}{(n + 1)!} = \frac{n}{n + 1}$，它趋于$1$。
2. $\Gamma(\frac14) \Gamma(\frac34) = \frac{\pi}{\sin(\pi/4)} = \pi \sqrt2$.
3. $B(3, 4) = \frac{\Gamma(3) \Gamma(4)}{\Gamma(7)} = \frac{2 \cdot 6}{720} = \frac{1}{60}$.
:::

::: answer chk:gz-zeta
1. 因数是 $\frac43$ 和 $\frac98$，积为 $\frac32$。
2. 每个因子$(1 - p^{-\sigma})^{-1}$都大于$1$，所以部分积递增，且极限至少为第一个因子$(1 - 2^{-\sigma})^{-1} > 1$。
3. 这里 $\zeta(s)^2 = \frac{1}{(s - 1)^2} + \frac{2\gamma}{s - 1} + \dots$，所以留数是 $2\gamma$。
:::

::: answer chk:gz-functional-equation
1. $\zeta(8) = (-1)^5 \frac{2^7 \pi^8}{8!} \cdot \big( -\frac{1}{30} \big) = \frac{\pi^8}{9450}$.
2. $\zeta(-7) = (-1)^7 \frac{B_8}{8} = \frac{1}{240}$.
3. 由@eq:gz-functional-equation得$\Lambda(\frac12 + it) = \Lambda(\frac12 - it)$。函数$\Lambda$在$(1, \infty)$上取实数值，因此由恒等定理得$\Lambda(\bar s) = \overline{\Lambda(s)}$。所以$\Lambda(\frac12 + it)$等于它的共轭。
:::

::: answer chk:gz-primes
1. 使用 $\cos 2\phi = 2 \cos^2 \phi - 1$。
2. 当$t = 0$时，点$1 + it$和$1 + 2it$是$\zeta$的极点，且$\zeta(1)$没有定义。
3. 函数$Z$取实数值且连续，因此符号改变时，由介值定理得实数$t_0$满足$Z(t_0) = 0$。由于$|Z(t)| = |\zeta(\frac12 + it)|$，得$\zeta(\frac12 + it_0) = 0$。计算值必须大于其误差。
:::

## 解法

::: solution exr:gz-series-continuation
1. $\frac{1}{1 - z} = \frac{2/3}{1 - \frac23 (z + \frac12)} = \sum_{n \ge 0} (\frac23)^{n + 1} (z + \frac12)^n$，半径为$\frac32$。新圆盘$D(-\frac12, \frac32)$包含$[-2, -1]$的点，且在$D(0, 1)$之外。
2. $g(z) = \frac{1}{1 + z^2}$，极点在$\pm i$。这些是圆周上的奇点。由@thm:cif-analytic可知，关于$1$的半径等于$|1 - i| = \sqrt2$。
3. 两个函数在$0$处有相同的导数$\frac{1}{1 - z}$和相同的值$0$。函数$-\operatorname{Log}(1 - z)$在$[1, \infty)$之外全纯，因此$(-\operatorname{Log}(1 - z), D(-1, 2))$是一个函数元素。它的圆盘与$D(0, 1)$相交，并包含$-2$。
:::

::: solution exr:gz-half-integers
1. 由数学归纳法：$\Gamma(n + \frac32) = (n + \frac12) \Gamma(n + \frac12)$，以及$\frac{(2n + 2)!}{4^{n + 1} (n + 1)!} = \frac{(2n)!}{4^n n!} \cdot \frac{(2n + 1)(2n + 2)}{4(n + 1)}$，其中最后一个因子是$n + \frac12$。
2. $\Gamma(\frac52) = \frac{3\sqrt\pi}{4}$ 和 $\Gamma(-\frac52) = \frac{\Gamma(\frac12)}{(-\frac52)(-\frac32)(-\frac12)} = -\frac{8\sqrt\pi}{15}$。
3. 当$z = n + \frac12$时，$\Gamma(n + \frac12) \, n! = 2^{-2n} \sqrt\pi \, (2n)!$。
:::

::: solution exr:gz-residues
1. 极点在$-\frac n2$，其中$n \ge 0$。在$-\frac n2$附近，$\Gamma(2z) = \frac{(-1)^n / n!}{2z + n} + \dots$，所以留数为$\frac{(-1)^n}{2 \cdot n!}$。
2. 部分积局部一致收敛，因此由@thm:cif-weierstrass可知其对数导数也收敛。这给出$-\frac{\Gamma'(z)}{\Gamma(z)} = \frac1z + \gamma + \sum_{k \ge 1} \big( \frac{1}{k + z} - \frac1k \big)$。在$z = 1$处，级数裂项得$-1$，所以$-\Gamma'(1) = \gamma$。
3. $\Gamma(z)^2 = \frac{\Gamma(z + 1)^2}{z^2}$，所以留数是$\Gamma(z + 1)^2$在$0$处的导数，即$2 \Gamma'(1) = -2\gamma$。
:::

::: solution exr:gz-zeta-four
1. 由@eq:laur-cot，$\pi \cot \pi z = \frac1z - \frac{\pi^2 z}{3} - \frac{\pi^4 z^3}{45} - \frac{2 \pi^6 z^5}{945} - \cdots$。函数$\frac{\pi \cot \pi z}{z^4}$在$0$处的留数为$-\frac{\pi^4}{45}$。因此$\sum_{n \ne 0} \frac{1}{n^4} = \frac{\pi^4}{45}$且$\zeta(4) = \frac{\pi^4}{90}$。
2. 余数为$-\frac{2\pi^6}{945}$，所以$\zeta(6) = \frac{\pi^6}{945}$。由@eq:gz-zeta-even得$\frac{2^5 \pi^6}{6!} \cdot \frac{1}{42} = \frac{\pi^6}{945}$。
:::

::: solution exr:gz-zeta-values
1. $\zeta(6) = \frac{\pi^6}{945}$、$\zeta(-5) = -\frac{B_6}{6} = -\frac{1}{252}$和$\zeta(-6) = 0$，一个平凡零点。
2. $\zeta(-1) = 2 (2\pi)^{-2} \cos(\pi) \, \Gamma(2) \, \frac{\pi^2}{6} = -\frac{1}{12}$.
3. $\zeta(-2k - 1) = -\frac{B_{2k + 2}}{2k + 2}$，且$B_{2k + 2}$的符号为$(-1)^k$。因此$\zeta(-2k - 1)$的符号为$(-1)^{k + 1}$：在$-1, -5, -9$处为负，在$-3, -7$处为正。
:::

::: solution exr:gz-log-paths
1. $\pi i$.
2. 闭合多边形加上$2\pi i$，最后一条边加上$\frac{\pi i}{2}$，所以结果是$\frac{5\pi i}{2}$。
3. $1 - 4\pi i$.
4. $\exp(\frac{5\pi i}{4}) = -\frac{1 + i}{\sqrt2}$是第二部分的路径，$\exp(\frac12 - 2\pi i) = \sqrt e$是第三部分的路径。
:::

::: solution exr:gz-beta
1. 当$a, b > 0$为实数时，被积函数为正，因此富比尼定理适用于$\Gamma(a) \Gamma(b) = \iint s^{a - 1} t^{b - 1} e^{-s - t} \, ds \, dt$。映射$(u, v) \mapsto (uv, u(1 - v))$是$(0, \infty) \times (0, 1)$到$(0, \infty)^2$的双射，其逆为$u = s + t$，$v = \frac{s}{s + t}$，雅可比行列式为$-u$。被积函数变为$u^{a + b - 1} e^{-u} \, v^{a - 1} (1 - v)^{b - 1}$，积分可以拆分。
2. 固定实数$b > 0$。由@prop:cif-integral-holomorphic和@cor:gz-gamma-no-zeros可知，两边在$\operatorname{Re} a > 0$上作为$a$的函数都全纯。它们在实数$a$处相等，因此在所有$a$处相等。再固定$a$，对$b$做同样的论证。
3. 令$t = \sin^2 \theta$，其中$dt = 2 \sin \theta \cos \theta \, d\theta$。取$\sin^4$，$a = \frac52$和$b = \frac12$，则积分为$\frac12 \cdot \frac{\Gamma(\frac52) \Gamma(\frac12)}{\Gamma(3)} = \frac{3\pi}{16}$。
:::

::: solution exr:gz-gamma-critical
1. 由$\Gamma(\bar z) = \overline{\Gamma(z)}$，$|\Gamma(\frac12 + it)|^2 = \Gamma(\frac12 + it) \Gamma(\frac12 - it)$。由@eq:gz-reflection在$z = \frac12 + it$处，此即为$\frac{\pi}{\sin(\frac\pi2 + i\pi t)} = \frac{\pi}{\cos(i\pi t)} = \frac{\pi}{\cosh \pi t}$。
2. $\Gamma(-it) = \frac{\Gamma(1 - it)}{-it}$，所以$|\Gamma(it)|^2 = \frac{\pi}{-it \sin(i\pi t)} = \frac{\pi}{t \sinh \pi t}$。
3. $\cosh \pi t \sim \frac12 e^{\pi |t|}$.
:::

::: solution exr:gz-eta
1. 由于$\frac{d}{dx} x^{-s} = -s x^{-s - 1}$，该恒等式就是微积分基本定理。这一对的模至多为$|s| (2m - 1)^{-\sigma - 1}$。在$\operatorname{Re} s > 0$中的紧集上，$\sigma \ge \sigma_0 > 0$和$|s| \le R$成立，且M判别法适用。
2. 在紧集上，各项一致趋于$0$，因为$|n^{-s}| \le n^{-\sigma_0}$。因此奇数长度的部分和也一致收敛。由@thm:cif-weierstrass可知，其和是全纯的。
3. 由@thm:gz-zeta-continuation可知，@eq:gz-eta的两边在$\operatorname{Re} s > 0$除去$1$的部分上都全纯。它们在$\operatorname{Re} s > 1$处相等，因此由恒等定理在该处也相等。在$s_k \ne 1$处因子消失，而$\zeta$为有限值。
:::

::: solution exr:gz-prime-sums
1. 将每个几何级数的因式展开并相乘，如同证明@thm:gz-euler-product所示。乘积是$\frac1n$在$n$上的和，其中所有素因子不超过$N$，包含所有$n \le N$。也满足$\sum_{n \le N} \frac1n > \int_1^{N + 1} \frac{dx}{x} > \ln N$。
2. 取对数得$\sum_{p \le N} -\ln(1 - \frac1p) > \ln \ln N$。左边至多为$\sum_{p \le N} \frac1p + \sum_p \frac{1}{p^2}$，最后一个和小于$1$。
3. 根据正文，$\sum_p p^{-\sigma} = \ln \zeta(\sigma) + O(1)$。由@thm:gz-zeta-continuation得$\zeta(\sigma) = \frac{1}{\sigma - 1} (1 + O(\sigma - 1))$。
:::

::: solution exr:gz-hardy-zeros
1. 利用$n = 60$和步长$0.05$，零点为$40.9187$、$43.3271$、$48.0052$和$49.7738$。
2. 这些模数约为$0.031$、$1.5 \cdot 10^{-7}$和$2 \cdot 10^{-15}$。再增加十项后，误差缩小为原来的$10^5$分之一以上，直到达到舍入误差。
3. 差距约为$1.1 \cdot 10^{-3}$。误差界中包含$\frac{1}{|\Gamma(s)|} = \sqrt{\cosh(\pi t)/\pi}$，它在$t = 14$处约为$10^{9}$，在$t = 40$处约为$10^{27}$。所以，$n$必须随$t$一同增长。
:::

::: solution exr:gz-lean
1. 以及2。下面两个证明重写了引理的这一实例。
3. 对于$s = -n$，Mathlib中有$\Gamma(-n) = 0$，且$\sin(-\pi n) = 0$，所以两边都是$0$。对于$s = n \ge 1$，同样有$\Gamma(1 - n) = 0$。下面第三个例子展示了第一种情况。

```lean
import Mathlib

open Real

example : Complex.Gamma (1 / 2) * Complex.Gamma (1 / 2) = π := by
  have h := Complex.Gamma_mul_Gamma_one_sub (1 / 2)
  rw [show (1 : ℂ) - 1 / 2 = 1 / 2 by norm_num, show (π : ℂ) * (1 / 2) = π / 2 by ring,
    Complex.sin_pi_div_two, div_one] at h
  exact h

example : Real.Gamma (1 / 4) * Real.Gamma (3 / 4) = π * √2 := by
  have h := Real.Gamma_mul_Gamma_one_sub (1 / 4)
  rw [show (1 : ℝ) - 1 / 4 = 3 / 4 by norm_num, show π * (1 / 4) = π / 4 by ring,
    Real.sin_pi_div_four] at h
  rw [h]
  have h2 : √2 ≠ 0 := by positivity
  field_simp
  rw [Real.sq_sqrt (by norm_num : (0 : ℝ) ≤ 2)]

example (n : ℕ) : Complex.Gamma (-n) * Complex.Gamma (1 - (-n)) = 0 := by
  rw [Complex.Gamma_neg_nat_eq_zero, zero_mul]
```
:::

::: solution exr:gz-monodromy-proof
1. 每一块$\gamma_t([s_j, s_{j+1}])$都是紧致的，并且位于开圆盘$D_j$内，所以它到$D_j$的补集的距离为正。这些块是有限个，且$\gamma_t(1) \in D_n$；取$\varepsilon$小于这些距离中的最小值。
2. 若$|\sigma(s) - \gamma_t(s)| < \varepsilon$对所有$s$成立，则$\sigma([s_j, s_{j+1}]) \subseteq D_j$且$\sigma(1) \in D_n$。@def:gz-continuation-path的另一个条件仅涉及元素。因此，相同的元素沿$\sigma$形成延续，并以$(f_n, D_n)$结束。
3. 同伦$H$是一致连续的，所以存在$\delta > 0$，使得当$|u - t| < \delta$时，$|\gamma_u(s) - \gamma_t(s)| < \varepsilon$。由第2部分和@thm:gz-uniqueness，对这些$u$，在$b$附近有$g_u = g_t$。所以，该集合及其补集都是开集。区间是连通的，所以该集合是$[0, 1]$。
4. 在$\mathbb{C} \setminus \{0\}$上，元素$(\operatorname{Log}, D(1, 1))$沿每条路径都能延拓，但沿单位圆走一圈后会变成$\operatorname{Log} + 2\pi i$。没有定义在$\mathbb{C} \setminus \{0\}$上的全纯函数能把它延拓成这个元素。
:::

::: solution exr:gz-factorial-series
1. 这些系数为$0$和$1$，并且有无穷多个等于$1$，所以由@thm:cps-cauchy-hadamard，半径为$1$。
2. 对于$n \ge q$，$q$整除$n!$，所以$w^{n!} = 1$。如同@prop:gz-lacunary的证明，$|f(rw)| \ge \sum_{n = q}^{N} r^{n!} - q$，当$r \to 1$时它趋于$N - q + 1 - q$，这对每个$N$都成立。
3. 点$w$在圆周上是稠密的。其中没有一个是正则点，而奇点组成一个闭集。间隙定理也适用于$\lambda = 2$，因为$\frac{(k + 1)!}{k!} = k + 1 \ge 2$。
:::

::: solution exr:gz-reflection-product
1. 将@eq:gz-weierstrass分别在$z$处和$-z$处相乘。因子$e^{\pm \gamma z}$和$e^{\pm z/k}$相消，得到$(1 + \frac zk)(1 - \frac zk) = 1 - \frac{z^2}{k^2}$。
2. 由第1部分及乘积得$\Gamma(z) \Gamma(-z) = -\frac{\pi}{z \sin \pi z}$。乘以$-z$。
3. 在$z = \frac12$，$1 = \frac\pi2 \prod_{k \ge 1} \frac{4k^2 - 1}{4k^2}$，所以$\frac\pi2 = \prod_{k \ge 1} \frac{2k \cdot 2k}{(2k - 1)(2k + 1)}$。
:::

::: solution exr:gz-no-zeros
1. 双重级数绝对收敛，因为它的和至多为$\sum_n n^{-\sigma}$。对每个$p$，$\exp \sum_k \frac{p^{-ks}}{k} = \frac{1}{1 - p^{-s}}$，因为当$|w| < 1$时$\sum_k \frac{w^k}{k} = -\operatorname{Log}(1 - w)$成立。所以，对$p \le N$求和后取指数，得到部分乘积；再由@thm:gz-euler-product得到极限。
2. 使用 $\cos 2\phi = 2\cos^2 \phi - 1$。
3. 在$1 + it$处的零点使得$|\zeta(\sigma + it)| \le C(\sigma - 1)$，于是$\zeta(\sigma) \le \frac{2}{\sigma - 1}$成立。乘积保持有界，没有矛盾。证明需要一个余弦和$a_0 + a_1 \cos \phi + a_2 \cos 2\phi \ge 0$，其中$a_1 > a_0$。
:::

::: solution exr:gz-bohr-mollerup
1. 对$0 < \lambda < 1$，写出$t^{\lambda x + (1 - \lambda) y - 1} e^{-t} = (t^{x - 1} e^{-t})^\lambda (t^{y - 1} e^{-t})^{1 - \lambda}$，并取$p = \frac1\lambda$应用赫尔德不等式。这得到$\Gamma(\lambda x + (1 - \lambda) y) \le \Gamma(x)^\lambda \Gamma(y)^{1 - \lambda}$。
2. 由$f(1) = 1$可知$f(n) = (n - 1)!$。凸函数的斜率递增，所以$\ln(n - 1) \le \frac{\ln f(n + x) - \ln f(n)}{x} \le \ln n$。因此$(n - 1)^x (n - 1)! \le f(n + x) \le n^x (n - 1)!$，且$f(n + x) = x (x + 1) \cdots (x + n - 1) f(x)$。
3. 上界是$G_n(x) \cdot \frac{x + n}{n}$，其中$G_n$取@eq:gz-gauss。把$n$换成$n + 1$后，下界是$G_n(x)$。两者都趋于$\Gamma(x)$，所以$f = \Gamma$在$(0, 1]$上成立，再由递推关系得到$f = \Gamma$在$(0, \infty)$上成立。
:::

::: solution exr:gz-theta-proof
1. 整函数$e^{-\pi t z^2}$沿矩形边界的积分为$0$。在两条竖直边上，$|e^{-\pi t z^2}| \le e^{-\pi t R^2 + \pi a^2/t}$，它趋于$0$。所以直线$\operatorname{Im} z = \frac at$上的积分等于$\int e^{-\pi t x^2} \, dx = t^{-1/2}$。展开$-\pi t (x + \frac{ia}{t})^2 = -\pi t x^2 - 2\pi i a x + \frac{\pi a^2}{t}$。
2. 平移$x \mapsto x + 1$把$n$移到$n + 1$。由M判别法，级数及其导数在$[0, 1]$上一致收敛。由于$e^{-2\pi i m n} = 1$，系数为$\sum_n \int_n^{n + 1} e^{-\pi t u^2} e^{-2\pi i m u} \, du$，即以$a = m$对第一部分中的积分求和。
3. 在$x = 0$处，$\theta(t) = g(0) = \sum_m t^{-1/2} e^{-\pi m^2/t} = t^{-1/2} \theta(\frac1t)$。
:::
