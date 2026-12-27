---
title: 莫比乌斯函数
---

$\mu(n)$的值为$1$、$-1$和 0。到$10^6$为止，有 607 926 个数满足$\mu(n) \ne 0$。两种符号几乎抵消：和为 212。

::: definition def:anpt-mertens-function (梅滕斯函数)
**梅滕斯函数**是指对实数$x \ge 1$定义的$M(x) = \sum_{n \le x} \mu(n)$。
:::

| $x$ | $M(x)$ | $\lvert M(y) \rvert$ 的最大值（$y \le x$） | $\sum_{n \le x} \frac{\mu(n)}{n}$ | $\sum_{n \le x} \frac{\Lambda(n) - 1}{n}$ |
| --- | --- | --- | --- | --- |
| $10$ | $-1$ | 2 | $0.090476$ | $-1.234318$ |
| $10^2$ | $1$ | 4 | $0.031132$ | $-1.201753$ |
| $10^3$ | $2$ | 12 | $0.004412$ | $-1.156719$ |
| $10^4$ | $-23$ | 43 | $-0.002083$ | $-1.152967$ |
| $10^5$ | $-48$ | 132 | $-0.000487$ | $-1.153884$ |
| $10^6$ | $212$ | 368 | $0.000201$ | $-1.154834$ |

第四列似乎趋于 0，最后一列趋于一个接近$-1.1544$的数。与$2\gamma = 1.154431\ldots$比较。

::: theorem thm:anpt-mobius (包含$\mu$和$\Lambda$的三个和式)
(a) $x \to \infty$时，$M(x) = o(x)$。

(b) 级数$\sum_{n = 1}^\infty \frac{\mu(n)}{n}$收敛，其和为 0。

(c) 级数$\sum_{n = 1}^\infty \frac{\Lambda(n) - 1}{n}$收敛，其和为$-2\gamma$。
:::

::: proof
(a) 这些数$a_n = 1 + \mu(n)$是 0、1 或 2，所以$a_n \ge 0$和$A(x) = \lfloor x \rfloor + M(x) = O(x)$。由@prop:ands-first-series，级数$F(s) = \zeta(s) + \frac{1}{\zeta(s)}$收敛。在@lem:anpt-log-derivative的证明中我们看到，$g(s) = (s - 1)\, \zeta(s)$在包含所有满足$\sigma \ge 1$的$s$的开集$U$上没有零点。所以$\frac{1}{\zeta(s)} = \frac{s - 1}{g(s)}$在$U$上全纯，$F(s) - \frac{1}{s - 1}$也是如此。由@thm:anpt-tauberian得$\lfloor x \rfloor + M(x) \sim x$。所以$\frac{M(x)}{x} \to 0$。

(b) 先证明级数收敛。用项$\mu(n)$和函数$\frac1t$作分部求和，得$\sum_{n \le x} \frac{\mu(n)}{n} = \frac{M(x)}{x} + \int_1^x \frac{M(t)}{t^2}\, dt$。由 (a)，第一项趋于 0。由@thm:anpt-tauberian的 (a) 部分，取$a_n = \mu(n)$和$c = 0$，积分收敛：这一部分不需要符号，且$\frac{1}{\zeta(s)}$在$U$上全纯。

现在看这个值。我们知道级数$\sum \mu(n) n^{-s}$在$s = 1$处收敛。由@thm:ands-convergence，它在$[1, 2]$中的实数$s$上一致收敛，所以其和在那里连续。对$s > 1$，和为$\frac{1}{\zeta(s)}$。所以$\sum \frac{\mu(n)}{n} = \lim_{s \to 1} \frac{1}{\zeta(s)} = 0$。

