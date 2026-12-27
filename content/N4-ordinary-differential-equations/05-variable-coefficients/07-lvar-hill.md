---
title: Hill 方程
---

对于刚度周期性变化的振子，@sec:lvar-floquet的一般理论归结为一个数。本节说明单值矩阵的迹决定稳定性，并在参数网格上计算 Mathieu 方程的迹。

## 迹决定

一个方程
$$ y'' + Q(t) y = 0 $$ {#eq:lvar-hill}
带有周期为$T$的连续函数$Q$的方程是 **Hill 方程**。把它写成关于$(y, y')$的系统，其矩阵为$A(t) = \begin{bmatrix} 0 & 1 \\ -Q(t) & 0 \end{bmatrix}$，迹为$0$。设$y_1$、$y_2$是满足$(y_1, y_1')(0) = (1, 0)$和$(y_2, y_2')(0) = (0, 1)$的解。则
$$ M = \begin{bmatrix} y_1(T) & y_2(T) \\ y_1'(T) & y_2'(T) \end{bmatrix} , \qquad \det M = 1 $$
由@eq:lvar-det-m，且乘数是$\rho^2 - \Delta \rho + 1 = 0$的根，其中
$$ \Delta = \operatorname{tr} M = y_1(T) + y_2'(T) . $$ {#eq:lvar-discriminant}

::: theorem thm:lvar-hill (希尔方程的稳定性)
设$\Delta$为@eq:lvar-discriminant的迹@eq:lvar-hill。

1. 若$|\Delta| < 2$，则所有解在$\mathbb{R}$上有界。
2. 若$|\Delta| > 2$，则存在一个解，其$|y(t)| + |y'(t)| \to \infty$为$t \to \infty$。
3. 若$\Delta = 2$，则存在周期为$T$的非零解。若$\Delta = -2$，则存在周期为$2T$的非零解。
:::

::: proof
对于$|\Delta| < 2$，$\rho^2 - \Delta\rho + 1$的根是两个共轭复数$\rho$、$\bar\rho$，满足$\rho \ne \bar\rho$和$|\rho|^2 = \rho\bar\rho = 1$。它们互不相同，所以$M$在$\mathbb{C}$上可对角化，即$M = S \operatorname{diag}(\rho, \bar\rho) S^{-1}$，且$M^k = S \operatorname{diag}(\rho^k, \bar\rho^k) S^{-1}$对所有整数$k$（正整数和负整数）都有界。由于$\mathbf{x}(kT + \tau) = \Phi(\tau) M^k \mathbf{x}(0)$对$0 \le \tau < T$成立，每个解在$\mathbb{R}$上都有界。

对于$|\Delta| > 2$，根是实数，乘积为$1$，因此其中一个根满足$|\rho| > 1$。@prop:lvar-multiplier-stability的第3部分给出了解。

对于$\Delta = \pm 2$，多项式是$(\rho \mp 1)^2$，因此$\pm 1$是一个乘子，而@prop:lvar-floquet-solution给出了周期解。
:::

在情况2中，另一个乘子是$1/\rho$，因此也存在一个趋于$0$的解，且所有不是它的倍数的解都是无界的。在情况3中，当$M = \pm I$时所有解都有界，否则$M$是一个若尔当块，某些解呈线性增长。稳定性仅在$\Delta = \pm 2$处发生变化，而在该处方程有一个周期为$T$或$2T$的解。

::: example ex:lvar-hill-constant (常数系数)
对于$Q = \omega^2$与$\omega > 0$，我们有$y_1 = \cos \omega t$、$y_2 = \frac1\omega \sin \omega t$和$\Delta = 2\cos \omega T$。因此$|\Delta| < 2$成立，除非$\omega T$是$\pi$的倍数。在那种情况下$M = \pm I$，且所有解的周期为$T$或$2T$。对于$Q = -\omega^2 < 0$，$\Delta = 2 \cosh \omega T > 2$，且$e^{\omega t}$会增大。
:::

## 马丢方程

这个方程
$$ y'' + (a - 2q \cos 2t) \, y = 0 $$ {#eq:lvar-mathieu}
具有实参数$a$和$q$的方程是**马丢方程**。它是一个周期为$\pi$的希尔方程。当$q = 0$时，它是@ex:lvar-hill-constant的情形，其中$\omega = \sqrt{a}$和$T = \pi$，因此对$a > 0$有$\Delta = 2\cos(\pi\sqrt{a})$。除点$a = k^2$、$k = 0, 1, 2, \dots$以及$a < 0$时的$\Delta > 2$之外，有$|\Delta| < 2$。

对于$q \ne 0$，没有计算$\Delta$的公式，因此我们进行数值计算。`floquet`包中的函数`HillTrace`通过@alg:lvar-monodromy计算@eq:lvar-hill系统的$\Delta$，而`MathieuChart`在网格上计算它。

::: algorithm alg:lvar-mathieu-chart (马丢方程的稳定性图)
1. 输入：点阵$(a_i, q_j)$和步数$N$
2. 对每个点：用$T = \pi$和$N$步，通过@alg:lvar-monodromy计算$\Delta(a_i, q_j)$
3. 若$|\Delta| < 2$，则将该点标记为稳定，否则标记为不稳定。
4. 返回标记
:::

```go file=examples/N4/floquet/floquet.go region=chart
chart := make([][]bool, nq)
for j := range chart {
    chart[j] = make([]bool, na)
    q := float64(j) * dq
    for i := range chart[j] {
        a := a0 + float64(i)*da
        tr := HillTrace(func(t float64) float64 { return a - 2*q*math.Cos(2*t) }, math.Pi, steps)
        chart[j][i] = math.Abs(tr) < 2
    }
}
return chart
```

@fig:lvar-mathieu-chart显示了结果。不稳定集由舌状区域组成，这些区域从轴$q = 0$上的点$a = k^2$出发，并随着$q$增大而变宽。该软件包的测试在六个点上将图表与另一次独立计算得到的迹进行对比。

::: figure fig:lvar-mathieu-chart {fig=n4-lvar-mathieu-chart width=0.85}
马丢方程$y'' + (a - 2q\cos 2t)y = 0$的稳定性图，其中$-1 \le a \le 10$、$0 \le q \le 4$，基于$|\Delta| - 2$在$441 \times 161$个点网格上的符号。阴影区域是不稳定的：$|\Delta| > 2$。舌状区域从$a = 0, 1, 4, 9$开始，此时自然频率$\sqrt{a}$为$0, 1, 2, 3$。圆点标出@fig:lvar-opening和@fig:lvar-pumped的参数。
:::

## 参数共振

$a = 1$处的舌状区域最宽。在那里，振子的自然频率为$1$，系数以频率$2$振荡，是自然频率的两倍。荡秋千就是这样：人在每次完整摆动中两次抬高和降低质心，使振子的刚度以两倍频率变化。对于$a = 1$和$q = 0.1$，计算出的迹为$\Delta = -2.0247$，因此乘数为$-1.170$和$-0.855$。增长解的指数为$\operatorname{Re} \mu = \frac1\pi \ln 1.170 = 0.050$，接近$q/2$。其振幅按因子$e^{0.05t}$增长，如@fig:lvar-opening所示。由参数周期性变化（而非外力）引起的增长称为*参数共振*。

该图也显示了相反的效果。对于$a < 0$和$q = 0$，方程是$y'' = |a| y$，这是不稳定平衡。但对小的$|a|$，存在一个稳定区域，满足$q > 0$：点$(a, q) = (-0.1, 0.5)$有$\Delta = 1.762$。倒立的摆就是这样的系统。设支点按$d \cos \nu t$上下移动。在支点的参考系中，重力变为$g - d\nu^2 \cos \nu t$，偏离向上竖直方向的角度$\varphi$在一阶近似下满足
$$ \varphi'' = \frac{g - d\nu^2 \cos \nu t}{\ell} \, \varphi . $$
用新时间$s = \nu t/2$，这是$a = -4g/(\ell\nu^2)$和$q = -2d/\ell$的马丢方程。$q$的符号无关紧要，因为移位$s \mapsto s + \pi/2$会改变它。因此，$a = -0.1$、$|q| = 0.5$意味着$d = \ell/4$和$\nu^2 = 40 g/\ell$。支点振动足够快时，竖直位置变得稳定，如@fig:lvar-pumped所示。

::: figure fig:lvar-pumped {fig=n4-lvar-pumped width=0.8}
马丢方程在$[0, 6\pi]$上的两个解，其中$y(0) = 1$和$y'(0) = 0$。实线：$a = -0.1$、$q = 0.5$，$\Delta = 1.762$，是一个有界解，以两个时间尺度振荡。虚线：$a = -0.1$、$q = 0.4$，$\Delta = 2.232$，乘子为$1.611$，该解在$t = 5.5\pi$附近达到$10.3$。支点振动较弱时，不能稳定倒立的摆。
:::

::: check chk:lvar-hill
1. 求$y'' + 4y = 0$在周期$T = \pi$下的$\Delta$，并描述这些解。
2. 希尔方程有$\Delta = 3$。求乘子和指数的实部。
3. 为什么希尔方程的乘子永远不会同时是$2$和$3$？
:::
