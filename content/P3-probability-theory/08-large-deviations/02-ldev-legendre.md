---
title: 累积量生成函数及其勒让德变换
---

在@ex:lln-chernoff-coin中，切尔诺夫界的指数是$\sup_t \big(ta - \log M(t)\big)$。本节为这个公式的两部分命名、说明它们的性质，并对四种常见分布进行计算。

## 一个例题

设$X$服从均值为$1$的泊松分布。它的矩生成函数是$M(\theta) = \sum_k e^{\theta k} e^{-1}/k! = e^{e^\theta - 1}$，所以$\log M(\theta) = e^\theta - 1$。对于$x = 2$，函数
$$ g(\theta) = 2\theta - (e^\theta - 1) $$
导数为$2 - e^\theta$，在$\theta = \log 2$处为$0$。存在$g$，其最大值为$2 \log 2 - 1 = 0.386294$。函数`Rate`通过数值搜索在$\theta = 0.693147$处找到相同的最大值$0.386294$。对于$x = 0.5$，最大值出现在$\theta = -\log 2$，其值为$\frac12 - \frac12 \log 2 = 0.153426$。

@fig:ldev-legendre说明了最大值的含义。数$g(\theta) = \theta x - \log M(\theta)$是直线$\theta \mapsto \theta x$在$\log M$的图像上方的高度。最大高度出现在图像斜率为$x$的点处，这正是直线的斜率。

::: figure fig:ldev-legendre {fig=p3-ldev-legendre width=1.0 panels=2}
均值为$1$的泊松分布的勒让德变换。（a）凸函数$\Lambda(\theta) = e^\theta - 1$与直线$\theta \mapsto 2\theta$。两者之间最大的间距出现在$\theta = \log 2$，此处$\Lambda$的斜率为$2$，间距的大小为$I(2) = 0.386$。（b）函数$I(x) = x \log x - x + 1$，它在均值$1$处为$0$，并标出了点$(2, I(2))$。
:::

## 累积量生成函数

::: definition def:ldev-cumulant (累积量生成函数)
设$X$是实值随机变量。它的**累积量生成函数**是
$$ \Lambda(\theta) = \log \mathbb{E}\big[e^{\theta X}\big] , \qquad \theta \in \mathbb{R} , $$
取值于$(-\infty, \infty]$。其定义域是$D_\Lambda = \{\theta : \Lambda(\theta) < \infty\}$。
:::

所以$\Lambda = \log M$，其中$M$是@def:mgf的矩生成函数；而当$M$为无穷大时，$\Lambda(\theta) = \infty$。对于独立的$X$和$Y$，由@thm:mgf-sum-independent可得$\Lambda_{X + Y} = \Lambda_X + \Lambda_Y$。所以$n$个独立同分布于$X$的随机变量之和$S_n$的累积量生成函数为$n \Lambda$。这个名称来自它在$0$处的泰勒级数：其系数是累积量，前两个系数分别是均值和方差。

::: proposition prop:ldev-convex (累积量生成函数的凸性)
设$\Lambda$为$X$的累积生成函数。

1. $\Lambda(0) = 0$ 和 $\Lambda(\theta) > -\infty$ 对每个 $\theta$ 成立。
2. $\Lambda$是凸的：对$0 < a < 1$有$\Lambda(a\theta_1 + (1 - a)\theta_2) \le a\Lambda(\theta_1) + (1 - a)\Lambda(\theta_2)$。所以$D_\Lambda$是一个包含$0$的区间。
3. 如果$0$是$D_\Lambda$的内点，那么$X$的各阶矩都存在，$\Lambda$在$D_\Lambda$的内部各阶导数都存在，并且$\Lambda'(0) = \mathbb{E} X$和$\Lambda''(0) = \operatorname{Var} X$。
4. 若$X$可积，则对每个$\theta$有$\Lambda(\theta) \ge \theta \, \mathbb{E} X$。
:::

