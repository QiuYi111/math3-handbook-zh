---
title: 条件密度
---

两辆公交车停靠。第一辆在时间$X$到达，第二辆在时间$Y > X$到达。假设$X$和间隔$Y - X$是相互独立的、速率均为1的指数分布随机变量（@def:exponential-law）。则它们的概率密度函数的乘积$e^{-x} e^{-(y - x)}$给出了这对随机变量$(X, Y)$的联合密度。
$$ f_{X,Y}(x, y) = e^{-y} \quad \text{for } 0 < x < y , $$
其他情况下都为 0。你看到第一辆公交车的时间是$X = 1$。现在$Y$的分布是什么？

@def:conditional-pmf不适用。事件$\{X = 1\}$的概率为 0，所以$\mathbb{P}(Y \le y \mid X = 1)$是商$\frac00$。但钟表从来测不出精确的时间。假设你只知道$X$落在一个很短的时间区间$[x, x + h]$内。这个事件有正概率，且当$y > x + h$时，第2章的定义给出
$$ \mathbb{P}(Y \le y \mid x \le X \le x + h) = \frac{\int_x^{x+h} \int_s^y e^{-t} \, dt \, ds}{\int_x^{x+h} \int_s^\infty e^{-t} \, dt \, ds} = \frac{e^{-x}(1 - e^{-h}) - h e^{-y}}{e^{-x}(1 - e^{-h})} = 1 - \frac{h}{1 - e^{-h}} \, e^{-(y - x)} . $$
当$h \to 0$时，因子$\frac{h}{1 - e^{-h}}$趋于 1，概率趋于$1 - e^{-(y - x)}$。这个极限是$x$加上一个速率为 1 的独立指数时间的分布函数，正如模型所预期的。其密度为$e^{-(y - x)}$，其中$y > x$。

把它与直线$X = x$上的联合密度比较。切片$y \mapsto f_{X,Y}(x, y) = e^{-y}$的形状是对的，但它的面积是$\int_x^\infty e^{-y} \, dy = e^{-x}$，不是 1。这个面积就是边缘密度$f_X(x)$（@def:marginal）。将切片除以其面积，就得到$e^{-y}/e^{-x} = e^{-(y - x)}$，即上面的极限。@fig:ce-slice展示了这个切法和重新缩放。

::: figure fig:ce-slice {fig=p1-conditional-slice width=1}
条件密度的另一种看法：把切片重新缩放。 (a) 联合密度$e^{-y}$在区域$0 < x < y$上，颜色越深，值越大；再在$x = 1$处切开。 (b) 对应于$y > 1$的切片$e^{-y}$（灰色）的面积为$f_X(1) = e^{-1}$。用它除切片，就得到条件密度$e^{-(y-1)}$（彩色），其面积为1。
:::

## 定义

::: definition def:conditional-density (条件密度)
设$(X, Y)$的联合密度为$f_{X,Y}$(@def:joint-density)，设$x$为一点，其坐标为$0 < f_X(x) < \infty$。$Y$在$X = x$条件下的**条件密度**是函数
$$ f_{Y \mid X}(y \mid x) = \frac{f_{X,Y}(x, y)}{f_X(x)} . $$
直线上的集合$B$，我们记作$\mathbb{P}(Y \in B \mid X = x) = \int_B f_{Y \mid X}(y \mid x) \, dy$。
:::

::: lean def:conditional-density
:::

最后一行是定义，不是定理：第二章没有定义左边的式子。这个定义来自用短区间所做的计算；只要$f_{X,Y}$在直线$X = x$附近连续（@exr:ce-slice-limit），同样的计算就成立。第6节说明为什么说“给定$X = x$”时要这样小心。

::: proposition prop:ce-conditional-density (条件密度是一个密度)
设 $0 < f_X(x) < \infty$，其中 $f_X(x) = \int f_{X,Y}(x, y) \, dy$。则 $f_{Y \mid X}(\cdot \mid x) \ge 0$ 和 $\int_{-\infty}^{\infty} f_{Y \mid X}(y \mid x) \, dy = 1$。
:::

::: proof
一个非负数除以一个正数的结果是非负的，且$\int f_{Y \mid X}(y \mid x) \, dy = \frac{1}{f_X(x)} \int f_{X,Y}(x, y) \, dy = \frac{f_X(x)}{f_X(x)} = 1$。
:::

::: lean prop:ce-conditional-density
:::

