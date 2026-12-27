---
title: 计算热迹
---

单位圆盘的狄利克雷特征值为$j_{m,k}^2$，其中$j_{m,k}$是贝塞尔函数$J_m$的第$k$个正零点。当$m = 0$时，它们都是单重特征值；当$m \ge 1$时，它们都是二重特征值，对应$J_m(r) e^{\pm im\theta}$。为了计算大量特征值，我们需要好的初始值和安全的区间。麦克马洪展开给出初始近似：$j_{m,k} \approx \beta - \frac{\mu - 1}{8\beta} - \frac{4(\mu - 1)(7\mu - 31)}{3(8\beta)^3}$，其中$\beta = (k + \frac m2 - \frac14)\pi$，$\mu = 4m^2$。这些区间来自交错性质。由于$(x^{1-m} J_{m-1})' = -x^{1-m} J_m$和$(x^m J_m)' = x^m J_{m-1}$，由罗尔定理可知，在两个相邻的$J_{m-1}$的零点之间有一个$J_m$的零点，在两个相邻的$J_m$的零点之间有一个$J_{m-1}$的零点。

::: algorithm alg:trid-bessel-zeros (圆盘的狄利克雷特征值)
1. 输入：一个实数$\lambda > 0$，并设$x = \sqrt\lambda$
2. 用牛顿法从麦克马洪给出的初始估计出发，求$J_0$在$x + 2\pi(x + 4)$以下的所有零点，每个初始估计的搜索区间长度为$1$，且以该估计为中心。
3. 对$m = 1, 2, \ldots$，只要$J_{m-1}$的第一个零点小于$x$，就在每两个相邻的$J_{m-1}$零点之间求$J_m$的零点。从麦克马洪给出的初始估计出发使用牛顿法；若某一步迭代超出该区间，则改用二分法。
4. 返回$x$以下所有零点的平方，按递增顺序排列；其中$J_m$的零点在$m \ge 1$时各计两次。
:::

```go file=examples/N12/heattrace/heattrace.go region=mcmahon
beta := (float64(k) + float64(m)/2 - 0.25) * math.Pi
mu := 4 * float64(m*m)
b8 := 8 * beta
return beta - (mu-1)/b8 - 4*(mu-1)*(7*mu-31)/(3*b8*b8*b8)
```

每一阶都会失去其最大的零点，因为最后一个夹逼区间在右侧没有上界，所以最大的零点会向下移动略多于$\pi/2$。由于$j_{m,1} > m$，需要计算到$x$阶，步骤2中的余量$2\pi(x + 4)$可以弥补这一损失。检验在$m \le 20$的零点处检查$j_{0,1}$和$j_{1,1}$的误差不超过$10^{-9}$，并检查$|J_m| < 10^{-12}$。当$\lambda = 9000$时，它返回的特征值多于$2000$个；而当$\lambda_{2000} = \lambda_{2001} = 8161.13$时，说明在$2000$处截断会把一个二重特征值对拆开。在这一$\lambda$处，结合伊夫里项的韦伊定律给出$N(\lambda) \approx \lambda/4 - \sqrt\lambda/2 = 1995$。

对于边界光滑的平面区域，$\operatorname{tr} e^{t\Delta_U} = \frac{A}{4\pi t} - \frac{L}{8\sqrt{\pi t}} + c + o(1)$，其中$A$是面积，$L$是边界长度；对于无边界的区域（无孔），$c = \frac16$。在选定的时间区间上作最小二乘拟合，可以恢复$A$、$L$和$c$。

::: algorithm alg:trid-heat-fit (由热迹求面积和长度)
1. 输入：特征值$\lambda_1, \ldots, \lambda_K$，一个区间$[t_0, t_1]$，以及一个数$n \ge 3$
2. 对$n$个等距的$t_i \in [t_0, t_1]$，令$Z_i = \sum_{k \le K} e^{-t_i \lambda_k}$，并令$\phi(t_i) = \big( \frac{1}{4\pi t_i}, -\frac{1}{8\sqrt{\pi t_i}}, 1 \big)$
3. 用高斯消元法求解正规方程 $\sum_i \phi(t_i) \phi(t_i)^T x = \sum_i Z_i \phi(t_i)$
4. 返回 $(A, L, c) = x$
:::

```go file=examples/N12/heattrace/heattrace.go region=fit
phi := [3]float64{1 / (4 * math.Pi * t), -1 / (8 * math.Sqrt(math.Pi*t)), 1}
z := Trace(eig, t)
for a := 0; a < 3; a++ {
    for b := 0; b < 3; b++ {
        g[a][b] += phi[a] * phi[b]
    }
    r[a] += phi[a] * z
}
```

用圆盘的前$2000$个特征值、$n = 50$及区间$[0.002, 0.02]$，拟合得到$A = 3.141690$、$L = 6.287627$和$c = 0.170516$，而真值分别为$\pi = 3.141593$、$2\pi = 6.283185$和$\frac16$。区间的选取需要折中。在$t_0$处，缺失的特征值贡献约$e^{-t_0 \lambda_{2000}}/(4t_0) \approx 10^{-5}$。在$t_1$处，模型略去的阶为$\sqrt t$的项更大，并且对$c$的影响最大。对于正方形，检验在$t = 0.01$处验证@eq:trid-square-trace精确到$10^{-8}$。

::: check chk:trid-computing
1. 为什么圆盘的拟合结果中，$A$比$L$更准确，而$L$比$c$更准确？
2. 已知$j_{2,1} = 5.1356$和$j_{0,2} = 5.5201$，按重数计算，兰兰研究的圆盘的特征值$j_{2,1}^2$是多少？
:::
