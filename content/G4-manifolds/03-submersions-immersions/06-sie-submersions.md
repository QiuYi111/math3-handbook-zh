---
title: 浸入与霍普夫映射
---

浸入映射$\pi \colon M \to N$局部上是投影$(\mathbf{x}, \mathbf{y}) \mapsto \mathbf{x}$。本节得出三个结论：存在局部截面、浸入映射是开映射、从$N$出发的光滑映射可在其$M$上检验。然后研究霍普夫映射$S^3 \to S^2$，这是一个纤维为圆圈的浸入映射。

## 局部截面

::: theorem thm:sie-submersion-sections (局部截面) {lean="none: the proof needs the inverse function theorem for manifolds, which Mathlib does not have"}
一个光滑映射$\pi \colon M \to N$是满射当且仅当每个点$p \in M$都位于光滑局部截面$\pi$的像中。这样的截面是一个定义在开集$V \ni \pi(p)$上的光滑映射$\sigma \colon V \to M$，满足$\pi \circ \sigma = \mathrm{id}_V$和$\sigma(\pi(p)) = p$。
:::

::: proof
设$\pi$为一个子浸没，且$p \in M$。由@cor:sie-local-forms可知，在$p$处存在坐标图$(U, \varphi)$，在$\pi(p)$处存在坐标图$(V_0, \psi)$，满足$\pi(U) \subseteq V_0$，在此坐标下有$\psi \circ \pi \circ \varphi^{-1}(\mathbf{x}, \mathbf{y}) = \mathbf{x}$，其中$\mathbf{x} \in \mathbb{R}^n$和$\mathbf{y} \in \mathbb{R}^{m-n}$。经平移后，得$\varphi(p) = \mathbf{0}$。将$U$缩小，使得$\varphi(U) = A \times B$成为关于$\mathbf{0}$的开球的乘积。由于$\psi(\pi(p)) = \mathbf{0}$位于$A$中，集合$V = \psi^{-1}(A)$是$\pi(p)$的一个开邻域。设
$$ \sigma(q) = \varphi^{-1}\big( \psi(q), \mathbf{0} \big) , \qquad q \in V . $$
它很光滑，$\sigma(\pi(p)) = \varphi^{-1}(\mathbf{0}) = p$，且$\psi(\pi(\sigma(q))) = \psi(q)$，所以$\pi(\sigma(q)) = q$。

反之，设$\sigma$是一个局部截面，且满足$\sigma(\pi(p)) = p$。由链式法则可知，$d\pi_p \circ d\sigma_{\pi(p)} = \mathrm{id}$在$T_{\pi(p)}N$上成立。因此，$d\pi_p$是满射的。
:::

@fig:sie-section显示了从$\mathbb{R}^2$到$\mathbb{R}$的满淹没$F(x, y) = x + y^2/4$的一个局部截面。该截面是一条通过$p$的曲线，它在$p$附近与每一条等值线恰好相交一次。

::: figure fig:sie-section {fig=g4-sie-section width=1.0}
局部截面。（a）满淹没$F(x, y) = x + y^2/4$的等值线$x + y^2/4 = c$，以及一条通过点$p = (0.5, 1)$的曲线$\sigma$，它与点$p$附近的每条等值线恰好相交一次，且满足$F(\sigma(c)) = c$。（b）$\sigma$的定义域，是包含$F(p) = 0.75$的一个区间。
:::

::: proposition prop:sie-open-map (满淹没是开映射。) {lean="none: the proof needs the theorem on local sections of a submersion, which this library has not stated yet"}
满淹没$\pi \colon M \to N$把开集映成开集。若$M$紧致且非空，$N$连通，则满淹没$\pi \colon M \to N$是满射，且$N$紧致。
:::

::: proof
设$W \subseteq M$为开集，且$p \in W$成立。取局部截面$\sigma \colon V \to M$满足$\sigma(\pi(p)) = p$。集合$\sigma^{-1}(W)$是开集，它包含$\pi(p)$，且包含于$\pi(W)$中，因为$q = \pi(\sigma(q))$蕴含$\sigma(q) \in W$。所以$\pi(W)$是开集。若$M$紧致，则$\pi(M)$紧致，因而在豪斯多夫空间$N$中是闭集，又是开集。若$N$连通且$M$非空，则$\pi(M) = N$。
:::

