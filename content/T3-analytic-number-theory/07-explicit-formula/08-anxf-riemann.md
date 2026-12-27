---
title: 黎曼假设给出什么
---

如果所有零点都满足$\beta_\rho = \frac12$，那么每条波的大小都是$\frac{\sqrt x}{|\rho|}$。黎曼假设尚未证明。但可以证明它的威力：它等价于一个关于素数的命题。

::: theorem thm:anxf-rh-error (黎曼假设与误差项)
下列陈述是等价的。

1. 黎曼猜想。
2. 当$x \ge 2$时，$\psi(x) = x + O(\sqrt x \log^2 x)$。
3. 对每个$\varepsilon > 0$，当$x \ge 2$时，有$\psi(x) = x + O_\varepsilon(x^{1/2 + \varepsilon})$。

如果它们成立，那么当$x \ge 2$时，$\pi(x) = \operatorname{li}(x) + O(\sqrt x \log x)$。
:::

::: proof
*从1到2。* 在@prop:anxf-region-to-error的第1部分中取$T = x$和$\eta = \frac12$。对$\pi(x)$的命题由@prop:anpt-transfer和$E(x) = \sqrt x \log^2 x$得出，因为$\int_2^x \frac{dt}{\sqrt t} \le 2 \sqrt x$。由2推出3，因为$\log^2 x = O_\varepsilon(x^\varepsilon)$。

