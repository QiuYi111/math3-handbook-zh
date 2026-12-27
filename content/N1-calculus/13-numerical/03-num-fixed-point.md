---
title: 不动点迭代
---

方程$x^3 + x - 1 = 0$有一个实根$p \approx 0.6823$。把方程写成$x(1 + x^2) = 1$，就表示这个根是$g(x) = 1/(1 + x^2)$的不动点，含义见@def:int-fixed-point。求解$x = g(x)$的最简单方法是把每次的输出重新代入：$x_{n+1} = g(x_n)$。从$x_0 = 0$出发，得到下表。

| $n$ | $x_n$ | $x_n - p$ |
| --- | --- | --- |
| 0 | $0$ | $-6.8 \cdot 10^{-1}$ |
| 1 | $1$ | $3.2 \cdot 10^{-1}$ |
| 4 | $0.6097560976$ | $-7.3 \cdot 10^{-2}$ |
| 10 | $0.6775383809$ | $-4.8 \cdot 10^{-3}$ |
| 30 | $0.6823272534$ | $-5.5 \cdot 10^{-7}$ |

误差交替变号，每个误差大约是前一个的$0.64$倍。同一个根也是$h(x) = 1 - x^3$的不动点，但从$x_0 = 0.5$出发迭代$h$，得到$0.875$、$0.330$、$0.964$、$0.104$，八步之后就在$0$和$1$之间来回交替。差别在于$p$附近的斜率：$g'(p) \approx -0.635$，而$h'(p) = -3p^2 \approx -1.397$。

@fig:num-cobweb的蛛网图说明了原因。从对角线上的点$(x_n, x_n)$出发，先竖直移动到图像上的点$(x_n, g(x_n))$，再水平移回对角线上的点$(x_{n+1}, x_{n+1})$。如果在不动点附近图像比对角线平缓，路径会绕向不动点；如果图像更陡，路径会远离。

::: figure fig:num-cobweb {fig=n1-cobweb width=0.85}
蛛网图。(a) 映射$g(x) = 1/(1 + x^2)$，从$x_0 = 0$出发：$g$在不动点$p$附近的斜率在$-1$和$0$之间，路径螺旋式地绕向该点。(b) 映射$g(x) = (x^2 + 2)/3$有两个不动点1和2，$g'(1) = 2/3$和$g'(2) = 4/3$。从$1.7$出发，路径像楼梯一样下降到1；从$2.1$出发，路径会远离2。
:::

