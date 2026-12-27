---
title: 答案与解法
---

## 自我检测

::: answer chk:oint-opening
1. 向上穿行计为$+1$，向下穿行计为$-1$。因此，曲线逆时针绕行$4 - 1 = 3$圈。
2. 奇偶性不会变。小幅改变后，$z^2$有两个零点，$(x^2, y)$有两个或没有零点，所以两个数都是偶数。转数是$2$和$0$，二者不同。
3. 计数是转数之和。对$z^2 - \varepsilon$，无论$\varepsilon$取什么符号，计数都是$1 + 1 = 2$。对$(x^2 - \varepsilon, y)$，有两个零点时是$1 - 1 = 0$，没有零点时是$0$。
:::

::: answer chk:oint-orientation
1. 先取$T_xX$的基，再取$\mathbf{e}_3$。$(\mathbf{e}_2, \mathbf{e}_1, \mathbf{e}_3)$的行列式是$-1$，所以符号是$-1$。
2. 补集$H$的定向来自$Z$，所以保持不变。由$T_xX = H \oplus T_xW$，$W$的箭头反转。所以该点在$\partial W$中的符号是$+1$。边界$\partial X$的定向也改变，所以$(\partial f)^{-1}(Z)$中的符号是$-1$。
3. 外法向量是$-\mathbf{e}_2$，且$(-\mathbf{e}_2, \mathbf{e}_1)$为正。所以$x$轴沿方向$\mathbf{e}_1$，半平面在它的左侧。
:::

::: answer chk:oint-number
1. 度是三个符号的和，因此它是$3$、$1$、$-1$或$-3$。
2. 在维度$4$中，因子是$(-1)^{2 \cdot 2} = 1$，所以两数相等。对曲面上的两条曲线，因子是$(-1)^{1 \cdot 1} = -1$，所以符号相反。
3. 有向边界是外圆减去两个内圆。由@thm:oint-boundary，$2 - 5 - d = 0$，所以$d = -3$。再由@thm:oint-hopf-degree，$u$就延拓开来。
:::

::: answer chk:oint-hopf
1. $S^n$的对径映射度为$(-1)^{n+1}$。当$n = 3$时，度为$1$，所以该映射同伦于恒等映射。当$n = 2$时，度为$-1$，所以不是。
2. 设$p$和$q$是分别位于两个洞中的点，令$u(z) = (z - p)(z - q)/|(z - p)(z - q)|$。这是$W$上的映射。取逆时针方向时，它在外圆上的度为$2$，在每个内圆上的度为$1$。
3. 当零点移动时。对$n = 1$，从圆中去掉$f^{-1}(b)$的点后，若剩余两个或更多点，圆就不连通。直线上的点也不能相互越过。所以@prop:trnv-complement和@lem:oint-move-points需要$n \geq 2$。关于映射$S^0 \to S^0$的断言成立，但我们不能从它开始归纳。
:::

::: answer chk:oint-index
1. 向量场$-V$的方向是$-v/|v|$，所以它诱导出$S^{m-1}$的对径映射。它的度是$(-1)^m$。所以指数是$(-1)^m i$。
2. 指数之和是$z^3$在圆上的度，即$3$。每个非退化零点的指数都是$\pm 1$，所以至少有三个零点。向量场$F(z) = z^3 - c(1 - |z|^2)$当$c > 0$时恰好有三个零点。一个零点满足$z^3 = c(1 - |z|^2) > 0$，所以$z = r e^{2\pi ij/3}$，其中$r \in (0, 1)$是满足$r^3 = c(1 - r^2)$的那个。在$z = r$处，导数是$(a, b) \mapsto (3r^2a + 2cra, \, 3r^2b)$，其行列式为正。另外两个零点在旋转下相同，因为$F(e^{2\pi i/3}z) = F(z)$。
3. 我们得到$-w^2 \cdot w^{-2} \, \partial_w = -\partial_w$。该向量场在$w = 0$处没有零点。所以向量场$z^2 \partial_z$延拓到整个球面，其唯一的零点是$0$，指数为$2 = \chi(S^2)$。
:::

