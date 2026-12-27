---
title: 蒙特卡洛积分
---

怎么计算$\int_0^2 e^{-x^2} \, dx$？这个函数没有初等原函数。微积分课程中的数值规则（N1，第13章）在一组点上求函数值，在一维时效果很好。再考虑在10维立方体上积分。即使每边只取10个点，网格也有$10^{10}$个点，对任何计算机来说都太多了。大数定律给出了一种与维数无关的方法：在随机点上求函数值，再取平均。

## 方法

设$U$在$[a, b]$上均匀分布。它的密度在$[a, b]$上是$\frac{1}{b-a}$，所以对在$[a, b]$上可积的函数$g$，
$$ \mathbb{E}\big[(b - a) \, g(U)\big] = \int_a^b (b - a) \, g(x) \, \frac{1}{b - a} \, dx = \int_a^b g(x) \, dx . $$
所以这个积分是随机变量$Y = (b - a) \, g(U)$的期望。抽取独立同分布的样本$U_1, \ldots, U_n$，再取这些值$Y_i = (b-a) \, g(U_i)$的平均。由强定律（@thm:strong-law），这个平均几乎必然收敛到积分。由霍夫丁不等式（@thm:hoeffding），如果在$[a, b]$上$m \le g \le M$，那么$Y_i$落在长度为$(b - a)(M - m)$的区间内，误差至多为
$$ \varepsilon_n = (b - a)(M - m) \sqrt{\frac{\ln(2/\delta)}{2n}} $$
其概率至少为$1 - \delta$。这就是**蒙特卡洛积分**的方法。尼古拉斯·梅特罗波利斯和斯坦尼斯拉夫·乌拉姆在1949年以这座赌场为它命名，最早用于早期电子计算机，解决核物理问题[@metropolis1949]。

::: algorithm alg:monte-carlo (带误差条的蒙特卡洛积分)
1. 给定$g$在$[a, b]$上，满足$m \le g \le M$，以及点数$n$和风险$\delta$
2. 设 $\overline{y} = 0$
3. 对于$i = 1, 2, \ldots, n$
4. | 抽取在$[a, b]$上均匀分布的$u$，并设$y = (b - a) \, g(u)$
5. | 设$\overline{y} = \overline{y} + (y - \overline{y}) / i$
6. 设 $\varepsilon = (b - a)(M - m) \sqrt{\ln(2/\delta) / (2n)}$
7. 返回估计值$\overline{y}$和误差条$\varepsilon$
:::

::: lean alg:monte-carlo
:::

第5步用来更新前$i$个值的平均，无需累加大数。函数`Mean`（位于`examples/P1/montecarlo`）对任意有界随机变量运行这个循环；有界随机变量以函数`draw`的形式给出，该函数返回一个样本。它还保留离差平方和，供第11章计算标准误之用。

```go file=examples/P1/montecarlo/montecarlo.go region=mean
mean, m2 := 0.0, 0.0
for i := 1; i <= n; i++ {
    y := draw(rng)
    d := y - mean
    mean += d / float64(i) // the mean of the first i samples
    m2 += d * (y - mean)   // the sum of squared deviations from it
}
half := HoeffdingHalfWidth(lo, hi, n, delta)
```

积分时，`draw`返回$(b - a) \, g(U)$：

```go file=examples/P1/montecarlo/montecarlo.go region=integrate
w := b - a
draw := func(r *rand.Rand) float64 {
    return w * g(a+w*r.Float64()) // (b - a) g(U) with U uniform on [a, b]
}
return Mean(rng, n, draw, w*glo, w*ghi, delta)
```

取$\int_0^2 e^{-x^2} \, dx$，令$0 \le g \le 1$，取$10^5$个点，并取$\delta = 0.001$，程序给出$0.8853 \pm 0.0123$。精确值是$\frac{\sqrt\pi}{2} \operatorname{erf}(2) \approx 0.8821$，落在区间内。

## 估算 $\pi$

