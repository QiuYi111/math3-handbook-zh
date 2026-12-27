---
title: 最佳逼近
---

Weierstrass 定理说，多项式可以任意接近每个$f \in C[a, b]$。但它没有说给定次数的多项式能接近到什么程度。本节中，$P_n$是次数至多为$n$的实多项式空间，它是$C[a, b]$的线性子空间，维数为$n + 1$，而$\lVert \cdot \rVert$是$[a, b]$上的最大范数。

## 存在性

::: definition def:sw-best-approximation (最佳一致逼近)
设$f \in C[a, b]$和$n \ge 0$。数
$$ E_n(f) = \inf_{p \in P_n} \lVert f - p \rVert $$
是次数为$n$的最佳逼近的误差。满足$\lVert f - p^* \rVert = E_n(f)$的多项式$p^* \in P_n$是$f$的**最佳一致逼近**，次数为$n$。
:::

::: lean def:sw-best-approximation
:::

$E_n(f)$随$n$增大而减小，因为$P_n \subseteq P_{n+1}$；由 Weierstrass 定理，它们趋于$0$。

::: proposition prop:sw-best-exists (最佳逼近存在)
对每个$f \in C[a, b]$和$n \ge 0$，都存在$f$的次数为$n$的最佳一致逼近。
:::

::: proof
设$B = \{ p \in P_n : \lVert p \rVert \le 2 \lVert f \rVert \}$。空间$P_n$是有限维的，因此闭且有界的集合$B$由@cor:nsp-finite-dim可知是紧集。映射$p \mapsto \lVert f - p \rVert$连续，所以它在$B$上于某点$p^*$处取得最小值（@thm:mcont-extreme-value）。对$p \notin B$，有
$$ \lVert f - p \rVert \ge \lVert p \rVert - \lVert f \rVert > \lVert f \rVert = \lVert f - 0 \rVert \ge \lVert f - p^* \rVert , $$
因为$0 \in B$。所以$p^*$是$P_n$上的最小值点。
:::

当$n = 0$时，答案可以明确写出。设$M$和$m$分别是$f$的最大值和最小值。最佳常数为$c = (M + m)/2$，误差为$E_0(f) = (M - m)/2$。误差$f - c$在满足$f = M$的点处取值$E_0(f)$，在满足$f = m$的点处取值$-E_0(f)$。切比雪夫定理指出，对每个$n$，这种变号交替刻画了最佳逼近。

## 等振幅交替

::: proposition prop:sw-vallee-poussin (de la Vallée Poussin 下界)
设$f \in C[a, b]$和$p \in P_n$。假设在$n + 2$个点$a \le x_0 < x_1 < \dots < x_{n+1} \le b$处，值$f(x_i) - p(x_i)$非零且符号交替。那么
$$ E_n(f) \ge \min_{0 \le i \le n+1} |f(x_i) - p(x_i)| . $$
:::

::: proof
设$\mu$为右端的最小值，并假设某个$q \in P_n$满足$\lVert f - q \rVert < \mu$。那么$r = q - p = (f - p) - (f - q)$属于$P_n$。在每个$x_i$处，项$(f - p)(x_i)$的绝对值至少为$\mu$，且$|(f - q)(x_i)| < \mu$。所以$r(x_i)$与$(f - p)(x_i)$同号，且这些符号交替。由介值定理（@thm:intermediate-value），$r$在$n + 1$个区间$(x_{i-1}, x_i)$的每一个中都有零点。次数至多为$n$的多项式若有$n + 1$个零点，就必为$0$，但$r(x_0) \ne 0$。所以对一切$q \in P_n$都有$\lVert f - q \rVert \ge \mu$。
:::

::: theorem thm:sw-equioscillation (切比雪夫等振幅定理)
设$f \in C[a, b]$和$p \in P_n$，并令$E = \lVert f - p \rVert$。则$p$是$f$关于次数为$n$的最好一致逼近，当且仅当存在$n + 2$个点$a \le x_0 < x_1 < \dots < x_{n+1} \le b$以及一个符号$\sigma \in \{1, -1\}$，使得
$$ f(x_i) - p(x_i) = \sigma (-1)^i E \qquad (i = 0, 1, \dots, n + 1) . $$
:::

