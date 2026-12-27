---
title: 三角形与点
---

第5章把一个面积为$n$的三角形映射为曲线$y^2 = x^3 - n^2x$上的一个点（@sec:tdsc-examples）。本节给出反向映射，从而把问题“$n$是同余数吗？”转化为问题“这条曲线的秩是正的吗？”。

::: definition def:cnum-curve (同余数曲线)
设$n \geq 1$为整数。$n$的**同余数曲线**是
$$ E_n : y^2 = x^3 - n^2x = (x + n)\,x\,(x - n) . $$
:::

这里$a = -n^2$，$b = 0$，所以$4a^3 + 27b^2 = -4n^6 \neq 0$，$E_n$是定义在$\mathbb{Q}$上的椭圆曲线，且$j = 1728$。它的2阶点是$T_1 = (0, 0)$、$T_2 = (n, 0)$和$T_3 = (-n, 0)$，如第3章（@prop:tors-order-two）所述。对于非零有理数$k \neq 0$，缩放变换$(x, y) \mapsto (k^2x, k^3y)$是从$E_n$到$y^2 = x^3 - n^2k^4x$的允许变量替换（@def:glaw-change）。因此，对整数$k$，它是群同构$E_n(\mathbb{Q}) \cong E_{nk^2}(\mathbb{Q})$，这与@sec:cnum-problem中三角形的缩放一致。

## 双射

设$\mathcal{T}_n$为满足$a^2 + b^2 = c^2$和$ab = 2n$的三元组$(a, b, c) \in \mathbb{Q}^3$的集合。符号可以正也可以负。所以，面积为$n$、直角边满足$a \neq b$的三角形给出八个三元组：$(\pm a, \pm b, \pm c)$（直角边各带一个符号），以及交换两条直角边得到的同样八个。

