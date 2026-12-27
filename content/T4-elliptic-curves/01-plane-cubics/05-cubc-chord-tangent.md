---
title: 弦与切线法则
---

在非奇异三次曲线上，过任意两点的直线必与曲线交于第三个点。在$\mathbb{Q}$上，这第三个点仍然是有理点；借助$O$，这个法则定义了一种加法，第二章证明它是群律。

## 第三个点

::: lemma lem:cubc-no-line (非奇异三次曲线不包含任何直线)
设$C : F = 0$是定义在$K$上的非奇异平面三次曲线。则没有直线包含于$C$，且$F$在$\overline{K}$上无一次因式。
:::

::: proof
假设直线$Z = 0$经过坐标变换$\overline{K}$后，包含于$C$；该变换保持$C$非奇异，因为梯度由可逆矩阵变换。则$F(X, Y, 0)$在无限集$\mathbb{P}^1(\overline{K})$上恒为零，故其为0，且$F = ZG$与$G$构成一个二次式。直线$Z = 0$与二次曲线$G = 0$相交于某点$R$（在$\overline{K}$上）：要么直线位于二次曲线上，要么@thm:cubc-line-cubic给出两个交点。在$R$处，乘积法则给出$\nabla F(R) = G(R)\nabla Z + Z(R)\nabla G(R) = 0$，因此$R$是$C$的奇点。
:::

设$P$和$Q$是光滑三次曲线$C$上的两点，$L$是过这两点的直线，或在$P = Q$成立时为$P$处的切线。由引理及@thm:cubc-line-cubic知，$L$与$C$相交于三个点（计重数），而$P$和$Q$已使用其中两个点。

::: definition def:cubc-chord-tangent (弦与切线法则)
设$C$为非奇异平面三次曲线，$L$是过$C$上两点$P$和$Q$的直线（若$P = Q$，则取$P$处的切线）。把$L$与$C$在$\overline{K}$上的所有交点按重数列出，每点出现次数等于其交数，记为$P$、$Q$、$R$。点$P * Q$是第三点$R$。若$C$是带点$O = [0 : 1 : 0]$的魏尔斯特拉斯三次曲线，则$P + Q = O * (P * Q)$。$P * Q$与$P + Q$的作法称为**弦切法则**。
:::

如果直线在$P$和$Q \neq P$处相切，则$P * Q = P$。如果$P$是拐点，则$P * P = P$。该运算是对称的，即$P * Q = Q * P$；并且$P * (P * Q) = Q$，因为同一条直线经过这三个点。

## 有理点仍是有理点

::: theorem thm:cubc-rational-third (第三个点是有理点)
设$C$是定义在$K$上的非奇异平面三次曲线，设$P$和$Q$是$C$上坐标为$K$中元素的点。则$P * Q$的坐标也属于$K$。若$C$是韦尔斯特拉斯三次曲线，则$P + Q$的坐标也属于$K$。
:::

证明见@exr:cubc-rational-third-proof。限制在直线上时，这条直线的方程系数在$K$中，$F$是$K$上的二元三次多项式，它有两个已知根；除去这两个根，余下一个在$K$上的一次因式。因此当$K = \mathbb{Q}$时，该法则给出了$C(\mathbb{Q})$上的一个运算。

## 韦尔斯特拉斯三次曲线的公式

设$K$是一个域，$2 \neq 0$，且$C : y^2 = x^3 + ax + b$满足$-4a^3 - 27b^2 \neq 0$；设$P = (x_1, y_1)$和$Q = (x_2, y_2)$是$C$上的仿射点。

由@ex:cubc-weierstrass-infinity知，过$O$和$(x_0, y_0)$的直线是竖直线$x = x_0$。所以$O * (x_0, y_0) = (x_0, -y_0)$，即关于$x$轴的反射。由@ex:cubc-o-flex得$O * O = O$。下面讨论仿射情形。

1. 若$x_1 = x_2$且$y_1 = -y_2$，则过$P$和$Q$的直线是竖直的；若$P = Q$且$y_1 = 0$，则切线也是竖直的。于是$P * Q = O$且$P + Q = O * O = O$。
2. 否则设$\lambda$为直线的斜率：若$x_1 \neq x_2$，则$\lambda = (y_2 - y_1)/(x_2 - x_1)$；若$P = Q$，则$\lambda = (3x_1^2 + a)/(2y_1)$。于是
$$ x_3 = \lambda^2 - x_1 - x_2 , \qquad y_3 = y_1 + \lambda(x_3 - x_1) , $$
以及 $P * Q = (x_3, y_3)$ 和 $P + Q = (x_3, -y_3)$。

在情形2中，直线$y = \lambda x + \nu$给出$x^3 + ax + b - (\lambda x + \nu)^2$，其根之和为$\lambda^2$；切线斜率是$-f_x/f_y$（@thm:cubc-singular-test）。

所以$P + O = O * (O * P) = P$，而$-P = O * P$满足$P + (-P) = O * O = O$。

对于一般方程$y^2 + a_1xy + a_3y = x^3 + a_2x^2 + a_4x + a_6$，同样的论证给出$x_3 = \lambda^2 + a_1\lambda - a_2 - x_1 - x_2$、同样的$y_3$，以及$O * (x_0, y_0) = (x_0, -y_0 - a_1x_0 - a_3)$。

::: example ex:cubc-e4-multiples (第四条曲线上的倍数)
设$P = (0, 0)$在$y^2 + y = x^3 - x$上。在$P$处，$f_x = f_y = 1$，因此切线是$y = -x$，其中$\lambda = -1$。所以$x_3 = 1$、$y_3 = -1$，再由反射$(x_0, y_0) \mapsto (x_0, -y_0 - 1)$得$2P = O * (1, -1) = (1, 0)$。过$P = (0, 0)$和$2P = (1, 0)$的弦是$y = 0$，它与曲线相交于满足$x^3 - x = 0$的点。所以$P * 2P = (-1, 0)$且$3P = O * (-1, 0) = (-1, -1)$。@exr:cubc-e4-multiples继续得到$4P = (2, -3)$和$5P = (1/4, -5/8)$。
:::

