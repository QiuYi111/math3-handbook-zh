---
title: 答案与解法
---

## 自我检测

::: answer chk:hodg-examples
1. 所有角都变成一个顶点$q$，因为长度为$1$的边别处都不被切割。每个$3$个正方形有$4$条边，成对粘合，因此共有$6$条边。然后$\chi = 1 - 6 + 3 = -2$和$g = 2$。
2. $2g - 2 = 2$的形式$dz$在$q$处没有零点，而在$q$处有一个阶数为$2$的零点。
3. $J(\varphi) = \int_{-1}^1 x^2 / 4 \, dx = 1/6$. 对于 $\varepsilon = 0.1$ 的界限是 $0.1 / (2 \arctan 10) \approx 0.034$。
:::

::: answer chk:hodg-harmonic
1. 由@eq:hodg-harmonic-chart：因为$P_y = Q_x = 0$和$P_x = 1 = - Q_y$，所以$x \, dx - y \, dy$是调和的。形式$x \, dy$不是闭的。形式$y \, dx + x \, dy = d(xy)$是调和的。
2. $dx = \frac{1}{2} dz + \overline{\frac{1}{2} dz}$，所以 $\alpha = \beta = \frac{1}{2} dz$。
3. 在极坐标中 $\omega = dr/r$ 和 $\star \omega = d\theta$。所以 $\omega^{1, 0} = \frac{1}{2} (dr/r + i \, d\theta) = \frac{1}{2} \, dz/z$。
:::

::: answer chk:hodg-l2
1. $f \, dz$的范数平方是$2 \int |f|^2 \, dA$。对$dx$和$dz/z$它是无穷大。对$dz/z^2$它是$4 \pi \int_1^\infty r^{-3} \, dr = 2 \pi$。对$e^{-|z|^2} dz$它也是有限的。
2. $E$中的部分是$\cos 2 \pi x \, dx = d(\sin(2 \pi x) / 2 \pi)$。$E^\star$中的部分是$\cos 2 \pi y \, dx = \star dg$，其中$g = - \sin(2 \pi y) / 2 \pi$。调和部分是$dx$。
3. 子空间包含中点$\frac{1}{2} (k_n + k_m)$和点$k + c k'$。闭性给出$k \in K$对极限成立。
:::

::: answer chk:hodg-weyl
1. 于是只能推出$\partial_u P_\varepsilon + \partial_v Q_\varepsilon = 0$。平均值不一定是调和的，$\xi$也不一定是光滑的。
2. 中值定理是关于圆的。重量必须在每个关于$w$的圆上保持不变，才能得到@eq:hodg-reproduce。
3. $u(0) = \int_0^\infty s \log s \; \kappa(s) \, ds$。当$0 < s < 1$时，因子$\log s$为负，所以$u(0) < 0$。
:::

::: answer chk:hodg-decomposition
1. $\cos 2 \pi x \, dx$是恰当的，因此$h = dx + 2 \, dy$，其范数为$\sqrt{5}$。
2. 在$\mathbb{D}$上每个闭形式都是恰当的，所以只有一个类。它包含调和微分形式$0$和$dz$。对$\mathbb{P}^1$，三部分在$g = 0$时都成立，且其中的所有空间都是$0$。
3. 一个立方体有$8$个顶点、$12$条边和$6$个正方形，所以维数是$12 - 7 - 5 = 0$。
:::

::: answer chk:hodg-singularities
1. 在$p$附近，形式$\theta$具有类型$(1, 0)$，所以在那里$i \star \theta = \theta$且$\eta = 0$。
2. $d(z^{-2}) = - 2 \, dz/z^3$。倍数$- \frac{1}{2} \sigma$的主部为$dz/z^3$。
3. $\frac{dz}{z} + \frac{dz}{z - 1}$。用$w = 1/z$时，它是$- \frac{dw}{w} - \frac{dw}{w (1 - w)}$，在$w = 0$处的留数为$-2$。
:::