该条件说明误差的绝对值最大$n + 2$次，且符号交替变化。这称为**等波振荡**。@fig:sw-remez-error中展示了$e^x$和$n = 3$的情况。

::: proof
若$E = 0$，则$f = p$，且对任意点均等号成立。设$E > 0$，并令$e = f - p$。

假设这些点存在。由@prop:sw-vallee-poussin，$E_n(f) \ge E = \lVert f - p \rVert$，可知$p$是最优逼近。

反过来，设$p$是最佳逼近，且假设不存在如定理所述的$n + 2$个点。我们构造$q \in P_n$和$\lambda > 0$，使得$\lVert e - \lambda q \rVert < E$。则$p + \lambda q$是更好的逼近，这不可能。

由@thm:mcont-heine-cantor可知，存在一个$\delta > 0$，其在$|s - t| < \delta$上具有$|e(s) - e(t)| < E/2$。将$[a, b]$分割为长度小于$\delta$的闭区间。当某个区间包含点$t$且该点具有$|e(t)| = E$时，标记该区间。在被标记的区间$|e| > E/2$上，$e$具有一个符号。两个符号相反的标记区间不能共享端点，因为$e$会在该端点处位于$E/2$之上，又位于$-E/2$之下。

从左到右，忽略未标记的区间，将标记的区间按相同符号合并成最大的连续段。称这些段为$G_1, \dots, G_k$。它们的符号交替出现，且$k \ge 1$，因为$|e|$取值为$E$。若$k \ge n + 2$，则在前$n + 2$组中各取一个满足$|e| = E$的点，就得到定理中的点。所以$k \le n + 1$。

在$G_j$的最后一个区间与$G_{j+1}$的第一个区间之间，至少有一个未标记的区间。取其中一点$z_j$，其中$j = 1, \dots, k - 1$，并令
$$ q(t) = \sigma \prod_{j=1}^{k-1} (z_j - t) , $$
选取$\sigma = \pm 1$使得$q$在$G_1$上与$e$同号。则$q \in P_n$，因为$k - 1 \le n$。式$q$的符号恰好在点$z_j$处改变，因此$q$在每个标记区间上与$e$同号，并且在这些区间上$q \ne 0$成立。

未标记的区间构成一个紧集，在其上$|e| < E$，因此存在某个$E' < E$使得在其上$|e| \le E'$。选取$\lambda > 0$满足$\lambda \lVert q \rVert < E - E'$和$\lambda \lVert q \rVert < E/2$。在未标记的区间上，$|e - \lambda q| \le E' + \lambda \lVert q \rVert < E$。在标记的区间上，当$e > 0$时，有$q > 0$，所以
$$ 0 < \frac E2 - \lambda \lVert q \rVert < e - \lambda q < e \le E , $$
而在$e < 0$的标记区间上，符号相反的情形同样成立。因此在每一点处有$|e - \lambda q| < E$。函数$|e - \lambda q|$的最大值在某点处取得（@thm:mcont-extreme-value），所以$\lVert e - \lambda q \rVert < E$。
:::

对于$[-1, 1]$和$n = 1$上的$f(x) = e^x$，直线$c + sx$的误差是凸的。因此它只能在$-1$、$x_1$和$1$三处等波振荡。在$x_1$处误差取得最小值，所以$e^{x_1} = s$。方程$e(-1) = E$、$e(x_1) = -E$和$e(1) = E$给出
$$ s = \sinh 1 = 1.17520 , \qquad x_1 = \ln s = 0.16144 , \qquad E = \tfrac12 \big( e^{-1} + s x_1 \big) = 0.27880 , $$
并且 $c = e^{-1} + s - E = 1.26428$。@exr:sw-unique表明最佳逼近是唯一的。

## 切比雪夫多项式