::: answer chk:oint-duality
1. 现在$s = 0$，闭的$0$-形式$\omega$在每个连通分支上是常数。对符号为$+1$的点$p$，规则是$\omega(p) = \int_M \eta_S \, \omega$。所以$\eta_S$在$p$所在分支上的积分是$1$。
2. 设$x$是$S^1 = \mathbb{R}/\mathbb{Z}$的坐标，$\sigma$是$S^2$的面积形式。这些类是$\pm \sigma/4\pi$和$\pm dx$，分别对应$\eta_S$和$\eta_T$。所以$S \cdot T = \int_S \eta_T = \pm 1$。在乘积定向下，所有符号都是$+1$。
3. 只有$E_{R_0}$，它是乘积。当$m \neq 0$时欧拉数是$m \neq 0$，所以每个截面都有零点。
:::

::: answer chk:oint-poincare-hopf
1. 总和是$-2$，所以$\chi = -2$。如果曲面连通，它要么是亏格为$2$的定向曲面，要么是四个射影平面的连通和。
2. 指数在$0$处为$1$，在$\frac{1}{2}$处为$-1$，且$\chi(S^1) = 0$。对$\theta_{-t}$，两个不动点处的符号是$1$和$-1$，且$L(\theta_{-t}) = L(\mathrm{id}) = 0$。
3. 勒夫谢茨数是$1 + \deg f$。对度为$1$的映射，它是$2$，所以由@thm:lef-lefschetz存在不动点。对径映射的度是$-1$，没有不动点。
:::

::: answer chk:oint-linking
1. 它是$0$。把$L$从平面中垂直提起。曲线保持不相交，于是由$K$围成的圆盘不与$L$相交。
2. 因子是$(-1)^{(k+1)^2}$。所以顺序是否重要，恰好取决于$k$是否为偶数。
3. $L$向上三次穿过单位圆盘，所以当$K$逆时针时，$\operatorname{lk}(K, L) = 3$。取$K$的相反方向，得到$\operatorname{lk}(-K, L) = -3$。
:::

::: answer chk:oint-computing
1. 如果两个方向都改变，@eq:oint-crossing-sign中的两个因子都变号，所以交叉保持为正。如果只改变一个，它就变为负。从下方看，上曲线和下曲线互换，$z$轴的方向也互换。两者都改变符号，所以交叉保持为正。
2. $K$从上方越过的穿过的符号之和，以及$L$从上方越过的穿过的符号之和，都等于$\operatorname{lk}(K, L)$。由$r$个符号相加，其奇偶性与$r$相同。所以两个穿过数的奇偶性相同，它们之和为偶数。
3. 它给出$\operatorname{sign} Q(1) - \operatorname{sign} Q(0) = 1 - 1 = 0$。这是对的，因为箭头留在第一象限，不穿过$x$轴。
:::

## 练习题

::: solution exr:oint-sine
1. 交叉点在$x = n\pi$处。切向量在$X$处是$(1, \cos n\pi)$，在$Z$处是$(1, 0)$。行列式是$-\cos n\pi = (-1)^{n+1}$。所以在图像上升处符号为$-1$，在下降处符号为$+1$。
2. 交叉点就是满足$-3 \leq n \leq 3$的那些。其中四个的$n$为奇数，三个的$n$为偶数，所以和是$4 - 3 = 1$。这一段不是闭曲线，有端点，所以@thm:oint-homotopy不适用。沿图像符号交替，所以它们的和是$-1$、$0$或$1$。
:::

::: solution exr:oint-double
1. 以$z = x + iy$为基准，该区域是$z^2$。在$e^{is}$处，其夹角为$2s$，因此索引是$2$。
2. 这个领域是 $z^2 - \varepsilon$。零点是 $(\pm\sqrt{\varepsilon}, 0)$，对应 $\varepsilon > 0$ 和 $(0, \pm\sqrt{-\varepsilon})$，分别对应 $\varepsilon < 0$。导数是 $\begin{pmatrix} 2x & -2y \\ 2y & 2x \end{pmatrix}$，其行列式为 $4(x^2 + y^2) > 0$。因此，两个零点的索引都是 $1$，其和为 $2$，与第一部分一致。
:::