::: definition def:contraction (收缩)
设$I$为一个区间。函数$g : I \to I$是一个**压缩映射**，如果存在常数$L$，使得$0 \le L < 1$且
$$ \lvert g(x) - g(y) \rvert \le L \lvert x - y \rvert \qquad \text{for all } x, y \in I . $$ {#eq:num-contraction}
$L$是$g$的压缩常数。
:::

两个条件都很重要。映射$x + 1/x$在$[1, \infty)$上缩小了所有距离，但缩放因子趋近于1，且它没有不动点。

::: example ex:num-contraction (一个压缩映射)
取 $g(x) = 1/(1 + x^2)$ 在 $I = [\tfrac12, 1]$ 上。它从 $g(\tfrac12) = 0.8$ 减小到 $g(1) = 0.5$，所以 $g(I) \subseteq I$。函数 $\lvert g'(x) \rvert = 2x/(1 + x^2)^2$ 在区间 $I$ 上的最大值是 $3\sqrt 3/8 \approx 0.6495$，在 $x = 1/\sqrt 3$ 处取得。由下文 @prop:num-derivative-contraction 可知，$g$ 在 $I$ 上是压缩映射，压缩常数为 $L = 0.65$。
:::

::: theorem thm:contraction-fixed-point (区间上的压缩映射定理)
设$I$是闭区间，$g : I \to I$是压缩映射，其常数为$L$。则：

1. $g$在$I$中恰好有一个不动点$p$；
2. 对于每一个$x_0 \in I$，数列$x_{n+1} = g(x_n)$收敛于$p$；
3. 先验估计 $\lvert x_n - p \rvert \le \dfrac{L^n}{1 - L} \lvert x_1 - x_0 \rvert$ 对所有 $n$ 成立；
4. 后验估计 $\lvert x_n - p \rvert \le \dfrac{L}{1 - L} \lvert x_n - x_{n-1} \rvert$ 对所有 $n \ge 1$ 成立。
:::

::: proof
对于$n \ge 1$，@eq:num-contraction给出$\lvert x_{n+1} - x_n \rvert = \lvert g(x_n) - g(x_{n-1}) \rvert \le L \lvert x_n - x_{n-1} \rvert$，再由数学归纳法得$\lvert x_{n+1} - x_n \rvert \le L^n \lvert x_1 - x_0 \rvert$。由@prop:cpl-geometric-steps，取$C = \lvert x_1 - x_0 \rvert$和$r = L$，数列有极限$p$，且$\lvert x_n - p \rvert \le L^n \lvert x_1 - x_0 \rvert / (1 - L)$。这证明了第3部分。

区间$I$是闭区间，所以其端点界定了所有$x_n$，由@prop:limit-preserves-le得$p \in I$。压缩映射是连续的：给定$\varepsilon > 0$，取$\delta = \varepsilon$。所以由@cor:cont-sequential得$g(x_n) \to g(p)$。但$g(x_n) = x_{n+1} \to p$，而极限是唯一的，故$g(p) = p$。这证明了第2部分以及第1部分的存在性。若$q \in I$是另一个不动点，则$\lvert p - q \rvert = \lvert g(p) - g(q) \rvert \le L \lvert p - q \rvert$，而$L < 1$迫使$p = q$。

第4部分中，$\lvert x_n - p \rvert = \lvert g(x_{n-1}) - g(p) \rvert \le L \lvert x_{n-1} - p \rvert \le L \lvert x_{n-1} - x_n \rvert + L \lvert x_n - p \rvert$。将最后一项移到左边，再除以$1 - L$。
:::

::: lean thm:contraction-fixed-point
:::

先验估计告诉我们，计算之前需要多少步才够。后验估计利用最后一步，因此可作为终止准则。对于$g(x) = 1/(1 + x^2)$在$[\tfrac12, 1]$中从$x_0 = \tfrac12$出发得到的$\lvert x_1 - x_0 \rvert = 0.3$，取$L = 0.65$时，先验估计在$n \ge 32$时小于$10^{-6}$。后验估计在$n = 31$时低于$10^{-6}$，且真实误差从$n = 27$起小于$10^{-6}$。

常数$L$可由中值定理得到。

::: proposition prop:num-derivative-contraction (由导数界得到压缩映射)
设$g$在区间$I$上连续，并在$I$的内部点可导，且在这些点上$\lvert g'(x) \rvert \le L$成立。则$\lvert g(x) - g(y) \rvert \le L \lvert x - y \rvert$对所有$x, y \in I$成立。若此外$L < 1$和$g(I) \subseteq I$成立，则$g$在$I$上为压缩映射。
:::

::: proof
对于$I$中的$x < y$，@thm:mean-value给出满足$g(y) - g(x) = g'(\xi)(y - x)$的$\xi \in (x, y)$，所以$\lvert g(y) - g(x) \rvert \le L (y - x)$。
:::

在不动点附近，不动点处的斜率就足够了。

::: corollary cor:num-local-fixed-point (吸引不动点)
设$g$在包含固定点$p$的开区间上可导，$g'$在$p$处连续且$\lvert g'(p) \rvert < 1$成立。则存在一个$r > 0$，使得对任意$x_0 \in [p - r, p + r]$，迭代$x_{n+1} = g(x_n)$保持在此区间内，并收敛于$p$。若$g'(p) \ne 0$，收敛为线性，且当$x_n \ne p$对所有$n$成立时，有$(x_{n+1} - p)/(x_n - p) \to g'(p)$。
:::

::: proof
令$L = (1 + \lvert g'(p) \rvert)/2 < 1$。由$g'$在$p$处的连续性，存在$r > 0$，使得当$\lvert x - p \rvert \le r$时有$\lvert g'(x) \rvert \le L$。在$I = [p - r, p + r]$上，@prop:num-derivative-contraction给出$\lvert g(x) - p \rvert = \lvert g(x) - g(p) \rvert \le L \lvert x - p \rvert \le r$，因此$g(I) \subseteq I$，且$g$在$I$上是压缩映射。@thm:contraction-fixed-point给出收敛性。对于比值，中值定理给出$x_{n+1} - p = g(x_n) - g(p) = g'(\xi_n)(x_n - p)$，其中$\xi_n$介于$x_n$和$p$之间。由于$\xi_n \to p$，$g'$的连续性给出$g'(\xi_n) \to g'(p)$。
:::

表中的误差比趋于$g'(p) \approx -0.635$。如果$\lvert g'(p) \rvert > 1$，由中值定理，在$p$附近对$x_n \ne p$有$\lvert x_{n+1} - p \rvert > \lvert x_n - p \rvert$，于是$p$排斥迭代点。这正是$h(x) = 1 - x^3$的情形，也是@fig:num-cobweb中不动点2的情形。

::: algorithm alg:fixed-point (不动点迭代)
1. 给定$g$，函数$g$在闭区间$I$上的压缩常数$L$，起点$x \in I$，容许误差$\tau > 0$以及最大步数$N$
2. 对于$n = 1, 2, \ldots, N$
3. | 令 $y = g(x)$，并令 $B = L \lvert y - x \rvert / (1 - L)$
4. | 令 $x = y$
5. | 若 $B \le \tau$，则返回 $x$ 和 $B$
6. 报告：已达到极限$N$
:::

由@thm:contraction-fixed-point的第4部分，返回的$x$与不动点的距离不超过$B \le \tau$，不计舍入误差。在Go版本中，调用者保证$g$和$L$满足假设。

```go file=examples/N1/fixedpoint/fixedpoint.go region=iterate
x = x0
for n = 1; n <= maxSteps; n++ {
    next := g(x)
    bound = L / (1 - L) * math.Abs(next-x) // |next - p| <= bound
    x = next
    if bound <= tol {
        return x, bound, n, nil
    }
}
```

对于$g(x) = 1/(1 + x^2)$、$L = 0.65$、$x_0 = 1$以及容许误差$10^{-6}$，示例测试输出此结果以及先验步数。

```text
x = 0.6823279450 after 32 steps, |x - p| <= 6.7e-07
a priori steps: 33
```

真误差是 $1.4 \cdot 10^{-7}$。

::: pitfall pit:num-fixed-point-form (方程的形式很重要)
一个方程可以写成多种不动点形式：对于$x^3 + x - 1 = 0$，形式$x = 1/(1 + x^2)$可行，而$x = 1 - x^3$不可行。迭代之前，先找出$g$映到自身的一个区间，并在该区间上给出$\lvert g' \rvert$的界。当$L$接近1时，小步长并不意味着小误差：后验估计中的因子$L/(1 - L)$很大。
:::

::: check chk:num-fixed-point
1. 证明$g(x) = \cos x$把$[0, 1]$映到自身，并且在那里是压缩映射。给出一个常数$L$。
2. 压缩映射满足$L = 0.9$和$\lvert x_1 - x_0 \rvert = 1$时，先验估计要求走多少步才能达到$10^{-6}$？
3. 求$g(x) = x^2$的不动点。其中哪些点吸引迭代，哪些点排斥迭代？
:::
