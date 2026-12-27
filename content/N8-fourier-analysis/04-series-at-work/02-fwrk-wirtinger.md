---
title: 维尔丁格不等式
---

均值为$0$的函数必定变号，而变化号的函数若导数不大，就不会太大。傅里叶级数把这一点说清楚。若$f$的系数为$\hat f(n)$，则$f'$的系数为$in \hat f(n)$，且对每个$n \ne 0$，因子$n$的绝对值至少为$1$。

::: theorem thm:fwrk-wirtinger (维尔丁格不等式) {lean="none: Mathlib has no Wirtinger inequality and no piecewise C1 functions on the circle"}
设$f$在$\mathbb{T}$上连续、分段$C^1$，且均值为$\hat f(0) = \frac{1}{2\pi} \int_{-\pi}^{\pi} f(\theta) \, d\theta = 0$。则
$$ \frac{1}{2\pi} \int_{-\pi}^{\pi} |f(\theta)|^2 \, d\theta \le \frac{1}{2\pi} \int_{-\pi}^{\pi} |f'(\theta)|^2 \, d\theta , $$ {#eq:fwrk-wirtinger}
也就是说，$\lVert f \rVert_2 \le \lVert f' \rVert_2$。当且仅当$f(\theta) = a \cos\theta + b \sin\theta$对某些常数$a, b \in \mathbb{C}$成立时取等号。
:::

::: proof
导数$f'$分段连续，所以$f$和$f'$属于$L^2(\mathbb{T})$。由@prop:fser-derivative，对每个$n$有$\widehat{f'}(n) = in \hat f(n)$。帕塞瓦尔恒等式（@thm:hilb-parseval，其中@thm:hilb-trig-complete）对两个函数都适用，且$\hat f(0) = 0$，所以
$$ \lVert f' \rVert_2^2 - \lVert f \rVert_2^2 = \sum_{n \ne 0} n^2 |\hat f(n)|^2 - \sum_{n \ne 0} |\hat f(n)|^2 = \sum_{|n| \ge 2} (n^2 - 1) |\hat f(n)|^2 . $$ {#eq:fwrk-wirtinger-gap}
右边每一项至少为$0$，这就证明了@eq:fwrk-wirtinger。等号成立当且仅当每一项都等于$0$。由于对$|n| \ge 2$有$n^2 - 1 > 0$，这意味着对$|n| \ge 2$有$\hat f(n) = 0$。于是$f$和$g = \hat f(1) e^{i\theta} + \hat f(-1) e^{-i\theta}$都连续且系数相同，由@thm:fser-uniqueness得$f = g$。结合$a = \hat f(1) + \hat f(-1)$和$b = i(\hat f(1) - \hat f(-1))$可得$g = a \cos\theta + b \sin\theta$。反过来，$f = a \cos\theta + b \sin\theta$在$|n| \ne 1$处有$\hat f(n) = 0$，且和@eq:fwrk-wirtinger-gap为$0$。
:::

不等式@eq:fwrk-wirtinger称为**维尔丁格不等式**。均值条件排除了常数函数，因为对常数函数有$f' = 0$。证明只用了规则$\widehat{f'}(n) = in \hat f(n)$，因此它对每个$f$都成立，只要其导数属于$L^2$，即第3章中1阶索伯列夫空间$1$（或相应的一阶空间）。

例如，取第1章的三角波减去其均值，即$f(\theta) = |\theta| - \frac{\pi}{2}$在$[-\pi, \pi]$上。它连续且分段$C^1$，在$(-\pi, 0)$上$f' = -1$，在$(0, \pi)$上$f' = 1$。所以$\lVert f' \rVert_2 = 1$，并且
$$ \lVert f \rVert_2^2 = \frac{1}{2\pi} \int_{-\pi}^{\pi} \Big( |\theta| - \frac{\pi}{2} \Big)^2 d\theta = \frac{\pi^2}{12} , $$
所以$\lVert f \rVert_2 = \pi/\sqrt{12} = 0.90690$。当$n$为奇数时系数为$\hat f(n) = -\frac{2}{\pi n^2}$，否则为$0$。$n = \pm 1$的两个波带有$\lVert f' \rVert_2^2$中大小为$8/\pi^2 = 0.81057$的那部分，这就是两个范数接近的原因。@fig:fwrk-wirtinger画出$f$和$f'$。

