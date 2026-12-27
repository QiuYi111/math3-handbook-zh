---
title: 电脑实现的射影变换
---

第8章的示例包 G2/projective 计算$\mathbb{F}_p$上的交与并。本节在此基础上增加三项内容：将四个点映射为四个点的射影映射、交叉比，以及帕斯卡定理的检验。每项计算均精确无误，且除最后一步外，无需进行除法运算。

## 四个点的图示

@thm:pmap-frame的证明给出了以下步骤。投影映射的矩阵仅在比例因子下确定，因此程序可以使用行列式代替商。

::: algorithm alg:pmap-four-points (四点的射影映射)
1. 给定一个坐标系$q_0, q_1, q_2, q_3$，计算$d = |q_0\, q_1\, q_2|$，并将$a$、$b$、$c$视为与$q_3$相同的行列式，只是将$q_0$替换为$q_1$或$q_2$。
2. 如果$d$、$a$、$b$、$c$中的一个等于$0$，则报告三个点共线。
3. 设矩阵$Q$的列向量为$a q_0$、$b q_1$、$c q_2$
4. 发送帧 $p_0, \dots, p_3$ 至 $q_0, \dots, q_3$，以相同方式从 $p_i$ 构建 $P$，并返回 $Q \operatorname{adj}(P)$
:::

由克拉默法则可知，$d q_3 = a q_0 + b q_1 + c q_2$。因此，$Q$将$e_1$、$e_2$、$e_3$映射为$q_0$、$q_1$、$q_2$的倍数，并将$(1, 1, 1)$映射为$d q_3$。伴随矩阵满足$P \operatorname{adj}(P) = (\det P) I$，所以$\operatorname{adj}(P)$是$P^{-1}$的倍数，无需求逆。它的列是$P$中两行的叉积。

```go file=examples/G2/projective/maps.go region=four-points
// FromFrame returns a matrix that maps the standard frame [1:0:0], [0:1:0],
// [0:0:1], [1:1:1] to the points q[0], q[1], q[2], q[3]. It returns false
// when three of the four points are collinear.
func (pl Plane) FromFrame(q [4]Vec) (Mat, bool) {
    // Write q[3] = (a q[0] + b q[1] + c q[2]) / d by Cramer's rule.
    d := pl.Det(Mat{q[0], q[1], q[2]})
    a := pl.Det(Mat{q[3], q[1], q[2]})
    b := pl.Det(Mat{q[0], q[3], q[2]})
    c := pl.Det(Mat{q[0], q[1], q[3]})
    if d == 0 || a == 0 || b == 0 || c == 0 {
        return Mat{}, false
    }
    // The columns are a q[0], b q[1] and c q[2].
    var m Mat
    for i := 0; i < 3; i++ {
        m[i] = [3]int{pl.mod(a * q[0][i]), pl.mod(b * q[1][i]), pl.mod(c * q[2][i])}
    }
    return m, true
}

// FourPoints returns the matrix of the projective map that sends p[i] to
// q[i] for i = 0, 1, 2, 3. It returns false unless both lists are frames.
func (pl Plane) FourPoints(p, q [4]Vec) (Mat, bool) {
    a, okA := pl.FromFrame(p)
    b, okB := pl.FromFrame(q)
    if !okA || !okB {
        return Mat{}, false
    }
    return pl.Mul(b, pl.Adj(a)), true
}
```

同样的步骤应用于浮点数矩形，可修正一张照片。程序@fig:pmap-opening将地板的四个角点映射到照片中看到的四个角点。这个映射的逆操作则将照片上的每一个点映射回地板上，从而将照片转换为带有正方形瓷砖的平面图。你可以在@exr:pmap-rectify中尝试这一过程。

## 交叉比

对于一条直线上的四个点，程序需要在该直线的某组基底下计算$|x\, y|$的@def:pmap-cross-ratio。它并不选择特定的基底。

