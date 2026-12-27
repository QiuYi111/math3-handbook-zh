---
title: 电脑绘制射影平面
---

叉积使射影平面易于编程。点和直线都是三个数构成的向量，同一个函数既能计算两点的连线，也能计算两条直线的交点。包 examples/G2/projective 在素域$\mathbb{F}_p$（素数$p$）上进行运算，每一步计算都精确无误。

## 连线与交点

一个点$[x : y : z]$有$p - 1$个向量，它们都在$\mathbb{F}_p$上。为了比较两个点，程序将每个向量缩放，使其最后一个非零坐标为$1$。两个向量缩放后得到同一向量，当且仅当它们表示同一个点。

::: algorithm alg:rpp-join-meet (连线与交点)
1. 给两个向量$u$和$v$，计算$w = u \times v$，每个坐标取模$p$。
2. 若$w = 0$，则报告$u$与$v$是同一点，或同一条直线。
3. 否则将$w$缩放，使其最后一个非零坐标为$1$，并返回它
:::

由@thm:rpp-join-meet可知，结果是过两点的直线，或两条直线的公共点。缩放时使用模$p$的逆元，程序借助费马小定理将其计算为$a^{p-2}$。

```go file=examples/G2/projective/projective.go region=join-meet
// Cross returns the cross product of u and v modulo P. For two distinct points
// it is the line through them; for two distinct lines it is their common
// point. It is the zero vector exactly when u and v are the same point.
func (pl Plane) Cross(u, v Vec) Vec {
    return Vec{
        pl.mod(u[1]*v[2] - u[2]*v[1]),
        pl.mod(u[2]*v[0] - u[0]*v[2]),
        pl.mod(u[0]*v[1] - u[1]*v[0]),
    }
}

// Dot returns u . v modulo P. A point x lies on a line l when Dot(l, x) = 0.
func (pl Plane) Dot(u, v Vec) int {
    return pl.mod(u[0]*v[0] + u[1]*v[1] + u[2]*v[2])
}

// Normalize scales v so that its last nonzero coordinate is 1. Two vectors
// give the same point exactly when they normalize to the same vector.
func (pl Plane) Normalize(v Vec) Vec {
    for i := 2; i >= 0; i-- {
        if pl.mod(v[i]) != 0 {
            s := pl.inv(v[i])
            return Vec{pl.mod(v[0] * s), pl.mod(v[1] * s), pl.mod(v[2] * s)}
        }
    }
    return Vec{}
}
```

当三个点中有两点的连线与第三点的点积为$0$时，这三个点共线。这就是@thm:rpp-collinear-det中的行列式判别法。

## $\mathbf{P}^2(\mathbb{F}_p)$的点

每个点都对应唯一一个缩放后的向量。若$z \ne 0$，则它为$(x, y, 1)$。若$z = 0$且$y \ne 0$，则它为$(x, 1, 0)$。否则它为$(1, 0, 0)$。

::: algorithm alg:rpp-enumerate (平面上的点与直线（素域情形）)
1. 列出$(x, y, 1)$，其中$x, y$取遍$\mathbb{F}_p$中所有值：即坐标卡$z \ne 0$中的$p^2$个点
2. 列出$(x, 1, 0)$，其中$x$取遍所有值：除$[1 : 0 : 0]$以外的$p$个无穷远点
3. 列出$(1, 0, 0)$
4. 使用同样的列表表示直线，并求出直线$l$上的点，即满足$l \cdot x = 0$的点$x$
:::

列表有$p^2 + p + 1$个条目，因为@thm:rpp-counts要求如此。包中的函数 Points、Lines 和 LineOf 遵循以下步骤。直线无需单独列出，因为由@sec:rpp-duality可知，直线的坐标与点的坐标类型相同。

## 检查定理

帕普斯构型是两条直线$\ell$和$m$，以及$\ell$上的三个点和$m$上的三个点，其中没有公共点。程序通过每个四次交叉积计算出三个点$C_{ij}$，并用行列式检验它们。

```go file=examples/G2/projective/projective.go region=pappus
// Pappus checks Pappus's theorem for the points a1, a2, a3 on one line and
// b1, b2, b3 on another, all six different from the common point. It
// returns true when the three cross points ai bj . aj bi are collinear.
func (pl Plane) Pappus(a, b [3]Vec) bool {
    x := func(i, j int) Vec {
        return pl.Cross(pl.Cross(a[i], b[j]), pl.Cross(a[j], b[i]))
    }
    return pl.Collinear(x(0, 1), x(0, 2), x(1, 2))
}
```

测试遍历$\mathbf{P}^2(\mathbb{F}_3)$和$\mathbf{P}^2(\mathbb{F}_5)$的所有直线对，以及每条直线上所有有序三点组。即在$\mathbb{F}_3$上有$2808$种配置，在$\mathbb{F}_5$上有$1674000$种配置。在$\mathbb{F}_7$上取直线$z = 0$和$y = 0$，有$44100$种配置。帕普斯定理在每种情形中都成立。第二个测试检查所有从点$[0 : 0 : 1]$透视的三角形对是否满足德萨格定理：在$\mathbb{F}_3$上有$2160$种，在$\mathbb{F}_5$上有$612000$种。

这些检验并不能证明新结论，因为@thm:rpp-desargues和@thm:rpp-pappus已涵盖所有域。它们只是在测试程序。

::: check chk:rpp-compute
1. 将向量$(2, 4, 3)$的$\mathbb{F}_5^3$缩放，使其最后一个非零坐标为$1$。
2. 在$\mathbb{F}_5$上，求过点$(1, 2, 1)$和$(3, 0, 1)$且满足@alg:rpp-join-meet的直线。
3. 一对直线$\mathbf{P}^2(\mathbb{F}_5)$会产生多少个帕普斯配置？
:::
