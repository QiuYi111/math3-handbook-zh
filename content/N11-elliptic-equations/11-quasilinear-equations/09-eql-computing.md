---
title: 计算薄膜
---

## 两轮迭代

设$U$是一个带三角剖分的多边形，设$V_g$是在每个三角形上为线性函数、且在边界顶点取给定值的连续函数集合。$V_0$对取值$0$情形相同。在$V_g$上，面积$\mathcal{A}(v)$是有限多个实数（即内部顶点的取值）的函数。它严格凸，因为$G$严格凸，且$V_g$中的函数由其梯度唯一确定。因此它至多有一个极小$u_*$，且$u_*$由以下条件刻画
$$ \int_U \frac{\nabla u_* \cdot \nabla \varphi}{\sqrt{1 + |\nabla u_*|^2}} \, dx = 0 \qquad \text{for all } \varphi \in V_0 . $$ {#eq:eql-discrete}

@eq:eql-frozen-problem中的映射$T$提示了一种迭代：固定因子$\frac1W$，解一个线性问题，然后重复。

::: algorithm alg:eql-frozen (冻结系数)
输入：一个三角剖分，边界值，一个容差 $\tau$。输出：对 $u_*$ 的近似值。

1. 设$u_0 \in V_g$为离散调和函数，且$k = 0$。
2. 在每个三角形上令$W_k = \sqrt{1 + |\nabla u_k|^2}$。
3. 求$u_{k+1} \in V_g$，使对一切$\varphi \in V_0$都有$\int_U \frac{1}{W_k} \nabla u_{k+1} \cdot \nabla \varphi \, dx = 0$。
4. 若$\max |u_{k+1} - u_k| < \tau$成立，则停止。否则把$k$增加$1$，转到第 2 步。
:::

::: proposition prop:eql-frozen (面积减小，迭代收敛)
对于不包含第4步的@alg:eql-frozen序列
$$ \mathcal{A}(u_{k+1}) + \frac12 \int_U \frac{|\nabla (u_{k+1} - u_k)|^2}{W_k} \, dx \le \mathcal{A}(u_k) . $$ {#eq:eql-area-falls}
最小值$u_*$存在，且对每个起始点$u_0 \in V_g$，都有$u_k \to u_*$。
:::

::: proof
函数$s \mapsto \sqrt{1 + s}$是凹函数，因此其图像位于每条切线之下：$\sqrt{1 + |q|^2} \le W + \frac{|q|^2 - |p|^2}{2W}$，其中$W = \sqrt{1 + |p|^2}$。我们取$p = \nabla u_k$和$q = \nabla u_{k+1}$并进行积分。令$e = u_{k+1} - u_k \in V_0$。由$|q|^2 - |p|^2 = 2 q \cdot (q - p) - |q - p|^2$及第3步结合$\varphi = e$可得
$$ \mathcal{A}(u_{k+1}) - \mathcal{A}(u_k) \le \int_U \frac{|\nabla u_{k+1}|^2 - |\nabla u_k|^2}{2 W_k} \, dx = - \int_U \frac{|\nabla e|^2}{2 W_k} \, dx . $$

所以 $\int_U |\nabla u_k| \, dx \le \mathcal{A}(u_0)$ 对所有 $k$ 成立。网格是有限的，因此存在一个数 $M_0$，使得在所有三角形上都有 $|\nabla u_k| \le M_0$，且该序列在 $V_g$ 中有界。@eq:eql-area-falls 中积分之和至多为 $\mathcal{A}(u_0)$，且 $\frac{1}{W_k} \ge (1 + M_0^2)^{-1/2}$。因此 $u_{k+1} - u_k \to 0$。取一个子列收敛于 $u \in V_g$。那么 $u_{k+1}$ 沿同一子列收敛于 $u$。步骤3中的极限说明 $u$ 满足 @eq:eql-discrete。所以 $u = u_*$，尤其最小值存在。每个子列都有一个进一步的子列具有这个极限，因此 $u_k \to u_*$。
:::

这收敛得有多快？在$u_*$附近，令$u_k = u_* + e$和$u_{k+1} = u_* + e'$，其中$e$和$e'$都很小。第3步中的一阶项为
$$ \int_U \frac{\nabla e' \cdot \nabla \varphi}{W} \, dx = \int_U \frac{(\nabla u_* \cdot \nabla e)(\nabla u_* \cdot \nabla \varphi)}{W^3} \, dx , \qquad W = \sqrt{1 + |\nabla u_*|^2} . $$
所以 $e' = Be$，其中 $B$ 关于内积 $\int \frac1W \nabla e \cdot \nabla \varphi \, dx$ 是对称且非负的。其范数至多为 $\frac{|\nabla u_*|^2}{W^2}$ 的最大值。若 $M$ 是 $u_*$ 的最大斜率，则每一步都把误差缩小一个因子
$$ \frac{M^2}{1 + M^2} $$ {#eq:eql-frozen-rate}
或者更快。对于平的薄膜来说，这很迅速。对于陡的薄膜来说，这则较慢。

::: algorithm alg:eql-newton (牛顿法用于求面积)
输入和输出如@alg:eql-frozen所示。

1. 设$u_0 \in V_g$为离散调和函数，且$k = 0$。
2. 求所有$\varphi \in V_0$的$\int_U D^2 G(\nabla u_k) \nabla d \cdot \nabla \varphi \, dx = \int_U \frac{1}{W_k} \nabla u_k \cdot \nabla \varphi \, dx$与$d \in V_0$。
3. 设 $s = 1$。当 $\mathcal{A}(u_k - s d) > \mathcal{A}(u_k)$时，将 $s$替换为 $\frac s2$。
4. 设 $u_{k+1} = u_k - sd$。若 $\max |sd| < \tau$ 成立，则停止。否则将 $k$ 加上 $1$，并回到第 2 步。
:::

线性问题的矩阵是正定的，因为$D^2 G$是。所以步骤2总是有解，而$-d$是一个面积减小的方向。在接近$u_*$时，采取步长$s = 1$，每一步误差都会被平方，直到一个常数因子。

两种方法仅在矩阵上有所不同。@alg:eql-frozen具有$\frac1W I$，而@alg:eql-newton具有
$$ D^2 G(p) = \frac{1}{W^3} \begin{pmatrix} 1 + p_2^2 & -p_1 p_2 \\ -p_1 p_2 & 1 + p_1^2 \end{pmatrix} . $$
在代码中，两者都将新函数写成$u - d$。

```go file=examples/N11/quasilinear/quasilinear.go region=linearize
// A Method gives the matrix of the linear problem for the slope s. The three
// numbers are the entries 11, 12 and 22.
type Method func(s [2]float64) [3]float64

// Frozen keeps the factor 1/W of the last step.
func Frozen(s [2]float64) [3]float64 {
    w := math.Sqrt(1 + s[0]*s[0] + s[1]*s[1])
    return [3]float64{1 / w, 0, 1 / w}
}

// Newton is the second derivative of the area.
func Newton(s [2]float64) [3]float64 {
    w := math.Sqrt(1 + s[0]*s[0] + s[1]*s[1])
    c := w * w * w
    return [3]float64{(1 + s[1]*s[1]) / c, -s[0] * s[1] / c, (1 + s[0]*s[0]) / c}
}

// Step replaces u by u - d, where d solves the linear problem with the matrix
// of the method at u, and the right side is the derivative of the area. If the
// area does not fall, it halves d. It returns the largest change.
func (m Mesh) Step(u []float64, method Method) float64 {
    k := newMatrix(m)
    b := m.Derivative(u)
    for n, t := range m.T {
        area, g := m.element(t)
        a := method(slope(u, t, g))
        for i := range t {
            for j := range t {
                k.e[n][i][j] = area * (a[0]*g[i][0]*g[j][0] + a[2]*g[i][1]*g[j][1] +
                    a[1]*(g[i][0]*g[j][1]+g[i][1]*g[j][0]))
            }
        }
    }
    d := k.solve(b)
    old, v := m.Area(u), make([]float64, len(u))
    for part := 1.0; ; part /= 2 {
        most := 0.0
        for i := range u {
            v[i] = u[i] - part*d[i]
            most = max(most, math.Abs(part*d[i]))
        }
        if m.Area(v) <= old*(1+1e-13) || part < 1e-6 {
            copy(u, v)
            return most
        }
    }
}
```

方法 `Derivative` 返回 @alg:eql-newton 第 2 步的右边部分。线性问题使用共轭梯度法求解。

## 舍克曲面

::: example ex:eql-rates (同一个薄膜的两轮迭代)
我们取单位圆盘，边界值取@ex:eql-scherk的边界值，并沿半径方向取$32$步。各步中的最大变化为：

| 步骤 | 牛顿法 | 冻结法 |
|--:|--:|--:|
| 1 | $3.2 \cdot 10^{-2}$ | $2.2 \cdot 10^{-2}$ |
| 2 | $1.8 \cdot 10^{-3}$ | $7.0 \cdot 10^{-3}$ |
| 3 | $1.9 \cdot 10^{-5}$ | $2.7 \cdot 10^{-3}$ |
| 4 | $4.9 \cdot 10^{-9}$ | $1.2 \cdot 10^{-3}$ |
| 5 | $4.5 \cdot 10^{-16}$ | $5.5 \cdot 10^{-4}$ |

牛顿法每一步都把正确数字的位数加倍。冻结迭代需要 $48$ 步才能达到 $10^{-12}$。最终的因子为 $0.650$。由 @eq:eql-frozen-rate 与 $M = \tan 1$ 相乘，结果至多为 $\sin^2 1 = 0.708$。两种方法最终都到达同一个函数。该函数到 @eq:eql-scherk 的距离为 $1.7 \cdot 10^{-4}$，这就是网格的误差。@fig:eql-iteration 在较粗的网格上展示了同样的比较，比较的是误差而不是变化量。
:::

::: figure fig:eql-iteration {fig=n11-eql-iteration width=0.9}
在半径为 $12$ 步的圆盘网格上，取舍克边界值时，经 $k$ 步后到离散薄膜的距离。牛顿法在四步后达到机器精度。冻结迭代沿一条直线下降。虚线的斜率由 @eq:eql-frozen-rate 给出。
:::

## 计算机寻找一个并不存在的薄膜

::: example ex:eql-no-film (临界高度上下方的环)
现在 $U$ 是圆环 $1 < |x| < 2$，内圈上的高度为 $h$。我们在沿半径方向 $64$ 步、沿圆周方向 $32$ 步的网格上使用牛顿法。*拉力* 是算出的薄膜作用在内环上的竖直力，除以 $2\pi$。对薄膜来说，它就是 @eq:eql-first-integral 中的数 $c$。*落差* 是内环上的高度与紧邻顶点上的高度之差。

| $h$ | 步数 | 落差 | 拉力 | $c$ |
|--:|--:|--:|--:|--:|
| $0.5$ | $4$ | $0.013$ | $0.636$ | $0.635$ |
| $1.0$ | $6$ | $0.045$ | $0.950$ | $0.950$ |
| $1.2$ | $7$ | $0.095$ | $0.993$ | $0.993$ |
| $1.3$ | $7$ | $0.152$ | $1.001$ | $1.000$ |
| $1.4$ | $8$ | $0.233$ | $1.004$ | 无 |
| $1.6$ | $9$ | $0.422$ | $1.006$ | 无 |

临界高度是 $1.317$。但程序在该高度之上并不会失败。由 @prop:eql-frozen 可知，面积在 $V_g$ 上的最小值总是存在。必须结合这些数值来理解。当 $h = 1$ 时，对应沿半径方向 $16$、$32$ 和 $64$ 步，最内层三角形中的斜率分别为 $2.41$、$2.68$ 和 $2.85$，并趋于稳定。当 $h = 1.6$ 时，斜率分别为 $9.1$、$15.4$ 和 $27.0$。它几乎与步数成正比地增长，所以落差不会变小。在更细的网格上，我们预计落差会缓慢地趋近 $h - \operatorname{arcosh} 2 = 0.283$。这时函数看起来像是临界薄膜在内环处带有一段竖直的肥皂膜。竖直部分以力 $1$ 拉动，拉力的数值列也说明了这一点：无论 $h$ 多大，拉力都保持在 $1$ 附近。
:::

这是一条普遍规律。有限维的离散问题可能有解，而方程却没有解。只有通过一串网格或先验估计才能判断。对于圆环，该估计为 @prop:eql-annulus。在一致凸区域上，@thm:eql-minimal-surface 表明真实薄膜的斜率保持在 $K$ 以下，数值必须趋于稳定。

::: check chk:eql-computing
1. 边界值是仿射函数的值。两个算法分别做什么？
2. 薄膜的最大斜率是 $10$。要多得到一位小数，可能需要多少步 @alg:eql-frozen？
3. 为什么$\mathcal{A}(u_k)$在@alg:eql-frozen中是程序的良好测试？
4. 对于哪些 $h$，在更细的网格上，@ex:eql-no-film 中的落差会趋于 $0$？
:::
