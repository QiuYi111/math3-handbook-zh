---
title: 强凸性与 L-光滑性
---

凸性说明函数向上弯曲，但并未说明弯曲程度。第6至8章中各种方法的收敛速度取决于两个数值，这两个数值分别从下方和上方界定了$f$的曲率。

## 两个二次界

本节中$f \colon \mathbb{R}^n \to \mathbb{R}$可导。

::: definition def:cvxf-strongly-convex (强凸函数)
设 $\mu > 0$。当 $f(x) - \frac{\mu}{2} \lVert x \rVert^2$ 是凸函数时，函数 $f$ 以 $\mu$ 为模是**强凸函数**。
:::

::: lean def:cvxf-strongly-convex
:::

::: definition def:cvxf-l-smooth (L-光滑函数)
设 $L > 0$。函数 $f$是 **L-光滑** 的，当其梯度是利普希茨映射，常数为 $L$：对所有 $x, y$有 $\lVert \nabla f(x) - \nabla f(y) \rVert \le L \lVert x - y \rVert$。
:::

::: lean def:cvxf-l-smooth
:::

强凸函数是严格凸的。函数$\frac{\mu}{2} \lVert x \rVert^2$本身是强凸的，其模为$\mu$，且它是$\mu$-光滑的，因为它的梯度是$\mu x$。函数$e^x$在区间$\mathbb{R}$上是严格凸但不是强凸的，因为$e^x - \frac{\mu}{2} x^2$在$x < \log \mu$上的二阶导数为$e^x - \mu < 0$。它也不是 L-光滑的，因为$e^x$的增长速度比任何线性函数都快。

