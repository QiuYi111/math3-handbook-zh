---
title: 形状算子的两个数值
---

设$S$为带有单位法向量场$\mathbf{N}$的定向正则曲面，设$W_{\mathbf{p}} = -d\mathbf{N}_{\mathbf{p}}$为其在$\mathbf{p}$（@def:gmap-shape-operator）处的形状算子。它是平面$T_{\mathbf{p}}S$上的自伴随映射，其特征值为主曲率$k_1 \ge k_2$（@def:gmap-principal-curvatures）。平面上的线性映射有两个与基无关的数值：其行列式和迹。

## 定义

::: definition def:gcv-gauss-curvature (高斯曲率)
**高斯曲率**在$S$处的$\mathbf{p}$为$K(\mathbf{p}) = \det W_{\mathbf{p}} = k_1 k_2$。
:::

::: lean def:gcv-gauss-curvature
:::

::: definition def:gcv-mean-curvature (平均曲率)
$S$在$\mathbf{p}$处的**平均曲率**是$H(\mathbf{p}) = \frac{1}{2}\operatorname{tr} W_{\mathbf{p}} = \frac{1}{2}(k_1 + k_2)$。
:::

::: lean def:gcv-mean-curvature
:::

一个点是椭圆的当且仅当 $K > 0$，是双曲的当且仅当 $K < 0$，是抛物的或平面的当且仅当 $K = 0$（@def:gmap-point-types）。当我们将 $\mathbf{N}$改为 $-\mathbf{N}$时，形状算子变为 $-W_{\mathbf{p}}$。$2 \times 2$矩阵的行列式在矩阵变号时不变，而迹会变。因此 $K$与方向无关，并在每条正则曲面上定义，无论是否定向。平均曲率随 $\mathbf{N}$改变符号，只有 $\lvert H \rvert$无需选择法向量即可定义。

相似变换$\mathbf{p} \mapsto \lambda\mathbf{p}$（其中$\lambda > 0$）把主曲率除以$\lambda$，半径为$\lambda r$的球面也是如此。因此，它把$H$除以$\lambda$，把$K$除以$\lambda^2$。平均曲率的单位是长度的倒数，高斯曲率的单位是面积的倒数。

## 图表中的公式

