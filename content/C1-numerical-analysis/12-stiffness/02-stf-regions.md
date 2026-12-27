---
title: 测试方程与稳定性区域
---

线性化@eq:stf-linearized将稳定性问题归结为线性系统$e' = J e$。如果$J$可对角化，作变量替换可将这样的系统拆分为标量方程$w' = \lambda w$，每个特征值对应一个。因此，我们先针对单个标量方程研究一种方法。

::: definition def:stf-test-equation (测试方程)
Dahlquist的**测试方程**是
$$ y' = \lambda y , \qquad y(0) = 1 , \qquad \lambda \in \mathbb{C} , $$ {#eq:stf-test}
解为$y(t) = e^{\lambda t}$。当$\operatorname{Re} \lambda < 0$时，它衰减。
:::

::: lean def:stf-test-equation
:::

数$\lambda$是复数，因为实矩阵也可以有复特征值，例如振子的$\pm i \omega$。对@eq:stf-test采用步长$h$的方法，其结果只通过乘积$z = h \lambda$依赖于$h$和$\lambda$。当精确解衰减时，我们希望计算出的值也衰减，或至少保持有界。

## 稳定性函数

::: theorem thm:stf-stability-function (龙格-库塔方法的稳定性函数)
设龙格-库塔方法的表为$A$、$b$、$c$，有$s$个阶段，并令$\mathbb{1} = (1, \dots, 1)^{T} \in \mathbb{R}^{s}$。该方法在@eq:stf-test上从$y_0$出发走一步，得到$y_1 = R(z) \, y_0$，其中$z = h \lambda$，只要$I - z A$可逆。
$$ R(z) = 1 + z \, b^{T} (I - z A)^{-1} \mathbb{1} = \frac{\det (I - z A + z \mathbb{1} b^{T})}{\det (I - z A)} . $$ {#eq:stf-stability-function}
因此$R$是有理函数，其分子和分母的次数至多为$s$。对于显式方法，$R$是次数至多为$s$的多项式。如果方法的阶为$p$，则当$z \to 0$时$R(z) = e^{z} + O(z^{p + 1})$。
:::

::: proof
记@eq:osm-runge-kutta的阶段为$K_i = h k_i$。在$f(t, y) = \lambda y$上它们满足$K_i = z (y_0 + \sum_j a_{ij} K_j)$，即$(I - z A) K = z y_0 \mathbb{1}$。于是$y_1 = y_0 + b^{T} K = (1 + z b^{T} (I - z A)^{-1} \mathbb{1}) \, y_0$。对于第二种形式，对$M = I - z A$、$u = z \mathbb{1}$和$v = b$使用矩阵行列式引理$\det (M + u v^{T}) = \det M \, (1 + v^{T} M^{-1} u)$即得商式。每个行列式都是关于$z$的次数至多为$s$的多项式，因为每个元素的次数至多为1。对于显式方法，$A$是严格下三角矩阵，所以$\det (I - z A) = 1$。阶为$p$的方法在光滑问题@eq:stf-test上、固定$\lambda$时，局部误差为$O(h^{p + 1})$。由于$y(h) = e^{z}$，这给出$R(z) - e^{z} = O(z^{p + 1})$。
:::

::: lean thm:stf-stability-function
:::

::: definition def:stf-stability-function (稳定性函数)
@eq:stf-stability-function的有理函数$R$是龙格-库塔方法的**稳定性函数**。
:::

::: lean def:stf-stability-function
:::

对于显式欧拉法，$R(z) = 1 + z$，即@eq:stf-euler-factor，其中$z = -50 h$。对于隐式欧拉法，$R(z) = 1/(1 - z)$；对于梯形法，$R(z) = (1 + z/2)/(1 - z/2)$。对于有$s$个阶段、阶为$p = s \le 4$的显式方法，多项式$R$与$e^{z}$相差$z^{s}$的高阶项，所以它是泰勒多项式$1 + z + \dots + z^{s}/s!$。对于RK4，这就是
$$ R(z) = 1 + z + \frac{z^{2}}{2} + \frac{z^{3}}{6} + \frac{z^{4}}{24} . $$ {#eq:stf-rk4}
该程序对任意表计算$R(z)$。它用高斯消元法求解复线性方程组$(I - z A) k = \mathbb{1}$，并形成$1 + z \, b^{T} k$。

```go file=examples/C1/stiff/stiff.go region=stability-function
s := len(m.B)
M := make([][]complex128, s) // I - zA
one := make([]complex128, s)
for i := range M {
    M[i] = make([]complex128, s)
    for j := range M[i] {
        M[i][j] = -z * complex(m.A[i][j], 0)
    }
    M[i][i]++
    one[i] = 1
}
k := csolve(M, one) // the stages: (I - zA) k = 1
r := complex(1, 0)
for i := range k {
    r += z * complex(m.B[i], 0) * k[i]
}
return r
```

## 绝对稳定区域

::: definition def:stf-region (绝对稳定区域)
具有稳定性函数$R$的龙格-库塔方法的**绝对稳定区域**是
$$ \mathcal{S} = \{ z \in \mathbb{C} : \lvert R(z) \rvert \le 1 \} . $$ {#eq:stf-region}
对于线性多步法@eq:lmm-method，$\mathcal{S}$是满足$\alpha_k - z \beta_k \ne 0$的那些$z$的集合，其中多项式$\rho(\zeta) - z \sigma(\zeta)$满足@def:lmm-root-condition中的根条件。
:::

::: lean def:stf-region
:::

对于$z \in \mathcal{S}$，值$y_n = R(z)^{n}$保持有界。当$\lvert R(z) \rvert > 1$时，它们按$\lvert R(z) \rvert^{n}$增长，而精确解可能衰减。@sec:stf-multistep-regions解释了多步方法的情形。本章的图在网格上计算$\mathcal{S}$：程序在每个网格点上计算一个测试，并把区域边界画成$\lvert R \rvert = 1$的等值线。

```go file=examples/C1/stiff/stiff.go region=region-grid
g := make([][]bool, ny)
for j := range g {
    g[j] = make([]bool, nx)
    y := y0 + float64(j)*(y1-y0)/float64(ny-1)
    for i := range g[j] {
        x := x0 + float64(i)*(x1-x0)/float64(nx-1)
        g[j][i] = stable(complex(x, y))
    }
}
return g
```

@fig:stf-rk-regions给出了五种显式方法的区域。显式欧拉法的区域是圆盘$\lvert 1 + z \rvert \le 1$，圆心为$-1$，半径为1。五个区域都是有界的（多项式必然如此），并且随阶段数缓慢增大：在负实轴上它们分别达到$-2$、$-2$、$-2.51$、$-2.79$和$-3.31$。RK3和RK4包含虚轴上的一段，分别到$\sqrt{3}$和$2 \sqrt{2}$，这对无阻尼振荡很重要。显式欧拉法和Heun法除0外不包含虚轴上的任何点，因为$\lvert 1 + i y \rvert^{2} = 1 + y^{2}$和$\lvert 1 + i y - y^{2}/2 \rvert^{2} = 1 + y^{4}/4$。

::: figure fig:stf-rk-regions {fig=c1-stf-rk-regions width=0.8}
显式欧拉法、Heun法、RK3、RK4和五阶Dormand-Prince法的绝对稳定区域（阴影）。它们在负实轴上分别止于$-2$、$-2$、$-2.51$、$-2.79$和$-3.31$。Dormand-Prince法的区域在$0.95 \pm 3.6 i$附近有两个小岛，并且不包含RK4的区域。
:::

## 线性系统

标量区域决定了矩阵可对角化的线性系统的稳定性。这里$\kappa(V) = \lVert V \rVert_2 \lVert V^{-1} \rVert_2$是$V$的条件数。

::: proposition prop:stf-linear-system (线性系统的稳定性) {lean="none: the proof needs the spectral norm of the matrix V and its condition number, and it is long"}
设$J = V \Lambda V^{-1}$，其中$\Lambda = \operatorname{diag}(\lambda_1, \dots, \lambda_m)$，并对$y' = J y$以步长$h$应用龙格-库塔方法。则
$$ \lVert y_n \rVert_2 \le \kappa(V) \, \max_i \lvert R(h \lambda_i) \rvert^{n} \, \lVert y_0 \rVert_2 . $$ {#eq:stf-system-bound}
特别地，如果 $h \lambda_i \in \mathcal{S}$ 对所有 $i$ 成立，则 $\lVert y_n \rVert_2 \le \kappa(V) \lVert y_0 \rVert_2$ 对所有 $n$ 成立。
:::

::: proof
设$w = V^{-1} y$。该方法与变量的线性变换可交换：如果$k_1, \dots, k_s$是从$y_n$出发、求解$y' = J y$的各阶段，那么$V^{-1} k_i$是从$V^{-1} y_n$出发、求解$w' = \Lambda w$的各阶段。这是因为@eq:osm-runge-kutta的每个阶段方程关于阶段和值都是线性的。方程组$w' = \Lambda w$是$m$个测试方程，每个分量对应一个。因此$w_{n, i} = R(h \lambda_i)^{n} w_{0, i}$，且$\lVert w_n \rVert_2 \le \max_i \lvert R(h \lambda_i) \rvert^{n} \lVert w_0 \rVert_2$。于是$\lVert y_n \rVert_2 = \lVert V w_n \rVert_2 \le \lVert V \rVert_2 \lVert w_n \rVert_2$，$\lVert w_0 \rVert_2 \le \lVert V^{-1} \rVert_2 \lVert y_0 \rVert_2$。
:::

对于正规矩阵，$V$是酉矩阵，且$\kappa(V) = 1$。对于远离正规的矩阵，因子$\kappa(V)$可能很大；特征值能反映大$n$时的行为，但不能反映暂态增长。大刚性系统的一个典型来源是直线法。把$[0, 1]$上的$u_t = u_{xx}$连同两端的$u = 0$替换为网格上的值$u_i(t) \approx u(i \Delta x, t)$，其中$\Delta x = 1/(N + 1)$，并在$x$中取二阶差分：
$$ u_i' = \frac{u_{i - 1} - 2 u_i + u_{i + 1}}{\Delta x^{2}} \qquad (i = 1, \dots, N) , $$ {#eq:stf-heat}
具有$u_0 = u_{N + 1} = 0$。该系统的矩阵是对称的，其特征值为
$$ \lambda_k = -\frac{4}{\Delta x^{2}} \sin^{2} \frac{k \pi \Delta x}{2} \qquad (k = 1, \dots, N) , $$
从$-\pi^{2}$到约$-4/\Delta x^{2}$。对于$N = 20$，它们位于$[-1754, -9.85]$中。由@prop:stf-linear-system，RK4对$h \le 2.79/1754 \approx 1.59 \cdot 10^{-3}$稳定，@fig:stf-eigenvalues展示了这一界限的两面。把$\Delta x$减半会使稳定步长变为原来的1/4，而最慢的模态（也就是我们最关心的模态）不变。

::: figure fig:stf-eigenvalues {fig=c1-stf-eigenvalues width=0.95}
系统@eq:stf-heat，取$N = 20$，用RK4。（a）点$h \lambda_k$与RK4区域（灰色）的对比：对于$h = 1.5 \cdot 10^{-3}$（画在轴上方），所有点都在区域内；对于$h = 2 \cdot 10^{-3}$（画在下方），模最大的六个点都在区域外，最后一个在$-3.51$。（b）最大的$\lvert u_i \rvert$随$u_i(0) = 1$变化到$t = 0.1$，对数坐标。较小的步长止于$0.47$；用较大的步长时$\lvert R(-3.51) \rvert = 2.76$，数值增长到约$10^{18}$。
:::

::: check chk:stf-regions
1. 由Heun法的表@eq:stf-stability-function计算它的$R(z)$。
2. $z = -1 + i$在显式欧拉法的区域中吗？$z = -2.5$在RK4的区域中吗？
3. 在@eq:stf-heat中取$N = 40$，RK4最大稳定步长是多少？
:::
