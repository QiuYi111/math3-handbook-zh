---
title: 圆上的函数
---

## 圆及其度量

设$\mathbb{T} = \mathbb{R} / 2\pi\mathbb{Z}$，实数轴上当两个数相差$2\pi$的倍数时将它们等同。映射$\theta \mapsto e^{i \theta}$将$\mathbb{T}$与N6的圆群$\{z \in \mathbb{C} : |z| = 1\}$等同。定义在$\mathbb{T}$上的函数等价于周期为$2\pi$的定义在$\mathbb{R}$上的函数，我们同时使用这两种观点。图@fig:fser-circle展示了其中一个函数在两种视角下的表现。

::: figure fig:fser-circle {fig=n8-fser-circle width=0.9}
函数$f(\theta) = 1 + 0.5 \cos \theta + 0.3 \sin 2\theta$。左：在$[-\pi, \pi]$上，两端值相等，$f(-\pi) = f(\pi) = 0.5$。右：在圆上，以$1 + 0.4 f(\theta)$为半径，方向为$e^{i \theta}$画出。区间两端点变为圆上的一个点。
:::

一个函数$f$在$\mathbb{T}$上是连续的，当且仅当它作为周期函数在$\mathbb{R}$上连续。对于定义在$[-\pi, \pi]$上的函数，这要求其在区间上连续，并且满足$f(-\pi) = f(\pi)$。在$\mathbb{T}$上连续函数的空间是$C(\mathbb{T})$，其范数为$\lVert f \rVert_\infty = \sup |f|$。一个函数在$\mathbb{T}$上是$C^k$的，当且仅当其周期延拓在$\mathbb{R}$上具有$k$阶连续导数。

$\mathbb{T}$上的测度是$d\theta / 2\pi$：集合$E \subseteq [-\pi, \pi)$的测度为$m(E)/2\pi$，所以整个圆的测度为$1$。由@prop:rmk-haar-examples，弧长是圆群上的哈尔测度（见@fig:rmk-haar-circle），而我们的测度是弧长除以$2\pi$。所以它在旋转下不变。对积分来说，这意味着任何长度为$2\pi$的区间都给出相同的值：
$$ \frac{1}{2\pi} \int_{a}^{a + 2\pi} f(\theta) \, d\theta = \frac{1}{2\pi} \int_{-\pi}^{\pi} f(\theta) \, d\theta , \qquad \frac{1}{2\pi} \int_{-\pi}^{\pi} f(\theta - a) \, d\theta = \frac{1}{2\pi} \int_{-\pi}^{\pi} f(\theta) \, d\theta , $$ {#eq:fser-shift}
对于$f$在$[-\pi, \pi]$上可积，并以周期$2\pi$进行延拓。对于第一部分，将$a = 2\pi k + b$写成$-\pi \le b < \pi$的形式，因此积分覆盖$[b, b + 2\pi]$。$[\pi, b + 2\pi]$部分的积分等于$[-\pi, b]$部分的积分，由代换$\theta \mapsto \theta - 2\pi$可得。第二部分由第一部分通过代换$\theta \mapsto \theta + a$得到。

## 空间$L^p(\mathbb{T})$

对于$1 \le p < \infty$，$L^p(\mathbb{T})$是周期为$2\pi$的可测函数的空间且
$$ \lVert f \rVert_p = \Big( \frac{1}{2\pi} \int_{-\pi}^{\pi} |f(\theta)|^p \, d\theta \Big)^{1/p} < \infty , $$
几乎处处相等的函数视为相同。$L^\infty(\mathbb{T})$具有本质上确界。在定义于$[-\pi, \pi]$上的函数空间中，这些是N6的$L^p[-\pi, \pi]$空间。只有范数携带因子$\frac{1}{2\pi}$，因此每个空间都是Banach空间，且$C(\mathbb{T})$在每个空间中稠密，对$p < \infty$而言成立。

由于该测度具有质量$1$，范数随$p$（@prop:lsp-inclusions）增大：
$$ \lVert f \rVert_1 \le \lVert f \rVert_2 \le \lVert f \rVert_\infty . $$
所以$L^\infty(\mathbb{T}) \subseteq L^2(\mathbb{T}) \subseteq L^1(\mathbb{T})$。空间$L^2(\mathbb{T})$有内积$\langle f, g \rangle = \frac{1}{2\pi} \int_{-\pi}^{\pi} \overline{f} g$。由@thm:hilb-trig-complete，函数$e_n(\theta) = e^{i n \theta}$，$n \in \mathbb{Z}$，构成它的完备标准正交系。

## 平移

对$a \in \mathbb{R}$和$\mathbb{T}$上的$f$，平移$f(\theta - a)$仍是$\mathbb{T}$上的函数。由@eq:fser-shift，它在每个$L^p(\mathbb{T})$中具有相同的范数。

::: lemma lem:fser-translation (圆上的平移的连续性) {lean="none: Mathlib has no continuity of translation in Lp of the circle"}
设$1 \le p < \infty$，$f \in L^p(\mathbb{T})$。则当$a \to 0$时，$\lVert f(\cdot - a) - f \rVert_p \to 0$。
:::

::: proof
设$F$等于在$[-2\pi, 2\pi]$上的周期函数$f$，在$0$之外。则$F \in L^p(\mathbb{R})$，因为$\int |F|^p = 2 \int_{-\pi}^{\pi} |f|^p$。设$|a| \le \pi$。对于$\theta \in [-\pi, \pi]$，点$\theta - a$位于$[-2\pi, 2\pi]$内，所以$f(\theta - a) = F(\theta - a)$且$f(\theta) = F(\theta)$。以N6中的$\tau_h F(x) = F(x + h)$为准，
$$ \lVert f(\cdot - a) - f \rVert_p^p = \frac{1}{2\pi} \int_{-\pi}^{\pi} |F(\theta - a) - F(\theta)|^p \, d\theta \le \frac{1}{2\pi} \lVert \tau_{-a} F - F \rVert_{L^p(\mathbb{R})}^p . $$
当$a \to 0$时，右边由@prop:lsp-translation趋于$0$。
:::

::: pitfall
该引理在$p = \infty$处不成立。设$f$为方波，且$0 < a < \pi$。在$(0, a)$上，平移函数$f(\theta - a)$满足$-1$，而$f(\theta) = 1$，因此$\lVert f(\cdot - a) - f \rVert_\infty = 2$对每一个这样的$a$成立。
:::

::: check chk:fser-circle
1. $\theta^2$、$e^\theta$、$\cos(\theta / 2)$和$|\sin \theta|$都在$[-\pi, \pi]$上给出，其中哪些可以延拓为$\mathbb{T}$上的连续函数？
2. 求方波和三角波$|\theta|$的$\lVert f \rVert_1$、$\lVert f \rVert_2$和$\lVert f \rVert_\infty$。
3. 对方波和$0 < a < \pi$，求$\lVert f(\cdot - a) - f \rVert_1$。验证当$a \to 0$时，它趋于$0$。
:::
