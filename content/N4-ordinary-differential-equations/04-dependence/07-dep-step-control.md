---
title: 选择步长
---

@thm:dep-global-error说明了误差如何随步长减小，但其中的常数$C$和$\Lambda$在实际中未知，而且误差界往往过大。程序需要另一种方法来选择步长。它根据计算值估计每一步的局部误差，在解变化快的地方取小步长，在解变化慢的地方取大步长。本节用一对龙格-库塔方法构建这样一个求解器。

## 两步与一步对比

第一个想法是把同一步的两种计算进行比较。设阶数为$p$的方法具有局部误差$\boldsymbol{\tau} \approx \mathbf{C} h^{p+1}$，其中$\mathbf{C}$依赖于点，但在一步内变化很小。从$\mathbf{y}_k$出发，步长为$2h$的一步得到值$\mathbf{u}$，其误差约为$\mathbf{C} (2h)^{p+1}$。步长为$h$的两步得到值$\mathbf{w}$，其误差约为$2\mathbf{C} h^{p+1}$，即两个局部误差之和。两者之差是
$$ \mathbf{u} - \mathbf{w} \approx \mathbf{C} h^{p+1} \big( 2^{p+1} - 2 \big) , \qquad \text{so} \qquad \text{error of } \mathbf{w} \approx \frac{\mathbf{u} - \mathbf{w}}{2^p - 1} . $$
两次计算以多算一步为代价，给出了误差的估计。这个估计不是误差界。它基于如下假设：$\mathbf{C} h^{p+1}$这一项占主导。当$h$较小且解光滑时，该假设成立。

## 嵌入方法对

更省事的估计使用两种共享斜率的方法。设斜率$\mathbf{s}_1, \dots, \mathbf{s}_s$与@sec:dep-one-step中相同，两组权重$b_i$和$\hat b_i$给出两种方法
$$ \mathbf{z} = \mathbf{y}_k + h \sum_i b_i \mathbf{s}_i \quad (\text{order } p + 1) , \qquad \hat{\mathbf{z}} = \mathbf{y}_k + h \sum_i \hat b_i \mathbf{s}_i \quad (\text{order } p) . $$
$\hat{\mathbf{z}}$的局部误差大小为$h^{p+1}$，$\mathbf{z}$的局部误差大小为$h^{p+2}$。因此$\mathbf{z} - \hat{\mathbf{z}}$估计了$\hat{\mathbf{z}}$的局部误差，而且这个估计不需要额外计算$\mathbf{f}$。这样的一对方法称为嵌入方法对。

Dormand和Prince找到了一对阶数为$5$和$4$的方法，含七个斜率@dormand1980。它的最后一个斜率是$\mathbf{f}$，在新点处计算，因此它就是下一步的第一个斜率，每步只需六次求值。下面的求解器接着使用阶数为$5$的值$\mathbf{z}$，尽管这个误差估计属于阶数为$4$的方法。实际使用中效果很好，而且这个估计比较保守。

## 求解器

