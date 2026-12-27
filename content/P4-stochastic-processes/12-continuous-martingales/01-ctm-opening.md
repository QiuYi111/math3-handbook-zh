---
title: 连续时间下的破产问题
---

一家小型公司拥有$2$单位资本。其资本随机波动，平均每单位时间损失半单位。若资本达到$3$，老板将出售公司；若达到$0$，公司将关闭。出售的概率是多少？公司平均能持续多久？

设$B$为布朗运动，且
$$ X_t = B_t + \mu t , \qquad \tau = \inf\{t \ge 0 : X_t \notin (-b, a)\} . $$ {#eq:ctm-opening}
资本的变化量为$X_t$，漂移为$\mu = -\frac12$。若$X$在到达$-b = -2$之前到达$a = 1$，则公司被出售。因此我们需要求$\mathbb{P}(X_\tau = a)$和$\mathbb{E}[\tau]$。

对于$\mu = 0$，答案在@prop:brown-exit中。出售的概率为$\frac{b}{a+b} = \frac23$，平均持续时间为$ab = 2$。损失应使出售的可能性降低。具体降低多少，以及平均持续时间朝哪个方向变化，都很难判断（@fig:ctm-opening）。

::: figure fig:ctm-opening {fig=p4-ctm-opening width=1.0}
在网格步长$\frac{1}{500}$上，从numpy种子$7$生成的、直到离开$(-2, 1)$为止的$X_t = B_t - \frac12 t$的六条模拟路径。虚线表示漂移。标记的点是终点：两条路径终止于水平$1$，四条终止于$-2$。
:::

随机游走可以给出一个猜测。设$\frac a\delta$和$\frac b\delta$为整数，游走每经过时间$\delta^2$走一步，步长为$\pm \delta$，向上走的概率为$\frac12 (1 + \mu \delta)$。其步长的均值为$\mu \delta^2$，因此每单位时间的漂移为$\mu$，每单位时间的方差接近$1$。由@prop:gamblers-ruin取$\rho = \frac{1 - \mu \delta}{1 + \mu \delta}$，它在到达$-b$之前到达$a$的概率为
$$ \frac{1 - \rho^{b/\delta}}{1 - \rho^{(a+b)/\delta}} \longrightarrow \frac{1 - e^{-2 \mu b}}{1 - e^{-2 \mu (a + b)}} \qquad (\delta \to 0) , $$ {#eq:ctm-walk-guess}
因为$\rho^{1/\delta} \to e^{-2\mu}$。对企业而言，这是$\frac{1 - e^2}{1 - e^3} = 0.3348$。损失使出售概率减半。这只是个猜测，不是证明，因为我们还没有证明游走及其退出时间分别趋于$X$和$\tau$。

程序可以检验猜测。它在时间步长$h$内从$x$移动到$y$。它不能只查看这两个值，因为路径可能离开它们之间的区间又返回。

::: algorithm alg:ctm-exit (离开一个区间)
已知步长为$h$的一步两端的值$x, y < a$，路径在途中到达$a$的概率为$e^{-2(a - x)(a - y)/h}$。@ex:ctm-bridge证明了这一点。函数`Crosses`用到了它。

```go file=examples/P4/ctmart/ctmart.go region=exit
// Exit follows B(t) + mu t in steps of length h until it leaves (-b, a). It
// returns the end of the last step, and whether the path left at a.
func Exit(rng *rand.Rand, mu, a, b, h float64) (t float64, top bool) {
    for x := 0.0; ; {
        y := x + mu*h + math.Sqrt(h)*rng.NormFloat64()
        t += h
        if y >= a || y > -b && Crosses(rng, x, y, a, h) {
            return t, true
        }
        if y <= -b || Crosses(rng, -x, -y, b, h) {
            return t, false
        }
        x = y
    }
}
```
:::

::: lean alg:ctm-exit
:::

取$h = \frac{1}{50}$和种子$2$，$40000$次运行中出售的比例为$0.3305$，平均时间为$2.0091$。对于$a = b = 1$和$\mu = 0$，其精确值分别为$\frac12$和$1$，种子$1$给出$0.5013$和$1.0057$。每次运行的时间多出不到$h$。在这里，一步同时跨过两端的概率可以忽略。

所以平均时间仍接近$2$。@prop:ctm-wald精确给出了这两个数。证明在$\tau$处停住两个鞅，本章为此建立理论。接着它研究路径在随机时刻之后的行为，并在这样的时刻反射路径。由此得到最大值、通过时间和最后零点的分布。

::: check chk:ctm-opening
1. @eq:ctm-walk-guess对$a = b = 1$和$\mu = 1$分别给出什么结果？
2. 假设公司既不关闭也不被出售。用@eq:ctm-walk-guess的哪个极限，可以得到$X$在某个时刻到达水平$1$的概率？
3. 该程序只查看网格时间。它在平均情况下会发现一个过大或过小的退出时间吗？
:::