单位正方形内均匀分布的点$(U, V)$落在四分之一圆盘$x^2 + y^2 \le 1$中的概率是$\frac\pi4$，即四分之一圆盘的面积。所以$Y = 4 \cdot \mathbf{1}\{U^2 + V^2 \le 1\}$的期望是$\pi$，它的值在$[0, 4]$内。这是一个二维的蒙特卡洛积分。@fig:lln-monte-carlo-pi显示了这些点和估计值。

```go file=examples/P1/montecarlo/montecarlo.go region=pi
draw := func(r *rand.Rand) float64 {
    x, y := r.Float64(), r.Float64()
    if x*x+y*y <= 1 {
        return 4
    }
    return 0
}
return Mean(rng, n, draw, 0, 4, delta)
```

::: figure fig:lln-monte-carlo-pi {fig=p1-monte-carlo-pi width=1}
用蒙特卡洛方法估计$\pi$。（a）单位正方形中的1000个均匀点。落在四分之一圆盘内的点用强调色表示，它们比例的4倍就是$\pi$的估计。（b）估计值随点数$n$的变化，横轴为对数刻度；取$\delta = 0.05$时的霍夫丁区间以浅色带表示。色带像$\frac{1}{\sqrt n}$那样变窄，在这次运行中始终包含$\pi$（水平线）。
:::

固定种子和$\delta = 0.05$后，程序输出了下面的估计值。最后一列是标准误，即样本标准差除以$\sqrt n$，第11章会解释。

| 点 $n$ | 估计 | 误差 | 赫夫丁 $\pm \varepsilon_n$ | 标准误差 |
|---:|---:|---:|---:|---:|
| 100 | 3.44000 | 0.29841 | 0.54324 | 0.13949 |
| 1000 | 3.15600 | 0.01441 | 0.17179 | 0.05164 |
| 10000 | 3.13000 | $-0.01159$ | 0.05432 | 0.01650 |
| 100000 | 3.14016 | $-0.00143$ | 0.01718 | 0.00520 |
| 1000000 | 3.14061 | $-0.00098$ | 0.00543 | 0.00164 |
| 10000000 | 3.14126 | $-0.00033$ | 0.00172 | 0.00052 |

$n$每增加100倍，误差就多出约一位正确的数字，因为误差按$\frac{1}{\sqrt n}$衰减。这很慢。对于一元光滑函数，使用$n$个点的梯形法则，误差是$\frac{1}{n^2}$阶的，好得多。但蒙特卡洛的误差阶$\frac{1}{\sqrt n}$在任何维数都相同，因为霍夫丁不等式看不出维数。在$d$维中，使用$n$个点的梯形法则误差是$n^{-2/d}$阶的，当$d > 4$时，这比$\frac{1}{\sqrt n}$还差。所以在物理、金融和统计中，对高维积分，蒙特卡洛都是首选方法。

为检验误差条，测试重复了2000次，每次1000个点。取$\delta = 0.05$的霍夫丁区间在1998次中包含$\pi$。保证是“至少95%”，而实际覆盖率更高，因为霍夫丁不等式对$[0, 4]$上的所有分布都成立，对这个分布并不紧。第11章给出了更短的区间，其实际覆盖率接近名义值，第13章则减小方差本身。

::: pitfall pit:lln-mc-unbounded (误差条需要界)
霍夫丁误差条需要界$m \le g \le M$。对无界函数，比如$(0, 1]$上的$g(x) = x^{-3/4}$，强定律仍然保证收敛到$\int_0^1 g = 4$，但不存在这种形式的误差条。这里$\int_0^1 g^2 = \infty$，所以$Y$没有方差：估计值会因罕见的大跳跃而大幅变动，连标准误也会误导。
:::

::: check chk:lln-monte-carlo
1. 把$\int_0^1 \sqrt{1 - x^2} \, dx$写成平均值，并给出取$n = 10^4$和$\delta = 0.05$时的霍夫丁误差条。
2. 按霍夫丁不等式，@alg:monte-carlo需要多少个点，才能在风险$0.05$下估计$\pi$到$\pm 0.001$？
3. 为什么蒙特卡洛方法的误差条不依赖维数，而网格法的误差却依赖？
:::
