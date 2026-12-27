---
title: 练习
---

::: exercise exr:anbv-trivial {level=1}
设 $x \ge 3$ 和 $Q \le \sqrt x$。

1. 统计每一类中的项数，并证明 $\sum_{q \le Q} E^*(x, q) = O(x \log^2 x)$。
2. 使用@thm:anls-brun-titchmarsh，证明总和为$O(x \log x)$。@thm:anbv-bombieri-vinogradov必须节省多少？
:::

::: exercise exr:anbv-from-grh {level=1}
证明广义黎曼假设蕴含@eq:anbv-bombieri-vinogradov，其中$B = A + 2$为某个绝对常数。
:::

::: exercise exr:anbv-totient-sum {level=1}
用关于素数$p \le Q$的欧拉乘积和梅滕斯公式，证明$\sum_{q \le Q} \frac{1}{\varphi(q)} = O(\log Q)$对$Q \ge 2$成立。不要使用@lem:anbv-phi-sum。
:::

::: exercise exr:anbv-zeta-product {level=1}
证明$\prod_p \big( 1 + \frac{1}{p(p - 1)} \big) = \frac{\zeta(2) \zeta(3)}{\zeta(6)}$，并计算$p \le 7$的乘积。
:::

::: exercise exr:anbv-theta-cost {level=2}
1. 统计素数幂，并证明 $0 \le \psi(y; q, a) - \theta(y; q, a) = O(\sqrt x \log x)$ 对于 $2 \le y \le x$ 和所有 $q$ 以及 $a$ 成立。在哪里可以省去对数？
2. 为什么$q = 8$和$a = 1$的差几乎与$q = 1$的差一样大？$q = 8$和$a = 3$的差大约是多少？
:::

::: exercise exr:anbv-abel {level=2}
设$f(q) \ge 0$和$F(t) = \sum_{q \le t} \frac{q}{\varphi(q)} f(q)$。把$\sum_{R < q \le Q} \frac{f(q)}{\varphi(q)}$写成用$F$表示的一个积分。不使用分块，从@thm:anbv-vaughan-mean推出@eq:anbv-large-conductors。
:::