所以，不存在从非空紧致流形到$\mathbb{R}^n$的满淹没（$n \ge 1$），因为$\mathbb{R}^n$连通且不紧致。特别地，非空紧致流形上的每个光滑函数都有临界点，这也可由最大值的存在性得出。

## 从商空间出发的映射

满淹没的作用类似商映射，从它的目标空间出发的光滑映射可以在原空间上检验。

::: corollary cor:sie-characteristic (穿过满淹没的光滑映射) {lean="none: the proof needs the theorem on local sections of a submersion, which this library has not stated yet"}
设$\pi \colon M \to N$是满淹没，$P$是流形。

1. 映射$G \colon N \to P$是光滑的，当且仅当$G \circ \pi$是光滑的。
2. 若$F \colon M \to P$光滑且在每条纤维$\pi^{-1}(q)$上取常值，则存在唯一的平滑映射$G \colon N \to P$满足$G \circ \pi = F$。
:::

::: proof
若$G$光滑，则$G \circ \pi$也光滑。反之，设$G \circ \pi$光滑，且$q \in N$。由于$\pi$是满射，存在$p$使得$q = \pi(p)$。在$V \ni q$上取局部截面$\sigma$。在$V$上，$G = G \circ \pi \circ \sigma$，这是光滑映射的复合。因此$G$在每一点附近都光滑。

第二部分中，对任意满足$\pi(p) = q$的$p$，定义$G(q) = F(p)$。这与$p$的选择无关，因为$F$在纤维上取常值，且$G \circ \pi = F$成立。由于$\pi$是满射，$G$是唯一的这种映射，且由第一部分可知它是光滑的。
:::

商映射$\pi \colon S^2 \to \mathbb{R}P^2$是满淹没，因为由@prop:tgt-double-cover可知它是局部微分同胚。从$S^2$到$\mathbb{R}^6$的映射$F(x, y, z) = (x^2, y^2, z^2, xy, yz, zx)$在$\mathbf{p}$和$-\mathbf{p}$处取相同的值。由@cor:sie-characteristic可知，它给出一个光滑映射$G \colon \mathbb{R}P^2 \to \mathbb{R}^6$。

## 霍普夫映射

