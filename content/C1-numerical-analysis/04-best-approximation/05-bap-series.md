---
title: 切比雪夫级数
---

$E_n(f)$以什么速度下落？对于$e^{x}$，Go例子中的@sec:bap-near-best给出$E_8 = 1.1 \cdot 10^{-8}$；对于$\lvert x \rvert$，我们得到$E_{10} = 0.028$。Runge函数$1/(1 + 25 x^2)$在整个实轴上是解析的，但其误差下降速度远慢于$e^{x}$。Chebyshev多项式展开式的系数清晰地展示了三种不同的衰减速率，如@fig:bap-coefficients所示。

::: figure fig:bap-coefficients {fig=c1-bap-coefficients width=0.95}
切比雪夫系数$\lvert a_k \rvert$随$k$的变化，采用十的幂刻度，对应$e^{x}$（黑点）、Runge函数$1/(1 + 25 x^2)$（强调色）和$\lvert x \rvert$（空心点）。两个偶函数的奇数系数为$0$，未画出。$e^{x}$的系数通过$k = 14$达到$10^{-15}$；Runge函数的系数沿虚线$\rho^{-k}$变化，其中$\rho = 1.2198$；而$\lvert x \rvert$的系数像$k^{-2}$一样衰减。
:::

## 这个级数

在$x = \cos \theta$下，函数$f \in C[-1, 1]$变为$F(\theta) = f(\cos \theta)$，这是一个偶函数且$2\pi$-周期函数。其傅里叶级数仅含余弦项，且$\cos k\theta = T_k(x)$。

