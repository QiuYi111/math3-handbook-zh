---
title: 驻点
---

对于凸函数，梯度为零的点是全局极小值点（@prop:cvxf-minimizers）。没有凸性时，这个关系就不成立，本节讨论梯度下降法还能保证什么。

## 不是极小值的临界点

费马法则说，对可微函数，若$x^*$是局部极小值点，则$\nabla f(x^*) = 0$（@thm:fermat-rn）。满足$\nabla f(x) = 0$的点称为临界点。费马法则的逆命题有两种失效方式，如@fig:ncvx-cubic所示。

函数$f(x) = x^3$有$f'(0) = 0$，但对$x < 0$而言$x^3 < 0$，对$x > 0$而言$x^3 > 0$。所以$0$是一个既非最小值也非最大值的临界点。函数$f(x) = x^4 - x^2$有$f'(x) = 2x(2x^2 - 1)$，共有三个临界点。点$0$是局部最大值，且$\pm 1/\sqrt2$是全局最小值点。从$0$出发、沿梯度方向移动的方法始终不动。

::: figure fig:ncvx-cubic {fig=c4-ncvx-cubic width=1}
非极值点的临界点。（a）$f(x) = x^3$有$f'(0) = 0$，且在$0$处变号，所以$0$不是局部极值点。（b）$f(x) = x^4 - x^2$的临界点是$0$，它是局部最大值点；以及$\pm 1/\sqrt2$，这两个点是全局最小值点，取值为$-\frac14$。
:::

在更多变量的情况下，存在第三类临界点，即鞍点，其中$f$在某些方向上上升而在其他方向上下降（@sec:ncvx-saddles）。在这里，我们不要求达到最小值。

::: definition def:ncvx-eps-stationary (ε-驻点)
设$f \colon \mathbb{R}^n \to \mathbb{R}$可微，且$\varepsilon > 0$。若$\lVert \nabla f(x) \rVert \le \varepsilon$，则点$x$称为$f$的**ε-驻点**。
:::

::: lean def:ncvx-eps-stationary
:::

一个ε-驻点不必接近临界点。函数$f(x) = \arctan x$以$-\pi/2$为下界，且$f'(x) = 1/(1 + x^2) > 0$，因此没有临界点。然而，每个满足$\lvert x \rvert \ge \sqrt{1/\varepsilon - 1}$的$x$都是ε-驻点。

## 梯度下降法找到一个ε-驻点

我们在每一步$t \in (0, 2/L)$重新陈述@thm:gdes-nonconvex-rate，将其转化为步数估计，其中$f_{\inf} = \inf f$。