::: exercise exr:anbv-sieve-weight {level=2}
1. 设$q$为无平方因子数。有多少对正整数$(d, d')$的最小公倍数为$q$？
2. 设 $A > 0$ 和 $B = 2A + 15$。证明 $\sum_{q \le Q} \mu(q)^2 3^{\omega(q)} E^*(x, q) = O_A\big( x (\log x)^{-A} \big)$ 对于 $x \ge 3$ 和 $Q \le \sqrt x \, (\log x)^{-B}$ 成立。
:::

::: exercise exr:anbv-squarefree-shift {level=2}
用@cor:anbv-pi-form证明：满足$p - 1$的素数$p \le x$的个数为$\operatorname{li}(x) \prod_p \big( 1 - \frac{1}{p(p - 1)} \big) + O_A\big( x (\log x)^{-A} \big)$。哪些模会出现？
:::

::: exercise exr:anbv-omega-shift {level=2}
证明 $\sum_{p \le x} \omega(p - 1) = \pi(x) \log\log x + O(\pi(x))$ 对于 $x \ge 3$。大于 $x^{1/3}$ 的质因数无需定理。
:::

::: exercise exr:anbv-phi-shift {level=2}
证明对每一个$A > 0$和$x \ge 3$
$$ \sum_{p \le x} \frac{\varphi(p - 1)}{p - 1} = \operatorname{li}(x) \prod_p \Big( 1 - \frac{1}{p(p - 1)} \Big) + O_A\Big( \frac{x}{(\log x)^A} \Big) . $$
:::

::: exercise exr:anbv-almost-all {level=2}
设 $A \ge 1$、$x \ge 3$ 和 $Q \le \sqrt x \, (\log x)^{-2A - 5}$。证明对所有 $q \le Q$，至多有 $O_A\big( Q (\log x)^{-A} \big)$ 个例外，成立 $E^*(x, q) \le \frac{x}{\varphi(q) (\log x)^A}$。
:::

::: exercise exr:anbv-fixed-class {level=2}
假设你只需要求出@thm:anbv-bombieri-vinogradov在$a = 1$中的值。仔细阅读证明过程。哪一步变得简单了？最大值在$a$上消失于何处？为什么在那里没有代价？
:::

::: exercise exr:anbv-least-prime {level=3}
设 $P(q)$ 为满足每个与 $q$ 互素的类中都包含一个素数 $p \le P(q)$ 的最小数。证明存在一个 $B$，使得对于所有 $q \le Q$，至多有 $O\big( \frac{Q}{\log^2 Q} \big)$ 个例外满足 $P(q) \le q^2 (\log q)^B$。用 @exr:anbv-almost-all 与 $A = 2$ 表示 $q$ 介于 $Q_1$ 与 $2Q_1$ 之间的情况。
:::

::: exercise exr:anbv-prime-plus-product {level=3}
设$R(n)$为将$n = p + ab$表示为素数$p$与整数$a, b \ge 1$的方案数。证明对于$n \ge 16$
$$ R(n) = C(n) \, n + O\Big( \frac{n (\log\log n)^2}{\log n} \Big) , \qquad C(n) = \prod_{p \nmid n} \Big( 1 + \frac{1}{p(p - 1)} \Big) \prod_{p \mid n} \Big( 1 - \frac1p \Big) . $$
证明中在哪一点使用了@cor:anbv-pi-form中的$y$？
:::

::: exercise exr:anbv-bdh-asymptotic {level=3}
设$V(x)$为@eq:anbv-bdh在$Q = x$处的左边部分。证明$V(x) = x^2 \log x + O(x^2 \log\log x)$在$x \ge 10$处成立，过程如下。

1. 展开平方。证明$V(x)$等于$\sum \Lambda(m) \Lambda(n)$除以$q \le x$和$m, n \le x$，加上$m \equiv n \pmod q$与$\gcd(mn, q) = 1$，减去$C x^2 \log x$，直到$O(x^2)$。
2. 证明含有$m = n$的项得到$x^2 \log x + O(x^2)$。
3. 证明含有$m \ne n$的项在$2 \sum_{m < n} \Lambda(m) \Lambda(n) \tau(n - m)$中，误差不超过$O(x)$。
4. 用@thm:anbv-titchmarsh法求出每一项$m$的和。
:::

::: exercise exr:anbv-gallagher {level=4 source=gallagher1968}
加拉格尔的笔记证明了该定理，不需要零点，也不需要沃恩的恒等式。

1. 设 $L = L(s, \chi)$，且设 $G$为任意函数。验证 $\frac{L'}{L} = \frac{L'}{L} (1 - LG)^2 + 2L'G - L' L G^2$。
2. 设$x \ge 3$、$1 \le z \le x$和$G(s, \chi) = \sum_{n \le z} \mu(n) \chi(n) n^{-s}$。证明当$\operatorname{Re} s = 1 + \frac{1}{\log x}$和$R \ge 1$时成立。
$$ \sum_{r \le R} \frac{r}{\varphi(r)} {\sum_{\chi \bmod r}}^{\!\!*} \, |1 - L(s, \chi) G(s, \chi)|^2 = O\Big( \Big( 1 + \frac{R^2}{z} \Big) \log^5 x \Big) . $$
3. 阅读笔记。他分别在哪些线上对三个部分进行积分？他需要哪些平均值？与第11.3节的四个和进行比较。
:::

::: exercise exr:anbv-compute {level=2 compute=true}
为$x = 10^7$和$Q = 10, 100, 1000, 3162$制作第11.1节的表格。将它们的份额与$x = 10^6$的份额进行比较。
:::

::: exercise exr:anbv-lean {level=2 lean=true}
在 Lean 中陈述并证明@lem:anbv-reduction的第一个界。设$\chi$为模$q \ge 1$的狄利克雷特征。和$\sum_{n \le N} \Lambda(n) \chi(n)$与和$\sum_{n \le N} \Lambda(n) \chi^*(n)$之差至多为$\Lambda(n)$对所有不与$q$互素的$n \le N$求和。
:::

## 谈谈它

- “对$q$取平均”可能掩盖一个坏的模数。哪些应用会受到坏模数的干扰，哪些不会？
- 广义黎曼假设和该定理对误差和达到相同的指数$\frac12$。它们各自说出了对方没有说的什么？
- 项目：只计算$a = 1$在模数大于$\sqrt x$时的误差。这个和与最大误差之和相比增长得怎样？
