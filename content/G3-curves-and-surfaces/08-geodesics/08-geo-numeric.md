---
title: 用计算机求测地线
---

除最简单的曲面外，测地线方程都没有闭式解。计算机逐步求解这些方程，用同样的方法沿平行移动运送向量。更难的问题是求连接两个给定点的测地线。我们用射击法求解：不断改变初始速度，直到测地线击中目标点。

## 积分这些方程

以状态$\mathbf{y} = (u, v, u', v') \in \mathbb{R}^4$表示时，方程组@eq:geo-equations是$\mathbf{y}' = \mathbf{f}(\mathbf{y})$，其中
$$ \mathbf{f}(u, v, u', v') = \Big( u', \ v', \ -\sum_{i, j} \Gamma^1_{ij}\,(x^i)'(x^j)', \ -\sum_{i, j} \Gamma^2_{ij}\,(x^i)'(x^j)' \Big) . $$ {#eq:geo-first-order}
求和项覆盖$i, j = 1, 2$，因此混合符号在@eq:geo-equations中出现两次，如$2\Gamma^k_{12}$所示。程序需要将克里斯托费尔符号表示为$(u, v)$的函数。对于旋转曲面，它们来自@eq:geo-revolution-symbols。对于一般坐标系，它们来自度量张量，通过第7章中@alg:egr-christoffel的差值得到。

```go file=examples/G3/geodesic/geodesic.go region=equations
// Rate is the right side of the geodesic equations written as a system of order one: the second derivative of
// the k-th coordinate is -Gamma^k_ij d^i d^j, summed over i and j, where d = (u', v') is the velocity.
func Rate(g Symbols, y State) State {
    gam := g(y[0], y[1])
    d := [2]float64{y[2], y[3]}
    var acc [2]float64
    for k := 0; k < 2; k++ {
        for i := 0; i < 2; i++ {
            for j := 0; j < 2; j++ {
                acc[k] -= gam[k][i][j] * d[i] * d[j]
            }
        }
    }
    return State{y[2], y[3], acc[0], acc[1]}
}
```

我们用经典的龙格-库塔法求解$\mathbf{y}' = \mathbf{f}(\mathbf{y})$，见@sec:scv-numeric。步长为$h$时，误差的阶为$h^4$。程序中，`Integrate`对任意$\mathbf{f}$执行@alg:geo-integrate的步骤，`Geodesic`把它用于`Rate`。

::: algorithm alg:geo-integrate (用龙格-库塔方法求测地线)
输入：符号、初始状态$\mathbf{y}_0 = (u_0, v_0, u_0', v_0')$、时间$T$和步数$n$。

1. 令$h = T/n$。
2. 对于$i = 0, 1, \dots, n - 1$，计算$\mathbf{k}_1 = \mathbf{f}(\mathbf{y}_i)$、$\mathbf{k}_2 = \mathbf{f}(\mathbf{y}_i + h\mathbf{k}_1/2)$、$\mathbf{k}_3 = \mathbf{f}(\mathbf{y}_i + h\mathbf{k}_2/2)$和$\mathbf{k}_4 = \mathbf{f}(\mathbf{y}_i + h\mathbf{k}_3)$，并设$\mathbf{y}_{i+1} = \mathbf{y}_i + h(\mathbf{k}_1 + 2\mathbf{k}_2 + 2\mathbf{k}_3 + \mathbf{k}_4)/6$。
3. 返回 $\mathbf{y}_0, \dots, \mathbf{y}_n$。
:::

::: lean alg:geo-integrate
:::

测试用已知答案检验程序。在单位球面上，由@prop:geo-sphere，从$(u, v) = (0, 0)$出发、单位初速度为$(\cos 0.7, \sin 0.7)$的测地线是大圆。在$0 \le t \le 2.5$上取$2500$步，空间中的最大误差为$2.9 \times 10^{-14}$。在$A = 2$和$R = 0.8$的环面上，由@thm:geo-clairaut，三条测地线的克莱罗常数在时间$40$内保持恒定，误差约$10^{-14}$。用由度量差分算出的符号时，经过时间$5$，测地线偏离使用精确符号的测地线$9.3 \times 10^{-7}$。

## 射击法

为了求出从$\mathbf{p} = \mathbf{x}(p_1, p_2)$到$\mathbf{q} = \mathbf{x}(q_1, q_2)$的测地线，设$\mathbf{e}(\mathbf{w})$为测地线在$1$时刻的图中点，该测地线从$\mathbf{p}$出发，初速度为$\mathbf{w} = (u_0', v_0')$。我们通过牛顿法求解两个未知数的两个方程$\mathbf{F}(\mathbf{w}) = \mathbf{e}(\mathbf{w}) - (q_1, q_2) = \mathbf{0}$。当$\mathbf{q}$接近$\mathbf{p}$时，猜测值$\mathbf{w} = (q_1 - p_1, q_2 - p_2)$是良好的，因为$\exp_{\mathbf{p}}$在$\mathbf{0}$附近由@thm:geo-exp-diffeo可近似为单位元。

::: algorithm alg:geo-shooting (用射击法求两点间的测地线)
符号、图表中的点$(p_1, p_2)$和$(q_1, q_2)$、初始猜测值$\mathbf{w}$、步数$n$、差值步骤$\delta$、容差以及最大迭代次数。

1. 用@alg:geo-integrate计算$\mathbf{F}(\mathbf{w})$，从状态$(p_1, p_2, w_1, w_2)$到时间$1$。
2. 若$\lVert \mathbf{F}(\mathbf{w}) \rVert$低于容差，或迭代次数用尽，则返回$\mathbf{w}$和$\lVert \mathbf{F}(\mathbf{w}) \rVert$。
3. 对于$j = 1, 2$，将矩阵$J$的$\mathbf{F}'(\mathbf{w})$的$j$列形成为$(\mathbf{F}(\mathbf{w} + \delta\mathbf{e}_j) - \mathbf{F}(\mathbf{w} - \delta\mathbf{e}_j))/(2\delta)$。
4. 将$\mathbf{w}$替换为$\mathbf{w} - J^{-1}\mathbf{F}(\mathbf{w})$，然后回到步骤1。
:::

::: lean alg:geo-shooting
:::

程序中的函数`Shoot`执行这些步骤。测试在$A = 2$和$R = 0.8$的环面上用$400$步和步长$\delta = 10^{-6}$，在测地线上从$\mathbf{p} = \mathbf{x}(0, 0.3)$射向$\mathbf{q} = \mathbf{x}(1.5, 2.0)$。猜测值$\mathbf{w} = (1.5, 1.7)$很差，第一次牛顿步冲到了$(0.0147, 14.32)$，但七步后停在$\mathbf{w} = (0.687829470, 3.442596155)$，测地线在图中偏离$\mathbf{q}$的距离为$6.7 \times 10^{-15}$。其长度等于速度$\sqrt{E u_0'^2 + G v_0'^2} = 3.346648$。@fig:geo-shooting展示了各次尝试和偏离情况。最后几步中，正确数字的位数每步约翻倍，正如牛顿法在单根附近的保证。

::: figure fig:geo-shooting {fig=g3-geo-shooting width=1.0}
在$A = 2$和$R = 0.8$的环面上用射击法从$\mathbf{p} = \mathbf{x}(0, 0.3)$到$\mathbf{q} = \mathbf{x}(1.5, 2.0)$的测地线。 (a) 在$[0, 1]$上，牛顿法尝试的各初速度对应的测地线，从图中的猜测值$\mathbf{w} = \mathbf{q} - \mathbf{p}$出发。最后一条击中$\mathbf{q}$。(b) 图中偏离量对牛顿迭代步数的关系，偏离量采用$10$的量级的标度。计算机检验了该方法收敛到 Go 程序的解，相差不超过$10^{-8}$，偏离量小于$10^{-12}$。
:::

射击法找到的是测地线，而不是最短的测地线。环面上的点之间有无穷多条测地线，它们以不同方式绕管或绕轴，猜测值决定了牛顿法找到哪一条。如果猜测值很差，方法可能完全不收敛（@exr:geo-shooting-compute）。

## 平行移动

沿给定曲线$(u(t), v(t))$的平行场，其方程组@eq:geo-transport-system关于$(a, b)$是线性的，同样的龙格-库塔法可以求解。我们把时间并入状态，这样`Integrate`可以直接使用，无需改动。程序中的函数`Transport`完成这项工作。

::: algorithm alg:geo-transport (沿曲线的平行移动)
输入：符号；曲线$c(t) = (u(t), v(t))$及其导数；切向量在基$(a_0, b_0)$下的分量$\mathbf{x}_u$，在$c(0)$处的值$\mathbf{x}_v$；时间$T$；步数$n$。

1. 设$\mathbf{f}(t, 0, a, b) = (1, 0, r_1, r_2)$，其中$r_k = -\sum_{i, j} \Gamma^k_{ij}(c(t))\,c_i'(t)\,w_j$，且$w = (a, b)$。
2. 用@alg:geo-integrate从$(0, 0, a_0, b_0)$出发求解$\mathbf{y}' = \mathbf{f}(\mathbf{y})$，时间为$T$，步数为$n$。
3. 取出$\mathbf{y}_n$的最后两个部分。
:::

::: lean alg:geo-transport
:::

测试把单位向量$\mathbf{x}_u/\lVert \mathbf{x}_u \rVert$沿单位球面的纬线圈搬运一周，取$4000$步，并与@eq:geo-latitude-rotation比较。当$v_0 = 0.3$、取$\pi/6$，以及$1.2$时，误差至多为$2.2 \times 10^{-13}$；当取$v_0 = \pi/6$时，向量回来时变成反向量。

第9章的方法通过$\mathbf{w}' = -\langle \mathbf{w}, \mathbf{N}' \rangle\,\mathbf{N}$在空间中平移向量，不使用克氏符号。一个检验比较了这两种方法。两者都让$\mathbf{x}_u/\lVert \mathbf{x}_u \rVert$沿环面坐标图中以$(0.4, 0.7)$为圆心、半径为$0.5$的圆转一圈。它们把它转过相同的角度$0.582128125$，达到$3.8 \times 10^{-12}$。第9章的局部高斯-博内定理解释了这一角度：它是$K$在这条曲线所围区域上的积分。

::: check chk:geo-numeric
1. @alg:geo-integrate的一步需要多少次符号求值？@alg:geo-shooting的一次迭代需要多少次符号求值（每条测地线$n$步）？
2. 为什么计算出的测地线的速度$\sqrt{E u'^2 + 2F u'v' + G v'^2}$是对程序很好的检验？
3. 从$\mathbf{p}$射向$\mathbf{q} = \mathbf{p}$，采用猜测$\mathbf{w} = \mathbf{0}$：牛顿法返回什么结果，它对应哪条测地线？
:::
