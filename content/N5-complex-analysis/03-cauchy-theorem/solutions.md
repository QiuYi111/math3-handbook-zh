---
title: 答案与解法
---

## 自我检测

::: answer chk:cint-curves
1. 线段是$z(t) = 1 + t(i - 1)$，$0 \le t \le 1$，其中$z'(t) = i - 1$。圆是$z(t) = -1 + 2e^{it}$，$0 \le t \le 2\pi$，其中$z'(t) = 2i e^{it}$。
2. 由$-C(0, 1)$中的变量代换$t \mapsto 2\pi - t$可得。
3. 三边长分别为$3$、$4$和$5$，所以长度为$12$。
:::

::: answer chk:cint-contour-integral
1. 利用$z = t(1 + i)$和$dz = (1 + i) \, dt$，积分等于$(1 + i)^3 \int_0^1 t^2 \, dt = \frac{(1 + i)^3}{3} = \frac{-2 + 2i}{3}$。
2. 在线段$z^2 = 2i t^2$上，实部为$0$，所以$|e^{z^2}| = 1$。长度是$\sqrt2$，界是$\sqrt2$。
3. 由@prop:cint-circle-powers，第一个积分是$0$，第二个是$3 \cdot 2\pi i = 6\pi i$。
:::

::: answer chk:cint-primitives
1. 原函数为$z^3 - z^2$。它在$2i$处的值是$-8i + 4$，在$1$处的值是$0$。所以积分是$4 - 8i$。
2. 是的，$-1/z$是$1/z^2$的原函数。由@ex:cint-no-log，$1/z$没有原函数。
3. 在$F$的定义中，每个点$z$都必须通过$U$中的折线与固定点相连；一个区域具有这一性质，因为它是连通的。
:::

::: answer chk:cint-goursat
1. 点$z_0$位于每一个$T_n$中，点$z \in \partial T_n$也位于其中。一个集合中的任意两点之间的距离不超过其直径。
2. 这个积分无论用哪种方法计算都等于$0$。原函数是$z^3/3$；闭合曲线的起点和终点相同。
3. 所有$T_n$共有的点$z_0$位于$T$中，且$f$在此处必须可微。
:::

::: answer chk:cint-disc
1. 是的，只对每一个实点$c \in (-2, 1)$成立，对其他任何点都不成立。从这样的$c$引出的线段只在$c$处与实轴相交，或者位于$1$左侧的那段实轴上。
2. 两个积分都是$0$。第一个被积函数是整函数。第二个在圆盘$D(3, 2)$上是全纯的，因为$|3 \mp i| = \sqrt{10} > 2$。
3. 这里 $\partial f/\partial \bar z = 2 z \bar z = 2|z|^2$，所以积分是 $2i \int_0^{2\pi} \int_0^1 2r^2 \, r \, dr \, d\theta = 2i \cdot 2\pi \cdot \frac12 = 2\pi i$。
:::

::: answer chk:cint-index
1. 曲线顺时针绕$0$转三圈，所以$n(\gamma, 0) = -3$。
2. 由@ex:cint-index-circle可知，第一个积分是$2\pi i$，因为$\frac12$在圆内。第二个积分是$0$，因为$2$位于无界分支中。
3. 每个角是$\operatorname{Arg}(i) = \frac{\pi}{2}$。总和是$2\pi$，指标是$1$。
:::

::: answer chk:cint-homotopy
1. 映射$H(s, t) = e^{2\pi i s} + 3t$是$\mathbb{C}$中的同伦。没有任何同伦能避开$0$：在$\mathbb{C} \setminus \{0\}$中，$1/z$的积分应相等，但它们是$2\pi i$且$0$。
2. 是的，映射$(r, \theta) \mapsto r e^{i\theta}$将凸矩形$(1, 2) \times (-\pi, \pi)$映射到带孔圆环，且具有连续的逆映射$z \mapsto (|z|, \operatorname{Arg} z)$。
3. 不对。$1/z$沿$C(0, 1)$的积分是$2\pi i \ne 0$，所以@thm:cint-simply-connected在那里不成立。
:::