把第1节公式中的求和换成积分，公式仍然成立。乘法法则为$f_{X,Y}(x, y) = f_X(x) \, f_{Y \mid X}(y \mid x)$。对$x$积分，就得到密度的全概率公式，
$$ f_Y(y) = \int_{-\infty}^{\infty} f_{Y \mid X}(y \mid x) \, f_X(x) \, dx , $$
再相除，就得到贝叶斯法则：$f_{X \mid Y}(x \mid y) = f_{Y \mid X}(y \mid x) \, f_X(x) / f_Y(y)$，其中$f_Y(y) > 0$。

::: example ex:ce-density-examples (条件密度)
1. 两辆巴士：$f_X(x) = e^{-x}$（当$x > 0$时），而给定第一辆到达后，第二辆的等待时间满足$f_{Y \mid X}(y \mid x) = e^{-(y - x)}$（当$y > x$时）。反过来看，$f_Y(y) = \int_0^y e^{-y} \, dx = y e^{-y}$（当$y > 0$时），所以$f_{X \mid Y}(x \mid y) = \frac{e^{-y}}{y e^{-y}} = \frac1y$（当$0 < x < y$时）。已知第二辆巴士在时刻$y$到达，则第一辆的到达时间在$(0, y)$上均匀分布。
2. 单位圆内均匀分布的一个点在圆盘上的密度为$\frac1\pi$。设$X$为其第一个坐标。则$f_X(x) = \frac2\pi \sqrt{1 - x^2}$在$(-1, 1)$上成立，且在给定$X = x$的情况下，第二个坐标在弦$\big(-\sqrt{1 - x^2}, \sqrt{1 - x^2}\big)$上服从均匀分布。
3. 如果$X$和$Y$相互独立且具有密度函数，则$f_{X,Y}(x, y) = f_X(x) f_Y(y)$（@thm:independence-product-density）和$f_{Y \mid X}(y \mid x) = f_Y(y)$。
:::

这是一个反例。设$X$在$(0, 1)$上均匀分布，且$Y = X$。这对变量的全部概率都在正方形的对角线上，而这条线的面积为0，所以这对变量没有联合密度，@def:conditional-density不适用。但答案很简单：给定$X = x$，变量$Y$就等于数$x$。第6节给出了能处理这种情况的定义。

## 混合对与贝叶斯法则

我们要以它为条件的变量可以是连续的，而另一个是离散的。同样的规则成立，只是一边是求和，一边是积分。一枚硬币正面朝上的概率是未知的$P$，我们用$(0, 1)$上的均匀分布$P$来表示我们的无知。给定$P = p$，我们抛硬币$n$次，正面次数$K$服从二项分布，试验次数为$n$，成功概率为$p$。假设$n$次抛掷都是正面。
$$ \mathbb{P}(K = n) = \int_0^1 p^n \, dp = \frac{1}{n + 1} , $$
由贝叶斯法则，给定$K = n$时$P$的条件密度在$(0, 1)$上是$p^n \cdot 1 / \frac{1}{n+1} = (n + 1) p^n$。下一次抛掷是正面的条件概率为
$$ \int_0^1 p \, (n + 1) p^n \, dp = \frac{n + 1}{n + 2} . $$
连续十次出现正面后，一枚我们一无所知的硬币出现正面的概率是$\frac{11}{12}$。

## 给定某值时条件期望

::: definition def:ce-value-density (给定某值时的条件期望：有密度的情况)
设$(X, Y)$具有联合密度，且设$0 < f_X(x) < \infty$。若$\int |y| \, f_{Y \mid X}(y \mid x) \, dy < \infty$，则$Y$在$X = x$下的条件期望为
$$ \mathbb{E}[Y \mid X = x] = \int_{-\infty}^{\infty} y \, f_{Y \mid X}(y \mid x) \, dy . $$
:::

::: lean def:ce-value-density
:::

和第1节一样，结果是$x$的函数$g(x) = \mathbb{E}[Y \mid X = x]$，即$Y$对$X$的回归函数。对于两辆巴士，$\mathbb{E}[Y \mid X = x] = \int_x^\infty y e^{-(y - x)} \, dy = x + 1$：无论第一辆何时到达，第二辆平均比第一辆晚1个单位时间到达。并且$\mathbb{E}[X \mid Y = y] = \frac{y}{2}$，是$(0, y)$的中点。

