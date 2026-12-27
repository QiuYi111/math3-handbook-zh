---
title: 不动点迭代
---

方程$x = \cos x$有一个根$p = 0.7390851332151607$。从$x_0 = 1$出发的迭代$x_{n + 1} = \cos x_n$需要87步，才能在双精度下达到$p$。而$N(x) = x - (x - \cos x)/(1 + \sin x)$的迭代三步后就落在$3 \cdot 10^{-5}$以内。本节通过映射在$p$处的导数解释这一差别，并加速这个慢的迭代。

## 固定点迭代的阶数

设$g$把一个区间映射到自身。由@thm:contraction-fixed-point,压缩映射有唯一不动点$p = g(p)$，且$x_{n + 1} = g(x_n)$收敛到它。当$0 < \lvert g'(p) \rvert < 1$时，由@cor:num-local-fixed-point可知收敛是线性的，收敛速率为$e_{n + 1}/e_n \to g'(p)$。对于$g = \cos$，速率为$-\sin p = -0.6736$，所以误差每步都变号，如@fig:nle-cobweb-orders的左侧蛛网图所示。下面的定义类给出线性与二次之间的各种收敛速度。

::: figure fig:nle-cobweb-orders {fig=c1-nle-cobweb-orders width=0.9}
$x = \cos x$的蛛网图。左图：从$x_0 = 1$出发的$g = \cos$，$g'(p) = -0.6736$；蛛网向内盘旋。右图：从$x_0 = 0$出发的牛顿映射$N$，它在$p$处是平的，所以第三点与$p$的距离在$2.8 \cdot 10^{-5}$以内。
:::