::: answer chk:cint-general
1. 当$2$时，指标是$|a| < 1$；当$1$时，指标是$1 < |a| < 2$；当$0$时，指标是$|a| > 2$。
2. 对于$0 < \rho_1 < \rho_2 < 1$，闭链$C(0, \rho_2) - C(0, \rho_1)$在$0$处的指标是$1 - 1 = 0$，在每个满足$|a| \ge 1$的$a$处指标都是$0$。因此@thm:cint-general给出相等的积分。
3. 由于$\frac{z}{z^2 - 1} = \frac12 \big( \frac{1}{z - 1} + \frac{1}{z + 1} \big)$，每个小圆给出的积分是$\pi i$，整个积分是$2\pi i$。
:::

## 解法

::: solution exr:cint-compute-integrals
1. $z^2 + 1$的一个原函数是$\frac{z^3}{3} + z$。由于$(2 + i)^3 = 2 + 11i$，第一个积分是$\frac{2 + 11i}{3} + 2 + i = \frac{8 + 14i}{3}$。对于第二个积分，$z = 1 + t(i - 1)$，$\bar z = 1 - t(1 + i)$和$dz = (i - 1) \, dt$。因此，该积分是$(i - 1) \int_0^1 (1 - t(1 + i)) \, dt = (i - 1) \frac{1 - i}{2} = i$。
2. 这个多项式有原函数，因此第一个积分是$0$。第二个是$2\pi i$由@prop:cint-circle-powers得出。
3. 在右边，
$$ \int_{-1}^{1} \frac{i \, dy}{1 + iy} = i \int_{-1}^{1} \frac{1 - iy}{1 + y^2} \, dy = i \int_{-1}^{1} \frac{dy}{1 + y^2} = \frac{\pi i}{2} , $$
奇部的积分是$0$。映射$z \mapsto iz$把每条边映到下一条边，并且$\frac{d(iz)}{iz} = \frac{dz}{z}$。所以每条边贡献$\frac{\pi i}{2}$，整个积分是$2\pi i$。这与正方形关于$0$的指标$1$一致。
:::

::: solution exr:cint-length-estimates
1. 在$|z| = 2$上有$|e^z| = e^{\operatorname{Re} z} \le e^2$和$|z^2 + 1| \ge 4 - 1 = 3$。长度是$4\pi$，所以积分不超过$\frac{4\pi e^2}{3}$。
2. 线段上的每个点都有$\operatorname{Im} z = 1$，所以$|z| \ge 1$且$|z^{-4}| \le 1$。长度是$2$。
3. 对于$R > 2$，我们在$S_R$上有$|z^2 + 4| \ge R^2 - 4$，其长度为$\pi R$。该积分至多为$\frac{\pi R}{R^2 - 4}$，其行为类似于$\frac{\pi}{R}$。
:::

::: solution exr:cint-indices-picture
1. 这里$\gamma(t) = \frac32 \cos t + \frac{i}{2} \sin t$，这是一条逆时针方向的椭圆。因此$n(\gamma, 0) = 1$且$n(\gamma, 2) = 0$，因为$2$在外部。
2. 当$t \in (\frac{2\pi}{3}, \frac{4\pi}{3})$时，因子$1 + 2\cos t$为负，曲线经过一个小内环，内环与实轴交于$0$和$1$。外环与实轴交于$0$和$3$。从$0.5$向右的射线在$1$和$3$两处向上穿过曲线，所以指标为$2$。从$2$向右的射线只在$3$处穿过曲线，所以指标为$1$。从$-1$向左的射线不与曲线相交，所以指标为$0$。
3. 这两个圆不相交，因为$|2 - 0| = 2 > 1 + \frac12$。在$|a| < 1$处的指标是$2$，在$|a - 2| < \frac12$处的指标是$-1$，轨迹以外其他各点的指标都是$0$。
:::