::: proposition prop:cvxf-strong-quadratic-bound (二次下界)
设 $f$ 是模为 $\mu$ 的强凸函数。则对所有 $x, y$
$$ f(y) \ge f(x) + \langle \nabla f(x), y - x \rangle + \frac{\mu}{2} \lVert y - x \rVert^2 . $$ {#eq:cvxf-strong-lower}
:::

::: proof
函数$g(x) = f(x) - \frac{\mu}{2} \lVert x \rVert^2$是凸函数，具有$\nabla g(x) = \nabla f(x) - \mu x$。由@eq:cvxf-first-order可知$g$。
$$ f(y) - \frac{\mu}{2} \lVert y \rVert^2 \ge f(x) - \frac{\mu}{2} \lVert x \rVert^2 + \langle \nabla f(x) - \mu x, y - x \rangle . $$
由于 $\lVert y \rVert^2 - \lVert x \rVert^2 - 2 \langle x, y - x \rangle = \lVert y - x \rVert^2$，这即是 @eq:cvxf-strong-lower。
:::

::: lean prop:cvxf-strong-quadratic-bound
:::

::: theorem thm:cvxf-descent-lemma (下降引理)
设$f$为L-光滑的。则对所有$x, y$
$$ f(y) \le f(x) + \langle \nabla f(x), y - x \rangle + \frac{L}{2} \lVert y - x \rVert^2 . $$ {#eq:cvxf-descent}
:::

::: proof
设 $\varphi(t) = f(x + t(y - x))$，因此 $\varphi'(t) = \langle \nabla f(x + t(y - x)), y - x \rangle$。由微积分基本定理，
$$ f(y) - f(x) - \langle \nabla f(x), y - x \rangle = \int_0^1 \langle \nabla f(x + t(y - x)) - \nabla f(x), y - x \rangle \, dt . $$
由柯西-施瓦茨不等式和利普希茨条件可知，被积函数至多为 $L t \lVert y - x \rVert^2$，且 $\int_0^1 L t \, dt = \frac{L}{2}$。
:::

::: lean thm:cvxf-descent-lemma
:::

**下降引理**无需凸性。@fig:cvxf-strong-smooth展示了两个界限的结合。在每一点$x$，一个既是$\mu$-强凸又L-光滑的函数图像，位于两条在$x$处相切的抛物线之间，这两条抛物线的曲率分别为$\mu$和$L$。

::: figure fig:cvxf-strong-smooth {fig=c4-cvxf-strong-smooth width=0.8}
函数$f(x) = \log(1 + e^x) + \frac{1}{10} x^2$在$\mu = 0.2$处强凸，且以$L = 0.45$为L-光滑。在$x = 1$处，其图像位于下抛物线@eq:cvxf-strong-lower与上抛物线@eq:cvxf-descent之间。两条抛物线均在$x = 1$处接触该图像，且在该点具有相同的切线，切线画得较细。
:::

这个名字源于第6章中对@eq:cvxf-descent的使用。取$y = x - \frac1L \nabla f(x)$，梯度下降的一步。然后
$$ f(y) \le f(x) - \frac1L \lVert \nabla f(x) \rVert^2 + \frac{1}{2L} \lVert \nabla f(x) \rVert^2 = f(x) - \frac{1}{2L} \lVert \nabla f(x) \rVert^2 . $$ {#eq:cvxf-sufficient-decrease}
所以每一步至少使 $f$ 降低 $\frac{1}{2L} \lVert \nabla f(x) \rVert^2$。下界给出了关于到最小值点的距离的对应结论。对 $y$ 最小化 @eq:cvxf-strong-lower 的右边：最小值在 $y = x - \frac{1}{\mu} \nabla f(x)$ 处取得，值为 $f(x) - \frac{1}{2\mu} \lVert \nabla f(x) \rVert^2$。所以强凸的 $f$ 满足
$$ f(x) - \inf f \le \frac{1}{2\mu} \lVert \nabla f(x) \rVert^2 \qquad \text{for all } x . $$ {#eq:cvxf-pl}
梯度小时，函数值接近最小值。结合@eq:cvxf-sufficient-decrease和@eq:cvxf-pl，便得到第六章中梯度下降的线性收敛速率：每一步至少消除差距$f(x) - \inf f$的分数$\mu / L$。

强凸函数恰好有一个最小值点。由@eq:cvxf-strong-lower可知，当$y$很大时，它至少像$\frac{\mu}{2} \lVert y \rVert^2$那样增长，因此是强制的；由@prop:ext-coercive-min知它有最小值，并由@prop:cvxf-minimizers知该最小值点唯一。

## Hessian 的界限

对于矩阵不等式，$A \preceq B$表示$B - A$是半正定的。

::: proposition prop:cvxf-hessian-bounds (用海森矩阵判断强凸性与光滑性) {lean="none: Mathlib has no Hessian test for convexity in several variables"}
设$f$属于类$C^2$，且设$0 < \mu \le L$。

1. 函数$f$以$\mu$为模是强凸的，当且仅当对所有$x$有$\mu I \preceq \nabla^2 f(x)$。
2. 若$f$是凸函数，则它是 L-光滑的，当且仅当对所有$x$有$\nabla^2 f(x) \preceq L I$。
:::

::: proof
1. $f(x) - \frac{\mu}{2} \lVert x \rVert^2$的海森矩阵是$\nabla^2 f(x) - \mu I$。应用@prop:cvxf-hessian-test。
2. 设 $\nabla^2 f(x) \preceq LI$。由于 $f$ 是凸函数，所以也有 $0 \preceq \nabla^2 f(x)$；因此 $\nabla^2 f(x)$ 的特征值位于 $[0, L]$ 内，其算子范数至多为 $L$。对映射 $\nabla f$ 应用 N2（@thm:mean-value-inequality）的中值不等式，其导数为 $\nabla^2 f$，可得 $\lVert \nabla f(x) - \nabla f(y) \rVert \le L \lVert x - y \rVert$。反之，若 $\nabla f$ 是 L-利普希茨的，则 $\lVert \nabla^2 f(x) v \rVert = \lim_{t \to 0} \lVert \nabla f(x + tv) - \nabla f(x) \rVert / t \le L \lVert v \rVert$，因此 $v^{\mathsf T} \nabla^2 f(x) v \le L \lVert v \rVert^2$。
:::

对二次函数$f(x) = \frac12 x^{\mathsf T} A x - b^{\mathsf T} x$，其中$A$是对称正定矩阵，其海森矩阵在每一点都是$A$。由 A1（@thm:rayleigh）中的瑞利定理，最佳常数为$\mu = \lambda_{\min}(A)$和$L = \lambda_{\max}(A)$。它们的比值$\kappa = L / \mu$是$A$的条件数。程序`Smoothness`（位于`examples/C4/convfn/`中）用`examples/C1/eigen`的幂法和反迭代法求出这两个常数。@fig:cvxf-level-sets展示了$\frac12 (x^2 + \kappa y^2)$的等值线，即长短轴比为$\sqrt{\kappa}$的椭圆。第六章表明，梯度下降需要约$\kappa$步才能把误差缩小一个固定倍数。第七章说明如何把它降到约$\sqrt{\kappa}$步。

::: figure fig:cvxf-level-sets {fig=c4-cvxf-level-sets width=0.95}
等值线$\frac12 (x^2 + \kappa y^2) = c$分别对应$\kappa = 1$、$10$和$100$。这里$\mu = 1$和$L = \kappa$。$\kappa = 1$的圆变为细长的椭圆，轴比为$\sqrt{10} \approx 3.2$和$10$。细长椭圆上某点的梯度几乎垂直于山谷方向，而不是沿着山谷方向。
:::

最小二乘法是后面各章贯穿使用的例子。对$f(x) = \frac12 \lVert Ax - b \rVert^2$，海森矩阵是$A^{\mathsf T} A$，其特征值是$A$的奇异值的平方（@thm:svd）。所以$L = \sigma_{\max}(A)^2$；当$A$满列秩时，$f$是强凸的，且$\mu = \sigma_{\min}(A)^2$。岭惩罚项加上$\frac{\lambda}{2} \lVert x \rVert^2$。它使两个常数都增大$\lambda$，所以对任意$A$函数都是强凸的，且$\kappa = (\sigma_{\max}^2 + \lambda) / (\sigma_{\min}^2 + \lambda)$。这里$\sigma_{\min}$是第$n$个奇异值；当秩小于$n$时，$0$。C3 数值线性代数分卷用矩阵分解处理同一问题。

## 梯度的余强制性质

对于一个凸且L-光滑的函数，其梯度具有比单调性更强的性质。第六章利用这一性质，在没有强凸性的情况下证明了梯度下降法的收敛速率。

::: proposition prop:cvxf-cocoercive (梯度的余强制性) {lean="none: the proof needs a chain of bounds on smooth convex functions that Mathlib does not have"}
设$f$为凸且L-光滑。则对所有$x, y$
$$ \langle \nabla f(x) - \nabla f(y), x - y \rangle \ge \frac1L \lVert \nabla f(x) - \nabla f(y) \rVert^2 . $$ {#eq:cvxf-cocoercive}
:::

::: proof
@exr:cvxf-cocoercive-proof。思路：$g(z) = f(z) - \langle \nabla f(x), z \rangle$是凸函数，且L-光滑，其最小值在$z = x$处。对点$y$处的$g$应用@eq:cvxf-sufficient-decrease。
:::

::: check chk:cvxf-strong-smooth
设 $f(x, y) = 2x^2 + 2xy + 2y^2$。求最佳常数 $\mu$ 和 $L$，以及条件数。下降引理对点 $p = (1, 0)$ 和 $q = (0, 0)$ 有何说明？
:::
