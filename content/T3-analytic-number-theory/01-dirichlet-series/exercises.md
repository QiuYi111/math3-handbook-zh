---
title: 练习
---

::: exercise exr:ands-abscissas {level=1}
对$a_n = (-1)^n$、$a_n = \log n$和$a_n = 2^{-n}$这三种情形，各自求出相应级数的$\sigma_c$和$\sigma_a$。
:::

::: exercise exr:ands-squarefree-series {level=1}
设$\lambda(n) = (-1)^{\Omega(n)}$，其中$\Omega(n)$将素因数按重数计算。用欧拉乘积求出$\mu(n)^2$和$\lambda(n)$的级数。这两个级数的乘积各是什么？这说明关于$\mu^2 * \lambda$的什么？
:::

::: exercise exr:ands-sqrt-sum {level=1}
证明：对$x \ge 1$，有$\sum_{n \le x} \sqrt n = \frac23 x^{3/2} + O(\sqrt x)$。对$x = 100$比较两边。
:::

::: exercise exr:ands-loglog {level=1}
证明：对$x \ge 2$，有$\sum_{2 \le n \le x} \frac{1}{n \log n} = \log \log x + c + O\big( \frac{1}{x \log x} \big)$，其中$c$为常数。使用@eq:ands-harmonic和$f(t) = \frac{1}{\log t}$。
:::

::: exercise exr:ands-gap {level=2}
对每个满足$0 \le \delta \le 1$的$\delta$，找出一个狄利克雷级数，使其满足$\sigma_a - \sigma_c = \delta$。提示：把两个你熟悉的级数相加。
:::

::: exercise exr:ands-growth {level=2}
假设$\sum a_n$发散，因此$\sigma_c \ge 0$成立。令$A(x) = \sum_{n \le x} a_n$。证明$\sigma_c = \limsup_{x \to \infty} \frac{\log \lvert A(x) \rvert}{\log x}$，其中$\log 0 = -\infty$。为何该公式在$a_n = 2^{-n}$时不成立？
:::

::: exercise exr:ands-phi-mean {level=2}
1. 证明：$\frac{\varphi(n)}{n}$在不超过$x \ge 2$时的平均值是$\frac{6}{\pi^2}$，误差为$O(\frac{\log x}{x})$。
2. 用部分求和法求$\sum_{n \le x} \varphi(n)$，误差为$O(x \log x)$。
:::

::: exercise exr:ands-two-omega-sum {level=2}
1. 证明 $2^{\omega(n)} = \sum_{d^2 \mid n} \mu(d)\, \tau(\frac{n}{d^2})$。
2. 证明 $\sum_{n \le x} 2^{\omega(n)} = \frac{6}{\pi^2}\, x \log x + O(x)$ 对于 $x \ge 2$。
3. 求出下一项，误差为$O(\sqrt x \log x)$。
:::

::: exercise exr:ands-circle {level=2}
用@fig:ands-circle的平方证明@prop:ands-circle。给出误差的常数。
:::

::: exercise exr:ands-omega-mean {level=2}
证明：对$x \ge 2$，$\omega(n)$在$n \le x$上的平均值是$\log \log x + B + O(\frac{1}{\log x})$。
:::

::: exercise exr:ands-turan {level=3}
证明图兰定理：对于几乎所有的$n \le x$，$\omega(n)$与$L = \log \log x$的差至多为$L^{3/4}$。例外数除以$x$趋于0。

1. 证明：在$P = \sum_{p \le x} \frac1p$时，有$\sum_{n \le x} \omega(n)^2 \le x (P^2 + P)$。
2. 证明 $\sum_{n \le x} (\omega(n) - L)^2 = O(xL)$ 对于 $x \ge 16$。
3. 数出满足$\lvert \omega(n) - L \rvert > L^{3/4}$的$n \le x$的个数。
:::

