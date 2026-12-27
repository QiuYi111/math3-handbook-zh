---
title: 牛顿法
---

牛顿法利用导数。在点$x_n$附近，可导函数$f$的图像与它的切线很接近（@def:tangent-line）
$$ y = f(x_n) + f'(x_n)(x - x_n) , $$
当$f'(x_n) \ne 0$时，切线与轴交于一点。该点就是下一个近似值，如@fig:num-newton-tangents所示。

::: definition def:newton-iteration (牛顿法)
设$f$在某个区间上可导。**牛顿法**用于求解$f(x) = 0$，从一点$x_0$出发，并设定
$$ x_{n+1} = x_n - \frac{f(x_n)}{f'(x_n)} , \qquad n = 0, 1, 2, \ldots $$ {#eq:num-newton}
只要 $f'(x_n) \ne 0$ 成立。它是$N(x) = x - f(x)/f'(x)$的不动点迭代。
:::

::: figure fig:num-newton-tangents {fig=n1-newton-tangents width=1.0}
用牛顿法求解$f(x) = x^3 - x - 1$，从$x_0 = 2$出发。每幅图中，$(x_n, f(x_n))$处的切线与轴的交点为$x_{n+1}$：$x_1 = 1.5455$，$x_2 = 1.3596$，$x_3 = 1.3258$。每幅图都是在前一幅的基础上放大。
:::

对于$x_0 = 1.5$，本节程序输出$n$、$x_n$和$\lvert x_n - p \rvert$：

```text
0  1.5000000000000000  1.8e-01
1  1.3478260869565217  2.3e-02
2  1.3252003989509069  4.8e-04
3  1.3247181739990537  2.2e-07
4  1.3247179572447898  4.4e-14
5  1.3247179572447461  0.0e+00
```

正确数字的个数每步大约翻倍，这就是二次收敛（@def:order-of-convergence）。二分法需要52步才能得到第5步的结果。

::: example ex:num-heron-newton (海伦迭代就是牛顿法)
对于$f(x) = x^2 - c$，其中$c > 0$，@eq:num-newton为
$$ x_{n+1} = x_n - \frac{x_n^2 - c}{2 x_n} = \frac12 \Bigl( x_n + \frac{c}{x_n} \Bigr) , $$
这就是第3章的海伦迭代 @alg:cpl-heron。
:::

泰勒定理解释了这种翻倍：在$p$处，$x_n$处的切线偏离图像的量约为$(x_n - p)^2$。

::: theorem thm:newton-quadratic (牛顿法的二次收敛性)
设$f$在$I = [p - r, p + r]$上二阶可导，且满足$f(p) = 0$，令$m > 0$和$M_2$为常数，且
$$ \lvert f'(x) \rvert \ge m \quad\text{and}\quad \lvert f''(x) \rvert \le M_2 \qquad \text{for all } x \in I . $$
设$K = M_2/(2m)$。若$x_0 \in I$且$K \lvert x_0 - p \rvert < 1$，则所有牛顿迭代点都落在$I$中，收敛到$p$，且误差$e_n = x_n - p$满足
$$ \lvert e_{n+1} \rvert \le K e_n^2 \qquad\text{and}\qquad K \lvert e_n \rvert \le (K \lvert e_0 \rvert)^{2^n} . $$ {#eq:num-newton-quadratic}
:::

::: proof
假设$x_n \in I$和$K \lvert e_n \rvert < 1$。在$x_n$处用一阶的带拉格朗日余项的泰勒定理（@thm:taylor-lagrange），可得一个介于$x_n$和$p$之间的$\xi$，使得
$$ 0 = f(p) = f(x_n) + f'(x_n)(p - x_n) + \frac{f''(\xi)}{2} (p - x_n)^2 . $$
除以$f'(x_n)$，它不等于0，使用@eq:num-newton：
$$ x_{n+1} - p = x_n - \frac{f(x_n)}{f'(x_n)} - p = \frac{f''(\xi)}{2 f'(x_n)} (x_n - p)^2 . $$ {#eq:num-newton-error}
因为$\xi$和$x_n$都在$I$中，所以有$\lvert e_{n+1} \rvert \le K e_n^2$。于是$\lvert e_{n+1} \rvert \le (K \lvert e_n \rvert) \lvert e_n \rvert < \lvert e_n \rvert \le r$，因此$x_{n+1} \in I$，且$K \lvert e_{n+1} \rvert \le (K \lvert e_n \rvert)^2 < 1$。由数学归纳法，所有迭代项都在$I$中，且$K \lvert e_n \rvert \le (K \lvert e_0 \rvert)^{2^n}$。由于$K \lvert e_0 \rvert < 1$，右边趋于0，所以$x_n \to p$。
:::

::: lean thm:newton-quadratic
:::

对于$f(x) = x^3 - x - 1$取$r = 0.12$，使得$I \subseteq [1.2, 1.45]$。在这个区间上$f'(x) = 3x^2 - 1 \ge 3.32 = m$且$f''(x) = 6x \le 8.7 = M_2$，所以$K = 8.7/6.64 \approx 1.31$。由$x_0 = 1.4$得$\lvert e_0 \rvert = 0.0753$和$K \lvert e_0 \rvert = 0.0986 < 1$。定理保证$\lvert e_2 \rvert \le 7.2 \cdot 10^{-5}$和$\lvert e_3 \rvert \le 6.8 \cdot 10^{-9}$；实际算出的误差为$2.1 \cdot 10^{-5}$和$4.2 \cdot 10^{-10}$。由@eq:num-newton-error得$e_{n+1}/e_n^2 \to f''(p)/(2 f'(p)) \approx 0.932$。

该定理是局部的：它没有说明如何找到足够接近$p$的起点。对凸的递增函数，根右侧的任何起点都可以。

::: proposition prop:num-newton-convex (凸递增函数的牛顿法)
设$f$在$[a, b]$上二阶可导，且在该区间上$f' > 0$和$f'' \ge 0$成立，又设$p \in [a, b]$且$f(p) = 0$。则对每个$x_0 \in [p, b]$，牛顿迭代项递减并收敛于$p$。
:::

::: proof
设$x_n \in [p, b]$。则$f(x_n) \ge f(p) = 0$和$f'(x_n) > 0$，所以$x_{n+1} \le x_n$。由@thm:taylor-lagrange可知，在$p$与$x_n$之间存在一个$\xi$，满足$0 = f(p) = f(x_n) + f'(x_n)(p - x_n) + f''(\xi)(p - x_n)^2/2 \ge f(x_n) + f'(x_n)(p - x_n)$。两边除以$f'(x_n)$得$p - x_n + f(x_n)/f'(x_n) \le 0$，即$x_{n+1} \ge p$。因此迭代值递减且保持在$[p, b]$内。由@thm:monotone-convergence可知，它们有极限$q \in [p, b]$。由于$f$和$f'$连续，在@cor:cont-sequential中代入$x_{n+1} = x_n - f(x_n)/f'(x_n)$得$q = q - f(q)/f'(q)$，即$f(q) = 0$。由于$f$严格递增，故$q = p$。
:::

对于$x^3 - x - 1$在$[1, 2]$中，我们有$f'(x) \ge 2$和$f''(x) = 6x > 0$，所以$[p, 2]$中的每一个起点都可行。下一个命题给出了程序的终止规则。

::: proposition prop:num-newton-stop (最后一步对误差进行了限定。)
在@thm:newton-quadratic的假设下，若$K \lvert e_n \rvert \le \tfrac12$则
$$ \lvert x_n - p \rvert \le 2 \lvert x_{n+1} - x_n \rvert \qquad\text{and}\qquad \lvert x_{n+1} - p \rvert \le 4 K \lvert x_{n+1} - x_n \rvert^2 . $$
:::

::: proof
由三角不等式及@eq:num-newton-quadratic，得$\lvert e_n \rvert \le \lvert x_{n+1} - x_n \rvert + \lvert e_{n+1} \rvert \le \lvert x_{n+1} - x_n \rvert + (K \lvert e_n \rvert) \lvert e_n \rvert \le \lvert x_{n+1} - x_n \rvert + \lvert e_n \rvert/2$。这给出了第一个上界。第二个上界由$\lvert e_{n+1} \rvert \le K e_n^2$得出。
:::

::: algorithm alg:newton (牛顿法)
1. 给定$f$和$f'$，初始值$x$，容差$\tau > 0$和步长限制$N$
2. 对于$n = 1, 2, \ldots, N$
3. | 若$f'(x) = 0$则报告水平切线并停止
4. | 令$y = x - f(x)/f'(x)$并令$s = \lvert y - x \rvert$
5. | 集合 $x = y$
6. | 如果 $s \le \tau$ 则返回 $x$
7. 报告说极限$N$已达到
:::

Go版本在某步得出非有限数值时也会停止。

```go file=examples/N1/newton/newton.go region=newton
x = x0
for n = 1; n <= maxSteps; n++ {
    d := df(x)
    if d == 0 {
        return x, n, ErrFlat
    }
    next := x - f(x)/d
    if math.IsNaN(next) || math.IsInf(next, 0) {
        return x, n, ErrNoConvergence
    }
    step := math.Abs(next - x)
    x = next
    if step <= tol {
        return x, n, nil
    }
}
```

远离根处，牛顿法可能会失效，如@fig:num-newton-failures所示。在（a）中，迭代在0和1之间反复循环，远离根$-1.769$。在（c）中，立方根给出$N(x) = -2x$，因此每一步到根0的距离都加倍，其中$f'$未定义。

::: figure fig:num-newton-failures {fig=n1-newton-failures width=0.9}
牛顿法的三种失效情形。(a) 循环：对$x^3 - 2x + 2$，迭代从 0 跳到 1，再回到 0。(b) 切线几乎水平：对$x^3 - x - 1$，从$0.5$出发的一步落在$-5$。(c) 发散：对立方根，迭代点$1, -2, 4$远离根 0。
:::

重根会使方法变慢。对于$f(x) = (x - 1)^2$，我们有$f'(1) = 0$和$N(x) = x - (x - 1)/2 = (x + 1)/2$。由$x_0 = 2$出发，迭代值为$2, 1.5, 1.25, 1.125$：误差每步减半，这是线性收敛，收敛速率为$\tfrac12$，并不优于二分法。

::: pitfall pit:num-newton-local (牛顿法是局部的)
@thm:newton-quadratic仅在起始点接近单根时保证二次收敛。从任意起始点出发，它可能循环、跳到远处或找到另一个根。稳妥的做法是先用二分法直到假设条件成立，然后用牛顿法求最后几位。
:::

::: check chk:num-newton
1. 用牛顿法求解$f(x) = x^2 - 5$，并从$x_0 = 2$出发，以分数形式计算$x_1$和$x_2$。
2. 牛顿迭代满足$K = 2$和$\lvert e_0 \rvert = 0.1$。估计$\lvert e_3 \rvert$的上界。
3. 牛顿法如何从$x_0 = 1$得到$f(x) = x^2 + 1$？
:::