::: solution exr:oint-gradients
1. $xy$的梯度是$(y, x)$。它与行列式$-1$成线性关系，因此索引为$-1$。$x^3 - 3xy^2$的梯度是$(3x^2 - 3y^2, -6xy) = 3\bar{z}^2$，所以索引为$-2$。
2. 设 $f = \operatorname{Re} z^n$。由柯西-黎曼方程可知，复导数为 $n z^{n-1} = f_x - i f_y$。因此 $f_x + i f_y = n\bar{z}^{n-1}$。由 @ex:oint-powers可知，索引为 $1 - n$。
3. 在单位圆上 $f = \cos ns$。它在 $n$ 弧段为负，因此 $n$ 低谷从 $\mathbf{0}$ 向下延伸，而 $n$ 高峰向上延伸。索引是 $1$ 减去低谷的数量。对于 $n = 2$，这是一个普通的鞍点。
:::

::: solution exr:oint-square-plus-one
1. 在$w = 1/z$两端处，该映射是$w \mapsto w^2/(1 + w^2)$，它在$0$附近是光滑的。$0$的原像是$\pm i$。那里导数是乘以$2z \neq 0$，其实数行列式为$|2z|^2 > 0$。因此，次数是$2$。
2. 这个映射是$f$后接复共轭，其在球面上的度为$-1$。因此，该度为$-2$。
3. 点$\infty$是不动点，在坐标$w$中满足$df = 0$。因此$\det(1 - df) = 1$。其他不动点满足$z^2 - z + 1 = 0$，所以$z = (1 \pm i\sqrt{3})/2$。在那里，$1 - df$是乘以$1 - 2z = \mp i\sqrt{3}$，其行列式为$3 > 0$。各符号之和为$3$，且$L(f) = 1 + \deg f = 3$。
:::

::: solution exr:oint-lean-index
在圆上 $z \neq 0$，所以 $(z^k)'/z^k = kz^{k-1}/z^k = k/z$ 对每个整数 $k$ 成立。函数 $1/z$ 在圆上的积分是 $2\pi i$。

```lean
import Mathlib.MeasureTheory.Integral.CircleIntegral
import Mathlib.Analysis.Calculus.Deriv.ZPow

open Complex Real

example (k : ℤ) (R : ℝ) (hR : 0 < R) :
    (2 * π * I)⁻¹ * ∮ z in C(0, R), deriv (fun w : ℂ => w ^ k) z / z ^ k = k := by
  have h : ∀ z ∈ Metric.sphere (0 : ℂ) R,
      deriv (fun w : ℂ => w ^ k) z / z ^ k = k * (z - 0)⁻¹ := by
    intro z hz
    have hz0 : z ≠ 0 := by
      rintro rfl
      simp [hR.ne] at hz
    rw [deriv_zpow, zpow_sub_one₀ hz0, sub_zero]
    field_simp
  rw [circleIntegral.integral_congr hR.le h, circleIntegral.integral_const_mul,
    circleIntegral.integral_sub_center_inv 0 hR.ne']
  field_simp
```
:::

::: solution exr:oint-circle-self
1. 曲面$C$具有定向，因此$C$的法丛是定向线丛，且有一个单位截面。由@lem:trnv-compact-tube可知，$C$的一个邻域是$C \times (-1, 1)$，并且$C = C \times \{0\}$。曲线$C \times \{\frac{1}{2}\}$同伦于$C$，且与它不相交。因此$C \cdot C = 0$。
2. 设$N \setminus C$连通。取一条短弧，使它穿过$C$一次，交数为$+1$，再用$N \setminus C$中的路径连接它的两端。这是一条只有一个交叉点的圈，所以$I(f, C) = 1$。
   现在设$N \setminus C$不连通。每个连通分支都含有管子中的点，因为$N$连通。两侧$C \times (0, 1)$和$C \times (-1, 0)$都连通。因此恰有两个分支$U_+$和$U_-$，各属于一侧。一个与$C$横截相交的圈$f$，在同号交叉处从$U_-$到$U_+$，在异号交叉处返回。这些交叉点沿圈交替出现，所以$I(f, C) = 0$。
