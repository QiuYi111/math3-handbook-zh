---
title: 什么必须成立
---

## 常数函数

我们对扩展算子在简单函数上的作用进行检验。第一个是$g = 1$。

::: example ex:hrs-constant (球面上的常数$1$)
对于$\mathbb{R}^3$中的单位球，@eq:hos-sphere-three给出
$$ E1(x) = \hat\sigma(x) = \frac{2 \sin(2\pi |x|)}{|x|} . $$ {#eq:hrs-constant}
在极坐标下，$\int |E1|^q \, dx$是$\int_0^\infty r^{2-q} |{\sin(2\pi r)}|^q \, dr$的常数倍。它有限当且仅当$q > 3$。所以$E$不把$L^\infty(\sigma)$映到$L^3(\mathbb{R}^3)$。
:::

在$\mathbb{R}^n$中，渐近公式@eq:hos-sphere同样给出：$E1 \in L^q$当且仅当$q > \frac{2n}{n-1}$（@exr:hrs-constant）。由@eq:hrs-dual-bounds，限制到球面上的估计需要$E1 \in L^{p'}$。这就是条件$p' > \frac{2n}{n-1}$，即$p < \frac{2n}{n+1}$，对球面上的每个指数$q$都要成立。

## 小球冠

第二个检验用小盘的特征函数。对于$\delta > 0$，设$S_\delta$为单位球面上到点$\xi_0$的距离不超过$\delta$的部分。它的直径约为$2\delta$，但在方向$\xi_0$上的厚度只有$\frac{\delta^2}{2}$。只要$x$位于对偶管（@fig:hrs-knapp）中，波$e^{2\pi i x \cdot \xi}$（其中$\xi \in S_\delta$）就几乎同相。在方向$\xi_0$上，这个管的长度约为$\delta^{-2}$，宽度约为$\delta^{-1}$。

::: figure fig:hrs-knapp {fig=n13-hrs-knapp width=0.95}
单位圆上半径为$\delta$的球冠（左）及其对偶管（右），取$\delta = \frac12$。球冠的厚度为$\frac{\delta^2}{2} = \frac18$。管的两边之比为$\delta^{-1} = 2$比$\delta^{-2} = 4$。球冠的窄边方向与管的长边方向一致。
:::

我们写$x = x' + t \xi_0$，其中$x' \perp \xi_0$，并假设$|x'| \le \frac{1}{12\delta}$和$|t| \le \frac{1}{6\delta^2}$。那么当$\xi \in S_\delta$时，$|x \cdot (\xi - \xi_0)| \le |x'| \, \delta + |t| \, \frac{\delta^2}{2} \le \frac16$。所以$e^{2\pi i x \cdot (\xi - \xi_0)}$的实部至少为$\frac12$，并且
$$ |E 1_{S_\delta}(x)| = \Big| \int_{S_\delta} e^{2\pi i x \cdot (\xi - \xi_0)} \, d\sigma(\xi) \Big| \ge \tfrac12 \, \sigma(S_\delta) \ge c \, \delta^{n-1} . $$ {#eq:hrs-knapp}
这个管的体积是$c \, \delta^{-(n-1)} \, \delta^{-2} = c \, \delta^{-(n+1)}$。假设对某个$s < \infty$，$\lVert Eg \rVert_{s} \le C \lVert g \rVert_{L^2(\sigma)}$成立。取$g = 1_{S_\delta}$，得到$\delta^{n-1} \, \delta^{-(n+1)/s} \le C \delta^{(n-1)/2}$。令$\delta \to 0$，就得到$\frac{n+1}{s} \le \frac{n-1}{2}$。这就是**Knapp例子**。同样的检验也适用于限制算子，对每个曲面、曲面上的每个指数都成立。

::: proposition prop:hrs-knapp (Knapp条件) {lean="none: Mathlib has no restriction estimates"}
设$S$是$\mathbb{R}^n$中的光滑超曲面，$n \ge 2$。设$\mu = \psi\sigma$，其中$\psi \ge 0$是$S$上的连续函数，有紧支集，且不恒为$0$。若当$1 < p \le \infty$和$1 \le q < \infty$时@eq:hrs-restriction成立，则
$$ \frac{n+1}{p'} \le \frac{n-1}{q} . $$ {#eq:hrs-knapp-condition}
当$q = 2$时，这就是$p' \ge \frac{2(n+1)}{n-1}$或$p \le \frac{2(n+1)}{n+3}$。
:::

证明是@exr:hrs-knapp。它取一个函数$f$，使其变换在球冠周围的一个盒子上为$1$。这个检验只用到$S$接近它的切平面这一点。如果$S$是平的，球冠就更薄，条件也更强。取极限情形就得到超平面。

我们在以各点$(\frac1p, \frac1q)$为坐标的平面上画出这两个条件，见@fig:hrs-diagram。对单位球面，在同时满足这两个条件的点构成的区域之外，不可能有估计成立。下一节的定理给出直线$\frac1q = \frac12$上的那个点，它位于Knapp线上。

::: figure fig:hrs-diagram {fig=n13-hrs-diagram width=0.95}
单位球面上的点$(\frac1p, \frac1q)$，$n = 2$（左）和$n = 3$（右）。斜线是@eq:hrs-knapp-condition取等号的情形，竖虚线是$\frac1p = \frac{n+1}{2n}$。深色区域在本章中已证明。对应$n = 3$的浅色条带满足两个条件，但这里没有证明。圆点是@thm:hrs-stein-tomas的指数。
:::

当$p = 1$和$q = \infty$时的估计是平凡的。因此Riesz-Thorin定理给出从$(1, 0)$到圆点的线段上的点。如果在$(\frac1p, \frac1q)$处有估计，那么对相同的$p$和所有更小的$q$也有。因为$\mu$是有限的。这样就得到线段上方的所有点。

::: check chk:hrs-necessary
1. 当$n$为多少时，@fig:hrs-diagram中的圆点位于虚线上？
2. 设$\mathbb{R}^2$中的曲线在$0$附近为$\xi_2 = \xi_1^4$。部分$|\xi_1| \le \delta$的对偶管有多大？对于$q = 2$，哪个条件代替了$p' \ge 6$？
3. 在@eq:hrs-knapp中，$|E1_{S_\delta}|$较大的区域是一个围绕$0$的管状区域。我们如何将其移动到另一个中心$x_0$？
:::