将$\mathbb{C}^2 = \mathbb{R}^4$中的点写成$(z_1, z_2)$，其中$z_1 = x_1 + i x_2$，$z_2 = x_3 + i x_4$；将$\mathbb{R}^3$中的点写成$(w, h)$，其中$w \in \mathbb{C}$，$h \in \mathbb{R}$。球面$S^3$是集合$|z_1|^2 + |z_2|^2 = 1$。**霍普夫映射**是
$$ H \colon S^3 \to S^2 , \qquad H(z_1, z_2) = \big( 2 z_1 \bar{z}_2, \; |z_1|^2 - |z_2|^2 \big) . $$ {#eq:sie-hopf}
它是多项式映射$\mathbb{R}^4 \to \mathbb{R}^3$的限制，因此在$S^3$上光滑。

::: proposition prop:sie-hopf-map (霍普夫映射) {lean="none: this library has not stated it yet"}
映射$H$的取值在$S^2$中，它是满淹没，且过$(z_1, z_2)$的纤维是圆$\{ (\lambda z_1, \lambda z_2) : |\lambda| = 1 \}$。
:::

::: proof
*取值在$S^2$中。* $|2 z_1 \bar{z}_2|^2 + (|z_1|^2 - |z_2|^2)^2 = (|z_1|^2 + |z_2|^2)^2 = 1$。

*一个坐标图中的公式。* 设$\varphi_N(w, h) = w/(1 - h)$为@eq:smf-stereographic在$S^2$去掉北极点$N = (0, 1)$上的球极坐标图，用复数表示。在$S^3$上，$1 - h = 1 - |z_1|^2 + |z_2|^2 = 2|z_2|^2$。因此在开集$\{ z_2 \ne 0 \} = H^{-1}(S^2 \setminus \{N\})$上，
$$ \varphi_N \circ H(z_1, z_2) = \frac{2 z_1 \bar{z}_2}{2 |z_2|^2} = \frac{z_1}{z_2} . $$ {#eq:sie-hopf-chart}
同样地，由$\varphi_S(w, h) = w/(1 + h)$和$1 + h = 2|z_1|^2$，我们在$\{ z_1 \ne 0 \}$上得到$\varphi_S \circ H = \bar{z}_2/\bar{z}_1$。

*纤维。* 首先，对$|\lambda| = 1$，有$H(\lambda z) = H(z)$，因为$\lambda \bar\lambda = 1$。设$H(z) = H(z')$。第三坐标和$|z_1|^2 + |z_2|^2 = 1$给出$|z_1| = |z_1'|$和$|z_2| = |z_2'|$。若$z_2 \ne 0$，由@eq:sie-hopf-chart得到$z_1/z_2 = z_1'/z_2'$，所以$z' = \lambda z$，其中$\lambda = z_2'/z_2$，且$|\lambda| = 1$。若$z_2 = 0$，则$z_2' = 0$，且$z' = \lambda z$，其中$\lambda = z_1'/z_1$。

*满射。* $H(1, 0) = N$，且对$a \in \mathbb{C}$，点$(a, 1)/\sqrt{1 + |a|^2}$由@eq:sie-hopf-chart映到$\varphi_N^{-1}(a)$。

*满淹没。* 设$z \in S^3$，且$z_2 \ne 0$。向量$\mathbf{v} = (-\bar{z}_2, \bar{z}_1)$和$i\mathbf{v}$在$\mathbb{R}^4$中都与$z$正交，因此它们位于$T_z S^3 = z^\perp$中。函数$f(z) = z_1/z_2$在$\mathbb{C}^2$的开集$z_2 \ne 0$上光滑，它沿向量$(a, b)$的导数为$(a z_2 - z_1 b)/z_2^2$。对$c \in \mathbb{C}$和向量$c\mathbf{v}$，这给出
$$ \frac{-c \bar{z}_2 z_2 - z_1 c \bar{z}_1}{z_2^2} = -\frac{c}{z_2^2} . $$
当$c$遍历$\mathbb{C}$时，这些值填满$\mathbb{C} = \mathbb{R}^2$。因此$\varphi_N \circ H$在$z$处的微分是满射，$H$在$z$处是满淹没。在满足$z_2 = 0$的点处，有$z_1 \ne 0$；用$\bar{z}_2/\bar{z}_1$做同样的计算，得到值$\bar{c}/\bar{z}_1^2$，它们也填满$\mathbb{C}$。
:::

纤维的方向$iz$是$z$处的第三个切向量，且$dH_z(iz) = 0$。在$T_zS^3$的正交基$iz, \mathbf{v}, i\mathbf{v}$下，$dH_z$的矩阵有一列为零，另外两列是长度为$2$的相互正交向量。

为了看清纤维，用球极投影映射$(x_1, x_2, x_3, x_4) \mapsto (x_1, x_2, x_3)/(1 - x_4)$把$S^3$去掉点$(0, i)$后投影到$\mathbb{R}^3$。$S^3$中的圆映射为$\mathbb{R}^3$中的圆；若它经过$(0, i)$，则映射为直线。过$N$的纤维是集合$\{ (e^{it}, 0) \}$，它映射为$(x_1, x_2)$平面上的单位圆。过南极的纤维是$\{ (0, e^{it}) \}$，它经过$(0, i)$，并映射为$x_3$轴。@fig:sie-hopf画出了这两条纤维，以及一个纬线上六个点处的纤维。每两条纤维恰好相扣一次：一条穿过另一条所围成的圆盘。

::: figure fig:sie-hopf {fig=g4-sie-hopf width=1.0}
霍普夫映射。（a）北极、南极，以及$S^2$以北$30^\circ$的纬线上的六个点。（b）它们在$S^3$中的纤维，用$\mathbb{R}^3$的球极投影画出。北极上方的纤维是单位圆，南极上方的纤维是竖直轴，其余六条位于以单位圆为中心的环面上。每两条都相扣。
:::

霍普夫映射是这一族中的第一个例子。球面$S^{2n+1} \subseteq \mathbb{C}^{n+1}$通过$z \mapsto [z]$满射到复射影空间，纤维仍是圆$\lambda z$。当$n = 1$时，$\mathbb{C}P^1$就是球面$S^2$，通过坐标图$z_1/z_2$，该映射为$H$。商映射$S^n \to \mathbb{R}P^n$是其实数类比，其纤维是由两点$\pm\mathbf{p}$组成的集合。

## 计算霍普夫映射的微分

下面的算法在$S^3$的随机点上数值检验该命题。

::: algorithm alg:sie-hopf (霍普夫映射的微分)
输入：$S^3$中的点$z = (z_1, z_2)$，以及步长$h$。

1. 以 $iz$、$\mathbf{v} = (-\bar{z}_2, \bar{z}_1)$、$i\mathbf{v}$作为 $T_zS^3$ 的基，表示为 $\mathbb{R}^4$ 中的向量。
2. 对于每个基向量$\mathbf{u}$，计算$dH_z(\mathbf{u}) = J\mathbf{u}$，其中$J$是多项式公式@eq:sie-hopf在$\mathbb{R}^4$处的$3 \times 4$雅可比矩阵，通过步长为$h$的中心差分法求得，如@alg:tgt-pushforward所示。
3. 将三个结果作为$3 \times 3$矩阵的列，通过@alg:sie-rank计算其奇异值。

输出：$dH_z$的矩阵及其奇异值。
:::

```go file=examples/G4/rank/rank.go region=hopf
// Hopf returns the Hopf map of the point (z1, z2) of S^3 in C^2: the point (2 z1 conj(z2), |z1|^2 - |z2|^2) of
// S^2 in C x R = R^3.
func Hopf(z1, z2 complex128) [3]float64 {
    w := 2 * z1 * cmplx.Conj(z2)
    a, b := cmplx.Abs(z1), cmplx.Abs(z2)
    return [3]float64{real(w), imag(w), a*a - b*b}
}

// HopfReal is the Hopf map as a map from R^4 to R^3, with z1 = x0 + i x1 and z2 = x2 + i x3. Its formula makes
// sense on all of R^4, so tangent.Jacobian can differentiate it.
func HopfReal(x []float64) []float64 {
    p := Hopf(complex(x[0], x[1]), complex(x[2], x[3]))
    return p[:]
}

// Fibre returns the point e^{it} (z1, z2) of the fibre of the Hopf map through (z1, z2).
func Fibre(z1, z2 complex128, t float64) (complex128, complex128) {
    e := cmplx.Exp(complex(0, t))
    return e * z1, e * z2
}

// TangentBasis returns an orthonormal basis of the tangent space of S^3 at (z1, z2), as vectors of R^4: the
// direction i z of the fibre, then w = (-conj(z2), conj(z1)) and i w, which span the complex line orthogonal to z.
func TangentBasis(z1, z2 complex128) [3][]float64 {
    vec := func(a, b complex128) []float64 { return []float64{real(a), imag(a), real(b), imag(b)} }
    w1, w2 := -cmplx.Conj(z2), cmplx.Conj(z1)
    return [3][]float64{vec(1i*z1, 1i*z2), vec(w1, w2), vec(1i*w1, 1i*w2)}
}

// HopfDifferential returns the 3 x 3 matrix of dH at (z1, z2) in the basis TangentBasis of the tangent space of
// S^3 and the standard basis of R^3.
func HopfDifferential(z1, z2 complex128) [][]float64 {
    x := []float64{real(z1), imag(z1), real(z2), imag(z2)}
    basis := TangentBasis(z1, z2)
    out := make([][]float64, 3)
    for i := range out {
        out[i] = make([]float64, 3)
    }
    for j, v := range basis {
        col := tangent.Pushforward(HopfReal, x, v, 1e-6)
        for i := 0; i < 3; i++ {
            out[i][j] = col[i]
        }
    }
    return out
}
```

在$S^3$的$200$个随机点上，检验得到$|H(z)| = 1$的误差在$10^{-12}$以内；$H$沿纤维$e^{it}z$为常数；奇异值为$2, 2, 0$，误差在$10^{-6}$以内。所以每一点的秩都是$2$，正如@prop:sie-hopf-map所述。

::: check chk:sie-submersions
1. 计算 $H(1/\sqrt{2}, i/\sqrt{2})$。
2. 投影 $\mathbb{R}^2 \to \mathbb{R}$、$(x, y) \mapsto x$在圆 $S^1$上的限制是否是子浸入？
3. 使用@prop:sie-open-map证明$S^2$不存在到$S^1 \times \mathbb{R}$的子浸入。
:::
