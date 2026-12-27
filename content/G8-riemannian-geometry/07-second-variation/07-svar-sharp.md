---
title: 这个界是最优的吗？
---

## 正曲率无上界

::: example ex:svar-paraboloid (抛物面)
抛物面$z = \frac12 (x^2 + y^2)$是$\mathbb{R}^3$的闭集，因此完备（@prop:hori-submanifold）。在距轴$r$处，其曲率为$K = (1 + r^2)^{-2} > 0$（由@prop:gcv-revolution），并且它不是紧致的（@fig:svar-paraboloid）。所以在@thm:svar-bonnet-myers中，界$k$不能换成$\operatorname{Ric} > 0$。沿子午线从最低点量起的弧长为$s = \frac12 (r \sqrt{1 + r^2} + \operatorname{arsinh} r)$。当$r$很大时，它接近$\frac{r^2}{2}$，所以$s^2 K \to \frac14$。若$\operatorname{Ric} \ge (n - 1) c/s^2$远离距离为$s$的点，取某$c > \frac14$和$n \ge 2$，则$M$是紧致的（@exr:svar-ricci-decay）。
:::

::: figure fig:svar-paraboloid {fig=g8-svar-paraboloid width=0.95}
(a) 带一条子午线的抛物面。(b) 沿子午线的曲率$K$随最低点起弧长$s$变化的图像，以及曲线$\frac{1}{4s^2}$，曲率从上方趋近它。
:::

## 有界与直径

::: example ex:svar-five (五个空间)
对于满足$\operatorname{Ric} = \lambda g$的爱因斯坦度量，界为$\pi \sqrt{(n - 1)/\lambda}$。@fig:svar-diameters给出它与真实直径的对比。

- $S^n$满足$\lambda = n - 1$。界与直径都是$\pi$。
- $\mathbb{R}P^n$有相同的界$\pi$。直径是$\frac{\pi}{2}$。
- $S^2 \times S^2$有$\lambda = 1$和$n = 4$（@ex:rcur-einstein-product）。该界为$\pi\sqrt3 = 5.4414$，直径为$\pi\sqrt2 = 4.4429$：在乘积中，距离的平方相加。
- $S^3 \times S^3$满足$\lambda = 2$，且$n = 6$。界为$\pi\sqrt{5/2} = 4.9673$，直径仍为$4.4429$。
- $\mathbb{C}P^2$与$1 \le K \le 4$有$\lambda = 6$（@cor:rcur-cpn）。该上界为$\frac{\pi}{\sqrt2} = 2.2214$，直径为$\frac{\pi}{2} = 1.5708$。
:::

::: figure fig:svar-diameters {fig=g8-svar-diameters width=0.9}
@thm:svar-bonnet-myers（空心圆）的界$\pi/\sqrt{k}$以及五个空间的直径（实心圆）。
:::

对$S^m \times S^m$（$m \ge 2$），直径与界之比为$\sqrt{\frac{2m - 2}{2m - 1}}$。当$m \to \infty$时它趋于$1$，但永远不等于$1$。程证明等号仅对球面成立：若$M$完备连通，满足$\operatorname{Ric} \ge (n-1)k > 0$和$\operatorname{diam} M = \pi/\sqrt{k}$，则$M$与半径为$1/\sqrt{k}$的球面等距[@cheng1975]。计划中的第G41卷给出了证明。球面的商空间见@exr:svar-quotients。

## 紧致李群

::: corollary cor:svar-weyl (韦伊)
设$G$是一个紧致连通李群，其中心有限。则$\pi_1(G)$是有限群。
:::

::: proof
若$\dim G = 0$，则$G$是平凡的。在维度$1$时，连通群是可交换且无限的，因此其中心不是有限的。设$\dim G \ge 2$。由于$G$是紧致的，它具有双不变度量（@prop:rmet-biinvariant）。设$X$为它的李代数$\mathfrak{g}$中的单位向量，$X = e_1, \dots, e_n$为一组标准正交基。由@prop:rcur-biinvariant
$$ \operatorname{Ric}(X, X) = \frac14 \sum_{i=2}^{n} |[X, e_i]|^2 . $$ {#eq:svar-group-ricci}
假设这是$0$。那么$[X, Y] = 0$对所有$Y \in \mathfrak{g}$成立。因此$\exp(sX)$与$\exp(Y)$对所有$s$和$Y$可交换。元素$\exp(Y)$生成连通群$G$，所以所有$\exp(sX)$都在中心里。当$|s|$很小时，它们互不相同，因此中心是无限的，矛盾。故$\operatorname{Ric}(X, X) > 0$在$\mathfrak{g}$的单位球面上成立。左平移是等距变换，所以$\operatorname{Ric} > 0$在$G$上成立，且@cor:svar-betti适用。
:::

由于$\operatorname{ad} X$是斜对称的，@eq:svar-group-ricci的右边是$-\frac14 \operatorname{tr}(\operatorname{ad} X)^2$，它不依赖于双不变度量。群$SU(n)$对应$n \ge 2$，群$SO(n)$对应$n \ge 3$，它们的中心有限，因为只有单位矩阵的数量倍能与整个群交换。酉群$U(n)$的中心是一个圆。它的基本群是无限的：行列式把闭路$\operatorname{diag}(e^{2\pi i t}, 1, \dots, 1)$映到$\pi_1(S^1)$的一个生成元。

::: check chk:svar-sharp
1. 计算两个半径$2$的球面$S^2$的乘积的界和直径。
2. 设$S^2 \times S^3$具有圆度量的乘积。在@thm:svar-bonnet-myers中我们可以取哪个$k$？
3. 为何@cor:svar-weyl不适用于环面$T^n$？
:::
