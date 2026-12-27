---
title: 测地线的计算
---

一个用于测地线的程序解决了两个问题。第一个问题是给定一个点和一个速度，然后追踪测地线。第二个问题是给定两个点，寻找从一个点到另一个点所需的初始速度。该软件包是`examples/G8/geodesics`。

## 流

::: algorithm alg:rgeo-flow (测地线流)
输入：度量 $g$、点 $x$、向量 $v$、时间 $t$ 和步数 $n$。

1. 设 $a(x, v)^k = -\Gamma^k_{ij}(x) \, v^i v^j$，其中使用莱维-奇维塔联络的克里斯托费尔符号 @alg:lcc-christoffel。
2. 每一步的步长为 $h = t/n$。在这一步中，对 $\dot{x} = v$ 和 $\dot{v} = a(x, v)$，即系统 @eq:rgeo-geodesic-field，应用龙格-库塔法。
3. 经过 $n$ 步后，返回 $x$ 和 $v$。当 $t = 1$ 时，该点是 $\exp_x(v)$。
:::

```go file=examples/G8/geodesics/geodesics.go region=flow
// acceleration returns the second derivative of the coordinates of a geodesic: a^k = -G^k_ij v^i v^j.
func acceleration(g Metric, x, v []float64) []float64 {
    a := make([]float64, len(x))
    for k, Gk := range connection.Christoffel(g, x) {
        for i := range Gk {
            for j := range Gk[i] {
                a[k] -= Gk[i][j] * v[i] * v[j]
            }
        }
    }
    return a
}

// Flow follows the geodesic with the point x and the velocity v at the time 0. It returns the point and the
// velocity at the time t, by n steps of order 4.
func Flow(g Metric, x, v []float64, t float64, n int) ([]float64, []float64) {
    h := t / float64(n)
    for range n {
        a1 := acceleration(g, x, v)
        v2 := plus(v, h/2, a1)
        a2 := acceleration(g, plus(x, h/2, v), v2)
        v3 := plus(v, h/2, a2)
        a3 := acceleration(g, plus(x, h/2, v2), v3)
        v4 := plus(v, h, a3)
        a4 := acceleration(g, plus(x, h, v3), v4)
        x = plus(x, h/6, plus(plus(v, 2, v2), 1, plus(v4, 2, v3)))
        v = plus(v, h/6, plus(plus(a1, 2, a2), 1, plus(a4, 2, a3)))
    }
    return x, v
}
```

本章有三个测验，用到本章的事实。

- 在球面上，精确测地线是大圆。在时间 $3$，用 $100$ 步时误差为 $1.9 \cdot 10^{-8}$，用 $200$ 步时误差为 $1.2 \cdot 10^{-9}$。步长减半时，误差缩小到约 $16$ 分之一。
- 在三轴椭球面上，速度恒定。对一条测地线，它在时间 $0$ 为 $0.747155051797$，在时间 $10$ 时同样的十二位数字保持不变。
- 在@fig:rgeo-clairaut的环面上，$f(r)^2 \, \theta'$这个量不变，误差小于$10^{-9}$，它与@prop:rgeo-killing-clairaut有关。对于$c = 1.5$和$c = 2.5$，到轴线的最小距离为$c$，误差在$10^{-3}$以内。

## 打靶法

设$p$和$q$为同一坐标图中的点。方程$\exp_p(v) = q$是关于$v$的$n$个分量的方程组，共$n$个方程。打靶法用牛顿法的步骤求解。

::: algorithm alg:rgeo-shooting (打靶法)
输入：度量 $g$、点 $p$ 和 $q$，以及初始向量 $v$。

1. 用 @alg:rgeo-flow 计算 $y = \exp_p(v)$。若 $|q - y|$ 很小，就停止。
2. 计算 $\exp_p$ 在 $v$ 处的导数 $D$，利用点 $\exp_p(v \pm \varepsilon e_j)$。
3. 解 $D w = q - y$。把 $w$ 反复减半，直到 $\exp_p(v + w)$ 与 $q$ 的距离小于 $y$。若需要减半超过四次，就放弃。
4. 将$v$替换为$v + w$，然后回到步骤1。
:::