::: solution exr:cint-reverse-join
1. 两条曲线都从$0$到$1 + i$。当$f(z) = z$时，两个积分都是$\frac{(1 + i)^2}{2} = i$。当$\bar z$时，线段$\gamma_1$给出$\int_0^1 t \, dt = \frac12$，而$\gamma_2$与$z = 1 + it$一起给出$\int_0^1 (1 - it) i \, dt = i + \frac12$，所以$\gamma_1 + \gamma_2$给出$1 + i$。沿$-\gamma_3$，有$z = t(1 + i)$和$\int_0^1 t(1 - i)(1 + i) \, dt = 1$。
2. 函数$z$有原函数$z^2/2$，所以它的积分只取决于端点。函数$\bar z$没有原函数。差值$i$是沿闭三角形的积分，等于$2i$乘以它的面积$\frac12$，如@exr:cint-conjugate-area所示。
3. 长度是 $1 + 1 + \sqrt2 = 2 + \sqrt2$。
:::

::: solution exr:cint-conjugate-area
1. 由$z = c + re^{it}$得$\bar z \, dz = (\bar c + re^{-it}) \, ire^{it} \, dt = (i r \bar c e^{it} + ir^2) \, dt$。第一项的积分是$0$，第二项给出$2\pi i r^2$。
2. 函数$f(z) = \bar z$光滑，具有$\partial f/\partial \bar z = 1$。由@eq:cint-green可知，$\oint_\gamma \bar z \, dz = 2i \iint_D 1 \, dx \, dy = 2i \operatorname{Area}(D)$。
3. 三角形的面积是$\frac12$，所以积分是$i$，与@sec:cint-goursat中的结果一致。
:::

::: solution exr:cint-primitive-gauss
1. 原函数是$F(z) = \frac12 e^{z^2}$。积分是$F(-1) - F(1) = \frac12 (e - e) = 0$。
2. 曲线从$\gamma(0) = 0$延伸到$\gamma(1) = 1$，因此积分是$\frac12 (e - 1)$。
3. 函数$e^{z^2}$是整函数，而$\mathbb{C}$是星形的，因此@thm:cint-cauchy-disc给出一个原函数。若$(p e^{z^2})' = e^{z^2}$，则$p' + 2zp = 1$。对于次数为$d$的$p \ne 0$，左边的次数为$d + 1 \ge 1$，而对于$p = 0$，它是$0$。两者均不是常数$1$。
:::

::: solution exr:cint-two-paths
1. 在右半平面上，主对数是原函数，所以右半部分给出$\log i - \log(-i) = \pi i$。左半部分是$e^{it}$，其中$t$从$-\frac{\pi}{2}$变到$-\frac{3\pi}{2}$，所以给出$\int i \, dt = -\pi i$。
2. 设 $L(z) = \log |z| + i\theta$，并满足 $z = |z| e^{i\theta}$ 和 $0 < \theta < 2\pi$。它在沿 $[0, \infty)$ 截去的平面上是全纯的，且满足 $L' = 1/z$ 和 $L(-1) = \pi i$。圆的左半部分位于该平面内。因此，积分值为 $L(i) - L(-i) = \frac{\pi i}{2} - \frac{3\pi i}{2} = -\pi i$。
3. 这个积分是$\int_{-\pi/2}^{5\pi/2} i \, dt = 3\pi i$。如果$\gamma_1$和$\gamma_2$都从$-i$到$i$，那么$\gamma_1 - \gamma_2$是闭链，它的积分等于$2\pi i$乘以它关于$0$的指标。所以所有值都在$\pi i + 2\pi i \mathbb{Z}$中。每个值$\pi i + 2\pi i k$都能取到：在右半部分连接上绕$C(0, 1)$转$k$圈、从$-i$出发的路径，当$k < 0$时反向走。
:::

