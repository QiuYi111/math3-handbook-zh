---
title: 拟牛顿法和BFGS法
---

一个牛顿步需要海森矩阵和一个阶数为$n^3$的求解。本节的方法保持海森矩阵的一个近似$B_k$，并利用它们计算的梯度对其进行修正。

## 割线方程

写出$s_k = x_{k+1} - x_k$和$y_k = \nabla f(x_{k+1}) - \nabla f(x_k)$。然后写出$y_k = \int_0^1 \nabla^2 f(x_k + \theta s_k) s_k \, d\theta$，当$s_k$较短时，它接近$\nabla^2 f(x_{k+1}) s_k$。

::: definition def:qnwt-secant-equation (割线方程)
**割线方程**为 $B_{k+1}$
$$ B_{k+1} s_k = y_k . $$ {#eq:qnwt-secant}
一个**拟牛顿法**采用步骤 $x_{k+1} = x_k + t_k p_k$ 与 $B_k p_k = -\nabla f(x_k)$，其中每个 $B_{k+1}$ 是对称正定矩阵，并满足 @eq:qnwt-secant。
:::

::: lean def:qnwt-secant-equation
:::

在一元情况下，它使$b_{k+1}$成为$f'$（@exr:qnwt-secant-one-dim）的割线斜率。由于$s_k^{\mathsf T} y_k = s_k^{\mathsf T} B_{k+1} s_k$，拟牛顿法在每一步都需要$s_k^{\mathsf T} y_k > 0$。

## BFGS 更新公式

对于$n > 1$，割线方程无法确定$B_{k+1}$。我们选择一个二阶修正。

::: definition def:qnwt-bfgs (BFGS 更新公式)
设$B_k$为对称正定矩阵且$s_k^{\mathsf T} y_k > 0$。BFGS 更新公式为
$$ B_{k+1} = B_k - \frac{B_k s_k s_k^{\mathsf T} B_k}{s_k^{\mathsf T} B_k s_k} + \frac{y_k y_k^{\mathsf T}}{y_k^{\mathsf T} s_k} . $$ {#eq:qnwt-bfgs-b}
**BFGS方法**是具有这种更新规则的拟牛顿法。它以Broyden、Fletcher、Goldfarb和Shanno的名字命名，他们于1970年发现该方法[@broyden1970; @fletcher1970; @goldfarb1970; @shanno1970]。
:::

::: lean def:qnwt-bfgs
:::

它满足割线方程，因为$B_{k+1} s_k = B_k s_k - B_k s_k + y_k$。在满足该方程的对称矩阵中，$B_{k+1}^{-1}$在加权弗罗贝尼乌斯范数下最接近$B_k^{-1}$[@nocedal2006, 第6.1节]。下面我们将$s = s_k$、$y = y_k$和$\sigma_k = 1/(y^{\mathsf T} s)$写出来。

::: proposition prop:qnwt-bfgs-inverse (逆更新) {lean="none: the matrix identity for the inverse is long to check in Lean, and Mathlib has no BFGS results"}
设$B_k$为对称正定矩阵，$H_k = B_k^{-1}$和$s^{\mathsf T} y > 0$。则$B_{k+1}$为@eq:qnwt-bfgs-b的逆矩阵，其逆为
$$ H_{k+1} = (I - \sigma_k s y^{\mathsf T}) \, H_k \, (I - \sigma_k y s^{\mathsf T}) + \sigma_k s s^{\mathsf T} . $$ {#eq:qnwt-bfgs-h}
:::

::: proof
写出$\sigma = \sigma_k$和$V = I - \sigma y s^{\mathsf T}$，使得$H_{k+1} = V^{\mathsf T} H_k V + \sigma s s^{\mathsf T}$成立。由于$V y = 0$，我们得到$H_{k+1} y = s$，因此$H_{k+1} B_{k+1} s = H_{k+1} y = s$成立。现在设$s^{\mathsf T} B_k z = 0$。则$V B_k z = B_k z$和$B_{k+1} z = B_k z + \sigma (y^{\mathsf T} z) y$，所以
$$ H_{k+1} B_{k+1} z = V^{\mathsf T} z + \sigma (y^{\mathsf T} z) s = z . $$
向量$s$以及这些$z$张成$\mathbb{R}^n$，因为$s^{\mathsf T} B_k s > 0$。所以$H_{k+1} B_{k+1} = I$。
:::

用@eq:qnwt-bfgs-h时，步骤$p_k = -H_k \nabla f(x_k)$无需线性求解，每次更新需$O(n^2)$次运算。

::: proposition prop:qnwt-bfgs-positive (BFGS 保持正定性)
若$H_k$是对称正定矩阵且$s^{\mathsf T} y > 0$，则$H_{k+1}$为@eq:qnwt-bfgs-h的对称正定矩阵。
:::

::: proof
$H_{k+1}$具有对称性。设 $z \in \mathbb{R}^n$ 和 $w = (I - \sigma_k y s^{\mathsf T}) z = z - \sigma_k (s^{\mathsf T} z) y$。则
$$ z^{\mathsf T} H_{k+1} z = w^{\mathsf T} H_k w + \sigma_k (s^{\mathsf T} z)^2 . $$
两项均至少为$0$。若和为$0$，则$s^{\mathsf T} z = 0$且$w = 0$。但随后$w = z$，所以$z = 0$。
:::

::: lean prop:qnwt-bfgs-positive
:::

## 沃尔夫条件

回溯（@alg:gdes-backtracking）不会产生$s^{\mathsf T} y > 0$。另一个条件可以产生。设$p$为在$x$处的下降方向，使得$\varphi(t) = f(x + tp)$具有$\varphi'(0) = \nabla f(x)^{\mathsf T} p < 0$。

::: definition def:qnwt-wolfe (沃尔夫条件)
设 $0 < c_1 < c_2 < 1$。一个步长 $t > 0$满足 **Wolfe条件** 如果
$$ f(x + tp) \le f(x) + c_1 t \nabla f(x)^{\mathsf T} p , $$ {#eq:qnwt-armijo-w}
$$ \nabla f(x + tp)^{\mathsf T} p \ge c_2 \nabla f(x)^{\mathsf T} p . $$ {#eq:qnwt-curvature}
第一个是Armijo条件@eq:gdes-armijo，第二个是**曲率条件**。强Wolfe条件用$\lvert \nabla f(x + tp)^{\mathsf T} p \rvert \le c_2 \lvert \nabla f(x)^{\mathsf T} p \rvert$替代@eq:qnwt-curvature[@wolfe1969]。
:::

::: lean def:qnwt-wolfe
:::

曲率条件排除了过短的步长，此后$\varphi$仍急剧下降。在$s = tp$下，它给出$s^{\mathsf T} y = t (\varphi'(t) - \varphi'(0)) \ge (c_2 - 1) t \varphi'(0) > 0$。因此由@prop:qnwt-bfgs-positive可知，带有Wolfe步长的BFGS方法保持每一个$H_k$正定。通常取的常数是$c_1 = 10^{-4}$和$c_2 = 0.9$[@nocedal2006，第3.1节]。@fig:qnwt-wolfe展示了同时满足两个条件的步长。

::: figure fig:qnwt-wolfe {fig=c4-qnwt-wolfe width=0.8}
兰兰的沃尔夫步长法使用$\varphi(t) = 1 - 1.35 t + 1.8 t^2 - 0.85 t^3 + 0.125 t^4$，配合$c_1 = 0.1$（较大，以使线条可见）和$c_2 = 0.5$。曲率条件在$t < 0.220$处失效。虚线@eq:qnwt-armijo-w在$(1.578, 1.8)$上以及在$t > 3.422$处位于$\varphi$之下。阴影步长$[0.220, 1.578] \cup [1.8, 3.422]$得以保留。
:::

::: theorem thm:qnwt-wolfe-exists (存在沃尔夫步长) {lean="none: the proof needs a long argument with the intermediate value and mean value theorems"}
设$f$连续可微，$\nabla f(x)^{\mathsf T} p < 0$，且$\varphi(t) = f(x + tp)$在$(0, \infty)$上有下界。若$0 < c_1 < c_2 < 1$，则存在一个由正步长组成的开区间$t > 0$满足强 Wolfe 条件，从而也满足 Wolfe 条件。
:::

证明分为三个步骤 [@nocedal2006, 引理3.1]；@exr:qnwt-wolfe-exists-proof要求提供细节。

1. 直线$\ell(t) = \varphi(0) + c_1 t \varphi'(0)$无下界，且在$0^+$附近有$\varphi < \ell$。因此存在最小的$t' > 0$，满足$\varphi(t') = \ell(t')$。
2. 由中值定理可知，存在$t'' \in (0, t')$，满足$\varphi'(t'') = (\varphi(t') - \varphi(0))/t' = c_1 \varphi'(0)$。然后$c_2 \varphi'(0) < \varphi'(t'') < 0$。
3. 所以$t''$严格满足强沃尔夫条件，且由连续性可知，每个$t$在$t''$附近也严格满足强沃尔夫条件。

## 兰兰对沃尔夫条件进行线搜索

::: algorithm alg:qnwt-wolfe-search (强沃尔夫条件的线搜索) {lean="none: the routine works with floating point numbers, and Mathlib has no specification for its output"}
$\varphi(t) = f(x + tp)$ 和 $\varphi'$ 与 $\varphi'(0) < 0$，以及 $0 < c_1 < c_2 < 1$。
1. 设定$t_- = 0$和$t = 1$
2. 重复：
3. | 若@eq:qnwt-armijo-w不成立，或$t_- > 0$和$\varphi(t) \ge \varphi(t_-)$：返回 zoom$(t_-, t)$
4. | 若 $\lvert \varphi'(t) \rvert \le c_2 \lvert \varphi'(0) \rvert$: 返回 $t$
5. | 若 $\varphi'(t) \ge 0$: 返回 zoom$(t, t_-)$
6. | 集合 $t_- = t$ 和 $t = 2t$
7. 放大$(lo, hi)$：重复：
8. | 集合 $t = (lo + hi)/2$
9. | 若@eq:qnwt-armijo-w不成立或$\varphi(t) \ge \varphi(lo)$：设置$hi = t$
10. | 其他情况：若$\lvert \varphi'(t) \rvert \le c_2 \lvert \varphi'(0) \rvert$，返回$t$；若$\varphi'(t)(hi - lo) \ge 0$，设置$hi = lo$；设置$lo = t$
:::

搜索不断加倍 $t$，直到找到一个可接受的步长，然后将该区间减半。在缩放过程中，$lo$是迄今为止满足 @eq:qnwt-armijo-w的最佳步长。函数 `Wolfe` 在 `examples/C4/newton/` 中遵循该算法，并在完成 $60$ 次减半后停止。

诺塞达尔和赖特采用插值法选择试验步长 [@nocedal2006, 算法3.5和3.6]。在$(-1.2, 1)$中的罗森布鲁克函数沿$-\nabla f$，使用$c_1 = 10^{-4}$和$c_2 = 0.9$，函数`Wolfe`经过$12$次迭代后得到$t = 2^{-10}$（`TestWolfe`将其记录在日志中）。

## BFGS 方法

::: algorithm alg:qnwt-bfgs (BFGS 方法) {lean="none: the routine works with floating point numbers, and Mathlib has no specification for its output"}
$f$及其梯度，一个起始点$x_0$和一个容差$\varepsilon$。
1. 设定$x = x_0$、$H = I$和$g = \nabla f(x)$
2. 对于$k = 0, 1, 2, \dots$ while $\lVert g \rVert \ge \varepsilon$:
3. | 设集合 $p = -H g$，并由 $t$ 用 @alg:qnwt-wolfe-search 与 $c_1 = 10^{-4}$ 和 $c_2 = 0.9$ 求得
4. | 集合 $s = tp$、$x = x + s$、$y = \nabla f(x) - g$ 和 $g = \nabla f(x)$
5. | 若 $k = 0$，则设 $H = (s^{\mathsf T} y / y^{\mathsf T} y) \, I$
6. | 更新 $H$ 为 @eq:qnwt-bfgs-h
7. 返回 $x$
:::

第5步将$H_0$沿第一步的逆Hessian进行缩放 [@nocedal2006, 式(6.20)]。函数`BFGS`展开@eq:qnwt-bfgs-h：

```go file=examples/C4/newton/newton.go region=bfgs
sy := convex.Dot(s, y) // positive under the Wolfe conditions
if k == 0 {
    for i := range H { // scale H_0 = I to the size of the Hessian along s
        H[i][i] = sy / convex.Dot(y, y)
    }
}
sigma, Hy := 1/sy, matVec(H, y)
c := sigma*sigma*convex.Dot(y, Hy) + sigma
for i := range H { // H = (I − σ s yᵀ) H (I − σ y sᵀ) + σ s sᵀ
    for j := range H {
        H[i][j] += -sigma*(Hy[i]*s[j]+s[i]*Hy[j]) + c*s[i]*s[j]
    }
}
```

在$(-1.2, 1)$的 Rosenbrock 函数上，BFGS 用$33$步把$\lVert \nabla f \rVert$降到$10^{-8}$以下，用$34$步降到$10^{-10}$以下，其中函数$f$的取值里出现了$99$个不同的值。阻尼牛顿法需要$21$步，梯度下降需要$19435$步（`TestRosenbrock`）。

对于具有精确线搜索的严格凸二次函数，BFGS 方法最多在 $n$ 步内达到最小值。若需 $n$ 步，则 $B_n$ 是 Hessian 矩阵 [@nocedal2006, 第 6 章]（@fig:qnwt-bfgs）。

::: figure fig:qnwt-bfgs {fig=c4-qnwt-bfgs width=0.7}
兰兰在$z^{\mathsf T} B_k z = 1$上的椭圆，位于$\frac12 x^{\mathsf T} A x$，$A$的行$(6, 2)$与$(2, 3)$，来自$x_0 = (1, 1.5)$、$B_0 = I$，使用精确线搜索。$B_1$的特征值为$0.985$和$6.978$，且$B_2 = A$。由于$B_1 s_0 = A s_0$，$B_1$和$A$的椭圆在$s_0$线上相交（虚线）。
:::

较旧的DFP更新公式@davidon1959为@eq:qnwt-bfgs-h，结合$B$用于$H$和$y$，并交换$s$。它对修正不良矩阵的速度较慢@nocedal2006，第6.1节。对称秩一更新$B_{k+1} = B_k + v v^{\mathsf T} / (v^{\mathsf T} s)$$v = y - B_k s$满足secant方程，但可能丧失正定性（@exr:qnwt-sr1）。

## 超线性收敛

一个序列 $x_k \to x^*$ 具有 **超线性收敛**，当且仅当 $\lVert x_{k+1} - x^* \rVert / \lVert x_k - x^* \rVert \to 0$，其收敛速度快于任何线性速率。

::: proposition prop:qnwt-dennis-more (丹尼斯和莫雷) {lean="none: Mathlib has no results on superlinear convergence"}
设函数$f$二阶连续可导，且$x_{k+1} = x_k + p_k$满足$B_k p_k = -\nabla f(x_k)$和$p_k \ne 0$。设$x_k \to x^*$，其中$\nabla f(x^*) = 0$成立，且$\nabla^2 f(x^*)$为正定矩阵。则收敛性为超线性当且仅当
$$ \lim_{k \to \infty} \frac{\lVert (B_k - \nabla^2 f(x^*)) \, p_k \rVert}{\lVert p_k \rVert} = 0 . $$ {#eq:qnwt-dennis-more}
:::

我们不证明它@dennis1974。矩阵$B_k$不必收敛到海森矩阵；它们必须逐步变得正确。

::: theorem thm:qnwt-bfgs-superlinear (BFGS方法的收敛性) {lean="none: Mathlib has no convergence results for the BFGS method"}
对二阶连续可微的$f$使用BFGS法，采用Wolfe步长，$c_1 < \frac12$，且首先尝试步长$t = 1$。

1. 若水平集 $\{ x : f(x) \le f(x_0) \}$ 是凸的，且其上满足 $m I \preceq \nabla^2 f(x) \preceq M I$ 与 $m > 0$，则 $x_k$ 从每一个对称正定矩阵 $H_0$ 收敛至极小值点 $x^*$。
2. 若 $x_k \to x^*$，其中 $\nabla^2 f(x^*)$是正定的，且 $\nabla^2 f$在 $x^*$附近满足利普希茨条件，且 $\sum_k \lVert x_k - x^* \rVert < \infty$，则对所有充分大的 $k$有 $t_k = 1$，且收敛是超线性的。
:::

我们不给出证明 [@nocedal2006, 第6.5和第6.6定理]。在第1部分中，迭代收敛是线性的，因此第2部分中的级数是有限的，第2部分的证明验证了 @eq:qnwt-dennis-more。在罗森布罗克函数上，梯度范数从 $1.1$ 经过第 $26$ 步降至第 $33$ 步之后低于 $10^{-8}$（@fig:qnwt-rates）。对于非凸 $f$，BFGS尚无一般的全局结果。

::: check chk:qnwt-bfgs
在一元情况下，设$b_k = 2$、$s_k = 1$和$y_k = 3$。用@eq:qnwt-bfgs-b计算$b_{k+1}$，用@eq:qnwt-bfgs-h计算$h_{k+1}$。如果$y_k = -1$，会出什么问题？Wolfe线搜索的哪个条件会阻止这种情况？
:::
