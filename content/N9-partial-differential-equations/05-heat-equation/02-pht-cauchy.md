---
title: 柯西问题
---

## 许多液滴

现在初始状态是$\mathbb{R}^n$上给定的函数$g$。把初始状态看成许多液滴，在点$y$处有量$g(y) \, dy$。每个液滴像$K_t(x - y)$一样扩散，而方程是线性的，所以把它们相加：
$$ u(x, t) = \int_{\mathbb{R}^n} K_t(x - y) g(y) \, dy = (K_t * g)(x) , \qquad t > 0 . $$ {#eq:pht-solution}
柯西问题要求求解
$$ u_t = \Delta u \ \text{ for } t > 0 , \qquad u(x, 0) = g(x) . $$ {#eq:pht-cauchy}
对有界的$g$，该积分有意义；如果核衰减得更快，对增长的数据也有意义。设$A, a \ge 0$，并假设
$$ |g(x)| \le A e^{a|x|^2} \qquad (x \in \mathbb{R}^n) . $$ {#eq:pht-growth}
核中含有$e^{-|y|^2/(4t)}$，所以我们需要$\frac{1}{4t} > a$。设$T_a = \frac{1}{4a}$为$a > 0$，设$T_a = \infty$为$a = 0$。

::: lemma lem:pht-gaussian-data (高斯数据）{lean="none: Mathlib 包含高斯积分，但热核关于 e^(c|y|^2 的平方完成) in R^n is a long computation not done here"}
设$c \in \mathbb{R}$和$t > 0$满足$4ct < 1$。则
$$ \int_{\mathbb{R}^n} K_t(x - y) \, e^{c|y|^2} \, dy = (1 - 4ct)^{-n/2} \exp\Big( \frac{c|x|^2}{1 - 4ct} \Big) . $$ {#eq:pht-gaussian-data}
:::

::: proof
设 $q = 1 - 4ct > 0$。我们配方法：
$$ -\frac{|x - y|^2}{4t} + c|y|^2 = -\frac{q}{4t} \Big| y - \frac xq \Big|^2 + \frac{|x|^2}{4t} \Big( \frac1q - 1 \Big) = -\frac{q}{4t} \Big| y - \frac xq \Big|^2 + \frac{c|x|^2}{q} . $$
$(4\pi t)^{-n/2} e^{-q|y - x/q|^2/(4t)}$在$y$上的积分是$q^{-n/2}$，因为$K_{t/q}$的积分是$1$。
:::

::: theorem thm:pht-cauchy (柯西问题的解) {lean="none: Mathlib has no differentiation under the integral for the convolution with the heat kernel and no boundary limits of it"}
设$g$是$\mathbb{R}^n$上的可测函数，对所有$x$有$|g(x)| \le A e^{a|x|^2}$，并设$u$由@eq:pht-solution给出，其中$0 < t < T_a$。对$g$有界的情形，就是$a = 0$的情形，其中$T_a = \infty$。

1. $u$在$\mathbb{R}^n \times (0, T_a)$上具有所有阶的连续偏导数。它们都是$K_t(x - y)$对$g(y) \, dy$的同一阶导数与$u_t = \Delta u$的积分。
2. 如果$g$在$x_0$处连续，则当$(x, t) \to (x_0, 0)$且$t > 0$时，$u(x, t) \to g(x_0)$。
3. 若$g$在$\mathbb{R}^n$上连续，则当$t \to 0$时，$u(\cdot, t) \to g$在每个有界集上一致成立。加上$u(x, 0) = g(x)$，$u$在$\mathbb{R}^n \times [0, T_a)$上连续。
4. 如果$m \le g \le M$，其中$m, M$是常数，则$m \le u \le M$。一般地
$$ |u(x, t)| \le A (1 - 4at)^{-n/2} \exp\Big( \frac{a|x|^2}{1 - 4at} \Big) . $$ {#eq:pht-solution-growth}
:::

::: proof
思路。第 1 步用一个关于$y$的可积函数来界定核的导数，由此得到第 1 部分。第 2 步对有界的$g$证明$t = 0$处的极限。第 3 步把第 2 步推广到增长的数据。第 4 步证明第 4 部分。

第一步：由数学归纳法可知，$z$和$t$中$K_t(z)$的每一个偏导数都是$p(z, \frac1t) K_t(z)$，伴随一个多项式$p$。

先设$g$有界，$|g| \le A$。设$|x| \le R$和$0 < \tau_0 \le t \le \tau_1$。由$|y| \le |x - y| + R$得到$|y|^2 \le 2|x - y|^2 + 2R^2$，所以
$$ K_t(x - y) \le \frac{1}{(4\pi\tau_0)^{n/2}} \, e^{-|x - y|^2/(4\tau_1)} \le \frac{e^{R^2/(4\tau_1)}}{(4\pi\tau_0)^{n/2}} \, e^{-|y|^2/(8\tau_1)} . $$ {#eq:pht-envelope}
这个多项式满足$|p(x - y, \frac1t)| \le C(1 + |y|)^m$对这些$(x, t)$成立，其中数值为$C$和$m$。因此，微分积分的被积函数至多是某个常数乘以$(1 + |y|)^m e^{-|y|^2/(8\tau_1)}$，该函数可积且与$(x, t)$无关。由@thm:mct-parameter-derivative可知，逐个变量应用时，$u$的所有阶偏导数存在，并可以移到积分号内。由@thm:mct-parameter-continuity知，它们是连续的。由于$R$、$\tau_0$和$\tau_1$是任意的，这在$\mathbb{R}^n \times (0, \infty)$上成立。核函数$K_t(x - y)$在$(x, t)$中对每个$y$满足方程，因此$u$也满足该方程。

现在设$a > 0$和$\tau_1 < T_a$。于是$4a\tau_1 < 1$，并且我们选取$\eta > 0$，使得$4a\tau_1(1 + \eta) < 1$。当$|x| \le R$时，有$|y|^2 \le (1 + \eta)|x - y|^2 + (1 + \frac1\eta)R^2$。现在用$e^{-|y|^2/(8\tau_1)}$替换原来的函数，再乘上数据中的因子$e^{a|y|^2}$，得到的是某个常数乘以$(1 + |y|)^m e^{-\gamma|y|^2}$，其中$\gamma = \frac{1}{4\tau_1(1 + \eta)} - a > 0$。这个函数仍然可积，其余论证不变。

步骤2。$|g| \le A$，设$g$在$x_0$处连续，并且设$\varepsilon > 0$。选取$\delta > 0$，使得当$|y - x_0| \le 2\delta$时$|g(y) - g(x_0)| \le \varepsilon$。设$|x - x_0| \le \delta$。由于$K_t$的积分为$1$，
$$ |u(x, t) - g(x_0)| \le \int_{\mathbb{R}^n} K_t(z) \, |g(x - z) - g(x_0)| \, dz \le \varepsilon + 2A \int_{|z| > \delta} K_t(z) \, dz . $$ {#eq:pht-near-far}
由@prop:pht-kernel的第3部分可知，最后一项当$t \to 0$时趋近于$0$。这证明了第2部分。

设$g$处处连续，并且设$R > 0$。那么$g$在半径为$R + 1$的闭球上一致连续。因此存在$\delta \le 1$，使得对所有$|x| \le R$和$|z| \le \delta$都有$|g(x - z) - g(x)| \le \varepsilon$。与前面一样，对所有$|x| \le R$都有$|u(x, t) - g(x)| \le \varepsilon + 2A \int_{|z| > \delta} K_t \, dz$，所以该极限在这些点上是致的。$u$在点$(x_0, 0)$处的连续性由第2部分和$g$的连续性推出，而第1部分给出了在$t > 0$处的连续性。

步骤3。设$a > 0$。只有$|z| > \delta$上的积分需要重新估计。对于$|x| \le R$，在$R \ge |x_0| + \delta$的条件下，有$|x - z|^2 \le 2R^2 + 2|z|^2$。因此$|g(x - z) - g(x_0)| \le 2A e^{2aR^2 + 2a|z|^2}$，并且把$g(x_0)$换成$g(x)$后，同样的估计仍然成立。设$t \le \frac{1}{16a}$。于是$2a|z|^2 \le \frac{|z|^2}{8t}$，并且$K_t(z) e^{2a|z|^2} \le (4\pi t)^{-n/2} e^{-|z|^2/(8t)} = 2^{n/2} K_{2t}(z)$。$|z| > \delta$上的积分至多为$2A e^{2aR^2} \, 2^{n/2} \int_{|z| > \delta} K_{2t}(z) \, dz$；当$t \to 0$时，这个上界趋于$0$，且对$|x| \le R$一致成立。其余部分与步骤2相同。

步骤4。如果$m \le g \le M$，那么$u - m = K_t * (g - m) \ge 0$$M - u \ge 0$，因为核为正，且它的积分为$1$。不等式@eq:pht-solution-growth就是@lem:pht-gaussian-data，其中$c = a$。
:::

该定理并未说明$u$是唯一解。这个问题将等到@sec:pht-growth时再解答。

## 例子

::: example ex:pht-gaussian (三个解)
设$n = 1$。当$g(x) = e^{-x^2}$时，由@lem:pht-gaussian-data取$c = -1$可得
$$ u(x, t) = \frac{1}{\sqrt{1 + 4t}} \, e^{-x^2/(1 + 4t)} . $$ {#eq:pht-gaussian-solution}
在时刻$t = 2$，高度已经降到$\frac13$。

当$g(x) = \cos x$时，这个积分是$K_t$在频率$\xi = \frac{1}{2\pi}$处的傅里叶变换，再经过$x$的平移。该变换为$e^{-4\pi^2 t \xi^2} = e^{-t}$，所以$u(x, t) = e^{-t} \cos x$。同样地，$\cos \omega x$变为$e^{-\omega^2 t} \cos \omega x$：短波先消失。

由核的对称性和@prop:pht-kernel的第2部分，当$g(x) = x^2$时有$u(x, t) = \int K_t(z) (x - z)^2 \, dz = x^2 + 2t$。抛物线保持原有形状，并且向上抬升。
:::

::: pitfall pit:pht-blow-up (光滑初值，以及会终止的解)
当$g(x) = e^{ax^2}$且$a > 0$时，由@lem:pht-gaussian-data得$u(0, t) = (1 - 4at)^{-1/2}$。当$t \to T_a = \frac{1}{4a}$时，它趋于$\infty$。所以需要@thm:pht-cauchy中对$t$的界。
:::

下一个初始函数不连续。它的解要用到误差函数。
$$ \operatorname{erf}(z) = \frac{2}{\sqrt\pi} \int_0^z e^{-s^2} \, ds . $$ {#eq:pht-erf}
它是奇函数，并且单调递增；当$z \to \infty$时$\operatorname{erf}(z) \to 1$。换句话说，当$n = 1$时$\int_{-r}^r K_t(x) \, dx = \operatorname{erf}\big( r/\sqrt{4t} \big)$。

::: example ex:pht-layer (一层热层)
在大物体中，$|x| < 1$内的这一层初始温度为$1$，其余部分的温度为$0$。温度只依赖于$x$，所以$n = 1$和$g = \mathbf{1}_{(-1, 1)}$。于是
$$ u(x, t) = \int_{-1}^1 K_t(x - y) \, dy = \frac12 \Big( \operatorname{erf}\Big( \frac{x + 1}{\sqrt{4t}} \Big) - \operatorname{erf}\Big( \frac{x - 1}{\sqrt{4t}} \Big) \Big) . $$ {#eq:pht-layer}
在中心$u(0, t) = \operatorname{erf}\big( \frac{1}{2\sqrt t} \big)$。当$t = 0.1$时它是$0.9747$，当$t = 1$时是$0.5205$，当$t = 10$时是$0.1769$。当$t$很大时，它接近$\frac{1}{\sqrt{\pi t}}$，即$2K_t(0)$：从远处看，这一层像一个量为$2$的热滴。@fig:pht-layer画出了这三条曲线。

由@thm:pht-cauchy，当$t \to 0$时，在每个不为$x = \pm 1$的点处都有$u(x, t) \to g(x)$。在跳跃点处有$u(1, t) = \frac12 \operatorname{erf}\big( \frac{1}{\sqrt t} \big) \to \frac12$。
:::

::: figure fig:pht-layer {fig=n9-pht-layer width=0.8}
由@eq:pht-layer给出的热层在时间$t = 0.1$、$1$和$10$时的图像，其中初始值为薄层。标记表示中心处的值$0.9747$、$0.5205$和$0.1769$。
:::

## 无限速度

::: definition def:pht-infinite-speed (传播速度为无穷大) {lean="none: an informal name for the fact that the solution is positive everywhere for t > 0, not a definition to state"}
取一个演化方程，并取一个在有界集外为$0$的初始值。如果在任意一个较晚的时刻，解在离原点任意远的点处都可能与$0$不同，那么这个方程具有**无限传播速度**。
:::

热方程有这个性质。设$g \ge 0$有界且可测，并且设$\int g \, dx > 0$。因为核处处为正，所以对所有$x$和所有$t > 0$都有$u(x, t) > 0$。输运方程和波动方程（第六章）的传播速度有限。

没有温度计能观测到这个效应。在热层中，$u(10, 1) = 9.8 \cdot 10^{-11}$。距离为$r \gg \sqrt t$的点的影响约为$e^{-r^2/(4t)}$。

## 衰减

::: proposition prop:pht-decay (可积初值下的衰减性) {lean="none: needs the solution formula of the Cauchy problem for the heat equation, which Mathlib does not have"}
设$g$在$\mathbb{R}^n$上有界且可积，设$m = \int g \, dx$，且设$u = K_t * g$。对所有$t > 0$：

1. $|u(x, t)| \le (4\pi t)^{-n/2} \int |g| \, dy$ 对所有 $x$；
2. $\int u(x, t) \, dx = m$;
3. 当$t \to \infty$时，$t^{n/2} \sup_x |u(x, t) - m K_t(x)| \to 0$。
:::

@exr:pht-decay要求在证明中完成这一点。由第3部分，所有总热量相同的初始温度，经过很长时间后看起来都相似。

## 计算方案

如果$g$在某个区间外为$0$，那么积分@eq:pht-solution容易计算。

::: algorithm alg:pht-convolve (用梯形法则计算热核)
一个定义在$[a, b]$上的函数$g$，一个点$x$，一个时间$t > 0$，以及一个面板数$m$。输出：对$\int_a^b K_t(x - y) g(y) \, dy$的一个近似值。

1. 令$h = \frac{b - a}{m}$。
2. 把$K_t(x - y) g(y)$在点$y = a + ih$处的值相加，其中$0 < i < m$；再加上$a$和$b$处的值的一半。
3. 返回$h$乘以总和。
:::

```go file=examples/N9/heat/heat.go region=convolve
// Convolve returns the trapezoid rule with m panels for the integral of
// K_t(x-y) g(y) over the interval [a, b], for t > 0.
func Convolve(g func(float64) float64, a, b, x, t float64, m int) float64 {
    h := (b - a) / float64(m)
    sum := (Kernel(x-a, t)*g(a) + Kernel(x-b, t)*g(b)) / 2
    for i := 1; i < m; i++ {
        y := a + float64(i)*h
        sum += Kernel(x-y, t) * g(y)
    }
    return h * sum
}
```

对于热层，当$x = 0$且$t = 0.1$时，当$m = 100$时误差为$2.4 \cdot 10^{-5}$，当$m = 1000$时误差为$2.4 \cdot 10^{-7}$。它在$h$中的阶为$2$。当$t$较小时，核是一个窄峰，因此$h$相对于$\sqrt t$必须很小。

::: check chk:pht-cauchy
1. 求解$n = 1$和$g(x) = 3 + \cos 2x$的柯西问题。
2. 对于哪些时间，@thm:pht-cauchy能在$\mathbb{R}$上由数据$g(x) = e^{x^2/8}$给出解？
3. 证明的步骤1中，为什么需要$t \ge \tau_0 > 0$？
4. 设$x > 0$时$g = 1$，$x < 0$时$g = 0$。求$u(x, t)$，以及固定$x$时$u(x, t)$的极限，其中$t \to \infty$。
:::
