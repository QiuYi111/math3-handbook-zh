---
title: 形式积分
---

第八章把单位圆上的形式$\eta = x \, dy$用$c(t) = (\cos t, \sin t)$拉回，得到$c^*\eta = \cos^2 t \, dt$，它在一个周期上的积分是$\pi$。只要参数化按逆时针方向进行，这个数就不依赖参数化的选取。如果按顺时针方向进行，这个数是$-\pi$。本节定义的 top form 在定向流形上的积分就是用这种方式逐张图定义的，并用单位分解拼接起来。

## 在单张图中

在$\mathbb{R}^n$或$\mathbb{H}^n$的开集$U$上，一个$n$-形式可写成$\omega = f \, dx^1 \wedge \dots \wedge dx^n$，其中$f$是一个函数。若$\omega$具有紧支集，则定义$\int_U \omega = \int_U f$，即N2的积分。设$G \colon U' \to U$为微分同胚。则由@prop:dfm-top-pullback知$G^*\omega = (f \circ G) \det(dG) \, dy^1 \wedge \dots \wedge dy^n$，并且@thm:change-of-variables带有因子$|\det dG|$。所以
$$ \int_{U'} G^*\omega = \pm \int_U \omega , $$ {#eq:stk-change-sign}
当在$U'$上$\det dG > 0$时取$+$，当在$U'$上$\det dG < 0$时取$-$。形式的积分就是函数的积分，其中的符号记录了定向。对于圆，图$t \mapsto c(t)$和图$t \mapsto c(-t)$分别给出$\pi$和$-\pi$。

## 在流形上

::: definition def:stk-integral (形式的积分) {lean="none: Mathlib has no integral of a differential form over a manifold"}
设$M$是$n$维定向流形，可带边界也可不带边界，又设$\omega$是$M$上具有紧支集的$n$-形式。

1. 若$\operatorname{supp} \omega$位于图$x$的定义域$U$内，且该图为正图或负图，符号为$\epsilon = \pm 1$，则$\int_M \omega = \epsilon \int_{x(U)} (x^{-1})^*\omega$。
2. 一般地，取一个由正图和负图组成的图册$\{(U_\alpha, x_\alpha)\}$，以及单位分解$\{\rho_\alpha\}$，满足$\operatorname{supp} \rho_\alpha \subseteq U_\alpha$，并令
$$ \int_M \omega = \sum_\alpha \int_M \rho_\alpha \, \omega . $$ {#eq:stk-integral-sum}

这个数就是微分形式$\omega$在$M$上的**积分**。当$n = 0$时，$\int_M f$是各点处$\pm f(p)$之和，每项带符号。
:::

@eq:stk-integral-sum中的和是有限的：紧集$\operatorname{supp} \omega$只与有限多个$\rho_\alpha$的支集相交，因为它们构成局部有限的族。由第1部分，每一项都是在单张图中的积分。@fig:stk-partition-integral展示了$S^2$的面积形式在两幅球极投影图中的这个和。

::: theorem thm:stk-integral-well-defined (这个积分是良定义的) {lean="none: the statement uses the integral of a form over a manifold, which this library has not defined yet"}
@def:stk-integral的积分不依赖于坐标图和单位分解的选择。它关于$\omega$是线性的，并且$\int_{-M} \omega = -\int_M \omega$。若$F \colon N \to M$是保定向的微分同胚，则$\int_N F^*\omega = \int_M \omega$。若$\omega$是正体积形式的非负倍数，则$\int_M \omega \ge 0$，并且若该倍数在某点为正，则$\int_M \omega > 0$。
:::

::: proof
在定义的第1部分中，设$y$是$V \supseteq \operatorname{supp} \omega$上的另一张图，符号为$\epsilon'$。过渡映射$G = x \circ y^{-1}$的行列式$\det dG$的符号为$\epsilon \epsilon'$，并且$(y^{-1})^*\omega = G^*(x^{-1})^*\omega$在$y(U \cap V)$上成立。这两个形式都支在$U \cap V$的像中，因此用符号$\epsilon \epsilon'$乘以@eq:stk-change-sign就给出$\epsilon' \int (y^{-1})^*\omega = \epsilon \int (x^{-1})^*\omega$。

设$\{\sigma_\beta\}$是另一个图册的单位分解。每个乘积$\rho_\alpha \sigma_\beta \omega$都在该图册的某张图中具有紧支集，并且只有有限多个不等于$0$。由第1部分和单张图内的线性性，
$$ \sum_\alpha \int_M \rho_\alpha \omega = \sum_\alpha \sum_\beta \int_M \rho_\alpha \sigma_\beta \omega = \sum_\beta \int_M \sigma_\beta \omega . $$
线性性来自每张图中的线性性。$M$中的正图是$-M$中的负图，反之亦然，所以每个符号$\epsilon$都会变号，每一项也跟着变号。若$F$保定向，则对于$M$的每张图$x$，$x \circ F$都是$N$中的图，其符号与$x$相同。这些函数$\rho_\alpha \circ F$构成这组图的单位分解。$x \circ F$中在$F^*(\rho_\alpha \omega)$上的积分与在$\rho_\alpha \omega$的图$x$中的积分是同一个积分。最后，在符号为$\epsilon$的图中，正体积形式的非负倍数的系数$f$满足$\epsilon f \ge 0$。若该倍数在$p$处为正，取$\alpha$满足$\rho_\alpha(p) > 0$。$\rho_\alpha \omega$这一项积分的是连续函数$\epsilon \rho_\alpha f \ge 0$，它在一个开集上为正，所以这一项为正。
:::

## 测度为零的集合

球面坐标覆盖球面，只漏掉一个闭合的半圆。图不必覆盖一切，只要漏掉的部分是薄的就行。若对每张图$(U, x)$，$x(K \cap U)$的测度都为零，则闭集$K \subseteq M$的测度为零；例如低一维子流形的紧致片段就是这样。

::: lemma lem:stk-null-sets (只漏掉零测集的图) {lean="none: the statement uses the integral of a form over a manifold, which this library has not defined yet"}
设$(U, x)$是定向流形$M$的一张正图，且$K = M \setminus U$的测度为零。则对每个具有紧支集的$n$-形式$\omega$，都有$\int_M \omega = \int_{x(U)} (x^{-1})^*\omega$，其中右边可能是一个绝对收敛的反常积分。
:::

::: proof
取和@eq:stk-integral-sum。在每张图$x_\alpha$中，集合$x_\alpha(K \cap U_\alpha)$的测度为零，所以项$\int_M \rho_\alpha \omega$就是在$U_\alpha \setminus K = U_\alpha \cap U$的像上的积分。由@eq:stk-change-sign，在$U_\alpha \cap U$上换用图$x$。于是各项之和就是$(x^{-1})^*(\sum_\alpha \rho_\alpha \omega) = (x^{-1})^*\omega$在$x(U)$上的积分。
:::

::: proposition prop:stk-sphere-area (球面的面积) {lean="none: the statement uses the integral of a form over a manifold, which this library has not defined yet"}
$S^2$的面积形式$\omega$（@eq:dfm-area-form）在取外向定向时满足$\int_{S^2} \omega = 4\pi$。
:::

::: proof
球面图$(\varphi, \theta) \in (0, \pi) \times (0, 2\pi)$是正图，它漏掉一个闭合的半圆，其测度为零。在其中有$\omega = \sin\varphi \, d\varphi \wedge d\theta$（@eq:dfm-area-spherical）。由@lem:stk-null-sets，
$$ \int_{S^2} \omega = \int_0^{2\pi} \int_0^\pi \sin\varphi \, d\varphi \, d\theta = 2\pi \cdot 2 = 4\pi . $$
:::

图$\varphi_N$给出同样的数，但工作量更大。它只漏掉北极点，是负图，且@eq:dfm-area-stereo给出$\int_{S^2} \omega = -\int_{\mathbb{R}^2} \big(-4(1 + u^2 + v^2)^{-2}\big) \, du \, dv = 2\pi \int_0^\infty 4 r (1 + r^2)^{-2} \, dr = 4\pi$。

::: figure fig:stk-partition-integral {fig=g4-stk-partition-integral width=1.0}
积分作为图的求和。(a) 球面上单位分解函数$\rho_N$的阴影：在$z = -1/2$以下为$1$，在$z = 1/2$以上为$0$。(b) 在$\varphi_N$图中$\rho_N \omega$的被积函数大小的阴影，其支集在圆盘$u^2 + v^2 \le 3$内。(c) 同一被积函数乘以$r$，对$r = \sqrt{u^2 + v^2}$作图的阴影。曲线下的面积是$1$，所以$\rho_N \omega$这一部分是$2\pi$。由对称性$z \mapsto -z$，$\rho_S \omega$在$\varphi_S$中的部分相同，总和是$4\pi$。
:::

::: proposition prop:stk-torus-area (环面的面积) {lean="none: the statement uses the integral of a form over a manifold, which this library has not defined yet"}
设$T$是半径为$R > r > 0$的旋转环面，即$\psi(u, v) = \big((R + r\cos v)\cos u, \ (R + r\cos v)\sin u, \ r\sin v\big)$的像，外法向量为$N$。它的面积形式$\mu = (i_N \, dx \wedge dy \wedge dz)|_T$满足$\int_T \mu = 4\pi^2 R r$。
:::

::: proof
偏导数给出$\psi_u \times \psi_v = r(R + r\cos v) N$，其中$R + r\cos v > 0$。所以$\psi^*\mu = \det(N, \psi_u, \psi_v) \, du \wedge dv = N \cdot (\psi_u \times \psi_v) \, du \wedge dv = r(R + r\cos v) \, du \wedge dv$，且$(0, 2\pi)^2$上的图是正图。它漏掉两个圆周。由@lem:stk-null-sets，$\int_T \mu = \int_0^{2\pi}\!\int_0^{2\pi} r(R + r\cos v) \, du \, dv = 4\pi^2 R r$。
:::

## 子流形上的积分

流形$N$上的$k$-形式$\omega$可以在有向的紧致$k$维子流形$S \subseteq N$上积分，子流形可带边界也可不带边界：令$\int_S \omega = \int_S \iota^*\omega$，其中$\iota$是包含映射。对$\mathbb{R}^n$中的曲线，这是N2的线积分；对$\mathbb{R}^3$中的曲面，这是N2的通量，因为两者都是正图中拉回形式的积分。对于@prop:dfm-angle-form上的角形式$d\theta$，$(0, 2\pi)$上的图$c(t)$漏掉一个点，并把$d\theta$拉回成$dt$，所以
$$ \int_{S^1} d\theta = 2\pi . $$ {#eq:stk-angle-integral}
环面$T^2$配上其角的形式$d\theta \wedge d\varphi$，用同样的方式给出$\int_{T^2} d\theta \wedge d\varphi = 4\pi^2$。

## 计算机求积分

图和单位分解也给出了一种计算的方法。@eq:stk-integral-sum中的每一项都是在$\mathbb{R}^n$中具有紧支集的光滑函数的积分，数值积分公式能很好地算出这类积分。

::: algorithm alg:stk-integrate (用图计算2-形式在$S^2$上的积分)
一个向量场 $F$ 在 $\mathbb{R}^3$ 上，表示 $2$-形式 $\Phi_F = F_1 \, dy \wedge dz + F_2 \, dz \wedge dx + F_3 \, dx \wedge dy$；面板数和高斯-勒让德节点数。

1. 设$\rho_S = h(z + 1/2)$和$\rho_N = 1 - \rho_S$，在$[0, 1]$上以@eq:pou-step的光滑步长$h$。则当$z \ge 1/2$时，$\rho_N$为零；当$z \le -1/2$时，$\rho_S$为零。
2. 在图表$\varphi_N$中，$\rho_N$的支撑域是圆盘$u^2 + v^2 \le 3$。在极坐标下，将其上的$\rho_N \, F(\psi) \cdot (\psi_u \times \psi_v)$积分，其中$\psi = \varphi_N^{-1}$，并乘以图表的符号$-1$。
3. 对图表$\varphi_S$中的$\rho_S$，使用符号$+1$。

两部分及其和，$\int_{S^2} \Phi_F$。
:::

```go file=examples/G4/integrate/integrate.go region=chart
// ChartPart is the integral of rho * Phi_F over S^2 in the chart from the pole s, where rho is the function of the
// partition of unity that vanishes near that pole. The support lies in the disc u^2 + v^2 <= 3, which the
// computation covers in polar coordinates. The sign of the chart is applied.
func ChartPart(F Field, s float64, m, n int) float64 {
    rho := func(p Vec) float64 {
        if s > 0 {
            return 1 - RhoSouth(p)
        }
        return RhoSouth(p)
    }
    sg := StereoSign(s)
    return sg * Quad2(func(r, t float64) float64 {
        u, v := r*math.Cos(t), r*math.Sin(t)
        p, pu, pv := Stereo(s, u, v)
        return rho(p) * F(p).Dot(Cross(pu, pv)) * r
    }, 0, math.Sqrt(3), 0, 2*math.Pi, m, n)
}

// SphereIntegral is the integral of Phi_F over S^2 with the outward orientation, as the sum of the two chart parts
// (alg:stk-integrate). It returns the total and the parts from the north and the south charts.
func SphereIntegral(F Field, m, n int) (total, north, south float64) {
    north, south = ChartPart(F, 1, m, n), ChartPart(F, -1, m, n)
    return north + south, north, south
}
```

对于$F(p) = p$，$\Phi_F$限制在面积形式上，程序返回两部分$2\pi$和$2\pi$以及和$4\pi$到$10^{-10}$。对于$F = \operatorname{curl} G$的随机多项式场$G$，其和等于$0$至$10^{-10}$，正如@sec:stk-stokes所预测。@prop:stk-torus-area的环面需要一个坐标图，程序返回$4\pi^2 R r$。

::: check chk:stk-integration
1. 用坐标图$c(t)$计算$\int_{S^1} (x \, dy - y \, dx)$，再用顺时针坐标图$c(-t)$计算。
2. 在单位圆盘上取标准方向的$\omega = dx \wedge dy$，在$(0, 1) \times (0, 2\pi)$上取$G(r, t) = (r\cos t, r\sin t)$。用@eq:stk-change-sign和@lem:stk-null-sets求$\int \omega$。
3. 为什么定义要求$\omega$具有紧支集？给出一个定义在$\mathbb{R}$上的形式，使得和@eq:stk-integral-sum中有无穷多个项不是$0$。
:::
