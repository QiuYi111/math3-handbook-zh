---
title: 两个应用
---

## 一个质数加上一个无平方因子的数

是否每个数都能写成一个质数加上一个不能被任何平方数$d^2 > 1$整除的数？取$n = 20$，减去各质数，得到$18, 17, 15, 13, 9, 7, 3, 1$，其中只有$18$和$9$能被这样的平方数整除。所以共有$6$种写法。对于大的$n$，我们应期望有多少种写法？

设$\ell$为质数。若$p \equiv n \pmod{\ell^2}$成立，则$\ell^2$整除$n - p$。若$\ell$不整除$n$，则这是包含无穷多个质数的$\ell(\ell - 1)$个类之一。所以会损失$\frac{1}{\ell(\ell - 1)}$的质数。若$\ell$整除$n$，则$\ell^2 \mid n - p$仅在$p = \ell$时可能，因此没有质数损失。

::: theorem thm:ansg-prime-squarefree (一个质数加上一个无平方因子的数)
设$R(n)$为满足$p < n$且$n - p$无平方因子的质数个数。对每个$A > 0$及所有$n \ge 3$
$$ R(n) = S(n) \operatorname{li}(n) + O_A\Big( \frac{n}{(\log n)^A} \Big) , \qquad S(n) = \prod_{p \nmid n} \Big( 1 - \frac{1}{p(p - 1)} \Big) \ge 0.3739 . $$ {#eq:ansg-prime-squarefree}
所以每个充分大的$n$都是一个质数与一个无平方因子的数之和。
:::

::: proof
我们可以假设$A \ge 1$，且$n$很大。如同@cor:ands-squarefree的证明，数$\mu(m)^2$是所有满足$d^2 \mid m$的$d$对应的$\mu(d)$之和。所以
$$ R(n) = \sum_{p < n} \mu(n - p)^2 = \sum_{d < \sqrt n} \mu(d) \; \# \{ p < n : p \equiv n \; (\operatorname{mod} d^2) \} . $$

*整除$n$的质数。* 这样的质数至多有$\frac{\log n}{\log 2}$个。我们把它们从左边略去，误差为$O(\log n)$。对其余的$p$，若$d$与$n$有公因子质数，它就会整除$p$，这是不可能的。所以只剩下满足$\gcd(d, n) = 1$的$d$。设$N(d)$为满足$p \nmid n$和$p \equiv n \pmod{d^2}$的$p < n$的个数。

*大的$d$。* 设$y = (\log n)^{2A}$。满足$d^2 \mid m$的数$m < n$至多有$\frac{n}{d^2}$个，所以$N(d) \le \frac{n}{d^2}$。这些$d$至多贡献$n \sum_{d > y} d^{-2} \le \frac{2n}{y}$。

*小的$d$。* 当$d \le y$时，模数$d^2$至多为$(\log n)^{4A}$。所以@thm:ansg-siegel-walfisz以指数$4A$适用，并且$N(d) = \frac{\operatorname{li}(n)}{\varphi(d^2)} + O_A\big( n e^{-\kappa \sqrt{\log n}} + \log n \big)$。这$y$个误差加起来为$O_A\big( \frac{n}{(\log n)^A} \big)$。主项给出$\operatorname{li}(n)$乘以$d \le y$上满足$\gcd(d, n) = 1$的$\frac{\mu(d)}{\varphi(d^2)}$之和。

*完全和。* 我们有$\varphi(d^2) = d \varphi(d)$。此外，对于无平方因子的$d$，有$\varphi(d) \ge \sqrt{d/2}$，因为对$p \ge 3$有$p - 1 \ge \sqrt p$。所以$d > y$的项至多贡献$\sqrt 2 \sum_{d > y} d^{-3/2} = O(y^{-1/2}) = O\big( (\log n)^{-A} \big)$。由@thm:ands-euler-product，完全和等于乘积$S(n)$。这就证明了该公式。

*因子。* 乘积$S(n)$至少等于所有质数上的乘积，即$0.373956\dots$。又因为$\operatorname{li}(n) \sim \frac{n}{\log n}$；取$A = 2$时，当$n$大时主项占优。
:::

$p = 2$的因子是$\frac12$。所以在考虑其他质数之前，偶数的方式数大约是奇数的两倍。$10$的所有幂的因子都是$S(10) = 0.787275$。数$10^6 + 3$是质数，它的因子是$0.373956$。@fig:ansg-prime-squarefree展示了所有$n \le 1200$的情况。

| $n$ | $10^3$ | $10^4$ | $10^5$ | $10^6$ | $10^6 + 3$ |
|---|---|---|---|---|---|
| 写法数$R(n)$ | $138$ | $973$ | $7580$ | $61842$ | $29304$ |
| $S(n) \operatorname{li}(n)$ | $139.0$ | $980.2$ | $7580.5$ | $61900.7$ | $29402.9$ |

::: figure fig:ansg-prime-squarefree {fig=t3-ansg-prime-squarefree width=0.95}
把$n \le 1200$写成质数加无平方因子的数的方法数（点），以及主项$S(n) \operatorname{li}(n)$（叉号，每 17 个$n$取一个）。两个宽带分别是偶数和奇数。$3$和$5$的因子把它们进一步分开。
:::

该证明没有给出$n_0$，使得从它起$R(n) > 0$，因为它使用了指数为$4A$的@thm:ansg-siegel-walfisz。计算机求得$R(n) > 0$对所有从$3$到$2000$的$n$都成立。

该证明只需对$d$不超过$\log n$的幂时用到模$d^2$的类。对更大的$d$，不带质数的界就够了。该定理的许多应用都采取这种形式（@exr:ansg-totient-mean，@exr:ansg-shifted-squarefree）。

## 一个类中的最小素数

由 Dirichlet 定理，每个满足$\gcd(a, q) = 1$的类$a$都包含质数。要等多久才能等到第一个？

::: corollary cor:ansg-least-prime (一个类中的最小素数)
对每个$\varepsilon > 0$，都存在数$K(\varepsilon)$，使得对所有$q \ge 1$和$\gcd(a, q) = 1$，满足$p \equiv a \pmod q$的最小质数满足
$$ p \le K(\varepsilon) \, \exp(q^\varepsilon) . $$ {#eq:ansg-least-prime}
对于 $\varepsilon \le \frac12$，这个证明无法计算 $K(\varepsilon)$。
:::

::: proof
设$A = \frac1\varepsilon$，$x = \exp(q^\varepsilon)$，从而使$q = (\log x)^A$。若$q$大到使$x \ge 3$，则@thm:ansg-siegel-walfisz给出一个只依赖于$\varepsilon$的常数$K_1$，满足
$$ \theta(x; q, a) \ge \frac{x}{\varphi(q)} - K_1 x e^{-\kappa \sqrt{\log x}} \ge \frac xq \Big( 1 - K_1 q \, e^{-\kappa q^{\varepsilon/2}} \Big) . $$
最后一个括号当$q \to \infty$时趋近于$1$。因此存在一个$q_0(\varepsilon)$，使得对所有$q \ge q_0(\varepsilon)$都有$\theta(x; q, a) > 0$，且该类包含一个素数$p \le x$。对于具有$q < q_0(\varepsilon)$的有限多个类，我们使用@thm:anpr-dirichlet，并取$K(\varepsilon)$足够大。
:::

这与实际相差很远。对$q = 100$，有$40$个类，其最小质数中最大的是$487$。对$q = 163$，它是$4451$，略大于$q \log^2 q = 4229.2$。@fig:ansg-least-prime展示了对所有$q \le 300$的情况。

::: figure fig:ansg-least-prime {fig=t3-ansg-least-prime width=0.95}
对从$3$到$300$的每个$q$：与$q$互质的各类中最小质数的最大值（点），以及函数$q \log^2 q$（虚线）。$298$个点中有$18$个位于曲线上方。
:::

广义黎曼假设对$q \ge 2$给出界$O(q^2 \log^4 q)$，其中常数可计算（@cor:anxf-grh-progressions）。Yu. V. Linnik 在不用任何假设的情况下证明，最小质数至多是$q$某个固定幂次的常数倍[@linnik1944]。

::: check chk:ansg-applications
1. 以所有可能的方式把$n = 30$写成一个质数加一个无平方因子的数。与$S(30) \operatorname{li}(30)$比较，其中$S(30) = 0.944731$，$\operatorname{li}(30) = 11.98$。
2. 为何不能在第一个证明中对所有$d < \sqrt n$都使用@thm:ansg-siegel-walfisz？
3. 若$\varepsilon > \frac12$，为什么可以在@cor:ansg-least-prime中计算常数$K(\varepsilon)$？利用第 8.6 节的一条注记。
:::
