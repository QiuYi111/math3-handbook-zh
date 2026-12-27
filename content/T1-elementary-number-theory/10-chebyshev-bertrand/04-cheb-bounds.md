---
title: 切比雪夫界限
---

$\pi(x)$的上界需要用到$\theta(x)$的上界，即不超过$x$的所有素数的乘积的对数。对整数$n \geq 1$，这个乘积叫作**素数阶乘**$n\# = \prod_{p \leq n} p$。所以$10\# = 210$，且$\theta(n) = \log n\#$。

::: proposition prop:cheb-primorial (Erdős 对素数阶乘的界)
对每一个$n \geq 1$，都有$n\# < 4^n$。等价地，对每一个实数$x \geq 1$，都有$\theta(x) < x \log 4$。
:::

::: proof
对$n$用数学归纳法。当$n = 1$和$n = 2$时，有$1 < 4$和$2 < 16$。设$n \geq 3$。若$n$是偶数，则$n$不是素数，且$n\# = (n - 1)\# < 4^{n - 1} < 4^n$。若$n = 2m + 1$是奇数，则每个满足$m + 1 < p \leq 2m + 1$的素数$p$都整除$(2m + 1)!$但不整除$m!\,(m + 1)!$。所以这些素数的乘积整除
$$
M = \binom{2m + 1}{m} = \frac{(2m + 1)!}{m!\,(m + 1)!} .
$$
第$2m + 1$行中两个相等的项$\binom{2m + 1}{m}$和$\binom{2m + 1}{m + 1}$之和至多为$2^{2m + 1}$，所以$M \leq 4^m$。由归纳法，$(m + 1)\# < 4^{m + 1}$。所以$n\# \leq (m + 1)\#\, M < 4^{m + 1} 4^m = 4^n$。对实数$x$，把这一结果用于$n = \lfloor x \rfloor$。
:::

@fig:cheb-primorial把$\theta(n)$与这个界作了比较。这个界大约相差$\log 4 = 1.386$倍。$\theta(n)/n$在$n \leq 1000$范围内的最大值是$0.970$，出现在$n = 887$处。

::: figure fig:cheb-primorial {fig=t1-cheb-primorial width=0.85}
函数$\theta(n)$在$n \leq 1000$时的图像（阶梯状），直线$y = n$（虚线），以及@prop:cheb-primorial的界$y = n \log 4$。
:::

## 界限

现在两个方向都成立。我们对整数情形给出它们的陈述。这些常数并非最优，下一条说明会给出更好的常数。

::: theorem thm:cheb-bounds (切比雪夫界限)
对每一个整数 $n \geq 2$，
$$
\frac{\log 2}{2} \cdot \frac{n}{\log n} \leq \pi(n) < 4 \cdot \frac{n}{\log n} .
$$
:::

::: proof
下界。设$N = \binom{2m}{m}$，其中$m \geq 1$。由@prop:cheb-central-primes(1)，$N$是$\pi(2m)$个素数幂的乘积，每个素数的幂都不超过$2m$。所以$N \leq (2m)^{\pi(2m)}$。结合@prop:cheb-central-bounds，
$$
\pi(2m) \geq \frac{\log N}{\log 2m} \geq \frac{2m \log 2 - \log 2m}{\log 2m} \geq \frac{m \log 2}{\log 2m} ,
$$
其中最后一步用了$2^m \geq 2m$。这是偶数$n = 2m$时的断言。当$n = 2m + 1$为奇数时，有$\pi(n) \geq \pi(2m)$和$\log 2m < \log n$，因此只需$(2m \log 2 - \log 2m) \geq (m + 1/2) \log 2$。这就是$2^m/(2m) \geq \sqrt 2$，它对$m \geq 4$成立。奇数的$n \leq 7$都满足$\pi(3) = 2$、$\pi(5) = 3$和$\pi(7) = 4$，都大于下界。

上界。不超过$\sqrt n$的素数最多有$\sqrt n$个。每个满足$\sqrt n < p \leq n$的素数$p$都有$\log p > \frac12 \log n$，所以这样的素数少于$2\theta(n)/\log n$个。结合@prop:cheb-primorial，
$$
\pi(n) < \sqrt n + \frac{2 \theta(n)}{\log n} < \sqrt n + 2 \log 4 \cdot \frac{n}{\log n} .
$$
因为$\log y \leq y/e$对所有$y > 0$成立，取$y = \sqrt n$便得到$\log n \leq (2/e) \sqrt n$，即$\sqrt n \leq (2/e)\, n/\log n$。所以$\pi(n) < (2 \log 4 + 2/e)\, n/\log n$，且$2 \log 4 + 2/e = 3.508\ldots < 4$。
:::

下界常数$\frac12 \log 2 = 0.3466$在$n = 2$处达到。这些是切比雪夫界限最简单的形式。它们表明$\pi(n)$的量级为$n/\log n$：比值$\pi(n) \log n / n$始终介于两个正常数之间。

::: remark rem:cheb-chebyshev-constants
Chebyshev 用$\frac{(30n)!\, n!}{(15n)!\, (10n)!\, (6n)!}$代替了$\binom{2n}{n}$，并证明了$0.92129\, x < \psi(x) < 1.10555\, x$对所有充分大的$x$都成立@chebyshev1852。在更早的一篇论文中，他证明了：如果$\pi(x) \log x / x$趋于一个极限，那么这个极限就是 1。
:::

## 质数定理

@sec:cheb-counting中的表格表明这个比值有极限。

::: remark rem:cheb-pnt
**素数定理**指出
$$
\lim_{x \to \infty} \frac{\pi(x)}{x / \log x} = 1 .
$$
等价形式是$\theta(x)/x \to 1$和$\psi(x)/x \to 1$（@exr:cheb-theta-pi）。另一种形式是$\pi(x)/\operatorname{li}(x) \to 1$，其中$\operatorname{li}(x) = \int_2^x dt/\log t$是对数积分，它把高斯的密度$1/\log t$累加起来。Hadamard 和 de la Vallée Poussin 于 1896 年各自独立地借助复变量黎曼 ζ 函数证明了这一定理 [@hadamard1896; @vallee1896]。Selberg 和 Erdős 于 1949 年找到了初等证明。T3 证明了这一定理。
:::

由第五章，关于 Mertens 函数的命题$M(x)/x \to 0$也等价于素数定理。这个定理不涉及给定的素数之后有多么大的间隔。@sec:cheb-bertrand用中心二项式系数来界定这个间隔。

::: check chk:cheb-bounds
1. 检查@thm:cheb-bounds在$n = 100$和$n = 1000$时是否成立。
2. 证明$\binom{2m + 1}{m} \leq 4^m$对$m = 1, 2, 3$成立。
3. 为什么@thm:cheb-bounds的上界能说明素数的密度为 0，也就是$\pi(n)/n \to 0$？
:::