:::

::: solution exr:oint-symmetry-linear
1. 设$D$为带有预像定向的空间$A \cap B$，并设$B \cap A = \epsilon D$带有符号$\epsilon$。按定义，$D$在$A$中有有向补集$H$，满足$H \oplus B = V$和$A = H \oplus D$。同样，$B$中存在$H'$，满足$H' \oplus A = V$和$B = H' \oplus \epsilon D$。这里$\dim H = \beta$，$\dim H' = \alpha$。因此
$$ V = H \oplus B = H \oplus H' \oplus \epsilon D , \qquad V = H' \oplus A = H' \oplus H \oplus D . $$
由@eq:oint-swap$\epsilon = (-1)^{\alpha\beta}$。
2. 然后$D$是一个带有符号的点，$\dim A = \beta$和$\dim B = \alpha$。这是第3部分规则$Z \cdot S = (-1)^{pq} S \cdot Z$在一处交叉处的情况。
3. 对于$A \cap B$，$B$的法向量是$\mathbf{e}_1$，因为$(\mathbf{e}_1, \mathbf{e}_2, \mathbf{e}_3)$为正。它位于$A$中，且$(\mathbf{e}_1, \mathbf{e}_2)$在$A$中为正。因此$A \cap B$的方向是$\mathbf{e}_2$。对于$B \cap A$，$A$的法向量是$\mathbf{e}_3$，因为$(\mathbf{e}_3, \mathbf{e}_1, \mathbf{e}_2)$为正。在$B$中，基$(\mathbf{e}_3, -\mathbf{e}_2)$为正，所以方向是$-\mathbf{e}_2$。这与$(-1)^{1 \cdot 1}$一致。
:::

::: solution exr:oint-outward-ball
1. 对于$\mathbf{x} \in \partial D$和$t \in [0, 1]$，向量$(1 - t)V(\mathbf{x}) + t\mathbf{x}$与$\mathbf{x}$的点积为正。因此它不是$\mathbf{0}$，且$V/|V|$在$\partial D$上同伦于恒等映射。其度为$1$。若$V$没有零点，则$V/|V|$可延拓到$D$，且由@thm:oint-boundary可知度为$0$。
2. 对于$t < 1$，向量$(1 - t)V(\mathbf{x}) + t\mathbf{x}$是$\mathbf{0}$当且仅当$V(\mathbf{x}) = -c\mathbf{x}$与$c = t/(1 - t) \geq 0$。因此，在这个较弱条件下，第一部分的同伦也存在。
3. 设$V(\mathbf{x}) = \mathbf{x} - f(\mathbf{x})$。若在$\partial D$的一点有$V(\mathbf{x}) = -c\mathbf{x}$且$c \geq 0$，则$f(\mathbf{x}) = (1 + c)\mathbf{x}$。由$|f(\mathbf{x})| \leq 1$可得$c = 0$，并且$\mathbf{x}$是不动点。在另一种情形下，由第2部分可知$V$有零点，该零点即为不动点。
4. 由@lem:oint-direction可知，这个和等于边界上的度，即$1$。
:::

::: solution exr:oint-hairy-sphere
1. 没有零点的向量场至多有有限个零点，即没有零点，其和为$0$。但$\chi(S^{2n}) = 2$。
2. 取$\mathbb{C}$上的常向量场$\partial_z$。在坐标$w = 1/z$中，由@chk:oint-index的规则，它是$-w^2 \partial_w$。因此它连续延拓到$S^2$，在$\infty$处有一个零点，指数为$2$。
3. 两种情形下都不可能。指数非零的零点是孤立的，因此零点只有有限个。第一种情形下，这个和是一个不大于$\leq 0$的数；第二种情形下，这个和是$3$；但实际的和是$2$。
:::

