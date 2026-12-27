---
title: 计算
---

本章的程序位于`examples/T3/critical`包中。

## Gram 点与图灵的界

牛顿法几步就能找到$g_n$，因为$\vartheta'(t)$接近$\frac12 \log \frac{t}{2\pi}$：

```go file=examples/T3/critical/gram.go region=gram
t := 2 * math.Pi * math.E * math.Max(math.E, float64(n+1))
for {
    slope := math.Log(t/(2*math.Pi)) / 2
    step := (zeta.Theta(t) - math.Pi*float64(n)) / slope
    t -= step
    if math.Abs(step) < 1e-11*t {
        return t
    }
}
```

对于上界@eq:anrh-turing-method，辛普森法则对光滑部分进行积分：

```go file=examples/T3/critical/turing.go region=turing
a, b := x[0], x[len(x)-1]
smooth := func(t float64) float64 { return 1 + zeta.Theta(t)/math.Pi }
area := 2 + math.Log(b)/5 + simpson(smooth, a, b, 200)
for _, u := range x[1:] {
    area -= b - u
}
return area / (b - a)
```

::: algorithm alg:anrh-hardy-z (两个高度之间的零点)
**输入：**高度$0 < a < b$和步长$h$。

1. 对$t = a, a + h, a + 2h, \dots$直到$b$，计算$Z(t)$
2. 每一对符号相反的邻近点$t, t'$：
   | 将区间不断折半，直到其长度小于所需精度，并保留发生变号的那一半。
3. 用@eq:anzf-em-bound证明列表相邻两项之间的符号。

**输出：** 在临界线上的一组零点，均已得到证明。该列表可能不完整。
:::

## 1000以内的所有零点

程序在1000以内找到了649个零点。相邻零点之间以及两端的点都证明了符号，因此直线上至少有649个零点。对于1000以上的零点，我们对$N(1000)$计算界$U$：

| $x_m$ | 1005 | 1010 | 1020 | 1030 |
| --- | --- | --- | --- | --- |
| $U$ | 650.0475 | 649.8188 | 649.6546 | 649.5989 |

第一个区间太短。取$x_m = 1010$可得$U < 650$。由@alg:anrh-turing，恰好有649个零点满足$0 < \gamma_\rho \le 1000$。这些零点都在临界线上，且都是单零点。命令`go test ./T3/critical/ -args -long`执行这些检验，以及本章其他表格的检验。在一台有6个核心的服务器上，耗时34秒。

这些符号同时给出了欧拉-麦克劳林公式误差的界。浮点数的舍入误差经过了估计，但没有证明。

## 间距

高度$t$附近的零点平均距离约为$\frac{2\pi}{\log(t/2\pi)}$。我们将其归一化：
$$ \delta_n = (\gamma_{n+1} - \gamma_n) \, \frac{1}{2\pi} \log \frac{\gamma_n}{2\pi} . $$ {#eq:anrh-spacing}
1000以内的649个零点给出648个$\delta_n$的值。其均值为0.998。最小值为0.236，出现在$\gamma_n = 750.656$；最大值为2.201，出现在$\gamma_n = 650.669$。648个值中只有45个低于$\frac12$。对于独立随机点，预计约有255个值低于该阈值。零点之间似乎相互排斥（@fig:anrh-spacing）。

::: figure fig:anrh-spacing {fig=t3-anrh-spacing width=0.9}
前1000个零点的归一化间距$\delta_n$。实线：密度$\frac{32}{\pi^2} u^2 e^{-4u^2/\pi}$。这是随机厄米矩阵本征值最近邻的威格纳公式，是对精确规律的良好近似。虚线：独立点的$e^{-u}$。
:::

实线针对相邻零点。密度@eq:anrh-pair-density统计所有零点对，因此是另一个函数。

两个零点可能靠得更近。勒梅尔在1956年发现，$Z(t)$在$7005.06287$和$7005.10056$处有零点[@lehmer1956]。在两点之间，$|Z(t)|$始终低于$0.00397$，归一化间距为0.0421。如果曲线稍早一点折返，直线上就会少两个零点。

::: check chk:anrh-computing
1. 为什么$x_m = 1005$不足以用于证明？
2. 步长为0.1的程序会漏掉勒梅尔的那一对零点。图灵的方法如何说明这一点？
:::
