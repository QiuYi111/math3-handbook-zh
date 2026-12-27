---
title: 稳定性
---

悬挂的单摆被轻轻推一下后会来回摆动。立在尖端的铅笔会倒下。两者开始时都处于静止，只有受到外力推动时，差别才显现出来。在静止状态附近，许多系统遵循$\mathbf{x}' = A\mathbf{x}$，其中$\mathbf{x}$是偏离静止状态的微小距离。如果每个这样的偏离最终都消失，这个静止状态就是安全的。本节将说明，$A$的特征值决定了这一点；迭代中也有类似的问题，答案也类似。

## 稳定系统

::: definition def:stable (稳定)
系统$\mathbf{x}' = A\mathbf{x}$是**稳定的**，如果每个解满足$\mathbf{x}(t) \to \mathbf{0}$作为$t \to \infty$。迭代$\mathbf{u}_{k+1} = A\mathbf{u}_k$是稳定的，如果每个解满足$\mathbf{u}_k \to \mathbf{0}$作为$k \to \infty$。
:::

许多书把这一性质称为“渐近稳定”，而把“稳定”留给解保持有界这一较弱的性质。对于可对角化的矩阵，答案可在@eq:dyn-solution和@eq:eig-recurrence中找到。我们允许特征值和特征向量为复数，并使用复指数$e^{(a+bi)t} = e^{at}(\cos bt + i\sin bt)$。它的大小是$|e^{(a+bi)t}| = e^{at}$，因为$\cos^2 bt + \sin^2 bt = 1$。按这一定义，$(e^{\lambda t})' = \lambda e^{\lambda t}$对复$\lambda$也成立，@prop:dyn-diagonalizable对复数也成立。

::: proposition prop:stability (由特征值判断稳定性)
设$A$为一个实$n \times n$矩阵，它在复数域上可对角化，其特征值为$\lambda_1, \dots, \lambda_n$。

1. 系统$\mathbf{x}' = A\mathbf{x}$稳定当且仅当每个特征值的实部为负。
2. 当且仅当每个特征值都满足$|\lambda_i| < 1$时，迭代$\mathbf{u}_{k+1} = A\mathbf{u}_k$稳定。
:::

::: proof
1. 把初值用一组特征向量表示为$\mathbf{x}_0 = \sum c_i\mathbf{v}_i$。解$\mathbf{x}(t) = \sum c_ie^{\lambda_i t}\mathbf{v}_i$中各项的大小为$|c_i|e^{(\operatorname{Re}\lambda_i)t}\|\mathbf{v}_i\|$。如果所有特征值的实部都小于零，每一项都趋于$\mathbf{0}$，$\mathbf{x}(t)$也一样。若某个$\lambda = a + bi$满足$a \ge 0$，对应的特征向量为$\mathbf{v}$，那么$e^{\lambda t}\mathbf{v}$就是一个解，大小为$e^{at}\|\mathbf{v}\| \ge \|\mathbf{v}\|$。由于$A$是实矩阵，这个解的实部和虚部都是实解。它们不可能都趋于$\mathbf{0}$，因为$e^{\lambda t}\mathbf{v}$并不趋于零。所以系统不稳定。
2. 把$e^{\lambda_i t}$换成$\lambda_i^k$，做同样的论证，其大小为$|\lambda_i|^k$。
:::

::: lean prop:stability
:::

该命题对每个$A$都成立，无论是否可对角化，但证明需要@rem:eig-jordan中的若尔当标准形。对于$\lambda I + N$型的矩阵（见@ex:dyn-exp-examples），解中含有$te^{\lambda t}$；当$\lambda < 0$时，它趋于 0，因为指数项压过了因子$t$。A2 卷给出一般证明。

## 迹与行列式

对于$2 \times 2$矩阵，该检验完全不需要特征值。

::: corollary cor:dyn-trace-det ($2 \times 2$系统的稳定性)
实$2 \times 2$系统$\mathbf{x}' = A\mathbf{x}$稳定，当且仅当$\operatorname{tr} A < 0$且$\det A > 0$。
:::