::: solution exr:cint-index-components
1. 对于$|h| < \delta/2$，其中$\delta$是$a$到$\gamma^*$的距离，
$$ \frac{1}{z - a - h} - \frac{1}{z - a} = \frac{h}{(z - a - h)(z - a)} . $$
除以$2\pi i h$并积分。当$h \to 0$时，被积函数在$\gamma^*$上一致收敛于$(z - a)^{-2}$，因为分母始终大于$\delta^2/2$。对每一序列$h_n \to 0$应用@prop:cint-uniform-limit。
2. 函数$(z - a)^{-2}$在$\mathbb{C} \setminus \{a\}$上有一个原函数$-(z - a)^{-1}$，因此其沿闭合曲线$\gamma$的积分是$0$。
3. 开集$\mathbb{C} \setminus \gamma^*$的一个连通分支是开且连通的，因此是一个区域；在区域上导数为$0$的函数是常数（@thm:hol-zero-derivative）。程序@alg:cint-index把心形线近似为$400$条边的多边形，在$0.5$、$2$和$-1$处分别返回$2$、$1$和$0$。
:::

::: solution exr:cint-exp-series
1. 级数$e^z / z = \sum_{n \ge 0} z^{n - 1}/n!$在圆上一致收敛。只有$n = 0$这一项保留下来，积分是$2\pi i$。
2. 取$z = e^{it}$，则$\frac{e^z}{z} \, dz = i e^{e^{it}} \, dt$，且$e^{e^{it}} = e^{\cos t} (\cos(\sin t) + i \sin(\sin t))$。所以$i \int_0^{2\pi} e^{e^{it}} \, dt = 2\pi i$。$\int_0^{2\pi} e^{e^{it}} \, dt = 2\pi$的实部和虚部给出这两个积分。
3. 现在只有$n = 1$这一项保留下来，所以$\oint \frac{e^z}{z^2} \, dz = 2\pi i$。取$z = e^{it}$时，被积函数是$i e^{\cos t} e^{i(\sin t - t)} \, dt$。所以$\int_0^{2\pi} e^{\cos t} \cos(t - \sin t) \, dt = 2\pi$。
:::

::: solution exr:cint-trapezoid-compute
1. 误差$|T_N| = 2\pi/(2^N - 1)$在$N = 5$、$10$、$20$和$40$时分别约为$0.2027$、$6.142 \cdot 10^{-3}$、$5.992 \cdot 10^{-6}$和$5.715 \cdot 10^{-12}$。程序给出的这些值在接近$10^{-16}$的尺度上是准确的，只差舍入误差。
2. 和是$\frac{1}{N} \sum_k e^{z_k} z_k^{-k}$，$\omega$的幂次之和保留$N$整除$m - k$时的那些项$z^m/m!$。所以$\frac{1}{2\pi i} T_N = \sum_{j \ge 0} \frac{1}{(k + jN)!}$，误差至多约为$1/32! \approx 3.8 \cdot 10^{-36}$。程序给出的$1/k!$准确到末位。
3. 现在$a_m = -1.1^{-m - 1}$，而@eq:cint-trapezoid-error给出误差$2\pi/(1.1^N - 1)$，在$10.3$、$3.94$、$1.10$和$0.142$时分别约为这些值。比值$q = r/\rho = 1/1.1$接近$1$，因为极点$1.1$离圆周很近。
:::

::: solution exr:cint-lean
只要把指数写成整数，这两个引理就给出这两个结论。

```lean
import Mathlib

open Complex

example (c : ℂ) : (∮ z in C(c, 1), (z - c)⁻¹) = 2 * Real.pi * I :=
  circleIntegral.integral_sub_center_inv c one_ne_zero

example (c : ℂ) (R : ℝ) : (∮ z in C(c, R), (z - c) ^ (2 : ℤ)) = 0 :=
  circleIntegral.integral_sub_zpow_of_ne (by norm_num) c c R
```