::: exercise exr:ands-lcm {level=3}
由 T1（@exr:cheb-lcm）得 $\log \operatorname{lcm}(1, 2, \dots, n) = \psi(n)$。仅使用@eq:ands-mertens-first中的第一个公式，求出常数$0 < c < C$，使其对所有充分大的$n$满足$cn \le \psi(n) \le Cn$。提示：观察$\frac nK$与$n$之间的整数。
:::

::: exercise exr:ands-tau-size {level=3}
1. 设 $0 < \delta < 1$。证明 $\tau(n) \le n^\delta \big( 1 + \frac{1}{\delta \log 2} \big)^{2^{1/\delta}}$。提示：$\frac{\tau(n)}{n^\delta}$是关于素数的乘积，且满足 $p^\delta \ge 2$ 的因子至多为 1。
2. 证明 $\log \tau(n) \le (1 + o(1))\, \log 2 \cdot \frac{\log n}{\log \log n}$ 对于 $n \to \infty$。
3. 证明前若干个质数的乘积可达到这一规模。
:::

::: exercise exr:ands-zeros {level=3}
1. 设$F(s) = \sum a_n n^{-s}$在某处收敛。假设对无穷多个实部满足$\sigma_k > \sigma_a + 1$且$\sigma_k \to \infty$的$s_k$，都有$F(s_k) = 0$。证明所有$a_n$均为 0。
2. 用$1 - 2^{-s}$证明半平面内无穷多个零点仍不够。
:::

::: exercise exr:ands-dirichlet-paper {level=4 source=dirichlet1849}
阅读资料中关于如何求出$\tau(n)$和$\varphi(n)$的平均值的内容。撰写一份包含以下部分的报告。

1. 将它对$\tau$的证明与我们的证明进行比较。@lem:ands-hyperbola中的每一步在何处出现？
2. 将$n$除以$1, 2, \dots, n$。在这些$d$中，哪一部分的余数小于$\frac d2$？用$D(2n)$和$D(n)$说明它趋于$2 - 2 \log 2 = 0.6137$，并给出误差项。
:::

::: exercise exr:ands-mertens-paper {level=4 source=mertens1874}
梅滕斯并未使用我们两个加权平均值。他的方法从级数$\sum_p p^{-1-\delta}$及其部分$p > x$开始。

1. 用@eq:ands-mertens-first证明，对于固定的$x \ge 2$和$\delta \to 0$，有$\sum_{p > x} \frac{1}{p^{1 + \delta}} = \int_x^\infty \frac{dt}{t^{1 + \delta} \log t} + O(\frac{1}{\log x})$。
2. 证明这个积分等于 $-\log \delta - \log \log x - \gamma + o(1)$。使用 @eq:ands-mean-h。
3. 得出@lem:ands-mertens-constant。
4. 请阅读原始资料，说明它是怎样求出欧拉常数的，以及对误差给出了什么上界。
:::

::: exercise exr:ands-circle-error {level=2 compute=true}
设$E(x)$为满足$a^2 + b^2 \le x$的格点数减去$\pi x$。对所有满足$x \le 10^6$的整数计算$E(x)$。输出$\lvert E(x) \rvert\, x^{-1/2}$和$\lvert E(x) \rvert\, x^{-1/4}$的最大值，以及$E^2$在$10^k$以内的均值的平方根。你看到的是$x$的多少幂？
:::

::: exercise exr:ands-lean {level=2 lean=true}
在Lean中证明：对$n \ge 1$，有$\sum_{d \mid n} \Lambda(d) = \log n$（在Mathlib中查找）。然后证明梅滕斯第一定理的第一步：$\sum_{n \le N} \log n = \sum_{d \le N} \Lambda(d) \lfloor \frac Nd \rfloor$。
:::

## 谈谈它

- 说明给朋友一个原因：尽管无穷多个 $n$ 只有两个因数，但 $\tau(n)$ 的平均值却在增长。
- 你教学生部分求和，而他们已知分部积分法。你会画哪一幅图？先计算哪一个和？
- 项目：选择一个表中未列出的数论函数，例如将 $n$ 表示为三个因子乘积的方法数。求出其级数，猜测其平均值，并用程序验证该猜测。
