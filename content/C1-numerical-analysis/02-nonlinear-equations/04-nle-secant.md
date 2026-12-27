---
title: 割线法
---

牛顿法需要$f'$。通常$f'$没有公式，或者计算它比计算$f$更费事。割线法用连接最近两个点的直线斜率来代替它，因此速度差不多。

::: definition def:nle-secant (割线法)
从两个起点 $x_0 \ne x_1$ 开始，**割线法**取
$$ x_{n + 1} = x_n - f(x_n) \frac{x_n - x_{n - 1}}{f(x_n) - f(x_{n - 1})} \qquad (n \ge 1) , $$ {#eq:nle-secant}
过$(x_{n - 1}, f(x_{n - 1}))$和$(x_n, f(x_n))$的直线的零点，只要$f(x_n) \ne f(x_{n - 1})$。
:::

::: lean def:nle-secant
:::

```go file=examples/C1/roots/newton.go region=secant
if f1 == f0 {
    break
}
dx := f1 * (xs[n] - xs[n-1]) / (f1 - f0)
xs = append(xs, xs[n]-dx)
if math.Abs(dx) <= tol {
    break
}
f0, f1 = f1, f(xs[n+1])
```

反例：试位法也是取弦的零点，但取的是区间两端点所连的弦，不是最近两个点所连的弦。这样能保持区间，但损失了速度，如@prop:nle-regula-falsi-linear所示。割线法不保持区间。

在$x^3 - 2x - 5$中，从$x_0 = 3$和$x_1 = 2$出发，Go 示例打印$n$、$x_n$、$e_n$和$e_{n + 1}/(e_n e_{n - 1})$：

```text
1 2 -9.46e-02 0.4173
2 2.0588235294117645 -3.57e-02 0.5942
3 2.0965586368192448  2.01e-03 0.5707
4 2.0945105535565185 -4.09e-05 0.5625
5 2.0945514353309673 -4.62e-08 0.5631
```

然后 $x_6$ 存在误差 $1.1 \cdot 10^{-12}$ 和 $x_7 = p$。商趋向于牛顿法的常数 $C = f''(p)/(2 f'(p)) = 0.5630$。

## 割线法的阶数

::: theorem thm:nle-secant-order (割线法的阶为 φ) {lean="none: the proof needs the error formula of linear interpolation at each step and an induction with the Fibonacci numbers, and it is long"}
设$f$在$I = [p - r, p + r]$上二阶连续可导，且在$f(p) = 0$、$\lvert f' \rvert \ge m > 0$、$\lvert f'' \rvert \le M$上满足$I$，定义$K = M/(2m)$。

1. 如果 $x_{n - 1} \ne x_n$ 在 $I$ 内，则 $e_{n + 1} = \dfrac{f''(\xi_n)}{2 f'(\eta_n)} e_n e_{n - 1}$ 对某个 $\xi_n, \eta_n \in I$ 成立。
2. 若$x_0, x_1 \in I$且$\delta = K \max(\lvert e_0 \rvert, \lvert e_1 \rvert) < 1$，则所有点都位于$I$内，且$K \lvert e_n \rvert \le \delta^{F_n}$，其中$F_0 = F_1 = 1$且$F_{n + 1} = F_n + F_{n - 1}$。
:::

::: proof
1. 设$L$为过这两点的直线。由中值定理，其斜率为$f'(\eta_n)$，且$L(x_{n + 1}) = 0$。固定$x \in I$，使其不同于$x_{n - 1}, x_n$，并选取$c$，使$\varphi(t) = f(t) - L(t) - c (t - x_n)(t - x_{n - 1})$在$t = x$处等于 0。于是$\varphi$有三个零点，由罗尔定理，对某个$\xi \in I$有$\varphi''(\xi) = f''(\xi) - 2c = 0$。取$x = p$，得到$-L(p) = \tfrac12 f''(\xi) e_n e_{n - 1}$，而$L(p) = L(p) - L(x_{n + 1}) = -f'(\eta_n) e_{n + 1}$。若$p$是这两点之一，则两边都等于 0。
2. 放入$d_n = K \lvert e_n \rvert$。第一部分在点位于$I$时给出$d_{n + 1} \le d_n d_{n - 1}$，然后得到$\lvert e_{n + 1} \rvert \le d_{n - 1} \lvert e_n \rvert \le \lvert e_n \rvert$，因此成立。归纳法得出$d_n \le \delta^{F_n}$。
:::

由于$F_n$的增长方式与$\phi^{n + 1}/\sqrt{5}$相同，其中黄金比例$\phi = (1 + \sqrt{5})/2 = 1.618$，所以误差界中正确数字的位数每步乘以$\phi$。同样的数也能由猜测$\lvert e_{n + 1} \rvert \approx A \lvert e_n \rvert^q$得到。把它代入$\lvert e_{n + 1} \rvert \approx \lvert C \rvert \lvert e_n \rvert \lvert e_{n - 1} \rvert$，比较$\lvert e_n \rvert$的幂次：$q = 1 + 1/q$，所以$q = \phi$且$A = \lvert C \rvert^{1/\phi}$。在我们的例子中$A = 0.7011$。@exr:nle-secant-full证明了这就是渐近误差常数。

## 每个有效数字的成本

设$f$的一个值花费 1，$f'$的一个值花费$\theta$。一个牛顿步花费$1 + \theta$，使有效数字的位数乘以 2；一个割线步花费 1，使位数乘以$\phi$。每单位成本下，有效数字位数分别乘以$2^{1/(1 + \theta)}$和$\phi$。割线法占优势的条件是
$$ 1 + \theta > \frac{\log 2}{\log \phi} = 1.4404 , \qquad \text{that is} \qquad \theta > 0.44 . $$ {#eq:nle-cost}
@fig:nle-orders把$f$或$f'$的每个值都记为 1，所以$\theta = 1$。

::: figure fig:nle-orders {fig=c1-nle-orders width=0.9}
六种方法在$x^3 - 2x - 5$上的误差，横轴是$f$和$f'$的取值次数。二分法和试位法的误差沿直线下降，速率分别为$\tfrac12$和$0.3684$。伊利诺伊法、割线法和牛顿法的曲线向下弯。布伦特法（圆点）需要 8 个值。
:::

::: pitfall pit:nle-secant-form
像@eq:nle-secant那样，把这一步写成对$x_n$的修正。等价形式$(x_{n - 1} f(x_n) - x_n f(x_{n - 1}))/(f(x_n) - f(x_{n - 1}))$在根附近要减去两个相近的乘积，会因相消而丢失有效数字。
:::

::: check chk:nle-secant
1. 做一步割线法，从$x_0 = 1$和$x_1 = 2$出发，求$x^2 - 2$。
2. 找出满足$F_n \ge 100$的第一个$n$。@thm:nle-secant-order中的界说明了什么？
3. 如果$f'$的费用等于$f$的费用，哪种方法单位成本能获得更多的有效数字？
:::