第一个引理需要$R \ne 0$，如@prop:cint-circle-powers所示，因为半径为$0$的圆给出$0$。第二个引理对每个中心$w$和每个$R$都成立。对$n \ne -1$，当函数在圆上有原函数时，其值为$0$。Mathlib 把不可积函数的积分定义为$0$，因此当$w$位于圆上时不需要假设。
:::

::: solution exr:cint-goursat-rectangle
1. 四个边界共同沿$\partial Q$走一次，沿每段内边走两次且方向相反。这些积分相互抵消。
2. 设$d$为对角线，$\ell$为$Q$的周长。四个部分之一$Q_1$满足$|\oint_{\partial Q_1} f| \ge \frac14 |\oint_{\partial Q} f|$。重复这一过程，得到一列嵌套的矩形$Q_n$，其对角线为$d/2^n$，周长为$\ell/2^n$，并且满足$|\oint_{\partial Q} f| \le 4^n |\oint_{\partial Q_n} f|$。它们的公共点$z_0$在$U$内。把$f(z) = f(z_0) + f'(z_0)(z - z_0) + \eta(z)(z - z_0)$写成$\eta(z) \to 0$的形式。线性部分有原函数，因此$|\oint_{\partial Q_n} f| \le \max_{Q_n} |\eta| \cdot \frac{d}{2^n} \cdot \frac{\ell}{2^n}$。所以$|\oint_{\partial Q} f| \le d \ell \max_{Q_n} |\eta| \to 0$。$Q$的对角线和周长分别代替了$T$的直径和周长。
3. 在$U$中的圆盘上，@exr:cint-primitive-rectangles给出一个原函数，因此沿$\partial T$的积分对圆盘内的每个三角形都是$0$。对于一个三角形$T \subseteq U$，圆盘集合$U$覆盖了紧集$T$。令$\lambda$为该覆盖的一个勒贝格数（@thm:cpt-lebesgue-number）。将$T$进行中点划分，直到每个小三角形的直径小于$\lambda$。每个小三角形都包含在一个圆盘内，且边界积分之和为$\oint_{\partial T} f$，如@eq:cint-four-triangles所示。
:::

::: solution exr:cint-primitive-rectangles
1. 角$w = \operatorname{Re} z + i \operatorname{Im} c$有$|w - c| = |\operatorname{Re}(z - c)| \le |z - c|$。两个线段上的每个点到$c$的距离最多为$|z - c| < R$。所以$\sigma_z$在$D$内。
2. 当$h$为实数时，路径$\sigma_{z + h}$和$\sigma_z$与线段$[z, z + h]$一起围成一个边与坐标轴平行的矩形，其宽度可能为$0$。它的边界积分是$0$，所以$F(z + h) - F(z) = \int_{[z, z + h]} f$。当$h$为虚数时，$\sigma_{z + h}$就是先沿$\sigma_z$、再沿$[z, z + h]$。
3. 如同@lem:cint-derivative-integral，$\int_{[z, z + h]} f = h f(z) + o(|h|)$。因此$\partial F/\partial x = f$，且结合$h = ik$，得$\partial F/\partial y = i f$。两个偏导数都连续，且$\partial F/\partial y = i \, \partial F/\partial x$。所以$F$是全纯函数，依据@thm:hol-cr-sufficient，具有$F' = \partial F/\partial x = f$。
:::

