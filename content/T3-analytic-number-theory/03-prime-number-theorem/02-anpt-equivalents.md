---
title: 一个定理的多种形式
---

函数$\pi(x)$对每个质数计数，权重为1。函数$\psi(x) = \sum_{n \le x} \Lambda(n)$对$p$的幂计数，权重为$\log p$。它的主项是$x$，狄利克雷级数是$-\frac{\zeta'(s)}{\zeta(s)}$。所以我们先对$\psi$证明定理，再推广到一般情形。

## 四个陈述

在$x = 10^6$处，有$\psi(x) = 999\,586.60$和$\theta(x) = 998\,484.18$。两者之差约为$1102$，离$\sqrt x = 1000$不远。一般地，质数$p \le x$在$x$以内有$\big\lfloor \frac{\log x}{\log p} \big\rfloor$个幂，所以它在$\psi(x)$中的总权重至多为$\log x$。利用$x \ge 2$时的$\pi(x) \le \frac{4x}{\log x}$（@thm:cheb-bounds），以及实数$x$时的@ex:ands-theta-pi，可得
$$ 0 \le \psi(x) \le \pi(x) \log x \le 4x . $$ {#eq:anpt-psi-bound}
只有$p \le \sqrt x$的质数在$x$以内有平方。所以当$x \ge 4$时
$$ 0 \le \psi(x) - \theta(x) \le \pi(\sqrt x) \log x \le \frac{4 \sqrt x}{\log \sqrt x} \log x = 8 \sqrt x , $$ {#eq:anpt-psi-theta}
当$x < 4$时，差为0。

::: proposition prop:anpt-equivalents (素数定理的形式)
设$p_n$为第$n$个质数。对$x \to \infty$和$n \to \infty$，下列陈述等价。

(a) $\pi(x) \sim \frac{x}{\log x}$.

(b) $\theta(x) \sim x$.

(c) $\psi(x) \sim x$.

(d) $p_n \sim n \log n$.
:::

::: proof
由@ex:ands-theta-pi，$\frac{\theta(x)}{x} = \frac{\pi(x) \log x}{x} + O\big( \frac{1}{\log x} \big)$。所以（a）与（b）等价。由@eq:anpt-psi-theta，$\frac{\psi(x)}{x} = \frac{\theta(x)}{x} + O\big( \frac{1}{\sqrt x} \big)$。所以（b）与（c）等价。

假设（a），取$x = p_n$。则$\pi(p_n) = n$，所以$n = \frac{p_n}{\log p_n} (1 + o(1))$。对此式取对数，得$\log n = \log p_n - \log \log p_n + o(1)$。所以$\log n \sim \log p_n$。两个关系式相乘，得$n \log n \sim p_n$。

假设（d）。对于$x \ge 2$，令$n = \pi(x)$，因此得到$p_n \le x < p_{n + 1}$。两端都是$\sim n \log n$，因为$(n + 1) \log(n + 1) \sim n \log n$。所以$x \sim n \log n$。如同之前一样，这给出$\log x \sim \log n$，以及$n \sim \frac{x}{\log n} \sim \frac{x}{\log x}$。
:::

::: example ex:anpt-nth-prime (第10000个质数)
$n = 10^4$的主项是$10^4 \log 10^4 = 92\,103$。第10000个质数是$104\,729$，是它的$1.1371$倍。对$n = 10, 100, 1000$，商分别为$1.2595$、$1.1748$和$1.1464$。它们下降得很慢，因为证明把$\log p_n$替换成了$\log n$，两者约差$\log \log n$。
:::

## 误差项也会移动

假设你知道$\psi(x) - x$有多小。你对$\pi(x)$知道什么？$\pi(x)$的正确配对是$\operatorname{li}(x)$，而不是$\frac{x}{\log x}$。

::: proposition prop:anpt-transfer (从ψ到π，带误差)
设$E \colon [2, \infty) \to [0, \infty)$在每个有界区间上黎曼可积，且对$x \ge 2$有$\psi(x) = x + O(E(x))$。则对$x \ge 2$
$$ \pi(x) = \operatorname{li}(x) + O\Big( \frac{E(x) + \sqrt x}{\log x} + \int_2^x \frac{E(t)}{t \log^2 t}\, dt \Big) . $$ {#eq:anpt-transfer}
该常数仅依赖于假设中的常数。
:::

::: proof
设$R(x) = \theta(x) - x$。对项$\log p$和函数$\frac{1}{\log t}$作分部求和，得$\pi(x) = \frac{\theta(x)}{\log x} + \int_2^x \frac{\theta(t)}{t \log^2 t}\, dt$。分部积分得$\operatorname{li}(x) = \frac{x}{\log x} - \frac{2}{\log 2} + \int_2^x \frac{t}{t \log^2 t}\, dt$。两者之差是
$$ \pi(x) - \operatorname{li}(x) = \frac{R(x)}{\log x} + \frac{2}{\log 2} + \int_2^x \frac{R(t)}{t \log^2 t}\, dt . $$ {#eq:anpt-transfer-exact}
由@eq:anpt-psi-theta，$R(t) = O(E(t) + \sqrt t)$。其中$\sqrt t$这一部分给出积分$\int_2^x \frac{dt}{\sqrt t \log^2 t}$。我们在$\sqrt x$处把它分开。第一部分至多为$\frac{2 x^{1/4}}{\log^2 2}$，第二部分至多为$\frac{2 \sqrt x}{\log^2 \sqrt x} = \frac{8 \sqrt x}{\log^2 x}$。两者都是$O\big( \frac{\sqrt x}{\log x} \big)$，常数$\frac{2}{\log 2}$也是。
:::

在$x = 10^6$处，@eq:anpt-transfer-exact右边的三项是$-109.7$、$2.9$和$-21.7$，其和为$-128.5$。这里$R(x) = -1515.8$，且其中大部分是$\theta(x) - \psi(x)$。所以质数的平方是表中$\operatorname{li}(x)$大于$\pi(x)$的主要原因。

若$E(x) = \sqrt x \log^2 x$，则积分至多为$2 \sqrt x$，且$\pi(x) = \operatorname{li}(x) + O(\sqrt x \log x)$。第七章说明，黎曼猜想可推出这一点。关于$E(x) = \frac{x}{\log^2 x}$，参见@exr:anpt-transfer-log。

## li的展开

$\operatorname{li}(x)$与$\frac{x}{\log x}$相差多少？分部积分给出了下一项，我们可以重复这一步。

::: proposition prop:anpt-li-expansion (对数积分的展开)
设$K \ge 1$为整数。对于$x \ge 2$
$$ \operatorname{li}(x) = \sum_{k = 1}^K \frac{(k - 1)!\, x}{\log^k x} + O_K\Big( \frac{x}{\log^{K + 1} x} \Big) . $$ {#eq:anpt-li-expansion}
特别地，$\operatorname{li}(x) \sim \frac{x}{\log x}$；素数定理也等价于$\pi(x) \sim \operatorname{li}(x)$。
:::

::: proof
当$k \ge 1$时，分部积分给出
$$ \int_2^x \frac{dt}{\log^k t} = \frac{x}{\log^k x} - \frac{2}{\log^k 2} + k \int_2^x \frac{dt}{\log^{k + 1} t} . $$
从$k = 1$出发，把公式$K$重复使用$K$次。结果是陈述中的和、一个只依赖所用次数的常数，以及积分$K! \int_2^x \frac{dt}{\log^{K + 1} t}$。我们在$\sqrt x$处把这个积分分开。在$\sqrt x$以内，它至多为$\frac{\sqrt x}{\log^{K + 1} 2}$；从那里起，至多为$\frac{x}{\log^{K + 1} \sqrt x} = \frac{2^{K + 1} x}{\log^{K + 1} x}$。所有这些合起来是$O_K\big( \frac{x}{\log^{K + 1} x} \big)$。
:::

@fig:anpt-li表明三项比一项好得多。25项比12项更好吗？对$x = 10^6$，部分和如下。

| $K$ | 1 | 2 | 3 | 6 | 12 | 25 |
| --- | --- | --- | --- | --- | --- | --- |
| 和   | 72 382.4 | 77 621.6 | 78 380.1 | 78 609.7 | 78 626.5 | 78 678.3 |

真值是$78\,626.5$。第$k + 1$项与第$k$项之比是$\frac{k}{\log x}$。所以当$k < \log x = 13.8$时，各项变小，之后无界增长。对每个固定的$x$，无穷级数发散。命题说的是固定的$K$和$x \to \infty$，这对它已足够。

::: figure fig:anpt-li {fig=t3-anpt-li width=0.9}
前$K$项之和除以$\operatorname{li}(x)$，对应$K = 1$（实线）、$K = 2$（虚线）和$K = 3$（点线）。横轴为对数刻度。
:::

::: check chk:anpt-equivalents
1. 哪些素数幂被$\psi(100)$计数而未被$\theta(100)$计数？共有多少个？
2. 对常数$c > 0$用$\pi(x) \ge \frac{cx}{\log x}$，不用素数定理，证明$\log p_n \sim \log n$。
3. 求常数$a$，使得$\frac{x}{\log x - a} = \frac{x}{\log x} + \frac{x}{\log^2 x} + O\big( \frac{x}{\log^3 x} \big)$对大的$x$成立。
:::
