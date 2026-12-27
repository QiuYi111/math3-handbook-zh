---
title: 原函数表
---

由基本定理的第二种形式（@thm:ftc-second），当$\int_a^b f = [G]_a^b$在$f$上可积，且$[a, b]$是$G$在包含$f$的区间上的原函数时，$[a, b]$。因此，原函数表就是积分表。表中的每一项都是关于导数的断言，我们予以证明。该表使用第16章中的函数：指数函数$e^x = \exp x$（@def:exp）、自然对数函数$\ln$（@def:log）、正弦和余弦函数（@def:sin、@def:cos），以及正切和反正切函数（@def:tan、@def:arctan）。

| $f(x)$ | 一个原函数$G(x)$ | 区间 | 原因 |
| --- | --- | --- | --- |
| $x^n$，其中$n \ge 0$为整数 | $\dfrac{x^{n+1}}{n+1}$ | $\mathbb{R}$ | @prop:power-rule |
| $x^n$，其中$n \le -2$为整数 | $\dfrac{x^{n+1}}{n+1}$ | $(0, \infty)$或$(-\infty, 0)$ | @prop:power-rule |
| $x^r$，其中$r \ne -1$为实数 | $\dfrac{x^{r+1}}{r+1}$ | $(0, \infty)$ | @eq:elem-xr-derivative |
| $\dfrac1x$ | $\ln \lvert x \rvert$ | $(0, \infty)$或$(-\infty, 0)$ | @thm:elem-log-derivative |
| $e^{ax}$, $a \ne 0$ | $\dfrac{e^{ax}}{a}$ | $\mathbb{R}$ | @thm:exp-derivative |
| $\sin x$ | $-\cos x$ | $\mathbb{R}$ | @thm:sin-cos-derivatives |
| $\cos x$ | $\sin x$ | $\mathbb{R}$ | @thm:sin-cos-derivatives |
| $\dfrac{1}{\cos^2 x}$ | $\tan x$ | $(-\pi/2, \pi/2)$ | @eq:elem-tan-derivative |
| $\dfrac{1}{1 + x^2}$ | $\arctan x$ | $\mathbb{R}$ | @eq:elem-arctan-derivative |
| $\dfrac{1}{\sqrt{1 - x^2}}$ | $\arcsin x$ | $(-1, 1)$ | @exr:elem-arcsin |
| $\ln x$ | $x \ln x - x$ | $(0, \infty)$ | 乘积法则 |

::: proposition prop:tech-table (原函数表)
在上表每一行中，函数$G$都是$f$在该行各区间上的原函数。
:::

::: proof
我们对表中每一行的$G$求导。幂法则（@prop:power-rule）对每个整数$n$给出$(x^{n+1})' = (n + 1) x^n$；其中对$n \ge 0$在$\mathbb{R}$上成立，对$n \le -2$在远离0处成立。再除以$n + 1 \ne 0$。对实数$r$，@eq:elem-xr-derivative在$(0, \infty)$上给出$(x^{r+1})' = (r + 1) x^r$。在$(0, \infty)$上，由@thm:elem-log-derivative有$\ln' x = 1/x$。在$(-\infty, 0)$上，链式法则（@thm:chain-rule）给出$\big(\ln(-x)\big)' = \frac{1}{-x} \cdot (-1) = \frac1x$。由@thm:exp-derivative和链式法则，有$(e^{ax})' = a e^{ax}$。正弦行和余弦行来自@thm:sin-cos-derivatives：$(-\cos)' = \sin$和$\sin' = \cos$。正切行和反正切行分别是@eq:elem-tan-derivative和@eq:elem-arctan-derivative。反正弦行是@exr:elem-arcsin的第2部分。最后一行由乘积法则（@thm:derivative-rules）得到$(x \ln x - x)' = \ln x + x \cdot \frac1x - 1 = \ln x$。
:::

::: lean prop:tech-table
:::

## 扩展原函数表的三条规则

链式法则把表中的每一项变成一族条目。