*从3到1。* 对$\sigma > 1$，积分公式@eq:ands-integral-formula结合$\psi(x)$和$\int_1^\infty x^{-s} dx = \frac{1}{s - 1}$给出
$$ - \frac{\zeta'(s)}{s \, \zeta(s)} - \frac{1}{s - 1} = \int_1^\infty \big( \psi(x) - x \big) x^{-s - 1} \, dx . $$ {#eq:anxf-difference-integral}
由3可知，该积分在$\sigma \ge \frac12 + 2\varepsilon$上对每个$\varepsilon > 0$绝对且一致收敛。因此右边在$\sigma > \frac12$（@prop:cif-integral-holomorphic,@thm:cif-weierstrass）内是全纯的。（@thm:cif-identity表明左边在该处无极点。但它在$\zeta(s)$的每一个零点处都有极点。所以$\zeta(s)$在$\sigma > \frac12$处无零点，且由对称性，在$0 < \sigma < \frac12$处也无零点。
:::

在该假设下，还可以给出常数。舍恩菲尔德证明了它蕴含：当$x \ge 73.2$时，$|\psi(x) - x| \le \frac{1}{8\pi} \sqrt x \log^2 x$[@schoenfeld1976]。在$x = 10^6$处，这个界是$7594$，而真实的误差是$413$。

## 误差不会更小

误差能比$\sqrt x$小吗？不能，而这不需要任何假设。

::: theorem thm:anxf-oscillation (差不会比平方根小)
设$\rho_1 = \frac12 + i \gamma_1$是（第一个）零点，其中$\gamma_1 = 14.1347\ldots$，并设它的阶为$m \ge 1$。那么
$$ \limsup_{x \to \infty} \frac{\psi(x) - x}{\sqrt x} \ge \frac{m}{|\rho_1|} , \qquad \liminf_{x \to \infty} \frac{\psi(x) - x}{\sqrt x} \le - \frac{m}{|\rho_1|} , \qquad \frac{1}{|\rho_1|} = 0.0707\ldots $$ {#eq:anxf-oscillation}
:::

::: proof
我们证明第一个命题。如果它不成立，那么存在数$c < \frac{m}{|\rho_1|}$和$x_0$，使得对一切$x \ge x_0$有$A(x) = c \sqrt x - (\psi(x) - x) \ge 0$。思路是对$A$用兰道引理，并考察点$\rho_1$。由@eq:anxf-difference-integral，对$\sigma > 1$
$$ I(s) = \int_1^\infty A(x) \, x^{-s - 1} \, dx = \frac{c}{s - \frac12} + \frac{\zeta'(s)}{s \, \zeta(s)} + \frac{1}{s - 1} . $$ {#eq:anxf-landau-integral}

*第1步：积分在$\sigma > \frac12$时收敛。* 右边在每个实数$s > \frac12$处全纯。在$s = 1$处两个极点相消，并且由@eq:anzf-negative，$\zeta(s)$在$(\frac12, 1)$上无零点。由@cor:ands-landau-integral，$I$的收敛横坐标将是一个奇点。所以它至多为$\frac12$。于是$I$在$\sigma > \frac12$上全纯，且@eq:anxf-landau-integral在那里成立。

*第2步：点$\rho_1$。* 因为对$x \ge x_0$有$A(x) \ge 0$，所以对$\frac12 < \sigma \le 1$有$|I(\sigma + i\gamma_1)| \le I(\sigma) + K$，其中$K = 2 \int_1^{x_0} |A(x)| \, x^{-3/2} dx$。乘以$\sigma - \frac12$，并令$\sigma \to \frac12$。在右边，只有$\frac12$处的极点有贡献，因为$\zeta(\frac12) \neq 0$，极限是$c$。在左边，函数$\frac{\zeta'}{\zeta}$在$\rho_1$处的留数为$m$，极限是$\frac{m}{|\rho_1|}$。所以$\frac{m}{|\rho_1|} \le c$，矛盾。

对第二个命题，用$A(x) = c \sqrt x + (\psi(x) - x)$。@eq:anxf-landau-integral的最后两项都变号，其余不变。
:::

如果黎曼假设不成立，那么第1步已产生矛盾，因为$I$在$\sigma > \frac12$处会有极点。如果它成立，才需要第2步。

对$10 \le x \le 10^6$，@fig:anxf-oscillation中的商介于$-0.956$和$0.711$之间。在$[10, 1100]$的整数中，它的最大绝对值是$0.7049$，在$x = 222$处取得。这不是对所有$x$的界。1914年，利特尔伍德证明了：存在任意大的$x$，使$\psi(x) - x > c \sqrt x \log\log\log x$；也存在任意大的$x$，使$\psi(x) - x < -c \sqrt x \log\log\log x$，其中$c > 0$是常数[@littlewood1914]，【@ingham1932，第5章】。我们不证明这一点。

::: figure fig:anxf-oscillation {fig=t3-anxf-oscillation width=0.95}
对数轴上$10 \le x \le 10^6$范围内商$\frac{\psi(x) - x}{\sqrt x}$。虚线在$\pm \frac{1}{|\rho_1|} = \pm 0.0707$处。由定理，曲线会无穷多次回到这两条线的每个邻域，并在两侧越过它们。
:::

对素数个数还有第二种效应。和$\psi(x)$也计入素数的平方，而$\pi(x)$不计入。这使$\pi(x)$比$\operatorname{li}(x)$低约$\frac{\sqrt x}{\log x}$。波除以$\log x$后阶相同，但对小的$x$它们更小。所以从$x = 8$起的所有表格中都有$\pi(x) < \operatorname{li}(x)$。利特尔伍德定理说，对任意大的$x$，$\pi(x) - \operatorname{li}(x)$也会大于$c \frac{\sqrt x}{\log x} \log\log\log x$；对另一些任意大的$x$，它小于这个值的相反数。所以符号无穷多次改变。

## 算术级数

在广义黎曼假设下，素数也对所有$q$同时具有良好分布。

::: corollary cor:anxf-grh-progressions (广义假设下算术级数中的素数)
假设广义黎曼假设成立（@def:anzr-grh）。那么存在绝对常数，使得对$x \ge 2$、$1 \le q \le x$和$\gcd(a, q) = 1$，
$$ \psi(x; q, a) = \frac{x}{\varphi(q)} + O(\sqrt x \log^2 x) . $$ {#eq:anxf-grh-progressions}
:::

::: proof
特征的正交性给出$\psi(x; q, a) = \frac{1}{\varphi(q)} \sum_\chi \overline{\chi(a)} \, \psi(x, \chi)$。由@thm:anxf-explicit-l的第3部分和@thm:anxf-rh-error，主特征$\chi_0$给出$\frac{1}{\varphi(q)} \big( x + O(\sqrt x \log^2 x) \big)$。对$\chi \neq \chi_0$，在@thm:anxf-explicit-l的第2部分中取$T = x$。所有零点都满足$\beta_\rho = \frac12$，所以由@eq:anxf-unit-interval-l，
$$ |\psi(x, \chi)| \le \sqrt x \sum_{|\gamma_\rho| \le x} \frac{1}{|\rho|} + O(\log^2 qx + \sqrt x \log q) = O(\sqrt x \log^2 qx) . $$
这里$\log qx \le 2 \log x$。对$\varphi(q)$个特征取平均，有同样的界。
:::

只有当$q$小于约$\frac{\sqrt x}{\log^2 x}$时，主项才大于误差。第11章在没有假设的情况下证明：对直到$\frac{\sqrt x}{\log^B x}$的大多数$q$，主项都更大，其中有一个常数$B$。

::: check chk:anxf-riemann
1. 假设$\psi(x) = x + O(x^{0.6})$。这对零点意味着什么？
2. 在@thm:anxf-oscillation的证明中，哪里用到了对$\frac12 \le s < 1$有$\zeta(s) \neq 0$？
3. 当$q = x$时，@cor:anxf-grh-progressions说什么？
:::
