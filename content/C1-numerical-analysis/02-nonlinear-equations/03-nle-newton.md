---
title: 牛顿法
---

牛顿法$x_{n + 1} = x_n - f(x_n)/f'(x_n)$在@def:newton-iteration上从$x^3 - 2x - 5$开始，经过$x_0 = 3$后在六步内收敛到$p$。Go示例打印了$n$、$x_n$、$e_n$和$e_{n + 1}/e_n^2$，然后显示下方的一个第二个示例运行：

```text
0 3  9.05e-01 0.3238
1 2.3599999999999999  2.65e-01 0.4633
2 2.1271967801588163  3.26e-02 0.5485
3 2.095136036933634  5.85e-04 0.5627
4 2.0945516738242675  1.92e-07 0.5645
 3.0e-04 6.8e-08 3.3e-15 -2.2e-16
```

这些商趋近于 $f''(p)/(2 f'(p)) = 6p/(2(3p^2 - 2)) = 0.5630$。于是 $x_5$ 的误差为 $2.1 \cdot 10^{-14}$，且 $x_6 = p$。Go 中的一步是：

```go file=examples/C1/roots/newton.go region=newton
x := xs[n]
dx := f(x) / df(x)
xs = append(xs, x-dx)
if math.Abs(dx) <= tol || math.IsNaN(dx) {
    break
}
```

## 局部定理

@thm:newton-quadratic用 $K e_n^2$ 给出误差的上界。下面的定理给出精确的误差及其极限。

::: theorem thm:nle-newton-local (牛顿法的局部收敛性) {lean="none: the proof needs Taylor's theorem with a remainder at each step and an induction that keeps the points in the interval, and it is long"}
设 $f$ 在 $I = [p - r, p + r]$ 上二次连续可微，且 $f(p) = 0$、$\lvert f' \rvert \ge m > 0$、$\lvert f'' \rvert \le M$ 在 $I$ 上成立，并令 $K = M/(2m)$。

1. 若 $x_n \in I$，则存在位于 $x_n$ 与 $p$ 之间的 $\xi_n$，使 $e_{n + 1} = \dfrac{f''(\xi_n)}{2 f'(x_n)} e_n^2$。
2. 若$x_0 \in I$且$K \lvert e_0 \rvert < 1$，则所有$x_n$都在$I$、$\lvert e_{n + 1} \rvert \le K e_n^2$和$x_n \to p$中。
3. 此外，若对所有$n$都有$e_n \ne 0$，则$e_{n + 1}/e_n^2 \to f''(p)/(2 f'(p))$。
:::

::: proof
1. 泰勒定理在$x_n$处给出$0 = f(p) = f(x_n) - f'(x_n) e_n + \tfrac12 f''(\xi_n) e_n^2$。除以$f'(x_n)$，并使用$x_{n + 1} = x_n - f(x_n)/f'(x_n)$。
2. 第一部分给出$\lvert e_{n + 1} \rvert \le K e_n^2 = (K \lvert e_n \rvert) \lvert e_n \rvert < \lvert e_n \rvert$，因此$x_{n + 1} \in I$且$K \lvert e_{n + 1} \rvert < K \lvert e_n \rvert$。由归纳法得$K \lvert e_n \rvert \le (K \lvert e_0 \rvert)^{2^n} \to 0$。
3. $\xi_n \to p$和$x_n \to p$，以及$f''$和$f'$都是连续的。
:::

对$x^3 - 2x - 5$和$r = 0.5$，得到$m = f'(p - r) = 5.628$、$M = f''(p + r) = 15.57$和$K = 1.383$。于是$K r = 0.69 < 1$，所以$[1.59, 2.59]$中的每个$x_0$都行得通。起点$x_0 = 3$在区间外，下一个命题会处理它。

::: proposition prop:nle-newton-convex (单调收敛) {lean="none: the proof needs Taylor's theorem with a remainder at each step and a monotone limit, and it is long"}
设$f$在$[a, b]$上二阶可微，且有根$p$。设$f'$在$[a, b]$上无零点，$f''$不变号（$\ge 0$或$\le 0$）。若$f' f'' \ge 0$，则牛顿法从每个$x_0 \in [p, b]$出发都单调收敛到$p$；若$f' f'' \le 0$，则从每个$x_0 \in [a, p]$出发都如此。
:::

::: proof
对于$f' > 0$和$f'' \ge 0$，这正是@prop:num-newton-convex。牛顿法对$-f$和$f$得到的迭代点相同，而$-f$会改变$f'$和$f''$的符号。对于$\tilde{f}(x) = f(-x)$在$[-b, -a]$上的情况，迭代点是$-x_n$，且$f'$的符号改变，而$f''$的符号不变。这两次变换把其余三种情况归结为第一种。
:::

对于$x^3 - 2x - 5$在$[2, 3]$上，两个导数均为正，因此$x_0 = 3$从上方收敛。反例：$f(x) = x^3 - 2x + 2$由$x_0 = 0$得到$x_1 = 1$和$x_2 = 0$，形成一个永不收敛的循环。此处$f''$在0处变号。

## 除法与平方根

对$f(x) = 1/x - a$用牛顿法，得到$x_{n + 1} = x_n (2 - a x_n)$，无需除法。残差$r_n = 1 - a x_n$满足$r_{n + 1} = r_n^2$。对$f(y) = 1/y^2 - a$，迭代式为$y_{n + 1} = y_n (3 - a y_n^2)/2$，残差$r_n = 1 - a y_n^2$满足$r_{n + 1} = (3 r_n^2 + r_n^3)/4$。于是$\sqrt{a} = a \cdot (1/\sqrt{a})$。对$a = 2$，由$y_0 = 0.7$得$r_0 = 0.02$，输出的最后一行显示$r_1$到$r_4$，三步就达到舍入误差的水平。

## 吸引盆地

牛顿法能收敛到某个根的起点的集合，称为该根的吸引域。在复平面上，吸引域的形状可能很复杂，如@fig:nle-newton-basins对$z^3 = 1$所示。

::: figure fig:nle-newton-basins {fig=c1-nle-newton-basins width=0.6}
1 的三个立方根的牛顿法$z \leftarrow z - (z^3 - 1)/(3 z^2)$，每种颜色对应一个根。图片具有旋转$120^\circ$的对称性。在任意两个吸引域相交的线附近，三种颜色在任意尺度下都会出现。
:::

## 多重根

在重数为$m \ge 2$的根处，有$f'(p) = 0$，且@thm:nle-newton-local不适用。

::: proposition prop:nle-multiple-root (牛顿法在重根处的情况)
设$f(x) = (x - p)^m h(x)$，其中$m \ge 2$，$h$连续可微且$h(p) \ne 0$。则牛顿映射$N$满足$(N(x) - p)/(x - p) \to (m - 1)/m$，因此收敛是线性的。修正映射$N_m(x) = x - m f(x)/f'(x)$满足
$$ \frac{N_m(x) - p}{(x - p)^2} \to \frac{h'(p)}{m h(p)} \qquad (x \to p) . $$
:::

::: proof
令$e = x - p$。则$f'(x) = e^{m - 1} (m h + e h')$，所以$f/f' = e h/(m h + e h')$。因此
$$ N(x) - p = e \Bigl( 1 - \frac{h}{m h + e h'} \Bigr) , \qquad N_m(x) - p = \frac{e^2 h'}{m h + e h'} , $$
其中$h$和$h'$在$x$处取值。令$x \to p$。
:::

::: lean prop:nle-multiple-root
:::

取$f(x) = (x - 1)^3 (x + 2)$，即$x^4 - x^3 - 3x^2 + 5x - 2$，从$x_0 = 2$开始。普通误差每步缩小到$2/3$，修正后的误差满足$e_{n + 1} \approx e_n^2/9$，因为$h'(1)/(3 h(1)) = 1/9$。Go 示例打印了$n = 10$和$30$时的普通误差、比值$e_{20}/e_{19}$，以及修正后的误差：

```text
plain: 2.0e-02 5.9e-06 rate 0.6667
 7.7e-02 6.4e-04 4.5e-08 4.5e-08
```

两次运行都没有达到 1。在根附近$f(x) \approx 3 e^3$，而霍纳法的舍入误差量级为$u \sum \lvert a_i \rvert = 12u$（由@thm:flp-horner-backward），所以一旦$\lvert e \rvert \lesssim (4u)^{1/3} = 7.6 \cdot 10^{-6}$，计算出的$f$就只是噪声。重数为$m$的根只能算到约$u^{1/m}$的精度；参见@fig:nle-multiple-root。

::: figure fig:nle-multiple-root {fig=c1-nle-multiple-root width=0.85}
牛顿法从$x_0 = 2$出发，求$(x - 1)^3 (x + 2)$的三重根。普通误差（点）每步减小$2/3$，停在$4.4 \cdot 10^{-6}$，此时$f$算得 0。修正后的迭代用三步达到$4.5 \cdot 10^{-8}$。虚线为$(4u)^{1/3}$。
:::

::: pitfall pit:nle-newton-unsafe
没有括号区间或步数上限，就不要运行牛顿法。$f'$的零点会把下一个点送到很远的地方，而循环永远不会结束。
:::

::: check chk:nle-newton
1. 从$x_0 = 2$出发，对$x^2 - 2$做两次牛顿迭代。
2. 证明除法步骤中的$1 - a x_{n + 1} = (1 - a x_n)^2$。
3. 牛顿法在重根处的收敛速度是多少？如何恢复二阶收敛性？
:::
