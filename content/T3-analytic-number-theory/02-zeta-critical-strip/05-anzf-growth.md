---
title: 带状区域内的增长
---

在条带右侧稍远处，于$\sigma = 1 + \delta$处，$\zeta$有界。在条带左侧稍远处，于$\sigma = -\delta$处，其大小为$|t|^{1/2 + \delta}$乘以@eq:anzf-factor和@prop:anzf-factor-size。$|t|$的指数约为$0$和$\frac12$。因此可以猜测，在$\sigma = \frac12$处的指数至多为平均值$\frac14$。用于此类猜测的工具是最大原理。但条带无界，原理需要在无穷远处得到补充。

::: example ex:anzf-pl-failure (边界上有界，内部却很大)
设$f(s) = e^{\cos s}$在带状区域$-\frac\pi2 \le \sigma \le \frac\pi2$内。由于$\operatorname{Re} \cos(\sigma + it) = \cos \sigma \cosh t$，在两条边界上$|f(s)| = 1$。在中线处$f(it) = e^{\cosh t}$。这是$43$在$t = 2$，以及$7.2 \cdot 10^{11}$在$t = 4$。
:::

例子中的函数增长如$e^{\frac12 e^{|t|}}$。下一个定理说：在这个条带内违反最大模原理的函数，其增长速度至少也要差不多这么快。

