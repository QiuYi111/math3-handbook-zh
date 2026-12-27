---
title: 一元情形的主项
---

## 定理

由@cor:hos-localization可知，只有临界点附近很小的邻域起作用。在那里相位形如$\varphi(x_0) + \frac12 \varphi''(x_0) (x - x_0)^2$。因此我们先处理相位$x^2$和一般振幅，再作变量替换。这就是**稳定相位法**。当$\lambda > 0$时，有精确积分
$$ \int_{-\infty}^\infty e^{i\lambda x^2 - x^2} \, dx = \Big( \frac{\pi}{1 - i\lambda} \Big)^{1/2} = \Big( \frac\pi\lambda \Big)^{1/2} e^{i\pi/4} \, \Big( 1 + \frac i\lambda \Big)^{-1/2} , $$ {#eq:hos-gauss}
这些根取正实部。原因是$\int e^{-zx^2} \, dx$和$(\pi/z)^{1/2}$在$\operatorname{Re} z > 0$上全纯，并在实数$z$上相等。我们取$z = 1 - i\lambda = -i\lambda (1 + \frac i\lambda)$。

::: lemma lem:hos-quadratic-line (相位 $x^2$) {lean="none: new; Mathlib has the Gaussian integrals but not this expansion"}
设$b$是定义在$\mathbb{R}$上的施瓦茨函数，则存在常数$C$使得
$$ \Big| \int e^{i\lambda x^2} \, b(x) \, dx - \Big( \frac\pi\lambda \Big)^{1/2} e^{i\pi/4} \, b(0) \Big| \le C \lambda^{-3/2} \qquad (\lambda \ge 1) . $$ {#eq:hos-quadratic-line}
:::

::: proof
我们从$b$中减去一个在$0$处取相同值、且积分已知的函数：$b(x) = b(0) \, e^{-x^2} + x \, g(x)$。由泰勒公式，函数$g$在$0$处光滑，并且它是一个施瓦茨函数。由@eq:hos-gauss，第一部分的积分为$(\frac\pi\lambda)^{1/2} e^{i\pi/4} \, b(0) \, (1 + O(\frac1\lambda))$。在第二部分中，因子$x$消去了临界点：
$$ \int e^{i\lambda x^2} \, x \, g(x) \, dx = \int \frac{1}{2i\lambda} \, \frac{d}{dx} \big( e^{i\lambda x^2} \big) \, g(x) \, dx = -\frac{1}{2i\lambda} \int e^{i\lambda x^2} \, g'(x) \, dx . $$ {#eq:hos-factor-x}
还需证明最后一个积分为$O(\lambda^{-1/2})$。我们再作一次同样的处理，将$g'(x) = g'(0) \, e^{-x^2} + x \, h(x)$写成带施瓦茨函数$h$的形式。由@eq:hos-gauss，第一部分的积分为$\lambda^{-1/2}$；由@eq:hos-factor-x（以$h$代替$g$），第二部分的积分为$\lambda^{-1}$。
:::

::: theorem thm:hos-one-variable (一元稳定相位法) {lean="none: new; Mathlib has no method of stationary phase"}
设$\varphi$在开区间$J$上实值且光滑，并设$a \in C_c^\infty(J)$。设$x_0$是$\varphi$在$\operatorname{supp} a$内的唯一临界点，设$\varphi''(x_0) \ne 0$，并设$s = \pm 1$是$\varphi''(x_0)$的符号。则存在常数$C$，使得
$$ \Big| \int e^{i\lambda\varphi(x)} \, a(x) \, dx - e^{i\lambda\varphi(x_0)} \, e^{i\pi s/4} \Big( \frac{2\pi}{\lambda \, |\varphi''(x_0)|} \Big)^{1/2} a(x_0) \Big| \le C \lambda^{-3/2} \qquad (\lambda \ge 1) . $$ {#eq:hos-one-variable}
:::

如果$\operatorname{supp} a$包含若干临界点，且这些点都满足$\varphi'' \ne 0$，那么这样的点是有限的。我们用@eq:hos-partition分割$a$，各项主项相加。

::: proof (@thm:hos-one-variable的证明)
若$s = -1$，我们用$-\varphi$代替$\varphi$，用$\bar a$代替$a$，并取复共轭。所以令$\varphi''(x_0) > 0$。

*变量替换。* 带积分余项的泰勒公式给出$\varphi(x) = \varphi(x_0) + (x - x_0)^2 \, q(x)$，其中$q(x) = \int_0^1 (1 - t) \, \varphi''(x_0 + t(x - x_0)) \, dt$。这里$q$光滑，且$q(x_0) = \frac12 \varphi''(x_0) > 0$。因此在$x_0$附近，函数$y(x) = (x - x_0) \sqrt{q(x)}$光滑，且满足$y'(x_0) = \sqrt{q(x_0)} > 0$。由@thm:inverse-function和@rem:inv-ck，存在开区间$V \ni x_0$，在其上$y$有光滑的反函数$x(y)$。在$V$上有$\varphi = \varphi(x_0) + y^2$。

*两部分。* 设$\eta \in C_c^\infty(V)$在$x_0$附近等于$1$。$(1 - \eta) a$的支集内没有临界点，因此这部分振幅至多给出$C\lambda^{-2}$。对于部分$\eta a$，我们令$x = x(y)$，得到
$$ \int e^{i\lambda\varphi} \, \eta a \, dx = e^{i\lambda\varphi(x_0)} \int e^{i\lambda y^2} \, b(y) \, dy , \qquad b(y) = (\eta a)(x(y)) \, x'(y) . $$
函数$b$属于$C_c^\infty(\mathbb{R})$，且$b(0) = \frac{a(x_0)}{y'(x_0)} = a(x_0) \, \big( \frac{2}{\varphi''(x_0)} \big)^{1/2}$。现在由@eq:hos-quadratic-line得@eq:hos-one-variable。
:::

## 艾里函数

::: example ex:hos-airy ($\operatorname{Ai}$的主要项)
设$x = -r$，其中$r > 0$。在@eq:hos-airy中令$t = \sqrt r \, u$。利用$\lambda = r^{3/2}$和$\varphi(u) = \frac{u^3}{3} - u$，
$$ \operatorname{Ai}(-r) = \frac{\sqrt r}{2\pi} \int_{-\infty}^\infty e^{i\lambda\varphi(u)} \, du . $$ {#eq:hos-airy-scaled}
临界点为$u = \pm 1$，其中$\varphi(\pm 1) = \mp \frac23$，$\varphi''(\pm 1) = \pm 2$。@eq:hos-one-variable中的两个主项互为复共轭，并且
$$ \operatorname{Ai}(-r) = \pi^{-1/2} \, r^{-1/4} \cos\big( \tfrac23 r^{3/2} - \tfrac\pi4 \big) + O(r^{-7/4}) \qquad (r \ge 1) . $$ {#eq:hos-airy-main}
误差项我们用了$\sqrt r \, \lambda^{-3/2} = r^{1/2 - 9/4}$。当$r = 5$时，值为$0.35076$，主项为$0.34968$。当$r = 2$时，两者分别为$0.22741$和$0.21510$（@fig:hos-airy）。
:::

::: figure fig:hos-airy {fig=n13-hos-airy width=0.9}
$[-15, 3]$上的艾里函数（实线），以及@eq:hos-airy-main用于$x \le -0.4$的主项（虚线）。在$x = -5$处两者相差$0.0011$。在$x = 0$附近，两个临界点相遇。
:::

@eq:hos-airy-scaled中的积分是反常积分，且该定理要求紧支集。因此我们必须估计远离临界点的部分。设$\eta \in C_c^\infty(\mathbb{R})$在$[-2, 2]$上等于$1$。利用该定理和分割，得到$e^{i\lambda\varphi} \eta$的积分。对于其余部分，取$v > 0$充分大，使得在$(-v, v)$之外有$\eta = 0$。我们在$[-v, v]$上分部积分，其中在$1 - \eta$的支集上有$\varphi' = u^2 - 1 \ge 3$：
$$ \int_{-v}^v e^{i\lambda\varphi} (1 - \eta) \, du = \Big[ \frac{e^{i\lambda\varphi}}{i\lambda\varphi'} \Big]_{-v}^v - \frac{1}{i\lambda} \int_{-v}^v e^{i\lambda\varphi} \Big( \frac{1 - \eta}{\varphi'} \Big)' \, du . $$
先令$v \to \infty$，同时固定$\lambda$。边界项趋于$0$，因为$\varphi'(\pm v) \to \infty$。函数$g_1 = \big( \frac{1 - \eta}{\varphi'} \big)'$为$O(|u|^{-3})$，所以最后一项积分在$\mathbb{R}$上绝对收敛。再作一次分部积分，用$\frac{g_1}{\varphi'}$代替$\frac{1 - \eta}{\varphi'}$，又得到一个因子$\frac1\lambda$。因此端点部分至多贡献$C\lambda^{-2}$，且@eq:hos-airy-main成立。

::: example ex:hos-bessel (贝塞尔函数 $J_0$)
设$J_0(r) = \frac{1}{2\pi} \int_0^{2\pi} e^{ir\sin\theta} \, d\theta$。相位$\sin\theta$有临界点$\frac\pi2$和$\frac{3\pi}{2}$，并且由@exr:hos-bessel可得
$$ J_0(r) = \Big( \frac{2}{\pi r} \Big)^{1/2} \cos\big( r - \tfrac\pi4 \big) + O(r^{-3/2}) \qquad (r \ge 1) . $$ {#eq:hos-bessel}
对于$r = 10$，值为$-0.24594$，主项是$-0.24676$。对于$r = 100$，它们分别是$0.019986$和$0.020083$。
:::

## 数值计算积分

辛普森法则对每一波都需要多个点，因此计算量随$\lambda$增长。菲隆法需要的点更少。在短区间上，设中点为$m$，半长为$h$，令$x = m + ht$，并分离出相位的线性部分：
$$ e^{i\lambda\varphi(x)} \, a(x) = e^{i\lambda\varphi(m)} \, e^{i\theta t} \, G(t) , \qquad \theta = \lambda h \varphi'(m) . $$ {#eq:hos-filon}
函数$G$在$\lambda h^2 |\varphi''|$较小时不会振荡。因此，一个次数为$2$的多项式接近$G$，其与$e^{i\theta t}$的乘积可以精确积分。

::: algorithm alg:hos-filon (菲隆方法)
函数$a$、$\varphi$和$\varphi'$在$[\alpha, \beta]$上的定义，参数$\lambda$以及分割的段数。

1. 将$[\alpha, \beta]$分成相等的小段，每段长度为$2h$。在每一段上，由@eq:hos-filon计算$G(-1)$、$G(0)$和$G(1)$，并令$p_0 + p_1 t + p_2 t^2$为在这些点上取这些值的多项式。
2. 用精确公式计算$M_j = \int_{-1}^1 t^j e^{i\theta t} \, dt$，其中$j = 0, 1, 2$；或者当$|\theta| < 1$时，用幂级数计算。
3. 将$h \, e^{i\lambda\varphi(m)} (p_0 M_0 + p_1 M_1 + p_2 M_2)$加到总和中。
:::

代码位于`examples/N13/oscillatory`。$\lambda h^2 |\varphi''|$取一个较小的固定值时，只需要约$C\sqrt\lambda$段。对于$\int_0^1 e^{i\lambda x^2} \, dx$，当$\lambda = 10^5$时，$[0, 1]$中约有$16000$个波。使用$4000$段时，误差为$2 \cdot 10^{-10}$。

::: check chk:hos-stationary-phase
1. 求$a \in C_c^\infty((-1, 1))$的$\int e^{i\lambda\cos x} \, a(x) \, dx$的主要项。
2. 在证明@lem:hos-quadratic-line时，为何一次分部积分无法立即得到界$O(\lambda^{-3/2})$？
3. 在艾里积分中，为什么要先令$v \to \infty$，再令$\lambda \to \infty$？
:::