::: theorem thm:cnum-triangles-points (三角形与点)
设$n \geq 1$为一个整数。映射
$$ (a, b, c) \mapsto (x, y) = \left( \frac{nb}{c - a}, \ \frac{2n^2}{c - a} \right) $$ {#eq:cnum-to-point}
是从$\mathcal{T}_n$到满足$y \neq 0$的点$(x, y) \in E_n(\mathbb{Q})$所成集合的双射。它的逆映射是
$$ (x, y) \mapsto (a, b, c) = \left( \frac{x^2 - n^2}{y}, \ \frac{2nx}{y}, \ \frac{x^2 + n^2}{y} \right) . $$ {#eq:cnum-to-triangle}
这个三元组为正，当且仅当$y > 0$和$x > n$。此外，点$2(x, y)$的$x$坐标是$c^2/4$。
:::

::: proof
这个映射有定义。由于$ab = 2n \neq 0$，有$b \neq 0$，所以$c^2 - a^2 = b^2 \neq 0$和$c \neq a$。按@eq:cnum-to-point设置$x$和$y$。由于$b^2 = (c - a)(c + a)$，
$$ x^2 - n^2 = n^2 \, \frac{b^2 - (c - a)^2}{(c - a)^2} = n^2 \, \frac{(c + a) - (c - a)}{c - a} = \frac{2an^2}{c - a} . $$
所以$x(x^2 - n^2) = 2abn^3/(c - a)^2 = 4n^4/(c - a)^2 = y^2$，这里用了$ab = 2n$。该点位于$E_n$上，且$y \neq 0$。

逆映射有定义。取$(x, y) \in E_n(\mathbb{Q})$且$y \neq 0$，并按@eq:cnum-to-triangle定义$(a, b, c)$。那么
$$ a^2 + b^2 = \frac{(x^2 - n^2)^2 + 4n^2x^2}{y^2} = \frac{(x^2 + n^2)^2}{y^2} = c^2 , \qquad ab = \frac{2nx(x^2 - n^2)}{y^2} = 2n . $$

这两个映射是互为逆映射。从$(x, y)$出发，然后得到$c - a = 2n^2/y$，因此得到$2n^2/(c - a) = y$和$nb/(c - a) = n \cdot (2nx/y) \cdot y/(2n^2) = x$。从$(a, b, c)$及其点$(x, y)$出发。第一步得到$x^2 - n^2 = 2an^2/(c - a) = ay$，所以得到$(x^2 - n^2)/y = a$。接着得到$2nx/y = 2n \cdot nb/(2n^2) = b$。最后得到$(x^2 + n^2)/y = a + 2n^2/y = a + (c - a) = c$。

符号。如果$y > 0$，那么$c > 0$；并且$b > 0$恰好当$x > 0$时成立，$a > 0$恰好当$x^2 > n^2$时成立。所以三者都为正，恰好当$x > n$。如果$a, b, c > 0$，那么$c > a$，所以$y > 0$。

倍点。由@eq:tors-double-x（取$a = -n^2$，$b = 0$），点$2(x, y)$的$x$坐标是$(x^2 + n^2)^2/(4y^2) = c^2/4$。
:::

所以第五章的点$(c^2/4, c(a^2 - b^2)/8)$是@eq:cnum-to-point中点的两倍。新的映射把它减半。

取$n = 6$。三元组$(3, 4, 5)$给出$(6 \cdot 4/2, \ 72/2) = (12, 36)$。三元组$(-3, -4, 5)$给出$(-24/8, \ 72/8) = (-3, 9)$，即第五章开头的点$P$（@fig:tdsc-opening）。三角形 3、4、5 的八个三元组给出八个点：

| 三元组 | 点 | 三元组 | 点 |
| --- | --- | --- | --- |
| $(3, 4, 5)$ | $(12, 36)$ | $(3, 4, -5)$ | $(-3, -9)$ |
| $(4, 3, 5)$ | $(18, 72)$ | $(4, 3, -5)$ | $(-2, -8)$ |
| $(-3, -4, 5)$ | $(-3, 9)$ | $(-3, -4, -5)$ | $(12, -36)$ |
| $(-4, -3, 5)$ | $(-2, 8)$ | $(-4, -3, -5)$ | $(18, -72)$ |

加法公式@eq:glaw-short-add给出$P + T_1 = (12, 36)$、$P + T_2 = (-2, -8)$和$P + T_3 = (18, -72)$。所以八个点是$\pm P$和$\pm(P + T_i)$，即陪集$\pm P + E_6[2]$。@fig:cnum-bijection画出了这两个映射。

::: figure fig:cnum-bijection {fig=t4-cnum-bijection width=0.95}
左边：直角三角形，两直角边分别为$a = 3$、$b = 4$，斜边为$c = 5$，面积为6。右边：曲线$y^2 = x^3 - 36x$及点$(12, 36)$。上方箭头表示映射@eq:cnum-to-point、$x = nb/(c - a)$和$y = 2n^2/(c - a)$。下方箭头表示其反向映射@eq:cnum-to-triangle。
:::

前六个无平方因子的同余数，以及对应的点和它给出的三角形的三边（取绝对值，短直角边在前）：

| $n$ | 点 $E_n$ | 直角边 | 斜边 |
| --- | --- | --- | --- |
| 5 | $(-4, 6)$ | $3/2$, $20/3$ | $41/6$ |
| 6 | $(-2, 8)$ | $3$, $4$ | $5$ |
| 7 | $(25, 120)$ | $35/12$, $24/5$ | $337/60$ |
| 13 | $(-36/25, 1938/125)$ | $780/323$, $323/30$ | $106921/9690$ |
| 14 | $(112, 1176)$ | $8/3$, $21/2$ | $65/6$ |
| 15 | $(60, 450)$ | $4$, $15/2$ | $17/2$ |

## 算法

::: algorithm alg:cnum-triangle (三角形与点)
输入：一个整数$n \geq 1$，以及一个三元组$(a, b, c)$或一个点$(x, y)$，用精确有理数表示。
1. 转为点：检查$a^2 + b^2 = c^2$、$ab = 2n$和$c \neq a$
2. | 返回 $(nb/(c - a), \ 2n^2/(c - a))$
3. 转为三角形：检查$y \neq 0$
4. | 返回 $((x^2 - n^2)/y, \ 2nx/y, \ (x^2 + n^2)/y)$
:::

`examples/T4/congruent`这个程序包用`math/big.Rat`同时完成这两种转换，所以不会出现舍入误差。

```go file=examples/T4/congruent/congruent.go region=triangle
// Point maps a triple with a^2 + b^2 = c^2, ab = 2n and c != a to the point
// (nb/(c - a), 2n^2/(c - a)) of E_n.
func Point(n int64, t Triangle) (x, y *big.Rat, err error) {
    if !t.Valid(n) || t.A.Cmp(t.C) == 0 {
        return nil, nil, ErrNotTriangle
    }
    d := sub(t.C, t.A)
    return quo(mul(rat(n), t.B), d), quo(rat(2*n*n), d), nil
}

// ToTriangle maps a point (x, y) of E_n with y != 0 to the triple
// ((x^2 - n^2)/y, 2nx/y, (x^2 + n^2)/y).
func ToTriangle(n int64, x, y *big.Rat) (Triangle, error) {
    if y.Sign() == 0 {
        return Triangle{}, ErrNotTriangle
    }
    x2, n2 := mul(x, x), rat(n*n)
    return Triangle{quo(sub(x2, n2), y), quo(mul(rat(2*n), x), y), quo(add(x2, n2), y)}, nil
}

```

## 同余数与秩

::: theorem thm:cnum-congruent-rank (同余数与秩)
设$n \geq 1$为整数。那么$n$是同余数，当且仅当$E_n(\mathbb{Q})$的秩为正。
:::

::: proof
假设秩为正，设$P$是一个无穷阶点。那么$P$既不是$O$，也不是2阶点，所以$P = (x, y)$，$y \neq 0$。由@thm:cnum-triangles-points，它给出三元组$(a, b, c) \in \mathcal{T}_n$，而$|a|$、$|b|$、$|c|$是面积为$|ab|/2 = n$的直角三角形的三边。

反过来，假设$n$是同余数。写$n = mk^2$，其中$m$无平方因子。那么$m$是同余数，且$E_m(\mathbb{Q}) \cong E_n(\mathbb{Q})$，所以可以假设$n$无平方因子。设$(a, b, c)$为面积为$n$的三角形。消去分母并除以最大公因数，得$(a, b, c) = q(A, B, C)$，其中$q > 0$是有理数，$(A, B, C)$是本原毕达哥拉斯三元组。在本原三元组中，$C$是奇数，$AB/2$是整数（@thm:dio-pythagorean）。把$q = r/s$写成最简分数。那么
$$ ns^2 = r^2 \cdot \frac{AB}{2} , $$
所以$r^2$整除$ns^2$；又因为$\gcd(r, s) = 1$，$r^2$整除$n$。由于$n$无平方因子，$r = 1$，$c = C/s$。

设$P$为$(a, b, c)$中由@thm:cnum-triangles-points给出的点。则$y(P) \neq 0$，因此$2P \neq O$，且$x(2P) = c^2/4 = C^2/(4s^2)$。这个数不是整数，因为$C$是奇数。根据纳格尔-吕茨定理（@thm:tors-nagell-lutz），椭圆曲线$y^2 = x^3 - n^2x$上有限阶的点具有整数坐标。所以$2P$的阶是无穷的，秩为正。
:::

5、6 和 7 得到正秩的曲线。在相反方向，@prop:tdsc-x3-minus-x和@prop:tdsc-n2-n3在$n = 1$、2、3 时秩为 0。对于$n = 6$，证明给出$2P$与$x(2P) = 25/4$，并非整数，这在第五章中用一句话说明。@exr:cnum-congruent-rank-proof通过下一节的 torsion 定理给出了第二个证明。

::: check chk:cnum-curve
1. 求出三元组$(4, 3, 5)$在$E_6$上给出的点，并对照表格检验。
2. 点$(-4, 6)$在$E_5$上。求它的三元组，并验证其面积为5。
3. 为什么不能直接用纳格尔-吕茨定理把$E_6$的整点$(-3, 9)$从挠点中排除？
:::
