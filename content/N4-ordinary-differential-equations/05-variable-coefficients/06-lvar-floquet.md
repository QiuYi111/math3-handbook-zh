---
title: 周期系数
---

许多系统受到周期力的驱动：被驱动的秋千、底座晃动的单摆、受到太阳周期性引力的月球。在线性近似下，它们引出具有周期矩阵的方程$\mathbf{x}' = A(t)\mathbf{x}$。弗洛凯定理指出，这样的系统可以通过周期性的坐标变换，看作常系数系统。

本节中$A \colon \mathbb{R} \to \mathbb{R}^{n \times n}$连续且具有周期$T > 0$：$A(t + T) = A(t)$对所有$t$成立。我们用$\Phi(t) = \Phi(t, 0)$表示满足$\Phi(0) = I$的主矩阵解。

## 单值矩阵

若$X(t)$是基本矩阵，则$Y(t) = X(t + T)$也是基本矩阵，因为$Y'(t) = A(t + T) X(t + T) = A(t) Y(t)$。对于$X = \Phi$，这给出了一个周期移动的规则。基本矩阵$\Phi(t + T)$和$\Phi(t)\Phi(T)$满足相同的矩阵方程，并在$t = 0$处一致，所以
$$ \Phi(t + T) = \Phi(t) M , \qquad M = \Phi(T) . $$ {#eq:lvar-shift}

::: definition def:lvar-monodromy (单值矩阵)
矩阵$M = \Phi(T, 0)$是$T$周期系统@eq:lvar-homogeneous的**monodromy矩阵**。
:::

::: lean def:lvar-monodromy
:::

满足$\mathbf{x}(0) = \boldsymbol{\xi}$的解有$\mathbf{x}(T) = M\boldsymbol{\xi}$，由@eq:lvar-shift得对每个整数$k$都有$\mathbf{x}(kT) = M^k \boldsymbol{\xi}$。因此，在每个周期的时间$0, T, 2T, \dots$记录一次状态的映射就是线性映射$M$。若$t = kT + \tau$且$0 \le \tau < T$，则$\mathbf{x}(t) = \Phi(\tau) M^k \boldsymbol{\xi}$，而矩阵$\Phi(\tau)$和$\Phi(\tau)^{-1}$在$[0, T]$上有界。所以当$t$很大时，所有解的行为由幂$M^k$的行为决定。

矩阵$M$依赖于起始时间。以$\Phi(t + s, s)$代替$\Phi(t, 0)$时，得到$M_s = \Phi(s, 0) M \Phi(s, 0)^{-1}$，这是一个与$M$相似的矩阵。因此，它的特征值、迹和行列式不依赖于$s$。根据阿贝尔公式
$$ \det M = \exp \int_0^T \operatorname{tr} A(t) \, dt . $$ {#eq:lvar-det-m}

@fig:lvar-monodromy展示了Mathieu方程的$M$，@sec:lvar-hill一节将研究它。圆形的初始值被映成面积相同的椭圆，因为$\operatorname{tr} A = 0$，所以$\det M = 1$。

::: figure fig:lvar-monodromy {fig=n4-lvar-monodromy width=0.6}
$y'' + (1 - 0.6 \cos 2t) y = 0$的单值矩阵，周期为$\pi$，作用于$(y, y')$平面。初始值的单位圆（虚线）被映射为椭圆（实线）。两条直线是$M$的特征向量，接近对角线。它们的特征因子为$-1.594$和$-0.627$：一个方向被拉伸并反向，另一个方向被压缩并反向。特征因子的乘积为$1$。
:::

## 矩阵的对数

对于常数矩阵，$M = e^{TA}$。要把一般的$M$写成这种形式，我们需要一个对数。A2中没有矩阵的对数，但若尔当标准形可以给出一个。

::: lemma lem:lvar-log (矩阵的对数)
对每个可逆的复$n \times n$矩阵$M$，存在复矩阵$C$，满足$e^C = M$。
:::

::: proof
由@cor:jor-complex，$M = S J S^{-1}$具有若尔当矩阵$J$。若$e^{L} = J$，则$e^{S L S^{-1}} = S e^{L} S^{-1} = M$。块对角矩阵的指数是块对角矩阵，其对角块为各块的指数，因此只需求一个若尔当块$J_k(\lambda) = \lambda I + N$的对数，其中$N^k = 0$。由于$M$可逆，故$\lambda \ne 0$。

用$K = N/\lambda$写出$J_k(\lambda) = \lambda (I + K)$，所以$K^k = 0$。设$\ln \lambda$为任意满足$e^{\ln \lambda} = \lambda$的复数，并设
$$ L = (\ln \lambda) I + \sum_{j=1}^{k-1} \frac{(-1)^{j+1}}{j} K^j , $$
$\ln(1 + x)$的级数，以$K$代替$x$，在$K^k = 0$处终止。$L$的两部分可交换，因此$e^L = \lambda \, e^{P(K)}$，其中$P(x) = \sum_{j=1}^{k-1} (-1)^{j+1} x^j / j$。幂级数$\exp(\ln(1 + x)) = 1 + x$在$|x| < 1$内成立，因此$e^{P(x)}$的幂级数与$1 + x$在$x^{k-1}$项之前一致。由于$P(K)$没有常数项，$e^{P(K)} = \sum_{m < k} P(K)^m / m!$是有限和，它是$e^{P(x)}$到度$k - 1$的多项式，其中$K$代替了$x$。所有更高次的$K$的幂均为零。所以$e^{P(K)} = I + K$且$e^L = \lambda(I + K) = J_k(\lambda)$。
:::

一个实矩阵不一定有实对数。对于$M = \operatorname{diag}(-1, 2)$，方程$e^C = M$没有实数解$C$，因为$\det e^C = e^{\operatorname{tr} C} > 0$。因此我们允许使用复矩阵。可以证明，当$M$为可逆实矩阵时，$M^2$总有实对数[@teschl2012, 第3.6节]，所以把$T$换成$2T$后，下面的内容都可以在$\mathbb{R}$上进行。

## Floquet 定理

::: theorem thm:lvar-floquet (Floquet 定理)
存在矩阵$B \in \mathbb{C}^{n \times n}$，满足$e^{TB} = M$，以及$C^1$类函数$P \colon \mathbb{R} \to \mathbb{C}^{n \times n}$，它在每个$t$处可逆，且周期为$T$，使得
$$ \Phi(t) = P(t) \, e^{tB} \qquad \text{for all } t \in \mathbb{R} . $$ {#eq:lvar-floquet}
:::

::: proof
由@lem:lvar-log，存在矩阵$C$满足$e^C = M$。设$B = C/T$和$P(t) = \Phi(t) e^{-tB}$。则$P$是$C^1$类函数且可逆，并且@eq:lvar-floquet成立。由于$e^{-(t + T)B} = e^{-TB} e^{-tB} = M^{-1} e^{-tB}$，由@eq:lvar-shift可得
$$ P(t + T) = \Phi(t) M M^{-1} e^{-tB} = P(t) . $$
:::

因子$P(t)$有界，其逆也有界，所以解的增长率就是$e^{tB}$的增长率。在新坐标$\mathbf{y} = P(t)^{-1}\mathbf{x}$下，系统变为$\mathbf{y}' = B\mathbf{y}$（@exr:lvar-lyapunov-change）。该证明没有给出$B$或$P$的显式表达式：我们需要$M$，而$M$要通过在一个周期上求解该系统得到。

## 乘数与指数

::: definition def:lvar-floquet-multiplier (Floquet 乘子和 Floquet 指数)
单值矩阵的特征值$\rho$是周期系统的 **Floquet 乘子**。满足$e^{\mu T} = \rho$的复数$\mu$是属于$\rho$的 **Floquet 指数**。
:::

::: lean def:lvar-floquet-multiplier
:::

指数仅在$2\pi i/T$的倍数范围内确定，但它们的实部$\frac1T \ln |\rho|$是固定的。矩阵$B$的@thm:lvar-floquet的特征值是指数，因为$e^{TB} = M$。由@eq:lvar-det-m可知，乘子的乘积为$\exp \int_0^T \operatorname{tr} A$，指数之和在$2\pi i/T$的倍数范围内是$\frac1T \int_0^T \operatorname{tr} A$。

::: proposition prop:lvar-floquet-solution (Floquet 解)
设$\rho = e^{\mu T}$为一个乘子，其特征向量为$\mathbf{v}$。解$\mathbf{x}(t) = \Phi(t)\mathbf{v}$满足$\mathbf{x}(t + T) = \rho \, \mathbf{x}(t)$，且
$$ \mathbf{x}(t) = e^{\mu t} \mathbf{p}(t) $$
有一个周期为$T$的函数$\mathbf{p}$。特别地，乘子$1$对应一个周期为$T$的解，乘子$-1$对应一个周期为$2T$的解。
:::

::: proof
由@eq:lvar-shift，$\mathbf{x}(t + T) = \Phi(t) M \mathbf{v} = \rho \Phi(t)\mathbf{v} = \rho \, \mathbf{x}(t)$。设$\mathbf{p}(t) = e^{-\mu t}\mathbf{x}(t)$。则$\mathbf{p}(t + T) = e^{-\mu t} e^{-\mu T} \rho \, \mathbf{x}(t) = \mathbf{p}(t)$。对于$\rho = -1$，$\mathbf{x}(t + 2T) = \mathbf{x}(t)$。
:::

::: lean prop:lvar-floquet-solution
:::

@fig:lvar-floquet给出了一个 Floquet 解，其乘子为实数$\rho > 1$：一个周期函数乘以一个增长的指数函数。

::: figure fig:lvar-floquet {fig=n4-lvar-floquet width=0.75}
$y'' + (-0.2 - \cos 2t) y = 0$的布洛赫解，具有$y(0) = 1$和$y'(0) = 0.447$，是monodromy矩阵的一个特征向量，其特征值为$\rho = 2.531$。实线表示$y(t)$在$[0, 3\pi]$上的表现。虚线表示$p(t) = e^{-\mu t} y(t)$与$\mu = \frac1\pi \ln 2.531 = 0.296$的组合，其周期为$\pi$。点划线标示了周期。
:::

## 由乘子得出的稳定性

::: proposition prop:lvar-multiplier-stability (由乘子得出的稳定性)
对于周期为$T$的系统@eq:lvar-homogeneous：

1. 当且仅当所有乘子都满足$|\rho| < 1$时，所有解在$t \to \infty$时趋于$\mathbf{0}$。
2. 当且仅当所有乘子都满足$|\rho| \le 1$，且每个满足$|\rho| = 1$的乘子只有大小为$1$的若尔当块时，所有解在$[0, \infty)$上有界。
3. 如果某个乘子满足$|\rho| > 1$，则存在一个解满足$\lVert \mathbf{x}(kT) \rVert = |\rho|^k \lVert \mathbf{x}(0) \rVert \to \infty$。
:::

::: proof
由@def:lvar-monodromy后的注记，一个解在$[0, \infty)$上有界或趋于$\mathbf{0}$，当且仅当序列$M^k \boldsymbol{\xi}$如此。所以，所有解都有界，或所有解都趋于$\mathbf{0}$，当且仅当幂$M^k$有界，或趋于$0$。写出$M = S J S^{-1}$（@cor:jor-complex）。由@prop:jor-power，$J_m(\rho)^k$的元素是$\binom{k}{j} \rho^{k-j}$，其中$0 \le j < m$。当$|\rho| < 1$时，这些元素对所有$j$都趋于$0$，结合@cor:jor-stability的第二部分即得第一部分。当$|\rho| = 1$时，它们在$m = 1$下保持有界，而元素$k \rho^{k-1}$在$m \ge 2$上无界。当$|\rho| > 1$时，对角元素$\rho^k$无界。这就得到第二部分。对于第三部分，取@prop:lvar-floquet-solution的解，它满足$\mathbf{x}(kT) = \rho^k \mathbf{x}(0)$。
:::

::: lean prop:lvar-multiplier-stability
:::

对于常矩阵$A$，乘子是$A$的特征值$\lambda$的$e^{T\lambda}$，并且当且仅当$\operatorname{Re} \lambda < 0$时有$|e^{T\lambda}| < 1$。容易以为，只要每个冻结矩阵$A(t)$的特征值实部都为负，周期系统就稳定。下面的例子说明这是错的。

::: example ex:lvar-frozen (稳定的冻结矩阵，不稳定的系统)
设$c = \cos t$，$s = \sin t$，且
$$ A(t) = \begin{bmatrix} -1 + \frac32 c^2 & 1 - \frac32 cs \\ -1 - \frac32 cs & -1 + \frac32 s^2 \end{bmatrix} , $$
其周期为$\pi$。对每一个$t$，$\operatorname{tr} A(t) = -\frac12$和$\det A(t) = \frac12$，因此$A(t)$的特征值为$\frac14(-1 \pm i\sqrt7)$，实部为$-\frac14$。但直接计算表明
$$ \mathbf{x}_1(t) = e^{t/2} \begin{bmatrix} -\cos t \\ \sin t \end{bmatrix} , \qquad \mathbf{x}_2(t) = e^{-t} \begin{bmatrix} \sin t \\ \cos t \end{bmatrix} $$
都是解。第一个解会增长。由于$\mathbf{x}_1(\pi) = -e^{\pi/2}\mathbf{x}_1(0)$和$\mathbf{x}_2(\pi) = -e^{-\pi}\mathbf{x}_2(0)$，乘子是$-e^{\pi/2} = -4.810$和$-e^{-\pi} = -0.043$。它们的乘积是$e^{-\pi/2} = \exp \int_0^\pi \operatorname{tr} A$，正如@eq:lvar-det-m所述。
:::

所以乘子必须由整个周期计算。一般需要数值求解。

::: algorithm alg:lvar-monodromy (单值矩阵)
1. 输入：周期为$T$的矩阵函数$A$，维数$n$，步数$N$
2. 设定$X = I$和$h = T/N$
3. 对$k = 0, 1, \dots, N - 1$：从$t = kh$出发，用经典龙格-库塔法对$X' = A(t)X$走一步
4. 返回$X$，它是$M = \Phi(T, 0)$的近似值
:::

`floquet` 包中的函数 `Monodromy` 在 `examples/N4/floquet/floquet.go` 中对矩阵 $X$ 应用 @alg:foe-rk4 的步骤：

```go file=examples/N4/floquet/floquet.go region=monodromy
x := make([][]float64, n)
for i := range x {
    x[i] = make([]float64, n)
    x[i][i] = 1
}
h := period / float64(steps)
for k := 0; k < steps; k++ {
    t := float64(k) * h
    k1 := mul(a(t), x)
    k2 := mul(a(t+h/2), add(x, h/2, k1))
    k3 := mul(a(t+h/2), add(x, h/2, k2))
    k4 := mul(a(t+h), add(x, h, k3))
    for i := range x {
        for j := range x[i] {
            x[i][j] += h / 6 * (k1[i][j] + 2*k2[i][j] + 2*k3[i][j] + k4[i][j])
        }
    }
}
return x
```

由@thm:dep-global-error，结果的误差阶为$h^4$。该包的测试检查了上面的例子：用$2000$步算出的$M$的迹与$-e^{\pi/2} - e^{-\pi}$一致到$10^{-8}$，其行列式与$e^{-\pi/2}$一致到$10^{-10}$。

::: check chk:lvar-floquet
1. $x' = (1 + \cos t) x$（周期为$2\pi$）的单值矩阵和乘子是什么？
2. 周期为$T$的$\mathbb{R}^2$中的系统，其乘子为$\frac12$和$3$。零解稳定吗？是否存在趋于$\mathbf{0}$的解？
3. 为什么单值矩阵的迹与起始时间无关？
:::