::: answer chk:hodg-functions
1. $V$的基是$1$、$\wp$、$\wp'$。从$V$中减去$\wp'$和$\wp$的倍数，消去阶为$3$和$2$的极点。剩下的部分在一点处的极点阶数至多为$1$，所以它是常数。维数为$3 = 3 + 1 - 1$，在@eq:hodg-riemann-inequality中取等号。
2. $x^2$有$4$阶极点，$y$有$5$阶极点。所以$x^2/y$在$\infty$处有一阶零点。
3. $|\nabla u|^2 = |n z^{n-1}|^2$，所以$E(u) = 2 \pi n^2 \int_0^1 r^{2n - 1} \, dr = \pi n$。
:::

## 练习题

::: solution exr:hodg-torus-forms
1. 系数是常数，所以$d(dx) = d(dy) = 0$。另外$\star dx = dy$和$\star dy = - dx$是闭的。
2. 由$dx = \frac{1}{2} (dz + d\bar z)$和$dy = \frac{1}{2i} (dz - d\bar z)$得$\omega^{1, 0} = \frac{1}{2} (a - ib) \, dz$和$\omega^{0, 1} = \frac{1}{2} (a + ib) \, d\bar z$。范数平方是$\int (|a|^2 + |b|^2) \, dA = (|a|^2 + |b|^2) A$。
:::

::: solution exr:hodg-star-harmonic
1. $d(\star \omega) = 0$成立，因为$\omega$是调和的，且$d \star (\star \omega) = - d\omega = 0$。
2. 由@eq:hodg-parts-star，$\star \omega = - i \omega$意味着$\omega^{0, 1} = \frac{1}{2} (\omega - i \star \omega) = 0$，即@prop:hodg-harmonic-split中的$\bar\beta = 0$。
:::

::: solution exr:hodg-exact-coexact
1. 如同@eq:hodg-by-parts，有$df \wedge \star \overline{\star dg} = - df \wedge d\bar g = - d(f \, d\bar g)$。由斯托克斯定理，它在紧致曲面上的积分为$0$。
2. $\star dy = - dx$，所以内积是 $- \| dx \|^2 = - \pi$。函数 $x$ 和 $y$ 在 $\mathbb{D}$ 中没有紧支集，因此 $dx$ 和 $\star dy$ 不必属于 $E$ 和 $E^\star$。
:::

::: solution exr:hodg-l-cover
1. 对于$dz = dx + i \, dy$，被积函数是$1 + 1 = 2$，所以$\| dz \|^2$是面积的两倍，$2 (1 + a + b)$。
2. 所有粘合平移都是按$1$、$1 + a$、$i$或$i (1 + b)$进行的，这些数都在格点中。因此映射定义良好，并且在坐标图$z$中全纯。在$q$处它是$w \mapsto w^3$。环面上的一般点在其他情形下，在$P$的每个$1 + a + b$个单位正方形中各有一个原像，所以次数是$1 + a + b$。唯一的分歧点是$q$，分歧指数为$e_q = 3$，因为其余地方的坐标图是$z$。公式为$2 = (1 + a + b) \cdot 0 + 2$。
3. 函数$\wp \circ f$对应于格点$\mathbb{Z} + i \mathbb{Z}$。
:::

::: solution exr:hodg-split
1. $\alpha = 2 \omega^{1, 0}$由@prop:hodg-harmonic-split是全纯的。因为$\omega$和$\star \omega$是实数，所以$\operatorname{Re} \alpha = \omega$。如果$\operatorname{Re} \alpha' = \omega$也是实数，那么$\gamma = \alpha - \alpha'$满足$\gamma = - \bar\gamma$，这是同时具有两种类型的形式，因此$\gamma = 0$。
2. $\alpha = du + i \star du = f \, dz$在$f$上是全纯的。在圆盘$f$上存在原函数$F$。那么$d \operatorname{Re} F = \operatorname{Re} \alpha = du$，而$F$加上一个实常数具有实部$u$。
:::

