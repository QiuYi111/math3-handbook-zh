---
title: 四幅地图
---

第一章中的每一个运行表面都附带一张指向$\mathbb{P}^1$的地图。本节计算四个这样的地图对一点的原像个数。在每种情况下，几乎每个点都有相同的原像个数$n$，而少数点的原像个数较少。

## 球面上的幂

设$n \ge 1$，设$f \colon \mathbb{P}^1 \to \mathbb{P}^1$为$f(z) = z^n$，具有$f(\infty) = \infty$。在图表$u = 1/z$中，位于$\infty$处的映射再次是$u \mapsto u^n$，因此$f$是全纯的。点$w \ne 0, \infty$有$n$个前像$a, a \zeta, \dots, a \zeta^{n-1}$，其中$a^n = w$和$\zeta = e^{2 \pi i / n}$。点$0$和$\infty$各有唯一一个前像。当$w = r e^{i t}$绕圆周$|w| = r$一圈，且$t$从$0$变化到$2 \pi$时，前像$r^{1/n} e^{i t / n}$从$r^{1/n}$移动到$r^{1/n} \zeta$。因此，绕$0$一圈会使每个前像移至下一个，如图@fig:brc-opening所示，对应于$n = 3$。

## 双超椭圆曲面的亏格为二

设$X$为第1.7节中的紧黎曼曲面$y^2 = x^5 - 1$。它是代数曲线@prop:rsurf-hyperelliptic-chart加上一个额外的点$\infty_X$，即图表$v^2 = u - u^6$中@eq:rsurf-second-chart的点$u = v = 0$，其中$u = 1/x$和$v = y/x^3$。函数$x$是全纯映射$X \to \mathbb{P}^1$，满足$x(\infty_X) = \infty$。

设 $\zeta = e^{2 \pi i / 5}$。值 $x_0 \in \mathbb{C}$ 有 $x_0^5 \ne 1$，其两个前像为 $(x_0, \pm y_0)$，其中 $y_0^2 = x_0^5 - 1$ 和 $y_0 \ne 0$。五个值 $\zeta^k$ 中每一个都有一个前像 $(\zeta^k, 0)$，而 $\infty$ 的一个前像是 $\infty_X$。由 @prop:rsurf-hyperelliptic-chart，$x$ 在 $(\zeta^k, 0)$ 处具有重数 $2$。对 $v^2 = u - u^6$ 的相同命题表明，$u$ 在 $\infty_X$ 处具有重数 $2$，因此 $x = 1/u$ 在该点有一个阶为 $2$ 的极点。在两个前像相交的六个点处，映射 $x$ 的形式类似于 $z \mapsto z^2$。

## 魏尔斯特拉斯函数

设$\Lambda = \mathbb{Z} \omega_1 + \mathbb{Z} \omega_2$为一个晶格（@def:ell-lattice），设$\wp$为其韦伊函数（@def:ell-wp）。它具有椭圆性，因此定义在环面$\mathbb{C}/\Lambda$（@def:ell-torus）上的函数。它的极点仅出现在$\Lambda$的点上，且在这些点处主部为$1/z^2$。因此，它是从$\wp \colon \mathbb{C}/\Lambda \to \mathbb{P}^1$出发的全纯映射，具有$\wp(0) = \infty$。

::: proposition prop:brc-wp-degree (在环面上的函数 $\wp$) {lean="none: Mathlib has no theorem that an elliptic function has as many zeros as poles"}
每个值$c \in \mathbb{P}^1$都被$\wp$在$\mathbb{C}/\Lambda$上的两个点处取到，按重数计算。值$\wp(z)$的原像是$z$和$-z$。它们恰好在这四个满足$2z \in \Lambda$的点处重合，这四个点是
$$ 0 , \quad \tfrac{1}{2} \omega_1 , \quad \tfrac{1}{2} \omega_2 , \quad \tfrac{1}{2} (\omega_1 + \omega_2) , $$ {#eq:brc-half-periods}
取@prop:ell-distinct-roots的值$\infty$、$e_1$、$e_3$和$e_2$，每个值出现$2$次。
:::

::: proof
函数$\wp$是阶为$2$的椭圆函数，因为它在基本平行四边形内唯一的极点是位于$0$处的二阶极点。因此它把每个值$c \in \mathbb{C}$恰好取两次（计入重数）（@thm:ell-zeros-poles）。它只在$0$处取到$\infty$，阶为$2$。由于$\wp$是偶函数，$\wp(-z) = \wp(z)$，所以$z$和$-z$都是$\wp(z)$的原像。若它们是环面上的两个不同点，它们就是该值的两个原像，每个原像的重数为$1$。当$-z \equiv z$时二者重合，即当$2z \in \Lambda$时，由此得到@eq:brc-half-periods。在$0$处，重数等于极点的阶$2$。在三个半周期点处，$\wp'$有单零点（@prop:ell-distinct-roots），因此$\wp - e_i$在这些点处有阶为$2$的零点。
:::

所以$\wp$在四个点以外是二对一的，在这四个点处是一对一的（@fig:brc-wp）。第2.7节将这里的$\mathbb{P}^1$解释为环面在$z \mapsto -z$作用下的商空间。

::: figure fig:brc-wp {fig=g6-brc-wp width=0.8}
左图是一个基本平行四边形，标出了四个点$2z \in \Lambda$：$0$位于顶点和三个半周期点处。点$z$和$-z$用同一种颜色画出。右图是$\mathbb{P}^1$，标出四个值$\infty$、$e_1$、$e_2$、$e_3$，每个值各有一个原像。
:::

## 费马曲线

设$d \ge 2$，设$C_d \subset \mathbb{P}^2$为费马曲线$x^d + y^d = z^d$，由@prop:rsurf-fermat-klein-smooth知其光滑，由@exr:rsurf-fermat知其连通。设$f \colon C_d \to \mathbb{P}^1$为$f(x : y : z) = (x : z)$。该映射在$C_d$的每一点上都有定义，因为$x = z = 0$迫使$y^d = 0$。它是全纯的：在$z \ne 0$处它是函数$x/z$，在$x \ne 0$处则是$\infty$处坐标图下的$z/x$。

$(a : 1)$上的纤维由满足$b^d = 1 - a^d$的点$(a : b : 1)$组成。若$a^d \ne 1$，这样的点有$d$个；若$a^d = 1$，则只有$(a : 0 : 1)$这一个。过$(1 : 0)$的纤维由满足$\eta^d = -1$的点$(1 : \eta : 0)$组成，共有$d$个。在满足$a^d = 1$的$(a : 0 : 1)$附近，仿射坐标$y$是一个坐标图，因为$\partial (x^d + y^d - 1) / \partial x = d a^{d-1} \ne 0$。由$x^d - 1 = -y^d$可得$x - a = -y^d / g(x)$，其中$g(x) = (x^d - 1)/(x - a)$满足$g(a) = d a^{d - 1} \ne 0$。因此$x - a$在该点处是$d$阶零点。映射$f$把$d$个值各取一次，其余值各取$d$次。

::: check chk:brc-examples
1. 求$w = -8$在$z \mapsto z^3$下的原像，并验证绕$0$将$w$旋转半圈时，每个原像移动的角度为$\pi / 3$。
2. 当$x$取哪些值时，紧致曲面$y^2 = x^5 - 1$只有一个点？为什么在$\infty_X$处$y$不是坐标图？
3. 对于费马三次曲线$x^3 + y^3 = z^3$，列出$(1 : 0)$上的三个点，以及只有一个原像的三个值。
:::
