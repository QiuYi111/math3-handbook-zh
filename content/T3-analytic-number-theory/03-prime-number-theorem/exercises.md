---
title: 练习
---

::: exercise exr:anpt-prime-sum {level=1}
证明$\sum_{p \le x} p \sim \frac{x^2}{2 \log x}$。
:::

::: exercise exr:anpt-log-square {level=1}
证明对$x \ge 2$，$\int_2^x \frac{dt}{\log^2 t} = \frac{x}{\log^2 x} + O\big( \frac{x}{\log^3 x} \big)$。
:::

::: exercise exr:anpt-doubling {level=1}
证明$\pi(2x) - \pi(x) \sim \pi(x)$。
:::

::: exercise exr:anpt-powers-of-two {level=1}
对所有充分大的$n$，在$p_n$与$p_{n + 1}$之间是否存在 2 的幂？
:::

::: exercise exr:anpt-transfer-log {level=2}
设对$x \ge 2$，$\psi(x) = x + O\big( \frac{x}{\log^2 x} \big)$。证明$\pi(x) = \operatorname{li}(x) + O\big( \frac{x}{\log^3 x} \big)$。
:::

::: exercise exr:anpt-minus-one {level=2}
第七章证明了比$\pi(x) = \operatorname{li}(x) + O\big( \frac{x}{\log^3 x} \big)$更多的内容。假设它成立，并设$a$为实数。

1. 证明当$x$充分大时，$\pi(x) - \frac{x}{\log x - a} = (1 - a) \frac{x}{\log^2 x} + O_a\big( \frac{x}{\log^3 x} \big)$。哪个$a$最好？
2. 对$x = 10^6$和$10^{12}$，将$a = 1$与勒让德的值$a = 1.08366$比较。
:::

::: exercise exr:anpt-dense {level=2}
证明：当$p$、$q$为质数时，分数$\frac pq$在正实数中稠密。
:::

::: exercise exr:anpt-reciprocal-log {level=2}
1. 证明$\sum_p \frac{1}{p \log p}$收敛。
2. 证明$p > x$的部分为$\sim \frac{1}{\log x}$。到$10^7$的和为$1.5746$。估计整个和。
:::

::: exercise exr:anpt-mobius-to-psi {level=2}
假设$M(x) = o(x)$。用@eq:anpt-mobius-bridge和@lem:ands-hyperbola证明$\psi(x) \sim x$。提示：先对固定的$z$，取$b \le z$。
:::

::: exercise exr:anpt-k-primes {level=2}
设$k \ge 1$固定，设$\pi_k(x)$为满足$n \le x$且能写成$k$个素数乘积的数的个数，其中可以有相同的素数。证明$\pi_k(x) \sim \frac{x\, (\log \log x)^{k - 1}}{(k - 1)!\, \log x}$。

提示：用最大的素数$q$写出$n = mq$，并证明$\frac xm \ge x^{1/k}$。
:::

::: exercise exr:anpt-newman-power {level=3}
设$a_n \to 0$，并对$\lvert w \rvert < 1$，设$f(w) = \sum_{n = 0}^\infty a_n w^n$。假设$f$可以延拓为包含开单位圆盘和点 1 的某个开集上的全纯函数。证明$\sum a_n$收敛于$f(1)$。

提示：使用小圆$\lvert w - 1 \rvert = R$和因子$w^{-N} \frac{(w - w_+)(w - w_-)}{R^2}$，其中$w_+$和$w_-$是该圆上满足$\lvert w \rvert = 1$的两点。
:::

::: exercise exr:anpt-liouville {level=3}
设$\lambda(n) = (-1)^{\Omega(n)}$如@exr:ands-squarefree-series所示，并设$L(x) = \sum_{n \le x} \lambda(n)$。用两种方法证明$L(x) = o(x)$：用@thm:anpt-tauberian，以及用$\lambda(n) = \sum_{d^2 \mid n} \mu(\frac{n}{d^2})$和$M(x) = o(x)$。
:::

::: exercise exr:anpt-one-sided {level=3}
设 $a_n$、$F$ 和 $c$ 满足 @thm:anpt-tauberian 的假设，但不包含第 (b) 部分的条件。