::: proof
1. $\mathbb{E}[e^{0 \cdot X}] = 1$，且$\mathbb{E}[e^{\theta X}] > 0$，因为$e^{\theta X} > 0$。
2. 设$p = 1/a$和$q = 1/(1 - a)$为共轭指数。Hölder不等式（@thm:lsp-holder）以$f = e^{a\theta_1 X}$和$g = e^{(1 - a)\theta_2 X}$为参数给出
$$ \mathbb{E}\big[e^{(a\theta_1 + (1 - a)\theta_2) X}\big] \le \big(\mathbb{E}[e^{\theta_1 X}]\big)^{a} \big(\mathbb{E}[e^{\theta_2 X}]\big)^{1 - a} . $$
取对数。若$\theta_1$和$\theta_2$在$D_\Lambda$中，右边为有限值，因此它们之间的每一个点都在$D_\Lambda$中。
3. $0$处的矩及其导数来自@thm:mgf-moments：$M'(0) = \mathbb{E} X$和$M''(0) = \mathbb{E} X^2$，因此$\Lambda'(0) = M'(0)/M(0) = \mathbb{E} X$和$\Lambda''(0) = M''(0) - M'(0)^2 = \operatorname{Var} X$。设$\theta_0$为$D_\Lambda$的另一个内点。分布$\nu(dx) = e^{\theta_0 x} \mu_X(dx) / M(\theta_0)$的矩生成函数为$t \mapsto M(\theta_0 + t)/M(\theta_0)$，它在$t = 0$附近有限。将同一定理应用于$\nu$可知，$M$在$\theta_0$处各阶导数都存在，$\Lambda = \log M$也是如此。
4. $e^{\theta x}$关于$x$是凸函数，因此由詹森不等式（@thm:jensen）得$\mathbb{E}[e^{\theta X}] \ge e^{\theta \mathbb{E} X}$。
:::

满足$D_\Lambda = \{0\}$的分布（如柯西分布）没有这种指数界。在本章其余部分，我们大多假设$0$是$D_\Lambda$的内点，即对某个区间$(-h, h)$内的所有$\theta$，都有$\mathbb{E}[e^{\theta X}] < \infty$。当$X$有界时成立，对泊松分布、正态分布、指数分布和伽马分布也成立。

## 勒让德变换

