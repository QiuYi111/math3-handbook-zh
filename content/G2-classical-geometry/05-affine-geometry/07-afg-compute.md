---
title: 电脑实现仿射映射
---

包 examples/G2/affine 用有理坐标的点来计算平面中的点，分数采用 Go 的`math/big`中的精确分数，因此判断一个点是否在一条直线上时不会出现舍入误差。这些程序基于向量叉积。
$$ (B - A) \times (C - A) = (b_1 - a_1)(c_2 - a_2) - (b_2 - a_2)(c_1 - a_1) . $$
它是三角形$ABC$有向面积的两倍。当$A$、$B$、$C$逆时针排列时为正，当它们共线时为零。

## 重心坐标

设 $X - A = \lambda_1 (B - A) + \lambda_2 (C - A)$。将两边与 $C - A$取叉积，将 $B - A$与两边取叉积，得 $\lambda_1$和 $\lambda_2$，因为 $v \times v = 0$。这就是克莱姆法则。

::: algorithm alg:afg-barycentric (重心坐标)
1. $d \gets (B - A) \times (C - A)$；若 $d = 0$，停止：这些点共线
2. $\lambda_1 \gets (X - A) \times (C - A) / d$
3. $\lambda_2 \gets (B - A) \times (X - A) / d$
4. 返回 $(1 - \lambda_1 - \lambda_2, \ \lambda_1, \ \lambda_2)$
:::

```go file=examples/G2/affine/affine.go region=barycentric
// Barycentric returns the barycentric coordinates of x with respect to the
// triangle abc. It fails when a, b and c are collinear.
func Barycentric(x, a, b, c Point) ([3]*big.Rat, error) {
    d := cross(a, b, c)
    if d.Sign() == 0 {
        return [3]*big.Rat{}, errors.New("the three points are collinear")
    }
    l1 := new(big.Rat).Quo(cross(a, x, c), d)
    l2 := new(big.Rat).Quo(cross(a, b, x), d)
    l0 := sub(sub(big.NewRat(1, 1), l1), l2)
    return [3]*big.Rat{l0, l1, l2}, nil
}
```

这里 `cross(a, b, c)` 是 $(B - A) \times (C - A)$。根据 @thm:afg-maps-basis，该包的函数 `AffineMap` 用 $X$ 的重心坐标来组合三个图像点，并在 @ex:afg-map-triangle 上对它进行检验。

## 平面中的凸包

平面中有限个点的凸包是一个凸多边形。[Andrew 的单调链]{.idx}将点从左到右排序，下边界和上边界各用一趟遍历构建 [@andrew1979]。逆时针边界在每个顶点处向左转，因此当路径右转或不转时，程序就删除路径的最后一个点。

::: algorithm alg:afg-hull (用单调链求凸包)
1. 按$x$排序点，对于$x$相等的点，按$y$排序。
2. 按此顺序对每个点$Q$：当路径末端有两个点$U$、$V$，且满足$(V - U) \times (Q - U) \le 0$时，删除$V$；然后把$Q$加入路径。所得路径就是下边界
3. 以点的逆序重复步骤2，得到上边界
4. 返回下边界去掉最后一个点后的部分，再接上边界去掉最后一个点后的部分
:::

```go file=examples/G2/affine/affine.go region=hull
// Hull returns the vertices of the convex hull of the points, counterclockwise
// from the point with the least x (and then the least y). A point inside an
// edge of the hull is not a vertex.
func Hull(pts []Point) []Point {
    p := slices.Clone(pts)
    slices.SortFunc(p, func(a, b Point) int {
        if c := a.X.Cmp(b.X); c != 0 {
            return c
        }
        return a.Y.Cmp(b.Y)
    })
    if len(p) < 3 {
        return p
    }
    lower := chain(p)
    slices.Reverse(p)
    upper := chain(p)
    return append(lower[:len(lower)-1], upper[:len(upper)-1]...)
}

// chain walks through the points in order and keeps a path that turns left
// at each of its inner vertices.
func chain(p []Point) []Point {
    var h []Point
    for _, q := range p {
        for len(h) >= 2 && cross(h[len(h)-2], h[len(h)-1], q).Sign() <= 0 {
            h = h[:len(h)-1]
        }
        h = append(h, q)
    }
    return h
}
```

每个点进入每条路径一次，至多离开一次，因此遍历的耗时与点数$N$成正比，排序的耗时与$N \log N$成正比。仿射变换保持凸包，有检验确认：@ex:afg-map-triangle在映射下的像的凸包等于凸包的像。@exr:afg-helly-discs用随机圆盘检验赫利定理。

::: check chk:afg-compute
1. 计算$(B - A) \times (C - A)$，其中$A = (0, 0)$、$B = (2, 1)$、$C = (1, 3)$。这些点是逆时针排列吗？
2. 手动执行@alg:afg-barycentric，代入$X = (1, 1)$和第 1 题的三角形。
3. 对$(0, 0)$、$(1, 0)$、$(2, 0)$、$(1, 1)$，@alg:afg-hull返回哪些点？顺序如何？
:::
