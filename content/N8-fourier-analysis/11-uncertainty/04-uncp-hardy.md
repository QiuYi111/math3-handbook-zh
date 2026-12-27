---
title: 哈代不确定性原理
---

一个高斯函数$e^{-\pi a x^2}$的变换具有衰减特性$e^{-\pi \xi^2 / a}$。一个函数及其变换不可能同时比这一对更快地衰减，只有高斯函数达到这一极限。

::: theorem thm:uncp-hardy (哈代定理) {lean="none: Mathlib has no Hardy uncertainty theorem"}
设 $a, b, K > 0$，设 $f : \mathbb{R} \to \mathbb{C}$为一个可测函数，且
$$ |f(x)| \le K e^{-\pi a x^2} \ \text{ for almost every } x , \qquad |\hat f(\xi)| \le K e^{-\pi b \xi^2} \ \text{ for every } \xi . $$ {#eq:uncp-hardy-bounds}

1. 若$ab = 1$，则$f(x) = c \, e^{-\pi a x^2}$几乎处处成立，其中$c$为常数。
2. 若$ab > 1$，则$f = 0$几乎处处成立。
3. 若$ab < 1$，则满足@eq:uncp-hardy-bounds的函数（其中$K$）构成一个无限维向量空间。
:::

这是**哈代不确定性原理**。第一个界保证$f$可积，因此$\hat f$在每一点都有定义。@fig:uncp-hardy展示了$a = 1$的三种情形。

::: figure fig:uncp-hardy {fig=n8-uncp-hardy width=1.0}
$f$（实线）的界$e^{-\pi x^2}$与高斯函数$e^{-\pi x^2 / b}$（虚线）的对比，后者的变换为$\sqrt b \, e^{-\pi b \xi^2}$（虚线），适用于$b = \frac12, 1, 2$。高斯函数$e^{-\pi a' x^2}$在$1 \le a' \le \frac1b$时恰好同时满足两个界。对于$b = \frac12$，这些是两条曲线之间的高斯函数；对于$b = 1$，只有一个；对于$b = 2$，则一个也没有。
:::

## 扇形中的最大原理

证明把$\hat f$推广到复平面，并利用坐标轴上的界。最大模原理需要有界区域。在无界扇形上它可能失效：$e^{-iz^2}$在第一象限两条边上的模都是$1$，在$z = r e^{i\pi/4}$处的模是$e^{r^2}$。下面的结果说明，对增长较慢的函数，该原理成立。

::: proposition prop:uncp-phragmen-lindelof (扇形中的弗拉格曼-林德罗夫原理) {lean="none: Mathlib has the Phragmén-Lindelöf principle for strips and quadrants but not for a sector of any angle"}
设$0 < \theta \le \pi$和$S = \{ r e^{i\varphi} : r > 0, \ 0 < \varphi < \theta \}$。设$G$在$\overline S$上连续，在$S$上全纯，且在两条边界射线上满足$|G| \le M$。假设
$$ |G(z)| \le K e^{B |z|^\rho} \qquad (z \in S) $$ {#eq:uncp-sector-growth}
其中$K, B \ge 0$和$0 \le \rho < \frac{\pi}{\theta}$为常数。则$|G| \le M$在$\overline S$上成立。
:::

::: proof
我们用一个在区域中衰减且接近 $1$ 的函数乘以 $G$。取 $\sigma$ 与 $\rho < \sigma < \frac\pi\theta$，对于 $\varepsilon > 0$ 让
$$ G_\varepsilon(z) = G(z) \exp\!\big( {-\varepsilon} \, (e^{-i\theta/2} z)^\sigma \big) , \qquad (r e^{i\psi})^\sigma = r^\sigma e^{i\sigma\psi} \ \text{ for } |\psi| \le \tfrac\theta2 . $$
该因子的模为$\exp(-\varepsilon r^\sigma \cos \sigma\psi)$，且$\cos \sigma\psi \ge \cos \frac{\sigma\theta}{2} > 0$。因此两条射线上有$|G_\varepsilon| \le M$。在弧$|z| = R$上，
$$ |G_\varepsilon(z)| \le K \exp\!\big( B R^\rho - \varepsilon R^\sigma \cos \tfrac{\sigma\theta}{2} \big) \to 0 \qquad (R \to \infty) . $$
当$R$很大时，此式至多为$M$（若$M = 0$，则将$M$换成任意正数）。由@cor:cif-maximum-boundary可知，$|G_\varepsilon| \le M$在$\overline S$中满足$|z| \le R$的部分上成立。因此$|G_\varepsilon| \le M$在$\overline S$上成立，再由$\varepsilon \to 0$得到$|G| \le M$。
:::

对于象限，$\theta = \frac\pi2$，而$\rho$的界为$2$。例子$e^{-iz^2}$有$\rho = 2$，所以该条件是精确的（不能再改进）。

## 哈代定理的证明

::: proof
我们把$\hat f$延拓为整函数$F$，并证明$e^{\pi z^2} F(z)$有界。

第1部分。把$f(x)$换成$f(x / \sqrt a)$，其变换为$\sqrt a \hat f(\sqrt a \xi)$。这把命题化归为$a = b = 1$，其中出现新的常数$K$。由于对每个$c$，$e^{c|x|} f$都可积，所以$F(z) = \int f(x) e^{-2\pi i x z} \, dx$是整函数（第11.1节），且
$$ |F(\xi + i\eta)| \le K \int_{\mathbb{R}} e^{-\pi x^2 + 2\pi x \eta} \, dx = K e^{\pi \eta^2} . $$ {#eq:uncp-hardy-entire}
令$G(z) = e^{\pi z^2} F(z)$。由于$|e^{\pi z^2}| = e^{\pi(\xi^2 - \eta^2)}$，
$$ |G(\xi + i\eta)| \le K e^{\pi \xi^2} , \qquad |G(\xi)| \le K \quad (\xi, \eta \in \mathbb{R}) . $$ {#eq:uncp-hardy-quotient}
所以在两条坐标轴上都有$|G| \le K$。在象限$G$中，函数可能像$e^{\pi |z|^2}$那样增长，这正是@prop:uncp-phragmen-lindelof所排除的指数$\rho = 2$。我们还需要再走一步。

设$\delta > 0$和$G_\delta(z) = e^{i \delta z^2} G(z)$位于第一象限。在$z = r e^{i\varphi}$处，新因子的模为$e^{-\delta r^2 \sin 2\varphi} \le 1$，所以
$$ |G_\delta(r e^{i\varphi})| \le K \exp\!\big( r^2 \cos\varphi \, ( \pi \cos\varphi - 2\delta \sin\varphi ) \big) . $$
选$\theta \in (0, \frac\pi2)$满足$\tan \theta \ge \frac{\pi}{2\delta}$。当$\theta \le \varphi \le \frac\pi2$时，指数至多为$0$，因此那里有$|G_\delta| \le K$。在扇形$0 < \varphi < \theta$中，两条射线上都有$|G_\delta| \le K$，且$|G_\delta(z)| \le K e^{\pi |z|^2}$。现在$2 < \frac\pi\theta$，所以@prop:uncp-phragmen-lindelof适用，并给出$|G_\delta| \le K$。因此整个象限上都有$|G_\delta| \le K$，再由$\delta \to 0$得到$|G| \le K$。

函数$G(-z)$、$\overline{G(\bar z)}$和$\overline{G(-\bar z)}$都是整函数，也满足@eq:uncp-hardy-quotient。所以$|G| \le K$在四个象限都成立。由刘维尔定理（@thm:cif-liouville），$G$是常数$c$，且$\hat f(\xi) = c \, e^{-\pi \xi^2}$。这是$c \, e^{-\pi x^2}$的变换，所以$f(x) = c \, e^{-\pi x^2}$几乎处处成立（@cor:ftr-injective）。取消缩放后，原函数满足$c \, e^{-\pi a x^2}$。

第2部分。设$a' = \frac1b < a$。则$|f(x)| \le K e^{-\pi a' x^2}$和$a' b = 1$，所以第1部分给出$f(x) = c \, e^{-\pi a' x^2}$几乎处处成立。由带$a$的界，对几乎每个$x$都有$|c| \le K e^{-\pi (a - a') x^2}$，所以$c = 0$。

第3部分。取$a'$满足$a < a' < \frac1b$。对每个$n$，$x^n e^{-\pi a' x^2}$的变换是多项式乘以$e^{-\pi \xi^2 / a'}$（@prop:ftr-derivative）。所以该函数及其变换对某个$K$满足@eq:uncp-hardy-bounds。
:::

由@eq:uncp-hardy-entire，$F$的阶至多为$2$（@def:ent-order），而$e^{-\pi z^2}$的阶为@prop:ent-order-examples。所以这种增长不能判定情形$ab = 1$。能判定的是两条坐标轴上的界。

::: check chk:uncp-hardy
1. 是否存在非零的$f \ne 0$，满足$|f(x)| \le e^{-4x^2}$和$|\hat f(\xi)| \le e^{-4\xi^2}$？
2. 在上半平面中，对哪些$\rho$，@prop:uncp-phragmen-lindelof适用？
3. 如果只知道$\hat f$在$\xi \ge 0$上的界，第1部分证明中的哪一步会失效？
:::
