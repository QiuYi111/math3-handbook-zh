---
title: 计算
---

## 由和构成的扩展算子

在单位圆上我们写出 $\omega_j = (\cos\theta_j, \sin\theta_j)$ 与 $\theta_j = \frac{2\pi j}{M}$。积分 $Eg(x)$ 是一个光滑周期函数关于 $\theta$ 的积分，如果 $g$ 是光滑的。对于这类积分，等权重的求和具有较小的误差。

::: algorithm alg:hrs-extension (圆上的函数延拓)
一个定义在单位圆上的函数$g$，一个点$x \in \mathbb{R}^2$，以及一个节点数量$M$。

1. 集合 $s = 0$。
2. 对于$j = 0, 1, \dots, M - 1$：将$g(\omega_j) \, e^{2\pi i x \cdot \omega_j}$加到$s$上。
3. $Eg(x)$的近似值是$\frac{2\pi}{M} \, s$。
:::

需要多少个节点？被积函数包含关于$\theta$的函数$e^{2\pi i |x| \cos\theta}$。它的傅里叶系数只有频率超过$2\pi|x|$时才小。所以$M$必须大于$2\pi|x|$。当$g = 1$且$|x| = 10$时，精确值为$2\pi J_0(20\pi) = 0.4463$，并且$2\pi|x| \approx 62.8$。当$x = (10, 0)$时，用$M = 60$个节点求和，误差大于$2$。当$M = 100$时，$x = (6, 8)$处的误差小于$10^{-9}$。

```go file=examples/N13/restriction/extension.go region=extension
var s complex128
for j := range m {
    theta := 2 * math.Pi * float64(j) / float64(m)
    phase := 2 * math.Pi * (x[0]*math.Cos(theta) + x[1]*math.Sin(theta))
    s += g(theta) * cmplx.Rect(1, phase)
}
return complex(2*math.Pi/float64(m), 0) * s
```

用这个和我们可以绘制第11.3节的两个测试（@fig:hrs-extension）。

::: figure fig:hrs-extension {fig=n13-hrs-extension width=0.95}
正方形 $|x_1|, |x_2| \le 6$ 上的模 $|Eg(x)|$，用与@alg:hrs-extension相同的求和方法计算。左图：$g = 1$。环在各个方向上都按$|x|^{-1/2}$衰减。右图：在弧$|\theta| \le \frac14$上为$g = 1$，其余地方为$0$。大部分质量集中在沿弧中点方向$(1, 0)$的一条管状区域内。
:::

对于$\mathbb{R}^3$中的球面，同样的求和也适用于球面上的节点和权重。该检验将它和@ex:hrs-constant中$\frac{2\sin(2\pi|x|)}{|x|}$的结果进行比较。

## 通过计数得到四次方

对于频率在$\mathbb{Z}^2$中的多项式无需积分。我们计算$P^2$的系数$b_m$，并使用@eq:hrs-energy。

::: algorithm alg:hrs-energy (通过计数和计算$L^4$中的范数)
输入：一个有限集$\Lambda \subset \mathbb{Z}^2$，以及整数$c_k$，其中$k \in \Lambda$。

1. 建立一个空表 $b$，其键为 $\mathbb{Z}^2$，每个新键对应值 $0$。
2. 对于所有数对 $(k, l) \in \Lambda \times \Lambda$：将 $c_k c_l$ 加到 $b_{k + l}$ 上。
3. 所有键$m$上的$b_m^2$之和为$\lVert P \rVert_4^4$，适用于$P = \sum c_k e^{2\pi i k \cdot x}$。
:::

```go file=examples/N13/restriction/energy.go region=energy
b := map[Point]int{}
for k, ck := range c {
    for l, cl := range c {
        b[Point{k.X + l.X, k.Y + l.Y}] += ck * cl
    }
}
sum := 0
for _, v := range b {
    sum += v * v
}
return sum
```

对于$N$个点，这需要$N^2$步，且没有舍入误差。对于圆$|k| = 5$且$c_k = 1$，它返回$396$。

::: check chk:hrs-computing
1. 对于每个$M$，@alg:hrs-extension精确计算的是什么，是哪个测度的延拓算子？
2. 要在圆盘$|x| \le 50$上画出$|Eg|$的图像，$M$至少需要多大？
3. @alg:hrs-energy对一个点$k$使用$c_k = 2$会返回什么？
:::