::: definition def:ldev-rate (勒让德变换和速率函数)
设$\Lambda$为$X$的累积生成函数。其**Legendre变换**是
$$ I(x) = \sup_{\theta \in \mathbb{R}} \big( \theta x - \Lambda(\theta) \big) , \qquad x \in \mathbb{R} , $$ {#eq:ldev-rate}
取值于$[0, \infty]$。我们称$I$为$X$的**速率函数**，或为其分布律的速率函数。
:::

由于在$D_\Lambda$之外有$\Lambda(\theta) = \infty$，上确界实际上是对$D_\Lambda$取的。P1的指数$-\log \inf_{t \ge 0} e^{-ta} M(t)$为$\sup_{t \ge 0} (ta - \Lambda(t))$，相当于只对$t \ge 0$取上确界。下一命题的第3部分表明，当$a$大于均值时，两者一致。

::: proposition prop:ldev-rate-properties (速率函数的性质)
设$X$的累积生成函数为$\Lambda$，其中$0$是$D_\Lambda$的内点，并设$m = \mathbb{E} X$。

1. $I$是凸且下半连续的：当$x_k \to x$时，$I(x) \le \liminf_k I(x_k)$。此外，$I \ge 0$。
2. $I(m) = 0$，且对$x \ne m$有$I(x) > 0$。
3. 对$x \ge m$，有$I(x) = \sup_{\theta \ge 0} (\theta x - \Lambda(\theta))$，且$I$在$[m, \infty)$上不减。对$x \le m$，有$I(x) = \sup_{\theta \le 0} (\theta x - \Lambda(\theta))$，且$I$在$(-\infty, m]$上不增。
4. 如果$\theta$是$D_\Lambda$的内点且$\Lambda'(\theta) = x$，那么$I(x) = \theta x - \Lambda(\theta)$。
:::

::: proof
1. 对每个$\theta \in D_\Lambda$，函数$x \mapsto \theta x - \Lambda(\theta)$是仿射函数。仿射函数的上确界是凸的，且是下半连续的：如果$x_k \to x$，那么对每个$\theta$有$\liminf_k I(x_k) \ge \lim_k (\theta x_k - \Lambda(\theta)) = \theta x - \Lambda(\theta)$，再对$\theta$取上确界。取$\theta = 0$时得$I \ge 0$。
2. 由@prop:ldev-convex的第4部分，对每个$\theta$有$\theta m - \Lambda(\theta) \le 0$，所以$I(m) \le 0$，且$I(m) = 0$。设$x > m$。由于$\Lambda(0) = 0$和$\Lambda'(0) = m$，有$\Lambda(\theta) = \theta m + o(\theta)$，所以当$\theta > 0$很小时有$\theta x - \Lambda(\theta) = \theta (x - m) + o(\theta) > 0$。情形$x < m$取很小的$\theta < 0$即可。
3. 设$x \ge m$和$\theta < 0$。则$\theta x - \Lambda(\theta) \le \theta m - \Lambda(\theta) \le 0$，所以负的$\theta$不会使上确界超过$\theta = 0$处的值$0$。对$m \le x \le y$和$\theta \ge 0$，有$\theta x - \Lambda(\theta) \le \theta y - \Lambda(\theta)$，故$I(x) \le I(y)$。$x \le m$的情形相同，只是符号相反。
4. 函数$\theta \mapsto \theta x - \Lambda(\theta)$由@prop:ldev-convex可知是凹函数，它在内点$\theta$处的导数为$0$。区间上的凹函数在其导数为$0$处取得最大值，因此上确界在$\theta$处取得。
:::

第4部分给出了计算$I$的方法：解$\Lambda'(\theta) = x$求$\theta$。第3部分表明，对$a \ge m$，切尔诺夫界的指数为$I(a)$。

## 四个速率函数

::: proposition prop:ldev-rate-table (常见分布的速率函数)
下列分布具有图中所示的累积生成函数$\Lambda$和速率函数$I$。在给定范围之外，$I = \infty$。

| 分布 | $\Lambda(\theta)$ | $I(x)$ | $x$的范围 |
| --- | --- | --- | --- |
| 伯努利分布，$\mathbb{P}(X = 1) = p$ | $\log(1 - p + p e^\theta)$ | $x \log \frac{x}{p} + (1 - x) \log \frac{1 - x}{1 - p}$ | $0 \le x \le 1$ |
| 泊松分布，均值 $\lambda$ | $\lambda (e^\theta - 1)$ | $x \log \frac{x}{\lambda} - x + \lambda$ | $x \ge 0$ |
| 正态分布，均值$m$，方差$\sigma^2$ | $m\theta + \sigma^2 \theta^2 / 2$ | $(x - m)^2 / (2\sigma^2)$ | $x \in \mathbb{R}$ |
| 指数分布，速率参数$\lambda$ | 当$\theta < \lambda$时，$-\log(1 - \theta/\lambda)$ | $\lambda x - 1 - \log(\lambda x)$ | $x > 0$ |

这里$0 \log 0 = 0$，指数分布在$\theta \ge \lambda$时有$\Lambda(\theta) = \infty$。
:::

::: proof
矩生成函数分别为 $1 - p + pe^\theta$、$e^{\lambda(e^\theta - 1)}$、$e^{m\theta + \sigma^2\theta^2/2}$ 和 $\lambda/(\lambda - \theta)$，对应于 $\theta < \lambda$（@def:mgf）。在每个区间内对于 $x$，解 $\Lambda'(\theta) = x$，并使用 @prop:ldev-rate-properties 的第4部分。

- 伯努利，$0 < x < 1$：$pe^\theta/(1 - p + pe^\theta) = x$给出$e^\theta = \frac{x(1 - p)}{p(1 - x)}$和$1 - p + pe^\theta = \frac{1 - p}{1 - x}$，如@ex:lln-chernoff-coin所示。
- 泊松，$x > 0$：$\lambda e^\theta = x$给出$\theta = \log(x/\lambda)$，和$\theta x - \lambda(e^\theta - 1) = x \log(x/\lambda) - x + \lambda$。
- 正态分布：$m + \sigma^2\theta = x$给出$\theta = (x - m)/\sigma^2$，于是$\theta x - \Lambda(\theta) = (x - m)^2/(2\sigma^2)$。
- 指数，$x > 0$：$1/(\lambda - \theta) = x$给出$\theta = \lambda - 1/x$，和$\theta x + \log(1 - \theta/\lambda) = \lambda x - 1 - \log(\lambda x)$。

在区间端点，按极限求上确界。对伯努利分布，当$x = 1$时，$\theta - \log(1 - p + pe^\theta)$随$\theta \to \infty$趋于$-\log p$，这就是$x = 1$处的公式。$x = 0$的情形相同，只是$\theta \to -\infty$。泊松分布在$x = 0$处取极限得$\lambda$。在区间之外，变量位于$x$的一侧。若几乎必然有$X \le c < x$，则当$\theta \to \infty$时$\theta x - \Lambda(\theta) \ge \theta (x - c) \to \infty$。$X \ge c > x$的情形相同。对指数分布，当$x = 0$时不存在这样的$c$，但当$\theta \to -\infty$时$-\Lambda(\theta) = \log(1 - \theta/\lambda) \to \infty$，所以仍有$I(0) = \infty$。
:::

@fig:ldev-rates绘制了均值为$1$、方差为$1$的四种分布的速率函数。伯努利分布取值为$0$和$2$，所以其速率为$I(x/2)$，其中$p = \frac12$。这四条曲线在$x = 1$附近都具有形式$(x - 1)^2/2$。由@prop:ldev-rate-properties的第4部分，$I(\Lambda'(\theta)) = \theta \Lambda'(\theta) - \Lambda(\theta)$。对$\theta$求导得$I'(\Lambda'(\theta)) = \theta$，所以$I''(\Lambda'(\theta)) = 1/\Lambda''(\theta)$，且对每条曲线都有$I''(m) = 1/\sigma^2 = 1$。远离均值时它们各不相同：有界分布在取值范围之外有$I = \infty$；指数分布的右尾增长缓慢，量级为$x$，而非$x^2$。

::: figure fig:ldev-rates {fig=p3-ldev-rates width=1.0}
均值为$1$、方差为$1$的四种分布的速率函数。它们分别来自正态分布、均值为$1$的泊松分布、速率为$1$的指数分布，以及以概率$\frac12$取值$0$和$2$的伯努利分布。它们在$x = 1$处二阶一致。
:::

函数`Rate`对任意可由程序计算的$\Lambda$计算$I(x)$。映射$\theta \mapsto \theta x - \Lambda(\theta)$是凹函数，所以在区间$[\theta_{\min}, \theta_{\max}]$上用黄金分割搜索可找到它的最大值。搜索保留四个点$a < c < d < b$，舍弃靠近两个内点中较小值那一侧的端点。

::: algorithm alg:ldev-rate (黄金分割搜索的速率函数)
```go file=examples/P3/largedev/largedev.go region=rate
// Rate returns I(x) = sup over theta in [lo, hi] of theta x - cgf(theta), and
// the theta that attains it. The map theta -> theta x - cgf(theta) is concave,
// so a golden section search finds its maximum. cgf may return +Inf.
func Rate(cgf func(float64) float64, x, lo, hi float64) (float64, float64) {
    g := func(t float64) float64 { return t*x - cgf(t) }
    r := (math.Sqrt(5) - 1) / 2
    a, b := lo, hi
    c, d := b-r*(b-a), a+r*(b-a)
    gc, gd := g(c), g(d)
    for i := 0; i < 200 && b-a > 1e-13; i++ {
        if gc >= gd {
            b, d, gd = d, c, gc
            c = b - r*(b-a)
            gc = g(c)
        } else {
            a, c, gc = c, d, gd
            d = a + r*(b-a)
            gd = g(d)
        }
    }
    t := (a + b) / 2
    return g(t), t
}

```
:::

测试将`Rate`与四条法则的表格在若干点进行比较，两者在$10^{-9}$处一致。搜索需要一个包含最大值$\theta$的区间。对于指数法则，该区间必须以$\lambda$为终点，因为`CGFExponential`在此处返回$+\infty$。

::: check chk:ldev-legendre
1. 设$X$在$\{-1, 1\}$上服从均匀分布。求$\Lambda$，并证明对$\lvert x \rvert \le 1$有$I(x) = \frac{1 + x}{2} \log(1 + x) + \frac{1 - x}{2} \log(1 - x)$。
2. 设$Y = aX + b$，其中$a > 0$。用$\Lambda_X$和$I_X$表示$\Lambda_Y$和$I_Y$。
3. $I$总是连续的吗？看伯努利分布在$x = 1$的情形。
:::
