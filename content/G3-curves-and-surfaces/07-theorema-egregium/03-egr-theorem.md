---
title: 绝妙定理
---

@sec:egr-compatibility的高斯方程通过克里斯托费尔符号给出高斯曲率，而这些符号来自第一基本形式。本节陈述这一结果，再用布里奥希发表的公式给出第二种证明，并把该公式分别用于正交坐标和等温坐标。

## 定理

::: theorem thm:egr-theorema-egregium (绝妙定理)
正则曲面的高斯曲率只取决于它的第一基本形式。在坐标图中，$K$是$E$、$F$、$G$及其一阶、二阶导数的函数。若$\boldsymbol{\varphi} \colon V \to \bar S$是开集$V \subseteq S$上的局部等距映射，则
$$ \bar K(\boldsymbol{\varphi}(\mathbf{p})) = K(\mathbf{p}) \quad\text{for all } \mathbf{p} \in V . $$ {#eq:egr-keeps-k}
:::

::: proof
由@eq:egr-gauss，$K = -\frac1E\big( (\Gamma^2_{12})_u - (\Gamma^2_{11})_v + \Gamma^1_{12}\Gamma^2_{11} + \Gamma^2_{12}\Gamma^2_{12} - \Gamma^1_{11}\Gamma^2_{12} - \Gamma^2_{11}\Gamma^2_{22} \big)$。由@prop:egr-christoffel-formulas，这些符号是$E$、$F$、$G$及其一阶导数的函数，因此$K$是$E$、$F$、$G$及其至二阶导数的函数。现在令$\mathbf{p} \in V$。如我们在@def:ffm-local-isometry之后所见，$\boldsymbol{\varphi}$是从包含$\mathbf{p}$的$V_0 \subseteq V$开邻域到$\bar S$的一个开集上的微分同胚。取$\mathbf{p}$处的一个图$\mathbf{x} \colon U \to V_0$。则$\bar{\mathbf{x}} = \boldsymbol{\varphi} \circ \mathbf{x}$是$\bar S$的一个图，且由@thm:ffm-isometry-criterion知，它具有与$\mathbf{x}$相同的$E$、$F$、$G$。因此，该公式在$\mathbf{x}^{-1}(\mathbf{p})$处对两个图给出相同的值，故$\bar K(\boldsymbol{\varphi}(\mathbf{p})) = K(\mathbf{p})$。
:::

这就是**高斯绝妙定理**。所以$K$是住在曲面上的居民所看到的曲面本身的性质。他们可以测量曲面上曲线的长度，并由此在任意坐标图中得到$E$、$F$、$G$，然后得到$K$。主曲率不是这样的性质：平面和圆柱在局部是等距的（@sec:ffm-isometries），但平面有$k_1 = k_2 = 0$，而圆柱有$k_2 = -1/r$。只有它们的乘积是固定的。@fig:egr-helicoid-catenoid展示了@prop:ffm-helicoid-catenoid这一族。这些曲面都在局部与彼此等距，且$K$在对应点处具有相同的值。

::: figure fig:egr-helicoid-catenoid {fig=g3-egr-helicoid-catenoid width=1.0}
$\mathbf{x}_t$是@eq:ffm-family在$t = 0$（悬链面）、$t = \pi/4$和$t = \pi/2$（螺旋面）时，在$0 \le u \le 2\pi$和$-1.2 \le v \le 1.2$上的一族曲面。颜色表示$K = -1/\cosh^4 v$，三个曲面相同。主曲率$\pm 1/\cosh^2 v$也相同，但其方向随着$t$的增长而转动。
:::

## 布里奥希公式

用高斯方程证明需要克里斯托费尔符号。布里奥希把$K$与$E$、$F$、$G$写进同一个公式，而这个公式的证明是该定理的第二个证明。

::: theorem thm:egr-brioschi (布里奥希公式)
在满足$D = EG - F^2$的一个图中，
$$ K = \frac{1}{D^2} \left( \begin{vmatrix} -\frac12 E_{vv} + F_{uv} - \frac12 G_{uu} & \frac12 E_u & F_u - \frac12 E_v \\ F_v - \frac12 G_u & E & F \\ \frac12 G_v & F & G \end{vmatrix} - \begin{vmatrix} 0 & \frac12 E_v & \frac12 G_u \\ \frac12 E_v & E & F \\ \frac12 G_u & F & G \end{vmatrix} \right) . $$ {#eq:egr-brioschi}
:::

::: proof
用记号$[\mathbf{a}, \mathbf{b}, \mathbf{c}]$表示以$\mathbf{a}$、$\mathbf{b}$、$\mathbf{c}$为行的行列式，其值为$\langle \mathbf{a}, \mathbf{b} \times \mathbf{c} \rangle$。图的法向量是$\mathbf{N} = \mathbf{x}_u \times \mathbf{x}_v / \sqrt{D}$，因为$\lvert \mathbf{x}_u \times \mathbf{x}_v \rvert^2 = EG - F^2$。所以由@eq:gmap-efg得$e = [\mathbf{x}_{uu}, \mathbf{x}_u, \mathbf{x}_v]/\sqrt{D}$，对$f$和$g$同样如此。由@eq:gcv-formulas，
$$ K = \frac{eg - f^2}{D} = \frac{[\mathbf{x}_{uu}, \mathbf{x}_u, \mathbf{x}_v]\,[\mathbf{x}_{vv}, \mathbf{x}_u, \mathbf{x}_v] - [\mathbf{x}_{uv}, \mathbf{x}_u, \mathbf{x}_v]^2}{D^2} . $$
设$P$和$Q$是两个矩阵。由$\det P \det Q = \det(PQ^{\mathsf T})$，$PQ^{\mathsf T}$是以$P$的各行为行、以$Q$的各行为行作内积得到的矩阵。取@eq:egr-second-products及其前面的四个乘积，便得到
$$ \begin{gathered} [\mathbf{x}_{uu}, \mathbf{x}_u, \mathbf{x}_v]\,[\mathbf{x}_{vv}, \mathbf{x}_u, \mathbf{x}_v] = \begin{vmatrix} \langle \mathbf{x}_{uu}, \mathbf{x}_{vv} \rangle & \frac12 E_u & F_u - \frac12 E_v \\ F_v - \frac12 G_u & E & F \\ \frac12 G_v & F & G \end{vmatrix} , \\[6pt] [\mathbf{x}_{uv}, \mathbf{x}_u, \mathbf{x}_v]^2 = \begin{vmatrix} \lvert \mathbf{x}_{uv} \rvert^2 & \frac12 E_v & \frac12 G_u \\ \frac12 E_v & E & F \\ \frac12 G_u & F & G \end{vmatrix} . \end{gathered} $$
这两个行列式对左上角元素都是线性的，而且该元素的余子式在两个行列式中都是$EG - F^2$。所以从两个左上角元素中同时减去$\lvert \mathbf{x}_{uv} \rvert^2$时，它们的差不变。第一个左上角元素变为$\langle \mathbf{x}_{uu}, \mathbf{x}_{vv} \rangle - \lvert \mathbf{x}_{uv} \rvert^2$，第二个变为$0$。剩下只需证明
$$ \langle \mathbf{x}_{uu}, \mathbf{x}_{vv} \rangle - \lvert \mathbf{x}_{uv} \rvert^2 = -\tfrac12 E_{vv} + F_{uv} - \tfrac12 G_{uu} . $$
$\langle \mathbf{x}_{uu}, \mathbf{x}_v \rangle = F_u - \frac12 E_v$在$v$中的导数是$\langle \mathbf{x}_{uuv}, \mathbf{x}_v \rangle + \langle \mathbf{x}_{uu}, \mathbf{x}_{vv} \rangle = F_{uv} - \frac12 E_{vv}$。$\langle \mathbf{x}_{uv}, \mathbf{x}_v \rangle = \frac12 G_u$在$u$中的导数是$\langle \mathbf{x}_{uvu}, \mathbf{x}_v \rangle + \lvert \mathbf{x}_{uv} \rvert^2 = \frac12 G_{uu}$。由于$\mathbf{x}_{uuv} = \mathbf{x}_{uvu}$由@thm:schwarz得出，两式之差即为结论。
:::

结果是**布里奥希公式**。它很长，但只需要$E$、$F$、$G$及其一阶、二阶导数和$3 \times 3$行列式的运算法则。在正交坐标中它变得简短得多。

::: theorem thm:egr-orthogonal (正交坐标中的 K)
如果 $F = 0$，那么
$$ K = -\frac{1}{2\sqrt{EG}} \left[ \left( \frac{E_v}{\sqrt{EG}} \right)_v + \left( \frac{G_u}{\sqrt{EG}} \right)_u \right] . $$ {#eq:egr-orthogonal}
:::

::: proof
当$F = 0$时，把两个行列式@eq:egr-brioschi沿第一行展开，得到
$$ \det{}_1 - \det{}_2 = -\tfrac12 (E_{vv} + G_{uu})\,EG + \tfrac14 \big( E_uG_uG + E_vG_vE + E_v^2G + G_u^2E \big) . $$
我们除以$D^2 = E^2G^2$：
$$ K = -\frac{1}{2EG} \left[ E_{vv} + G_{uu} - \frac{E_v^2}{2E} - \frac{E_vG_v}{2G} - \frac{E_uG_u}{2E} - \frac{G_u^2}{2G} \right] . $$
另一方面，令$W = \sqrt{EG}$。则$W_v/W = \frac12(E_v/E + G_v/G)$，所以$(E_v/W)_v = \frac1W\big(E_{vv} - \frac{E_v^2}{2E} - \frac{E_vG_v}{2G}\big)$。同样地$(G_u/W)_u = \frac1W\big(G_{uu} - \frac{E_uG_u}{2E} - \frac{G_u^2}{2G}\big)$。它们之和乘以$-1/(2W)$，等于上面的括号乘以$-1/(2EG)$。
:::

::: lean thm:egr-orthogonal
:::

::: theorem thm:egr-isothermal (等温坐标中的 K)
如果$E = G = \lambda$和$F = 0$，那么
$$ K = -\frac{\Delta (\log\lambda)}{2\lambda} , \qquad \Delta = \frac{\partial^2}{\partial u^2} + \frac{\partial^2}{\partial v^2} . $$ {#eq:egr-isothermal}
:::

::: proof
这里 $\sqrt{EG} = \lambda$、$E_v/\lambda = (\log\lambda)_v$ 和 $G_u/\lambda = (\log\lambda)_u$。所以 @eq:egr-orthogonal 是 $K = -\frac{1}{2\lambda}\big( (\log\lambda)_{vv} + (\log\lambda)_{uu} \big)$。
:::

::: lean thm:egr-isothermal
:::

由@thm:ffm-isothermal-existence，每一点都有一个等温坐标图，所以拉普拉斯公式适用于任何曲面。特别地，在等温坐标图中，恰好当$\log\lambda$满足$\Delta(\log\lambda) = 0$时$K = 0$，所以这类图中的平坦度量来自调和函数。

::: example ex:egr-sphere-stereo (球面的球极坐标表示)
立体投影图具有 $E = G = \lambda = 4/(1 + r^2)^2$ 与 $r^2 = u^2 + v^2$，以及 $F = 0$。因此 $\log\lambda = \log 4 - 2\log(1 + r^2)$。对于仅依赖于 $r$ 的函数 $h$，有 $\Delta h = \frac1r (r h')'$，和
$$ \Delta \log(1 + r^2) = \frac1r \left( \frac{2r^2}{1 + r^2} \right)' = \frac1r \cdot \frac{4r}{(1 + r^2)^2} = \frac{4}{(1 + r^2)^2} . $$
所以 $\Delta(\log\lambda) = -8/(1 + r^2)^2$，而 @eq:egr-isothermal得出 $K = \frac{8}{(1 + r^2)^2} \cdot \frac{(1 + r^2)^2}{8} = 1$。
:::

## 用计算机计算曲率

布里奥希公式给出一种算法，只需要度量。它需要二阶导数$E_{vv}$、$F_{uv}$和$G_{uu}$，这些导数由二阶差分得到。

::: algorithm alg:egr-brioschi (从度量出发求高斯曲率)
输入：定义在$U$上的函数$E$、$F$、$G$，一点$(u, v)$和一个步长$h$。

1. 在九个点$(u + ih, v + jh)$（其中$i, j \in \{ -1, 0, 1 \}$）处计算$E$、$F$、$G$。
2. 用中心差分计算一阶导数，并用二阶差分$(a_{+} - 2a_0 + a_{-})/h^2$和$(a_{++} - a_{+-} - a_{-+} + a_{--})/(4h^2)$计算$E_{vv}$、$G_{uu}$、$F_{uv}$。
3. 返回@eq:egr-brioschi的值。
:::

::: lean alg:egr-brioschi
:::

```go file=examples/G3/surface/intrinsic.go region=brioschi
// BrioschiK returns the Gauss curvature at (u, v) from E, F, G and their first and second derivatives, by
// Brioschi's formula. The derivatives are central differences with the step h, so the error is of order h^2
// plus the rounding error of the second differences, of order eps/h^2.
func BrioschiK(m Metric, u, v, h float64) float64 {
    s := sample(m, u, v, h)
    E, F, G := s[1][1][0], s[1][1][1], s[1][1][2]
    Eu, Fu, Gu := s.du(0, h), s.du(1, h), s.du(2, h)
    Ev, Fv, Gv := s.dv(0, h), s.dv(1, h), s.dv(2, h)
    Evv := (s[1][2][0] - 2*E + s[1][0][0]) / (h * h)
    Guu := (s[2][1][2] - 2*G + s[0][1][2]) / (h * h)
    Fuv := (s[2][2][1] - s[2][0][1] - s[0][2][1] + s[0][0][1]) / (4 * h * h)
    a := det3([3][3]float64{
        {-Evv/2 + Fuv - Guu/2, Eu / 2, Fu - Ev/2},
        {Fv - Gu/2, E, F},
        {Gv / 2, F, G},
    })
    b := det3([3][3]float64{
        {0, Ev / 2, Gu / 2},
        {Ev / 2, E, F},
        {Gu / 2, F, G},
    })
    d := E*G - F*F
    return (a - b) / (d * d)
}

func det3(m [3][3]float64) float64 {
    return m[0][0]*(m[1][1]*m[2][2]-m[1][2]*m[2][1]) -
        m[0][1]*(m[1][0]*m[2][2]-m[1][2]*m[2][0]) +
        m[0][2]*(m[1][0]*m[2][1]-m[1][1]*m[2][0])
}
```

$h$的选择很重要。由泰勒级数，二阶差分有阶为$h^2$的误差。它们还把阶为$\varepsilon \approx 10^{-16}$的舍入误差除以$h^2$。表格给出了环面度量（$E = (2 + 0.8\cos v)^2$，$F = 0$，$G = 0.64$）在$(0.3, 2.0)$处`BrioschiK`的误差。

| $h$ | $10^{-1}$ | $10^{-2}$ | $10^{-3}$ | $10^{-4}$ | $10^{-5}$ | $10^{-6}$ |
|---|---|---|---|---|---|---|
| 误差 | $7.0 \cdot 10^{-4}$ | $7.0 \cdot 10^{-6}$ | $7.0 \cdot 10^{-8}$ | $6.9 \cdot 10^{-9}$ | $8.2 \cdot 10^{-7}$ | $2.1 \cdot 10^{-4}$ |

对每个因子$10$，在$h$中误差按$100$减小，直到$h = 10^{-3}$；而在$10^{-4}$以下，误差按$\varepsilon/h^2$增长。最佳步长在$\varepsilon^{1/4} \approx 10^{-4}$附近。程序包中的检验用这种方法对$E = G = 1/v^2$的半平面、极平面、球面和马鞍面计算$K$，还对球面、环面、悬链面、螺旋面和椭球面的诱导度量进行检查，并与@alg:gcv-curvatures比较。结果都在$10^{-4}$以内一致。

::: check chk:egr-theorem
1. 使用@eq:egr-orthogonal求$E = 1$、$F = 0$、$G = r^2$情形下的$K$。
2. 一个图表有$E = G = e^{2\mu(u, v)}$和$F = 0$。用$\mu$写出$K$。对于哪一个$\mu$，有$K = 0$？
:::