::: definition def:sw-chebyshev-polynomial (切比雪夫多项式)
对于$n \ge 0$，**切比雪夫多项式**$T_n$是定义在$[-1, 1]$上的函数。
$$ T_n(\cos \theta) = \cos n\theta \qquad (0 \le \theta \le \pi) . $$
:::

::: lean def:sw-chebyshev-polynomial
:::

公式$\cos (n + 1)\theta + \cos (n - 1)\theta = 2 \cos\theta \cos n\theta$给出了递推关系。
$$ T_0(x) = 1 , \qquad T_1(x) = x , \qquad T_{n+1}(x) = 2x T_n(x) - T_{n-1}(x) . $$ {#eq:sw-chebyshev-recurrence}
所以$T_n$是一个次数为$n$的多项式，且当$n \ge 1$时其首项系数为$2^{n-1}$。例如，$T_2(x) = 2x^2 - 1$和$T_3(x) = 4x^3 - 3x$。在$[-1, 1]$上，有$|T_n| \le 1$，并且
$$ T_n\Big( \cos \frac{k\pi}{n} \Big) = (-1)^k \qquad (k = 0, 1, \dots, n) . $$
所以$T_n$在$n + 1$个点处取到绝对值最大值$1$，且符号交替（@fig:sw-chebyshev）。它的零点是这$n$个点：$\cos\big( (2k - 1)\pi / (2n) \big)$，其中$k = 1, \dots, n$。

::: figure fig:sw-chebyshev {fig=n3-sw-chebyshev width=0.85}
切比雪夫多项式$T_5(x) = 16x^5 - 20x^3 + 5x$定义在$[-1, 1]$上。它在六个点$\cos(k\pi/5)$处取值为$\pm 1$，符号交替（见圆点），并且有五个零点。这些点在$\pm 1$附近密集分布。
:::

::: proposition prop:sw-chebyshev-minimal (切比雪夫多项式具有最小范数。)
设$n \ge 1$。任意次数为$n$、首项系数为$1$的多项式$p(x) = x^n + \dots$都满足$\max_{[-1, 1]} |p| \ge 2^{1-n}$。当$p = 2^{1-n} T_n$时取等号。
:::

::: proof
写出$p = x^n - r$，其中$r \in P_{n-1}$。则$\max |p| = \lVert x^n - r \rVert \ge E_{n-1}(x^n)$。多项式$r_0 = x^n - 2^{1-n} T_n$属于$P_{n-1}$，因为首项相互抵消。误差$x^n - r_0 = 2^{1-n} T_n$在$n + 1 = (n - 1) + 2$个点$\cos(k\pi/n)$处取值为$\pm 2^{1-n}$，且符号交替。由@thm:sw-equioscillation可知，$r_0$是次数为$n - 1$的最佳逼近，并且$E_{n-1}(x^n) = 2^{1-n}$。
:::

在多项式在点$x_0, \dots, x_n$处插值的误差公式中，出现乘积$(x - x_0) \cdots (x - x_n)$。它是次数为$n + 1$的首一多项式，当$x_i$取为$T_{n+1}$的零点时，它的范数最小。因此，在这些点处插值接近最佳逼近，如下表所示。

## 雷梅斯算法

当$n \ge 2$时，$e^x$的最佳逼近没有闭式解。叶夫根尼·列梅兹于1934年提出了一个算法，通过逐步交换来找到@thm:sw-equioscillation中的点。一组$n + 2$个点$x_0 < \dots < x_{n+1}$称为参考点。

::: algorithm alg:sw-remez (列梅兹交换算法)
$f \in C[-1, 1]$，度数 $n$，一个包含 $m + 1$ 个点的网格和一个容差 $\tau > 0$。输出：$p \in P_n$ 以及两个边界 $|E| \le E_n(f) \le \lVert f - p \rVert$，其中范数是在网格上计算的。

1. 使用网格$-1 + 2j/m$进行$j = 0, \dots, m$。
2. 从参考$x_i = -\cos\big( i\pi/(n + 1) \big)$开始，考虑$T_{n+1} = \pm 1$的点。
3. 解$n + 2$个线性方程$p(x_i) + (-1)^i E = f(x_i)$，求$n + 1$个系数$p$及数值$E$。
4. 在网格上计算$e = f - p$。将网格划分为若干段，其中$e$保持一个符号，每段取一个最大的$|e|$。当点的数量超过$n + 2$时，去掉末端值较小的$|e|$点。
5. 因为$e$在参考点交替，所以$|E| \le E_n(f)$由@prop:sw-vallee-poussin。当$\lVert f - p \rVert \le (1 + \tau)|E|$时停止。
6. 否则，第4步的点构成新的参考点。转到第3步。
:::

```go file=examples/N3/approx/approx.go region=remez
for it := 1; it <= 50; it++ {
    c, level := levelled(f, ref) // step 3: the levelled equations
    worst := 0.0
    for i, x := range xs {
        e[i] = f(x) - ChebVal(c, x)
        worst = math.Max(worst, math.Abs(e[i]))
    }
    res = Result{c, math.Abs(level), worst, ref, it}
    if worst <= (1+tol)*math.Abs(level) { // step 5: |E| <= E(n)(f) <= worst
        break
    }
    next := extremes(e, xs, n) // step 4: one extreme in each run of one sign
    if len(next) < n+2 {
        break // the grid is too coarse to see n+2 runs
    }
    ref = next // step 6: the exchange
}
```

程序以基$T_0, \dots, T_n$存储$p$的系数，这样线性方程组保持良好的条件数。对于$f(x) = e^x$，使用$200001$个点的网格和$\tau = 10^{-9}$，测试会打印下表中的数值。“插值多项式”一列给出的是在$T_{n+1}$的零点处插值$e^x$所得多项式的误差。

| $n$ | 最佳误差 | 轮数 | 插值多项式 | 比值 |
| --- | --- | --- | --- | --- |
| 1 | $2.7880 \cdot 10^{-1}$ | 2 | $3.7225 \cdot 10^{-1}$ | 1.335 |
| 2 | $4.5017 \cdot 10^{-2}$ | 3 | $5.6468 \cdot 10^{-2}$ | 1.254 |
| 3 | $5.5284 \cdot 10^{-3}$ | 3 | $6.6569 \cdot 10^{-3}$ | 1.204 |
| 4 | $5.4667 \cdot 10^{-4}$ | 3 | $6.3970 \cdot 10^{-4}$ | 1.170 |
| 5 | $4.5206 \cdot 10^{-5}$ | 3 | $5.1796 \cdot 10^{-5}$ | 1.146 |
| 6 | $3.2109 \cdot 10^{-6}$ | 3 | $3.6201 \cdot 10^{-6}$ | 1.127 |

这里三轮第3步就足够了，因为起始参考点接近最终参考点。对于$n = 1$，最佳误差与上面的$E = 0.27880$一致。对于$n = 3$，最终参考点是$-1$、$-0.6822$、$0.0495$、$0.7317$和$1$，@fig:sw-remez-error给出了误差。

::: figure fig:sw-remez-error {fig=n3-sw-remez-error width=0.85}
次数为$3$的$e^x$在$[-1, 1]$上的最佳逼近的误差$e^x - p_3^*(x)$，其中$p_3^*(x) = 0.99458 + 0.99567x + 0.54297x^2 + 0.17953x^3$。它在五个点$-1$、$-0.6822$、$0.0495$、$0.7317$和$1$处取值为$\pm 0.0055284$（虚线），且符号交替。
:::

::: check chk:sw-chebyshev
1. 求$x^2$在$[-1, 2]$上的次数为$0$的最佳逼近，以及等波振荡点。
2. 使用@eq:sw-chebyshev-recurrence计算$T_4$，并验证$T_4(\cos(\pi/4)) = -1$。
3. $\max_{[-1, 1]} |x^3 + a x^2 + b x + c|$的最小值是多少？
:::
