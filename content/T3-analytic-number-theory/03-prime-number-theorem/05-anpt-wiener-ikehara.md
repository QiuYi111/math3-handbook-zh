---
title: 没有界 A(x) = O(x)
---

对于素数，切比雪夫界在证明开始前就给出$A(x) = O(x)$。下面是一个序列，对它还没有现成的这种界。

把$n$写成因式$\ge 2$的乘积，因式的顺序视为不同。对于$n = 6$，有三种乘积：$6$、$2 \cdot 3$和$3 \cdot 2$。设$h(n)$为这些乘积的个数，其中$h(1) = 1$对应不含因式的乘积。含$k$个因式的乘积，其狄利克雷级数为$(\zeta(s) - 1)^k$，所以
$$ \sum_{n = 1}^\infty \frac{h(n)}{n^s} = \sum_{k = 0}^\infty (\zeta(s) - 1)^k = \frac{1}{2 - \zeta(s)} , $$ {#eq:anpt-ordered-series}
只要$\lvert \zeta(s) - 1 \rvert < 1$。实轴上最右边的极点在点$\rho = 1.728647\ldots$，满足$\zeta(\rho) = 2$。所以我们预计和的大小约为$x^\rho$。但如何事先看出$\sum_{n \le x} h(n) = O(x^\rho)$？

维纳-饭冢定理对$A(x)$不要求有界，并且对函数在直线上的条件要求也更少。

::: theorem thm:anpt-wiener-ikehara (维纳-伊凯拉定理)
设$A \colon [1, \infty) \to [0, \infty)$是一个不减函数。假设积分$F(s) = s \int_1^\infty A(x)\, x^{-s - 1}\, dx$当$\sigma > 1$时收敛，且存在常数$c$，使得$F(s) - \frac{c}{s - 1}$可延拓为所有满足$\sigma \ge 1$的$s$上的连续函数。则当$x \to \infty$时，$\frac{A(x)}{x} \to c$。
:::

这就是**维纳-饭冢定理**[@ikehara1931; @wiener1932]。若$A(x) = \sum_{n \le x} a_n$且$a_n \ge 0$，则由@prop:ands-integral-formula得$F(s) = \sum a_n n^{-s}$。我们只陈述该定理，证明见[@montgomeryvaughan2007，第 8.3 节]。我们证明延拓更光滑的情形。这一情形足以本书全部使用。

::: proposition prop:anpt-ikehara-smooth (光滑情形)
设 $A$、$F$ 和 $c$ 如 @thm:anpt-wiener-ikehara 中所述，且设 $G(s) = F(s) - \frac{c}{s - 1}$ 为 $\sigma > 1$。假设 $G$ 在直线处等于 $C^1$。这意味着在闭半平面 $\sigma \ge 1$ 上存在两个连续函数，其中一个等于 $G$，另一个等于 $G'$ 对于 $\sigma > 1$。则 $\frac{A(x)}{x} \to c$ 对于 $x \to \infty$。
:::

若$G$可延拓为包含该闭半平面的开集上的全纯函数，则它到直线为止是$C^1$的。

证明对点$y$附近的$B(u) = A(e^u)\, e^{-u}$取加权平均。权重是一个窄峰，其傅里叶积分只用到$\lvert t \rvert \le 2\lambda$上的值。因此，只要直线的一段是有界的，就能得到平均值的极限。最后，$A$不减，所以$B$与其平均值不能相差太多。

::: proof
峰值。对于$\lambda > 0$和实数$y$设
$$ K_\lambda(y) = \frac12 \int_{-2\lambda}^{2\lambda} \Big( 1 - \frac{\lvert t \rvert}{2\lambda} \Big)\, e^{ity}\, dt = \frac{\sin^2(\lambda y)}{\lambda y^2} , \qquad K_\lambda(0) = \lambda . $$ {#eq:anpt-peak}
第二种形式由一次分部积分得到，它表明$K_\lambda(y) \ge 0$。利用$w(v) = \frac{\sin^2 v}{v^2}$，代换$v = \lambda y$得到$\int_{-\infty}^\infty K_\lambda(y)\, dy = \int_{-\infty}^\infty w(v)\, dv = I$，其中$0 < I < \infty$。$I$的值无关紧要。

第一步：$\delta > 0$的公式。设$B(u) = A(e^u)\, e^{-u}$。首先需要$A$的一个弱界。对$\eta > 0$和$x \ge 1$，有$F(1 + \eta) \ge (1 + \eta) \int_x^\infty A(v)\, v^{-2 - \eta}\, dv \ge A(x)\, x^{-1 - \eta}$，因为当$v \ge x$时$A(v) \ge A(x)$。所以$A(x) = O_\eta(x^{1 + \eta})$，且当$u \ge 0$时$B(u) = O_\eta(e^{\eta u})$。设$\delta > 0$，设$t$为实数，并设$s = 1 + \delta + it$。代换$x = e^u$给出
$$ g_\delta(t) = \int_0^\infty (B(u) - c)\, e^{-\delta u - itu}\, du = \frac{F(s)}{s} - \frac{c}{s - 1} = \frac{G(s) - c}{s} . $$ {#eq:anpt-g-delta}
固定实数$y$。乘以$\frac12 \big( 1 - \frac{\lvert t \rvert}{2\lambda} \big)\, e^{ity}$，并在$\lvert t \rvert \le 2\lambda$上积分。对$u \le U$的那部分积分，可以交换两个积分的次序（@thm:fubini-box）。由$\eta = \frac\delta2$时的弱界，含$u > U$的那部分对一切$t$都是$O_\delta(e^{-\delta U/2})$。所以可以令$U \to \infty$，并且
$$ \int_0^\infty (B(u) - c)\, e^{-\delta u}\, K_\lambda(y - u)\, du = \frac12 \int_{-2\lambda}^{2\lambda} \Big( 1 - \frac{\lvert t \rvert}{2\lambda} \Big)\, e^{ity}\, g_\delta(t)\, dt . $$ {#eq:anpt-smooth-delta}

第二步：极限$\delta \to 0$。记$G(1 + it)$为$G$的连续延拓，并记$g_0(t) = \frac{G(1 + it) - c}{1 + it}$。紧矩形上的连续函数一致连续。所以$g_\delta \to g_0$对$\lvert t \rvert \le 2\lambda$一致成立，而@eq:anpt-smooth-delta的右边趋于以$g_0$替代后的同一积分。左边$c \int_0^\infty e^{-\delta u} K_\lambda(y - u)\, du \to c \int_0^\infty K_\lambda(y - u)\, du$，因为$K_\lambda$的积分有限。所以$\int_0^\infty B(u)\, e^{-\delta u} K_\lambda(y - u)\, du$有有限极限$\ell$。它的被积函数$\ge 0$在$\delta$减小时不减。因此，对每个$U$，$B(u) K_\lambda(y - u)$在$[0, U]$上的积分至多为$\ell$，而$[0, \infty)$上的积分收敛且等于$\ell$。我们已经证明
$$ \int_0^\infty (B(u) - c)\, K_\lambda(y - u)\, du = \frac12 \int_{-2\lambda}^{2\lambda} \Big( 1 - \frac{\lvert t \rvert}{2\lambda} \Big)\, e^{ity}\, g_0(t)\, dt . $$ {#eq:anpt-smooth-zero}

第三步：极限$y \to \infty$。设$k(t) = \big( 1 - \frac{\lvert t \rvert}{2\lambda} \big)\, g_0(t)$。该函数连续，且在$\pm 2\lambda$处为 0。由假设，$g_0$有连续导数，因为$g_\delta'$也一致收敛。所以$k$在$[-2\lambda, 0]$和$[0, 2\lambda]$上都有连续导数。我们在两个区间上分部积分。0 处的项相消，并且
$$ \Big\lvert \int_{-2\lambda}^{2\lambda} k(t)\, e^{ity}\, dt \Big\rvert = \Big\lvert \frac{1}{iy} \int_{-2\lambda}^{2\lambda} k'(t)\, e^{ity}\, dt \Big\rvert \le \frac1y \int_{-2\lambda}^{2\lambda} \lvert k'(t) \rvert\, dt \to 0 . $$
@eq:anpt-smooth-zero的左边趋近于 0。由于$\int_0^\infty K_\lambda(y - u)\, du \to I$，结合$v = \lambda(y - u)$，对每一个$\lambda > 0$成立。
$$ \int_{-\infty}^{\lambda y} B\Big( y - \frac v\lambda \Big)\, w(v)\, dv \to cI \qquad (y \to \infty) . $$ {#eq:anpt-mean-limit}

*第4步：从均值到$B$的上界。* 设$V > 0$且$\lvert v \rvert \le V$，并设$y$很大。由于$A$不减小，
$$ B\Big( y - \frac v\lambda \Big) \ge A(e^{y - V/\lambda})\, e^{-y - V/\lambda} = B\Big( y - \frac V\lambda \Big)\, e^{-2V/\lambda} . $$
我们省略@eq:anpt-mean-limit中$\lvert v \rvert > V$的部分，它是$\ge 0$。由此得到$\limsup B(y) \cdot e^{-2V/\lambda} \int_{-V}^V w(v)\, dv \le cI$。令$\lambda \to \infty$，再令$V \to \infty$。结果是$\limsup B(y) \le c$。特别地，存在一个数$b$，对所有$u \ge 0$都有$B(u) \le b$。

*第5步：下界。* 同理可得，对$\lvert v \rvert \le V$有$B(y - \frac v\lambda) \le B(y + \frac V\lambda)\, e^{2V/\lambda}$。对$\lvert v \rvert > V$，我们用$B \le b$。所以
$$ cI \le \liminf_{y \to \infty} B(y) \cdot e^{2V/\lambda} \int_{-V}^V w(v)\, dv + b \int_{\lvert v \rvert > V} w(v)\, dv . $$
设 $\lambda \to \infty$，然后 $V \to \infty$。最后一项趋于 0，且 $\liminf B(y) \ge c$。所以 $B(y) \to c$，这就是结论。
:::

::: corollary cor:anpt-ikehara-power (其他指数)
设$\rho > 0$。设$A \colon [1, \infty) \to [0, \infty)$不减小，$F(s) = s \int_1^\infty A(x)\, x^{-s - 1}\, dx$在$\sigma > \rho$处收敛，并假设直到直线$\sigma = \rho$，$F(s) - \frac{c}{s - \rho}$都是$C^1$。那么对$x \to \infty$有$\frac{A(x)}{x^\rho} \to \frac c\rho$。
:::

::: proof
设$A_1(x) = A(x^{1/\rho})$。作代换$x = v^\rho$，得到$s \int_1^\infty A_1(x)\, x^{-s - 1}\, dx = \rho s \int_1^\infty A(v)\, v^{-\rho s - 1}\, dv = F(\rho s)$。在$s = 1$附近，$F(\rho s)$的极点处为$\frac{c}{\rho s - \rho} = \frac{c/\rho}{s - 1}$。由@prop:anpt-ikehara-smooth得$\frac{A_1(x)}{x} \to \frac c\rho$。用$x^\rho$代替$x$。
:::

对于有序乘积，$\frac{1}{2 - \zeta(s)}$在$\rho$处的留数是$-\frac{1}{\zeta'(\rho)}$。所以，取$C = -\frac{1}{\rho\, \zeta'(\rho)} = 0.318174$时有$\sum_{n \le x} h(n) \sim C x^\rho$。对$x = 10^6$，和为$7\,509\,428\,756$，除以$Cx^\rho$的商是$1.0024$。在@exr:anpt-ordered-products中，你验证直线$\sigma = \rho$上的假设。

## 符号从哪里出现

@thm:anpt-tauberian和@thm:anpt-wiener-ikehara的 (b) 部分需要$A$不减小。能去掉这个条件吗？

::: example ex:anpt-signs (带符号的级数)
设$a_n = (-1)^{n + 1} n$。这些和为$1, -1, 2, -2, 3, -3, \dots$。一般地，对奇数$N$有$A(N) = \frac{N + 1}{2}$，对偶数$N$有$A(N) = -\frac N2$。所以$A(x) = O(x)$，但$\frac{A(x)}{x}$在$\frac12$附近和在$-\frac12$附近来回摆动，永不停息。

函数在$\sigma > 1$时为$F(s) = \sum \frac{(-1)^{n + 1}}{n^{s - 1}} = (1 - 2^{2 - s})\, \zeta(s - 1)$。它在整个平面上全纯：在$s = 2$处，第一个因子抵消了极点。因此，除符号外，@thm:anpt-tauberian的所有假设在$c = 0$时都成立，而 (b) 的结论不成立。

第 (a) 部分仍然成立。由@eq:anpt-shift，积分$\int_1^\infty \frac{A(x)}{x^2}\, dx$等于$F(1) = -\zeta(0) = \frac12$。从$N$到$N + 1$的区间给出同样的结果：$\frac12 \big( 1 - \frac13 + \frac13 - \frac15 + \cdots \big) = \frac12$。
:::

所以，$\frac{A(x)}{x}$的极限还需要一个禁止剧烈摆动的事实。单侧有界就够了，例如$a_n \ge -1$（@exr:anpt-one-sided）。

::: check chk:anpt-wiener-ikehara
1. 用定义计算$h(8)$，并用规则$h(n) = \sum_{d \mid n,\ d < n} h(d)$检验。
2. 在证明的哪些步骤中，我们用到了$A$不减小？
3. 假设$F(s) - \frac{1}{(s - 1)^2}$在整个平面上全纯。该定理能否对$F$以某个$c$成立？
:::