::: solution exr:cint-close-curves
1. 最大值存在且小于 $\delta$，所以 $\eta > 0$。两条曲线都是一致连续的，因此得到 $n$。令 $t_j = \frac{j}{n}$。对于 $s \in [t_j, t_{j + 1}]$，$|\gamma_0(s) - \gamma_0(t_j)| < \eta/2$ 和
$$ |\gamma_1(s) - \gamma_0(t_j)| \le |\gamma_1(s) - \gamma_1(t_j)| + |\gamma_1(t_j) - \gamma_0(t_j)| < \frac{\eta}{2} + \delta - \eta < \delta . $$
2. 设$F_j$是$f$在$D_j = D(\gamma_0(t_j), \delta)$上的原函数，并设$\sigma_j = [\gamma_0(t_j), \gamma_1(t_j)]$。线段$\sigma_j$落在$D_j$和$D_{j - 1}$中；这两个集都是凸的，并且都包含它的两个端点。由@thm:cint-primitive-integral，$f$沿$\gamma_0$在$[t_j, t_{j + 1}]$上的积分，加上沿$\sigma_{j + 1}$的积分，加上沿$\gamma_1$反向在$[t_j, t_{j + 1}]$上的积分，再加上沿$\sigma_j$反向的积分，等于$0$。对$j$求和。各线段$\sigma_j$相互抵消，因为对闭曲线有$\sigma_n = \sigma_0$。所以$\oint_{\gamma_0} f - \oint_{\gamma_1} f = 0$。
3. 取$U = \mathbb{C} \setminus \{a\}$和$f(z) = 1/(z - a)$。则对所有$s$有$D(\gamma_0(s), \delta) \subseteq U$。对于经过点$\gamma_0(t_j)$的多边形，且在每段$[t_j, t_{j + 1}]$上线性参数化，$\gamma_0$的均匀连续性在$N$足够大时给出$|\gamma_0(s) - P(s)| < \delta$。
:::

