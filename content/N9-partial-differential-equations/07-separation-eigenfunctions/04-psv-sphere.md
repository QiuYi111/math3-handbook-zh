---
title: 球体与球
---

## 球面上的调和多项式

设$S$为$\mathbb{R}^3$中的单位球面，且$r = |x|$。在平面中，函数$r^m \cos m\theta$和$r^m \sin m\theta$是齐次调和多项式。我们要寻找它们在空间中的对应物。设$\mathcal{P}_l$为$x_1, x_2, x_3$中次数为$l$的齐次多项式组成的空间，其中包含$0$；设$\mathcal{H}_l$为其中调和多项式组成的子空间。

::: definition def:psv-spherical-harmonic (球谐函数)
$l$次**球谐函数**是多项式$p \in \mathcal{H}_l$在$S$上的限制。
:::

::: lean def:psv-spherical-harmonic
:::

由于$p(x) = r^l p(x/r)$，多项式与它的限制互相唯一确定。当$l = 2$时，有五个线性无关的（@ex:plp-degree-two）。

::: proposition prop:psv-dimension (维度、特征值、正交性) {lean="none: Mathlib has no spaces of spherical harmonics with their dimension and the eigenvalue of the Laplacian on the sphere"}
设$l \ge 0$为整数，且设$\mathcal{P}_{-1} = \mathcal{P}_{-2} = 0$。

1. 每个$p \in \mathcal{P}_l$都可以唯一地写成$p = q + r^2 s$，其中$q \in \mathcal{H}_l$，$s \in \mathcal{P}_{l-2}$。$\mathcal{H}_l$的维数是$2l + 1$。
2. 设$p \in \mathcal{H}_l$。函数$Y(x) = p(x/r)$在每条射线上为常数，并在$S$上满足$-\Delta Y = l(l+1) \, Y$。
3. 不同次数的球谐函数在$L^2(S)$中正交。
:::

@exr:psv-dimension要求证明。

::: theorem thm:psv-spherical-harmonics (球面上的完备性) {lean="none: Mathlib has no completeness of spherical harmonics in L2 of the sphere"}
1. 对$S$上任意连续函数$g$和任意$\varepsilon > 0$，都存在球谐函数的有限和$Y$，使得在$S$上$|g - Y| < \varepsilon$。
2. 对每个次数$l = 0, 1, 2, \dots$，选取球谐函数的一组正交规范基。所有这些函数合在一起构成$L^2(S)$的完备正交规范系。
:::

::: proof
*第一部分.* 由@cor:sw-several-variables（它来自 Stone-Weierstrass 定理）可知，存在多项式$p$，使得在$S$上$|g - p| < \varepsilon$。把$p$分解成齐次部分。反复使用@prop:psv-dimension中的第一部分，可把次数为$l$的部分写成$q_l + r^2 q_{l-2} + r^4 q_{l-4} + \cdots$，其中$q_i \in \mathcal{H}_i$。在$S$上有$r = 1$，所以这一部分等于$q_l + q_{l-2} + \cdots$，是球谐函数之和。

*第二部分.* 由@prop:psv-dimension的第3部分，该系统是正交规范的。由第1部分，如果连续函数在$L^2(S)$中稠密，该系统就是完备的。设$f \in L^2(S)$，并在球壳$1 < r < 2$上令$F(x) = f(x/r)$。那么$F$是平方可积的。由@thm:lsp-dense，存在连续函数$h$，使得
$$ \varepsilon > \int_{1 < r < 2} |F - h|^2 \, dx = \int_1^2 r^2 \int_S |f(\omega) - h(r\omega)|^2 \, dS(\omega) \, dr . $$
所以存在$r \in (1, 2)$，使得内层积分小于$\varepsilon$，且$h(r\omega)$在$f$附近是连续函数。
:::

## 球的勒让德方程

