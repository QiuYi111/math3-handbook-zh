---
title: 复平面上的斯特林公式
---

因子$X(s)$含伽马函数，所以我们需要在远离实轴处知道$\Gamma(z)$的大小。斯特林公式对$n!$（@thm:stirling）是否也适用于复数$z$？设
$$ S(z) = \big( z - \tfrac12 \big) \log z - z + \tfrac12 \log 2\pi . $$ {#eq:anzf-stirling-main}
表格显示了从$\log \Gamma(z)$到$S(z)$的距离。

| $z$ | $1$ | $10$ | $1 + 5i$ | $\frac12 + 10i$ | $-3 + 3i$ | $-10 + 10i$ |
|---|---|---|---|---|---|---|
| $\lvert \log\Gamma(z) - S(z) \rvert$ | $0.08106$ | $0.00833$ | $0.01636$ | $0.00833$ | $0.01964$ | $0.00589$ |
| $1/(12 \lvert z \rvert)$ | $0.08333$ | $0.00833$ | $0.01634$ | $0.00832$ | $0.01964$ | $0.00589$ |

在所有这些方向上，误差都接近$\frac{1}{12|z|}$。在负实轴附近，这个结论不成立，因为$\Gamma$在负实轴上有极点，所以定理必须要求$z$远离这条射线。

## 哪个对数

在没有$(-\infty, 0]$的平面中，函数$\Gamma$没有零点也没有极点，因此它在该区域上有全纯对数（@cor:cint-log-simply-connected）。我们记$\log \Gamma(z)$为在$z > 0$处为实数的那个。

::: pitfall pit:anzf-log-gamma (两个对数)
$\log\Gamma(z)$不是数$\Gamma(z)$的对数的主值。$\log \Gamma(\frac12 + 10i)$的虚部是$13.03$，而主值的虚部在$(-\pi, \pi]$内。
:::

## 定理

::: theorem thm:anzf-stirling (复平面上的斯特林公式)
对不含$(-\infty, 0]$的复平面上的$z$，
$$ \log \Gamma(z) = \big( z - \tfrac12 \big) \log z - z + \tfrac12 \log 2\pi + R(z) , \qquad R(z) = \frac12 \int_0^\infty \frac{\{x\} - \{x\}^2}{(x + z)^2} \, dx . $$ {#eq:anzf-stirling}
设 $0 < \delta \le \pi$。若 $z \neq 0$ 且 $|\arg z| \le \pi - \delta$，则
$$ |R(z)| \le \frac{1}{12 \, |z| \sin^2(\delta/2)} . $$ {#eq:anzf-stirling-bound}
:::

这就是**复平面上的斯特林公式**。当 $z > 0$ 时界为 $\frac{1}{12z}$（取 $\delta = \pi$），当 $\operatorname{Re} z > 0$ 时界为 $\frac{1}{6|z|}$（取 $\delta = \frac\pi2$）。该界随 $\delta \to 0$ 增长，所以只有固定的扇形区域内才有固定的常数（@fig:anzf-stirling）。

::: figure fig:anzf-stirling {fig=t3-anzf-stirling width=0.95}
左图：扇形$|\arg z| \le \pi - \delta$，其中$\delta = \frac\pi6$，以及扇形内的三条射线。右图：$|z| \cdot |R(z)|$沿这些射线的值，分别对应$\arg z = 0$（实线）、$\frac\pi2$（虚线）和$\frac{5\pi}{6}$（点线）。三者都趋于细线$\frac1{12}$。第三条在$|z|$较小时会摆动。
:::

::: proof
我们对高斯乘积取对数，并利用欧拉-麦克劳林公式计算该和。

*第1步：有限形式。* 设 $L_n(z) = \log n! + z \log n - \sum_{j = 0}^n \log(z + j)$。由 @eq:gz-gauss，$e^{L_n(z)} \to \Gamma(z)$。对 $f(x) = \log(x + z)$ 在 $[0, n]$ 上使用 @eq:anzf-euler-maclaurin，并取 $m = 2$。由于 $f'(x) = \frac{1}{x + z}$ 且 $f''(x) = -\frac{1}{(x + z)^2}$，含 $B_2$ 和 $\tilde B_2$ 的项为
$$ \frac{1}{12} \Big( \frac{1}{n + z} - \frac1z \Big) + \frac12 \int_0^n \frac{\tilde B_2(x)}{(x + z)^2} \, dx = - \frac12 \int_0^n \frac{\frac16 - \tilde B_2(x)}{(x + z)^2} \, dx = - R_n(z) , $$
其中$R_n(z) = \frac12 \int_0^n \frac{\{x\} - \{x\}^2}{(x + z)^2} \, dx$。$f$的积分是$(n + z) \log(n + z) - n - z \log z$。所以
$$ \sum_{j = 0}^n \log(z + j) = \big( n + z + \tfrac12 \big) \log(n + z) - n - \big( z - \tfrac12 \big) \log z - R_n(z) . $$

*第2步：极限。* 由@thm:stirling，$\log n! = (n + \frac12) \log n - n + \frac12 \log 2\pi + o(1)$。所以
$$ L_n(z) = \big( z - \tfrac12 \big) \log z + \tfrac12 \log 2\pi + R_n(z) - \big( n + z + \tfrac12 \big) \log\big( 1 + \tfrac zn \big) + o(1) . $$
当$n \to \infty$时，$o(1)$之前的乘积趋于$z$。所以$L_n(z)$趋于$L(z) = S(z) + R(z)$，且$e^{L(z)} = \Gamma(z)$。

*第3步：分支。* 积分$R(z)$在割平面的紧子集上一致收敛，所以$L$连续。差$L(z) - \log \Gamma(z)$连续，其值是$2\pi i$的整数倍。当$z > 0$时，两个函数都是实数，所以差在那里为$0$，于是在整个割平面上它都是$0$。

*第4步：估计。* 设$r = |z|$和$x \ge 0$。由于$\cos(\arg z) \ge -\cos \delta$，
$$ |x + z|^2 \ge x^2 + r^2 - 2xr \cos \delta = (x + r)^2 - 4xr \cos^2 \tfrac\delta2 \ge (x + r)^2 \sin^2 \tfrac\delta2 , $$
其中最后一步使用了$4xr \le (x + r)^2$。因此$|R(z)| \sin^2 \frac\delta2 \le \frac12 \int_0^\infty \big( \frac16 - \tilde B_2(x) \big) \frac{dx}{(x + r)^2}$。由@thm:anzf-zeta-em的证明第3步，结合递减凸函数$g(x) = (x + r)^{-2}$，包含$\tilde B_2$的部分具有积分$\ge 0$。因此右边至多为$\frac{1}{12} \int_0^\infty \frac{dx}{(x + r)^2} = \frac{1}{12r}$。
:::

对@eq:anzf-stirling作积分号下的微分。第4步给出的界是$|R'(z)| \le \frac14 \int_0^\infty \frac{dx}{|x + z|^3} = O_\delta(|z|^{-2})$，所以在同一扇形内，对$|z| \ge 1$，
$$ \frac{\Gamma'}{\Gamma}(z) = \log z - \frac{1}{2z} + O_\delta\Big( \frac{1}{|z|^2} \Big) . $$ {#eq:anzf-digamma}

::: remark rem:anzf-stirling-series (更多项)
用$m = 2K + 2$代替$2$，同样的证明得到$S(z)$之后的各项$\sum_{k = 1}^K \frac{B_{2k}}{2k (2k - 1) z^{2k - 1}}$，以及误差项$O_{K, \delta}(|z|^{-2K - 1})$。本章的程序在把$z$移位到$\operatorname{Re} z \ge 12$之后，使用$K = 10$。
:::

## 竖线上的估计大小

::: corollary cor:anzf-gamma-size (伽马函数的估计大小)
设 $a < b$。对于 $a \le \sigma \le b$ 和 $|t| \ge 1$，
$$ |\Gamma(\sigma + it)| = \sqrt{2\pi} \, |t|^{\sigma - 1/2} \, e^{-\pi|t|/2} \Big( 1 + O\Big( \frac{1}{|t|} \Big) \Big) , $$ {#eq:anzf-gamma-size}
其中常数只依赖于$a$和$b$。
:::

::: proof
由于$\Gamma(\bar z) = \overline{\Gamma(z)}$，令$t \ge 1$。命题中所有$z = \sigma + it$都在同一个扇形$|\arg z| \le \pi - \delta$内，其中$\delta$只依赖于$a$。所以$R(z) = O(\frac1t)$。$S(z)$的实部是$(\sigma - \frac12) \log |z| - t \arg z - \sigma + \frac12 \log 2\pi$。这里$\log|z| = \log t + O(\frac{1}{t^2})$，且$\arg z = \frac\pi2 - \arctan\frac\sigma t = \frac\pi2 - \frac\sigma t + O(\frac{1}{t^3})$。所以$-t \arg z - \sigma = -\frac{\pi t}{2} + O(\frac{1}{t^2})$。取指数。
:::

::: example ex:anzf-gamma-ten (伽马函数的一个值)
在$z = \frac12 + 10i$处，公式给出$\sqrt{2\pi} \, e^{-5\pi} = 3.7775 \cdot 10^{-7}$。@exr:gz-gamma-critical的精确值$\sqrt{\pi/\cosh 10\pi}$与它前几位数字相同。在$\sigma = 2$处，$|\Gamma(2 + it)|$与主项的商在$t = 5$时为$1.0198$，在$t = 50$时为$1.0002$。
:::

::: proposition prop:anzf-factor-size (因数的大小)
设 $a < b$。对于 $a \le \sigma \le b$ 和 $|t| \ge 1$，
$$ |X(\sigma + it)| = \Big( \frac{|t|}{2\pi} \Big)^{1/2 - \sigma} \Big( 1 + O\Big( \frac{1}{|t|} \Big) \Big) , $$ {#eq:anzf-factor-size}
其中常数只依赖于$a$和$b$。在临界线上$|X(\frac12 + it)| = 1$。
:::

::: proof
令$|t| \ge 2$，并使用@eq:anzf-factor-symmetric。由@eq:anzf-gamma-size在$\frac{1 - s}{2}$和$\frac s2$处，其虚部大小为$\frac{|t|}{2}$，常数与指数项相互抵消。剩下的是$\pi^{\sigma - 1/2} \big( \frac{|t|}{2} \big)^{\frac{1 - \sigma}{2} - \frac\sigma2} = \big( \frac{|t|}{2\pi} \big)^{1/2 - \sigma}$乘以$1 + O(\frac{1}{|t|})$。对于$1 \le |t| \le 2$，两边之商在紧集上连续，因此有界。最后一句话是@exr:anzf-factor-line。
:::

这解释了第2.1节第一个表格的第三列。@fig:anzf-factor画出了三条线上的$|X|$。

::: figure fig:anzf-factor {fig=t3-anzf-factor width=0.8}
$|X(\sigma + it)|$随$1 \le t \le 100$变化，画在三条直线$\sigma = -\frac12$（实线）、$\sigma = \frac12$（虚线，等于$1$）和$\sigma = \frac32$（点线）上，两坐标轴都取对数刻度。斜率分别为$1$、$0$和$-1$。
:::

::: check chk:anzf-stirling
1. $\Gamma(3 + 100i)$的大小是多少？它写成小数时，小数点后有多少个零？
2. 为什么@eq:anzf-stirling-bound在$z = -2.5$处什么也没说？
3. $|X(s)|$在哪些竖直线上当$t \to \infty$时趋于$0$？
:::
