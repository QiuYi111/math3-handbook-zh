---
title: 管子能有多厚？
---

@thm:tubn-tubular给出了一个管状邻域，但没有说明它有多厚。对于$\mathbb{R}^n$中的紧致子流形，存在一个最大厚度。这个数可以计算出来，程序也能用有限个点估计它的一个界。

## reach（可达距离）

设$S \subset \mathbb{R}^n$是非空、无边界的紧致子流形。设$d(y)$是$y$到$S$的距离，设$U_r$是满足$d(y) < r$的点$y$的集合。每个$y$都有最近点$z \in S$，因为$S$紧致。那么$y - z$垂直于$T_zS$，因为$z$是$y$到$S$的距离函数的临界点。一个点$y$可能有多个最近点：圆周上所有点都是圆心的最近点。

子流形$S$的 **reach** $\tau$是所有数$r > 0$的上确界，使得$U_r$中每一点在$S$中只有一个最近点。对于单点集，$\tau = \infty$。设
$$ E(z, v) = z + v , \qquad N_r = \{ (z, v) : z \in S, \ v \perp T_zS, \ |v| < r \} . $$ {#eq:tubn-normal-discs}

对于$S$中两个不同的点$x$和$y$，设$d(y - x, T_xS)$是$y - x$中垂直于$T_xS$的部分的长度。设
$$ \varrho(x, y) = \frac{|y - x|^2}{2 \, d(y - x, T_xS)} , $$ {#eq:tubn-federer}
分母为$0$时，$\varrho(x, y) = \infty$。这个数在包含$x$、$y$以及$y - x$的法向部分的平面中有意义。它是一个圆的半径：该圆过$y$，并在$x$处与$T_xS$相切。

::: theorem thm:tubn-reach (reach（可达距离）) {lean="none: Mathlib has no reach of a set"}
设$S \subset \mathbb{R}^n$紧致、非空且无边界，其 reach 为$\tau$。

1. $\tau > 0$.
2. 映射$E \colon N_\tau \to U_\tau$是微分同胚。
3. 对任意$r > \tau$，$E$在$N_r$上都不是单射。因此$\tau$是由法向盘构成的管状邻域的最大常数半径。
4. $\tau$是$\varrho(x, y)$在$S$中所有不同点对上的下确界。这是Federer[@federer1959]的一个公式。
:::

::: proof
*第一部分.* 由@thm:vbd-tubular，对某个$\varepsilon > 0$，$E$在$N_\varepsilon$上是单射。若$z$和$z'$是$y$和$d(y) < \varepsilon$的最近点，则$E(z, y - z) = E(z', y - z')$，因此$z = z'$。故$\tau \geq \varepsilon$。

*第二部分.* 对$w \in U_\tau$，设$\pi(w)$为最近点。映射$\pi$连续：若$w_j \to w$，序列$\pi(w_j)$在紧集$S$中的每个极限点都是$w$的最近点，因此它就是$\pi(w)$。从$U_\tau$到$N_\tau$的映射$G(w) = (\pi(w), w - \pi(w))$连续，且$E \circ G = \mathrm{id}$。因此它是单射；又因两边都是$n$-流形，它也是开映射（@thm:exc-invariance-domain）。

$G$是满射。设$z \in S$，设$u$为垂直于$T_zS$的单位向量。设$T$是满足$(z, tu) \in G(U_\tau)$的$t \in [0, \tau)$的集合。它包含$0$，且是开集。它在$[0, \tau)$中也是闭集。为此，设$t_j \to t$满足$t_j \in T$。那么对所有$s \in S$都有$|z + t_ju - s| \geq t_j$，所以$|z + tu - s| \geq t$。因此$z$是$z + tu$的最近点，且因$t < \tau$而唯一。所以$T = [0, \tau)$。于是$G$是双射，$E$是它的逆映射。

$E$的微分可逆。设$a \mapsto x(a)$是$S$在$x(\mathbf{0}) = z$处的局部参数化，且设$(z, v) \in N_\tau$。函数$a \mapsto |z + v - x(a)|^2$在$\mathbf{0}$处取得极小值，因此它的二阶偏导数矩阵在该处半正定：
$$ g_{ij} - \langle x_{ij}, v \rangle \geq 0 , \qquad g_{ij} = \langle x_i, x_j \rangle . $$ {#eq:tubn-focal}
这里的指标是$\mathbf{0}$处的偏导数。这在所有长度小于$\tau$的法向量下成立，因此也适用于$\lambda v$，其中存在某个$\lambda > 1$。$v$的矩阵为$(1 - \frac1\lambda) \, g$加上$\frac1\lambda$乘以$\lambda v$的矩阵，因此是正定的。设$n_1(a), n_2(a), \dots$为在$x(a)$处的法空间的一组光滑依赖于$a$的基，使用$(a, c)$作为$E = x(a) + \sum c_k n_k(a)$的坐标。方向$c_k$上的导数张成法空间。方向$a_i$上的导数与$x_j$的内积为
$$ g_{ij} + \sum_k c_k \langle \partial_i n_k, x_j \rangle = g_{ij} - \langle v, x_{ij} \rangle , $$ {#eq:tubn-focal-differential}
因为对所有$a$都有$\langle n_k, x_j \rangle = 0$。这个矩阵可逆，所以$dE$在$(z, v)$处可逆。因此$E$是微分同胚。

*第三部分.* 如果$r > \tau$，则存在一点$w \in U_r$，它有两个最近点$z$和$z'$。那么$E(z, w - z) = E(z', w - z')$。

*第四部分.* 设$x \neq y$和$\varrho = \varrho(x, y) < \infty$。设$u$为$y - x$的法向分量方向上的单位向量，且$a = \langle y - x, u \rangle = d(y - x, T_xS)$。对于$t > 0$
$$ |x + tu - y|^2 = t^2 - 2ta + |y - x|^2 , $$ {#eq:tubn-ball}
这小于$t^2$当且仅当$t > \varrho$。所以对于$t > \varrho$，点$x$不是$x + tu$的最近点。若$\varrho < \tau$，取$t$介于二者之间：这与第2部分矛盾，其中$x = \pi(x + tu)$。所以对所有点对都有$\tau \leq \varrho(x, y)$。

现在设 $r > \tau$。存在一点 $w$，满足 $d(w) < r$，以及两个最近的点 $x$ 和 $y$。设 $v = w - x$。它垂直于 $S$ 于点 $x$，且 $|v| = |w - y| = d(w) > 0$。因此 $|y - x|^2 = 2 \langle y - x, v \rangle \leq 2 \, d(w) \, d(y - x, T_xS)$，且 $\varrho(x, y) \leq d(w) < r$。故下确界至多为 $\tau$。
:::

## 曲率与瓶颈

有两样东西限制管子：$S$可能在一点弯曲过度，或$S$的两部分可能靠得太近。@fig:tubn-reach在椭圆上展示了这两种情形。

::: figure fig:tubn-reach {fig=g9-tubn-reach width=0.95}
半轴为$2$和$1$的椭圆。（a）长度为$1/2$的法线段。它们互不相交，只有长轴上的两条法线段达到极限。（b）长轴端点附近点的更长法线：相邻法线在距离约$1/2$处相交。（c）短轴是瓶颈，其法线在距离$1$处相交。
:::

设$\dim S \geq 1$。对单位向量$e \in T_zS$，取$S$中的曲线$\gamma$，使$\gamma(0) = z$且$\gamma'(0) = e$，设$k_z(e)$是$\gamma''(0)$中垂直于$T_zS$的部分。在满足$e = \sum e_i x_i$的局部参数化中，它是$\sum e_ie_j x_{ij}$的法向部分，因此不依赖于$\gamma$。设$\kappa$是$|k_z(e)|$对所有$z$和$e$的最大值。对于曲线，它就是最大曲率。*瓶颈*是$S$中两个不同点之间的线段，且在其两端都垂直于$S$。距离最大的两个点就给出一个瓶颈。设$\beta$是所有瓶颈长度的下确界。

::: proposition prop:tubn-bottleneck (reach、曲率与瓶颈) {lean="none: Mathlib has no reach of a set"}
设$S \subset \mathbb{R}^n$紧致且无边界，满足$\dim S \geq 1$。那么$\kappa > 0$，$\beta > 0$，且
$$ \tau = \min \Bigl( \frac{1}{\kappa}, \ \frac{\beta}{2} \Bigr) . $$ {#eq:tubn-reach-formula}
:::

::: proof
*曲率不为零。* 设$z$是$S$中使$|z|$最大的点。它不可能是$\mathbf{0}$，因为$S$有不止一个点。对如上所述的曲线$\gamma$，函数$|\gamma(s)|^2$在$s = 0$处取得最大值。所以它的一阶导数$2\langle e, z \rangle$对所有$e$都等于$0$，且$z$在$z$处垂直于$S$。二阶导数给出$2 + 2\langle k_z(e), z \rangle \leq 0$。因此$|k_z(e)| \geq 1/|z|$，且$\kappa > 0$。

*reach 不会更大。* 对于端点为$x$和$y$的瓶颈，向量$y - x$在$x$处是法向的，所以$\varrho(x, y) = |y - x|/2$，且$\tau \leq \beta/2$。设$\gamma$是$S$中如上所述的曲线。那么$|\gamma(s) - z|^2 = s^2 + O(s^3)$，且$\gamma(s) - z$到$T_zS$的距离是$\frac12 s^2 |k_z(e)| + O(s^3)$。所以当$s \to 0$时，$\varrho(z, \gamma(s))$趋于$1/|k_z(e)|$，从而$\tau \leq 1/\kappa$。特别地，$\beta > 0$。

*极小化序列。* 设$(x_j, y_j)$是满足$\varrho(x_j, y_j) \to \tau$的点对。由紧性，可以假设$x_j \to x$且$y_j \to y$。

*情形$x = y$。* 在$x$附近，把$S$写为它在每个切空间$T_{x'}S$上的图：这些点是$x' + w + \phi_{x'}(w)$，其中$w \in T_{x'}S$。Taylor 公式给出$|\phi_{x'}(w)| \leq \frac12 \kappa |w|^2 + c|w|^3$，其中常数$c$对$x$附近的所有$x'$都适用。所以
$$ \varrho(x_j, y_j) \geq \frac{|w_j|^2}{\kappa |w_j|^2 + 2c|w_j|^3} . $$ {#eq:tubn-near-diagonal}
因此 $\tau \geq 1/\kappa$。

*情形$x \neq y$。* 那么$\varrho(x, y) = \tau$，因为$\varrho$在分母不为$0$处连续，且分母不接近$0$。设$u$如@eq:tubn-ball所述，且$w = x + \tau u$。由该公式得$|w - y| = \tau = |w - x|$，由@thm:tubn-reach的第2部分和连续性得$d(w) = \tau$。所以$x$和$y$是$w$的最近点，且$w - x$和$w - y$垂直于$S$。

若$\tau \geq 1/\kappa$，则结论成立。若不然，矩阵@eq:tubn-focal对所有长度为$\tau$的法向量均为正定的，因为对单位向量$e$有$|\langle k_z(e), v \rangle| \leq \kappa\tau < 1$。因此$E$在$(x, w - x)$和$(y, w - y)$处是局部微分同胚。存在光滑映射$x(w')$和$y(w')$到$S$，在$w'$接近$w$时成立，使得$w' - x(w')$在$S$处垂直于$x(w')$，同样地，在$y$处也成立。这些法向量的长度$d_x$和$d_y$在$w$处具有梯度。
$$ g_x = \frac{w - x}{\tau} , \qquad g_y = \frac{w - y}{\tau} , $$ {#eq:tubn-two-gradients}
因为$x(w')$和$y(w')$的导数与法向量正交。假设$g_x + g_y \neq \mathbf{0}$。在方向$-(g_x + g_y)$上，两个函数的导数均为$-(1 + \langle g_x, g_y \rangle) < 0$。因此，在$w$附近存在一点$w'$，满足$d_x(w') < \tau$和$d_y(w') < \tau$。该点在$N_\tau$中有两个前像$(x(w'), w' - x(w'))$和$(y(w'), w' - y(w'))$，这与@thm:tubn-reach的第2部分矛盾。故$g_x = -g_y$成立。点$w$是$x$与$y$的中点，线段构成瓶颈，其长度为$2\tau$。所以$\tau \geq \beta/2$。
:::

::: example ex:tubn-ellipse (椭圆)
设$S$为椭圆$x(\theta) = (2 \cos \theta, \sin \theta)$。其曲率为
$$ \kappa(\theta) = \frac{2}{(4 \sin^2 \theta + \cos^2 \theta)^{3/2}} . $$ {#eq:tubn-ellipse-curvature}
它的曲率在长轴两端$(\pm 2, 0)$处最大，值为$2$。瓶颈的两端处切线平行，所以两端是相对的点$P$和$-P$，且$P$处的法线经过圆心。这只在坐标轴上发生。瓶颈的长度为$4$和$2$，故$\beta/2 = 1$。因此$\tau = \min(\frac12, 1) = \frac12$。起决定作用的是弯曲，而不是短轴。
:::

::: example ex:tubn-torus-reach (环面)
设$S$为到半径为$2$的圆距离为$1$的点构成的环面。在小圆的角$\varphi$处，两个主曲率（相差符号）为$1$和$\cos \varphi / (2 + \cos \varphi)$。所以$\kappa = 1$。点$x$处的法线经过其小圆的圆心，并位于经过$x$和环面轴的平面内。所以瓶颈的两端位于同一个经过轴的平面内。在那里，$S$由两个半径为$1$的圆组成，圆心之间的距离为$4$。两端都垂直的线段是两个圆的直径，长度为$2$；沿圆心连线的线段长度分别为$2$、$4$和$6$。所以$\beta = 2$。因此$\tau = \min(1, 1) = 1$。在这个环面上，曲率、细长体和狭窄孔洞给出相同的极限。
:::

## 由样本得到的界

假设我们知道$S$上有限多个点及这些点处的切空间。由@thm:tubn-reach的第4部分，每一对点都给出可达性的一个上界。

::: algorithm alg:tubn-reach (可达性的上界)
输入：属于$S$的点$x_1, \dots, x_m$，以及切空间$T_{x_i}S$的标准正交基。

1. 对每个有序对$(i, j)$（满足$i \neq j$），计算$w = x_j - x_i$和法向部分$w^\perp$，即$w$减去它在$T_{x_i}S$上的投影。
2. 令$\varrho_{ij} = |w|^2 / (2|w^\perp|)$；若$\infty$，则令$w^\perp = \mathbf{0}$。

输出：最小的$\varrho_{ij}$，以及使它取到该值的点对。
:::

计算量与$m^2$成正比。输出总是不小于$\tau$（在舍入误差范围内）。如果样本在$S$中越来越密，输出会收敛到$\tau$：对任意$\varepsilon > 0$，存在一对点满足$\varrho(x, y) < \tau + \varepsilon$，且靠近$x$和$y$的样本点给出几乎相同的值。有限样本不能给出下界，因为$S$可能在两个样本点之间急剧弯折。切空间必须精确。如果切空间是从点上估计的，输出可能小于$\tau$。

```go file=examples/G9/tubes/reach.go region=reach
// Sample is a point of a submanifold with an orthonormal basis of the
// tangent space at this point.
type Sample struct {
    Point   Vec
    Tangent []Vec
}

// Federer returns |y - x|^2 / (2 d), where d is the distance from y - x to
// the tangent space at the point x of p.
func Federer(p Sample, y Vec) float64 {
    w := y.Sub(p.Point)
    normal := w
    for _, e := range p.Tangent {
        normal = normal.Add(-w.Dot(e), e)
    }
    return w.Dot(w) / (2 * normal.Norm())
}

// Reach returns the smallest quotient over all ordered pairs, and the pair.
func Reach(s []Sample) (tau float64, i, j int) {
    tau = math.Inf(1)
    for k, p := range s {
        for l, q := range s {
            if k == l {
                continue
            }
            if r := Federer(p, q.Point); r < tau {
                tau, i, j = r, k, l
            }
        }
    }
    return tau, i, j
}
```

对椭圆@ex:tubn-ellipse上按$\theta$等步长取的$2000$个点，程序算得$0.5000037$，对应点$0$和$1$。这个数我们可以手算检验。点$(2, 0)$和点$x(\theta)$给出
$$ \varrho = \frac{4(1 - \cos \theta)^2 + \sin^2 \theta}{4(1 - \cos \theta)} = \frac12 + \frac34 (1 - \cos \theta) , $$ {#eq:tubn-ellipse-pair}
，第一步$\theta = \pi/1000$时这个数是$0.5000037$。对环面上的$1800$个点，输出为$1$（在舍入误差范围内），因为样本包含小圆上的对径点。

## 用数字说明环境同痕

@thm:tubn-isotopy-extension的证明也是一种方法。取平面上圆心为$c(t)$、半径为$\rho(t)$的圆。当$|u| = 1$时，环境同痕为$F_t(u) = c(t) + \rho(t)u$。它在点$y = F_t(u)$处的速度为$c'(t) + \rho'(t)u$，这个公式可推广到整个平面：
$$ V_t(y) = \eta\Bigl( \frac{|y - c(t)|}{\rho(t)} \Bigr) \Bigl( c'(t) + \frac{\rho'(t)}{\rho(t)} \, (y - c(t)) \Bigr) . $$ {#eq:tubn-circle-field}
这里$\eta$是光滑函数，它在$1$附近等于$1$，在$[\frac12, \frac32]$之外等于$0$。

::: algorithm alg:tubn-flow (通过积分构造环境同痕)
输入：$\mathbb{R}^n$中$S$的环境同痕$F_t$；延拓其速度、具有紧支集的向量场$V_t$；点$y$；步数$N$。

1. 令$y_0 = y$，令$\Delta = 1/N$。
2. 对$j = 0, \dots, N - 1$，在时刻$t = j\Delta$用龙格-库塔法对$y' = V_t(y)$以步长$\Delta$前进一步，由$y_j$算出$y_{j+1}$。

输出：$y_N$，是$\Phi_1(y)$的近似值。用$-\Delta$作同样的步骤，取从$1$到$0$的时刻，可近似得到$\Phi_1^{-1}(y)$。
:::

```go file=examples/G9/tubes/flow.go region=flow
// Field is the velocity of the moving circle, extended to the plane. The
// extension is the scaling around the centre near the circle, and it is zero
// at the distances from the centre outside [r/2, 3r/2].
func (m Moving) Field(y Vec, t float64) Vec {
    c, dc := m.Centre(t)
    r, dr := m.Radius(t)
    w := y.Sub(c)
    cut := 1 - step(4*math.Abs(w.Norm()/r-1)-1)
    return Vec{}.Add(cut, dc.Add(dr/r, w))
}

// Flow moves the point y from the time a to the time b with n steps of the
// method of Runge and Kutta. Its inverse is the flow from b to a.
func (m Moving) Flow(y Vec, a, b float64, n int) Vec {
    h := (b - a) / float64(n)
    for i := 0; i < n; i++ {
        t := a + float64(i)*h
        k1 := m.Field(y, t)
        k2 := m.Field(y.Add(h/2, k1), t+h/2)
        k3 := m.Field(y.Add(h/2, k2), t+h/2)
        k4 := m.Field(y.Add(h, k3), t+h)
        y = y.Add(h/6, k1).Add(h/3, k2).Add(h/3, k3).Add(h/6, k4)
    }
    return y
}
```

设$c(t) = (3t, t)$，$\rho(t) = 1 - t/2$。以原点为中心的单位圆移到以$(3, 1)$为圆心、半径为$\frac12$的圆。$V_t$的支集在以$c(t)$为圆心、半径为$\frac32 \rho(t)$的圆盘内，所以其中各点的范数至多为$\sqrt{10} \, t + \frac32 - \frac34 t$。这个范数在$t = 1$时最大，值为$\sqrt{10} + \frac34 < 4$。所以所有向量场的支集都在以原点为圆心、半径为$4$的球内。程序用$100$步移动圆周上的$100$个点。最后的误差最大为$2.5 \cdot 10^{-14}$。程序还移动正方形$[-5, 5]^2$上间距为$0.1$的网格。球外的$5188$个网格点完全不动。逆向时间的映射把所有网格点带回原处，用$200$步，误差至多为$2.4 \cdot 10^{-7}$。所以这个程序说明了定理所说的内容：整个平面的微分同胚把第一个圆变成第二个圆，而远处不变。

::: check chk:tubn-computing
1. $\mathbb{R}^n$中半径为$r$的球的可达性是多少？对所有点对计算$\varrho(x, y)$。
2. 同一平面内两个半径为$1$的圆，圆心距为$3$，它们的并集的可达性是多少？
3. 程序从一条曲线上取$10$个点（切线精确），输出$0.7$。关于可达性，你能知道什么？
4. 在@prop:tubn-bottleneck中，对半轴为$a > b$的椭圆，起决定作用的是两个数中的哪一个？
:::