::: solution exr:hodg-parallelogram
1. $\| u \pm v \|^2 = \| u \|^2 \pm 2 \operatorname{Re} \langle u, v \rangle + \| v \|^2$。将两式相加。
2. 对$u = (1, 0)$和$v = (0, 1)$，左边是$1 + 1 = 2$，右边是$4$。从$(0, 1)$到$(t, 0)$的距离是$\max(|t|, 1)$。对所有$|t| \le 1$它都是$1$。
:::

::: solution exr:hodg-sphere
$\mathbb{P}^1$是单连通的，所以闭形式$\omega$的周期只有零和$\omega = df$。于是$d \star df = 0$，所以由@lem:hodg-harmonic-constant，$f$是调和且为常数，且$\omega = 0$。每个$\alpha \in \Omega(\mathbb{P}^1)$由@prop:hodg-harmonic-split是调和的，所以它是$0$。
:::

::: solution exr:hodg-zero-periods
第二部分包含第一部分。形式$\omega = \operatorname{Re} \alpha$是调和的，它的周期是$\alpha$周期的实部。所以$\omega = dF$且$F$光滑时，$F$是调和的，由@lem:hodg-harmonic-constant，$F$是常数。所以$\operatorname{Re} \alpha = 0$。由@exr:hodg-split中的唯一性，$\alpha = 0$。
:::

::: solution exr:hodg-torus-parts
设$\theta = 2 \pi (x + y)$、$f = \frac{1}{4 \pi} \sin \theta$和$g = - f$。则$df = \frac{1}{2} \cos \theta \, (dx + dy)$，且$\star dg = - \frac{1}{2} \cos \theta \, (dy - dx) = \frac{1}{2} \cos \theta \, (dx - dy)$。总和为$\cos \theta \, dx = \omega$，所以$h = 0$。$\cos^2 \theta$的平均数是$\frac{1}{2}$，所以$\| \omega \|^2 = \frac{1}{2}$和$\| df \|^2 = \| \star dg \|^2 = \frac{1}{4} \cdot 2 \cdot \frac{1}{2} = \frac{1}{4}$。
:::

::: solution exr:hodg-disc
1. $\langle z^n \, dz, z^m \, dz \rangle = 2 \int_{\mathbb{D}} z^n \bar z^m \, dA = 2 \int_0^1 r^{n + m + 1} \, dr \int_0^{2 \pi} e^{i (n - m) \theta} \, d\theta$。当$n \ne m$时这是$0$，当$n = m$时这是$4 \pi / (2n + 2)$。正交的非零元素线性无关。
2. 设 $\omega = f \, dz + \overline{h \, dz} \in \mathcal{H}(\mathbb{C})$。两种类型在每一点上正交，因此 $2 \int |f|^2 \, dA \le \| \omega \|^2$。值 $f(w)$是 $f$在以 $w$为中心、半径为 $R$的圆盘 $D$上的平均值。由柯西-施瓦茨不等式得 $|f(w)|^2 \le \frac{1}{\pi R^2} \int_D |f|^2 \, dA \le \| \omega \|^2 / (2 \pi R^2)$。设 $R \to \infty$。所以 $f = 0$，同样地有 $h = 0$。
:::

