---
title: 等价形式
---

对每个满足$n \le x$的无平方因子数，若它含偶数个素因子就加$+1$，若它含奇数个素因子就加$-1$。这个和就是@def:anpt-mertens-function的梅滕斯函数$M(x)$。例如$M(10) = -1$。

| $x$ | $M(x)$ | $n \le x$ 中最大的 $\lvert M(n) \rvert$ | $\sqrt x$ |
| --- | --- | --- | --- |
| $10^3$ | 2 | 12 | 31.6 |
| $10^4$ | $-23$ | 43 | 100 |
| $10^5$ | $-48$ | 132 | 316.2 |
| $10^6$ | 212 | 368 | 1000 |

在@fig:anrh-mertens中，商$\frac{M(x)}{\sqrt x}$始终介于$-1$与$1$之间。黎曼猜想所断言的，正是$M(x)$的大小。

::: figure fig:anrh-mertens {fig=t3-anrh-mertens width=0.95}
在对数坐标轴上，$1 \le x \le 10^6$的商为$\frac{M(x)}{\sqrt x}$。虚线位于$1$和$-1$处。
:::

## zeta 的对数在假设下

其中一个方向需要对临界线右侧的$\frac1\zeta$给出一个界。所用的工具是三圆凸性定理。

::: lemma lem:anrh-three-circles (哈达玛三圆定理)
设$0 < r_1 < r_2 < r_3$，并设$f$在包含圆盘$|z - a| \le r_3$的一个开集上全纯。设$M_j$为$|f|$在圆周$|z - a| = r_j$上的最大值。则
$$ M_2 \le M_1^{1 - \lambda} M_3^\lambda , \qquad \lambda = \frac{\log(r_2 / r_1)}{\log(r_3 / r_1)} . $$ {#eq:anrh-three-circles}
:::

::: proof
我们可以假设 $a = 0$，且 $f$不是零函数。设 $p$和 $q > 0$为整数。函数 $z^p f(z)^q$在 $r_1 \le |z| \le r_3$上是全纯的，并在其边界（@cor:cif-maximum-boundary）上取得最大模。在圆周 $|z| = r_j$上，最大模为 $r_j^p M_j^q$。由 $\alpha = \frac pq$可得 $r_2^\alpha M_2 \le \max( r_1^\alpha M_1 , \, r_3^\alpha M_3 )$。两边关于 $\alpha$连续，因此对任意实数 $\alpha$都成立。选取 $\alpha$满足 $r_1^\alpha M_1 = r_3^\alpha M_3$。则 $\big( \frac{r_3}{r_1} \big)^\alpha = \frac{M_1}{M_3}$，且 $M_2 \le M_1 \big( \frac{r_2}{r_1} \big)^{-\alpha} = M_1 \big( \frac{r_3}{r_1} \big)^{-\alpha\lambda} = M_1^{1 - \lambda} M_3^\lambda$。
:::

在黎曼猜想下，$\zeta$对$\sigma > \frac12$、$t > 0$既没有零点也没有极点。因此，$\log \zeta(s)$在那里有全纯分支（@cor:cint-log-simply-connected）。我们取那个在$\sigma > 1$时满足@eq:gz-log-zeta的分支。

::: lemma lem:anrh-log-zeta (zeta 的对数在假设下)
假设黎曼猜想成立。设$0 < \delta \le \frac14$。存在常数$C_\delta$和$t_\delta$，使得当$\sigma \ge \frac12 + 2\delta$且$t \ge t_\delta$时
$$ |\log \zeta(\sigma + it)| \le C_\delta (\log t)^{1 - \delta} . $$ {#eq:anrh-log-zeta}
因此，对每个$\varepsilon > 0$和$\sigma_0 > \frac12$，当$\sigma \ge \sigma_0$且$|t| \ge 1$时，$\zeta(s)$和$\frac{1}{\zeta(s)}$都是$O_{\varepsilon, \sigma_0}(|t|^\varepsilon)$。
:::

::: proof
*第一步：估计 $O(\log t)$。* 设 $t \ge 4$。在以 $2 + it$ 为圆心、$R = \frac32 - \frac\delta2$ 为半径的圆盘上，$\log \zeta$ 的实部 $\log |\zeta|$ 至多为 $A \log t$（@cor:anzf-polynomial-growth）。在圆心 $|\log \zeta(2 + it)| \le \log \zeta(2) < \frac12$ 处，实部为 @lem:anzr-borel-caratheodory。由 $r = \frac32 - \delta$ 可知，存在一个绝对常数 $C$，使得
$$ |\log \zeta(\sigma + it)| \le \frac C\delta \log t \qquad \big( \sigma \ge \tfrac12 + \delta , \ t \ge 4 \big) . $$ {#eq:anrh-log-zeta-first}
当$\sigma > 2$时，左边小于$\frac12$。

*第二步：三个圆。* 对于$\sigma \ge 1 + \delta$，我们有$|\log \zeta(s)| \le \log \zeta(1 + \delta)$，这是一个常数。令$\frac12 + 2\delta \le \sigma < 1 + \delta$。取一个实数$\sigma_1 > 2$，并以$\sigma_1 + it$为中心、半径分别为$r_1 = \sigma_1 - 1 - \delta$、$r_2 = \sigma_1 - \sigma$和$r_3 = \sigma_1 - \frac12 - \delta$的三个圆。在第一个圆上，实部至少为$1 + \delta$，所以$M_1 \le \log \zeta(1 + \delta)$。在第三个圆上，实部至少为$\frac12 + \delta$。对于$t \ge 4 + \sigma_1$，这给出$M_3 \le \frac C\delta \log 2t$。点$\sigma + it$位于第二个圆上。

*第3步：中心向右移动。* 我们有$\lambda = \frac{\log(1 + (1 + \delta - \sigma)/r_1)}{\log(1 + 1/(2 r_1))}$，在$\sigma$中递减。对于$\sigma_1 \to \infty$，它趋近于$2(1 + \delta - \sigma) \le 1 - 2\delta$。因此，我们可以固定$\sigma_1$，它仅依赖于$\delta$，使得$\lambda \le 1 - \delta$对所有$\sigma$在我们的范围内成立。由@lem:anrh-three-circles得$M_2 \le C_\delta (\log t)^{1 - \delta}$。

*第4步：zeta及其逆函数。* 取$\delta \le \frac12 (\sigma_0 - \frac12)$。当$t$较大时，@eq:anrh-log-zeta的上界小于$\varepsilon \log t$，$\log |\zeta|$和$-\log |\zeta|$也是如此。在$t$的有界范围内，这两个函数都是有界的。对于$t < 0$，使用$\zeta(\bar s) = \overline{\zeta(s)}$。
:::

## 莫比乌斯函数

::: theorem thm:anrh-mobius (兰兰)
黎曼猜想成立当且仅当对每一个 $\varepsilon > 0$
$$ M(x) = O_\varepsilon( x^{1/2 + \varepsilon} ) \qquad (x \ge 1) . $$ {#eq:anrh-mobius}
:::

::: proof
从有界性到假设。假设@eq:anrh-mobius成立，且设$\sigma > \frac12$。由@thm:ands-partial-summation可知，和$\sum_{n \le x} \mu(n) n^{-s}$为$M(x) x^{-s} + s \int_1^x M(u) u^{-s - 1} \, du$。在$\varepsilon < \sigma - \frac12$下，第一项趋于$0$，且积分收敛。因此，$F(s) = \sum \mu(n) n^{-s}$在$\sigma > \frac12$（@thm:ands-convergence）内是全纯的。对于$\sigma > 1$，由@eq:ands-mu-lambda得$F(s) \zeta(s) = 1$，且由@thm:cif-identity知，这对所有$s \neq 1$（满足$\sigma > \frac12$）均成立。因此，$\zeta$在该区域无零点。由对称性$\rho \mapsto 1 - \rho$可知，所有非平凡零点都具有$\sigma = \frac12$。

从假设到界限。设$0 < \varepsilon \le \frac14$。我们可以假设$x > 2$是半奇整数。取$b = 1 + \frac{1}{\log x}$和$T = x$代入佩隆公式@eq:anxf-perron-clean中的数$\mu(n)$。两个误差项均为$O(\log x)$，所以
$$ M(x) = \frac{1}{2\pi i} \int_{b - ix}^{b + ix} \frac{x^s}{s \, \zeta(s)} \, ds + O(\log x) . $$
在假设下，若$\sigma > \frac12$，则内部的函数全纯，因为$\frac1\zeta$在$s = 1$处有零点。将路径移动到$\sigma = \frac12 + \varepsilon$。由@lem:anrh-log-zeta可知，$\frac{1}{\zeta(s)} = O_\varepsilon(1 + |t|^\varepsilon)$在新路径上以及两条路径之间成立。水平边给出$O_\varepsilon(x^\varepsilon)$。新的竖直边给出$O_\varepsilon( x^{1/2 + \varepsilon} ( 1 + \int_1^x t^{\varepsilon - 1} dt ) ) = O_\varepsilon(x^{1/2 + 2\varepsilon})$。这就是@eq:anrh-mobius，其中用$2\varepsilon$代替了$\varepsilon$。
:::

1912年，利特尔伍德找到了困难方向的结果 [@littlewood1912]。

## 质数与最小公倍数

::: corollary cor:anrh-equivalents (四个等价命题)
下列各命题等价。

1. 黎曼猜想。
2. $\psi(x) = x + O(\sqrt x \log^2 x)$，对所有$x \ge 2$成立。
3. $\pi(x) = \operatorname{li}(x) + O(\sqrt x \log x)$，对所有$x \ge 2$成立。
4. $\log \operatorname{lcm}(1, 2, \dots, n) = n + O(\sqrt n \log^2 n)$，其中整数$n \ge 2$。

对每个$\varepsilon > 0$，可将误差项替换为$O_\varepsilon(x^{1/2 + \varepsilon})$或$O_\varepsilon(n^{1/2 + \varepsilon})$。
:::

::: proof
@thm:anxf-rh-error指出，1、2及2的弱形式等价，且它们蕴含3。现在假设$\pi(x) = \operatorname{li}(x) + E(x)$，其中$E(x) = O_\varepsilon(x^{1/2 + \varepsilon})$对每个$\varepsilon > 0$成立。分部求和与分部积分给出
$$ \theta(x) = \pi(x) \log x - \int_2^x \frac{\pi(u)}{u} \, du , \qquad x - 2 = \operatorname{li}(x) \log x - \int_2^x \frac{\operatorname{li}(u)}{u} \, du . $$
两式相减，得$\theta(x) - x + 2 = E(x) \log x - \int_2^x \frac{E(u)}{u} \, du = O_\varepsilon(x^{1/2 + 2\varepsilon})$。由于由@eq:anpt-psi-theta知$\psi(x) - \theta(x) = O(\sqrt x)$，这正是2的弱形式。第4部分是第2部分的一种形式，因为$\psi(n) = \log \operatorname{lcm}(1, \dots, n)$（@exr:cheb-lcm）。这留作@exr:anrh-lcm。
:::

## 两个关于因数和的不等式

设$\sigma(n)$为$n$的因数和，并设$H_n = \sum_{k \le n} \frac1k$。1984年，罗宾证明了黎曼猜想成立当且仅当
$$ \sigma(n) < e^\gamma \, n \log\log n \qquad \text{for all } n > 5040 $$ {#eq:anrh-robin}
[@robin1984]。在$10^6$以内，有26个数$n \ge 3$不满足该条件，最后两个是2520和5040。

::: example ex:anrh-robin (最后一个例外)
我们有$5040 = 2^4 \cdot 3^2 \cdot 5 \cdot 7$和$\sigma(5040) = 31 \cdot 13 \cdot 6 \cdot 8 = 19344$。式子@eq:anrh-robin的右边仅为19237.1。
:::

2002年，拉加里亚斯找到了一个没有例外的形式。黎曼猜想成立当且仅当
$$ \sigma(n) \le H_n + e^{H_n} \log H_n \qquad \text{for all } n \ge 1 , $$ {#eq:anrh-lagarias}
且等号仅在$n = 1$时成立 [@lagarias2002]。直到$10^6$为止都没有例外。

## 一个过于强烈的猜想

梅滕斯猜想对所有$x > 1$都有$|M(x)| < \sqrt x$。由@thm:anrh-mobius可知，这将蕴涵黎曼猜想。但1985年，奥德利兹科和特·里勒证明了该猜想不成立：
$$ \limsup_{x \to \infty} \frac{M(x)}{\sqrt x} > 1.06 , \qquad \liminf_{x \to \infty} \frac{M(x)}{\sqrt x} < -1.009 $$ {#eq:anrh-mertens-false}
［@odlyzkoteriele1985］。他们的证明没有给出$x$的显式估计，满足$|M(x)| \ge \sqrt x$。

::: check chk:anrh-equivalents
1. 为什么$M(x) = O(\sqrt x)$能推出直线上的零点都是单零点？考察$\frac{1}{s \, \zeta(s)} = \int_1^\infty M(x) x^{-s - 1} dx$在零点附近的情形。
2. 在@thm:anrh-mobius的证明中，若我们只用@lem:anrh-log-zeta第一步中的界，哪一步会失效？
3. 计算$\sigma(12)$，并对$n = 12$检验@eq:anrh-robin和@eq:anrh-lagarias。
:::