::: solution exr:oint-product-field
1. 在$(\theta, u)$处取第一个因子的单位向量$\partial_\theta$。它没有零点。
2. 设两个维数都为正。在@thm:oint-hopf-field的证明中，向量场$V$和$W$的零点都是非退化的。向量场$(V, W)$仅在零点对$(p, q)$处为$\mathbf{0}$。该处的导数是$\begin{pmatrix} dV_p & 0 \\ 0 & dW_q \end{pmatrix}$，所以指数等于两个指数的乘积。所有零点对上的和等于两个和之积。若某个因子的维数为$0$，则该公式计算的是另一半因子的副本数。
3. 是的。由第2部分得$\chi(M)\chi(N) = 0$，所以某个因子的欧拉示性数为$0$。它的维数为正，由@thm:oint-hopf-field可知它存在无零点的向量场。
:::

::: solution exr:oint-link-direction
1. 把$K$的方向改成一个新的方向，会改变$K \times L$的定向，因此度改变符号。$L$也是如此。如果两者都改变，这个数保持不变。
2. 映射$\rho$是等距变换，其线性部分为$R$，行列式为$-1$。从$\rho(x)$到$\rho(y)$的方向是$R\lambda(x, y)$。映射$R \colon S^2 \to S^2$的度为$-1$，因此环绕数改变符号。
3. 在运动过程中，$K$和$L$的像始终不相交，因此环绕数不变。由第2部分得$\operatorname{lk}(K, L) = -\operatorname{lk}(K, L)$。所以它是$0$。例如，霍普夫链环不可能沿这些方向移动到它的镜像。
:::

::: solution exr:oint-surface-sphere
1. 由@lem:oint-degree-homology可知，积分是$4\pi \deg f$。由@thm:oint-hopf-degree的第2部分，$f$同伦于常值映射当且仅当$\deg f = 0$。
2. 向量$V(x)$是$\mathbf{v}$垂直于$n(x)$的分量，所以它与$\Sigma$相切。它等于$\mathbf{0}$当且仅当$n(x) = \pm\mathbf{v}$。在这样的点，$\mathbf{v} \cdot n$在$\Sigma$上取极大值或极小值，所以其导数为$0$。由此$dV = -(\mathbf{v} \cdot n) \, dn = \mp dn$。这是$T_x\Sigma$的自同态，并且空间$T_x\Sigma$和$T_{n(x)}S^2$是同一个平面，方向也相同，因为两种情况下$n(x)$都排在最前面。维数为$2$，所以$\det(\mp dn) = \det dn$。这不等于$0$，因为$\pm\mathbf{v}$是正则值。因此零点是退化的，指数是$x$作为$n$的原像时的符号。在$\mathbf{v}$上方的点的和为$\deg n$，在$-\mathbf{v}$上方的点的和也相同。由@thm:oint-poincare-hopf得$2 \deg n = \chi(\Sigma)$。
3. 当且仅当$\deg n = 0$，所以当$\chi(\Sigma) = 0$时成立。这是环面的情形，对每种嵌入都成立。
:::

::: solution exr:oint-gauss-random
1. 下面两个函数用于画曲线和多边形。函数`Linking`和`Gauss`来自第4.9节及其文件。对于种子$1833$和$200$条边的多边形，链接数为：$32$对时为$0$，$9$对时为$1$，$8$对时为$-1$，一对时为$2$。当每条曲线取$400$个点时，积分最大误差为$2 \cdot 10^{-7}$。

```go file=examples/G9/index/index_test.go region=random
// fourier returns a random closed curve with the frequencies 1, 2 and 3.
func fourier(rng *rand.Rand) Curve {
    var a, b [4][3]float64
    for f := 1; f <= 3; f++ {
        for i := range a[f] {
            a[f][i] = rng.NormFloat64() / float64(f)
            b[f][i] = rng.NormFloat64() / float64(f)
        }
    }
    return func(t float64) (x, dx [3]float64) {
        for f := 1; f <= 3; f++ {
            w := float64(f)
            s, c := math.Sincos(w * t)
            for i := range x {
                x[i] += a[f][i]*c + b[f][i]*s
                dx[i] += w * (b[f][i]*c - a[f][i]*s)
            }
        }
        return x, dx
    }
}

// inscribe returns the polygon through n points of the curve, with the unit
// 1/10000.
func inscribe(c Curve, n int) Polygon {
    out := make(Polygon, n)
    for i := range out {
        x, _ := c(2 * math.Pi * float64(i) / float64(n))
        out[i] = round(x)
    }
    return out
}
```

