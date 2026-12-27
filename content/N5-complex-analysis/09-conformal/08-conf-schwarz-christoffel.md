---
title: 施瓦茨-克里斯托费尔公式
---

地图$z \mapsto z^{\alpha}$打开或闭合$0$处的角度，同时保持射线$(0, \infty)$和$(-\infty, 0)$保持笔直。它的导数是$\alpha z^{\alpha - 1}$，当$z$沿实轴经过$0$时，$z^{\alpha - 1}$的辐角跃变$(\alpha - 1)\pi$。对每个顶点都取这样的因子相乘，得到一个函数，其导数在实轴的每个区间上具有恒定的辐角，因此将每个区间映射为一条线段。这就是施瓦茨-克里斯托费尔公式的思路。

## 公式

设$P$为一个顶点按逆时针顺序排列为$w_1, \dots, w_n$的有界多边形，设$(1 - \alpha_k)\pi$为顶点$w_k$处的内角，且$-1 < \alpha_k < 1$。因此$\alpha_k \pi$是边界在$w_k$处的转向角，而$\sum_k \alpha_k = 2$，因为边界绕一圈。

::: theorem thm:conf-schwarz-christoffel (施瓦茨-克里斯托费尔公式) {lean="none: the formula of Schwarz and Christoffel is not in Mathlib; the proof is long"}
设$f$是将$\mathbb{H}$共形映射到$P$内部的映射，并可连续延拓至实轴，在实点$x_1 < x_2 < \dots < x_n$处有$f(x_k) = w_k$，且在$P$的一侧满足$f(\infty)$。则存在常数$A \ne 0$和$B$，使得
$$ f(z) = A \int_0^z \prod_{k=1}^n (\zeta - x_k)^{-\alpha_k} \, d\zeta + B , $$ {#eq:conf-schwarz-christoffel}
其中每个幂是$\mathbb{H}$中以$\zeta - x_k$为辐角的$(0, \pi)$的分支。
:::

::: proof (草图)
在每个区间$(x_k, x_{k+1})$上，映射$f$实解析直至轴，且取值位于$[w_k, w_{k+1}]$一侧。第8章的反射原理将$f$越过该区间延拓为全纯函数，其中$f' \ne 0$在此成立，而在不同区间上的延拓相差平面上的欧氏运动。它们对函数$g = \frac{f''}{f'}$的作用相互抵消，因此该函数在$\mathbb{C}$上除点$x_k$外全纯。在$x_k$附近，映射$f(z) = w_k + (z - x_k)^{1 - \alpha_k} h(z)$把角$\pi$张开为角$(1 - \alpha_k)\pi$，其中$h$全纯且$h(x_k) \ne 0$。因此$g$在$x_k$处有单极点，其留数为$-\alpha_k$。在$\infty$附近，该映射是从以$\infty$为圆心的半圆盘到一侧半圆盘的共形映射，并且那里$g(z) = -\frac{2}{z} + O(\frac{1}{z^2})$趋于$0$。因此$g(z) + \sum_k \frac{\alpha_k}{z - x_k}$是整函数，在$\infty$处趋于$0$，由刘维尔定理知它是$0$。于是
$$ \frac{f''(z)}{f'(z)} = -\sum_{k=1}^n \frac{\alpha_k}{z - x_k} , $$
积分得到$f'(z) = A \prod_k (z - x_k)^{-\alpha_k}$，再进行一次积分得到@eq:conf-schwarz-christoffel。
:::

**施瓦茨-克里斯托费尔公式**给出了映射的形式，但不给出预顶点的数值$x_k$。其中三个可以自由选择，因为$\mathbb{H}$的自同构能将三个实点映射为同一顺序下的任意三个实点（@prop:conf-half-plane-automorphisms）。其余$n - 3$个由$P$的形状决定，必须通过求解边长方程来确定。这称为参数问题。对于三角形，不存在参数问题；对于矩形，对称性将其简化为一个数值。当某个顶点位于$\infty$或$f(\infty)$为顶点时，该公式依然成立，只需省略该顶点的因子。

将$\mathbb{H}$共形映射到$P$的存在性，是第10章的黎曼映射定理，以及该章所陈述的边界扩展。反之，可以直接验证，每个积分@eq:conf-schwarz-christoffel满足$\sum \alpha_k = 2$，当边长合适时，将$\mathbb{H}$映射到多边形的内部。

## 长方形

设 $0 < k < 1$，取四个前顶点 $-\frac1k, -1, 1, \frac1k$，并考虑所有 $\alpha_j = \frac12$。公式变为
$$ f(z) = \int_0^z \frac{d\zeta}{\sqrt{1 - \zeta^2} \sqrt{1 - k^2 \zeta^2}} , $$ {#eq:conf-rectangle}
带有主平方根，这些函数在$\mathbb{H}$上是全纯的。在$[0, 1]$上，被积函数为正。在$(1, \frac1k)$上，因子$\sqrt{1 - \zeta^2}$在$\zeta$来自$\mathbb{H}$时是$-i \sqrt{\zeta^2 - 1}$，因此被积函数是$\frac{i}{\sqrt{(\zeta^2 - 1)(1 - k^2 \zeta^2)}}$，且$f$向上移动。在$(\frac1k, \infty)$上，被积函数为负，且$f$向左移动。
$$ K = \int_0^1 \frac{dt}{\sqrt{(1 - t^2)(1 - k^2 t^2)}} , \qquad K' = \int_1^{1/k} \frac{dt}{\sqrt{(t^2 - 1)(1 - k^2 t^2)}} , $$ {#eq:conf-k}
角点是$f(\pm 1) = \pm K$和$f(\pm \frac1k) = \pm K + i K'$，以及$f(\infty) = i K'$。因此，$f$将$\mathbb{H}$映射到具有这些角点的矩形上。数值$K$和$K'$分别是模为$k$和$k' = \sqrt{1 - k^2}$的完全椭圆积分的第一类。@fig:conf-schwarz-christoffel展示了$k = \frac12$的映射图。

::: figure fig:conf-schwarz-christoffel {fig=n5-conf-schwarz-christoffel width=0.66 panels=2}
(a) 上半平面带有前顶点 $\pm 1$ 和 $\pm 2$，半圆 $|z| = r$ 以及从 $0$ 发出的射线。 (b) 在 @eq:conf-rectangle 作用下，结合 $k = \frac12$ 的像：位于以 $\pm K$ 和 $\pm K + i K'$ 为顶点的矩形内的曲线，其中 $K = 1.6858$ 和 $K' = 2.1565$。半圆 $|z| = \sqrt{1/k} = \sqrt2$ 映射为从 $K + \frac{i}{2} K'$ 到 $-K + \frac{i}{2} K'$ 的线段。
:::

## 计算这个映射

积分@eq:conf-k在两端有平方根奇点。代换$t = \sin u$消除了$K$中的奇点：
$$ K = \int_0^{\pi/2} \frac{du}{\sqrt{1 - k^2 \sin^2 u}} . $$
对于$K'$，代入$t = 1 + (\frac1k - 1) \sin^2 u$消去了两者，得到被积函数$\frac{2}{k \sqrt{(t + 1)(\frac1k + t)}}$在$[0, \frac{\pi}{2}]$上的表达式。两个被积函数均光滑且周期性，辛普森法则收敛迅速。第13章通过算术-几何平均法计算$K$，即$K = \frac{\pi}{2 M(1, k')}$，程序将其作为校验值使用。

