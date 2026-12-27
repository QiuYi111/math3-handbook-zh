---
title: 练习
---

所有集合都可测，并且$n \ge 2$。设$\kappa_n = n \omega_n^{1/n}$是@eq:isop-inequality中的常数。

::: exercise exr:isop-rectangle {level=1}
求一个边长为$a$和$b$的矩形的数$4\pi A / L^2$。当$b \to 0$时会发生什么？
:::

::: exercise exr:isop-best-rectangle {level=1}
哪个周长为$L$的矩形面积最大？用均值不等式证明它。
:::

::: exercise exr:isop-parallelogram {level=1}
平行四边形的四个顶点是$(0, 0)$、$(b, 0)$、$(b + sh, h)$和$(sh, h)$。沿$x$轴方向对称化它。比较周长。
:::

::: exercise exr:isop-segments {level=1}
设$p, q \in \mathbb{R}^2$，并用$A$、$B$分别表示从$0$到$p$、从$0$到$q$的线段。$A + B$是什么？它的面积是多少？与@thm:isop-brunn-minkowski比较。
:::

::: exercise exr:isop-wirtinger {level=2}
设闭合曲线$(x(\theta), y(\theta))$属于$C^1$，周期为$2\pi$，速度为$1$，且$\int_0^{2\pi} x \, d\theta = 0$。令$\mathcal{A} = \int_0^{2\pi} x y' \, d\theta$。用@thm:fwrk-wirtinger证明
$$ 2\pi - 2\mathcal{A} = \int_0^{2\pi} (x'^2 - x^2) \, d\theta + \int_0^{2\pi} (y' - x)^2 \, d\theta \ge 0 . $$
推导简单闭合曲线的$4\pi A \le L^2$，并找出等号成立的曲线。
:::

::: exercise exr:isop-constants {level=2}
@prop:esm-isoperimetric中的常数$\frac{1}{2\sqrt n}$取代了$\frac{1}{\kappa_n}$。对$n = 2$和$n = 3$计算比值$\frac{\kappa_n}{2 \sqrt n}$，并求$n \to \infty$时的极限。
:::

::: exercise exr:isop-concave {level=2}
设$K \subset \mathbb{R}^n$紧致且凸，设$v(t)$是$K \cap \{x_n = t\}$的$(n-1)$维体积。证明$v^{1/(n-1)}$在截面非空的区间上是凹函数。
:::

::: exercise exr:isop-box {level=2}
证明边长为$a_1, \dots, a_n$的长方体$E$满足$P(E) \ge 2n |E|^{(n-1)/n}$。等号何时成立？为什么这与@thm:isop-inequality一致？
:::

::: exercise exr:isop-extremal {level=2}
设$u \in BV(\mathbb{R}^n)$，$u \ne 0$，且在@eq:isop-sobolev中取等号。证明：存在数$c$和球$B$，使得$u = c \, 1_B$几乎处处成立。
:::

::: exercise exr:isop-lp {level=2}
设$1 \le p < \infty$，并设$u$和$v$是如@def:isop-rearrangement中的函数。证明$\lVert u^* \rVert_p = \lVert u \rVert_p$和$\lVert u^* - v^* \rVert_p \le \lVert u - v \rVert_p$。
:::

::: exercise exr:isop-product {level=2}
设$u, v \ge 0$为@def:isop-rearrangement中的函数。证明$\int uv \le \int u^* v^*$。
:::

::: exercise exr:isop-rope {level=2}
一根长为$L$的绳子放在草地上，两端都在一条平直的海岸上。绳子与海岸围成一个区域。证明它的面积不超过$\frac{L^2}{2\pi}$，并求最优区域。
:::

::: exercise exr:isop-random {level=2 compute=true}
取第 7.9 节的 L 形多边形。对种子$1$到$5$，做$10$次对称化后，计算商$4\pi A / L^2$。然后只沿两个坐标轴的方向对称化。会发生什么？
:::

::: exercise exr:isop-wulff-max {level=2}
设$n = 2$，$f(\nu) = \max(|\nu_1|, |\nu_2|)$。求$W$和$P_f(W)$，并与单位圆盘以及边平行于坐标轴的正方形的$P_f$相比较。
:::

::: exercise exr:isop-half-space {level=3}
设 $H = \{x_n > 0\}$，且设 $E \subset H$ 与 $|E| < \infty$。证明 $P(E; H) \ge 2^{-1/n} \kappa_n |E|^{(n-1)/n}$，当且仅当为半球时取等号。首先证明 $P(F) \le 2 P(E; H)$ 对于 $E$ 与它的镜像构成的并集 $F$ 成立。
:::

::: exercise exr:isop-double-bubble {level=3}
平面内有三条$C^2$类的弧，从$p$到$q$，围成两个区域。弧$\Gamma_3$是两个区域之间的壁。设对一切一阶保持两个区域面积不变的场$X \in C_c^1(\mathbb{R}^2; \mathbb{R}^2)$，总长度的导数为$0$。证明每条弧的曲率都是常数，各弧以$120°$的角相交，并且@eq:isop-bubble-radii成立。
:::

::: exercise exr:isop-lean {level=3 lean=true}
设$a_1, \dots, a_n \ge 0$，$n \ge 1$。证明$n \big( \prod_i a_i \big)^{1/n} \le \sum_i a_i$。这是第 7.3 节的步骤$\operatorname{div} T \ge n (\det DT)^{1/n}$。用 Lean 和 Mathlib 证明它。
:::

::: exercise exr:isop-fuglede {level=4 source=fuglede1989}
设$E = \{ \rho (\cos \theta, \sin \theta) : 0 \le \rho < 1 + u(\theta) \}$，其中$u \in C^1(\mathbb{R})$具有周期$2\pi$，并且$|u| \le \frac1{10}$、$|u'| \le \frac1{10}$成立。令$|E| = \pi$，令$E$的质心为$0$，令$D$为单位圆盘。证明
$$ P(E) - 2\pi \ge \frac14 \int_0^{2\pi} u'^2 \, d\theta \qquad \text{and} \qquad |E \Delta D|^2 \le 8 \, (P(E) - 2\pi) . $$
:::

## 讨论

1. 蜂巢、肥皂膜和植物的细胞具有接近$120°$的夹角。第一变分能解释其中哪一部分，不能解释哪一部分？
2. 本章有一个用映射的证明，还有一个用集合之和的证明。它们各自需要什么？哪一个更能说明什么时候取等号？
3. 一个国家想用较短的边界围出较大的面积。为什么实际边界不像圆形？

项目：把两个金属丝框架分别浸入肥皂水，拍下薄膜的照片。测量薄膜相交处的夹角，并与@exr:isop-double-bubble比较。
