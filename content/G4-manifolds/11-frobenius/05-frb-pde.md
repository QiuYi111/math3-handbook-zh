---
title: 全微分方程
---

寻找一个函数 $u(x, y)$，满足 $u_x = yu$、$u_y = xu$ 和 $u(0, 0) = 1$。沿 $x$轴 $u_x = 0 \cdot u$，因此 $u(x, 0) = 1$。沿通过 $(x, 0)$且平行于 $y$轴的直线，$u_y = xu$得 $u(x, y) = e^{xy}$。该函数也满足 $u_x = y e^{xy} = yu$，因此它同时解了两个方程。对于接触平面，同样的方法在 @sec:frb-plane-fields中失败了：两种顺序得到不同的值。本节解释这种差异。

## 相容条件

设$f$和$g$在开集$W \subseteq \mathbb{R}^3$上光滑。全微分方程是系统
$$ \frac{\partial u}{\partial x} = f(x, y, u) , \qquad \frac{\partial u}{\partial y} = g(x, y, u) . $$ {#eq:frb-total}
经过$(x_0, y_0, u_0) \in W$的解是在$(x_0, y_0)$附近的光滑$u$，满足$u(x_0, y_0) = u_0$和@eq:frb-total。它的图形是一个曲面，其切平面就是下面这些平面：
$$ \theta = du - f \, dx - g \, dy . $$
反之，$\ker\theta$的积分曲面在每一点附近都是一个图形，因为$\partial/\partial u$不在$\ker\theta$中。所以解就是积分曲面。若$u$满足@eq:frb-total，则由链式法则得$u_{xy} = f_y + f_u u_y$和$u_{yx} = g_x + g_u u_x$。二者必须一致，所以
$$ f_y + f_u \, g = g_x + g_u \, f . $$ {#eq:frb-compatibility}

::: proposition prop:frb-total-equation (全微分方程) {lean="none: the proof needs the Frobenius theorem, which Mathlib does not have"}
系统@eq:frb-total通过$W$中的每一个点都有解，当且仅当@eq:frb-compatibility在$W$上成立。经过一个点的解在该点附近是唯一的。
:::

::: proof
若存在通过$(x_0, y_0, u_0)$的解，则上述计算在该点给出@eq:frb-compatibility。反之，用$df = f_x dx + f_y dy + f_u du$进行计算，并对$g$同样处理：
$$ d\theta = -df \wedge dx - dg \wedge dy , \qquad \theta \wedge d\theta = \big( f_y + f_u g - g_x - g_u f \big) \, dx \wedge dy \wedge du . $$
所以@eq:frb-compatibility给出$\theta \wedge d\theta = 0$，由@prop:frb-form-criterion可知$\ker\theta$是对合的。由@thm:frb-frobenius可知，经过每一点都有一个积分曲面，它是某个解的图形。

唯一性：在从$(x_0, y_0)$到$(x, y_0)$的线段上，解满足常微分方程$u' = f(t, y_0, u)$，在从$(x, y_0)$到$(x, y)$的线段上，它满足$u' = g(x, t, u)$。两者在给定初值条件下均有唯一解，因此$u(x, y)$被确定。
:::

唯一性的证明也是一种方法：先沿$x$求解，再沿$y$求解。当@eq:frb-compatibility不成立时，结果与求解顺序有关。示例包`examples/G4/frobenius`按两种顺序沿平面场进行，使用第五章的龙格-库塔流。

```go file=examples/G4/frobenius/frobenius.go region=surface
// Slope is the right side f(x, y, u) or g(x, y, u) of the total equation u_x = f, u_y = g.
type Slope func(x, y, u float64) float64

// lift returns the field (1, 0, f) or (0, 1, g) on R^3 whose integral curves run along x or along y and stay
// tangent to the plane field du = f dx + g dy.
func lift(h Slope, alongX bool) flow.Field {
    return func(p []float64) []float64 {
        v := h(p[0], p[1], p[2])
        if alongX {
            return []float64{1, 0, v}
        }
        return []float64{0, 1, v}
    }
}

// SolveXY returns u(a, b) from u(0, 0) = u0 by following the plane field first along the x-axis to (a, 0) and then
// along the line x = a to (a, b), with n Runge-Kutta steps on each leg.
func SolveXY(f, g Slope, u0, a, b float64, n int) float64 {
    p := flow.Flow(lift(f, true), []float64{0, 0, u0}, a, n)
    return flow.Flow(lift(g, false), p, b, n)[2]
}

// SolveYX returns u(a, b) by following the plane field first along the y-axis and then along the line y = b.
func SolveYX(f, g Slope, u0, a, b float64, n int) float64 {
    p := flow.Flow(lift(g, false), []float64{0, 0, u0}, b, n)
    return flow.Flow(lift(f, true), p, a, n)[2]
}
```

对于$u_x = yu$和$u_y = xu$，两种顺序都给出$u(1, 0.5) = e^{0.5} \approx 1.6487$，误差到$10^{-10}$，每段各用$200$步。对于接触平面$z_x = y$和$z_y = 0$，条件为$1 = 0$。先沿$x$时，程序给出$z(a, b) = 0$；先沿$y$时，给出$z(a, b) = ab$。@fig:frb-total-equation画出了第一个例子的解曲面。

::: figure fig:frb-total-equation {fig=g4-frb-total-equation width=1.0}
$u_x = yu$的解$u = e^{xy}$在$u_y = xu$到$(0, 0, 1)$之间的取值。(a) 在$\lvert x \rvert, \lvert y \rvert \le 1$之上的曲面，在若干点处画有曲面切平面$du = yu \, dx + xu \, dy$上的小方格。(b) 该方法的从$(0, 0, 1)$到$(1, 0.5)$上方点的两条路径：先沿$x$再沿$y$，以及先沿$y$再沿$x$。两条路径都终止于高度$e^{0.5}$。
:::

## 恰当形式

当$f$和$g$不依赖于$u$时，该系统说明平面上的$1$-形式$\omega = f \, dx + g \, dy$满足$du = \omega$。条件@eq:frb-compatibility化为$f_y = g_x$，即$d\omega = 0$。因此@prop:frb-total-equation说明：闭的$1$-形式在每一点附近都是恰当的。在星形开集上，庞加莱引理（@thm:drc-poincare-lemma）给出更强的结论：整个集合上存在解，即射线积分@eq:drc-ray-primitive。在$\mathbb{R}^2 \setminus \{0\}$上，角度形式是闭的，并且有局部原函数，但没有整体原函数。弗罗贝尼乌斯定理是局部的，从局部到整体的过渡是第十章的主题。

::: check chk:frb-pde
1. 系统$u_x = u$、$u_y = x$相容吗？
2. 用射线积分求解$u_x = 2x$、$u_y = 2y$，并利用$u(0, 0) = 0$。
3. 用证明中的方法求解$u_x = u$、$u_y = 0$，并利用$u(0, 0) = 2$。
:::