```go file=examples/G8/geodesics/geodesics.go region=shooting
// Shoot looks for a vector v at p with exp_p(v) = q, by Newton steps that start from the vector v. A step is halved
// until it brings the end point closer to q. Shoot stops when the distance |exp_p(v) - q| in the coordinates is at
// most tol. It returns the last vector and these distances, one for each step.
func Shoot(g Metric, p, q, v []float64, n, steps int, tol float64) ([]float64, []float64) {
    miss := func(v []float64) []float64 { y, _ := Flow(g, p, v, 1, n); return plus(q, -1, y) }
    m := miss(v)
    misses := []float64{norm(m)}
    for len(misses) <= steps && norm(m) > tol {
        w, s := solve(derivative(miss, v), m), 1.0
        next := miss(plus(v, s, w))
        for !(norm(next) < norm(m)) {
            if s /= 2; s < 0.05 {
                return v, misses
            }
            next = miss(plus(v, s, w))
        }
        v, m = plus(v, s, w), next
        misses = append(misses, norm(m))
    }
    return v, misses
}
```

@fig:rgeo-shooting展示了椭球上的一个例子。第一个向量在坐标中是 $q - p$。端点到 $q$ 的距离是

| 步骤 | 0 | 1 | 2 | 3 | 4 | 5 |
| --- | --- | --- | --- | --- | --- | --- |
| 偏差 | $4.4 \cdot 10^{-1}$ | $1.1 \cdot 10^{-1}$ | $1.5 \cdot 10^{-2}$ | $2.4 \cdot 10^{-4}$ | $5.2 \cdot 10^{-8}$ | $< 10^{-14}$ |

从第2步开始，每一步正确的位数大约翻倍。

::: figure fig:rgeo-shooting {fig=g8-rgeo-shooting width=1.0}
在半球轴为 $2$、 $1.5$ 和 $1$ 的椭球面上打靶，从 $p = (1.2, 0.2)$ 到 $q = (1.9, 1.7)$，坐标为 $(\varphi, \theta)$。（a）第 $0$、 $1$ 和 $2$ 步的测地线（灰色），以及最后一步的测地线。最后一条几乎覆盖第 $2$ 步的曲线。（b）同一些曲线在坐标中的图像。最后一个向量为 $v = (-0.2002, 1.8988)$，测地线的长度为 $2.7215$。
:::

半平面是一个检验，因为@eq:rmet-half-space-distance给出了距离。从$(0, 1)$到$(1, 1)$，程序求出的长度为$0.9624236501$。精确值$\operatorname{arcosh} \frac32$的前十位数字相同。

::: pitfall pit:rgeo-shooting
打靶法找出从$p$到$q$的测地线，但不一定最短。初始向量决定是哪一条。在@fig:rgeo-shooting的椭球面上，程序还寻找一条到同一点坐标$(1.9, 1.7 - 2\pi)$的测地线。找到的另一条测地线绕到曲面另一侧，长度为$7.3499$。若两点距离小于$\operatorname{inj}(p)$，则满足$|v| < \operatorname{inj}(p)$的向量给出最短曲线（@thm:rgeo-locally-shortest）。若$\exp_p$的导数不可逆，步骤 3 可能失败。第5章研究这些向量。
:::

::: check chk:rgeo-computing
1. 为什么在椭球上检验时用 $|\gamma'|$，而不用 $(\dot{x}^1, \dot{x}^2)$ 的欧几里得长度？
2. 如果步长不减半，在维数为$n$时，程序在@alg:rgeo-shooting的一步中沿测地线走几次？
3. 在具有坐标$x^i$的 $\mathbb{R}^n$ 中，打靶法做什么？
:::