::: algorithm alg:pmap-cross-ratio (四点的交叉比)
1. 给定一条直线上的四个点$a$、$b$、$c$、$d$，计算$n = a \times b$，并选择$k$与$n_k \ne 0$
2. 对于直线上的点$x$、$y$，用$(x \times y)_k$代替$|x\, y|$。
3. 返回$(c \times a)_k\, (d \times b)_k$乘以$(c \times b)_k\, (d \times a)_k$模$p$的逆
:::

对于平面$W$中的$x$和$y$，$x \times y$与$W$正交。因此，对一个固定的向量$m \ne 0$，有$x \times y = |x\, y|\, m$，它依赖基的选择。因子$m_k$在上文出现两次，在下文也出现两次，因此相消。

```go file=examples/G2/projective/maps.go region=cross-ratio
// CrossRatio returns (A, B; C, D) for four points on one line, with A, B, C
// distinct and D different from A. For points x, y of the line, the cross
// product x × y is |x y| n for one fixed vector n, so the coordinate k of the
// cross product with n[k] != 0 gives the determinants up to one factor.
func (pl Plane) CrossRatio(a, b, c, d Vec) int {
    n := pl.Cross(a, b)
    k := 0
    for n[k] == 0 {
        k++
    }
    det := func(x, y Vec) int { return pl.Cross(x, y)[k] }
    num := det(c, a) * det(d, b)
    den := det(c, b) * det(d, a)
    return pl.mod(pl.mod(num) * pl.inv(den))
}
```

## 帕斯卡定理

二次曲线$xz = y^2$的全部$p + 1$个点由@prop:pmap-conic-parametrization的点$[s^2 : st : t^2]$给出。六边形的每条边是一个叉积，每一对相对边的交点又是另一个叉积。

```go file=examples/G2/projective/maps.go region=pascal
// Pascal checks Pascal's theorem for the hexagon a[0], ..., a[5]. The side
// i joins a[i] and a[i+1]. It returns true when the three points where
// opposite sides meet are collinear.
func (pl Plane) Pascal(a [6]Vec) bool {
    side := func(i int) Vec { return pl.Cross(a[i], a[(i+1)%6]) }
    x := pl.Cross(side(0), side(3))
    y := pl.Cross(side(1), side(4))
    z := pl.Cross(side(2), side(5))
    return pl.Collinear(x, y, z)
}
```

## 测试

这些测试检验程序是否符合本章的定理。

- 对于$p = 2$、$3$和$5$，测试遍历所有四点列表。@alg:pmap-four-points的第2步恰好在列表不是标架时拒绝它。标架的个数为$168$、$5616$和$372000$，即$p^3(p^3 - 1)(p^2 - 1)$，它是$\mathrm{PGL}_3(\mathbb{F}_p)$的阶。每个标架都是标准标架的像。
- 对于$p = 101$，它把$1000$个随机标架映到随机标架上，并检查它们的像。
- 对于$p = 13$，它随机选取$2000$个四元组，这些四元组位于一条直线上。它检查一个随机射影映射保持交叉比，并检查@thm:pmap-six-values的规则$x \mapsto 1/x$和$x \mapsto 1 - x$。它还检查一个随机标架的完全四边形给出调和四元组，如@prop:pmap-complete-quadrilateral所示。
- 对于$p = 7$和$11$，它对二次曲线上不同点构成的每个有序六边形检验帕斯卡定理：$20160$和$665280$个六边形。

::: check chk:pmap-compute
1. 在$\mathbb{F}_5$上，用@alg:pmap-four-points把标准标架映到$[1:1:0]$、$[0:1:1]$、$[1:0:1]$、$[1:1:1]$。
2. 在$\mathbb{F}_7$上，计算$[0:1]$、$[1:0]$、$[1:1]$、$[3:1]$在直线$\mathbf{P}^1$上的交叉比。
3. 为什么帕斯卡测试不能用于$p = 3$？对$p = 5$它会检验多少个六边形？
:::