::: algorithm alg:conf-schwarz-christoffel (映射到矩形)
1. 给定$0 < k < 1$，采用$n$个辛普森步长和$z_1, \dots, z_m$个点，在$\overline{\mathbb{H}}$中
2. 将$K$和$K'$设为$u$中两个积分在$[0, \frac{\pi}{2}]$上的辛普森求和。
3. 核对$K$与$\frac{\pi}{2 M(1, \sqrt{1 - k^2})}$，并核对$K'$与$\frac{\pi}{2 M(1, k)}$。
4. 对于$j = 1, \dots, m$
5. | 将 $f(z_j)$ 设为 @eq:conf-rectangle 沿线段 $[0, z_j]$ 的辛普森和
6. 返回 $K$、$K'$ 和值 $f(z_j)$
:::

```go file=examples/N5/mobius/mobius.go region=sides
first := Simpson(func(u float64) float64 {
    s := math.Sin(u)
    return 1 / math.Sqrt(1-k*k*s*s)
}, 0, math.Pi/2, n)
second := Simpson(func(u float64) float64 {
    s := math.Sin(u)
    t := 1 + (1/k-1)*s*s
    return 2 / (k * math.Sqrt((t+1)*(1/k+t)))
}, 0, math.Pi/2, n)
return first, second
```

对于$k = \frac{1}{\sqrt2}$，两个积分相等，且该矩形是一个边长为$2K = 3.7081$的正方形。测试验证这一点，检查$f(1000 i)$接近$i K'$，并验证对称性$f(-\bar z) = -\overline{f(z)}$，它来自矩形关于虚轴的对称性。

::: check chk:conf-schwarz-christoffel
1. 哪个多边形是$\mathbb{H}$在$\int_0^z \zeta^{-1/2} (\zeta - 1)^{-1/2} \, d\zeta$作用下的像，其中略去了在$\infty$处的缩放因子？
2. 对于一个角分别为$\frac{\pi}{2}, \frac{\pi}{4}, \frac{\pi}{4}$的三角形，写出数字$\alpha_k$，并验证它们相加等于$2$。
3. 证明$f'(z)$在@eq:conf-rectangle中于$(1, \frac1k)$上是纯虚数。
:::