::: definition def:bap-chebyshev-series (切比雪夫级数)
$f \in C[-1, 1]$的切比雪夫系数是
$$ a_k = \frac{2}{\pi} \int_{-1}^{1} \frac{f(x) T_k(x)}{\sqrt{1 - x^2}} \, dx = \frac{2}{\pi} \int_0^{\pi} f(\cos \theta) \cos k\theta \, d\theta \qquad (k \ge 1) , $$ {#eq:bap-cheb-coeff}
$a_0$是这个表达式与$k = 0$的一半。$f$的**切比雪夫级数**是$\sum_{k \ge 0} a_k T_k(x)$，$f_n = \sum_{k = 0}^{n} a_k T_k$是其次数为$n$的截断形式。
:::

::: lean def:bap-chebyshev-series
:::

$a_k$是$F$的傅里叶系数，即 A1 中离散系数的连续形式（@def:fourier-coefficient）。由@eq:bap-chebyshev-orth可知，它们也是正交基$T_k$的系数@eq:bap-ls-orth，因此$f_n$是在权$(1 - x^2)^{-1/2}$下的2-范数中次数为$n$的最佳逼近。例如，对$e^{x}$有$a_k = 2 I_k(1)$，其中贝塞尔函数为$I_k$：
$$ e^{x} = 1.2661 + 1.1303 \, T_1(x) + 0.2715 \, T_2(x) + 0.0443 \, T_3(x) + 0.0055 \, T_4(x) + \cdots . $$
反例：$e^{x}$、$1, 1, \frac{1}{2}, \frac{1}{6}, \frac{1}{24}$的泰勒系数衰减得更慢。泰勒级数是在某一点附近的最佳展开，而切比雪夫级数则将精度分布在区间内。

实际上，我们从样本中计算系数。在$\theta$中，使用$n + 1$个点$\theta_j = j\pi/n$的梯形法则给出
$$ c_k = \frac{2}{n} \sum_{j = 0}^{n}{}'' f(\cos \theta_j) \cos k\theta_j , $$ {#eq:bap-coeff-sum}
其中，双引号将各项$j = 0$和$j = n$减半，$c_0$和$c_n$也各自减半。在点$\theta_j$处余弦函数满足离散正交性，因此这些就是$f$在切比雪夫点上的插值函数的精确系数：$\sum_k c_k T_k$取值为$f(\cos \theta_j)$。Go函数直接求和，需$O(n^2)$次运算；第五章则通过FFT实现，需$O(n \log n)$次运算。

```go file=examples/C1/approx/approx.go region=chebyshev-coeffs
fx := make([]float64, n+1)
for j := range fx {
    fx[j] = f(math.Cos(float64(j) * math.Pi / float64(n)))
}
c := make([]float64, n+1)
for k := 0; k <= n; k++ {
    s := 0.0
    for j := 0; j <= n; j++ {
        term := fx[j] * math.Cos(float64(j*k)*math.Pi/float64(n))
        if j == 0 || j == n {
            term /= 2 // the end points count half
        }
        s += term
    }
    c[k] = 2 * s / float64(n)
}
c[0] /= 2
c[n] /= 2
return c
```

## 衰减与光滑性

第一个问题是关于具有有限阶导数的函数。对于在$[-1, 1]$上连续可微、除了有限个点外可能有跳跃的函数$g$，我们令$V(g)$等于$\int_{-1}^{1} \lvert g' \rvert \, dx$加上所有跳跃大小的和。这就是函数$g$的总变差。

::: proposition prop:bap-bv-decay (有限光滑性的衰减) {lean="none: Mathlib has no Chebyshev series, and the proof needs integration by parts against a function of bounded variation"}
设$\nu \ge 0$，设$f, f', \dots, f^{(\nu - 1)}$在$[-1, 1]$上连续，并设$f^{(\nu)}$属于上述类型，总变差为$V$。则对$k > \nu$，
$$ \lvert a_k \rvert \le \frac{2V}{\pi \, k (k - 1) \cdots (k - \nu)} . $$
:::

::: proof
我们证明$\nu = 0$的情形；$\nu = 1$的情形留作练习，一般情形见[@trefethen2019定理 7.1]。设$G(\theta) = f(\cos \theta)$，并设$0 < \theta_1 < \dots < \theta_m < \pi$为$f$发生跳跃或$f'$不存在的点的像。在这些点之间的每一段上分部积分：
$$ \int G(\theta) \cos k\theta \, d\theta = \Bigl[ G(\theta) \frac{\sin k\theta}{k} \Bigr] - \frac{1}{k} \int G'(\theta) \sin k\theta \, d\theta . $$
在$\theta = 0$和$\pi$处，正弦为$0$，因此边界项相加得$-\frac{1}{k} \sum_i J_i \sin k\theta_i$，其中$J_i$是$G$在$\theta_i$处的跃变。由于$\lvert \sin \rvert \le 1$，
$$ \lvert a_k \rvert \le \frac{2}{\pi k} \Bigl( \sum_i \lvert J_i \rvert + \int_0^{\pi} \lvert G'(\theta) \rvert \, d\theta \Bigr) = \frac{2V}{\pi k} . $$
最后一步成立，因为$x = \cos \theta$是单调的：跳跃相同，而且$\int_0^{\pi} \lvert G' \rvert \, d\theta = \int_{-1}^{1} \lvert f' \rvert \, dx$。
:::

对于$\lvert x \rvert$，我们可以取$\nu = 1$：导数为$\operatorname{sign} x$，有一个大小为$2$的跳跃，以及$V = 2$。该界限为$4/(\pi k (k - 1))$，而真正的偶数系数大小为$4/(\pi (k^2 - 1))$。使用$\nu = 0$时，该界限仅给出$4/(\pi k)$。

## 解析函数

Runge函数在$[-1, 1]$上光滑，但其系数仅以几何速率$\rho^{-k}$衰减。衰减速率由复平面上的极点$\pm i/5$决定，见以下曲线。

::: definition def:bap-bernstein-ellipse (Bernstein 椭圆)
对于$\rho > 1$，**伯恩斯坦椭圆**$E_\rho$是圆$\lvert z \rvert = \rho$在映射$x = \frac{1}{2}(z + z^{-1})$下的像。它是一个焦点为$\pm 1$、半轴为$\frac{1}{2}(\rho + \rho^{-1})$和$\frac{1}{2}(\rho - \rho^{-1})$的椭圆。
:::

::: lean def:bap-bernstein-ellipse
:::

这个映射把单位圆周映到$[-1, 1]$上，每个点映两次，并把环形区域$1 < \lvert z \rvert < \rho$映到$E_\rho$的内部去掉实区间后的区域。取$\rho = \lvert x_0 + \sqrt{x_0^2 - 1} \rvert$时，点$x_0$位于$E_\rho$上，其中根的选取使这个值至少为$1$。取$x_0 = i/5$，可得$\rho = \frac{1}{5} + \sqrt{1.04} = 1.2198$，如@fig:bap-bernstein-ellipses所示。

::: figure fig:bap-bernstein-ellipses {fig=c1-bap-bernstein-ellipses width=0.7}
区间$[-1, 1]$（粗线）周围的伯恩斯坦椭圆$E_\rho$分别对应$\rho = 1.22$、$1.5$和$2$。龙格函数的极点$\pm i/5$（圆点）位于椭圆$\rho = 1.2198$上（加重点标记）。
:::

::: theorem thm:bap-analytic-decay (解析函数的衰减性) {lean="none: the proof needs Chebyshev series and a contour integral on the Bernstein ellipse, which Mathlib does not have"}
设$f$在由$E_\rho$所围成的开区域内解析，且在该区域内有$\lvert f \rvert \le M$。则
1. 对$k \ge 1$，有$\lvert a_k \rvert \le 2M \rho^{-k}$；
2. 对截断多项式$f_n$，有$\lVert f - f_n \rVert_\infty \le \dfrac{2M \rho^{-n}}{\rho - 1}$；
3. 对切比雪夫点$\cos(j\pi/n)$处的插值多项式$p_n$，有$\lVert f - p_n \rVert_\infty \le \dfrac{4M \rho^{-n}}{\rho - 1}$。
:::

::: proof
1. 函数$\Phi(z) = f\bigl( \frac{1}{2}(z + z^{-1}) \bigr)$在环域$\rho^{-1} < \lvert z \rvert < \rho$内解析，且在该环域内有$\lvert \Phi \rvert \le M$和$\Phi(z) = \Phi(1/z)$。在单位圆周$\Phi(e^{i\theta}) = f(\cos \theta)$上，该函数关于$\theta$是偶函数，所以
$$ a_k = \frac{1}{\pi} \int_{-\pi}^{\pi} \Phi(e^{i\theta}) e^{-ik\theta} \, d\theta = \frac{1}{\pi i} \oint_{\lvert z \rvert = 1} \Phi(z) \, z^{-k - 1} \, dz . $$
由柯西定理，把圆$\lvert z \rvert = 1$换成圆$\lvert z \rvert = s$（其中$1 < s < \rho$），积分值不变。在这个圆上，被积函数的绝对值至多为$M s^{-k - 1}$，圆周长为$2\pi s$，所以$\lvert a_k \rvert \le 2M s^{-k}$。令$s \to \rho$。
2. 第1部分表明该级数一致收敛，其和为$f$，因为$F$是其傅里叶级数之和。由于$\lvert T_k \rvert \le 1$，所以$\lVert f - f_n \rVert_\infty \le \sum_{k > n} 2M \rho^{-k} = 2M \rho^{-n}/(\rho - 1)$。
3. 当$x_j = \cos(j\pi/n)$满足$k = 2mn \pm r$时，$0 \le r \le n$满足$T_k(x_j) = \cos(k j\pi/n) = \cos(r j\pi/n) = T_r(x_j)$。所以当$k > n$时，$T_k$的插值多项式是某个$T_r$，满足$r \le n$；这就是混叠现象。插值是线性的，级数在节点处收敛，所以$p_n = f_n + \sum_{k > n} a_k T_{r(k)}$，从而$f - p_n = \sum_{k > n} a_k (T_k - T_{r(k)})$。每一项至多为$2 \lvert a_k \rvert$，第1部分给出了这个界。
:::

这个定理解释了@fig:bap-coefficients中加重点标记的来历，以及@fig:itp-convergence中切比雪夫插值的收敛性。对龙格函数，$M$随$\rho \to 1.2198$无限增长，但每个更小的$\rho$都可行，而$p_n$的观测误差接近$\rho^{-n}$：对$2.26 \cdot 10^{-9}$，$n = 100$与$1.2198^{-100} = 2.35 \cdot 10^{-9}$相比。对于像$e^{x}$这样的整函数，每个$\rho$都可行，所以系数比任何几何数列衰减得都快。反例：$\lvert x \rvert$在$0$处不解析，而该点位于每个$E_\rho$内部，所以定理不适用，系数只按代数速度衰减。

::: pitfall pit:bap-complex-poles
区间上的光滑性并不能决定收敛速率。龙格函数与$1/(1 + x^2)$在实轴上都是解析的，但后者的极点$\pm i$给出$\rho = 1 + \sqrt{2}$，所以每增加一个次数大约得到$0.38$位数字，而龙格函数只有$0.086$位。要看复平面上最近的奇点，并用椭圆$E_\rho$来衡量，而不是只看它到区间的距离。
:::

::: check chk:bap-series
1. 由$T_3 = 4x^3 - 3x$求$x^3$的切比雪夫系数。
2. 对$f(x) = 1/(x - 2)$在$[-1, 1]$上的$\rho$是多少？每增加一个次数大约能多得到多少位数字？
3. 用@prop:bap-bv-decay与$\nu = 0$估计$\operatorname{sign} x$的系数的界，并与$\lvert x \rvert$比较。
:::