哪些球谐函数只依赖于高度？设$c = x_3/r$为与轴的夹角余弦。我们有$\Delta r = \frac2r$、$|\nabla c|^2 = \frac{1 - c^2}{r^2}$、$\Delta c = -\frac{2c}{r^2}$和$\nabla r \cdot \nabla c = 0$。因此，对于只依赖于$r$和$c$的函数，
$$ \Delta u = u_{rr} + \frac2r u_r + \frac{1}{r^2} \big( (1 - c^2) u_c \big)_c . $$ {#eq:psv-axial}
乘积$u = r^l P(c)$是调和函数，当且仅当$\big( (1 - c^2) P' \big)' + l(l+1) P = 0$。这就是勒让德方程@eq:frob-legendre，其中$\lambda = l(l+1)$。它在$c = 1$处取值为$1$的多项式解是勒让德多项式$P_l$（@def:frob-legendre-poly）。

::: lemma lem:psv-legendre (势能的展开) {lean="none: Mathlib has no Legendre polynomials as coefficients of the generating function of the potential"}
设 $y \in S$、$0 < r = |x| < 1$ 和 $c = \frac{x \cdot y}{r}$。则 $|P_l(c)| \le 1$ 对所有 $l$ 成立，且
$$ \frac{1}{|x - y|} = \sum_{l=0}^\infty r^l P_l(c) , \qquad \frac{1 - r^2}{|x - y|^3} = \sum_{l=0}^\infty (2l + 1) \, r^l P_l(c) . $$ {#eq:psv-generating}
固定$y$时，$r^l P_l(c)$作为$x$的函数是$\mathcal{H}_l$中的多项式。
:::

::: proof
我们有$|x - y|^{-1} = \big( 1 - (2 x \cdot y - r^2) \big)^{-1/2}$。当$|x| < \sqrt2 - 1$时，二项式级数绝对收敛，所有乘积乘开后也仍然绝对收敛。在$x$中把次数相同的项合并。次数为$l$的部分是多项式$p_l(x) = r^l Q_l(c)$，其中的$Q_l$是多项式，因为它只包含满足$i + 2j = l$的乘积$(2x \cdot y)^i r^{2j}$。函数$|x - y|^{-1}$在$x \ne y$上是调和的。幂级数可以逐项求导，而$\Delta p_l$是次数为$l - 2$的齐次多项式。所以$\Delta p_l = 0$对每个$l$成立。由@eq:psv-axial（以$y$为轴），$Q_l$满足勒让德方程。当$x = ry$时，级数成为$\frac{1}{1 - r} = \sum r^l$，所以$Q_l(1) = 1$，并且$Q_l = P_l$。

为得到这个界，取$c = \cos\varphi$。于是$|x - y|^2 = (1 - r e^{i\varphi})(1 - r e^{-i\varphi})$。级数$(1 - z)^{-1/2} = \sum \alpha_j z^j$的系数为正，并且在$|z| < 1$时收敛。把两个级数相乘：
$$ \frac{1}{|x - y|} = \sum_{l=0}^\infty r^l \sum_{j + k = l} \alpha_j \alpha_k \cos (j - k)\varphi \qquad (r < 1) . $$
所以内层求和为$P_l(\cos\varphi)$。其绝对值在$\varphi = 0$处最大，此时值为$P_l(1) = 1$。这证明了该上界，且第一个级数对所有$r < 1$成立。对于第二个级数，两边应用$1 + 2r \frac{\partial}{\partial r}$。结合$w = 1 - 2rc + r^2$，左边变为$w^{-1/2} + 2r(c - r) w^{-3/2} = (1 - r^2) w^{-3/2}$。
:::

$2l + 1$个球谐函数构成的完整集合是$r^{l-m} P_l^{(m)}(c)$乘以$(x_1 + i x_2)^m$的实部或虚部，其中$0 \le m \le l$。为验证它们是否调和，对勒让德方程$m$求导。@fig:psv-harmonics展示了$l \le 3$的情形。

::: figure fig:psv-harmonics {fig=n9-psv-harmonics width=0.85}
球谐函数$P_l^{(m)}(x_3) \, \mathrm{Re} \, (x_1 + i x_2)^m$，其中$l = 0, 1, 2, 3$（对应各行），$m = 0, \dots, l$（对应各列）。深色部分为正，浅色部分为负。节线集合包含$l - m$个等高的圆和$m$个经过两极的圆。
:::

## 拉普拉斯级数

::: proposition prop:psv-laplace-series (拉普拉斯级数) {lean="none: needs the completeness of spherical harmonics on the sphere, which Mathlib does not have"}
设$g$在$S$上有界且可测，设$u$是它在单位球上的泊松积分@eq:pgn-poisson-general。则
$$ u(r\omega) = \sum_{l=0}^\infty r^l Y_l(\omega) , \qquad Y_l(\omega) = \frac{2l+1}{4\pi} \int_S P_l(\omega \cdot y) \, g(y) \, dS(y) \qquad (\omega \in S, \ r < 1) , $$ {#eq:psv-laplace-series}
且对每个$\rho < 1$，当$r \le \rho$时收敛是一致的。这里$Y_l$是$g$到$l$次球谐函数上的正交投影。若$g(y) = G(y_3)$，则$Y_l(\omega) = a_l P_l(\omega_3)$，其中$a_l = \frac{2l+1}{2} \int_{-1}^1 G P_l \, dt$。
:::

::: proof
核是$\frac{1}{4\pi}$乘以@eq:psv-generating中的第二项级数。其各项至多为$(2l+1) \rho^l$，因此可以逐项积分，且收敛是均匀的。由引理可知，$r^l Y_l(\omega)$是关于$\mathcal{H}_l$的多项式积分，其系数在$y$中连续。所以它属于$\mathcal{H}_l$，而$Y_l$是度为$l$的球谐函数。

现在设$g$为来自$p \in \mathcal{H}_k$的度数为$k$的球谐函数。由@thm:pgn-dirichlet-ball知其泊松积分是$p$，因此$r^k g(\omega) = \sum_l r^l Y_l(\omega)$对所有$r < 1$成立。故$Y_k = g$且$Y_l = 0$对$l \ne k$成立。对于一般的$g$和一个度数为$l$的调和函数$Z$，核函数$P_l(\omega \cdot y)$是对称的，所以$\int_S Y_l Z \, dS = \int_S g Z \, dS$。因此$g - Y_l$与所有度数为$l$的谐函数正交。

如果$g$仅依赖于高度，那么$Y_l$也仅依赖于高度，因为当$\omega$和$y$绕轴旋转时，核不变。让$r^l Y_l$来自$p \in \mathcal{H}_l$。则$Y_l = Q(c)$与$Q(c) = p(\sqrt{1 - c^2}, 0, c)$。半圈不会改变$p$，因此仅出现根的偶次幂，且$Q$是多项式。由@eq:psv-axial知，它是$a_l P_l$的倍数。高度在$t$与$t + dt$之间的$S$条带的面积为$2\pi \, dt$。因此投影给出$\int_{-1}^1 G P_l \, dt = a_l \int_{-1}^1 P_l^2 \, dt = \frac{2 a_l}{2l+1}$由@eq:frob-legendre-norm。
:::

::: example ex:psv-hemisphere (上半部分取热值的级数表示)
在$S$的上半部分令$g = 1$，在下半部分令$0$。则$a_l = \frac{2l+1}{2} \int_0^1 P_l \, dt$，且
$$ u = \frac12 + \frac34 \, r P_1(c) - \frac{7}{16} \, r^3 P_3(c) + \frac{11}{32} \, r^5 P_5(c) - \frac{75}{256} \, r^7 P_7(c) + \cdots . $$ {#eq:psv-hemisphere}
在高度为$\frac12$的轴上，所有$P_l$都等于$1$。部分和为$0.5$、$0.875$、$0.8203$、$0.8311$、$0.8288$，而@ex:pgn-hemisphere的精确值是$0.8292$。在球体本身上没有因子$r^l$，且@fig:psv-laplace-series表明这些和在那里仍会振荡。它们在$L^2(S)$中收敛到$g$，但不是一致收敛的，因为$g$存在跳跃。
:::

::: figure fig:psv-laplace-series {fig=n9-psv-laplace-series width=0.9}
@eq:psv-hemisphere 的部分和到 $l = 1$、$3$ 和 $15$ 阶止，这些部分和相对与轴的夹角 $\varphi$ 画出，$0 \le \varphi \le \pi$。(a) 在球面上，$r = 1$，对应数据 $g$。(b) 在 $r = \frac12$ 处，$l = 3$ 和 $l = 15$ 的和几乎重合。
:::

::: check chk:psv-sphere
1. 次数不超过 $3$ 的独立球谐函数有多少个？
2. 在$S$上写出$x_3^2$作为球谐函数的和。
3. 单位球面上的温度为 $x_1 x_2$。求球体内的点 $x$ 处的温度。
4. 为什么@eq:psv-hemisphere中不含具有偶数$l \ge 2$的$P_l$？
:::
