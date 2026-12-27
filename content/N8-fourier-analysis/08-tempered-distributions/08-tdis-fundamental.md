---
title: 基本解
---

设$L = \sum_{|\alpha| \le m} a_\alpha \partial^\alpha$是$\mathbb{R}^n$上的常系数微分算子，$P(\xi) = \sum_\alpha a_\alpha (2\pi i \xi)^\alpha$。在 N7 中，$L$的基本解（@def:lcvx-fundamental）是满足$LE = \delta$的分布$E$，于是对$f \in C_c^\infty(\mathbb{R}^n)$，$u = E * f$解$Lu = f$。对缓增的$E$，@prop:tdis-rules和$\hat \delta = 1$将方程化为
$$ P(\xi) \, \hat E = 1 . $$ {#eq:tdis-division}
所以需要除以多项式。如果$1/P$局部可积，且$(1 + |\xi|^2)^{-m} / P$对某个$m$可积，那么$1/P$是缓增分布，且$\hat E = 1/P$是解。如果$1/P$在$P$的零点附近不可积，则需要更多工作。

## 算子$1 - \Delta$

对$L = 1 - \Delta$，我们有$P(\xi) = 1 + 4\pi^2 |\xi|^2 \ge 1$，所以除法是安全的。第5章用核$\frac12 e^{-|x|}$解出了直线上的$u - u'' = f$，并给出了$\mathbb{R}^3$的核。

::: proposition prop:tdis-helmholtz (空间中的$1 - \Delta$的核) {lean="none: Mathlib has no kernel of the operator 1 minus the Laplacian"}
1. 设 $a > 0$。函数 $E_a(x) = \frac{e^{-a|x|}}{4\pi |x|}$ 在 $\mathbb{R}^3$ 上可积，且 $\hat E_a(\xi) = \frac{1}{a^2 + 4\pi^2 |\xi|^2}$。它是唯一满足 $a^2 E - \Delta E = \delta$ 的 $E \in \mathcal{S}'(\mathbb{R}^3)$。
2. 设 $f \in \mathcal{S}(\mathbb{R}^3)$。满足 $u - \Delta u = f$ 的唯一 $u \in \mathcal{S}'(\mathbb{R}^3)$ 是函数
$$ u(x) = \int_{\mathbb{R}^3} \frac{e^{-|x - y|}}{4\pi |x - y|} \, f(y) \, dy , $$ {#eq:tdis-helmholtz}
和 $u \in \mathcal{S}(\mathbb{R}^3)$。
:::

::: proof
第1部分。在极坐标$\int E_a = \int_0^\infty r e^{-ar} \, dr = a^{-2}$下，$\xi = 0$的断言成立。设$\rho = |\xi| > 0$。取极轴沿$\xi$，$e^{-2\pi i x \cdot \xi}$在球面$|x| = r$上的积分为
$$ 2\pi r^2 \int_0^\pi e^{-2\pi i r \rho \cos \theta} \sin \theta \, d\theta = 4\pi r^2 \, \frac{\sin 2\pi r \rho}{2\pi r \rho} . $$
因此 $\hat E_a(\xi) = \frac{1}{2\pi\rho} \int_0^\infty e^{-ar} \sin(2\pi \rho r) \, dr = \frac{1}{2\pi \rho} \cdot \frac{2\pi \rho}{a^2 + 4\pi^2 \rho^2}$。所以 $(a^2 + 4\pi^2 |\xi|^2) \hat E_a = 1$，经逆变换后即为 $a^2 E_a - \Delta E_a = \delta$。函数 $(a^2 + 4\pi^2|\xi|^2)^{-1}$ 具有缓增增长。因此任意解 $E$ 满足 $\hat E = (a^2 + 4\pi^2|\xi|^2)^{-1}$，且由 @thm:tdis-isomorphism 得 $E = E_a$。

第2部分。同样，$u - \Delta u = f$ 成立当且仅当 $\hat u = (1 + 4\pi^2 |\xi|^2)^{-1} \hat f$。该函数属于 $\mathcal{S}(\mathbb{R}^3)$，所以 $u$ 也是。由卷积定理（@thm:ftr-convolution），它是 $E_1 * f$ 的变换。
:::

在$|x| = 1$处，核$E_1$为$0.0293$。因子$e^{-|x|}$使它比$\frac{1}{4\pi|x|}$衰减快得多，后者在那里为$0.0796$（@fig:tdis-helmholtz）。

::: figure fig:tdis-helmholtz {fig=n8-tdis-helmholtz width=0.85}
$1 - \Delta$的核$\frac{e^{-r}}{4\pi r}$（实线）和$-\Delta$的核$\frac{1}{4\pi r}$（虚线），定义在$\mathbb{R}^3$上，作为$r = |x|$的函数。两者在$0$处有相同的奇点。在$r = 1$处，它们的值分别为$0.0293$和$0.0796$。
:::

## 拉普拉斯算子

现在令$a \to 0$。在$\mathbb{R}^3$上，函数$\frac{1}{4\pi|x|}$和$\frac{1}{4\pi^2|\xi|^2}$局部可积，因为$r^{-1}$和$r^{-2}$在$0$附近关于$r^2 \, dr$可积。它们从上方控制$E_a$和$\hat E_a$。由控制收敛定理，在$\mathcal{S}'(\mathbb{R}^3)$中$E_a \to \frac{1}{4\pi|x|}$且$\hat E_a \to \frac{1}{4\pi^2|\xi|^2}$。傅里叶变换是弱*连续的（@thm:tdis-isomorphism），所以
$$ \widehat{\frac{1}{4\pi |x|}} = \frac{1}{4\pi^2 |\xi|^2} , \qquad -\Delta \, \frac{1}{4\pi|x|} = \delta \quad \text{on } \mathbb{R}^3 . $$ {#eq:tdis-newton}
这是N7利用高斯定理所找到的基本解（@thm:lcvx-fundamental-laplace）。N7为$\Delta$写出它，形式为$\Delta \big( -\frac{1}{4\pi|x|} \big) = \delta$。

该方法有两个局限。在$\mathbb{R}^2$和$\mathbb{R}$上，函数$\frac{1}{4\pi^2|\xi|^2}$在$0$附近不可积，所以由@eq:tdis-function它不是分布。基本解存在，对$-\Delta$，$-\frac{1}{2\pi} \log |x|$和$-\frac12 |x|$，但除法不能给出它们。另外，$4\pi^2|\xi|^2$在$0$处为零，所以$\mathbb{R}^3$上的解不唯一。@exr:tdis-liouville表明两个缓增解相差一个多项式。

## 什么是缓增分布

我们所有的例子都由函数求导得到。$\mathbb{R}$上的 delta 是$\max(x, 0)$的二阶导数，而$\operatorname{pv} \frac1x$是连续函数$x \log|x| - x$的二阶导数。这是一般情形。

::: theorem thm:tdis-structure (缓增分布的结构) {lean="none: Mathlib has no structure theorem for tempered distributions"}
$\mathbb{R}^n$上的分布$T$是缓增的，当且仅当$T = \partial^\alpha g$，其中$\alpha$是某个多指标，$g$是$\mathbb{R}^n$上的连续函数，且对某个$C$和$m$，$|g(x)| \le C(1 + |x|^2)^m$。
:::

一个方向是@prop:tdis-examples与@prop:tdis-operations。另一个是 Schwartz 定理，证明见@schwartz1950第 VII 章；@exr:tdis-schwartz-structure可导出直线上的证明。

::: check chk:tdis-fundamental
1. 使用@prop:tdis-helmholtz来计算$\int_{\mathbb{R}^3} \frac{e^{-|x|}}{4\pi|x|} \, dx$，无需积分。
2. $\frac{1}{|\xi|^2}$在$\mathbb{R}^4$上是否局部可积？
3. 设 $a > 0$。为何 @eq:tdis-division 在 $-u'' - a^2 u = \delta$ 上关于 $\mathbb{R}$ 不构成 $\hat u$ 作为函数？
:::
