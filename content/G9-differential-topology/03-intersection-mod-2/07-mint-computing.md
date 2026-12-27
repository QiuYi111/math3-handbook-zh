---
title: 精确计数
---

计算机把曲面存为一张三角形表。给定一个点，它在内部吗？与一条射线的相交次数的奇偶性可以回答这一点，但射线穿过边或顶点会使计数失效。本节使计数精确，并说明如何不用搜索就能避开这些坏射线。

## 一个点和一个网格

*网格*是$\mathbb{R}^3$中的一个有限三角形表，每个三角形的三个顶点不共线。若每条边属于偶数个三角形，它称为*闭的*。只有两端点相同的两条边才算同一条边。三角形之间可以相交。设$\mathbf{y}$是不在任何三角形上的点。若射线$\mathbf{y} + s\mathbf{v}$、$s > 0$不与任何边相交，则称方向$\mathbf{v}$对$\mathbf{y}$是*好的*。坏方向位于有限多个过$\mathbf{0}$的平面上。

::: proposition prop:mint-mesh (好射线结果一致) {lean="none: Mathlib has no triangle meshes"}
$\mathbf{y}$不在任何闭合网格的三角形上。

1. 从$\mathbf{y}$沿良方向发出的射线所穿过的三角形个数，对所有良方向都有相同的奇偶性。
2. 设网格来自紧曲面$X$的一个连续映射$f \colon X \to \mathbb{R}^3$，该曲面无边界且具有光滑三角剖分，并且$f$在每个三角形上都是仿射的（三角形属于$X$）。那么这个奇偶性是$W_2(f, \mathbf{y})$。
:::

::: proof
1. 设$\mathbf{v}_0$和$\mathbf{v}_1$为良方向。对于方向$\mathbf{w}$，设$E_i$为经过$\mathbf{y}$且具有方向$\mathbf{v}_i$和$\mathbf{w}$的平面，对$i = 0, 1$成立。几乎每一个$\mathbf{w}$都是良方向，并具有第二个性质：$E_i$不包含网格的任何顶点，除了位于直线$\mathbf{y} + \mathbb{R}\mathbf{v}_i$上的顶点。这些顶点位于$\mathbf{y}$之后，因为$\mathbf{v}_i$是良方向。将射线在$E_i$中从$\mathbf{v}_i$转向$\mathbf{w}$，转过的角度小于$\pi$。该射线不经过任何顶点。它仅在单个时刻与边相交，而在这些时刻，该边穿过平面$E_i$。

考虑这样一个时刻，以及一条边位于射线上的三角形$T$。若$T$的平面不含$\mathbf{y}$，则$T \cap E_i$是从该边出发、离开射线并向一侧延伸的线段。于是$T$在时刻的一侧被遇到，在另一侧不被遇到，且它有一条边在射线上。若$T$的平面含$\mathbf{y}$，则$T \cap E_i$在射线上，并连接$T$的两条边，而时刻前后的射线都不经过$T$。因此，模$2$，变化量等于这样的边与三角形的配对数：边在射线上，且三角形含有这条边。这个数是偶数，因为网格是闭的。

2. 设$\mathbf{v}$为良的。沿射线看，$f$在每一点附近是仿射的，且与射线横截，因为没有任何三角形其平面包含这条射线而被遇到。因此@def:mint-winding-number的方向$u$在$u^{-1}(\mathbf{v})$附近是光滑且正则的，而点的个数等于被遇到的三角形的个数。
:::

奇偶性为$1$的集合是闭合网格的*内部*。@fig:mint-ray展示了平面多边形的良射线与不良射线。

::: figure fig:mint-ray {fig=g9-mint-ray width=0.8}
一个多边形和它内部的点$\mathbf{y}$。良射线与三条边相交。水平射线经过两个顶点；对它碰到的闭合边计数会得到错误的奇偶性。虚线射线是水平射线转过一个小角后得到的。
:::