::: proof
若特征值为实数，则两者都为负，当且仅当它们的和$\operatorname{tr} A$为负且积$\det A$为正。若特征值为$a \pm bi$且$b \ne 0$，则$\operatorname{tr} A = 2a$且$\det A = a^2 + b^2 > 0$，实部$a$为负当且仅当$\operatorname{tr} A < 0$。有重特征值$\lambda$但不可对角化的矩阵满足$\operatorname{tr} A = 2\lambda$和$\det A = \lambda^2$，根据@prop:stability后的说明，它们稳定当且仅当$\lambda < 0$。
:::

@fig:trace-det-stability在@fig:trace-det-plane的迹-行列式平面上画出了@sec:linear-odes的四种相图。在直线$\det A = 0$下方是鞍点。在其上方，抛物线$\det A = (\operatorname{tr} A)^2/4$把节点与螺旋点分开，正$\det$轴上是中心。稳定系统填满轴线上方的左象限。

::: figure fig:trace-det-stability {fig=a1-trace-det-stability width=0.75}
$2 \times 2$系统的迹-行列式平面，系统为$\mathbf{x}' = A\mathbf{x}$。稳定系统填满着色象限，即$\operatorname{tr} A < 0$且$\det A > 0$。抛物线$\det A = (\operatorname{tr} A)^2/4$把节点（实特征值）与螺旋点（复特征值）分开；鞍点位于迹轴下方，中心位于正的行列式轴上。图中圆点标出@fig:phase-gallery中的四个矩阵。
:::

::: example ex:dyn-spring (一个阻尼弹簧)
弹簧上的质量块在摩擦作用下服从$y'' + cy' + ky = 0$，其中$k > 0$且$c \ge 0$。写成一阶系统就是$A = \begin{bmatrix} 0 & 1 \\ -k & -c \end{bmatrix}$，其中$\operatorname{tr} A = -c$且$\det A = k > 0$。该系统稳定当且仅当$c > 0$：只要有摩擦，质量块最终都会停下。当$c^2 < 4k$时，点$(\operatorname{tr} A, \det A)$位于抛物线上方，相图是螺旋点，质量块摆动且振幅逐渐减小。当$c^2 > 4k$时，相图是节点，质量块缓慢回到原位而不摆动。当$c = 0$时，相图是中心，质量块永远摆动下去。
:::

## 迭代

对于迭代，直线$\operatorname{Re}\lambda = 0$换成了圆$|\lambda| = 1$。马尔可夫链从不在@def:stable的意义下稳定，因为它有特征值 1；事实上它的状态趋于$\mathbf{q}$，而不是$\mathbf{0}$。但误差$\mathbf{e}_k = \mathbf{x}_k - \mathbf{q}$满足$\mathbf{e}_{k+1} = P\mathbf{e}_k$，且各分量之和为 0。在这样的向量子空间中，由@thm:perron-positive可知，正规链的特征值都满足$|\lambda| < 1$，因此误差的迭代是稳定的。

一台求解$\mathbf{x}' = A\mathbf{x}$的计算机将其替换为迭代法。最简单的做法是[欧拉法]{.idx}，取一个很小的时间步长$h$，并沿箭头$A\mathbf{x}$走该时间长度：
$$ \mathbf{x}_{k+1} = \mathbf{x}_k + hA\mathbf{x}_k = (I + hA)\mathbf{x}_k . $$
矩阵$I + hA$由$e^{hA}$的级数的前两项组成，而$e^{hA}$给出了在@sec:matrix-exponential中所述的精确一步。它的特征值是$1 + h\lambda_i$，因此由@prop:stability可知，该方法稳定当且仅当每个特征值都满足$|1 + h\lambda_i| < 1$。系统本身稳定时，该法可能不稳定；系统本身不稳定时，该法也可能稳定。程序会对比这两种迭代。

