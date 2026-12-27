---
title: 林德勒夫猜想
---

下一个假设关于大小。1908年，林德勒夫问$\zeta(\frac12 + it)$能以多快的速度增长[@lindelof1908]。凸性界给出指数$\frac14$，而@thm:anex-zeta-half给出$\frac16$。

::: definition def:anrh-lindelof (林德勒夫猜想)
**林德勒夫猜想**说的是：对每个$\varepsilon > 0$，当$t \ge 1$时有$\zeta(\tfrac12 + it) = O_\varepsilon(t^\varepsilon)$。
:::

为了比较不同的直线，我们定义增长指数
$$ \mu_\zeta(\sigma) = \inf \{ A \in \mathbb{R} : \zeta(\sigma + it) = O(t^A) \text{ for } t \ge 1 \} . $$ {#eq:anrh-growth-exponent}
林德勒夫猜想是说$\mu_\zeta(\frac12) = 0$。

::: proposition prop:anrh-growth-exponent (增长指数)
函数$\mu_\zeta$是凸的、连续的，且从不取负值。当$\sigma \ge 1$时它的值是$0$，当$\sigma \le 0$时它的值是$\frac12 - \sigma$。对所有$\sigma$，都有$\mu_\zeta(\sigma) = \frac12 - \sigma + \mu_\zeta(1 - \sigma)$。
:::

::: proof
由@cor:anzf-polynomial-growth知指数是有限的。当$\sigma > 1$时，$\zeta$和$\frac1\zeta$都有界，因此$\mu_\zeta(\sigma) = 0$。最后一个公式是带@prop:anzf-factor-size的函数方程。

为了证明凸性，设$\sigma_1 < \sigma_2$，并设$A_j > \mu_\zeta(\sigma_j)$。设$l$是满足$l(\sigma_j) = A_j$的线性函数。在半带域$\sigma_1 \le \sigma \le \sigma_2$中，取$t \ge 1$，考虑
$$ g(s) = \zeta(s) \, e^{-l(s) \log(-is)} , \qquad -is = t - i\sigma , $$
取主值对数。$l(s)$的虚部是$O(t)$，$\log(-is)$的虚部是$O(\frac1t)$。所以$\operatorname{Re}\big( l(s) \log(-is) \big) = l(\sigma) \log t + O(1)$，且$|g(s)|$在有界因子意义下等于$|\zeta(s)| \, t^{-l(\sigma)}$。因此$g$在边界上有界，且具有多项式增长。由@thm:anzf-phragmen-lindelof，它在半条带内有界。这意味着$\mu_\zeta(\sigma) \le l(\sigma)$在$\sigma_1$和$\sigma_2$之间成立。令$A_j \to \mu_\zeta(\sigma_j)$。

$\mathbb{R}$上的有限凸函数是连续的，因此$\mu_\zeta(1) = 0$。如果对某个$\sigma_0 < 1$有$\mu_\zeta(\sigma_0) < 0$，那么在$[\sigma_0, 3]$上的凸性会给出在 2 处的负值。$\sigma \le 0$的值由上面的公式得出。
:::

在$\sigma = \frac12$处的界改进所有在 0 和 1 之间的$\sigma$（@fig:anrh-growth）：由$\mu_\zeta(\frac12) \le \frac16$，对$\frac12 \le \sigma \le 1$得到$\mu_\zeta(\sigma) \le \frac{1 - \sigma}{3}$。

::: figure fig:anrh-growth {fig=t3-anrh-growth width=0.85}
增长指数的上界$\mu_\zeta(\sigma)$。短虚线：凸性界。长虚线：由$\sigma = \frac12$处的指数$\frac16$得到。实线：林德勒夫猜想$\max(0, \frac12 - \sigma)$。$\sigma = \frac12$处的点是布尔甘的指数$\frac{13}{84}$。
:::

::: theorem thm:anrh-lindelof (黎曼猜想蕴含林德洛夫猜想)
如果黎曼猜想成立，那么对所有$\sigma$都有$\mu_\zeta(\sigma) = \max(0, \frac12 - \sigma)$。特别地，林德洛夫猜想也成立。
:::

::: proof
由@lem:anrh-log-zeta，对每个$\sigma > \frac12$有$\zeta(\sigma + it) = O_{\varepsilon,\sigma}(t^\varepsilon)$。因此对$\sigma > \frac12$有$\mu_\zeta(\sigma) = 0$，由连续性有$\mu_\zeta(\frac12) = 0$。@prop:anrh-growth-exponent中的公式给出$\sigma < \frac12$的值。
:::

没有人知道逆命题是否成立。已证明的最佳指数是$\frac{13}{84} = 0.1547\ldots$[@bourgain2017]。三个事实说明这个假设处于什么地位。

- *零点。* 巴克伦德证明，林德勒夫猜想等价于如下陈述：对每个$\delta > 0$，满足$\beta_\rho \ge \frac12 + \delta$且$T < \gamma_\rho \le T + 1$的零点个数，当$T \to \infty$时为$o(\log T)$[@backlund1919]。黎曼猜想说这个数是 0，而平凡界是$O(\log T)$。
- *均值。* 它也等价于：对所有$k \ge 1$，$\int_1^T |\zeta(\frac12 + it)|^{2k} \, dt = O_{k,\varepsilon}(T^{1 + \varepsilon})$成立[@titchmarsh1986，第13章]。对于$k = 1$，这就是@thm:anls-zeta-mean-square。
- *素数。* 英厄姆证明，$\mu_\zeta(\frac12) \le c$给出@eq:anrh-hoheisel中的每个$\theta > \frac{1 + 4c}{2 + 4c}$[@ingham1937]。值$c = \frac16$给出$\frac58$，$c = 0$给出$\frac12$。

::: check chk:anrh-lindelof
1. 哪个关于$\mu_\zeta(\frac14)$的界限可以由$\mu_\zeta(\frac12) \le \frac16$得出？
2. 为什么@thm:anrh-lindelof的证明不能直接应用于@lem:anrh-log-zeta在$\sigma = \frac12$处？
:::