2. 当两条曲线的距离为$\delta$时，被积函数有一个峰值，高度约为$1/\delta^2$，宽度约为$\delta$。如果参数步长没有远小于$\delta$，该规则会漏掉峰值或把它计数多次。因此，当$\delta$接近步长时，误差迅速增大。
   对于多边形曲线，将曲线上的每个点沿直线移到多边形上参数相同的点。若$|x''| \leq C$且步长为$h$，则这条线段的长度至多为$Ch^2/8$。如果两条曲线的这些上界之和小于两条曲线间距，那么它们在变形过程中始终不相交，因此链接数相等。
:::

::: solution exr:oint-torus-fixed
1. 把从$f_A$到$f$的同伦提升到$\mathbb{R}^n$，起点取$x \mapsto Ax$。这样得到$F_t$，且$F_0(x) = Ax$。对$k \in \mathbb{Z}^n$，向量$F_t(x + k) - F_t(x)$属于$\mathbb{Z}^n$，并且关于$t$和$x$连续，所以对所有$t$它都是$Ak$。令$F = F_1$，$g(x) = F(x) - Ax$。则$g(x + k) = g(x)$。
2. 这个方程是 $x = (1 - A)^{-1}(g(x) - c)$。函数 $g$是连续且周期性的，因此是有界的。右边是从 $\mathbb{R}^n$到闭球的连续映射，并将该闭球映射到自身。根据布劳威尔不动点定理，它存在一个不动点。
3. 设$x$解关于$c$的方程，设$x' = x + k$解关于$c'$的方程。则$c' = F(x + k) - x - k = c + (A - 1)k$。因此，$c$和$c'$的解给出$T^n$的同一个点，当且仅当$c - c' \in (1 - A)\mathbb{Z}^n$。该子群在$\mathbb{Z}^n$中的指数为$|\det(1 - A)|$。所以不动点至少有这么多个。
4. 由@thm:oint-lefschetz-count可知，该和为$L(f) = L(f_A)$。$f_A$的所有$|\det(1 - A)|$个不动点都与$\det(1 - A)$同号。因此该和为$\det(1 - A)$。
:::

::: solution exr:oint-odd-euler
1. 设$V$是一个域，其零点只有有限个。域$-V$有相同的零点，且由@chk:oint-index知，每个指标都乘以$(-1)^m$。由@thm:oint-poincare-hopf知，两个和都等于$\chi(M)$。因此$\chi(M) = (-1)^m \chi(M)$，且当$m$为奇数时$\chi(M) = 0$。指标与定理都不需要定向。
2. 对角线是恒等映射的图像，所以由@thm:oint-lefschetz-count得$\Delta \cdot \Delta = L(\mathrm{id}) = \chi(M)$。当$m$为奇数时，子流形$\Delta$在$2m$维流形中是奇数维的。由@prop:oint-symmetry的第4部分得$\Delta \cdot \Delta = 0$。
3. 设$F_j$为映射$\phi_t$在$t = 2^{-j}$时的不动点集。映射$\phi_t$同伦于恒等映射，因此$L(\phi_t) = \chi(M) \neq 0$，且由@thm:lef-lefschetz知$F_j$非空。它是闭集，且$F_{j+1} \subseteq F_j$，因为$\phi_{2t} = \phi_t \circ \phi_t$。流形是紧致的，所以存在一点$x$属于所有$F_j$。该点对所有满足$r \in \mathbb{Z}$的$t = r \, 2^{-j}$都是$\phi_t$的不动点。这些数在$\mathbb{R}$中稠密，所以由连续性，$\phi_t(x) = x$对所有$t$成立。
:::

