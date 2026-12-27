---
title: 其他领域与计算
---

@sec:avar-dictionary的字典需要一个代数闭域。本节说明在$\mathbb{R}$及有限域上会发生什么，以及在那里可以计算什么。

## 实点

设$V_{\mathbb{R}}(f)$为多项式$f \in \mathbb{R}[x, y]$的实数零点集合。@fig:avar-real展示了当$f = x^2 + y^2 - c$取三个不同值时$c$的情况。

::: figure fig:avar-real {fig=g7-avar-real width=0.95}
$x^2 + y^2 = c$在$c = 1$、$c = 0$和$c = -1$上的实点：一个圆、一个点、无点。在$\mathbb{C}$上，这三个零集都是无限的，直线$x = a$分别与它们相交于两点，除非$a^2 = c$。
:::

对于$c = -1$，理想$(x^2 + y^2 + 1)$在$\mathbb{R}[x, y]$中是素理想的，且不是单位理想，但它的零点集为空。对于$c = 0$，零点集是原点，原点对应的理想是$(x, y)$，而不是$(x^2 + y^2)$。因此素理想不再对应于不可约闭集。极大理想也不一定来自一个点：理想$(x^2 + 1)$在$\mathbb{R}[x]$中的残差域是$\mathbb{C}$。

实点的图像也可能误导人。$f = y^2 - x^2(x - 1)$的实零点包括原点，以及一支满足$x \geq 1$的分支。然而由@exr:avar-square-irreducible，$f$不可约，即使在$\mathbb{C}$上也不可约。在$\mathbb{C}$上，平面的同构$(x, y) \mapsto (-x, iy)$把这条曲线映为结点三次曲线，而原点就是它的交叉点。

在$\mathbb{R}$上，有限多个多项式的零点集都是某一个多项式的零点集，这个多项式就是它们平方之和。所以$V_{\mathbb{R}}(x, y) = V_{\mathbb{R}}(x^2 + y^2)$。@exr:avar-real-one-equation说明了哪些域存在这类技巧。

## 有限域上的点

在$\mathbb{F}_q$上，多项式$x^q - x$在域的每一个元素处为零，且不是$0$。因此，一个多项式超过其在$\mathbb{F}_q$点上的函数，集合$\mathbb{F}_q$的理想是$(x^q - x)$。$\mathbb{F}_q^n$中的所有点集都是有限的，所以它们都是闭集。该拓扑不携带任何信息。

剩下的工作是计数。设$f_1, \dots, f_r$在$\mathbb{F}_q$中具有系数，且$X = V(f_1, \dots, f_r)$在$\mathbb{F}_q$的代数闭包上成立。坐标在$\mathbb{F}_q$中的$X$的点构成有限集合$X(\mathbb{F}_q)$。

::: algorithm alg:avar-points (一个变种在$\mathbb{F}_p$上的点)
一个素数 $p$，以及在 $n$个变量上的多项式 $f_1, \dots, f_r$，在 $\mathbb{F}_p$上。输出：$X(\mathbb{F}_p)$的点的列表。

1. 从点 $a = (0, \dots, 0)$开始。
2. 如果$f_1(a) = \dots = f_r(a) = 0$，则将$a$添加到列表中。
3. 按照数字顺序前往下一个点：将最后一个坐标增加$1$，在值$p$处将其设为$0$，并增加前一个坐标。如果第一个坐标达到$p$，则停止。否则重复步骤2。
:::

```go file=examples/G7/affine/affine.go region=points
a := make([]int, n) // the point (0, ..., 0)
for {
    if allZero(fs, a, p) {
        out = append(out, slices.Clone(a))
    }
    i := n - 1
    for i >= 0 && a[i] == p-1 {
        a[i] = 0
        i--
    }
    if i < 0 {
        return out
    }
    a[i]++
}
```

该算法测试$p^n$个点，因此仅适用于较小的$p$和$n$。程序给出下表。

| 品种 | $p = 3$ | $p = 5$ | $p = 7$ | $p = 11$ | 所有奇数 $p$ |
|---|---|---|---|---|---|
| 直线 $\mathbb{A}^1$ | 3 | 5 | 7 | 11 | $p$ |
| 尖点$y^2 = x^3$ | 3 | 5 | 7 | 11 | $p$ |
| 节点 $y^2 = x^3 + x^2$ | 2 | 4 | 6 | 10 | $p - 1$ |
| 双曲线 $xy = 1$ | 2 | 4 | 6 | 10 | $p - 1$ |
| $\mathrm{SL}_2$ | 24 | 120 | 336 | 1320 | $p^3 - p$ |

这些公式的证明很短。双曲线上每个$x \neq 0$对应一个点。尖点例@ex:avar-cusp的映射$t \mapsto (t^2, t^3)$及其逆，在尖点处取$0$，在其他地方取$y/x$，它把$\mathbb{F}_p$上的点送到$\mathbb{F}_p$上的点。所以尖点有$p$个点。同样地，@prop:avar-node-points计算结点的点数：有$p$个$t$的值，其中两个给出原点。对于$\mathrm{SL}_2$，我们数$ad - bc = 1$的解。若$a \neq 0$，则$b$和$c$是自由的，且$d = (1 + bc)/a$，这给出$(p - 1)p^2$个矩阵。若$a = 0$，则$bc = -1$，$d$是自由的，这给出$(p - 1)p$个矩阵。总和是$p^3 - p$。