::: figure fig:fwrk-wirtinger {fig=n8-fwrk-wirtinger width=0.95}
函数$f(\theta) = |\theta| - \frac{\pi}{2}$在$[-\pi, \pi]$上（实线），均值为$0$，其导数为$f' = \pm 1$（虚线）。水平线标出范数$\lVert f \rVert_2 = 0.90690$和$\lVert f' \rVert_2 = 1$。点线是$-\frac{4}{\pi} \cos\theta$，即$f$中满足$n = \pm 1$的部分，对它等号成立。
:::

## 其他周期与一个区间

设$f$具有周期$\ell > 0$，在一个周期上的平均值为$0$，且连续、分段$C^1$。函数$g(\theta) = f(\ell\theta/2\pi)$具有周期$2\pi$，且$g'(\theta) = \frac{\ell}{2\pi} f'(\ell\theta/2\pi)$。对于$g$，作代换$x = \ell\theta/2\pi$后，@thm:fwrk-wirtinger给出
$$ \int_0^\ell |f(x)|^2 \, dx \le \Big( \frac{\ell}{2\pi} \Big)^2 \int_0^\ell |f'(x)|^2 \, dx . $$ {#eq:fwrk-wirtinger-period}
区间上的函数不必是周期函数，但两端取零值同样能替代零平均值。

::: proposition prop:fwrk-wirtinger-interval (两端为零的韦尔廷格不等式) {lean="none: Mathlib has no Wirtinger inequality and no piecewise C1 functions"}
设$g$在$[0, \pi]$上连续，分段$C^1$，且$g(0) = g(\pi) = 0$。则
$$ \int_0^\pi |g(x)|^2 \, dx \le \int_0^\pi |g'(x)|^2 \, dx , $$
当且仅当 $g(x) = c \sin x$ 时取等号，其中$c$为常数。在$[0, \ell]$上，该常数为$(\ell/\pi)^2$。
:::

::: proof
通过$f(-x) = -g(x)$将$g$延拓为$[-\pi, \pi]$上的奇函数，再以$2\pi$为周期延拓。由于$g(0) = 0$，延拓后两半在$0$处取值一致；又由于$g(\pi) = 0$，在$\pm\pi$处取值一致。于是$f$在$\mathbb{T}$上连续，分段$C^1$。它是奇函数，所以其平均值为$0$。$|f|^2$和$|f'|^2$在$[-\pi, \pi]$上的积分分别是$|g|^2$和$|g'|^2$在$[0, \pi]$上的积分的两倍，再由@thm:fwrk-wirtinger得到该不等式。取等号时$f = a \cos x + b \sin x$，而$f(0) = 0$迫使$a = 0$。对于$[0, \ell]$，把此结果应用于$g(\ell x/\pi)$。
:::

常数$(\ell/2\pi)^2$和$(\ell/\pi)^2$相差因子$4$，因为奇延拓使区间长度加倍。

## 第一个特征值

韦尔廷格不等式刻画的是$-\frac{d^2}{d\theta^2}$的特征值。在周期为$2\pi$的函数上，波函数是特征函数，$-e_n'' = n^2 e_n$，所以特征值为$0, 1, 4, 9, \dots$。对于$C^2$类函数$f$，在一个周期上分部积分得$\lVert f' \rVert_2^2 = \langle f, -f'' \rangle$。于是该不等式说明，商$\langle f, -f'' \rangle / \lVert f \rVert_2^2$至少等于最小的剩余特征值$1$。这是雷利定理（@thm:rayleigh）的函数形式，证明也相同：由@eq:fwrk-wirtinger-gap，该商是数$n^2$（$n \ne 0$）的平均值，权重为$|\hat f(n)|^2$。

在$[0, \pi]$上，两端为零时，特征函数为$\sin nx$（$n \ge 1$），特征值为$n^2$，最小值仍是$1$。在$[0, \ell]$上，最小值是$(\pi/\ell)^2$，它是@prop:fwrk-wirtinger-interval中常数的倒数。

::: check chk:fwrk-wirtinger
1. 对$f(\theta) = \sin 2\theta$检验@eq:fwrk-wirtinger。比值$\lVert f \rVert_2 / \lVert f' \rVert_2$是多少？
2. 为什么$f(\theta) = 1 + \cos\theta$不与@thm:fwrk-wirtinger矛盾？
3. @eq:fwrk-wirtinger-period对周期为$1$的函数给出什么常数？
:::
