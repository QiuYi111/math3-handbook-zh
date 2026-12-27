---
title: 带误差项的素数定理
---

一个波$\frac{x^\rho}{\rho}$的大小是$\frac{x^{\beta_\rho}}{|\rho|}$。所以如果所有$\beta_\rho$都远离$1$，误差$\psi(x) - x$就很小。在给出定理之前，我们先看一些大小。

| $x$ | $\lvert \psi(x) - x \rvert$ | $x e^{-\sqrt{\log x}}$ | $\sqrt x \log^2 x$ |
| --- | --- | --- | --- |
| $10^3$ | $3.3$ | $72.2$ | $1509$ |
| $10^4$ | $13.4$ | $480.8$ | $8483$ |
| $10^5$ | $51.6$ | $3360.5$ | $41915$ |
| $10^6$ | $413.4$ | $24308.7$ | $190868$ |

对每个$A$和大的$x$，第三列中的函数都小于$\frac{x}{\log^A x}$；但当$x$充分大时，它大于$x^{0.99}$。我们将证明这种形状的一个误差。最后一列属于黎曼猜想。当$x \le 10^6$时，它是最大的一项；大约从$2.3 \cdot 10^9$起，它才胜出（@fig:anxf-error）。真正的误差远小于这两者。

::: figure fig:anxf-error {fig=t3-anxf-error width=0.85}
$|\psi(y) - y|$的最大值，分别对$10 \le y \le x$（阶梯状）、$x e^{-\sqrt{\log x}}$（虚线）和$\sqrt x \log^2 x$（点线），画在对数坐标轴上。这里两个界中的常数都取了$1$，这一点我们不加证明。
:::

## 从区域到误差

下一个命题是一个机器：输入一个没有零点的区域，输出一个误差项。