::: theorem thm:anzf-phragmen-lindelof (带状区域的 Phragmén-Lindelöf 定理)
设$a < b$。设$f$在$a \le \sigma \le b$上连续，在$a < \sigma < b$内全纯。假设存在常数$C > 0$和$0 < c < \frac{\pi}{b - a}$，满足
$$ |f(\sigma + it)| \le \exp\big( C e^{c|t|} \big) \qquad \text{in the strip.} $$ {#eq:anzf-pl-growth}
若$|f(s)| \le M$在两条直线$\sigma = a$和$\sigma = b$上都成立，则$|f(s)| \le M$在整个条带内成立。

对半条带$a \le \sigma \le b$、$t \ge t_0$也有同样结论，只要$|f(s)| \le M$在整个边界上成立。
:::

这就是**带状区域上的普拉格门–林德勒夫定理**。在例子中，$b - a = \pi$且$c = 1$，所以不能减弱对$c$的条件。

::: proof
我们把$f$乘上一个函数：它在$1$附近，并且趋于$0$比$f$增长得还快。不妨设$M > 0$。令$m = \frac{a + b}{2}$，选取满足$c < d < \frac{\pi}{b - a}$的$d$，再令$\varepsilon > 0$。设$g(s) = f(s) \exp\big( -\varepsilon \cos(d(s - m)) \big)$。对条带中的$s$，$|d(\sigma - m)| \le \frac{d(b - a)}{2} < \frac\pi2$。取$\kappa = \cos\frac{d(b - a)}{2} > 0$，得到$\operatorname{Re} \cos(d(s - m)) = \cos(d(\sigma - m)) \cosh(dt) \ge \kappa \cosh(dt) > 0$。所以$|g| \le |f|$，并且$|g(s)| \le \exp\big( C e^{c|t|} - \frac12 \varepsilon \kappa e^{d|t|} \big)$。由于$d > c$，当$|t| \to \infty$时它趋于$0$。选取$T$，使对$|t| \ge T$有$|g(s)| \le M$。在矩形$a \le \sigma \le b$、$|t| \le T$的边界上有$|g| \le M$，由@cor:cif-maximum-boundary，这在内部也成立。所以整个条带中$|g(s)| \le M$。固定$s$，令$\varepsilon \to 0$。则$g(s) \to f(s)$，并且$|f(s)| \le M$。在半条带中，改用矩形$t_0 \le t \le T$。
:::

## 凸性界

对$\zeta$有两个障碍。第一个是$1$处的极点。可以用因子$s - 1$把它去掉，也可以像我们这样用半条带$t \ge 1$把它排除在外。第二个是$\zeta$在左边界上无界。于是我们把它除以一个全纯函数，其大小正好预期那么大。

::: theorem thm:anzf-convexity (凸性上界)
设$\varepsilon > 0$。对所有$0 \le \sigma \le 1$和$|t| \ge 1$，
$$ \zeta(\sigma + it) = O_\varepsilon\big( |t|^{\frac{1 - \sigma}{2} + \varepsilon} \big) . $$ {#eq:anzf-convexity}
特别地，有$\zeta(\frac12 + it) = O_\varepsilon(|t|^{1/4 + \varepsilon})$。
:::

::: proof
由于$\zeta(\bar s) = \overline{\zeta(s)}$，令$t \ge 1$。不妨设$\varepsilon \le \frac12$，并令$\delta = 2\varepsilon$。在半条带$H$上，即$-\delta \le \sigma \le 1 + \delta$且$t \ge 1$，数$-is = t - i\sigma$的实部为正。所以$G(s) = \zeta(s) \exp\big( -\frac12 (1 + \delta - s) \log(-is) \big)$在$H$内全纯。$(1 + \delta - s) \log(-is)$的实部等于$(1 + \delta - \sigma) \log|s| + t \arg(-is)$，且$|t \arg(-is)| = |t \arctan\frac\sigma t| \le |\sigma| \le 2$。所以
$$ |G(s)| = |\zeta(s)| \cdot |s|^{-\frac{1 + \delta - \sigma}{2}} \cdot e^{\eta} \qquad \text{with } |\eta| \le 1 . $$ {#eq:anzf-convexity-weight}
我们来检查$H$的边界。在$\sigma = 1 + \delta$上，幂的底数是$1$，并且有$|\zeta(s)| \le \zeta(1 + \delta)$。在$\sigma = -\delta$上，由@prop:anzf-factor-size得$|\zeta(s)| = |X(s)| \, |\zeta(1 + \delta - it)| = O_\delta(t^{1/2 + \delta})$，而@eq:anzf-convexity-weight中幂的指数是$-\frac12 - \delta$。在$t = 1$处的线段是紧集。所以边界上$|G| \le M$，其中$M$只依赖于$\delta$。由@cor:anzf-polynomial-growth，$\zeta$在$H$中至多按$t$的幂增长，所以对每个$c > 0$都有@eq:anzf-pl-growth。由普拉格门–林德勒夫定理，在$H$中$|G| \le M$。由于$|s| \le 3t$，由此得到$\zeta(s) = O_\delta(t^{(1 + \delta - \sigma)/2})$，以及$\frac\delta2 = \varepsilon$。
:::

临界线上的指数$\frac14$称为**凸性界**，因为这些指数落在两边之间的线段上（@fig:anzf-growth）。数值表明真实的指数更小。当$1 \le t \le T$变化时，$|\zeta(\frac12 + it)|$的最大值在$T = 10$时为$1.55$，在$T = 100$时为$4.48$，在$T = 1000$时为$9.41$。

::: figure fig:anzf-growth {fig=t3-anzf-growth width=0.75}
指数$a$满足$\zeta(\sigma + it) = O_\varepsilon(|t|^{a + \varepsilon})$。对$\sigma \ge 1$和$\sigma \le 0$，指数是已知的（实线）。两者之间，凸性界是线段（虚线）。林德勒夫猜想给出可能的最低曲线（点线）。点$\sigma = \frac12$的值是$\frac{13}{84}$。
:::

这里列出三个事实，不给出证明。临界线上的指数$\frac16$归功于哈代、李特尔伍德和韦伊[@titchmarsh1986，第5章]。截至2026年已知的最好指数是$\frac{13}{84} = 0.1547\ldots$[@bourgain2017]。林德勒夫猜想说这个指数是$0$，即$\zeta(\frac12 + it) = O_\varepsilon(|t|^\varepsilon)$[@lindelof1908]。它还没有被证明。第12章将说明它可由黎曼猜想推出。当$1 \le t \le T$变化时，$|\zeta(\frac12 + it)|$的最大值随$T$增大而无界，见@exr:anzf-unbounded。

## 在直线 1 附近

第3章和第6章研究靠近直线$\sigma = 1$的情形。在那里，对数取代了幂。

::: proposition prop:anzf-near-one (直线 1 附近的界)
设 $A > 0$。对于 $|t| \ge 2$、$\sigma \ge \frac12$ 和 $\sigma \ge 1 - \frac{A}{\log|t|}$，
$$ \zeta(\sigma + it) = O_A(\log |t|) , \qquad \zeta'(\sigma + it) = O_A(\log^2 |t|) . $$ {#eq:anzf-near-one}
:::

::: proof
对$\sigma \ge 2$，这两个函数都由它们在$2$处的值控制。我们在更大的区域内证明$\sigma \le 2$的第一个界，取$\sigma \ge \frac18$和$|t| \ge \frac32$。取$x = |t|$，满足@lem:anzf-approximation。当$n \le |t|$时，有$n^{-\sigma} \le n^{-1} n^{A/\log|t|} \le \frac{e^A}{n}$，所以和至多为$e^A (1 + \log|t|)$。下一项至多为$\frac{|t|^{1 - \sigma}}{|t|} \le 1$，误差为$O(1)$。

为估计导数，设$\sigma \le 2$和$r = \frac{1}{4 \log|t|} \le 0.37$。任取满足$|s' - s| = r$的点$s' = \sigma' + it'$，它满足$\sigma' \ge \frac18$和$|t'| \ge \frac32$。此外$\log|t'| \le 2 \log|t|$，所以$\sigma' \ge 1 - \frac{A + 1}{\log|t|} \ge 1 - \frac{2A + 2}{\log|t'|}$。因此第一个界在$s'$处成立，只是把$A$换成了$2A + 2$。在圆上用柯西估计@eq:cif-estimates，得到$|\zeta'(s)| \le \frac1r O_A(\log|t|) = O_A(\log^2|t|)$。
:::

::: check chk:anzf-growth
1. @thm:anzf-convexity对$\zeta(\frac34 + it)$给出什么结果？
2. 一个函数在条带$0 \le \sigma \le 1$内全纯，绝对值不超过$e^{|t|}$，在两条边界上绝对值不超过$5$。它在条带内部能有多大？
3. 为什么不能对条带$-1 \le \sigma \le 2$中的$\zeta$本身使用@thm:anzf-phragmen-lindelof？
:::
