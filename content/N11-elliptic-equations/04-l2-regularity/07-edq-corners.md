---
title: 角点与凸域
---

## 角落处的函数

@thm:edq-boundary要求边界属于$C^2$类。多边形有顶点。对$0 < \omega \le 2\pi$，令
$$ S_\omega = \{ (r \cos \theta, r \sin \theta) : 0 < r < 1, \ 0 < \theta < \omega \} $$
为角度是$\omega$的*扇形*，并令
$$ s(r, \theta) = r^\alpha \sin(\alpha \theta) , \qquad \alpha = \frac{\pi}{\omega} . $$ {#eq:edq-corner}

::: proposition prop:edq-corner (角函数)
1. 函数$s$在$S_\omega$内调和，在闭区域上连续，并且在两条边$\theta = 0$和$\theta = \omega$上等于$0$。对每个$\omega$，都有$\int_{S_\omega} |\nabla s|^2 \, dx = \frac\pi2$。
2. 当$0 < \varepsilon < 1$且$\omega \ne \pi$时
$$ \int_{S_\omega \cap \{ r > \varepsilon \}} |D^2 s|^2 \, dx = \omega \alpha^2 (1 - \alpha) \big( \varepsilon^{-2(1 - \alpha)} - 1 \big) . $$ {#eq:edq-corner-second}
所以，$s \in H^2(S_\omega)$当且仅当$\omega \le \pi$。
3. 设$\eta$是$r$的光滑函数，满足当$r \le \frac13$时$\eta = 1$，当$r \ge \frac23$时$\eta = 0$。则$u = \eta s$属于$H_0^1(S_\omega)$。它是$-\Delta u = f$的弱解，其中$f$是一个各阶导数都有界、且在角点附近等于$0$的函数。当$\omega > \pi$时，这个$u$不属于$H^2(S_\omega)$。
:::

::: proof
*第一部分。* 令$z = x_1 + i x_2 = r e^{i\theta}$，函数$s$是全纯函数$F(z) = z^\alpha$的虚部。所以它是调和的。在$\theta = \omega$上它等于$0$，因为$\alpha \omega = \pi$。由柯西-黎曼方程，$|\nabla s| = |F'| = \alpha r^{\alpha - 1}$。所以能量是$\omega \int_0^1 \alpha^2 r^{2\alpha - 2} \, r \, dr = \frac{\omega \alpha}{2} = \frac\pi2$。

*第二部分.* 二阶导数$\partial_{11} s$、$\partial_{12} s$和$\partial_{22} s$分别是$\operatorname{Im} F''$、$\operatorname{Re} F''$和$-\operatorname{Im} F''$。所以
$$ |D^2 s|^2 = 2 |F''|^2 = 2 \alpha^2 (1 - \alpha)^2 r^{2\alpha - 4} . $$
对$\varepsilon < r < 1$积分得到@eq:edq-corner-second。对于$\varepsilon \to 0$，当$\alpha > 1$时有界，当$\alpha < 1$时趋于$\infty$。对于$\omega = \pi$，有$s = x_2$。

*第三部分.* 函数 $u$ 属于 $H^1(S_\omega)$，在闭区域上连续，在边界上$0$。因此由@prop:esb-zero-boundary得$u \in H_0^1(S_\omega)$。由于$\Delta s = 0$，我们得到
$$ f = -\Delta(\eta s) = -\big( \eta'' + \tfrac1r \eta' \big) s - 2 \eta' \, \partial_r s , $$
并且当$r < \frac13$时，这等于$0$。在角点附近，$u = s$。
:::

函数$s$称为**角点奇异性**（@fig:edq-corner）。该命题对每个有$\omega > \pi$角的多边形给出反例：在这个角点处放置$u = \eta s$，缩放使其合适，其余部分取$u = 0$。右端尽可能光滑，而解不在$H^2$中。对$f$的任何假设都无济于事，除非这些条件能从解中消除$s$。

::: figure fig:edq-corner {fig=n11-edq-corner width=0.95}
角函数。(a) 角度为$\frac{3\pi}{2}$的角点处$s = r^{2/3} \sin \frac{2\theta}{3}$的等值线。它们挤在角点附近。(b) 四个角度下梯度的大小$\alpha r^{\alpha - 1}$。当$\omega > \pi$时它无界；当$\omega < \pi$时它在角点处为$0$。
:::

::: example ex:edq-l-shape (L形区域与裂口)
在 L 形区域的内角处，$\omega = \frac{3\pi}{2}$，所以$\alpha = \frac23$，$|\nabla s| = \frac23 r^{-1/3}$。在弹性体中，这样的梯度就是应力，所以机器零件的内角要做成圆角。

最坏的角度是$\omega = 2\pi$。然后$U$是一个没有半径的圆盘，而$s = r^{1/2} \sin \frac\theta2$的梯度大小为$\frac12 r^{-1/2}$。这是裂纹尖端应力的规律。狭缝圆盘不是利普希茨域，但弱解在那里也存在，因为@thm:ewk-existence只要求是一个有界的开集。
:::

可以不通过解的公式来测量指数。在环$2^{-(j+1)} < r < 2^{-j}$中，$s$的能量与$2^{-2\alpha j}$成正比，而$|D^2 s|^2$的积分与$2^{2(1 - \alpha)j}$成正比。因此，两个环的商得到$\alpha$。

::: algorithm alg:edq-sector (角落处的环形区域)
在扇形$S_\omega$上定义一个函数$u$，给定角度$\omega$，以及要使用的环数。输出在环$2^{-(j+1)} < r < 2^{-j}$上的积分$|\nabla u|^2$和$|D^2 u|^2$。使用与$r$成比例的步长的中心差商，在$r$和$\theta$中采用中点法则。
:::

```go file=examples/N11/regularity/regularity.go region=sector
// Rings returns the integrals of |grad u|^2 and |D^2 u|^2 over the parts
// 2^-(j+1) < r < 2^-j, 0 < theta < omega of a sector, for j < n. It uses only
// values of u: central difference quotients with a step of r/1000.
func Rings(u func(x, y float64) float64, omega float64, n int) (first, second []float64) {
    const m = 40 // steps in r and in theta, with the midpoint rule
    for j := 0; j < n; j++ {
        outer := math.Pow(2, -float64(j))
        dr, dt := outer/2/m, omega/m
        a, b := 0.0, 0.0
        for i := 0; i < m; i++ {
            for k := 0; k < m; k++ {
                r, t := outer/2+(float64(i)+0.5)*dr, (float64(k)+0.5)*dt
                x, y, h := r*math.Cos(t), r*math.Sin(t), r/1000
                e, w, o := u(x+h, y), u(x-h, y), u(x, y)
                no, so := u(x, y+h), u(x, y-h)
                ux, uy := (e-w)/(2*h), (no-so)/(2*h)
                uxx, uyy := (e-2*o+w)/(h*h), (no-2*o+so)/(h*h)
                uxy := (u(x+h, y+h) - u(x+h, y-h) - u(x-h, y+h) + u(x-h, y-h)) / (4 * h * h)
                a += (ux*ux + uy*uy) * r * dr * dt
                b += (uxx*uxx + 2*uxy*uxy + uyy*uyy) * r * dr * dt
            }
        }
        first, second = append(first, a), append(second, b)
    }
    return first, second
}
```

对于$\omega = \frac{3\pi}{2}$该程序给出：

| $j$ | $0$ | $1$ | $2$ | $3$ | 商 |
| --- | --- | --- | --- | --- | --- |
| 环中的能量 | $0.9474$ | $0.3760$ | $0.1492$ | $0.0592$ | $0.397 = 2^{-4/3}$ |
| 环中$\int \lvert D^2 s \rvert^2 \, dx$ | $0.4101$ | $0.6509$ | $1.0333$ | $1.6402$ | $1.587 = 2^{2/3}$ |

也有一个正面定理。在多边形中，$f \in L^2(U)$的解是$H^2(U)$中的一个函数，加上组合$\sum_j c_j \eta_j s_j$，其中每个满足$\omega_j > \pi$的角点对应一项。证明见[@grisvard1985，第4章]；@exr:edq-polygon要求给出证明的第一步。

## 凸域

在凸多边形中，所有指数 $\alpha$ 都大于 $1$（@fig:edq-convex）。凸性已足够，适用于任何形状和任何维度。

::: figure fig:edq-convex {fig=n11-edq-convex width=0.62}
角$\omega$处拐角函数的指数为$\alpha = \frac\pi\omega$。在直线$\alpha = 1$上方，该函数属于$H^2$。这对小于$\pi$的角度成立，这些是凸多边形的内角。图中各点标出正方形、L 形域的内角和缝隙。
:::

设$\partial U$属于$C^2$类，且$x \in \partial U$。选取坐标系，使$x = 0$中的$U$靠近位于$\psi$的图象上方$0$处，且$\psi(0) = 0$、$\nabla \psi(0) = 0$。置$H(x) = \Delta \psi(0)$。这是边界在$x$处的曲率之和。对半径为$R$的球，其值为$\frac{n-1}{R}$。若$U$是凸的，则$\psi$也是凸的，且$H \ge 0$。

::: lemma lem:edq-curvature (曲率的恒等式)
设$U$有界，边界属于$C^2$类；$v$在$\bar U$上属于$C^3$类，且在$\partial U$上满足$v = 0$。则
$$ \int_U (\Delta v)^2 \, dx = \int_U |D^2 v|^2 \, dx + \int_{\partial U} H \, (\partial_\nu v)^2 \, dS . $$ {#eq:edq-curvature}
:::

::: proof
*内部。* 设$X = \Delta v \, \nabla v - (D^2 v) \nabla v$。在$\operatorname{div} X$中，三阶导数项相互抵消：
$$ \operatorname{div} X = \sum_{i,j} \big( \partial_i v \, \partial_{ijj} v + \partial_{ii} v \, \partial_{jj} v - \partial_j v \, \partial_{iij} v - \partial_{ij} v \, \partial_{ij} v \big) = (\Delta v)^2 - |D^2 v|^2 . $$
由@cor:esb-green可知，$U$上的积分等于$\int_{\partial U} X \cdot \nu \, dS$。

*在边界上。* 因为$v = 0$在$\partial U$上成立，所以有$\nabla v = (\partial_\nu v) \, \nu$。因此$X \cdot \nu = \partial_\nu v \, ( \Delta v - (D^2 v) \nu \cdot \nu )$。取$H$定义中的坐标。则$\nu = -e_n$，方括号中为$\sum_{i < n} \partial_{ii} v(0)$。对$v(y', \psi(y')) = 0$沿方向$i$在$y' = 0$处求二阶导数。因为$\nabla \psi(0) = 0$，得到$\partial_{ii} v + \partial_n v \, \partial_{ii} \psi = 0$。利用$\partial_n v = -\partial_\nu v$，方括号中为$\partial_\nu v \, \Delta \psi(0) = H \, \partial_\nu v$。
:::

对于凸域，@eq:edq-curvature中的最后一个积分非负，因此$\lVert D^2 v \rVert \le \lVert \Delta v \rVert$。常数为$1$，且与域无关。这使我们能够从光滑凸域推广到所有凸域。

::: theorem thm:edq-convex (凸域中的正则性)
设$U \subset \mathbb{R}^n$有界、开且凸，且$f \in L^2(U)$。方程$-\Delta u = f$的弱解$u \in H_0^1(U)$属于$H^2(U)$，且
$$ \lVert D^2 u \rVert \le \lVert f \rVert . $$ {#eq:edq-convex}
:::

::: proof
*位于$U$内的光滑凸域。* 可假设$0 \in U$。设$p$为$U$的闵可夫斯基泛函（@def:hahn-gauge）。由@prop:hahn-gauge知它是凸的且利普希茨连续，且$U = \{ p < 1 \}$。取偶的光滑化核，置$p_\varepsilon = p * \rho_\varepsilon$和$U_\varepsilon = \{ p_\varepsilon < 1 \}$。

- 函数$p_\varepsilon$是光滑且凸的，因为它是$p$的平移的平均值。因此$U_\varepsilon$是开且凸的。
- 由于$\rho_\varepsilon$是偶函数且$p$是凸函数，$p_\varepsilon(x) = \int \frac12 ( p(x + y) + p(x - y) ) \, \rho_\varepsilon(y) \, dy \ge p(x)$。因此$U_\varepsilon \subset U$。
- $p_\varepsilon \to p$一致收敛。在紧集$K \subset U$上，$p$的最大值小于$1$。因此当$\varepsilon$很小时，$K \subset U_\varepsilon$成立。
- 设$\varepsilon$足够小，使得$p_\varepsilon(0) < 1$成立。若$p_\varepsilon(x) = 1$，则由凸性得$p_\varepsilon(0) \ge p_\varepsilon(x) - \nabla p_\varepsilon(x) \cdot x$，因此$\nabla p_\varepsilon(x) \ne 0$。由隐函数定理可知$\partial U_\varepsilon$属于类$C^\infty$。

*那里的解。* 选取$f_j \in C_c^\infty(U)$，使$f_j \to f$在$L^2(U)$中成立，并取$\varepsilon_j \to 0$。记$U_j$为$U_{\varepsilon_j}$，并设$u_j \in H_0^1(U_j)$为$-\Delta u_j = f_j$在$U_j$中的弱解。由@cor:edq-smooth知它到边界光滑，且@lem:edq-curvature与$H \ge 0$结合得$\lVert D^2 u_j \rVert_{L^2(U_j)} \le \lVert f_j \rVert$。

*极限。* 将$u_j$延拓为$0$。则$u_j \in H_0^1(U)$，且@eq:ewk-estimate-zero在$U_j$中将范数控制在一个与$j$无关的常数以内。由@thm:wtop-reflexive-ball知，某子列在$H_0^1(U)$中弱收敛到一个函数$\bar u$。对$\varphi \in C_c^\infty(U)$及大的$j$，$\varphi$的支集在$U_j$内。因此$\int \nabla u_j \cdot \nabla \varphi \, dx = \int f_j \varphi \, dx$，而在极限下$\bar u$是$-\Delta \bar u = f$的弱解。解是唯一的，所以$\bar u = u$。

设$V \Subset U$。当$j$较大时，有$V \subset U_j$，且$u_j$的二阶导数在$L^2(V)$中有界。其某子列在$L^2(V)$中弱收敛，由弱导数的定义，其极限为$D^2 u$。范数是弱下半连续的（@cor:wtop-lower-semicontinuous）。因此$\lVert D^2 u \rVert_{L^2(V)} \le \liminf_j \lVert f_j \rVert = \lVert f \rVert$。这对每个$V \Subset U$都成立。
:::

该定理包含@ex:edq-square的正方形、每个凸多边形，以及空间中圆盘上的锥。对一般光滑域，带常数$1$的估计@eq:edq-convex不成立：边界向内弯曲处$H < 0$。若光滑域趋近于含角$\omega > \pi$的多边形，@thm:edq-boundary中的常数无界增长。

::: pitfall pit:edq-convex-only-two (不超过两个导数)
凸性给出$H^2$，但仅止于此。在$\frac\pi2 < \omega < \pi$的扇形区域中，指数满足$1 < \alpha < 2$。$s$的二阶导数按$r^{\alpha - 2}$增长，所以$s$在角点处不属于$C^2$类，也不属于$H^3$。光滑的$f$不能改变这一点。
:::

::: check chk:edq-corners
1. 一个正六边形中有一个小正方形孔。其各内角中，最小的指数$\alpha$是多少？
2. 角点处的指数是$\alpha$。对哪些$p$，$|\nabla s|^p$可积？对哪些$p$，$|D^2 s|^p$可积？
3. 对单位球内的$v = 1 - |x|^2$，验证它在$\mathbb{R}^n$中是否满足@eq:edq-curvature。
4. 对$S_\omega$中的$s$，当$\omega > \pi$时，拉普拉斯算子为$0$。这为什么不与@eq:edq-identity矛盾？
:::
