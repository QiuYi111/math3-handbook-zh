---
title: 显式公式
---

我们现在已具备所有部分。需要积分的函数是
$$ G(s) = -\frac{\zeta'}{\zeta}(s) \, \frac{x^s}{s} . $$
我们寻找它的极点。在$s = 1$处，函数$-\frac{\zeta'}{\zeta}$的留数是$1$，所以$G$的留数是$x$。在$m$阶零点$\rho$处，函数$-\frac{\zeta'}{\zeta}$的留数是$-m$。因此$G$的留数是$-m \frac{x^\rho}{\rho}$，即$\rho$的$m$个副本各自给出$-\frac{x^\rho}{\rho}$。在$s = 0$处，由@prop:anzf-zeta-prime-zero知留数为$-\frac{\zeta'}{\zeta}(0) = -\log 2\pi$。平凡零点$-2k$给出$\frac{x^{-2k}}{2k}$，并且
$$ \sum_{k = 1}^\infty \frac{x^{-2k}}{2k} = -\tfrac12 \log\Big( 1 - \frac{1}{x^2} \Big) \qquad (x > 1) . $$
所有留数之和就是该公式。在@fig:anxf-rectangle中，围道向左移动，依次越过各个极点。

::: figure fig:anxf-rectangle {fig=t3-anxf-rectangle width=0.72}
证明所用的围道。佩龙公式中的积分沿右侧的直线$\sigma = b$进行。矩形包含：$1$处的极点、点$0$、前几个平凡零点，以及高度低于$T_1$的非平凡零点（用圆点表示）。它的左边向左移动。
:::

::: theorem thm:anxf-explicit (显式公式)
1. 对于 $x > 1$
$$ \psi_0(x) = x - \lim_{T \to \infty} \sum_{|\gamma_\rho| \le T} \frac{x^\rho}{\rho} - \log 2\pi - \tfrac12 \log\Big( 1 - \frac{1}{x^2} \Big) . $$ {#eq:anxf-explicit}
2. 对于$x \ge 2$和$T \ge 2$，存在一个绝对常数，
$$ \psi_0(x) = x - \sum_{|\gamma_\rho| \le T} \frac{x^\rho}{\rho} - \log 2\pi - \tfrac12 \log\Big( 1 - \frac{1}{x^2} \Big) + O\Big( \frac{x \log^2 (xT)}{T} + \log x \, \min\Big( 1, \frac{x}{T \langle x \rangle} \Big) \Big) . $$ {#eq:anxf-truncated}

这里$\langle x \rangle$是$x$到最近的、不同于$x$的素数幂的距离；求和时每个零点按其阶数计数。
:::

::: proof
我们先证明第二部分。计划是取一个良好的高度$T_1$靠近$T$，将佩隆公式中的积分向左移动，最后从$T_1$返回到$T$。

*第1步：佩龙公式。* 设$T_1 \in [T, T + 1]$是一个好的高度（@lem:anxf-good-heights），再设$b = 1 + \frac{1}{\log x}$。由@ex:anxf-psi-perron可知，$\psi_0(x)$等于$\frac{1}{2\pi i}$乘以从$b - iT_1$到$b + iT_1$的$G(s)$的积分，再加上误差项@eq:anxf-psi-perron。这个误差项在$T_1$时不会比在$T$时更大。

*第2步：矩形。* 设$U$是正奇数。由$-U \le \sigma \le b$和$|t| \le T_1$确定的矩形边界上没有极点。由留数定理，积分等于内部的留数之和，再加上另外三条边上的积分。

*第3步：左边。* 在$\sigma = -U$处，@lem:anxf-good-heights的第2部分给出$G(s) = O\big( x^{-U} \, \frac{\log(U + T_1)}{U} \big)$。这条边的长为$2T_1$，所以当$U \to \infty$时它的积分趋于$0$。

*第4步：水平边。* 当$-1 \le \sigma \le b$时，有$\frac{\zeta'}{\zeta} = O(\log^2 T)$和$|s| \ge T$。由此可得
$$ O\Big( \frac{\log^2 T}{T} \int_{-\infty}^b x^\sigma \, d\sigma \Big) = O\Big( \frac{x \log^2 T}{T \log x} \Big) . $$
对于$\sigma \le -1$我们有$\frac{\zeta'}{\zeta}(s) \cdot \frac1s = O\big( \frac{\log 2|s|}{|s|} \big) = O\big( \frac{\log 2T}{T} \big)$，且这个部分上$x^\sigma$的积分至多为$\frac{1}{x \log x}$。两者都是$O\big( \frac{x \log^2 (xT)}{T} \big)$。

*第5步：从$T_1$到$T$。* 到目前为止，求和是对$|\gamma_\rho| \le T_1$进行的。由@lem:anxf-unit-interval可知，其中有$O(\log T)$个零点，具有$T < |\gamma_\rho| \le T_1$。每个零点都有$|\frac{x^\rho}{\rho}| \le \frac xT$。我们将其忽略，代价是$O\big( \frac{x \log T}{T} \big)$。这证明了第2部分。

*第一部分.* 对于$x \ge 2$，在第二部分中令$T \to \infty$。对于$1 < x < 2$，使用相同的步骤并代入$b = 2$。佩龙公式中的误差项对这个固定的$x$而言，由@eq:anxf-perron-limit趋于$0$。其他误差项为$O_x\big( \frac{\log^2 T}{T} \big)$，其常数依赖于$x$，它们也趋于$0$。
:::

公式@eq:anxf-explicit是**黎曼显式公式**用于$\psi$。对零点的求和仅在$|\gamma_\rho| \le T$的极限意义下收敛，因为$\sum \frac{1}{|\rho|}$发散。对于$x \ge 2$，最后一个对数很小。但对于$x \to 1$，它趋于无穷大，而$\psi_0(x) = 0$。因此在接近$1$时，对零点的求和很大，尽管它收敛。

大多数情况下，较短的形式就足够了。如果$2 \le T \le x$，那么$\log^2(xT) \le 4 \log^2 x$和$\log x = O\big( \frac{x \log^2 x}{T} \big)$。因此，最后三项以及$\psi$与$\psi_0$的差值构成误差：
$$ \psi(x) = x - \sum_{|\gamma_\rho| \le T} \frac{x^\rho}{\rho} + O\Big( \frac{x \log^2 x}{T} \Big) \qquad (2 \le T \le x) . $$ {#eq:anxf-short}

::: example ex:anxf-table (由零点得到的素数公式)
表格比较了$\psi_0(x)$与@eq:anxf-explicit右边的部分，其中和具有$0$、$10$、$50$、$100$或$300$对零。

| $x$ | $\psi_0(x)$ | $0$ | $10$ | $50$ | $100$ | $300$ |
| --- | --- | --- | --- | --- | --- | --- |
| $20.5$ | $19.2657$ | $18.6633$ | $19.6556$ | $19.2796$ | $19.2207$ | $19.3076$ |
| $50.5$ | $49.4854$ | $48.6623$ | $49.4732$ | $49.6667$ | $49.5254$ | $49.4545$ |
| $97$ | $91.7580$ | $95.1622$ | $91.6581$ | $91.8562$ | $91.4911$ | $91.7902$ |
| $100.5$ | $94.0453$ | $98.6622$ | $95.7762$ | $94.9050$ | $95.0093$ | $93.7825$ |
| $1000.5$ | $996.6809$ | $998.6621$ | $997.7695$ | $994.7328$ | $994.3099$ | $996.7927$ |

$97$ 是一个质数，此时公式给出跳跃的中点 $\psi(97) - \frac12 \log 97$。误差不会逐渐减小，因为收敛不是绝对的。在 $100.5$ 时，误差大于在 $97$ 时的值：质数 $101$ 距离为 $0.5$，而 $\frac xT$ 等于 $0.19$（对于 $300$ 对，即 $T = 542$）。
:::

## 靠近一个跳跃点

每个部分和都是$x$的连续函数，但极限有跳跃。所以在素数幂附近，收敛不可能是均匀的。在@fig:anxf-gibbs中，部分和在$x = 23$附近会冲过头。冲过头的区域像$\frac xT$一样变窄，但冲过头的现象不会消失。在区间$[x_1, x_2]$上，若$x_1 \ge 2$且区间内不含素数幂，则由@eq:anxf-truncated知收敛是均匀的。

::: figure fig:anxf-gibbs {fig=t3-anxf-gibbs width=0.95}
@eq:anxf-explicit右侧靠近素数$23$处，有$30$组点线、$100$组虚线和$300$组实线。细黑线为$\psi(x)$。所有曲线都经过跳跃的中点附近，该中点用一个点标出。
:::

## 光滑形式

只要乘上一个光滑的权函数，关于收敛的一切问题就都不存在了。

::: theorem thm:anxf-smooth (光滑的显式公式)
设$w$是$C^2$类的权函数，支集在$[A, B]$内，其中$0 < A < B$，并设$W$是它的梅林变换@eq:anxf-mellin。

1. 级数 $\sum_\rho W(\rho)$ 绝对收敛，且
$$ \sum_{n = 1}^\infty \Lambda(n) \, w(n) = W(1) - \sum_\rho W(\rho) - \frac{1}{2\pi i} \int_{-1 - i\infty}^{-1 + i\infty} \frac{\zeta'}{\zeta}(s) \, W(s) \, ds . $$ {#eq:anxf-smooth}
2. 如果$A > 1$，那么最后一项（连同符号）是
$$ - \sum_{k = 1}^\infty W(-2k) = - \int_A^B \frac{w(u)}{u (u^2 - 1)} \, du . $$ {#eq:anxf-smooth-trivial}
:::

::: proof
由@prop:anxf-mellin-inversion可知，存在常数$C_w$，使得对$-1 \le \sigma \le 2$有$|W(s)| \le \frac{C_w}{|s(s + 1)|}$。当$0 < \sigma < 1$时，它至多为$\frac{C_w}{|s|^2}$。由于$\sum |\rho|^{-2} < \infty$（@thm:anzf-product），关于零点的求和绝对收敛。

*第1部分.* 在@eq:anxf-smooth-perron中取$c = 2$，左边就是在直线$\sigma = 2$上的$\frac{1}{2\pi i} \int -\frac{\zeta'}{\zeta}(s) W(s) \, ds$。我们把这条直线移到$\sigma = -1$，沿“好高度”$\pm T_1$处的水平线段移动。这些线段贡献$O\big( \frac{\log^2 T_1}{T_1^2} \big)$，它趋于$0$。留数为：在$s = 1$处为$W(1)$，在零点处为$-W(\rho)$。在$s = 0$处没有极点，因为$W$是整函数。在$\sigma = -1$上，由@lem:anxf-good-heights知$\frac{\zeta'}{\zeta}(s) = O(\log 2|s|)$，所以那里的积分绝对收敛。

*第2部分.* 现在把直线继续移到$\sigma = -U$，其中$U$取奇数。函数$-\frac{\zeta'}{\zeta} W$在$-2k$处的留数是$-W(-2k)$。由@eq:anxf-mellin知，常数$C(-U)$至多为$A^{-U} \int |w''(u)| \, u \, du$。所以当$A > 1$时，在$\sigma = -U$上的积分趋于$0$。最后$\sum_k W(-2k) = \int w(u) \sum_k u^{-2k - 1} \, du$，几何级数的和是$\frac{1}{u (u^2 - 1)}$。
:::

::: example ex:anxf-bump (素数幂的平滑计数)
在$w(u) = \big( \frac{4 (u - 50)(150 - u)}{100^2} \big)^3$上，于$[50, 150]$处，$0$处之外。此权重属于类$C^2$，在$u = 100$处为$1$，且$W(1) = \int w = \frac{320}{7} = 45.7143$。平凡零点仅给出$-0.0001$。

| 零点对 | $0$ | $1$ | $2$ | $3$ | $10$ | $30$ |
| --- | --- | --- | --- | --- | --- | --- |
| @eq:anxf-smooth右侧 | $45.7142$ | $46.2573$ | $46.1183$ | $46.0630$ | $46.1066$ | $46.1137$ |

左边是从$53$到$149$的素数幂之和，等于$46.1143$。三对零点就够精确到小数点后一位，$30$对则够精确到小数点后三位。这是权函数换来的：我们再也看不到单个的素数了。
:::

::: check chk:anxf-explicit
1. 在$x = 6$和$x = 7$处写出@eq:anxf-explicit。左边是什么？
2. 两位读者都在$x = 100.5$处使用这个公式，一位取$T = 50$，另一位取$T = 5000$。哪一位能看出$101$大于$100.5$？
3. @thm:anxf-smooth的证明中，哪里用到了$w$具有二阶导数？
:::