::: proposition prop:anxf-region-to-error (从无零点区域到误差项)
1. 设$x \ge 2$，$2 \le T \le x$，$\eta \ge 0$。如果所有满足$|\gamma_\rho| \le T$的非平凡零点都满足$\beta_\rho \le 1 - \eta$，那么存在一个绝对常数，使得
$$ \psi(x) = x + O\Big( \Big( x^{1 - \eta} + \frac xT \Big) \log^2 x \Big) . $$ {#eq:anxf-region-to-error}
2. 设$c > 0$和$\alpha > 0$使得每个非平凡零点都满足$\beta_\rho \le 1 - \frac{c}{(\log |\gamma_\rho|)^\alpha}$。那么对每个正数$c' < c^{1/(1 + \alpha)}$和所有$x \ge 2$，
$$ \psi(x) = x + O\big( x \exp( - c' (\log x)^{1/(1 + \alpha)} ) \big) , $$ {#eq:anxf-region-power}
其中常数只依赖于$c$、$c'$和$\alpha$。
:::

::: proof
*第1部分.* 我们估计@eq:anxf-short中的和。每一项至多为$\frac{x^{1 - \eta}}{|\gamma_\rho|}$。由@lem:anxf-unit-interval知，满足$n \le |\gamma_\rho| < n + 1$的零点有$O(\log n)$个；由@prop:anzf-no-low-zero知，没有满足$|\gamma_\rho| \le 14$的零点。所以
$$ \sum_{|\gamma_\rho| \le T} \frac{1}{|\gamma_\rho|} = O\Big( \sum_{2 \le n \le T} \frac{\log n}{n} \Big) = O(\log^2 T) . $$ {#eq:anxf-inverse-heights}

*第2部分.* 对高度上界$T$，第1部分取$\eta = \frac{c}{(\log T)^\alpha}$成立。较大的$T$使$\frac xT$变小，却使$x^{-\eta}$变大。最佳选择使二者相等：$\log T = \eta \log x = \frac{c \log x}{(\log T)^\alpha}$，即$\log T = (c \log x)^{1/(1 + \alpha)}$。当$x \ge x_0$时（其中$x_0$依赖于$c$和$\alpha$），这给出$2 \le T \le x$，以及
$$ \psi(x) = x + O\big( x \log^2 x \, \exp( - (c \log x)^{1/(1 + \alpha)} ) \big) . $$
由于$c' < c^{1/(1 + \alpha)}$，因子$\log^2 x$可以放进指数里。当$2 \le x \le x_0$时，两边都有界，把常数取得更大就足够了。
:::

::: theorem thm:anxf-prime-number-error (带误差项的素数定理)
存在常数$c > 0$，使得对$x \ge 2$有
$$ \psi(x) = x + O\big( x e^{-c \sqrt{\log x}} \big) , \qquad \pi(x) = \operatorname{li}(x) + O\big( x e^{-c \sqrt{\log x}} \big) , \qquad M(x) = O\big( x e^{-c \sqrt{\log x}} \big) , $$ {#eq:anxf-prime-number-error}
其中$M(x) = \sum_{n \le x} \mu(n)$。常数$c$和误差项中的常数都可以计算出来。
:::

::: proof
*函数$\psi$.* 由@thm:anzr-zeta可知，存在一个可计算的$c_0 > 0$，满足$\beta_\rho \le 1 - \frac{c_0}{\log(|\gamma_\rho| + 2)}$。所有零点都满足$|\gamma_\rho| > 14$，所以$\log(|\gamma_\rho| + 2) \le 2 \log|\gamma_\rho|$。在@prop:anxf-region-to-error的第2部分中取$\alpha = 1$和$\frac{c_0}{2}$，就得到对每个$c < \sqrt{c_0/2}$的结论。我们选取这样的$c$，使$c \le \frac12$。

*函数$\pi$.* 我们对@prop:anpt-transfer取$E(x) = x e^{-c \sqrt{\log x}}$。函数$\sqrt t \, e^{-c \sqrt{\log t}}$在$\log t \ge c^2$上递增，所以对所有$t \ge 2$成立。因此当$2 \le t \le x$时$\frac{E(t)}{t} \le \sqrt{\frac xt} \, e^{-c \sqrt{\log x}}$成立，并且
$$ \int_2^x \frac{E(t)}{t \log^2 t} \, dt \le \frac{\sqrt x \, e^{-c \sqrt{\log x}}}{\log^2 2} \int_2^x \frac{dt}{\sqrt t} = O\big( x e^{-c \sqrt{\log x}} \big) . $$
$\frac{E(x) + \sqrt x}{\log x}$这一项也是$O(E(x))$。

*函数$M$.* $\mu(n)$的狄利克雷级数是$\frac{1}{\zeta(s)}$。它的极点是$\zeta(s)$的零点，但我们不知道留数，因为$\zeta'(\rho)$可能很小。所以我们不越过零点。我们用佩龙公式，只把积分移到无零点区域的左边界，在那里@prop:anzr-bounds给出$\frac{1}{\zeta(s)}$的界。在$s = 1$处没有极点，所以没有主项。细节见@exr:anxf-mobius-error。
:::

取第六章给出的$c_0 = \frac{1}{4100}$，常数$c$约为$0.011$。当$x = 10^6$时，因子$e^{-c \sqrt{\log x}}$为$0.96$，这什么也说明不了。该定理说的是$x \to \infty$时误差的形状。最终，对每个$A$，误差都小于$\frac{x}{\log^A x}$。第三章的证明完全没有误差项。

第六章不加证明地给出了维诺格拉多夫与科罗博夫更大的区域，其宽度为$\frac{c}{(\log t)^{2/3} (\log\log t)^{1/3}}$。所以该命题的第2部分对每个$\alpha > \frac23$都适用，给出指数$\frac{1}{1 + \alpha}$。这对每个小于$\frac35$的数都成立。已知的结果是$x \exp\big( -c (\log x)^{3/5} (\log\log x)^{-1/5} \big)$。

::: check chk:anxf-error
1. @prop:anxf-region-to-error的第2部分对$\alpha = \frac12$给出什么误差项？
2. 假设所有零点都满足$\beta_\rho \le 0.9$。在第1部分中你选哪个$T$？得到什么误差？
3. 如果只知道经典的无零点区域，为什么$T = x$是不好的选择？
:::
