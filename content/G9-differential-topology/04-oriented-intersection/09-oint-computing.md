---
title: 计算
---

电脑用四舍五入的数求得的整数只是一个猜测。本节中的两个数都来自整数或分数的符号，因此答案是精确的。

## 有向交叉

从上方看两条互不相交的曲线$K$和$L$。在图中我们看到交叉点，每个交叉点处，一条曲线从另一条曲线上方穿过。交叉点的*符号*是下面的量的$z$分量的符号：
$$ (\text{direction of the upper curve}) \times (\text{direction of the lower curve}) . $$ {#eq:oint-crossing-sign}
正交叉是右手的：把上方曲线的箭头逆时针转过小于$\pi$的角度，就能得到下方曲线的方向。@fig:oint-crossings展示了两种符号。

::: figure fig:oint-crossings {fig=g9-oint-crossings width=1}
(a) 正交叉。(b) 负交叉。(c) 怀特海链环的示意图。在$K$和$L$之间有两个正交叉和两个负交叉。
:::

::: proposition prop:oint-crossings (从图中求环绕数) {lean="none: Mathlib has no degree of maps between manifolds"}
设$K$和$L$是$\mathbb{R}^3$中两条不相交的闭有向曲线。假设$-\mathbf{e}_3$是映射$\lambda$的正则值，该映射定义在@def:oint-linking-number上。那么$\operatorname{lk}(K, L)$等于$K$从上方越过$L$的各穿过的符号之和。如果$\mathbf{e}_3$是正则值，它也等于$L$从上方越过$K$的各穿过的符号之和。所以当两者都是正则值时，它等于$K$与$L$的所有穿过的符号之和的一半。
:::

::: proof
$\lambda(x, y) = -\mathbf{e}_3$恰好等价于$x$在一条竖直线上位于$y$的正上方。和在计算@eq:oint-gauss时一样，这个点的符号是下列量的符号：
$$ \det(-\mathbf{e}_3, -x', y') = \det(\mathbf{e}_3, x', y') = (x' \times y')_z . $$
这里$K$是上曲线，因此这是交叉的符号。在$\mathbf{e}_3$上方的一点处，曲线$L$是上曲线，符号为$\det(\mathbf{e}_3, -x', y') = \det(\mathbf{e}_3, y', x') = (y' \times x')_z$的符号。这又是交叉的符号。次数是每个正则值的所有原像的个数之和。
:::

$K$与$K$的交叉点不计。带竖直切线、顶点落在边上或三条曲线交于一点的图，交叉点不明确。对多边形，我们像@alg:mint-ray-parity那样避免这种情况：方向$\mathbf{w} = (\varepsilon, \varepsilon^2, -1)$对所有小的$\varepsilon > 0$都适用，且只需考虑符号。

设$ab$是$K$的一条边，$cd$是$L$的一条边。对于$x \in ab$和$y \in cd$，差$y - x$构成一个平行四边形，其顶点为
$$ \mathbf{p}_0 = c - a , \quad \mathbf{p}_1 = c - b , \quad \mathbf{p}_2 = d - b , \quad \mathbf{p}_3 = d - a , $$ {#eq:oint-parallelogram}
依照$ab \times cd$的方向顺序。$\lambda$的度数是从小于$\mathbf{0}$出发、沿$\mathbf{w}$方向的射线所经过的这些平行四边形的个数，带符号。

::: algorithm alg:oint-linking (两个多边形的链接数)
输入：在$\mathbb{R}^3$中顶点为整数的不相交闭多边形$K$和$L$。

1. 对$K$的每条边$ab$和$L$的每条边$cd$，计算$\mathbf{p}_0, \dots, \mathbf{p}_3$以及$\det(\mathbf{p}_0, \mathbf{p}_1, \mathbf{p}_2)$的符号$\sigma$。
2. 计算$\mathbf{w} \cdot (\mathbf{p}_i \times \mathbf{p}_{i+1})$在$i = 0, 1, 2, 3$中的符号，使用$\mathbf{p}_4 = \mathbf{p}_0$。对于$\mathbf{n} = (n_1, n_2, n_3)$，$\mathbf{w} \cdot \mathbf{n}$的符号是列表$-n_3, n_1, n_2$中第一个不是$0$的数的符号。
3. 如果四个符号都是$\sigma$和$\sigma \neq 0$，则将$\sigma$加到和中。

和是$\operatorname{lk}(K, L)$。
:::

*为什么正确。* 设$\sigma \neq 0$。则平行四边形位于一个不含$\mathbf{0}$的平面内。因此没有$\mathbf{p}_i \times \mathbf{p}_{i+1}$等于$\mathbf{0}$，第2步中的符号对所有小$\varepsilon > 0$都是同一个符号。平行四边形上的锥由所有满足以下条件的$\mathbf{v}$组成：四个数$\mathbf{v} \cdot (\mathbf{p}_i \times \mathbf{p}_{i+1})$的符号为$\sigma$，或为$0$。因此第3步找出射线遇到的平行四边形，且射线穿过它们内部。若$\sigma = 0$，则该平面经过$\mathbf{0}$，或边$ab$与$cd$平行。这时平行四边形位于一个过$\mathbf{0}$的平面内，而对小的$\varepsilon$，$\mathbf{w}$不在这个平面内。多边形有角，但我们可以在小邻域内把角磨圆。这既不改变链接数，也不改变与射线的交叉。平行四边形的方向与$\lambda$的方向一致，因为$\det(\mathbf{p}_0, \mathbf{p}_1, \mathbf{p}_2) = \det(\mathbf{p}_0, a - b, d - c)$等于$\det(r, \partial_s r, \partial_t r)$。

```go file=examples/G9/index/linking.go region=linking
// down returns the sign of the product w.(p x q) for the direction
// w = (e, e*e, -1), for all small e > 0.
func down(p, q Vec) int {
    n := p.cross(q)
    switch {
    case n[2] != 0:
        return -sign(n[2])
    case n[0] != 0:
        return sign(n[0])
    }
    return sign(n[1])
}

// crossing returns the sign with which the segment ab passes over the
// segment cd, seen from above, and 0 if it does not pass over it.
func crossing(a, b, c, d Vec) int {
    p := [4]Vec{c.sub(a), c.sub(b), d.sub(b), d.sub(a)}
    s := sign(p[0].cross(p[1]).dot(p[2]))
    for i := range p {
        if down(p[i], p[(i+1)%4]) != s {
            return 0
        }
    }
    return s
}

// Linking returns the linking number of two disjoint closed polygons.
func Linking(k, l Polygon) (int, error) {
    if err := check(k, l); err != nil {
        return 0, err
    }
    sum := 0
    for i, a := range k {
        for j, c := range l {
            sum += crossing(a, k[(i+1)%len(k)], c, l[(j+1)%len(l)])
        }
    }
    return sum, nil
}
```

函数`check`检验多边形是否不相交，并检验坐标是否不超过$2^{19}$。于是差值不超过$2^{20}$，行列式不超过$6 \cdot 2^{60} < 2^{63}$，因此64位整数足够。用时与两多边形边数的乘积成正比。在环面上取两条平行曲线，一条沿长方向绕一圈，另一条沿短方向绕$n$圈，形如右旋螺纹。程序对$n = 1, \dots, 10$求出链接数$n$；若其中一条曲线反向，则得到$-n$。

::: example ex:oint-whitehead (怀特黑德链环)
在@fig:oint-crossings(c)中，我们沿$L$走。它先从$K$下方穿过，再从$K$上方、从$K$上方和从$K$下方穿过，符号如图中所示。与$K$的两个交叉在上方，符号分别为$+1$和$-1$；与$L$的两个交叉也在上方，符号相同。所以$\operatorname{lk}(K, L) = 0$。对此位置的多边形，程序也给出$0$。但这两条曲线无法拉开。链接数看不出这一点，要证明需用比次数更精细的不变量。这里不给出。
:::

*积分法。* 用@eq:oint-gauss中的梯形法作第二次检验，用四舍五入的数。对@ex:oint-hopf-link的霍普夫链，得：

| 每条曲线上的点数 | 8 | 16 | 32 | 64 |
| --- | --- | --- | --- | --- |
| 数值 | $-1.016089793938$ | $-1.000061891856$ | $-1.000000000938$ | $-1.000000000000$ |

## 多项式域的指数

设$V = (P, Q)$是系数为整数的平面向量场，$R$是顶点为有理数的矩形。若$V$在$\partial R$上无零点，则由@lem:oint-direction，$V$沿$\partial R$的绕数是$R$中零点的指数之和。对绕一个零点的小$R$，绕数就是这个零点的指数。

为计算绕圈次数，观察曲线$V(\partial R)$怎样穿过正$x$轴，那里$P > 0$且$Q = 0$。若$Q$由负变正，则向上穿过，记$+1$；反向穿过记$-1$。于是把$\partial R$分成若干段，使每段上$P$或$Q$恒正或恒负。然后
$$ 2 \cdot (\text{winding number}) = \sum_{\text{segments with } P > 0} \bigl( \operatorname{sign} Q(\text{end}) - \operatorname{sign} Q(\text{start}) \bigr) . $$ {#eq:oint-half-turns}
在一串满足$P > 0$的线段上，求和可以首尾相消。在这串线段的两端，$Q$都不是$0$，因为那里相邻的线段上$Q$只有一种符号。

*多项式何时在一段上保持同号？* 把它写成参数$t \in [0, 1]$的形式$\sum_i b_i \binom{n}{i} t^i (1 - t)^{n-i}$。若所有系数$b_i$都为正，则多项式为正。de Casteljau 算法只用加法和除以$2$，求出两半段的系数。不断对分时，系数趋近于小段上的值。所以若$V \neq \mathbf{0}$在$\partial R$上成立，搜索就结束。

::: algorithm alg:oint-planar-index (多项式域的绕数)
输入：系数为整数的多项式$P$和$Q$，以及顶点为有理数的矩形。

1. 对每条边，按逆时针方向，计算该边上的$b_i$的$P$和$Q$的系数，以分数形式表示。
2. 若$P$的所有$b_i$都为正，返回$\operatorname{sign} Q(1) - \operatorname{sign} Q(0)$。若都为负，或$Q$的所有$b_i$同号，返回$0$。
3. 在其他情况下，将线段二等分，对每一段应用步骤2，然后将结果相加。经过过多步后，报告$V$在边界或附近有零点。

输出：四条边上的和的一半。
:::

```go file=examples/G9/index/planar.go region=planar
// Winding returns the winding number of the field (p, q) along the boundary
// of the box, counterclockwise. If the field has finitely many zeros in the
// box and none on its boundary, this is the sum of their indices.
func Winding(p, q Poly, b Box) (int, error) {
    corners := [5][2]*big.Rat{{b.X0, b.Y0}, {b.X1, b.Y0}, {b.X1, b.Y1}, {b.X0, b.Y1}, {b.X0, b.Y0}}
    sum := 0
    for i := 0; i < 4; i++ {
        n := max(p.degree(), q.degree())
        s, err := halfTurns(p.side(corners[i], corners[i+1], n), q.side(corners[i], corners[i+1], n), 0)
        if err != nil {
            return 0, err
        }
        sum += s
    }
    return sum / 2, nil
}

// halfTurns adds the changes of the sign of q over the parts of a segment on
// which p is positive. The arguments are Bernstein coefficients.
func halfTurns(p, q []*big.Rat, depth int) (int, error) {
    if s := oneSign(p); s > 0 {
        return q[len(q)-1].Sign() - q[0].Sign(), nil
    } else if s < 0 || oneSign(q) != 0 {
        return 0, nil
    }
    if depth == MaxDepth {
        return 0, ErrZero
    }
    p0, p1 := halves(p)
    q0, q1 := halves(q)
    s0, err := halfTurns(p0, q0, depth+1)
    if err != nil {
        return 0, err
    }
    s1, err := halfTurns(p1, q1, depth+1)
    return s0 + s1, err
}

// oneSign returns 1 or -1 if all coefficients have this sign, and else 0.
func oneSign(c []*big.Rat) int {
    s := c[0].Sign()
    for _, x := range c {
        if x.Sign() != s {
            return 0
        }
    }
    return s
}

// halves is the algorithm of de Casteljau for the parameter 1/2.
func halves(c []*big.Rat) (left, right []*big.Rat) {
    n := len(c)
    row := append([]*big.Rat{}, c...)
    left, right = make([]*big.Rat, n), make([]*big.Rat, n)
    half := big.NewRat(1, 2)
    for k := 0; k < n; k++ {
        left[k], right[n-1-k] = row[0], row[n-1-k]
        for i := 0; i < n-1-k; i++ {
            m := new(big.Rat).Add(row[i], row[i+1])
            row[i] = m.Mul(m, half)
        }
    }
    return left, right
}
```

对满足$k \leq 5$的$z^k$和$\bar{z}^k$，该检验在不对称的矩形上求出@ex:oint-powers的指数；它还求出$(x^2, y)$的指数$0$。

::: example ex:oint-cubic (九个零)
这个域$(x^3 - x, \, y^3 - y)$有九个零点$(x, y)$，带有$x, y \in \{-1, 0, 1\}$。导数是对角矩阵，其元素为$3x^2 - 1$和$3y^2 - 1$。因此，在中心及四个角落处索引为$1$，在其余四个点处索引为$-1$。程序从小方块中也找出相同的九个数值，它们的和为$1$。在方块边界$[-2, 2]^2$上，场方向向外，程序在此处也得到绕数$1$。
:::

::: check chk:oint-computing
1. 将@fig:oint-crossings(a)中的两条曲线的方向都反转。新的符号是什么？如果只反转一个方向，或者从下方观察交叉点呢？
2. 为什么两条闭合曲线在图中的交叉次数是偶数？
3. 在@alg:oint-planar-index的第2步中，某线段上$P$和$Q$都为正。这一步给出什么贡献？为什么它是正确的？
:::
