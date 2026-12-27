---
title: 高斯和与特征和
---

把$\chi(n)$乘以$e(\frac nq)$，再对$n$模$q$求和。模$5$且满足$\chi(2) = i$的特征，其和为$-1.1756 + 1.9021 i$，绝对值为$2.2361 = \sqrt5$。模$4$时，这个和是$i - (-i) = 2i$。大小$\sqrt q$并非偶然。

## 高斯和的大小

模$q$的特征$\chi$的**高斯和**是
$$ g(\chi) = \sum_{n \bmod q} \chi(n) \, e\Big( \frac nq \Big) . $$ {#eq:anch-gauss-sum-definition}
对于勒让德符号而言，它就是T1中的高斯和。

::: theorem thm:anch-gauss-sum (本原特征的高斯和)
设$\chi$为模$q \ge 1$的原特征。则对每个整数$a$
$$ \sum_{n \bmod q} \chi(n) \, e\Big( \frac{an}{q} \Big) = \overline{\chi(a)} \, g(\chi) , $$ {#eq:anch-gauss-shift}
并且
$$ |g(\chi)| = \sqrt q , \qquad g(\bar\chi) = \chi(-1) \, \overline{g(\chi)} , \qquad g(\chi) \, g(\bar\chi) = \chi(-1) \, q . $$ {#eq:anch-gauss-size}
:::

::: proof
设$S(a)$为@eq:anch-gauss-shift的左边。若$\gcd(a, q) = 1$，令$n' = an$。则$\chi(n) = \overline{\chi(a)} \chi(n')$，且$n'$模$q$的遍历与$n$一样。因此，对每个特征，$S(a) = \overline{\chi(a)} \, g(\chi)$。

设$\gcd(a, q) = d > 1$。右边是$0$。令$r = \frac qd$。数$e(\frac{an}{q})$只依赖于$n$模$r$。由于$\chi$是本原的，它不能由模$r$的特征诱导而来。由@lem:anch-induced，存在$m$，满足$\gcd(m, q) = 1$、$m \equiv 1 \pmod r$和$\chi(m) \neq 1$。把$n$换成$mn$。数$e(\frac{an}{q})$不变，所以$S(a) = \chi(m) S(a)$，从而$S(a) = 0$。

为求其大小，把$|S(a)|^2$对所有模$q$的$a$求和，有两种算的方法。由@eq:anch-gauss-shift，这个和是$\varphi(q) |g(\chi)|^2$。另一方面，它等于
$$ \sum_{m, n \bmod q} \chi(m) \overline{\chi(n)} \sum_{a \bmod q} e\Big( \frac{a(m - n)}{q} \Big) = q \sum_{n \bmod q} |\chi(n)|^2 = q \, \varphi(q) , $$
因为对$a$求和，当$m = n$时为$q$，当$m \neq n$时为$0$。所以$|g(\chi)|^2 = q$。最后，$g(\chi)$的共轭是$\sum_n \bar\chi(n) e(\frac{-n}{q}) = \chi(-1) g(\bar\chi)$。乘以$g(\chi)$便得到最后的公式。
:::

对于$q = 13$，该定理说明一条十二步的路径在哪里结束（@fig:anch-gauss-sum）。

::: figure fig:anch-gauss-sum {fig=t3-anch-gauss-sum width=0.6}
模$13$的特征在$\chi(2) = i$时的高斯和。十二个项$\chi(n) e(\frac{n}{13})$每个长度都是$1$，它们首尾相接，构成一条路径，$n = 1, \dots, 12$。路径在圆心为$0$、半径为$\sqrt{13}$的圆上结束（虚线）。
:::

对于非本原特征，定理可能失效。由$\chi_{-4}$诱导出的模$8$特征，其高斯和为$0$（见@exr:anch-gauss-induced）。

把@eq:anch-gauss-shift用于$\bar\chi$，再除以$g(\bar\chi) \neq 0$：
$$ \chi(n) = \frac{1}{g(\bar\chi)} \sum_{a \bmod q} \bar\chi(a) \, e\Big( \frac{an}{q} \Big) \qquad (n \in \mathbb{Z}) . $$ {#eq:anch-chi-expansion}

::: lemma lem:anch-gauss-product (乘积的高斯和)
设$\gcd(q_1, q_2) = 1$，并设$\chi_1$和$\chi_2$分别为模$q_1$和模$q_2$的特征。则$g(\chi_1 \chi_2) = \chi_1(q_2) \, \chi_2(q_1) \, g(\chi_1) \, g(\chi_2)$。
:::

::: proof
每个模$q_1 q_2$的剩余类$n$都恰好等于$q_2 n_1 + q_1 n_2$，其中$n_1$模$q_1$、$n_2$模$q_2$的组合只有一种。于是$\chi_1(n) = \chi_1(q_2 n_1)$、$\chi_2(n) = \chi_2(q_1 n_2)$，且$e(\frac{n}{q_1 q_2}) = e(\frac{n_1}{q_1}) e(\frac{n_2}{q_2})$。相乘再相加。
:::

## 实高斯和的符号

对实本原特征，@eq:anch-gauss-size给出$g(\chi)^2 = \chi(-1) q$。这只确定了$g(\chi)$的大小，符号仍未知；而 T1 对勒让德符号也给不出更多。为求符号，我们依狄利克雷的办法，计算一个不含特征的和。

::: theorem thm:anch-quadratic-gauss (二次高斯和)
对每一个整数 $N \ge 1$
$$ \sum_{n = 0}^{N - 1} e\Big( \frac{n^2}{N} \Big) = \frac{1 + i^{-N}}{1 - i} \sqrt N . $$ {#eq:anch-quadratic-gauss}
这等于$(1 + i) \sqrt N$、$\sqrt N$、$0$或$i \sqrt N$，取决于$N \equiv 0$、$1$、$2$还是$3 \pmod 4$。
:::

::: proof
*第一步：周期函数。* 对$0 \le x \le 1$，令$f(x) = \sum_{n = 0}^{N - 1} e\big( \frac{(n + x)^2}{N} \big)$。定理中的和是$f(0)$。我们有$f(1) - f(0) = e(N) - e(0) = 0$。所以$f$可延拓为$\mathbb{R}$上的连续函数，周期为$1$。令$c_k = \int_0^1 f(x) e(-kx) \, dx$。对$k \neq 0$做两次分部积分。第一个边界项是$0$，因为$f(0) = f(1)$，所以$|c_k| \le \frac{C_N}{k^2}$。由@lem:anzf-fourier-sum得$f(0) = \sum_{k \in \mathbb{Z}} c_k$。

*第二步：系数。* 由于$e(-kx) = e(-k(n + x))$，$N$个在$[0, 1]$上的积分合并为$[0, N]$上的一个积分。令$u = y + \frac{kN}{2}$：
$$ c_k = \int_0^N e\Big( \frac{u^2}{N} - ku \Big) du = e\Big( - \frac{k^2 N}{4} \Big) \int_{-kN/2}^{N - kN/2} e\Big( \frac{y^2}{N} \Big) dy . $$ {#eq:anch-gauss-coefficient}
对于偶数$k$，积分前的因子是$1$。对于奇数$k$，它是$i^{-N}$，因为$k^2 \equiv 1 \pmod 4$。

*第三步：求和。* 当$k$取遍偶数时，@eq:anch-gauss-coefficient中的区间恰好覆盖直线一次；取遍奇数时也是如此。积分$J = \int_{-\infty}^\infty e(u^2) \, du$收敛，因为对$0 < A < B$，分部积分给出$\int_A^B e(u^2) \, du = O(\frac1A)$，其中的常数与区间无关。令$y = \sqrt N \, u$，得$f(0) = (1 + i^{-N}) \sqrt N \, J$。对$N = 1$，左边是$e(0) = 1$。所以$J = \frac{1}{1 - i}$。
:::

::: corollary cor:anch-real-gauss (实特征的高斯和)
对每个基本判别式$D$，若$D > 0$则$g(\chi_D) = \sqrt D$；若$D < 0$则$g(\chi_D) = i \sqrt{|D|}$。
:::

::: proof
首先设$D$为一个素数判别式。对于奇素数$p$，同余式$n^2 \equiv r \pmod p$有$1 + \big( \frac rp \big)$个解。所以
$$ \sum_{n = 0}^{p - 1} e\Big( \frac{n^2}{p} \Big) = \sum_{r = 0}^{p - 1} \Big( 1 + \Big( \frac rp \Big) \Big) e\Big( \frac rp \Big) = g(\chi_{p^*}) , $$
且@thm:anch-quadratic-gauss给出：$p^* > 0$时为$\sqrt p$，$p^* < 0$时为$i \sqrt p$。对$-4$、$8$和$-8$，和分别是$2i$、$4 \cos \frac\pi4 = 2 \sqrt2$和$4i \sin \frac\pi4 = 2 \sqrt2 \, i$。现在设公式对$D_1$成立，并设$D = D_1 p^*$，其中$p \nmid D_1$。由@lem:anch-gauss-product和@thm:anch-real-characters，$g(\chi_D)$等于$g(\chi_{D_1}) g(\chi_{p^*})$乘以$\big( \frac{D_1}{p} \big) \big( \frac{|D_1|}{p} \big)$。若$D_1 > 0$，这个因子是$1$。若$D_1 < 0$，它是$\big( \frac{-1}{p} \big)$，即$p^*$的符号。$-1$恰好当$D_1$和$p^*$都为负时成立，此时它抵消$i^2 = -1$。每个$D$都可通过这样的步骤由素数判别式得到，若有偶数判别式，就从它开始。
:::

## 区间上的求和

$\sum \chi(n)$在区间上有多大？界@eq:anch-trivial-sum是$q$。表中列出了一些素数$p$对应的最大$\big| \sum_{n \le x} \big( \frac np \big) \big|$。

| $p$ | $101$ | $1009$ | $10007$ | $100003$ | $1000003$ |
|---|---|---|---|---|---|
| 最大和 | $7$ | $18$ | $130$ | $263$ | $756$ |
| $\sqrt p$ | $10.0$ | $31.8$ | $100.0$ | $316.2$ | $1000.0$ |

这些和的大小约为$\sqrt p$（@fig:anch-polya-vinogradov）。**Pólya–Vinogradov 不等式**证明的界与此接近。

::: theorem thm:anch-polya-vinogradov (波利亚-文诺格拉多夫不等式)
设$\chi$为模$q$的特征，且满足$\chi \neq \chi_0$。则对所有整数$M$和$N \ge 0$
$$ \Big| \sum_{M < n \le M + N} \chi(n) \Big| < 2 \sqrt q \, \log q . $$ {#eq:anch-polya-vinogradov}
若$\chi$是本原的，因子$2$可以省去。
:::

::: proof
*第一步：几何级数。* 设$\chi$本原，并令$S$为和。由@eq:anch-chi-expansion和$|g(\bar\chi)| = \sqrt q$，
$$ |S| \le \frac{1}{\sqrt q} \sum_{a = 1}^{q - 1} \Big| \sum_{M < n \le M + N} e\Big( \frac{an}{q} \Big) \Big| \le \frac{1}{\sqrt q} \sum_{a = 1}^{q - 1} \frac{1}{\sin(\pi a/q)} , $$ {#eq:anch-pv-first}
因为对$n$求和，和的绝对值至多为$\frac{2}{|1 - e(a/q)|} = \frac{1}{\sin(\pi a/q)}$。

*第二步：一个积分。* 函数$\frac{1}{\sin \pi x}$在$(0, 1)$上是凸函数。因此，它在$\frac aq$处的值不超过以$\frac1q$为中点、长度为该区间的平均值。函数的积分是$\frac1\pi \log \tan \frac{\pi x}{2}$，所以
$$ \sum_{a = 1}^{q - 1} \frac{1}{\sin(\pi a/q)} \le q \int_{1/2q}^{1 - 1/2q} \frac{dx}{\sin \pi x} = \frac{2q}{\pi} \log \cot \frac{\pi}{4q} < \frac{2q}{\pi} \log \frac{4q}{\pi} , $$
因为当$0 < y < \frac\pi2$时，$\cot y < \frac1y$。所以
$$ |S| < \frac{2}{\pi} \sqrt q \, \log \frac{4q}{\pi} . $$ {#eq:anch-pv-sharp}
这小于$\sqrt q \, \log q$，因为$\frac2\pi \log \frac4\pi < 0.154$，且对$q \ge 2$，$(1 - \frac2\pi) \log q > 0.25$。

*第三步：其他特征。* 设模$f$的本原特征$\chi^*$诱导出$\chi$。由于$\chi \neq \chi_0$，有$f > 1$。令$r$为整除$q$但不整除$f$的素数的乘积。则若$\gcd(n, r) = 1$有$\chi(n) = \chi^*(n)$，否则$\chi(n) = 0$。由@prop:arf-mobius-sum，
$$ \sum_{M < n \le M + N} \chi(n) = \sum_{e \mid r} \mu(e) \chi^*(e) \sum_{M/e < m \le (M + N)/e} \chi^*(m) . $$
共有$2^{\omega(r)}$个因数$e$，其中$\omega(r)$是$r$中素数的个数，第二步给出了每个内和的界。此外$\frac{2^{\omega(r)}}{\sqrt r} = \prod_{p \mid r} \frac{2}{\sqrt p} \le \frac{2}{\sqrt2} \cdot \frac{2}{\sqrt3} < 2$，因为对应$p \ge 5$的因子都小于$1$。所以总和小于$2 \sqrt r \sqrt f \log f \le 2 \sqrt q \log q$，因为$rf$整除$q$。
:::

::: figure fig:anch-polya-vinogradov {fig=t3-anch-polya-vinogradov width=0.95}
$\sum_{n \le x} \big( \frac{n}{1009} \big)$在$0 \le x \le 1009$上的和，两种尺度。左图：虚线在$\pm\sqrt{1009} = \pm 31.8$处，绝对值最大为$18$。右图：点线在$\pm\sqrt q \log q = \pm 219.7$处。
:::

这个界只对长度满足$N > \sqrt q \log q$的区间$N$有意义。对$q = 100003$，界是$3640.8$，而真实的最大绝对值是$263$。因子$\log q$可能过大，但对本原$\chi$，某些部分和能达到$\frac{\sqrt q}{2\pi}$（@exr:anch-lower-sum）。

::: check chk:anch-gauss-sums
1. 设$\chi$为模$12$的本原特征。不直接加四个复数，求$g(\chi)$。
2. 设$\chi$模$q$本原，且$\chi(-1) = -1$。证明$\sum_a \chi(a) \cos \frac{2\pi a}{q} = 0$。
:::
