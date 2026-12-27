---
title: 一个陶伯型定理及其证明
---

我们已知函数$-\frac{\zeta'(s)}{\zeta(s)}$在直线$\sigma = 1$上每一点附近的情况，想要求出和$\psi(x)$。把函数的信息转化为其系数的定理，叫做陶伯型定理。

一个小例子说明了困难所在。设对$t \ge 0$有$f(t) = \cos t$。当$\operatorname{Re} z > 0$时，我们有$\int_0^\infty f(t) e^{-zt}\, dt = \frac{z}{z^2 + 1}$，它在$z = 0$处的值为0。但积分$\int_0^T \cos t\, dt = \sin T$没有极限。函数"知道"这一点：它在直线$\operatorname{Re} z = 0$上的$\pm i$处有极点。纽曼定理指出，没有这样的奇点，积分就收敛。

::: theorem thm:anpt-newman (纽曼解析定理)
设$f \colon [0, \infty) \to \mathbb{C}$有界，并在每个有界区间上是黎曼可积的。对于$\operatorname{Re} z > 0$，令$g(z) = \int_0^\infty f(t)\, e^{-zt}\, dt$。假设$g$可扩展为在包含所有$z$且满足$\operatorname{Re} z \ge 0$的开集$U$上的全纯函数。则积分$\int_0^\infty f(t)\, dt$收敛，其值为$g(0)$。
:::

这是**纽曼陶伯型定理**。思路是把$g(0) - \int_0^T f(t)\, dt$写成围绕0的围道积分（@fig:anpt-contour）。被积函数中一个巧妙的因子使远离0的部分很小；直线左侧的部分含有$e^{zT}$，当$\operatorname{Re} z < 0$时，它在$T \to \infty$时趋于0。

::: figure fig:anpt-contour {fig=t3-anpt-contour width=0.62}
纽曼的围道。$C_+$是右半圆。$C_-$由$\operatorname{Re} z = -\delta$上的线段和两段短弧组成，位于集合$U$内（阴影部分，边界为虚线）。对于整函数$g_T$，可以用虚线半圆$C_-'$代替它。
:::

::: proof
设对一切$t$有$\lvert f(t) \rvert \le B$。当$T > 0$时，令$g_T(z) = \int_0^T f(t)\, e^{-zt}\, dt$。对每个$z$，级数$e^{-zt} = \sum_k \frac{(-zt)^k}{k!}$在$0 \le t \le T$上一致收敛，所以由@prop:nsp-integral-limit可知$g_T(z) = \sum_k \frac{(-z)^k}{k!} \int_0^T f(t)\, t^k\, dt$。这个幂级数对每个$z$都收敛，所以$g_T$在$\mathbb{C}$上全纯。我们要证明：当$T \to \infty$时，$g_T(0) \to g(0)$。

*围道。*固定$R > 0$。从$-iR$到$iR$的线段是开集$U$的紧子集。所以存在$\delta$，满足$0 < \delta \le \frac R2$，使得矩形$-\delta \le \operatorname{Re} z \le 0$、$\lvert \operatorname{Im} z \rvert \le R$包含在$U$中。这个$\delta$依赖于$R$。令$C$为满足$\lvert z \rvert \le R$且$\operatorname{Re} z \ge -\delta$的所有$z$所成集合的边界，取正向。$C$及其内部包含在$U$中。令$C_+$为$C$中满足$\operatorname{Re} z \ge 0$的部分，$C_-$为其余部分，如图@fig:anpt-contour所示。

函数$(g(z) - g_T(z))\, e^{zT} \big( 1 + \frac{z^2}{R^2} \big) \frac1z$在$U$上全纯，除了$z = 0$之外，其留数为$g(0) - g_T(0)$。根据留数定理（@thm:res-residue-theorem）
$$ g(0) - g_T(0) = \frac{1}{2\pi i} \oint_C \big( g(z) - g_T(z) \big)\, e^{zT} \Big( 1 + \frac{z^2}{R^2} \Big) \frac{dz}{z} . $$ {#eq:anpt-newman-contour}
令$z = x + iy$。在圆$\lvert z \rvert = R$上，$\frac1z = \frac{\bar z}{R^2}$成立，所以
$$ \Big( 1 + \frac{z^2}{R^2} \Big) \frac1z = \frac{\bar z + z}{R^2} = \frac{2x}{R^2} . $$ {#eq:anpt-newman-factor}

*$C_+$上的积分。*当$x > 0$时
$$ \lvert g(z) - g_T(z) \rvert = \Big\lvert \int_T^\infty f(t)\, e^{-zt}\, dt \Big\rvert \le B \int_T^\infty e^{-xt}\, dt = \frac{B e^{-xT}}{x} . $$
我们有$\lvert e^{zT} \rvert = e^{xT}$。当@eq:anpt-newman-factor时，被积函数的绝对值至多为$\frac{B e^{-xT}}{x} \cdot e^{xT} \cdot \frac{2x}{R^2} = \frac{2B}{R^2}$。由连续性，两端处的$x = 0$也成立。曲线$C_+$的长度为$\pi R$。所以它对@eq:anpt-newman-contour的贡献至多为$\frac{1}{2\pi} \cdot \frac{2B}{R^2} \cdot \pi R = \frac BR$。

*带有$g_T$的部分在$C_-$上的积分。*函数$g_T$在$\mathbb{C}$上全纯。所以可以把$C_-$换成半圆$C_-'$（$\lvert z \rvert = R$、$x \le 0$），因为点0不在两条曲线之间。当$x < 0$时，有$\lvert g_T(z) \rvert \le B \int_0^T e^{-xt}\, dt \le \frac{B e^{-xT}}{\lvert x \rvert}$。与前面一样，被积函数至多为$\frac{2B}{R^2}$，贡献至多为$\frac BR$。

*带有$g$的部分在$C_-$上的积分。*这里除因子$e^{zT}$外，其余都不依赖$T$。设$M$为$\big\lvert g(z) \big( 1 + \frac{z^2}{R^2} \big) \frac1z \big\rvert$在紧曲线$C_-$上的最大值；这条曲线不含0。$M$依赖于$R$和$\delta$。在线段上$\lvert e^{zT} \rvert = e^{-\delta T}$，其长度至多为$2R$。在两段弧上各有$\lvert x \rvert \le \delta \le \frac R2$。当$z = R e^{i\varphi}$时，有$\lvert \sin \varphi \rvert = \sqrt{1 - \frac{x^2}{R^2}} \ge \frac12$，所以弧上一小段的长度为$\lvert dz \rvert = \frac{\lvert dx \rvert}{\lvert \sin \varphi \rvert} \le 2 \lvert dx \rvert$。因此贡献至多为
$$ \frac{M}{2\pi} \Big( 2R\, e^{-\delta T} + 2 \int_{-\delta}^0 e^{xT} \cdot 2\, dx \Big) \le \frac{M}{2\pi} \Big( 2R\, e^{-\delta T} + \frac4T \Big) . $$
在$R$、$\delta$和$M$固定的情况下，此式当$T \to \infty$时趋于 0。

*结尾。* 三个界给出$\limsup_{T \to \infty} \lvert g(0) - g_T(0) \rvert \le \frac{2B}{R}$。左边与$R$无关，而$R$是任意正数。因此上极限为 0。
:::

::: pitfall pit:anpt-order
选择的顺序很重要。首先固定$R$，然后是$\delta$和$M$，接着让$T$趋于无穷大。不能同时让$R$和$T$增长：当$R$增长时，宽度$\delta$可以缩小到0，而$M$可以增长，我们对它们的增长速度一无所知。这就是为什么该定理给出一个极限而没有误差项。
:::

## 从积分到求和

::: theorem thm:anpt-tauberian (狄利克雷级数的陶伯定理)
设$a_1, a_2, \dots$为复数，其和$A(x) = \sum_{n \le x} a_n$当$x \ge 1$时满足$A(x) = O(x)$。则$F(s) = \sum a_n n^{-s}$当$\sigma > 1$时收敛。假设存在常数$c$，使得$F(s) - \frac{c}{s - 1}$可延拓为开集上的全纯函数，该开集包含所有满足$\sigma \ge 1$的$s$。

(a) 积分 $\int_1^\infty \frac{A(x) - cx}{x^2}\, dx$ 收敛。

（b）如果$a_n \ge 0$对所有$n$成立，则当$x \to \infty$时$\frac{A(x)}{x} \to c$成立。所以，若$c \ne 0$，则$A(x) \sim cx$。
:::

::: proof
（a）分部求和表明，$F(s)$当$\sigma > 1$时收敛，且$F(s) = s \int_1^\infty A(x)\, x^{-s - 1}\, dx$（@prop:ands-integral-formula）。令$f(t) = A(e^t)\, e^{-t} - c$对$t \ge 0$成立。该函数有界，因为$A(x) = O(x)$。它在每个有界区间上只有有限个跳点，因此在该区间上是黎曼可积的。对于$\operatorname{Re} z > 0$，代换$x = e^t$给出
$$ \int_0^\infty f(t)\, e^{-zt}\, dt = \int_1^\infty \frac{A(x)}{x^{z + 2}}\, dx - \frac cz = \frac{F(z + 1)}{z + 1} - \frac cz = \frac{1}{z + 1} \Big( F(z + 1) - \frac cz - c \Big) . $$ {#eq:anpt-shift}
由假设，最后一个函数可延拓到开集上，该开集包含所有满足$\operatorname{Re} z \ge 0$的$z$。由@thm:anpt-newman知，积分$\int_0^\infty f(t)\, dt$收敛。用$x = e^t$代换，此积分就是$\int_1^\infty \frac{A(x) - cx}{x^2}\, dx$。

（b）现在$a_n \ge 0$，所以$A$不减。另外$c = \lim_{\sigma \to 1} (\sigma - 1) F(\sigma) \ge 0$。由于（a）中的积分收敛，当$u$足够大时，对一切$v > u$。$\frac{A(t) - ct}{t^2}$在$[u, v]$上的积分都可以任意小。

假设 $\limsup \frac{A(x)}{x} > c$。则存在一个 $c' > c$，满足 $A(x) \ge c'x$，对任意大的 $x$都成立。选取一个 $\kappa > 1$，使其满足 $c\kappa \le c'$。对于这样的 $x$ 和 $x \le t \le \kappa x$，我们有 $A(t) \ge A(x) \ge c'x$。借助 $t = xv$
$$ \int_x^{\kappa x} \frac{A(t) - ct}{t^2}\, dt \ge \int_x^{\kappa x} \frac{c'x - ct}{t^2}\, dt = \int_1^\kappa \frac{c' - cv}{v^2}\, dv . $$
最后一个积分与 $x$ 无关。它为正，因为当 $c > 0$ 成立时，$cv < c\kappa \le c'$ 对 $v < \kappa$ 成立，当 $c = 0$ 成立时，$c' > 0$ 成立。这是一矛盾，因为 $x$ 可以任意大。

假设$\liminf \frac{A(x)}{x} < c$。则$c > 0$，因为$A(x) \ge 0$。存在常数$c'$，使$0 < c' < c$和$A(x) \le c'x$对任意大的$x$都成立。令$\kappa = \frac{c'}{c} < 1$。当$\kappa x \le t \le x$时，有$A(t) \le A(x) \le c'x$，因而
$$ \int_{\kappa x}^x \frac{A(t) - ct}{t^2}\, dt \le \int_\kappa^1 \frac{c' - cv}{v^2}\, dv < 0 , $$
因为当$v > \kappa$时，$cv > c\kappa = c'$成立。同样，这个界与$x$无关，而$\kappa x$可以任意大，矛盾。所以两个极限都是$c$。
:::

::: theorem thm:anpt-prime-number (质数定理)
对于$x \to \infty$我们有$\psi(x) \sim x$、$\theta(x) \sim x$、$\pi(x) \sim \frac{x}{\log x}$和$\pi(x) \sim \operatorname{li}(x)$。第$n$个质数满足$p_n \sim n \log n$对于$n \to \infty$。
:::

::: proof
在@thm:anpt-tauberian中取$a_n = \Lambda(n) \ge 0$。和是$\psi(x)$，由@eq:anpt-psi-bound得$\psi(x) \le 4x$，这是切比雪夫界的结果（@thm:cheb-bounds）。该函数为$F(s) = -\frac{\zeta'(s)}{\zeta(s)}$。由@lem:anpt-log-derivative，函数$F(s) - \frac{1}{s - 1}$在包含所有满足$\sigma \ge 1$的$s$的开集上全纯。所以$c = 1$且$\psi(x) \sim x$。其他结论由@prop:anpt-equivalents和@prop:anpt-li-expansion得出。
:::

在$\psi(x) \sim x$中的数 1 是$-\frac{\zeta'(s)}{\zeta(s)}$在$s = 1$处的留数，也就是$\zeta(s)$的极点的阶数。证明没有给出误差项：在$10^6$处，差为$\psi(x) - x = -413.40$，而定理只说明它是$o(x)$。

::: check chk:anpt-tauberian
1. 在证明@thm:anpt-newman的哪一步需要因子$1 + \frac{z^2}{R^2}$？若没有它，你能得到关于$C_+$的什么界？
2. 取 $f(t) = e^{-t}$ 于 @thm:anpt-newman。$g$ 是多少？$g(0) - g_T(0)$ 如何趋近于 0？
3. 若$n$是2的幂，则设$a_n = 1$，否则设$a_n = 0$。$F(s)$、$c$以及$\frac{A(x)}{x}$的极限是多少？关于开集的假设成立吗？
:::
