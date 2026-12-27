---
title: 最快下降路径
---

1696年6月，约翰·伯努利向欧洲的数学家们提出一个问题：在两个点之间，哪条曲线能使物体沿此路径下滑所需时间最短 [@bernoulli1696]。这条曲线称为**最速降线**，源自希腊语“最短”与“时间”。我们将这个问题写成一个积分，并计算出@fig:varp-opening中各种绳状物对应的积分值。

## 导线上的时间

设珠子的质量为$m$，以起始点为基准向下测量深度为$y$。细线的张力方向垂直于细线，不做功。因此能量$\frac12 m v^2 - mgy$保持起始时的值，即$0$，在深度$y$处的速度为$v = \sqrt{2gy}$。

让这条线为$\sigma(s) = (x(s), y(s))$对于$0 \le s \le 1$，是一条$C^1$曲线，具有$\sigma(0) = (0, 0)$和$y(s) > 0$对于$s > 0$。一段长度为$\lvert\sigma'(s)\rvert \, ds$的部分所需时间为$\lvert\sigma'(s)\rvert \, ds/v$。下落时间是
$$ T(\sigma) = \int_0^1 \frac{\lvert\sigma'(s)\rvert}{\sqrt{2g\,y(s)}} \, ds . $$ {#eq:varp-descent-time}
在$s = 0$处，被积函数不必有界，因为珠子从静止开始。若$y'(0) > 0$，则$y(s) \ge cs$对某个$c > 0$及所有$s \in [0, 1]$成立。此时被积函数至多为$C/\sqrt s$，且存在常数$C$，因此广义积分收敛。

直线$\sigma(s) = (as, bs)$到点$(a, b)$，具有$a \ge 0$和$b > 0$，所需时间为
$$ T = \sqrt{\frac{a^2 + b^2}{2gb}} \int_0^1 \frac{ds}{\sqrt s} = \sqrt{\frac{2(a^2 + b^2)}{gb}} . $$ {#eq:varp-line-time}
对于摆线（@def:pmc-cycloid）$x = r(\theta - \sin\theta)$，$y = r(1 - \cos\theta)$，弧长元素为$r\sqrt{2 - 2\cos\theta} \, d\theta$，速度为$\sqrt{2gr(1 - \cos\theta)}$。其比值为常数，$\sqrt{r/g} \, d\theta$。因此，小珠在时间到达参数为$\theta_1$的点。
$$ T = \theta_1 \sqrt{r/g} . $$ {#eq:varp-cycloid-time}

## 计算时间

::: algorithm alg:varp-descent-time (沿曲线下滑的时间)
1. 一条$C^1$曲线$(x(s), y(s))$在$[0, 1]$上，具有$y(0) = 0$，$y'(0) > 0$和$y > 0$位于$(0, 1]$；$g > 0$；节点的个数为$n \ge 1$。
2. 设 $\Sigma = 0$
3. 对于$i = 0, \dots, n - 1$：设定$u = (i + \frac12)/n$和$s = u^2$，并将$2u\lvert\sigma'(s)\rvert/\sqrt{2g\,y(s)}$加到$\Sigma$上。
4. 返回 $\Sigma/n$
:::

代入$s = u^2$将@eq:varp-descent-time转化为$f(u) = 2u\lvert\sigma'(u^2)\rvert/\sqrt{2g\,y(u^2)}$在$[0, 1]$上的积分。由于$y(u^2)/u^2 \to y'(0) > 0$，函数$f$在$u = 0$处有有限极限。因此$f$可延拓为连续函数，其中点和收敛于其积分。节点永远不会是$0$，所以步骤3除以一个正数。包`variational`中的函数`DescentTime`执行这些步骤。

```go file=examples/C8/variational/variational.go region=descent
sum := 0.0
for i := 0; i < n; i++ {
    u := (float64(i) + 0.5) / float64(n)
    s := u * u
    speed := math.Sqrt(2 * g * y(s))
    sum += 2 * u * math.Hypot(dx(s), dy(s)) / speed
}
return sum / float64(n)
```

::: example ex:varp-descent-times (四根导线连接到一个点)
设$(a, b) = (\pi, 2)$和$g = 9.81$。具有$r = 1$的摆线在$\theta_1 = \pi$处达到这一点，即其最低点。使用该算法时，设定$\theta = \pi\sqrt s$。然后$y'(0) = \pi^2/2 > 0$，且$f$为常数。

| 导线 | 秒数 |
| --- | --- |
| 直线，@eq:varp-line-time | $1.18904$ |
| 圆心为$(R, 0)$、$R = (\pi^2 + 4)/(2\pi) = 2.20742$的圆弧 | $1.02848$ |
| 抛物线 $y = 2\sqrt{x/\pi}$ | $1.01287$ |
| 圆滚线，$\pi/\sqrt g$ | $1.00303$ |

这条线比旋轮线大约长$19$%。陡峭的起始能尽早获得速度，这种优势大于路径更长带来的损失。伽利略知道圆弧比其弦更快，因而推断圆弧是最快的路径@galilei1914，第三日。下表显示这并不成立。
:::

一个例子表格无法证明摆线是所有曲线中最佳的。要证明这一点，我们需要知道最佳曲线必须满足的条件。

::: check chk:varp-opening
1. 验证当$a = 0$成立时，@eq:varp-line-time给出从高度$b$自由下落的时间。
2. 直导线的末端必须位于竖直线$x = a$上，且满足$a > 0$。哪一个端点所用时间最少？这个时间是多少？
3. 一根导线起初水平，如$\sigma(s) = (s, s^2)$。@eq:varp-descent-time给出什么？珠子如何运动？
:::
