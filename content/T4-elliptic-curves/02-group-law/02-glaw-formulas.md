---
title: 公式
---

直线上第三个交点的坐标来自三次方程的根之和，因此$P + Q$的坐标只用到了域的四种运算。

## 简写形式

设$P_1 = (x_1, y_1)$和$P_2 = (x_2, y_2)$在$y^2 = x^3 + ax + b$上，且$P_2 \neq -P_1$。则过这两点的直线是$y = \lambda x + \nu$，其中
$$ \lambda = \frac{y_2 - y_1}{x_2 - x_1} \quad (x_1 \neq x_2), \qquad \lambda = \frac{3x_1^2 + a}{2y_1} \quad (P_1 = P_2) , $$
第二个由隐函数求导得到，且$\nu = y_1 - \lambda x_1$。将直线代入方程。三次方程$x^3 + ax + b - (\lambda x + \nu)^2 = x^3 - \lambda^2 x^2 + \dots$的根是$x_1$、$x_2$，以及第三个交点的$x$坐标$x_3$，三者之和为$\lambda^2$。第三个交点是$(x_3, \lambda x_3 + \nu)$，其和是它的反射点：
$$ x_3 = \lambda^2 - x_1 - x_2 , \qquad y_3 = -(\lambda x_3 + \nu) = \lambda(x_1 - x_3) - y_1 . $$ {#eq:glaw-short-add}
当$P_1 = P_2$时，根$x_1$是二重根，且$x_3 = \lambda^2 - 2x_1$。

::: example ex:glaw-three-p (曲线 y^2 = x^3 - 2 上的点 3P)
在$y^2 = x^3 - 2$上，设$P = (3, 5)$且$2P = (129/100, -383/1000)$，如本章开头所述。过这两点的弦的斜率为
$$ \lambda = \frac{-383/1000 - 5}{129/100 - 3} = \frac{-5383/1000}{-171/100} = \frac{5383}{1710} , $$
以及 $\nu = 5 - 3\lambda = -2533/570$。然后 @eq:glaw-short-add给出
$$ 3P = \left( \frac{164323}{29241}, \ -\frac{66234835}{5000211} \right) . $$
分母是$29241 = 171^2$和$5000211 = 171^3$。分子增长很快，第四章用高度来衡量这种增长。
:::

## 长形式

在特征 2 下，曲线$y^2 = x^3 + ax + b$总是奇异的；在特征 2 或 3 下，我们需要更多项。@sec:glaw-weierstrass研究的长形式是
$$ y^2 + a_1xy + a_3y = x^3 + a_2x^2 + a_4x + a_6 . $$ {#eq:glaw-long}
$x$的权为 2，$y$的权为 3，所以系数$a_i$的权为$i$。导子为 37 的曲线$y^2 + y = x^3 - x$满足$a_3 = 1$和$a_4 = -1$，其余系数为 0。

群运算的定义与前面相同，过$O$的直线仍是竖直线。竖直线$x = x_1$与曲线交于方程$y^2 + (a_1x_1 + a_3)y - (x_1^3 + a_2x_1^2 + a_4x_1 + a_6)$的两个根。这两个根之和为$-a_1x_1 - a_3$，所以反射变为$(x, y) \mapsto (x, -y - a_1x - a_3)$。

::: proposition prop:glaw-formulas (加法公式)
设$E$是$K$上的非奇异曲线@eq:glaw-long，$P_1 = (x_1, y_1)$和$P_2 = (x_2, y_2)$是$E(K)$中的两个点。

1. $-P_1 = (x_1, -y_1 - a_1x_1 - a_3)$.
2. 如果$x_1 = x_2$和$y_1 + y_2 + a_1x_2 + a_3 = 0$，那么$P_1 + P_2 = O$。
3. 否则，令
$$ \lambda = \frac{y_2 - y_1}{x_2 - x_1} , \quad \nu = \frac{y_1x_2 - y_2x_1}{x_2 - x_1} \quad \text{if } x_1 \neq x_2 , $$
$$ \lambda = \frac{3x_1^2 + 2a_2x_1 + a_4 - a_1y_1}{2y_1 + a_1x_1 + a_3} , \quad \nu = \frac{-x_1^3 + a_4x_1 + 2a_6 - a_3y_1}{2y_1 + a_1x_1 + a_3} \quad \text{if } x_1 = x_2 . $$
则$P_1 + P_2 = (x_3, y_3)$，其中
$$ x_3 = \lambda^2 + a_1\lambda - a_2 - x_1 - x_2 , \qquad y_3 = -(\lambda + a_1)x_3 - \nu - a_3 . $$
:::

::: proof
第一部分是上面的计算，第二部分由此推导得出。

对于第 3 部分中$x_1 \neq x_2$的情形，直线$y = \lambda x + \nu$经过$P_1$和$P_2$。若$x_1 = x_2$，则由第 2 部分有$P_2 = P_1$，且$2y_1 + a_1x_1 + a_3 \neq 0$。取$F$为@eq:glaw-long两边之差，$P_1$处的切线斜率为$-F_x/F_y$，这正是命题中的$\lambda$。曲线方程把$y_1 - \lambda x_1$变成命题中的$\nu$。

在两种情况下将$y = \lambda x + \nu$代入$F$。结果是$-x^3 + (\lambda^2 + a_1\lambda - a_2)x^2 + \dots$，以$x_1$、$x_2$和$x_3 = \lambda^2 + a_1\lambda - a_2 - x_1 - x_2$为根，且$P_1 * P_2 = (x_3, \lambda x_3 + \nu)$。由第 1 部分可知，它的反射点是$(x_3, -\lambda x_3 - \nu - a_1x_3 - a_3)$，即$P_1 + P_2$。
:::

当$a_1 = a_2 = a_3 = 0$、$a_4 = a$、$a_6 = b$时，该命题还原为@eq:glaw-short-add。

::: example ex:glaw-37a-multiples (导子为 37 的曲线上的最初几个倍数)
在$y^2 + y = x^3 - x$上，设$P = (0, 0)$。在$P$处的切线有$\lambda = -1$和$\nu = 0$，所以$x_3 = 1$和$y_3 = 1 - 0 - 1 = 0$，且$2P = (1, 0)$。过$P$和$2P$的弦是$y = 0$，所以$x_3 = -1$和$y_3 = -1$，且$3P = (-1, -1)$。@exr:glaw-37a-multiples继续到$6P = (6, 14)$。
:::

在$\mathbb{F}_2$上，曲线$y^2 + y = x^3$是光滑的，其点$O$、$(0, 0)$、$(0, 1)$构成一个阶为3的循环群。

## 算法

该命题是一个在$K$中只做一次求逆的算法。

::: algorithm alg:glaw-add (长式加法)
输入：系数$a_1, \dots, a_6$和$E(K)$中的两个点$P_1, P_2$。
1. 如果 $P_1 = O$：返回 $P_2$；如果 $P_2 = O$：返回 $P_1$
2. 若$x_1 = x_2$且$y_2 = -y_1 - a_1x_1 - a_3$：返回$O$
3. 如果$x_1 = x_2$：由@prop:glaw-formulas计算切线值$\lambda, \nu \gets$
4. 否则：$\lambda, \nu \gets$弦的值
5. $x_3 \gets \lambda^2 + a_1\lambda - a_2 - x_1 - x_2$
6. $y_3 \gets -(\lambda + a_1)x_3 - \nu - a_3$
7. 返回 $(x_3, y_3)$
:::

兰兰用`ellcurve`在$\mathbb{Q}$上以精确分数运算，也在$\mathbb{F}_p$上运算。在$\mathbb{Z}/n\mathbb{Z}$上，当$n$为合数时，求逆可能失败，从而揭示$n$的一个因子。第七章以此为基础发展出 Lenstra 方法。

```go file=examples/T4/ellcurve/ellcurve.go region=add
var num, den, nu E // the line through P and Q is y = (num x + nu)/den
if f.Equal(P.X, Q.X) {
    if f.Equal(Q.Y, c.Neg(P).Y) {
        return c.O(), nil // Q = -P: the line is vertical
    }
    // Q = P: the tangent, of slope (3x^2 + 2a2 x + a4 - a1 y)/(2y + a1 x + a3)
    x, y := P.X, P.Y
    xx := f.Mul(x, x)
    num = f.Add(f.Mul(f.Int(3), xx), f.Mul(f.Int(2), f.Mul(c.A2, x)))
    num = f.Sub(f.Add(num, c.A4), f.Mul(c.A1, y))
    den = f.Add(f.Add(f.Mul(f.Int(2), y), f.Mul(c.A1, x)), c.A3)
    nu = f.Add(f.Neg(f.Mul(xx, x)), f.Mul(c.A4, x))
    nu = f.Sub(f.Add(nu, f.Mul(f.Int(2), c.A6)), f.Mul(c.A3, y))
} else {
    // the chord, of slope (y2 - y1)/(x2 - x1)
    num = f.Sub(Q.Y, P.Y)
    den = f.Sub(Q.X, P.X)
    nu = f.Sub(f.Mul(P.Y, Q.X), f.Mul(Q.Y, P.X))
}
inv, err := f.Inv(den)
if err != nil {
    return c.O(), err
}
lam := f.Mul(num, inv)
nu = f.Mul(nu, inv)
// x3 = lam^2 + a1 lam - a2 - x1 - x2 and y3 = -(lam + a1) x3 - nu - a3
x3 := f.Sub(f.Add(f.Mul(lam, lam), f.Mul(c.A1, lam)), f.Add(c.A2, f.Add(P.X, Q.X)))
y3 := f.Sub(f.Neg(f.Mul(f.Add(lam, c.A1), x3)), f.Add(nu, c.A3))
```

算法`Mul`通过反复加倍，在约$2\log_2 n$步内求出$nP$。

## 在复数域上同样成立的规则

N5 曾把群运算看作环面上的加法。映射$z \mapsto (\wp(z), \wp'(z))$把$\mathbb{C}/\Lambda$映到$y^2 = 4x^3 - g_2x - g_3$上（@prop:ell-torus-curve）。代换$y = 2Y$得到短形式，斜率$m$变为$\lambda = m/2$。于是@eq:glaw-short-add给出
$$ x_3 = \frac{m^2}{4} - x_1 - x_2 , \qquad m = \frac{\wp'(z) - \wp'(w)}{\wp(z) - \wp(w)} , $$
其中$x_1 = \wp(z)$、$x_2 = \wp(w)$，且$\wp(z) \neq \wp(w)$。由@thm:ell-addition可知，$x_3 = \wp(z + w)$。$y$的符号也一致：直线上的第三个交点是$\Phi(-z - w)$，它的反射点是$\Phi(z + w)$，因为$\wp'$是奇函数。所以该映射把$z + w$映为各点之和（@eq:ell-group-law）。

::: check chk:glaw-formulas
1. 在$y^2 = x^3 + 1$上，使用@eq:glaw-short-add将$(2, 3)$和$(-1, 0)$相加。
2. 在$y^2 + y = x^3 - x$上，求$-(1, 0)$和$-(-1, -1)$。
3. 在长形式中，点$(x_1, y_1)$何时具有阶为2？
:::
