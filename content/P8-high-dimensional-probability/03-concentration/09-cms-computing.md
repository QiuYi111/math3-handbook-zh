---
title: 计算
---

球体在 $\mathbb{R}^{1000}$ 中的帽 $\langle \xi, u \rangle \ge \frac3{10}$ 多大？如果我们计算区 $\lvert \xi_1 \rvert \le \frac3{10}$，并取剩余部分的一半，浮点数仅会产生一个舍入误差，即 $1.7 \cdot 10^{-16}$。下一种方法从不进行相减。

::: algorithm alg:cms-cap (一个带状区域和一个帽状区域的面积)
输入一个维度 $n \ge 2$ 和一个数值 $0 < \varepsilon \le 1$。

1. 如果$n$是偶数，令$b = \frac2\pi \arcsin\varepsilon$、$d = \frac1\pi \varepsilon \sqrt{1 - \varepsilon^2}$、$m = 4$。如果$n$是奇数，令$b = \varepsilon$、$d = \frac14 \varepsilon (1 - \varepsilon^2)$、$m = 5$。
2. 当$m \le n$时，将$2d$加到$b$上，将$d$乘以$(1 - \varepsilon^2) \frac{m-2}{m-1}$，并将$2$加到$m$上。
3. 对于带状区域，返回$b$。
4. 对于帽状区域，令$s = 0$。当$d > 10^{-17} \varepsilon^2 s$时，把$d$加到$s$上，把$d$乘以$(1 - \varepsilon^2) \frac{m-2}{m-1}$，把$2$加到$m$上。返回$s$。
:::

```go file=examples/P8/concentration/concentration.go region=cap
// Cap returns the measure of the cap x_1 >= eps of the unit sphere of R^n, for
// n >= 2 and 0 < eps <= 1. It returns 0 if the first term is below 1e-300.
func Cap(n int, eps float64) float64 {
    _, d := start(n, eps)
    m := n%2 + 4
    for ; m <= n; m += 2 {
        d *= (1 - eps*eps) * float64(m-2) / float64(m-1)
    }
    s := 0.0
    for d > 1e-300 && d > 1e-17*eps*eps*s { // the rest is at most d/eps^2
        s += d
        d *= (1 - eps*eps) * float64(m-2) / float64(m-1)
        m += 2
    }
    return s
}

// start returns the values b and d of step 1 of the algorithm.
func start(n int, eps float64) (band, d float64) {
    if n%2 == 0 {
        return 2 / math.Pi * math.Asin(eps), eps * math.Sqrt(1-eps*eps) / math.Pi
    }
    return eps, eps * (1 - eps*eps) / 4
}
```

*为什么成立。* 设$s_n$为$\mathbb{R}^n$中帽状区域的测度，设$J_k(\varphi) = \int_0^\varphi \sin^k t \, dt$。由@eq:rvd-one-coordinate知$\theta_1$的密度是$(1 - x^2)^{(n-3)/2}$的倍数。代入$x = \cos t$得$s_n = J_{n-2}(\varphi)/J_{n-2}(\pi)$，其中$\varphi = \arccos\varepsilon$。分部积分得
$$ J_k(\varphi) = \frac{k-1}k J_{k-2}(\varphi) - \frac1k \cos\varphi \, \sin^{k-1}\varphi , \qquad J_k(\pi) = \frac{k-1}k J_{k-2}(\pi) \qquad (k \ge 2) . $$
用第一个公式除以第二个公式，并代入$k = m - 2$：
$$ s_{m-2} - s_m = d_m , \qquad d_m = \frac{\varepsilon (1 - \varepsilon^2)^{(m-3)/2}}{(m-2) \, J_{m-2}(\pi)} \qquad (m \ge 4) . $$ {#eq:cms-cap-step}
商$d_{m+2}/d_m$是$(1 - \varepsilon^2) \frac{m-2}{m-1}$，$J_2(\pi) = \frac\pi2$和$J_3(\pi) = \frac43$给出初始值$d_4$和$d_5$。该带状区域的测度为$1 - 2s_n$，因此每一步增加$2d_m$。对于帽状区域，使用$s_m \to 0$（@prop:cms-cap）并累加@eq:cms-cap-step：
$$ s_n = d_{n+2} + d_{n+4} + d_{n+6} + \cdots . $$ {#eq:cms-cap-series}
所有项均为正数。各项商小于$1 - \varepsilon^2$，因此从$d$开始的项总和至多为$d/\varepsilon^2$。这解释了循环结束的规则。代码在$d \le 10^{-300}$时也会停止。同一文件中的函数`Band`会对该区域执行第1至第3步。

对于$n = 1{,}000$和$\varepsilon = \frac3{10}$，级数需要$412$项并得到$1.45 \cdot 10^{-22}$。界$e^{-n\varepsilon^2/2}$是$2.9 \cdot 10^{-20}$。测试对所有$n \le 50$将结果与数值积分进行比较。

## 一个随机向量的四个函数

函数`Spread`在$\mathbb{R}^n$中生成标准高斯向量，并对每个向量计算四个函数：长度$\lvert x \rvert$、最大坐标、缩放后的和$\lVert x \rVert_1/\sqrt n$，以及到立方体的距离$[-1, 1]^n$。这四个函数都是$1$-Lipschitz的。表格列出了每维中$2{,}000$个向量的均值和标准差。

| $n$ | $\lvert g \rvert$ | $\max_i g_i$ | $\lVert g \rVert_1/\sqrt n$ | 到$[-1, 1]^n$的距离 |
| --- | --- | --- | --- | --- |
| $10$ | $3.09$, $0.708$ | $1.54$, $0.599$ | $2.52$, $0.611$ | $1.07$, $0.618$ |
| $100$ | $9.97$, $0.713$ | $2.51$, $0.441$ | $7.97$, $0.612$ | $3.83$, $0.642$ |
| $1{,}000$ | $31.61$, $0.707$ | $3.23$, $0.353$ | $25.22$, $0.613$ | $12.26$, $0.632$ |
| $10{,}000$ | $100.01$, $0.717$ | $3.86$, $0.300$ | $79.80$, $0.605$ | $38.82$, $0.655$ |

三个均值按$\sqrt n$增长，所有标准差都保持在$0.72$以下。@exr:cms-second-moment证明：对每个$1$-利普希茨函数，$1.12$的界成立。@fig:cms-lipschitz列出$n = 1{,}000$时的取值。

::: figure fig:cms-lipschitz {fig=p8-cms-lipschitz width=0.95}
$20{,}000$个标准高斯向量在$\mathbb{R}^{1000}$中生成的样本上，四个$1$-利普希茨函数的取值。从左到右：$\max_i x_i$、到立方体$[-1, 1]^n$的距离、$\lVert x \rVert_1/\sqrt n$和$\lvert x \rvert$。每个函数的取值都落在一个短的区间内。
:::

::: check chk:cms-computing
1. 手动计算@alg:cms-cap，针对$n = 5$区域。你得到哪个$\varepsilon$中的多项式？
2. 当$\varepsilon$很小时，帽状部分的循环需要很多步，为什么？对于$\varepsilon = 10^{-3}$和$n = 10$该怎么办？
3. 为什么到立方体$[-1, 1]^n$的距离是一个$1$-利普希茨函数？
:::
