---
title: 对数作为积分
---

幂法则给出$x^n$的一个原函数，对每个整数$n \ne -1$都成立：函数$x^{n+1}/(n+1)$。当$n = -1$时，这个公式除以0，而$x$的任何幂的导数都不是$1/x$。第一种形式在$(0, \infty)$上仍给出$1/t$的一个原函数。本节只用本章的工具来研究它。对$x > 0$，令
$$ \ell(x) = \int_1^x \frac{dt}{t} , $$ {#eq:ftc-log}
关于方向，使用约定@eq:ri-additivity-any-order处理$x < 1$的情形。@fig:ftc-log-area把$\ell(x)$表示为面积。当$x > 1$时，它是$1/t$的图像从1到$x$下方的面积。当$0 < x < 1$时，它等于从$x$到1下方面积的相反数。

::: figure fig:ftc-log-area {fig=n1-ftc-log-area width=0.8}
$y = 1/t$在$[0.25, 4]$上的图像。从1到$x = 2.5$的区域面积为$\ell(2.5) \approx 0.9163$。从$0.4$到1的灰色区域面积相同，因此$\ell(0.4) \approx -0.9163$。这个等式并非偶然，因为$0.4 = 1/2.5$。
:::

## 对数的运算法则

我们证明$\ell$将乘积转化为和。证明使用了坐标轴的拉伸。映射$t = a s$将区间$[1, b]$映射到$[a, ab]$。它将每个宽度乘以$a$，并将$1/t$的每个高度除以$a$，因此保持了每个面积，如@fig:ftc-log-product中矩形所示。

::: figure fig:ftc-log-product {fig=n1-log-product width=1}
(a)$1/t$从1到$b = 2$下方的区域，画有8等份的下和矩形。(b)从$a = 1.5$到$ab = 3$的区域，同样画有8等份的下和矩形。(b)中每个矩形都是(a)中某个矩形的像，宽度是$1.5$倍，高度是$1.5$分之一。所以两个下和相等，两个上和也相等，两个面积也相等。
:::

::: proposition prop:ftc-log-properties (对数的法则)
函数$\ell : (0, \infty) \to \mathbb{R}$（由@eq:ftc-log定义）具有以下性质。

1. $\ell(1) = 0$，且$\ell$在$(0, \infty)$上可微，其导数为$\ell'(x) = 1/x$。
2. $\ell$是严格递增的。
3. $\ell(ab) = \ell(a) + \ell(b)$，对所有$a, b > 0$成立。
4. $\ell(1/a) = -\ell(a)$，且对所有$a > 0$和所有整数$n$，$\ell(a^n) = n \, \ell(a)$。
5. $\tfrac12 \le \ell(2) \le 1$，且$\ell$将$(0, \infty)$映射到$\mathbb{R}$。
:::

::: proof
1. $\ell(1) = \int_1^1 dt/t = 0$设$x > 0$，取$0 < c < \min(1, x)$和$d > \max(1, x)$。函数$1/t$在$[c, d]$上连续。在$[c, d]$上，函数$\ell$等于以$c$为基点的积分函数减去常数$\int_c^1 dt/t$，因此@cor:ftc-continuous给出$\ell'(x) = 1/x$。
2. 设 $0 < x < y$。在 $[x, y]$ 上有 $1/t \ge 1/y$，因此 @eq:ri-integral-bounds 给出 $\ell(y) - \ell(x) = \int_x^y dt/t \ge (y - x)/y > 0$。
3. 固定$a > 0$。由可加性得$\ell(ab) = \ell(a) + \int_a^{ab} dt/t$。把@cor:ftc-linear-substitution在$c = a$下的伸缩（stretch）应用于$(0, \infty)$上的$f(u) = 1/u$，得到
$$ \int_1^b \frac{ds}{a s} = \frac1a \int_a^{ab} \frac{du}{u} . $$
两边乘以$a$：$\int_a^{ab} du/u = \int_1^b ds/s = \ell(b)$。所以$\ell(ab) = \ell(a) + \ell(b)$。
4. 由第3条得$0 = \ell(1) = \ell(a \cdot \tfrac1a) = \ell(a) + \ell(1/a)$。对$n \ge 1$，由第3条和归纳法得$\ell(a^n) = \ell(a^{n-1}) + \ell(a) = n \, \ell(a)$，且$\ell(a^0) = \ell(1) = 0$。对$n < 0$，$\ell(a^n) = -\ell(a^{-n}) = n \, \ell(a)$。
5. 在$[1, 2]$上有$\tfrac12 \le 1/t \le 1$，所以由@eq:ri-integral-bounds得$\tfrac12 \le \ell(2) \le 1$。设$y \in \mathbb{R}$，取整数$n$，使$n \ge 2|y|$成立。则$\ell(2^n) = n \, \ell(2) \ge n/2 \ge y$，且$\ell(2^{-n}) = -n \, \ell(2) \le -n/2 \le y$。函数$\ell$在$[2^{-n}, 2^n]$上连续，所以由介值定理（@thm:intermediate-value）知，该区间内存在$x$，使$\ell(x) = y$。
:::

::: lean prop:ftc-log-properties
:::

第3条的第二个证明用导数。由链式法则，函数$h(x) = \ell(a x) - \ell(x)$在$(0, \infty)$上的导数为$a \cdot \frac{1}{ax} - \frac1x = 0$。所以$h$是常数（@prop:zero-derivative-constant），且$h(x) = h(1) = \ell(a)$。@exr:ftc-log-characterization用这一想法说明：该命题的规则在相差一个因子的意义下确定$\ell$。

由第2条和第5条知，$\ell$是从$(0, \infty)$到$\mathbb{R}$的严格递增函数。所以恰有一个数$e$使$\ell(e) = 1$。由于$\ell(2) \le 1$，且$\ell(4) = 2\ell(2) \ge 1$，数$e$在$[2, 4]$内。第16章用级数定义指数函数，把自然对数$\ln$定义为它的反函数，然后证明$\ln = \ell$，且证明$e = \exp(1) \approx 2.71828$。在此之前，我们只用本节证明的性质。

## 用求和方法计算值

对$x > 1$，函数$1/t$在$[1, x]$上递减。把$[1, x]$分成$n$个等宽的小段，每段宽$h = (x - 1)/n$。在第$k$段上，下确界是右端点的值，上确界是左端点的值。该程序用精确有理数运算计算这两个和。

```go file=examples/N1/logarithm/logarithm.go region=bounds
one := big.NewRat(1, 1)
h := new(big.Rat).Sub(x, one)
h.Quo(h, big.NewRat(int64(n), 1)) // the width of each piece
lower, upper = new(big.Rat), new(big.Rat)
t := new(big.Rat).Set(one) // the left end of the current piece
for k := 1; k <= n; k++ {
    upper.Add(upper, new(big.Rat).Inv(t)) // M_k = 1/x_{k-1}
    t.Add(t, h)
    lower.Add(lower, new(big.Rat).Inv(t)) // m_k = 1/x_k
}
lower.Mul(lower, h)
upper.Mul(upper, h)
return lower, upper
```

仿照@thm:monotone-integrable的证明，这些和可逐项相消：它们的差是
$$ U - L = h \Big( 1 - \frac1x \Big) = \frac{(x - 1)(1 - 1/x)}{n} . $$
对$x = 2$，差值为$1/(2n)$。表中给出这两个和，保留六位小数。

| $n$ | 下和 | 上和 | 差值 |
|---:|---:|---:|---:|
| 10 | 0.668771 | 0.718771 | 0.05 |
| 100 | 0.690653 | 0.695653 | 0.005 |
| 1000 | 0.692897 | 0.693397 | 0.0005 |

所以$0.69289 < \ell(2) < 0.69340$。第16章中$\ln 2$的值为$0.693147$，它在该区间内。对$x = 3$和$n = 2$，两个和分别为$\tfrac56$和$\tfrac32$；对$n = 4$，分别为$\tfrac{19}{20}$和$\tfrac{77}{60}$。所以$0.95 < \ell(3) < 1.284$。当$n = 8$时，下和是$\tfrac15 + \tfrac16 + \dots + \tfrac1{12} \approx 1.0199$，所以$\ell(3) > 1 = \ell(e)$，从而$e < 3$。

对于$x = 2$，用$n$段的下和是
$$ \sum_{k=1}^{n} \frac1n \cdot \frac{1}{1 + k/n} = \sum_{k=1}^{n} \frac{1}{n + k} = \frac{1}{n + 1} + \frac{1}{n + 2} + \dots + \frac{1}{2n} . $$
所以这些倒数的和趋于$\ell(2)$。这就是@ex:ri-limit-of-sum，其积分$\int_0^1 dx/(1 + x)$已在第10章求出。由@cor:ftc-linear-substitution在$d = 1$下的平移，该积分等于$\int_1^2 dt/t = \ell(2)$。

::: check chk:ftc-logarithm
1. 用$\ell(2)$和$\ell(3)$表示$\ell(12)$，并用它们表示$\ell(\tfrac{8}{9})$。
2. 求$\frac{d}{dx} \ell(x^2 + 1)$对$x \in \mathbb{R}$的导数。
3. 用表给出一个长度不超过$0.002$、且包含$\ell(4)$的区间。
:::