1. 证明：若所有$a_n$都是实数且$a_n \ge -1$，则$\frac{A(x)}{x} \to c$。
2. 对满足对所有$n$都有$\lvert a_n \rvert \le K$的复数$a_n$，证明同样的结论。
3. @ex:anpt-signs违反了哪个条件？
:::

::: exercise exr:anpt-ordered-products {level=3}
设$h(n)$为@sec:anpt-wiener-ikehara中数的有序乘积的个数，并设$F(s) = \sum h(n) n^{-s}$。

1. 证明：存在唯一实数$\rho > 1$，使$\zeta(\rho) = 2$；且对$\sigma > \rho$，$F(s) = \frac{1}{2 - \zeta(s)}$。
2. 证明 $\zeta(\rho + it) \ne 2$ 对于实数 $t \ne 0$ 成立。提示：观察 $n = 2$ 和 $n = 3$。
3. 推出$\sum_{n \le x} h(n) \sim C x^\rho$，并求出$C$。
:::

::: exercise exr:anpt-elementary {level=4 source=selberg1949}
完成初等证明。设 $R(x) = \psi(x) - x$ 和 $V(u) = e^{-u} R(e^u)$。

1. 证明$\lvert R(x) \rvert \log^2 x \le \sum_{n \le x} \Lambda_2(n)\, \lvert R(\frac xn) \rvert + O(x \log x)$。在$x$处以及所有$\frac xm$处使用@eq:anpt-selberg-lambda。
2. 将$\Lambda_2(n)$替换为$2 \log n$，将求和改为积分：对$\xi \ge 1$有$\xi^2 \lvert V(\xi) \rvert \le 2 \int_0^\xi (\xi - u)\, \lvert V(u) \rvert\, du + O(\xi)$。
3. 证明$\big\lvert \int_a^b V(u)\, du \big\rvert$在$0 \le a < b$内有界。证明$0 \le v \le \log 2$和$u \ge 1$满足$\lvert V(u + v) \rvert \le \lvert V(u) \rvert + v + O(\frac1u)$。
4. 设 $\alpha = \limsup \lvert V(u) \rvert$。证明 $\alpha > 0$会导致矛盾。
5. 阅读源材料，并查看@erdos1949。你每一步的推导分别出现在哪里？
:::

::: exercise exr:anpt-zagier {level=4 source=zagier1997}
1. 源材料有六个步骤和一个分析定理。在本书中找出它们各自的位置。
2. 源材料中用$\sum_p \frac{\log p}{p^s}$代替$-\frac{\zeta'(s)}{\zeta(s)}$。证明两者之差在$\sigma > \frac12$时是全纯的。
3. 源材料用四次幂证明$\zeta(1 + it) \ne 0$。写出这个证明，并与$3 + 4 \cos \alpha + \cos 2\alpha \ge 0$比较。
4. 源如何处理靠近$\pm iR$的路径部分？补充缺失的细节。
:::

::: exercise exr:anpt-count-program {level=2 compute=true}
将@alg:anpt-prime-count写成一个程序，用@sec:anpt-opening中的表格测试它，并计算$\pi(10^{10})$。统计$x = 10^8$和$x = 10^{10}$所需的减法次数。
:::

::: exercise exr:anpt-lean {level=2 lean=true}
Mathlib 中包含素数定理 `Chebyshev.isEquivalent_theta_id`，以及 $\psi(x) - \theta(x)$ 的一个界 `Chebyshev.abs_psi_sub_theta_le_sqrt_mul_log`。在 Lean 中证明 $\theta(x) \sim x$ 推出 $\psi(x) \sim x$。
:::

## 谈谈它

- 向朋友解释：素数可以一个接一个地不规则，但在平均意义下是有规律的。
- 你在研讨会上只有十分钟讲这个证明。哪一步你完整地讲，哪些步骤你只陈述？
- 项目：取形式为$4n + 1$的素数，或素数对$p, p + 2$。像高斯一样猜测其密度，并用程序检验你的猜想。本章的方法能证明哪些猜想？