::: theorem thm:gcv-formulas (坐标图中的高斯曲率和平均曲率)
设$\mathbf{x}$为带有坐标法向量的坐标图，$E$、$F$、$G$和$e$、$f$、$g$为两个基本形式的系数。则
$$ K = \frac{eg - f^2}{EG - F^2} , \qquad H = \frac{eG - 2fF + gE}{2\,(EG - F^2)} . $$ {#eq:gcv-formulas}
两者都在图表像上是光滑函数。
:::

::: proof
由@thm:gmap-weingarten可知，矩阵$W$在基$\mathbf{x}_u$下的表示为$\mathbf{x}_v$，其$M^{-1}B$为$M$，@eq:ffm-matrix的$B$为@eq:gmap-matrix。矩阵$M^{-1}B$的行列式为$\det B/\det M = (eg - f^2)/(EG - F^2)$。由$M^{-1} = \frac{1}{EG - F^2}\begin{pmatrix} G & -F \\ -F & E \end{pmatrix}$可知，矩阵$M^{-1}B$的对角元素为$(Ge - Ff)/(EG - F^2)$和$(-Ff + Eg)/(EG - F^2)$，它们的和是$H$的两倍。这即是@eq:gmap-det-trace。六个系数是光滑且$EG - F^2 > 0$的，因此$K$和$H$也是光滑的。
:::

::: lean thm:gcv-formulas
:::

主曲率是二次方程的根，因此在它们相等处可能不光滑。我们可以从$K$和$H$中恢复它们。

::: proposition prop:gcv-principal-from-kh (由 K 和 H 求主曲率)
在每一点$H^2 \ge K$，等号恰好在脐点处成立，并且
$$ k_{1,2} = H \pm \sqrt{H^2 - K} . $$ {#eq:gcv-principal-from-kh}
所以$k_1$和$k_2$在$S$上是连续函数。它们在开集$H^2 > K$上是光滑的，该开集是由非脐点构成的点集。
:::

::: proof
$W_{\mathbf{p}}$的特征多项式是$\lambda^2 - (\operatorname{tr} W_{\mathbf{p}})\lambda + \det W_{\mathbf{p}} = \lambda^2 - 2H\lambda + K$。它的根是$k_1$和$k_2$，且它们是$H \pm \sqrt{H^2 - K}$。另外$H^2 - K = \frac14 (k_1 + k_2)^2 - k_1k_2 = \frac14 (k_1 - k_2)^2 \ge 0$，当且仅当$k_1 = k_2$时，它是$0$，在脐点（@def:gmap-umbilical）。函数$H$和$K$由@thm:gcv-formulas可知是光滑的，平方根在$[0, \infty)$上连续，在$(0, \infty)$上光滑，集合$H^2 > K$是开集。
:::

::: lean prop:gcv-principal-from-kh
:::

::: example ex:gcv-basic (五个表面)
1. 一个平面有$W = 0$，所以$K = H = 0$。
2. 半径为$r$的球面，带有向外法向量，具有$W = -\frac1r\,\mathrm{id}$（@ex:gmap-forms）。因此，$K = 1/r^2$和$H = -1/r$在所有点上成立。
3. 半径为$r$的圆柱，其向外法向量具有$k_1 = 0$和$k_2 = -1/r$。因此$K = 0$和$H = -1/(2r)$。
4. 双曲抛物面$z = (x^2 - y^2)/2$在原点处有$k_{1,2} = \pm 1$。因此那里$K = -1$，$H = 0$。
5. 由@eq:gcv-formulas可知，@eq:gmap-torus的环面有
$$ K = \frac{\cos v}{R\,(A + R\cos v)} , \qquad H = -\frac{A + 2R\cos v}{2R\,(A + R\cos v)} . $$ {#eq:gcv-torus}
:::

以向外法向量时，球面具有负的平均曲率。许多书籍在闭合曲面上选择向内法向量，因此球面具有$H = 1/r$。$H$的符号是约定，而$K$的符号不是。

## 电脑计算曲率

第五章的`examples/G3/surface`包利用中心差分计算两个基本形式。@eq:gcv-formulas随后给出$K$和$H$。

::: algorithm alg:gcv-curvatures (坐标图中的高斯曲率和平均曲率)
输入一个图表$\mathbf{x}$、一个点$(u, v)$和一个步长$h$。

1. 计算$E$、$F$、$G$，如@alg:ffm-coefficients所示；计算$e$、$f$、$g$，如@alg:gmap-principal所示。
2. 返回$K = (eg - f^2)/(EG - F^2)$和$H = (eG - 2fF + gE)/(2(EG - F^2))$。
:::

::: lean alg:gcv-curvatures
:::

```go file=examples/G3/surface/curvature.go region=curvatures
// Curvatures returns the Gauss curvature K = (eg - f^2) / (EG - F^2) and the mean curvature
// H = (eG - 2fF + gE) / (2(EG - F^2)) of x at (u, v), for the chart normal x_u x x_v / |x_u x x_v|. The six
// coefficients come from FirstForm and SecondForm with the step h. K does not depend on the normal; H changes sign
// with it.
func Curvatures(x Patch, u, v, h float64) (K, H float64) {
    E, F, G := FirstForm(x, u, v, h)
    e, f, g := SecondForm(x, u, v, h)
    det := E*G - F*F
    return (e*g - f*f) / det, (e*G - 2*f*F + g*E) / (2 * det)
}
```

与@alg:gmap-principal不同，此方法不需要开平方，所以脐点处不会出问题。该程序包测试了单位球面、半径为$2$的圆柱面，以及$v$的五个值处的环面。还测试了@ex:ffm-catenoid的悬链面和螺旋面、一个函数图形，以及半轴为$3$、$2$、$1$的椭球面。所有结果与精确值的误差都是$10^{-5}$或更小。

::: check chk:gcv-definitions
1. 在一点处，主曲率是$3$和$-1$。求$K$和$H$，并针对相反的法向量再次计算它们。
2. 在点 $K = 4$ 和 $H = -2$ 处。证明该点是脐点，并求 $W_{\mathbf{p}}$。
:::