怎样找一个良方向？取$\mathbf{v}(\varepsilon) = (1, \varepsilon, \varepsilon^2)$。端点为$\mathbf{y} + \mathbf{a}$和$\mathbf{y} + \mathbf{b}$的边只有在$\det(\mathbf{a}, \mathbf{b}, \mathbf{v}(\varepsilon)) = 0$时才能干扰射线。利用$\mathbf{n} = \mathbf{a} \times \mathbf{b}$，这个行列式为
$$ \det(\mathbf{a}, \mathbf{b}, \mathbf{v}(\varepsilon)) = n_0 + n_1\varepsilon + n_2\varepsilon^2 . $$ {#eq:mint-push}
若$\mathbf{n} \neq \mathbf{0}$，则对所有小的$\varepsilon > 0$，它不为$0$，且其符号是第一个不为$0$的$n_i$的符号。若$\mathbf{n} = \mathbf{0}$，则该边在过$\mathbf{y}$的直线上；对小的$\varepsilon > 0$，射线不在这条直线上。因此对所有小的$\varepsilon > 0$，$\mathbf{v}(\varepsilon)$都是良的，且永不需要$\varepsilon$的某个值。

::: algorithm alg:mint-ray-parity (这点在内部吗？)
输入：一个闭合网格和一个点$\mathbf{y}$，所有坐标都是整数。

1. 对每个三角形，把$\mathbf{y}$移到$\mathbf{0}$。设$\mathbf{a}, \mathbf{b}, \mathbf{c}$为顶点。若$\mathbf{0}$在三角形内，则停止：该点在网格上。
2. 设$d$为$\det(\mathbf{a}, \mathbf{b}, \mathbf{c})$的符号。若$d = 0$，则三角形未被交叉。
3. 计算@eq:mint-push对$(\mathbf{a}, \mathbf{b})$、$(\mathbf{b}, \mathbf{c})$和$(\mathbf{c}, \mathbf{a})$的符号。当且仅当这三个符号都等于$d$时，三角形被射线穿过。
4. 当且仅当被穿过的三角形个数为奇数时，该点在内部。
:::

第三步是克莱姆法则。若$d \neq 0$且$\mathbf{v} = \alpha\mathbf{a} + \beta\mathbf{b} + \gamma\mathbf{c}$，则$\det(\mathbf{a}, \mathbf{b}, \mathbf{v}) = \gamma\det(\mathbf{a}, \mathbf{b}, \mathbf{c})$，依此类推；当且仅当$\alpha, \beta, \gamma > 0$时，射线与三角形相交。耗时与三角形个数成线性关系。坐标不超过$2^{19}$时，差值至多为$2^{20}$，行列式至多为$6 \cdot 2^{60} < 2^{63}$，所以64位整数足够，不会产生舍入。整数运算无需舍入。

```go file=examples/G9/intersection/mesh.go region=ray
// side returns the sign of det(a, b, v) for the direction v = (1, e, e*e),
// for all small e > 0. With n = a x b the determinant is n0 + n1 e + n2 e e,
// so the first coordinate of n that is not 0 decides.
func side(a, b Vec) int {
    for _, x := range a.cross(b) {
        if x != 0 {
            return sign(x)
        }
    }
    return 0
}

// crossed reports whether the ray from the origin in the direction
// (1, e, e*e) crosses the triangle abc, for all small e > 0.
func crossed(a, b, c Vec) bool {
    d := sign(a.cross(b).dot(c))
    return d != 0 && side(a, b) == d && side(b, c) == d && side(c, a) == d
}

// Inside returns the number modulo 2 of the triangles that the ray from y
// crosses. For a closed mesh this is the winding number modulo 2 at y.
func (m Mesh) Inside(y Vec) (bool, error) {
    odd := false
    for _, t := range m {
        if !(y.fits() && t[0].fits() && t[1].fits() && t[2].fits()) {
            return false, ErrSize
        }
        a, b, c := t[0].sub(y), t[1].sub(y), t[2].sub(y)
        if onTriangle(a, b, c) {
            return false, ErrOnMesh
        }
        if crossed(a, b, c) {
            odd = !odd
        }
    }
    return odd, nil
}
```

该测试将程序与立方体以及由八个立方体构成的正方形环（即环面）在$1000$个点上的精确解进行比较。坐标为小整数，因此许多方向为$(1, 0, 0)$的射线会经过棱边或顶点。

## 环面上的两个闭路

同样的推移决定了两个闭合多边形在$T^2 = \mathbb{R}^2/\mathbb{Z}^2$上的相交情况。

::: algorithm alg:mint-torus-parity (环面上的相交点)
在环面上给定两个闭合多边形$P$和$Q$，它们由平面上的顶点给出，其中最后一个顶点等于第一个顶点加上类$(a, b)$或$(c, d)$。

1. 对$P$的每条边和$Q$的每条边，列出使两者能够相交的$\mathbb{Z}^2$中的平移。
2. 将$Q$的边平移$(\varepsilon, \varepsilon^2)$。若每条边的两端位于另一条边所在直线的两侧，就计一次相交，前提是对所有小的$\varepsilon > 0$都是如此。
3. 计数的奇偶性与$I_2(P, Q)$相同。
:::

对小的$\varepsilon > 0$，推移后一个多边形的顶点都不落在另一个多边形上，所以所有相交都是横截的。通过新的参数化，多边形成为光滑映射：参数化在每个顶点处减速到停止；推移是一个同伦。因此，该计数的奇偶性与@eq:mint-two-maps相同；由@prop:mint-torus-loops可知，它模$2$等于$ad - bc$。

```go file=examples/G9/intersection/torus.go region=torus
// turn returns the sign of det(d, w + k t) for t = (e, e*e) and all small
// e > 0. The determinant is d0 w1 - d1 w0 - k d1 e + k d0 e e.
func turn(d, w Point, k int64) int {
    for _, x := range []int64{d[0]*w[1] - d[1]*w[0], -k * d[1], k * d[0]} {
        if x != 0 {
            return sign(x)
        }
    }
    return 0
}

// meet reports whether the segment pq crosses the segment rs, moved by
// (e, e*e), for all small e > 0.
func meet(p, q, r, s Point) bool {
    d, f := minus(q, p), minus(s, r)
    return turn(d, minus(r, p), 1) != turn(d, minus(s, p), 1) &&
        turn(f, minus(p, r), -1) != turn(f, minus(q, r), -1)
}
```

测试计算@ex:mint-torus的四类直线闭路的相交次数，得到表中的数值$1, 1, 1, 1, 2, 1$。对$200$对随机闭合多边形，相交次数更大，每次的奇偶性都与$ad - bc$相同，正如@prop:mint-torus-loops所说。

::: check chk:mint-computing
1. 对于没有顶面的立方体，@alg:mint-ray-parity给出什么答案？
2. 两个相等的立方体在同一网格列表中。哪些点在内部？
3. 计算@eq:mint-push对$\mathbf{a} = (1, 0, 0)$和$\mathbf{b} = (2, 0, 1)$的符号。
:::