(c) 设$a_n = \Lambda(n) - 1$。则$A(x) = \psi(x) - \lfloor x \rfloor = O(x)$，级数为$-\frac{\zeta'(s)}{\zeta(s)} - \zeta(s)$。由@lem:anpt-log-derivative，它在包含所有满足$\sigma \ge 1$的$s$的开集上全纯，且在 1 处的值为$-2\gamma$。所以@thm:anpt-tauberian的 (a) 部分在$c = 0$时适用，且$\int_1^\infty \frac{A(t)}{t^2}\, dt$收敛。由素数定理，还有$\frac{A(x)}{x} \to 0$。与 (b) 一样，分部求和表明级数收敛，@thm:ands-convergence表明其和是当$s \to 1$时函数的极限$-2\gamma$。
:::

::: pitfall pit:anpt-abel
在 (b) 和 (c) 中，顺序很重要。$s \to 1$时的极限$\frac{1}{\zeta(s)} \to 0$并不能说明$\sum \frac{\mu(n)}{n}$收敛。对$a_n = (-1)^{n + 1}$，函数$\sum a_n n^{-s}$在$s \to 0$时趋于$\frac12$，但级数$1 - 1 + 1 - \cdots$发散。只有在知道级数收敛后，函数的值才给出和。
:::

## 反过来

定理的每一部分都能推出素数定理，所以这些陈述都同样强。

假设 (c)，并设$L(x) = \sum_{n \le x} \frac{\Lambda(n) - 1}{n}$，其极限为$\ell$。用函数$t$作分部求和，得$\psi(x) - \lfloor x \rfloor = x L(x) - \int_1^x L(t)\, dt$。右边两项都是$\ell x + o(x)$。所以$\psi(x) \sim x$。$\ell$的值不起作用。同样，$M(x) = x\, m(x) - \int_1^x m(t)\, dt$且$m(x) = \sum_{n \le x} \frac{\mu(n)}{n}$，所以 (b) 推出 (a)。

从 (a) 到$\psi(x) \sim x$的这一步更长，因为$\mu$和$\Lambda$是不同的函数。桥梁是恒等式
$$ \Lambda(n) - 1 = \sum_{ab = n} \mu(a)\, f(b) - 2\gamma\, \varepsilon(n) , \qquad f = \log - \tau + 2\gamma , $$ {#eq:anpt-mobius-bridge}
其中对$n > 1$有$\varepsilon(1) = 1$和$\varepsilon(n) = 0$。它成立是因为$\mu * \log = \Lambda$、$\mu * \tau = \mathbf{1}$和$\mu * \mathbf{1} = \varepsilon$。由@eq:ands-log-factorial和@thm:ands-divisor，$f(b)$到$x$的和只有$O(\sqrt x)$。所以双曲法（@lem:ands-hyperbola）可以同时利用$\mu$的小和与$f$的小和。你在@exr:anpt-mobius-to-psi中完成这一步。

## M(x) 多小？

表中给出了六个$M(x)$的值，而@fig:anpt-mobius给出了到$10^6$为止的所有值。

::: figure fig:anpt-mobius {fig=t3-anpt-mobius width=0.95}
$x \le 10^6$时的梅滕斯函数$M(x)$，以及曲线$\sqrt x$和$-\sqrt x$（虚线）。在这个范围内，对所有$x > 1$都有$\lvert M(x) \rvert < \sqrt x$。
:::

这张图显示的信息远多于$M(x) = o(x)$。我们能得出什么结论？如果对每个$\varepsilon > 0$都有界$M(x) = O_\varepsilon(x^{1/2 + \varepsilon})$，就说明积分$\frac{1}{\zeta(s)} = s \int_1^\infty M(x)\, x^{-s - 1}\, dx$在$\sigma > \frac12$时收敛。那么$\zeta(s)$在那里就没有零点。这就是黎曼猜想，目前还没有人证明。第 12 章会再次讨论$M(x)$，并说明到$10^6$为止的表格只能作为薄弱的证据。

::: check chk:anpt-mobius
1. 手算求 $M(10)$ 和 $\sum_{n \le 10} \frac{\mu(n)}{n}$。
2. $\mu(n)$的平均值为 0。这对具有偶数个素因子和具有奇数个素因子的无平方因子数说明了什么？
3. 如果在 (c) 中把$\Lambda(n) - 1$换成$\Lambda(n) - 1 - \mu(n)$，会得到哪个常数？
:::