::: algorithm alg:phase-portrait (欧拉步与精确解的比较)
1. 从$\mathbf{x}_0$出发，对$k = 0, \dots, n - 1$计算欧拉步$\mathbf{x}_{k+1} = \mathbf{x}_k + hA\mathbf{x}_k$
2. 用@alg:expm计算一次$E = e^{hA}$，并由$\mathbf{y}_0 = \mathbf{x}_0$得到精确抽样值$\mathbf{y}_{k+1} = E\mathbf{y}_k$
3. 返回两个点的列表
:::

```go file=examples/A1/ode/phase.go region=euler
pts := [][]float64{x0}
x := x0
for range n {
    ax := mulVec(a, x)
    y := make([]float64, len(x))
    for i := range x {
        y[i] = x[i] + h*ax[i] // one step along the arrow Ax
    }
    x = y
    pts = append(pts, x)
}
return pts
```

```go file=examples/A1/ode/phase.go region=exact
step := Expm(a, h) // computed once
pts := [][]float64{x0}
for k := range n {
    pts = append(pts, mulVec(step, pts[k]))
}
return pts
```

::: example ex:dyn-euler-center (欧拉法在中心上的效果)
对于$J = \begin{bmatrix} 0 & -1 \\ 1 & 0 \end{bmatrix}$，解是圆。欧拉矩阵$I + hJ = \begin{bmatrix} 1 & -h \\ h & 1 \end{bmatrix}$是旋转–缩放矩阵，特征值为$1 \pm hi$，大小为$\sqrt{1 + h^2} > 1$。所以每走一步欧拉法，长度就乘以$\sqrt{1 + h^2}$，点向外螺旋散开。取$h = 0.25$时，到$t = 6.25$共25步，约转一圈，长度乘以$(1.0625)^{12.5} \approx 2.13$。@fig:euler-vs-exact画出了这个螺旋。
:::

::: figure fig:euler-vs-exact {fig=a1-euler-vs-exact width=0.6}
兰兰用步长$h = 0.25$（点，25步）和$h = 0.1$（内侧螺旋，63步），对$\mathbf{x}' = J\mathbf{x}$从$(1, 0)$出发做欧拉法，并与单位圆上的精确样本$e^{khJ}\mathbf{x}_0$（强调色）对照。精确的点始终在圆上；欧拉法的点则离开圆。
:::

对稳定系统来说，危险的是大步长。对$x' = -10x$，欧拉步把值乘以$1 - 10h$，只有$h < 0.2$时迭代才稳定。步长取$h = 0.3$时，因子是$-2$，数值会正负交替地跳到很大，尽管每个真实解都在衰减。特征值大小相差悬殊的系统称为[刚性系统]{.idx}，欧拉法对它必须用极小的$h$，数值分析为此类系统另用别的方法。

::: pitfall pit:dyn-transient (稳定并不意味着小。)
矩阵$A = \begin{bmatrix} -1 & 20 \\ 0 & -1 \end{bmatrix}$有二重特征值$-1$，$\mathbf{x}' = A\mathbf{x}$是稳定的。但$e^{tA} = e^{-t}\begin{bmatrix} 1 & 20t \\ 0 & 1 \end{bmatrix}$，且由$(0, 1)$出发，第一个分量$20te^{-t}$在$t = 1$时达到$20/e \approx 7.4$，然后才衰减。决定长期行为的是特征值，不是过程中解的大小。
:::

::: check chk:dyn-stability
1. 对于$A = \begin{bmatrix} -3 & 2 \\ 1 & -2 \end{bmatrix}$，$\mathbf{x}' = A\mathbf{x}$稳定吗？对于同一个$A$，$\mathbf{u}_{k+1} = A\mathbf{u}_k$稳定吗？
2. 对于哪些步长$h > 0$，欧拉法对$x' = -4x$是稳定的？
3. 一个$2 \times 2$矩阵的迹为$-1$，行列式为$-6$。相图$\mathbf{x}' = A\mathbf{x}$是什么类型？
:::