::: solution exr:cint-square-root
1. 由@cor:cint-log-simply-connected可知，存在$g$与$e^g = f$，且$h = e^{g/2}$具有$h^2 = f$。则$-h$是第二个平方根。若$h_1^2 = h_2^2 = f$，商$h_1/h_2$在$\{1, -1\}$内连续，因此在区域$U$上由@prop:mcon-constant可知其为常数。
2. 若$1 - 1/z^2 = -s$与$s \ge 0$成立，则$z^2 = 1/(1 + s) \in (0, 1]$且$z \in [-1, 1]$。因此对于$z \notin [-1, 1]$，值$1 - 1/z^2$位于割平面内，其中主平方根是全纯的。函数$h(z) = z \sqrt{1 - 1/z^2}$在此区域内是全纯的，且$h(z)^2 = z^2 - 1$。所以@cor:cint-log-simply-connected给出了一个充分条件，而非必要条件。
3. 由$h^2 = z$得$2 h h' = 1$，所以$h$无零点且$h'/h = \frac{1}{2z}$。因此$\oint_{C(0, 1)} \frac{h'}{h} \, dz = \pi i$。结合$w = h(z)$，同一积分变为$\oint_{h \circ C(0, 1)} \frac{dw}{w}$，它等于$2\pi i$乘以一个整数（由@thm:cint-index-integer得出）。值$\pi i$不符合这种形式。
:::

::: solution exr:cint-fresnel
1. 在弧段$z = Re^{i\theta}$上，有$|e^{-z^2}| = e^{-R^2 \cos 2\theta}$。函数$\cos 2\theta$在$[0, \frac{\pi}{4}]$上是凹的，因此其图像位于弦$1 - \frac{4\theta}{\pi}$之上。所以沿弧段的积分至多为
$$ R \int_0^{\pi/4} e^{-R^2 (1 - 4\theta/\pi)} \, d\theta = \frac{\pi}{4R} \big( 1 - e^{-R^2} \big) \to 0 . $$
长度估计在这里只给出上界$\frac{\pi R}{4}$，因为当$\theta = \frac{\pi}{4}$时$\cos 2\theta = 0$。
2. 在射线$z = t e^{i\pi/4}$上，有$z^2 = it^2$和$dz = e^{i\pi/4} \, dt$。由@thm:cint-cauchy-disc，得$\int_0^R e^{-x^2} \, dx + \int_{\text{arc}} e^{-z^2} \, dz - e^{i\pi/4} \int_0^R e^{-it^2} \, dt = 0$。当$R \to \infty$时，由@thm:gaussian-integral得$e^{i\pi/4} \int_0^\infty e^{-it^2} \, dt = \frac{\sqrt{\pi}}{2}$。
3. 由于$e^{-i\pi/4} = \frac{1 - i}{\sqrt2}$和$e^{-it^2} = \cos t^2 - i \sin t^2$，实部与虚部分别得到$\int_0^\infty \cos t^2 \, dt = \int_0^\infty \sin t^2 \, dt = \frac{\sqrt{\pi}}{2\sqrt2}$。
:::

::: solution exr:cint-dixon
1. 对角线外的$g$是连续的。在点$(w_0, w_0)$附近，取一个以$w_0$为中心的圆盘$D \subseteq U$。对于$z, w \in D$，函数$f$是$f'$的一个原函数，因此$f(z) - f(w) = \int_{[w, z]} f'$，且
$$ g(z, w) = \int_0^1 f'(w + s(z - w)) \, ds , $$
同样适用于$z = w$。由于$f'$是连续的，因此在$(z, w)$中也是连续的。
2. 对$w \in U \cap V$，有$h(w) = \oint_\Gamma \frac{f(z)}{z - w} \, dz - 2\pi i \, n(\Gamma, w) f(w)$，最后一项是$0$。不在$U$内的点不在$\Gamma^*$上，其指标为$0$，因此它在$V$中。集合$V$由@thm:cint-index-integer可知是开集。
3. 在$U$上，$h$连续，它沿每个三角形边界的积分是$0$，这由 Fubini 定理和对$g(\cdot, w)$的 Goursat 定理得出。由第 4 章的 Morera 定理，它是全纯的。在$V$上，它是 Cauchy 型积分，由第 4 章可知它是全纯的。集合$V$包含所有满足$|w|$较大的$w$，且在这些点上$|h(w)| \le L(\Gamma) \max |f| / \operatorname{dist}(w, \Gamma^*) \to 0$。所以$h$是有界的整函数，极限为$0$，由 Liouville 定理得$h = 0$。对$w \in U \setminus \Gamma^*$，这就是积分公式。把它应用于$F(z) = (z - w) f(z)$，得到$0 = n(\Gamma, w) F(w) = \frac{1}{2\pi i} \oint_\Gamma f(z) \, dz$。
:::

::: solution exr:cint-pringsheim
1. 称一个正方形为“好”的，如果它有这样的剖分。如果一个正方形的四个四等分部分都是“好”的，那么这个正方形也是“好”的。假设$Q$不是“好”的。那么其中一个四等分部分不是“好”的，重复这一过程就得到嵌套的正方形$Q_n$，它们都不是“好”的，且有公共点$z_0 \in U$。由于$f$在$z_0$处可微，存在$r > 0$，使得$|f(z) - f(z_0) - f'(z_0)(z - z_0)| < \varepsilon |z - z_0|$对$|z - z_0| < r$成立。对于足够大的$n$，$Q_n \subseteq D(z_0, r)$，且以点$z_0$为顶点时，$Q_n$本身就是它的一个好剖分，这就产生矛盾。
2. $Q_j$的边界积分相加得$\oint_{\partial Q} f$，因为内边被两次沿相反方向遍历。在$Q_j$上，减去一个具有原函数的线性函数$f(z_j) + f'(z_j)(z - z_j)$。其余部分在$\partial Q_j$上至多为$\varepsilon \operatorname{diam}(Q_j)$，因此$|\oint_{\partial Q_j} f| \le 4\varepsilon \sqrt2 \, s_j^2$成立。总和至多为$4\sqrt2 \, \varepsilon \operatorname{Area}(Q)$，而$\varepsilon$是任意的。
3. 三角形证明在每一步都选取积分最大的部分，因此只沿一条嵌套序列进行，不需要对$T$作有限覆盖。顶点为$c$的三角形正是@cor:cint-primitive-star在星形集上所需要的。矩形只能借助与坐标轴平行的路径得到原函数，如@exr:cint-primitive-rectangles所示；这在圆盘上可行，但并非对每个星形集都可行。
:::