::: solution exr:hodg-convex
1. 在证明@thm:hodg-projection时，第一部分仅使用了$C$非空、闭合且包含中点$\frac{1}{2} (k_n + k_m)$这一事实。
2. 对$c \in C$和$0 < t \le 1$，点$k + t (c - k)$在$C$中。所以$\| x - k \|^2 \le \| x - k \|^2 - 2t \operatorname{Re} \langle x - k, c - k \rangle + t^2 \| c - k \|^2$。除以$t$，令$t \to 0$。反之，如果$k$具有该性质，那么$\| x - c \|^2 = \| x - k \|^2 - 2 \operatorname{Re} \langle x - k, c - k \rangle + \| c - k \|^2 \ge \| x - k \|^2$。所以$k$是最近点。
3. 子空间$K$是凸的且非空。对$k' \in K$，取$c = k + s k'$，其中标量$s$任意。则对所有$s$有$\operatorname{Re} (\bar s \langle x - k, k' \rangle) \le 0$。取$s = \langle x - k, k' \rangle$可得$\langle x - k, k' \rangle = 0$。反之，$x - k \in K^\perp$给出第2部分的性质。
:::

::: solution exr:hodg-weyl-functions
设$u_\varepsilon(w) = \langle \xi, \rho_\varepsilon(z - w) \rangle$，其中$w$在圆盘$|w| < R - \varepsilon$内，而闭圆盘$|w| \le R$位于$U$内。支撑在一个紧集内的一致收敛给出范数收敛，所以第4.4节的两条规则成立。在$w$处的两阶导数等于在$z$处的两阶导数，所以$\Delta u_\varepsilon(w) = \langle \xi, \Delta \rho_\varepsilon(z - w) \rangle = 0$。因此$u_\varepsilon$是调和的。如同@thm:hodg-weyl的第2步，在两者都有定义时$u_\varepsilon = u_\delta$，从而在$|w| < R$上得到调和函数$u$。如同第3步，对支撑在圆盘内的$\varphi$有$\int u \bar\varphi \, dA = \langle \xi, \varphi_\varepsilon \rangle \to \langle \xi, \varphi \rangle$。如果$u$和$u'$来自两个圆盘，那么对所有支撑在重叠区域内的$\varphi$有$\int (u - u') \bar\varphi \, dA = 0$，所以在那里$u = u'$。用单位分解，对所有的$\varphi \in C^\infty_c(U)$得到结论。
:::

::: solution exr:hodg-real-dimension
1. 设$\omega$是实闭形式，其类中有调和微分形式$h$。则$\omega - \bar h$是恰当的，且$\bar h$是调和的，所以$\bar h = h$。因此实调和微分形式同构于$H^1(X)$，实维数为$2g$。由@exr:hodg-split，从它们到$\Omega(X)$的实线性映射$\omega \mapsto \omega + i \star \omega$是单射，其逆为$\operatorname{Re}$。$\alpha \in \Omega(X)$的实部是调和的，所以该映射是满射。因此$\dim_{\mathbb{R}} \Omega(X) = 2g$。
2. 映射$\Omega(X) \to \mathbb{R}^{2g}$将$\alpha$映射到数$\operatorname{Re} \int_{c_j} \alpha$，在$\mathbb{R}$上是线性的。它由@exr:hodg-zero-periods可知是单射的。两边的维数均为$2g$，因此它是双射的。
:::

::: solution exr:hodg-genus-zero
1. 设$\sigma$为在$p$和$n = 1$时@thm:hodg-singularities的微分，设$\sigma - d(1/z) = dG$，其中$G$在$p$附近的圆盘上全纯。取截断函数$\chi$，其支集在该圆盘内，且在$p$附近$\chi = 1$。形式$\tilde\sigma = \sigma - d(\chi \cdot (1/z + G))$在$p$附近为$0$，所以它在$X$上光滑且闭合。由$H^1(X; \mathbb{C}) = 0$得$\tilde\sigma = dS$。于是$f = S + \chi \cdot (1/z + G)$在$p$之外有$df = \sigma$。因此$f$在那里全纯，且在$p$附近它等于$1/z$加上一个全纯函数。
2. 这是@cor:brc-simple-pole。
:::

::: solution exr:hodg-weyl1940
1. 恒等式$\nabla \cdot (v \times \nabla f) = \nabla f \cdot (\nabla \times v)$与散度定理给出$\langle \nabla f, \nabla \times v \rangle = 0$。因此$E \perp S$，和$E \oplus S$如第4.3节所述是闭合的，且由@thm:hodg-projection知$H = (E \oplus S)^\perp$存在。
2. 设$\xi \in H$，设$\rho_\varepsilon$为定义在$\mathbb{R}^3$上的径向权函数，如第4.4节所述，设$e_1, e_2, e_3$为标准基底。令$F_j(w) = \langle \xi, \rho_\varepsilon(z - w) \, e_j \rangle$和$F = (F_1, F_2, F_3)$。由$f = \rho_\varepsilon(z - w)$可得$0 = \langle \xi, \nabla f \rangle = - (\nabla \cdot F)(w)$。场$v = f e_j$的旋度为$\nabla f \times e_j$，而$\langle \xi, \nabla f \times e_j \rangle = 0$对$j = 1, 2, 3$求导得到$\nabla \times F = 0$。因此$\Delta F = \nabla (\nabla \cdot F) - \nabla \times (\nabla \times F) = 0$，且每一个$F_j$都是调和的。由球面上的平均值定理可知，@thm:hodg-weyl证明中的第2至第4步对球体而言仍然成立。
3. 场$h \in H$的分量$h_j$在$\mathbb{R}^3$上调和，且$\int |h_j|^2 \le \| h \|^2$。在半径为$R$的球$B$上取平均，结合柯西-施瓦茨不等式，得$|h_j(w)|^2 \le \| h \|^2 / \operatorname{vol}(B) \to 0$。
:::