::: solution exr:oint-hopf-map
1. 纤维在$0$上是$L = \{(0, w) : |w| = 1\}$，在$\infty$上是$K = \{(z, 0) : |z| = 1\}$。圆盘
$$ D = \{ (e^{i\theta}\sin\varphi, \, \cos\varphi) : 0 \leq \varphi \leq \pi/2 \} \subset S^3 $$
有边界$K$。它仅在$L$处相交于$(0, 1)$。在那里，$D$的切空间是$z$平面，而$L$的切线是$(0, i)$。因此，该相交是横截的。从点$(1, -1)/\sqrt{2}$进行投影，该点位于$D$和$L$之外。由@prop:oint-linking-bound可知，链接数为$\pm 1$。*任意两条纤维。* 纤维是圆圈$e^{is}c$，具有$c \in S^3$。增长方向$s$是所有纤维的预像定向，或者没有定向，因为$S^2$是连通的。由@lem:oint-move-points可知，存在$S^2$的一个微分同胚族，可将$0$和$\infty$移动到两个给定的不同点，沿光滑路径$a_t \neq b_t$。$S^2$中的一条路径可提升为$S^3$中的一条路径，因为$p$是纤维丛。因此，$a_t$和$b_t$上方的纤维连续移动，并且彼此不相交。这些路径未填满$S^2$，由@thm:pou-sard可知，我们可以选择一个投影点，使得路径上没有任何纤维经过。因此，链接数保持不变。
2. 设$q^{-1}(a) = \{a_1, \dots, a_r\}$，符号为$\alpha_i$；设$q^{-1}(b) = \{b_1, \dots, b_s\}$，符号为$\beta_j$。$a$在$q \circ p$下的原像是纤维$p^{-1}(a_i)$的并。映射$dq$把纤维的法空间映到$T_aS^2$，并把定向乘以$\alpha_i$。所以$p^{-1}(a_i)$在$(q \circ p)^{-1}(a)$中的定向是$\alpha_i$乘以第1部分的定向。不相交并集上映射的度数是各部分度数之和。所有点$a_i$和$b_j$互不相同。因此环绕数为
$$ \sum_{i, j} \alpha_i \beta_j h = \Bigl( \sum_i \alpha_i \Bigr) \Bigl( \sum_j \beta_j \Bigr) h = d^2 h . $$
:::

::: solution exr:oint-cp2-maps
1. 缩放一个不动点，使一个坐标为$1$。则$[x^d, y^d, z^d] = [x, y, z]$表明，其他坐标每个都是$0$，或满足$x^{d-1} = 1$。有一个坐标不为$0$的点有$3$个，有两个的有$3(d - 1)$个，有三个的有$(d - 1)^2$个。总和是$d^2 + d + 1$。在坐标卡$z = 1$中，映射是$(x, y) \mapsto (x^d, y^d)$。在不动点处，它的导数是元素为$dx^{d-1}$和$dy^{d-1}$的对角矩阵，且每个元素都是$0$或$d$。所以$1 - df$是复矩阵，对角元素为$1$或$1 - d \neq 0$。它的实行列式为正，符号为$+1$。
2. 勒夫谢茨数为$L(f) = 1 + d + d^2$。对每个整数$d$，它都是奇数，所以不为$0$，由$f$有不动点。当$d \neq 0, -1$时，有$1 + d + d^2 \geq 3$。由@eq:oint-lefschetz，符号之和至少为$3$，所以至少有三个点。
3. 度数是$H^4$上的因子，即$d^2 \geq 0$。所以它不是$-1$。特别地，没有$\mathbb{C}P^2$的微分同胚反转定向。
:::

::: solution exr:oint-calugareanu
1. 设$q(s, t) = \int_0^1 x'(s + r(t - s)) \, dr$，它光滑。则$x(t) - x(s) = (t - s) q(s, t)$，且$q(s, s) = T(s)$。曲线没有重点，所以$q(s, t) \neq \mathbf{0}$对$s \leq t < s + \ell$成立。因此那里$e = q/|q|$，在$t = s$时也成立。在$t = s + \ell$附近有$x(t) - x(s) = (t - s - \ell) \, q(s + \ell, t)$，其中因子为负。所以$e = -q(s + \ell, t)/|q(s + \ell, t)|$，它光滑，在$t = s + \ell$处的值是$-T(s)$。
   由@eq:oint-gauss的计算，$e^*\sigma(\partial_s, \partial_t)$是$\operatorname{Wr}$的被积函数。集合$A$紧致，并恰好一次覆盖曲线的每一对不同点。所以积分有限，等于$4\pi \operatorname{Wr}$。