::: example ex:ce-disc-regression (圆盘中相对于轴的高度)
取单位圆盘内的点$(X, Z)$，令$Y = |Z|$为其到水平轴的距离。给定$X = x$时，变量$Z$在弦上均匀分布，因此$Y$在$\big[0, \sqrt{1 - x^2}\big]$上均匀分布。所以
$$ \mathbb{E}[Y \mid X = x] = \frac{\sqrt{1 - x^2}}{2} \quad \text{for } -1 < x < 1 . $$
回归函数是一个半椭圆，高度为$\frac12$，如@fig:ce-regression所示。
:::

你如何看待数据中的回归函数？一组点$(x_i, y_i)$没有两个点具有相同的$x$，因此无法在某一$x$处对$y_i$进行平均。但你可以将$y_i$在$x_i$落在一个短区间（即一个“桶”）内的所有点上进行平均。当点的数量很多且桶的宽度很小时，这些桶的平均值会逼近曲线。Go语言包`examples/P1/condmean`为盘状数据实现了这一过程。它将$[-1, 1]$划分为$k$个桶，对于每一个样本，将其$x$加入到对应桶的$y$中：

```go file=examples/P1/condmean/condmean.go region=binning
sum := make([]float64, k)
cnt := make([]int, k)
for i := 0; i < n; i++ {
    x, y := Sample(rng)
    j := int((x + 1) / 2 * float64(k)) // the bin of x
    if j == k {
        j = k - 1 // x = 1 goes to the last bin
    }
    sum[j] += y
    cnt[j]++
}
```

$Y$在区间$[a, b)$上的精确均值为$\mathbb{E}[Y \mid a \le X < b] = \int_a^b (1 - x^2) \, dx \big/ \big(2 \int_a^b \sqrt{1 - x^2} \, dx\big)$，由@exr:ce-binning-sim可得。在$10^5$个点、10个区间和固定随机种子的情况下，程序输出圆盘右半部分的结果；左半部分与之相同。

| 区间 | 点数 | 区间均值 | 精确区间均值 | $g$在中心处的值 |
| --- | --- | --- | --- | --- |
| $[0, 0.2)$ | 12536 | 0.4957 | 0.4967 | 0.4975 |
| $[0.2, 0.4)$ | 12189 | 0.4780 | 0.4762 | 0.4770 |
| $[0.4, 0.6)$ | 11060 | 0.4320 | 0.4324 | 0.4330 |
| $[0.6, 0.8)$ | 8959 | 0.3577 | 0.3571 | 0.3571 |
| $[0.8, 1)$ | 5185 | 0.2277 | 0.2283 | 0.2179 |

区间均值与精确区间均值相符到约$0.002$，这是10000个点的均值的随机误差大小。在最后一个区间中，精确区间均值与中心处的$g$相差$0.01$，因为$g$在$x = 1$附近变化很快。所以，在$g$变化快的地方，区间要短；区间又要足够长，以容纳很多点。

::: figure fig:ce-regression {fig=p1-regression-curve width=1}
穿过一团点的回归函数。600个点$(X, Y)$，其中$(X, \pm Y)$在单位圆盘内均匀分布。曲线$\mathbb{E}[Y \mid X = x] = \frac12 \sqrt{1 - x^2}$（彩色）是回归函数，方块表示在$X$的10个区间上$Y$的均值。给定$X = x$，点在0到圆周之间均匀分布。
:::

::: pitfall pit:ce-density-not-probability (条件密度不是概率)
$f_{Y \mid X}(y \mid x)$是$y$的密度，不是$\{Y = y\}$的概率，后者为0。它可以大于1：在圆盘中给定$X = 0.99$时，$\big[0, \sqrt{1 - 0.99^2}\big] \approx [0, 0.14]$上的均匀分布的密度约为7。也要注意支集。在公交车例子中，当$y < x$时，$f_{Y \mid X}(y \mid x)$为0，而$f_X(x)$只对$y > x$积分，不是对全体$y > 0$积分。
:::

::: check chk:ce-densities
1. 设$f_{X,Y}(x, y) = 2$，其中$0 < y < x < 1$。求$f_X$、$f_{Y \mid X}(\cdot \mid x)$和$\mathbb{E}[Y \mid X = x]$。
2. 设 $X$ 在 $(0, 1)$ 上服从均匀分布，给定 $X = x$ 时，$Y$ 在 $(0, x)$ 上服从均匀分布。写出 $f_{X,Y}$，并求出 $f_Y$。
3. 在正面概率均匀的硬币例子中，求$n = 1$和$k = 0, 1$时的$\mathbb{P}(K = k)$。
:::
