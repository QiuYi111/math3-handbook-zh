---
title: 计算临界值
---

::: algorithm alg:msrd-cantor-map (在康托尔集上上升的函数)
$x \in [0, 1]$ 和一个深度 $D \geq 3$。

$g(x)$，误差至多为 $3^{-D}$；以及 $g'(x)$，误差至多为 $2s_D$。

1. 从 $I = [0, 1]$ 和 $C$ 的初值开始，并在 $J = [0, 1]$ 和 $K$ 处从初值开始。
2. 对于$n = 0, \dots, D - 1$求$I$的间隙。若$x$位于该间隙内，令$t \in (0, 1)$为其在此间隙中的位置，且$c$为$J$的起点。返回$c + 3^{-n-1}(1 + h(t))$和$s_n h'(t)$。若$x$位于该间隙的一侧，则将$I$和$J$替换为该侧上的部分。
3. 返回$J$的第一个点，以及$0$作为导数。
:::

*为什么正确。* 每一步中 $g$ 把 $I$ 映到 $J$ 上。经过 $D$ 步后，$J$ 的长度为 $3^{-D}$，且 $g' \leq 2s_D$ 在 $I$ 上，因为从第 $3$ 步起斜率不再增加。

在程序中，`a`和`c`是$I$和$J$的第一个点，而`k`是$J$的长度。函数`step`返回$h(t)$和$h'(t)$。

```go file=examples/G9/sard/cantor.go region=cantor
// Climb returns g(x) and g'(x) for 0 <= x <= 1. The error of g is at most 3^-depth.
func Climb(x float64, depth int) (g, slope float64) {
    a, c, k := 0.0, 0.0, 1.0 // at step n we have k = 3^-n
    for n := range depth {
        size := math.Ldexp(1, -n) / float64(n+1)
        child := math.Ldexp(1, -n-1) / float64(n+2)
        gap := size - 2*child
        t := (x - a - child) / gap
        switch {
        case t <= 0:
        case t < 1:
            h, dh := step(t)
            return c + k/3*(1+h), k / 3 / gap * dh
        default:
            a, c = a+child+gap, c+2*k/3
        }
        k /= 3
    }
    return c, 0
}
```

包 `examples/G9/sard` 包含这个算法和下一个算法。用有理数运算，它算出 $g$ 把 $C$ 第 $10$ 步各区间的全部 $2048$ 个端点映到 $K$ 的端点。

现在设$f$是关于$x$和$y$、周期为$2\pi$的三角多项式，即定义在环面上的函数。

::: algorithm alg:msrd-critical-values (从多次初值出发寻找极值点)
一个三角多项式 $f$ 和一个数 $s$。

$f$的临界点及其取值列表。

1. 从每个$s \times s$点出发，对方程$df = 0$应用牛顿法。
2. 如果到达一个具有$|df| < 10^{-11}$的点，将其加入列表，除非该点已存在。
3. 在每个二阶偏导数的行列式为正的极值点处加上$1$，在行列式为负的极值点处加上$-1$。
:::

*它证明了什么。* 这个列表可能漏掉临界点。在环面上，若临界点都是非退化的，则根据庞加莱-霍普夫定理（第 4 章），所有临界点的步骤 3 之和为 $0$。所以另一个和说明有漏掉的点。

对于半径为$2$和$1$的环面，高度为$(2 + \cos y)\cos x$时，程序找出四个点，其值为$-3, -1, 1, 3$。这些点具有$x, y \in \{0, \pi\}$。

网格也可以给出包含所有临界值的集合。设 $B$ 是 $f$ 的二阶导数范数的上界。取 $h = \sqrt{2} \, \pi/s$，使得环面上每一点到某个网格点的距离不超过 $h$。若 $p$ 是临界点，$z$ 是它附近的网格点，则
$$ |df_z| \leq Bh , \qquad |f(z) - f(p)| \leq \tfrac12 Bh^2 . $$ {#eq:msrd-blind}
标出网格点$|df_z| \leq Bh$。所有临界值位于区间$E_s$的并集内，这些区间是以标出的点处的值$f(z)$为中心、长度为$Bh^2$的区间。对于高度，我们取$B = 4$：

| $s$ | $25$ | $50$ | $100$ | $200$ |
| --- | --- | --- | --- | --- |
| 标记点 | $79$ | $60$ | $60$ | $60$ |
| 长度为 $E_s$ | $1.678$ | $0.315$ | $0.0789$ | $0.0197$ |

长度是否对每个$f$都趋近于$0$？设$V_\eta$为所有满足$|df_z| \leq \eta$和$|t| \leq \eta$的$f(z) + t$组成的集合。该集合是紧集，并且当$s$足够大时，有$E_s \subseteq V_\eta$。所有$V_\eta$的交集是临界值的集合。因此，$V_\eta$的长度趋近于该集合的长度，而这由@thm:msrd-morse-sard给出，等于$0$。

::: check chk:msrd-computing
1. 用手使用@alg:msrd-cantor-map求$x = \frac12$。你得到什么值以及什么导数？
2. 证明@eq:msrd-blind中的两个估计式。
3. 设$f$的所有临界点均为非退化的。证明$E_s$的长度至多是$1/s^2$的常数倍。
:::