::: theorem thm:ncvx-gd-stationary (梯度下降法可找到ε-驻点。)
设$f$为L-光滑（@def:cvxf-l-smooth）且有下界。设$x_{k+1} = x_k - t \nabla f(x_k)$，步长固定为$0 < t < 2/L$。则对每个$k \ge 1$，
$$ \min_{0 \le j < k} \lVert \nabla f(x_j) \rVert^2 \le \frac{f(x_0) - f_{\inf}}{k \, t (1 - L t/2)} . $$ {#eq:ncvx-gd-stationary}
取$t = 1/L$时，右边为$2L(f(x_0) - f_{\inf})/k$。于是对每个$\varepsilon > 0$，存在下标$j \le 2L(f(x_0) - f_{\inf})/\varepsilon^2$满足$\lVert \nabla f(x_j) \rVert \le \varepsilon$。
:::

::: lean thm:ncvx-gd-stationary
:::

证明思路同@thm:gdes-nonconvex-rate，而@exr:ncvx-gd-stationary-proof要求给出细节。

1. 由一步上界@eq:gdes-one-step（其中$g = \nabla f(x_j)$），每一步至少使$f$下降$t(1 - Lt/2) \lVert \nabla f(x_j) \rVert^2$。
2. 将这些界限相加，$j = 0, \dots, k - 1$的值会相互抵消，得到$f(x_k) \ge f_{\inf}$。
3. $k$个数的最小值不超过它们的平均值。计数时，取最小的整数$k > 2L(f(x_0) - f_{\inf})/\varepsilon^2$。

因子$t(1 - Lt/2)$在$t = 1/L$处最大，此时其值为$1/(2L)$。除了梯度之外，该定理对点$x_j$没有说明别的。

该方法在第一个ε-平稳迭代处停止：

::: algorithm alg:ncvx-gd-stationary (梯度下降法找到ε-驻点) {lean="none: the routine works with floating point numbers and a tolerance, and Mathlib has no specification for its output"}
输入：梯度$\nabla f$，起始点$x_0$，步长$t > 0$，容差$\varepsilon > 0$。
1. 对于$k = 0, 1, 2, \dots$：
2. | 令$g = \nabla f(x_k)$
3. | 若$\lVert g \rVert \le \varepsilon$，则返回$x_k$
4. | 令$x_{k+1} = x_k - t g$
:::

函数`GD`执行第2到第4行：

```go file=examples/C4/nonconvex/nonconvex.go region=gd-stationary
g := grad(x)
if Norm(g) <= eps {
    return x, k
}
for i := range x {
    x[i] -= t * g[i]
}
```

取函数$f(x, y) = \frac12 x^2 - \frac12 y^2 + \frac14 y^4$，见@sec:ncvx-saddles。在迭代点经过的区域上，取$L = 8$（@prop:ncvx-saddle-example），且$f_{\inf} = -\frac14$。从$(1, \frac12)$出发，此处$f = 0.390625$，上界为$2 \cdot 8 \cdot 0.640625 / \varepsilon^2 = 10.25/\varepsilon^2$。取$t = \frac18$，函数`GD`在$\varepsilon = 10^{-1}$、$10^{-2}$和$10^{-3}$时分别经过$18$、$35$和$52$步后停止，而对应的界为$1025$、$102500$和$1.025 \times 10^7$（`TestGDStationary`）。在极小点$(0, 1)$附近，Hessian 正定，收敛是线性的，约每位数需$17$步，而上界无法反映这一点。

## 这个界不能再改进

对于某个不利的函数和较小的$\varepsilon$，阶$1/\varepsilon^2$是每个只用函数值和梯度的方法所能达到的最好结果。Y. Carmon、J. C. Duchi、O. Hinder 和 A. Sidford 在2020年证明：对每个这样的方法，都存在一个高维空间中的 L-光滑函数，满足$f(x_0) - f_{\inf} \le \Delta$。在该函数上，该方法至少要计算$c L \Delta / \varepsilon^2$次梯度才能到达 ε-驻点[@carmon2020]。这里$c > 0$是绝对常数，且该结果对随机方法也成立。因此在一阶方法中，梯度下降法对这一目标是最优的，只差一个常数因子。

## 极限点

@thm:ncvx-gd-stationary的证明表明级数$\sum_j \lVert \nabla f(x_j) \rVert^2$收敛，所以$\nabla f(x_k) \to 0$。

::: proposition prop:ncvx-limit-points (极限点是临界点)
设$f$为 L-光滑且有下界，且$0 < t < 2/L$。梯度下降法取步长$t$时，其迭代点列的每个极限点都是$f$的临界点。
:::

::: proof
设$x_{k_i} \to \bar x$沿某个子列。由于$\nabla f(x_k) \to 0$，且$\nabla f$连续，所以$\nabla f(\bar x) = \lim_i \nabla f(x_{k_i}) = 0$。
:::

::: lean prop:ncvx-limit-points
:::

该命题并未说明迭代序列收敛。它们可能没有极限点，例如$\arctan x$所示。它们也可能有多个极限点。P.-A. Absil、R. Mahony 和 B. Andrews 描述了一种光滑函数，其形状像一顶帽子，在单位圆盘内部为正，在外部为零@absil2005。在该函数上，下降法的迭代序列会螺旋趋向于单位圆，且圆上的每一个点都是极限点。@sec:ncvx-pl给出了迭代序列收敛的条件，@sec:ncvx-saddles则询问这些迭代序列会找到哪些临界点。

::: check chk:ncvx-stationary
设$f(x) = \arctan x$。证明$f$是 L-光滑的，且$L = 3\sqrt3/8$。从$x_0 = 0$出发，取步长$t = 1$运行梯度下降法。为什么迭代点递减？为什么它们没有极限点？经过$k$步后，@eq:ncvx-gd-stationary给出什么？
:::