2. 我们有$c_\varphi = -\sin\varphi \, u + \cos\varphi \, T$，所以$c_\varphi \times c = T \times u$。因此
$$ c^*\sigma(\partial_s, \partial_\varphi) = \det(c, c_s, c_\varphi) = (T \times u) \cdot c_s = \cos\varphi \, \det(T, u, u') + \sin\varphi \, \det(T, u, T') . $$
在$|\varphi| \leq \pi/2$上的积分是$2\det(T, u, u')$，在$s$上的积分是$4\pi \operatorname{Tw}$。
3. 对于小的$\varepsilon$，数$\operatorname{lk}(K, K_\varepsilon)$与$\varepsilon$无关，且$4\pi \operatorname{Lk} = \int \lambda_\varepsilon^* \sigma$，其中
$$ \lambda_\varepsilon(s, t) = \frac{x(t) + \varepsilon u(t) - x(s)}{|x(t) + \varepsilon u(t) - x(s)|} . $$

*$|t - s| \geq h$的部分。* 那里$|x(t) - x(s)|$有正的最小值。所以当$\varepsilon \to 0$时，$\lambda_\varepsilon$及其导数一致收敛到$e$的导数。极限是$e^*\sigma$在这部分的积分。它与$4\pi \operatorname{Wr}$相差至多$C_1h$，因为$e^*\sigma$有界。

*条带。* 令$t = s + \varepsilon r$，其中$|r| \leq h/\varepsilon$。这保持定向。然后$\lambda_\varepsilon = G/|G|$，其中
$$ G(s, r) = r \, q(s, s + \varepsilon r) + u(s + \varepsilon r) . $$
被积函数是$\det(G, G_s, G_r)/|G|^3$，如@eq:oint-gauss的那样。对于小的$h$，向量$q$和$u$分别接近$T(s)$和$u(s)$，它们是正交单位向量。所以$|G| \geq (1 + |r|)/4$。$q(s, s + \varepsilon r)$关于$s$的导数有界，所以$|G_s| \leq C(1 + |r|)$。我们有$G_r = q + \varepsilon R$，其中$|R| \leq C(1 + |r|)$，且$G \times q = u \times q$。所以$|G \times G_r| \leq C(1 + \varepsilon(1 + |r|)^2)$。合起来，被积函数至多为
$$ C' \bigl( (1 + |r|)^{-2} + \varepsilon \bigr) . $$
项$\varepsilon$对积分的贡献至多为$2C'\ell h$。另一项在整个$r$上的积分有限，所以由控制收敛，可把当$\varepsilon \to 0$时的极限移到积分号内。在极限中，$G = rT + u$，其中$r = \tan\varphi$，$G$的方向是$\cos\varphi \, u + \sin\varphi \, T$，即第2部分的映射$c$，而$r$是从$-\infty$到$\infty$的映射，即从$-\pi/2$到$\pi/2$的$\varphi$。所以当$\varepsilon \to 0$时，条带上的积分与$4\pi \operatorname{Tw}$相差至多$C_2h$。

*结束。* 我们有$|4\pi \operatorname{Lk} - 4\pi \operatorname{Wr} - 4\pi \operatorname{Tw}| \leq (C_1 + C_2)h$，对所有小的$h$成立。所以公式成立。
4. 在平面内，行列式中的三个向量线性相关，所以$\operatorname{Wr} = 0$，且$\operatorname{Tw} = \operatorname{Lk}$是整数。一般情况下，只有$\operatorname{Lk}$是整数。只有$\operatorname{Wr}$由曲线$x$决定；$\operatorname{Lk}$和$\operatorname{Tw}$取决于带状框架。所以同一曲线上的所有带状框架，$\operatorname{Lk} - \operatorname{Tw}$的差都相同。Fuller 把这作为 writhe 的定义@fuller1971。
:::