::: definition def:nle-superlinear (超线性收敛)
设 $x_n \to p$ 与 $e_n = x_n - p \ne 0$。若 $e_{n + 1}/e_n \to 0$，则该序列具有 **超线性收敛**。若 $q \ge 1$ 且
$$ \lim_{n \to \infty} \frac{\lvert e_{n + 1} \rvert}{\lvert e_n \rvert^q} = \lambda \quad \text{with} \quad 0 < \lambda < \infty , $$ {#eq:nle-aec}
则$\lambda$是阶为$q$的**渐近误差常数**；当$q = 1$时，我们要求$\lambda < 1$。
:::

::: lean def:nle-superlinear
:::

这种意义下的阶 $q > 1$ 给出超线性收敛。常数 $\lambda$ 决定在 $n$ 较大时每步多获得多少位有效数字，而 $C$ 给出的界对一切 $n \ge N$ 都成立，这是由 @def:order-of-convergence 保证的。反例：$e_n = 1/n!$ 超线性收敛，但对每个 $q > 1$ 都有 $\lvert e_{n + 1} \rvert / \lvert e_n \rvert^q \to \infty$，所以任何大于 1 的阶都没有有限的常数。

::: theorem thm:nle-fixed-point-order (固定点迭代的阶数) {lean="none: the proof needs Taylor's theorem with a remainder at each step and a limit of the error ratios, and it is long"}
设 $q \ge 2$，设 $g$ 在不动点 $p$ 附近 $q$ 次连续可微，并且
$$ g'(p) = \dots = g^{(q - 1)}(p) = 0 \ne g^{(q)}(p) . $$
然后当$x_0$接近$p$时，迭代收敛到$p$，且若$e_n \ne 0$对所有$n$成立，
$$ \frac{e_{n + 1}}{e_n^q} \to \frac{g^{(q)}(p)}{q!} . $$ {#eq:nle-fp-order}
:::

::: proof
由$g'(p) = 0$可知，@cor:num-local-fixed-point给出一个包含$p$的区间，从该区间内出发，迭代收敛。带拉格朗日余项的泰勒定理给出一个位于$x_n$与$p$之间的$\xi_n$，使得
$$ e_{n + 1} = g(x_n) - g(p) = \frac{g^{(q)}(\xi_n)}{q!} e_n^q , $$
因为1到$q - 1$阶的项都消失了。由于$\xi_n \to p$，且$g^{(q)}$连续，这个商趋于@eq:nle-fp-order。
:::

对牛顿映射 $N(x) = x - f(x)/f'(x)$，由商的求导法则得 $N'(x) = f(x) f''(x)/f'(x)^2$，所以在单根处 $N'(p) = 0$：阶至少为 2。Go 函数 `FixedPoint` 运行 $x = \cos x$，它下面的输出第一行给出步数，最后一行给出最后的误差和速率 $e_{n + 1}/e_n$。

## 艾肯过程

如果$e_{n + 1} = C e_n$严格成立，那么$x_n = p + c C^n$，并由三个项确定$p$。取$\Delta x_n = x_{n + 1} - x_n$和$\Delta^2 x_n = x_{n + 2} - 2 x_{n + 1} + x_n$，**艾特肯 Δ² 过程**把$x_n$替换为
$$ \hat{x}_n = x_n - \frac{(\Delta x_n)^2}{\Delta^2 x_n} . $$ {#eq:nle-aitken}
对于$x_n = p + c C^n$我们得到$\Delta x_n = c C^n (C - 1)$和$\Delta^2 x_n = c C^n (C - 1)^2$，所以$\hat{x}_n = p$。

::: proposition prop:nle-aitken (艾特肯过程可以加速)
设 $e_{n + 1} = (C + \delta_n) e_n$与$\lvert C \rvert < 1$、$\delta_n \to 0$及$e_n \ne 0$。则当$n$充分大时，定义$\hat{x}_n$，且满足$(\hat{x}_n - p)/e_n \to 0$。
:::

::: proof
我们有 $\Delta x_n = (C - 1 + \delta_n) e_n$ 和
$$ \Delta^2 x_n = e_n \bigl( (C + \delta_{n + 1})(C + \delta_n) - 2 (C + \delta_n) + 1 \bigr) = e_n \bigl( (C - 1)^2 + \varepsilon_n \bigr) $$
以$\varepsilon_n \to 0$。由于$C \ne 1$，当$n$充分大时，$\Delta^2 x_n \ne 0$成立。
$$ \frac{\hat{x}_n - p}{e_n} = 1 - \frac{(C - 1 + \delta_n)^2}{(C - 1)^2 + \varepsilon_n} \to 1 - 1 = 0 . $$
:::

::: lean prop:nle-aitken
:::

在 Go 中，用 `d1` 和 `d2` 分别表示 $\Delta x_n$ 和 $\Delta^2 x_n$：

```go file=examples/C1/roots/fixed.go region=aitken
d1 := x[n+1] - x[n]
d2 := x[n+2] - 2*x[n+1] + x[n]
if d2 == 0 {
    return y
}
y = append(y, x[n]-d1*d1/d2)
```

## 斯特菲尔森方法

艾特肯过程作用于一个已算完的数列。**斯特芬森方法**则从每个艾特肯值重新开始迭代：由 $x_n$ 算出 $y = g(x_n)$ 和 $z = g(y)$，并取
$$ x_{n + 1} = S(x_n) , \qquad S(x) = x - \frac{(g(x) - x)^2}{g(g(x)) - 2 g(x) + x} . $$ {#eq:nle-steffensen}

```go file=examples/C1/roots/fixed.go region=steffensen
x := xs[n]
y := g(x)
z := g(y)
d := z - 2*y + x
if d == 0 {
    return xs
}
xn := x - (y-x)*(y-x)/d
```

::: theorem thm:nle-steffensen (斯特芬森方法具有二阶收敛性) {lean="none: the proof needs Taylor's theorem with a remainder for g at two points and a limit as x tends to p, and it is long"}
设 $g$ 在固定点 $p$ 处关于 $\lambda = g'(p) \ne 1$ 二阶连续可微。则对于接近 $p$ 的 $x$，$x \ne p$，@eq:nle-steffensen 的分母不为 0，且
$$ \frac{S(x) - p}{(x - p)^2} \to \frac{\lambda \, g''(p)}{2 (\lambda - 1)} \qquad (x \to p) . $$
:::

::: proof
放入$h = x - p$、$a = g(x) - p$和$b = g(g(x)) - p$。一段简单的计算可得
$$ S(x) - p = \frac{h b - a^2}{b - 2a + h} . $$
由$c = g''(p)/2$，泰勒定理得$a = \lambda h + c h^2 + o(h^2)$和$b = \lambda a + c a^2 + o(a^2) = \lambda^2 h + c (\lambda + \lambda^2) h^2 + o(h^2)$。所以$h b - a^2 = c \lambda (\lambda - 1) h^3 + o(h^3)$和$b - 2a + h = (\lambda - 1)^2 h + o(h)$，在小的$h \ne 0$时不为0。相除。
:::

该定理只要求$g'(p) \ne 1$，所以即使不动点是排斥的，斯特芬森方法也能在其附近收敛，此时$\lvert g'(p) \rvert > 1$。每步只需求两次$g$的值，也不需要导数。对于$g = \cos$，常数为$-0.1487$，经过 2、4、6 次求值后的误差分别为$-1.1 \cdot 10^{-2}$、$-1.8 \cdot 10^{-5}$、$-4.9 \cdot 10^{-11}$。Go 示例先打印$x_n$和$\hat{x}_n$的误差，再打印斯特芬森方法的误差：

```text
87 steps, error -3.3e-16, rate -0.6736, -sin p = -0.6736
n =  0: x_n  2.61e-01  Aitken -1.11e-02
n =  5: x_n -3.77e-02  Aitken -2.09e-04
n = 10: x_n  5.15e-03  Aitken -3.96e-06
n = 20: x_n  9.93e-05  Aitken -1.47e-09
 2.6e-01 -1.1e-02 -1.8e-05 -4.9e-11 0.0e+00
```

@fig:nle-aitken 把三个数列对 $g$ 的求值次数作图。

::: figure fig:nle-aitken {fig=c1-nle-aitken width=0.85}
$x = \cos x$的误差随$\cos$的求值次数变化：不动点迭代（实线）、艾特肯值（虚线）和斯特芬森方法（点线）。在$n = 20$处，艾特肯的误差是$x_{20}$误差的$1.5 \cdot 10^{-5}$倍。斯特芬森方法用8次求值就达到$p$。
:::

::: pitfall pit:nle-aitken-noise
不要对已收敛的数列各项套用@eq:nle-aitken。那时 $\Delta^2 x_n$ 是两个舍入误差之差，$\hat{x}_n$ 可能远离$p$；Go 代码在出现 $\Delta^2 x_n = 0$ 时立即返回。
:::

::: check chk:nle-fixed-point
1. 方程$x^2 = 2$具有固定点形式$x = 2/x$。求$g'(\sqrt{2})$，并描述从$x_0 = 1$出发的迭代过程。
2. 将@eq:nle-aitken应用于$1, 1/2, 1/4$。
3. 为什么斯特芬森方法不需要导数，而它的收敛阶与牛顿法相同？
:::