若同构映射及其逆映射的系数属于$\mathbb{F}_p$，则同构变种具有相同的点数。顶点表明其逆命题不成立。

## 多项式曲线的方程

设$u, v \in k[t]$为多项式，且二者不都是常数。映射$t \mapsto (u(t), v(t))$把直线映到平面上。它的像的方程是什么？我们需要$(a, b)$满足的条件：多项式$u(t) - a$和$v(t) - b$有公共根。A5中的结式@def:splf-resultant用来检验这个条件。

::: proposition prop:avar-implicit (隐式方程) {lean="none: Mathlib has the resultant of two polynomials, but not that its zero set is the image of a parametrized curve"}
设$u, v \in k[t]$为非常数函数，并设
$$ R(x, y) = \operatorname{Res}_t(u(t) - x, \, v(t) - y) \in k[x, y] . $$ {#eq:avar-implicit}
然后$V(R)$是映射$\varphi(t) = (u(t), v(t))$的像。所以像集是闭集。存在一个不可约多项式$F$，一个常数$c \neq 0$和一个$e \geq 1$，满足$R = cF^e$，且$I(\varphi(\mathbb{A}^1)) = (F)$。
:::

::: proof
$u(t) - x$与$v(t) - y$作为关于$t$的多项式，其首项系数是常数，因为$u$与$v$不是常数。结果是一个关于系数的多项式，即萨伏列行列式（A5，@sec:splf-symmetric）。所以值$R(a, b)$是$u(t) - a$与$v(t) - b$的结式。它等于$0$当且仅当这两个多项式在$k$中有一个公共根$t$，即当$(a, b) = \varphi(t)$对某个$t$成立时。因此$V(R) = \varphi(\mathbb{A}^1)$。

这个集合不可约，因为它是一个不可约空间在连续映射下的像。它无限，因为$u$取遍所有值。它不是整个平面，因为只有有限个$t$满足$u(t) = 0$。所以$R$既不是$0$，也不是常数。由@prop:avar-hypersurface可知，$V(R)$的连通分支个数等于$R$的不同不可约因子的个数。因此$R = cF^e$，而$V(R)$的理想是$(F)$。
:::

指数$e$可以大于$1$。对于$\varphi(t) = (t^2, t^4)$，当特征不同于$2$时，像中除原点外的每个点都来自两个$t$值，并且$R = (y - x^2)^2$。

用赛尔维斯特行列式，程序不必求根就能计算$R$。

::: algorithm alg:avar-implicit (多项式曲线的方程)
输入：非常数多项式$u, v \in \mathbb{Z}[t]$，次数分别为$m$和$n$。输出：$\mathbb{Z}[x, y]$中的多项式$R(x, y) = \operatorname{Res}_t(u(t) - x, v(t) - y)$。

1. 构造大小为$m + n$的赛尔维斯特矩阵。其中$n$行是$u(t) - x$的系数，$m$行是$v(t) - y$的系数。每一行比上一行向右移一位。
2. 遍历列集$S$，其中每个子集$S$排在$S$之前。对由$s$列组成的集合$S$，计算前$s$行与$S$中各列构成的子式$d(S)$。从$d(\emptyset) = 1$开始，沿最后一行展开。
3. 对所有列的集合$S$，返回$d(S)$。
:::

```go file=examples/G7/affine/affine.go region=implicit
mat := sylvester(u, v) // the entries are polynomials in x and y
size := len(mat)
minor := make([]Poly, 1<<size) // S is a set of columns, as a bit mask
minor[0] = Poly{{0, 0}: 1}
for S := 1; S < 1<<size; S++ {
    row := mat[bits.OnesCount(uint(S))-1] // the last row of the minor
    d, sign := Poly{}, int64(1)
    for j := size - 1; j >= 0; j-- {
        if S>>j&1 == 1 {
            d.addMul(sign, row[j], minor[S&^(1<<j)])
            sign = -sign
        }
    }
    minor[S] = d
}
return minor[1<<size-1]
```

整个过程没有除法，因此结果可以对任意不整除$u$和$v$的首项系数的素数取模。程序对结点返回$y^2 - x^3 - x^2$，对尖点返回$y^2 - x^3$。

::: check chk:avar-computing
1. 用 A5 的乘积公式计算 $\operatorname{Res}_t(t^2 - x, t^3 - y)$。
2. 求$\mathbb{F}_3[x]$中所有在$\mathbb{F}_3$的每个点处取零的多项式构成的理想。
3. 比较$x^2 + y^2$在$\mathbb{R}$上和$\mathbb{C}$上的零点集。它们有哪些连通分支？
:::