求解器设有一个容差$\mathrm{tol}$，例如$10^{-6}$，当估计值不超过$\mathrm{tol}$时就接受这一步。我们用混合形式来衡量估计值，
$$ \mathrm{est} = \max_i \frac{|z_i - \hat z_i|}{1 + |y_i|} , $$ {#eq:dep-est}
它对小坐标是绝对误差，对大坐标是相对误差。如果某一步被接受，求解器就继续前进。如果没有被接受，就从同一点用更小的步长重试。无论哪种情况，它都根据估计值选择下一步的步长。由于$\mathrm{est} \approx c h^5$，步长$h (\mathrm{tol}/\mathrm{est})^{1/5}$会得到$\mathrm{est} = \mathrm{tol}$。安全因子$0.9$和对步长变化的限制可以防止步长来回摆动。

::: definition def:dep-adaptive (自适应步长)
当求解器根据每一步的误差估计来选择每一步的步长，使估计值保持在给定容差以下时，称它使用**自适应步长**。
:::

::: algorithm alg:dep-adaptive (使用自适应步长的求解器)
1. 输入：向量场$\mathbf{f}$、区间$[t_0, T]$、初值$\mathbf{y}_0$、容差$\mathrm{tol}$和初始步长$h$
2. 设$t = t_0$和$\mathbf{y} = \mathbf{y}_0$
3. 当$t < T$时：
4. $\quad$若$t + h \ge T$，则设$h = T - t$
5. $\quad$用这组方法对计算$\mathbf{z}$和$\hat{\mathbf{z}}$，并用@eq:dep-est计算$\mathrm{est}$
6. $\quad$若$\mathrm{est} \le \mathrm{tol}$，则设$t = t + h$和$\mathbf{y} = \mathbf{z}$，并记录$(t, \mathbf{y})$
7. $\quad$设$h = h \cdot \min\big(5, \max\big(0.2, \, 0.9 (\mathrm{tol}/\mathrm{est})^{1/5}\big)\big)$
8. 返回记录的点
:::

这组方法的单步计算由包`rk`中的函数`DP54`实现，代码在`examples/N4/rk/adaptive.go`中。它用Dormand和Prince的系数计算七个斜率、两个加权和以及误差估计。为了清晰起见，它不复用最后一个斜率。求解器`Adaptive`是@alg:dep-adaptive中的循环。它还会统计被拒绝的步数，并且恰好在$T$处结束。

```go file=examples/N4/rk/adaptive.go region=adaptive
t, y, h := t0, append([]float64(nil), y0...), h0
ts, ys := []float64{t}, [][]float64{y}
rejected := 0
for t < t1 {
    last := t+h >= t1
    if last {
        h = t1 - t
    }
    z, est := DP54(f, t, y, h)
    if est <= tol {
        t, y = t+h, z
        if last {
            t = t1
        }
        ts, ys = append(ts, t), append(ys, y)
    } else {
        rejected++
    }
    fac := 0.9 * math.Pow(est/tol, -0.2)
    h *= math.Min(5, math.Max(0.2, fac))
}
return ts, ys, rejected
```

求解器控制的是局部误差，而不是全局误差。用户设定一个容差，并希望全局误差与容差大小相近。对于弹簧$x' = v$、$v' = -x$，转五圈，从$(1, 0)$到时刻$10\pi$，初始步长为$0.1$，程序给出这些数值。

| 容差 | 步数 | 被拒绝的步数 | $10\pi$处的误差 |
| --- | --- | --- | --- |
| $10^{-3}$ | 33 | 0 | $1.2 \cdot 10^{-2}$ |
| $10^{-4}$ | 52 | 9 | $9.7 \cdot 10^{-4}$ |
| $10^{-6}$ | 124 | 0 | $1.0 \cdot 10^{-5}$ |
| $10^{-8}$ | 309 | 0 | $1.0 \cdot 10^{-7}$ |
| $10^{-10}$ | 775 | 1 | $1.0 \cdot 10^{-9}$ |

每一行中，全局误差大约是容差的$10$倍，因此在这里容差能很好地控制全局误差。步数大致按$\mathrm{tol}^{-1/5}$增长：从$10^{-6}$到$10^{-8}$，步数增长到$309/124 \approx 2.5$倍，而$100^{1/5} \approx 2.5$。如果解会放大误差，如@sec:dep-sensitive中那样，那么容差和全局误差之间的联系就被破坏了。

## 步长如何分布

对于弹簧，解在处处同样光滑，步长几乎相等。求解器在既有快变部分又有慢变部分的解上才能体现出它的价值。@fig:dep-adaptive展示了一个物体在位于原点的太阳的引力场中的运动，其方程为
$$ \mathbf{x}'' = -\frac{\mathbf{x}}{\lVert \mathbf{x} \rVert^3} $$
在平面内。由起点$(-1.8, 0)$和速度$(0, -\tfrac13)$出发，轨道是离心率为$0.8$的椭圆，周期为$2\pi$。远离太阳时物体运动缓慢，靠近太阳、距离为$0.2$时则快速转动。用容差$10^{-6}$时，求解器在一个周期内走了$46$步。步长从远离太阳时的$0.49$变到在时刻$\pi$、靠近太阳时的$0.015$。全部$16$个被拒绝的步都出现在靠近太阳的路上，即时刻$1.5$到$3.1$之间，此时每一步都必须比上一步更短。经过一个周期后，误差低于$10^{-4}$。若用等步长，且步长足够短以分辨靠近太阳的转弯，则需要$2\pi/0.015 \approx 420$步。

::: figure fig:dep-adaptive {fig=n4-dep-adaptive width=0.85}
在带有急转弯的轨道上使用自适应求解器。轨道由$\mathbf{x}'' = -\mathbf{x}/\lVert \mathbf{x} \rVert^3$描述，起点为$(-1.8, 0)$，速度为$(0, -\tfrac13)$，是离心率为$0.8$的椭圆，用容差$10^{-6}$求解。圆点是接受的步点，它们在原点处的太阳附近聚集在一起。在对数坐标下，步长随时间的变化从约$0.5$降到时刻$\pi$处的$0.015$，之后又回升。
:::

## 当步长保持很小时

小步长并不总是意味着解的变化很快。考虑
$$ y' = -50 \big( y - \cos t \big) , \qquad y(0) = 0 , $$ {#eq:dep-stiff}
在$[0, 1]$上。每条解都在约$0.1$的时间内趋近慢曲线$y \approx \cos t$，之后沿着这条缓变的曲线运动。用容差$10^{-6}$时，求解器一开始用约$0.004$的步长处理快速趋近过程，之后步长可达$0.025$。它需要$53$步。

在容差$10^{-3}$下，$[0.5, 1]$处的步长应较长，因为该处的解接近$\cos t$。但求解器在此处平均步长约为$0.057$，且从未超过$0.071$。其原因是线性部分$-50y$。对于$y' = \lambda y$，阶数为$5$的方法一步将$y$乘以一个多项式$R(h\lambda)$。对于实数$h\lambda < 0$，$|R(h\lambda)| \le 1$仅在$h\lambda \ge -3.3$成立。若步长过长，误差将逐步增长，估计值随之增大，求解器便会减小步长。因此，无论容差如何，步长都保持在附近$3.3/50 \approx 0.066$。这类方程中，稳定性而非精度限制了步长，称为刚性方程。体积C1讨论此类方程以及求解它们的隐式方法。

::: check chk:dep-step-control
1. 兰兰在海恩法中一步步长为$2h$，两步步长为$h$，两者相差$3 \cdot 10^{-6}$。估算这两步的误差。
2. 求解步骤中的估计值为$\mathrm{est} = 32\, \mathrm{tol}$。该估计是否被接受？求解器接下来尝试哪一步？
3. 为何本节的求解器在$[0.5, 1]$上对@eq:dep-stiff采用小步长？
:::
