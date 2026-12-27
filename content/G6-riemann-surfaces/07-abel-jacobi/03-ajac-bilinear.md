---
title: 双线性关系
---

本节由$\theta$和$\eta$的周期计算$\int_X \theta \wedge \eta$。对全纯微分，结果是周期之间的一个等式和一个不等式，它们导出周期矩阵。

## 公式

设$X$是亏格为$g$的紧黎曼面，带有典范同调基$a_1, b_1, \dots, a_g, b_g$。对闭$1$-形式$\theta$，记$A_i(\theta) = \int_{a_i} \theta$和$B_i(\theta) = \int_{b_i} \theta$。它们称为$\theta$的*A-周期*和*B-周期*。

::: theorem thm:ajac-bilinear (黎曼双线性关系) {lean="none: the proof integrates differentials over a canonical basis and uses the theorem of Stokes on the cut surface, and Mathlib has no differential forms on a manifold"}
1. 对于在$X$上的闭合复$1$-形式$\theta$和$\eta$，
$$ \int_X \theta \wedge \eta = \sum_{i=1}^g \big( A_i(\theta) B_i(\eta) - B_i(\theta) A_i(\eta) \big) . $$ {#eq:ajac-bilinear}
2. 对于$\omega, \omega' \in \Omega(X)$，和$\sum_i \big( A_i(\omega) B_i(\omega') - B_i(\omega) A_i(\omega') \big)$是$0$。
3. 对于$\omega \in \Omega(X)$与$\omega \neq 0$，
$$ \operatorname{Im} \sum_{i=1}^g \overline{A_i(\omega)} \, B_i(\omega) = \frac{i}{2} \int_X \omega \wedge \bar\omega > 0 . $$ {#eq:ajac-positivity}
:::

::: proof
1. 设$\eta_c$为@eq:ajac-dual-form的形式，定义$\theta' = \sum_j \big( A_j(\theta) \, \eta_{b_j} - B_j(\theta) \, \eta_{a_j} \big)$。$\eta_c$沿$a$的周期是$a \cdot c$。因此@eq:ajac-canonical-table给出$\int_{a_i} \theta' = A_i(\theta)$和$\int_{b_i} \theta' = - B_i(\theta) \, (b_i \cdot a_i) = B_i(\theta)$。形式$\theta$与$\theta'$具有相同的周期，所以$\theta - \theta' = dF$带有光滑函数$F$（@thm:sdf-period-map）。由斯托克斯定理得$\int_X dF \wedge \eta = \int_X d(F \eta) = 0$。故
$$ \int_X \theta \wedge \eta = \sum_j \Big( A_j(\theta) \int_X \eta_{b_j} \wedge \eta - B_j(\theta) \int_X \eta_{a_j} \wedge \eta \Big) , $$
并且由@eq:ajac-dual-form可知，右边的两个积分分别为$B_j(\eta)$和$A_j(\eta)$。

2. 在一张图表$\omega \wedge \omega' = f f' \, dz \wedge dz = 0$中。

3. $\bar\omega$的周期是$\omega$周期的共轭。因此第1部分得到$\int_X \omega \wedge \bar\omega = \sum_i (A_i \bar B_i - B_i \bar A_i) = - 2i \operatorname{Im} \sum_i \bar A_i B_i$，包含$A_i = A_i(\omega)$和$B_i = B_i(\omega)$。乘以$\frac{i}{2}$。结果由@thm:sdf-positivity可知为正数。
:::

第2和第3部分是**黎曼双线性关系**。在环面$\mathbb{C}/(\mathbb{Z} + i \mathbb{Z})$上，取第7.2节中的回路$a$和$b$，再取$\theta = dx$和$\eta = dy$。于是$\int_X dx \wedge dy = 1$，且$A(\theta) = B(\eta) = 1$和$B(\theta) = A(\eta) = 0$，这验证了@eq:ajac-bilinear中的符号。

## 切开曲面的图示

黎曼通过把曲面切开发现了这个公式。设回路$a_i, b_i$是$X$上的分段光滑曲线，它们把曲面切成一个具有$4g$条边的多边形$P$，如@fig:ajac-cut-open所示。它是单连通的，因此$\theta = dF$在$P$上成立，且由斯托克斯定理得$\int_X \theta \wedge \eta = \int_{\partial P} F \eta$。

$F$在$a_i$与$a_i^{-1}$的粘合点处的取值相差$B_i(\theta)$，在$b_i$与$b_i^{-1}$的粘合点处的取值相差$- A_i(\theta)$。所以这四条边给出$A_i(\theta) B_i(\eta) - B_i(\theta) A_i(\eta)$，而对$i$求和得到@eq:ajac-bilinear。@exr:ajac-cut-open给出了细节。

这个论证需要光滑曲线，而$X$与多边形之间的同胚只是连续的。我们的证明只使用回路的同调类。

::: figure fig:ajac-cut-open {fig=g6-ajac-cut-open width=0.62}
切开曲面$P$边界的一部分，带有边$a_i$、$b_i$、$a_i^{-1}$、$b_i^{-1}$。点$x$和$x'$是$X$上的同一点，$y$和$y'$也是。满足$dF = \theta$的函数$F$从$x$到$x'$增加了$B_i(\theta)$，从$y$到$y'$增加了$- A_i(\theta)$。
:::

## 周期矩阵

::: proposition prop:ajac-normalized (标准化基) {lean="none: the proof uses the bilinear relations of Riemann, which Mathlib does not have"}
映射$\Omega(X) \to \mathbb{C}^g$，$\omega \mapsto (A_1(\omega), \dots, A_g(\omega))$，是一个同构。因此$\Omega(X)$恰有一个基$\omega_1, \dots, \omega_g$，满足
$$ A_k(\omega_j) = \int_{a_k} \omega_j = \delta_{kj} . $$ {#eq:ajac-normalized}
:::

::: proof
如果所有$A_i(\omega)$都是$0$，则@eq:ajac-positivity的左边是$0$，因此$\omega = 0$。故该映射是单射的，且两个空间的维数均为$g$（@thm:hodg-dimension）。
:::

::: definition def:ajac-period-matrix (周期矩阵) {lean="none: the definition uses the periods of holomorphic differentials over a canonical basis, which Mathlib does not have"}
设$\omega_1, \dots, \omega_g$为$X$的一个标准同调基的归一化基@eq:ajac-normalized。$X$相对于这个同调基的**周期矩阵**是$g \times g$矩阵$Z$，其元素为$Z_{kj} = B_k(\omega_j) = \int_{b_k} \omega_j$。
:::

第一个指标对应循环，第二个指标对应微分。实际计算时，我们任取$\Omega(X)$的一组基$\omega'_1, \dots, \omega'_g$，计算矩阵$\mathcal{A} = (A_k(\omega'_j))$和$\mathcal{B} = (B_k(\omega'_j))$。若$\omega_j = \sum_i \omega'_i M_{ij}$是规范化基，则$\mathcal{A} M = I$，因此$M = \mathcal{A}^{-1}$且$Z = \mathcal{B} \mathcal{A}^{-1}$。

::: proposition prop:ajac-symmetric (对称) {lean="none: the proof uses the bilinear relations of Riemann, which Mathlib does not have"}
周期矩阵是对称的，$Z_{kj} = Z_{jk}$。
:::

::: proof
@thm:ajac-bilinear的第2部分对于$\omega_k$和$\omega_j$说明了$0 = \sum_i (\delta_{ik} Z_{ij} - Z_{ik} \delta_{ij}) = Z_{kj} - Z_{jk}$。
:::

::: proposition prop:ajac-positive (正虚部) {lean="none: the proof uses the bilinear relations of Riemann, which Mathlib does not have"}
实对称矩阵$\operatorname{Im} Z$是正定的。
:::

::: proof
设$t \in \mathbb{R}^g$，$t \neq 0$，且$\omega = \sum_j t_j \omega_j \neq 0$。则$A_k(\omega) = t_k$，$B_k(\omega) = \sum_j Z_{kj} t_j$。由@eq:ajac-positivity得$0 < \operatorname{Im} \sum_{k, j} t_k Z_{kj} t_j = t^{\mathsf T} (\operatorname{Im} Z) \, t$。
:::

当$g = 1$时，该矩阵是一个数$\tau$，满足$\operatorname{Im} \tau > 0$。它依赖于同调基。若$a' = pa + qb$，$b' = ra + sb$，且$ps - qr = 1$，则$\omega_1$沿$a'$和$b'$的周期分别为$p + q\tau$和$r + s\tau$，所以
$$ \tau' = \frac{s \tau + r}{q \tau + p} . $$ {#eq:ajac-change}
这是$\operatorname{SL}_2(\mathbb{Z})$在上半平面上的作用。

::: example ex:ajac-fifth-periods ($y^2 = x^5 - 1$的周期矩阵)
设$\zeta = e^{2\pi i/5}$，取$\omega'_1 = dx/y$、$\omega'_2 = x \, dx/y$以及$c_1, \dots, c_4$中@fig:ajac-hyperelliptic-basis所示的曲线。自同构$\rho(x, y) = (\zeta x, y)$满足$\rho^* \omega'_j = \zeta^j \omega'_j$。它把$c_k$映到下一段上的曲线，也就是$\pm c_{k+1}$。它保持相交数不变。设$\varepsilon = c_1 \cdot \rho(c_1) = \pm 1$。则对$k = 1, 2, 3$中的$c_{k+1} = \varepsilon \rho(c_k)$，可选择使其满足$c_k \cdot c_{k+1} = 1$。取$P_j = \int_{c_1} \omega'_j$，$t_j = \varepsilon \zeta^j$，得$\int_{c_k} \omega'_j = t_j^{k-1} P_j$，因此对$a_1 = c_1$，有$b_1 = c_2$、$a_2 = c_1 + c_3$和$b_2 = c_4$
$$ \mathcal{A} = \begin{pmatrix} P_1 & P_2 \\ (1 + t_1^2) P_1 & (1 + t_2^2) P_2 \end{pmatrix} , \qquad \mathcal{B} = \begin{pmatrix} t_1 P_1 & t_2 P_2 \\ t_1^3 P_1 & t_2^3 P_2 \end{pmatrix} . $$ {#eq:ajac-fifth-ab}
对$\omega'_1$，@eq:ajac-positivity中的正性条件为$|P_1|^2 \operatorname{Im}(2 t_1 + t_1^3) > 0$，且$\operatorname{Im}(2\zeta + \zeta^3) = 2 \sin 72^\circ - \sin 36^\circ > 0$。所以$P_1 \neq 0$，$\varepsilon = 1$。又由@prop:ajac-normalized知$\mathcal{A}$可逆，因此$P_2 \neq 0$。在$Z = \mathcal{B} \mathcal{A}^{-1}$中，数$P_j$相互抵消，于是
$$ Z = \begin{pmatrix} 2i \sin 36^\circ & \dfrac{1}{\zeta + \zeta^2} \\[2ex] \dfrac{1}{\zeta + \zeta^2} & - \zeta^4 \end{pmatrix} \approx \begin{pmatrix} 1.17557 \, i & -0.19098 - 0.58779 \, i \\ -0.19098 - 0.58779 \, i & -0.30902 + 0.95106 \, i \end{pmatrix} . $$ {#eq:ajac-fifth-matrix}
它是对称的。虚部具有正的迹 $2.12663$ 和正的行列式 $0.77254$，因此它是正定的。
:::

## 计算周期

在@eq:ajac-circle中的曲线$c_k$上，有$dx = - r_k \sin \varphi \, d\varphi$，因此消去因子$\sin \varphi$，得
$$ \int_{c_k} \frac{x^{j-1} \, dx}{y} = i \int_0^{2\pi} \frac{x^{j-1}}{s_k(x)} \, d\varphi , \qquad x = m_k + r_k \cos \varphi . $$ {#eq:ajac-circle-period}
被积函数是$w = e^{i \varphi}$在单位圆周围环域内的全纯函数。对这类函数，用$n$个等步长的梯形公式，其误差随$n$按几何级数衰减。

::: algorithm alg:ajac-periods ($y^2 = h(x)$的周期矩阵) {lean="none: the proof that the method is correct needs error bounds for the quadrature along the cycles, which Mathlib does not have"}
输入：$h$的互异根$e_1, \dots, e_N$，其中$N = 2g + 1$或$2g + 2$，并按第 7.2 节的编号排列；以及偶数个节点$n$。这个数如此之大，以至于第 1 步中的选择会跟随连续根$s_k$。

输出微分 $x^{j-1} dx/y$ 和 $Z$ 对应的矩阵 $\mathcal{A}$ 和 $\mathcal{B}$。

1. 对$k = 1, \dots, 2g$，计算$x_\nu = m_k + r_k \cos(2\pi\nu/n)$，其中$0 \leq \nu < n$，并求$q_k(x_\nu)$的平方根$s_\nu$。对$s_\nu$，其中$\nu \geq 1$，取与$s_{\nu - 1}$较近的那个根。
2. 若$k \geq 2$，由曲线$c_{k-1}$计算$u$，由$c_k$通过@eq:ajac-directions求得$v$。若$\operatorname{Im}(\bar u v) < 0$，将所有$s_\nu$的符号反转。
3. 设$C_{kj} = \frac{2 \pi i}{n} \sum_\nu x_\nu^{j-1}/s_\nu$等于$1 \leq j \leq g$。
4. $\mathcal{A}$的第$i$行是$C$中第$1, 3, \dots, 2i - 1$行之和，$\mathcal{B}$的第$i$行是$C$的第$2i$行。
5. 返回 $\mathcal{A}$、$\mathcal{B}$ 和 $Z = \mathcal{B} \mathcal{A}^{-1}$。
:::

程序包`periodmatrix`中的函数`Circles`执行第 1 步到第 3 步，其中$s_0$在根$e_{k+1}$处取值，$s_{n/2}$在根$e_k$处取值。

```go file=examples/G6/periodmatrix/periodmatrix.go region=circles
// Circles carries out steps 1 to 3 of the algorithm for y^2 = h(x). The
// slice e holds the 2g+1 or 2g+2 distinct roots of h, in the order of the
// text. Row k of the result holds the integrals of x^j dx/y, 0 <= j < g,
// along the curve over the segment from e[k] to e[k+1]. The signs are such
// that neighbours have the intersection number +1. The number n is even.
func Circles(e []complex128, n int) [][]complex128 {
    g := (len(e) - 1) / 2
    c := make([][]complex128, 2*g)
    var u complex128 // direction of the last curve at its end e[k]
    for k := range c {
        m, r := (e[k]+e[k+1])/2, (e[k+1]-e[k])/2
        x, s := make([]complex128, n), make([]complex128, n)
        for i := range x {
            x[i] = m + r*complex(math.Cos(2*math.Pi*float64(i)/float64(n)), 0)
            q := complex(1, 0)
            for l, root := range e {
                if l != k && l != k+1 {
                    q *= x[i] - root
                }
            }
            s[i] = cmplx.Sqrt(q)
            if i > 0 && cmplx.Abs(s[i]-s[i-1]) > cmplx.Abs(s[i]+s[i-1]) {
                s[i] = -s[i]
            }
        }
        sign := complex(1, 0)
        v := -1i * r * s[n/2]
        if k > 0 && imag(cmplx.Conj(u)*v) < 0 {
            sign = -1
        }
        u = sign * 1i * r * s[0]
        c[k] = make([]complex128, g)
        for i := range x {
            term := sign * complex(0, 2*math.Pi/float64(n)) / s[i]
            for j := range c[k] {
                c[k][j] += term
                term *= x[i]
            }
        }
    }
    return c
}
```

对根为$-1, 0, 1$的$y^2 = x^3 - x$，程序求得@eq:sdf-agm-period的周期$5.24411510\ldots$和$5.24411510\ldots \, i$，所以$Z = i$。对$y^2 = x^5 - 1$，它与@eq:ajac-fifth-matrix一致，误差在$10^{-12}$以内。

::: check chk:ajac-bilinear
1. 用循环$a = [0, 1]$和$b = [0, \tau]$，在$\mathbb{C}/(\mathbb{Z} + \tau\mathbb{Z})$上对$\theta = dz$和$\eta = d\bar z$检验@eq:ajac-bilinear。
2. 一个非零的$\omega \in \Omega(X)$能否只有实周期？它的所有 A-周期能否都是实数？
3. 一个程序返回$Z = \left( \begin{smallmatrix} i & 2 \\ 2 & -i \end{smallmatrix} \right)$。证明这并非周期矩阵。
:::