::: solution exr:hodg-hilbert1900
1. 设$\delta^2$为下确界，记$\| f' \|^2$为能量。函数$\frac{1}{2} (f_n + f_m)$是可容许的，因此$\| f_n' + f_m' \|^2 \ge 4 \delta^2$；由@eq:hodg-parallelogram得$\| f_n' - f_m' \|^2 \le 2 \| f_n' \|^2 + 2 \| f_m' \|^2 - 4 \delta^2 \to 0$。由于$f_n - f_m$在$0$处为$0$，由柯西-施瓦茨不等式得$|f_n(x) - f_m(x)| \le \int_0^1 |f_n' - f_m'| \le \| f_n' - f_m' \|$。所以该序列一致收敛。对$\ell(x) = a + (b - a) x$和可容许的$f$，有$\int_0^1 \ell' (f' - \ell') \, dx = 0$，因此$\| f' \|^2 = \| \ell' \|^2 + \| f' - \ell' \|^2$。下确界为$(b - a)^2$，且$f_n \to \ell$。
2. 当$x > 0$时，$\varphi_\varepsilon(x) \to 1$；当$x < 0$时，它趋于$0$；且$\varphi_\varepsilon(0) = \frac{1}{2}$。极限不连续，所以收敛不一致。
3. 当$\varepsilon < |z| < 1$时，$|\nabla u_\varepsilon| = 1 / (r \log(1/\varepsilon))$，且当$|z| \le \varepsilon$时$u_\varepsilon = 1$。能量为$\frac{2 \pi}{\log(1/\varepsilon)^2} \int_\varepsilon^1 \frac{dr}{r} = \frac{2 \pi}{\log(1/\varepsilon)} \to 0$。能量为$0$的函数是常数，这与圆上的$u = 0$以及$u(0) = 1$矛盾。
:::

::: solution exr:hodg-compute-dirichlet
1. 这些误差是$1.06 \cdot 10^{-3}$、$2.76 \cdot 10^{-4}$、$7.07 \cdot 10^{-5}$和$1.77 \cdot 10^{-5}$，在大约$45$、$184$、$712$和$2711$次扫掠之后。
2. 误差大约缩小为原来的 1/$4$。步长减半，平均方程的误差在步长上是四阶的，累加起来是二阶误差。扫掠次数大约增加到原来的$4$倍。
3. 取步长$s$时，$x^2 - y^2$在四个邻点上的平均值为$\frac{1}{4} (4x^2 + 2s^2 - 4y^2 - 2s^2) = x^2 - y^2$。因此这个函数解此离散问题。解是唯一的，因为两个解之差的最大值和最小值都在边界上取得。
:::

::: solution exr:hodg-lean-projection
完备空间的闭子空间是完备的，于是 Mathlib 找到到$K$上的正交投影。

```lean
import Mathlib.Analysis.InnerProductSpace.Projection.Submodule

example {V : Type*} [NormedAddCommGroup V] [InnerProductSpace ℝ V] [CompleteSpace V]
    (K : Submodule ℝ V) (hK : IsClosed (K : Set V)) : K ⊔ Kᗮ = ⊤ := by
  have : CompleteSpace K := hK.completeSpace_coe
  exact Submodule.sup_orthogonal_of_hasOrthogonalProjection
```
:::