1. 若$G$是$f$在区间上的原函数，且$a \ne 0$，则$\frac1a G(ax + b)$是$f(ax + b)$的原函数；这里的函数变量$x$要满足$ax + b$落在该区间内。
2. 若$g$在区间上可导且没有零点，则$\ln \lvert g \rvert$是该区间上$g'/g$的原函数。理由来自$1/x$那一行和链式法则。
3. 若$g$在区间上可导且$r \ne -1$，则$g^{r+1}/(r + 1)$是$g^r g'$的原函数；当$r$不是整数时，须有$g > 0$。

第三条规则是把换元公式（@thm:substitution）倒过来用，另外两条也是如此。分部积分（@thm:integration-by-parts）还能多给出一项：对$\ln x = 1 \cdot \ln x$取$g' = 1$。于是，
$$ \int_1^x \ln t \, dt = \big[ t \ln t \big]_1^x - \int_1^x t \cdot \frac1t \, dt = x \ln x - x + 1 . $$

::: example ex:tech-table (由原函数表求积分)
1. 由规则1并取$a = 2$，得$\int_0^1 e^{2x} \, dx = \big[ \tfrac12 e^{2x} \big]_0^1 = \tfrac12 (e^2 - 1) \approx 3.1945$。
2. 由规则1并取$a = 2$，再利用反正切那一行，得$\int_0^{1/2} \frac{dx}{1 + 4x^2} = \big[ \tfrac12 \arctan(2x) \big]_0^{1/2} = \tfrac12 \arctan 1 = \frac\pi8$；这是因为$\arctan 1 = \pi/4$，见第16章。
3. 由规则2并取$g(x) = 1 + x^2$，得$\int_0^1 \frac{x}{1 + x^2} \, dx = \tfrac12 \big[ \ln(1 + x^2) \big]_0^1 = \tfrac12 \ln 2 \approx 0.3466$。
4. 由规则2并取$g = \cos$，它在$(-\pi/2, \pi/2)$上为正，所以函数$-\ln(\cos x)$是$\tan x = \sin x / \cos x$在该区间上的原函数。因此$\int_0^{\pi/4} \tan x \, dx = -\ln \cos(\pi/4) = \ln \sqrt 2 = \tfrac12 \ln 2$，其中用到第16章的$\cos(\pi/4) = 1/\sqrt 2$。
5. 由规则3并取$g(x) = 1 + x^3$和$r = \tfrac12$，得$\int_0^2 x^2 \sqrt{1 + x^3} \, dx = \tfrac13 \cdot \tfrac23 \big[ (1 + x^3)^{3/2} \big]_0^2 = \tfrac29 (27 - 1) = \tfrac{52}{9}$。
:::

::: pitfall pit:tech-different-forms
两种方法得到的原函数可能看起来不同。对$2 \sin x \cos x$，规则3取$g = \sin$得到$\sin^2 x$，规则3取$g = \cos$得到$-\cos^2 x$。两者都正确。它们只相差常数$\sin^2 x + \cos^2 x = 1$（@prop:sin-sq-add-cos-sq），这正是@prop:antiderivatives-differ-by-constant所断言的。在查找错误之前，先检查两个答案是否只相差一个常数。
:::

## 没有原函数公式的函数

每一个连续函数都有原函数，即它的积分函数（@cor:ftc-antiderivative-exists）。但原函数不一定是由函数表中的函数构成的公式。约瑟夫·刘维尔在1830年代证明了$e^{-x^2}$、$\sin x / x$和$1/\ln x$没有由有理函数、$\exp$、$\ln$、三角函数及其反函数经和、积、商与复合构造出的原函数。我们不证明这一点。对于这类函数，我们用其他方法计算特定积分，例如在@sec:tech-gaussian中计算$e^{-x^2}$在整个实轴上的积分。第13章用数值方法计算其余的积分。

::: check chk:tech-table
1. 计算 $\int_0^1 \frac{dx}{2x + 1}$ 和 $\int_0^{\pi/2} \cos(2x) \, dx$。
2. 求$\frac{e^x}{1 + e^x}$在$\mathbb{R}$上的一个原函数。
3. 为什么$\ln \lvert x \rvert$不是$1/x$在$[-1, 1]$上的原函数？
:::