在$y^2 = x^3 + 17$上，点$(-2, 3)$和$(-1, 4)$给出$\lambda = 1$，即$x_3 = 1 + 2 + 1 = 4$和$y_3 = 3 + 6 = 9$（@fig:cubc-chord-tangent）。

::: figure fig:cubc-chord-tangent {fig=t4-cubc-chord-tangent width=0.8}
$y^2 = x^3 + 17$上的弦与切线法则。过$P = (-2, 3)$和$Q = (-1, 4)$的直线与曲线再次相交于$P * Q = (4, 9)$。过$P * Q$的竖直线经过$O$，与曲线交于$P + Q = (4, -9)$。
:::

## 计算第三个点

该包使用一条适用于弦和切线的规则计算第三点，无需斜率。

::: algorithm alg:cubc-third (直线与三次曲线的第三个点)
1. 给定$\mathbb{Q}$上的三次曲线$f(x, y)$，以及它上面的仿射点$P$、$Q$
2. 若$P \neq Q$，令$d = Q - P$；否则令$d = (-f_y(P), f_x(P))$，若$d = 0$则报错停止
3. 在$t = 0, 1, 2, 3$处计算$g(t) = f(P + td)$
4. 由这四个值的差，求出$t^3$和$t^2$在$g$中的系数$c_3$和$c_2$
5. 若$c_3 = c_2 = 0$，报错停止，因为这条直线位于曲线上；若只有$c_3 = 0$，则第三个点是无穷远点$[d_1 : d_2 : 0]$
6. 否则，弦的情形令$t_3 = -c_2/c_3 - 1$，切线的令$t_3 = -c_2/c_3$
7. 返回 $P + t_3 d$
:::

$g$的第三个根是$-c_2/c_3$减去已知根，即减0和1，或减两次0。这些值是精确的`math/big.Rat`：

```go file=examples/T4/cubic/cubic.go region=third
// Third returns the third point P * Q in which the line through the affine
// points P and Q, or the tangent at P if P = Q, meets the curve f = 0.
func Third(f Cubic, P, Q Point) (Point, error) {
    if P.IsInf() || Q.IsInf() {
        return Point{}, ErrInfinite
    }
    for _, R := range []Point{P, Q} {
        if v, _, _ := f.at(R.X, R.Y); v.Sign() != 0 {
            return Point{}, ErrOnCurve
        }
    }
    tangent := P.Equal(Q)
    var dx, dy *big.Rat
    if tangent {
        _, fx, fy := f.at(P.X, P.Y)
        if fx.Sign() == 0 && fy.Sign() == 0 {
            return Point{}, ErrSingular
        }
        dx, dy = new(big.Rat).Neg(fy), fx // the tangent f_x(x - a) + f_y(y - b) = 0
    } else {
        dx, dy = new(big.Rat).Sub(Q.X, P.X), new(big.Rat).Sub(Q.Y, P.Y)
    }
    var g [4]*big.Rat // g(0), g(1), g(2), g(3)
    for t := range 4 {
        x := new(big.Rat).Add(P.X, new(big.Rat).Mul(rat(int64(t)), dx))
        y := new(big.Rat).Add(P.Y, new(big.Rat).Mul(rat(int64(t)), dy))
        g[t], _, _ = f.at(x, y)
    }
    // finite differences: 6 c3 = g(3) - 3g(2) + 3g(1) - g(0), 2 c2 + 6 c3 = g(2) - 2g(1) + g(0)
    d3 := new(big.Rat).Sub(g[3], new(big.Rat).Mul(rat(3), g[2]))
    d3.Add(d3, new(big.Rat).Mul(rat(3), g[1])).Sub(d3, g[0])
    d2 := new(big.Rat).Sub(g[2], new(big.Rat).Mul(rat(2), g[1]))
    d2.Add(d2, g[0])
    c3 := new(big.Rat).Quo(d3, rat(6))
    c2 := new(big.Rat).Quo(new(big.Rat).Sub(d2, d3), rat(2))
    if c3.Sign() == 0 {
        if c2.Sign() == 0 {
            return Point{}, ErrLine // g has the roots 0, 1 or 0, 0 and degree < 2
        }
        return Point{dx, dy, rat(0)}, nil // the third point is at infinity
    }
    t3 := new(big.Rat).Neg(new(big.Rat).Quo(c2, c3)) // the sum of the roots
    if !tangent {
        t3.Sub(t3, rat(1))
    }
    x := new(big.Rat).Add(P.X, new(big.Rat).Mul(t3, dx))
    y := new(big.Rat).Add(P.Y, new(big.Rat).Mul(t3, dy))
    return Affine(x, y), nil
}
```

测试检验第一条曲线上$(3, 5)$处的切线，得到$(129/100, 383/1000)$，以及图中的点$(4, 9)$。`Add`把`Third`与$O * R$复合。运算$+$满足交换律，零元为$O$；它也是可结合的，这是第二章的定理。

::: check chk:cubc-chord-tangent
1. 在$y^2 = x^3 + 1$上，求$(0, 1) * (2, 3)$和$(0, 1) + (2, 3)$。
2. 在$y^2 = x^3 - x$上，求$(0, 0) + (0, 0)$和$(1, 0) + (-1, 0)$。
3. 证明：当过$P$和$Q \neq P$的直线在$P$处与曲线相切时，$P * Q = P$。
:::
