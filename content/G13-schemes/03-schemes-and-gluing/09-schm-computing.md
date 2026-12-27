---
title: 在模m的整数上数点子
---

## 射影空间的所有点

由@thm:schm-local-points及中国剩余定理，$\mathbb{P}^n$在$\mathbb{Z}/m$上的点是模单位的单模向量。一个余数向量是单模的，当且仅当其各分量与$m$的最大公约数为$1$。因此，程序可以在不分解$m$的情况下列出这些点。

::: algorithm alg:schm-points (【译】射影空间在Z/m上的点)
$n \ge 0$和$m \ge 1$。对$\mathbb{P}^n_{\mathbb{Z}}(\mathbb{Z}/m)$中的每一个点，输出一个向量。

1. 访问所有向量$v \in (\mathbb{Z}/m)^{n+1}$，按字典序排列。
2. 若标记了$v$或$\gcd(v_0, \dots, v_n, m) \ne 1$，则转到下一个向量。
3. 否则，向输出写入$v$，并对$\mathbb{Z}/m$的所有$u$单位标记$uv$。
:::

每一类向量仅在首次出现时写出。一个单位$u$带$uv = v$是$1$，因为$v$是单模的。因此，标记需要为每个单模向量进行一步操作，运行时间是$O(m^{n+1})$次访问，除了最大公约数的计算。在程序中，数字`code`是向量$v$以基$m$表示的数值，而`unitsOf`列出了单位向量。

```go file=examples/G13/gluing/gluing.go region=points
units := unitsOf(m)
seen := make([]bool, total)
var points [][]int
for code := range total {
    if seen[code] {
        continue
    }
    v, g := digits(code, n+1, m)
    if g != 1 {
        continue
    }
    points = append(points, v)
    for _, u := range units {
        seen[multiple(u, v, m)] = true
    }
}
return points
```

该程序与@eq:schm-count在$n = 1, 2$及所有$m \le 100$方面一致：

| $m$ | $4$ | $6$ | $9$ | $12$ | $60$ | $100$ |
| --- | --- | --- | --- | --- | --- | --- |
| $\mathbb{P}^1$点 | $6$ | $12$ | $12$ | $24$ | $144$ | $180$ |
| $\mathbb{P}^2$点 | $28$ | $91$ | $117$ | $364$ | $11284$ | $21700$ |

## 两部分相接之处

有理数是$\mathbb{P}^1_{\mathbb{Z}}$的一个截面，而两个截面$(a : b)$和$(c : d)$在整除$\delta = ad - bc$的素数处相交（@eq:schm-meet）。$p$在$\delta$中的指数说明了它们有多接近：它是使这两个截面在$\mathbb{Z}/p^r$上一致的最大的$r$。我们通过@lem:schm-vector-map看出这一点，因为局部环$\mathbb{Z}/p^r$上的两个单模向量成比例，当且仅当它们的行列式为$0$。

::: algorithm alg:schm-sections (两个截面的交点)
*输入：*$\mathbb{Z}^2$中的单模向量$(a, b)$和$(c, d)$，满足$\delta = ad - bc \ne 0$。*输出：*截面相交的素数、阶$r$以及公共点。

1. 计算 $\delta$，并用试除法分解 $|\delta|$。
2. 对于$\delta$中的每个幂$p^r$，写出$p$、$r$以及$\mathbb{F}_p$上的点$(a : b)$。
:::

```go file=examples/G13/gluing/gluing.go region=sections
det := a*d - b*c
det = max(det, -det)
var meetings []Meeting
for p := 2; det > 1; p++ {
    order := 0
    for det%p == 0 {
        det /= p
        order++
    }
    if order > 0 {
        meetings = append(meetings, Meeting{p, order, normal(a, b, p)})
    }
}
return meetings
```

::: example ex:schm-meetings (一些例子)
1. $3/5$和$2$相交于$7$，交点为$2$。
2. $1/2$和$5/3$有$\delta = 2 \cdot 5 - 1 \cdot 3 = 7$。它们在$7$相交，交点为$4$。
3. $0$和$24/7$在$2$处以阶$3$相交，在$3$处以阶$1$相交。
4. $5$和$\infty$有$\delta = 1$，它们永不相交。
:::

这些路径位于曲面$\mathbb{P}^1_{\mathbb{Z}}$上。有限多个不同的截面只会在有限多个素数处相交。在@exr:schm-sections-meet中你证明：$\mathbb{P}^1_{\mathbb{Z}}$的截面不能同时避开$0$、$1$和$\infty$这三个截面。

::: check chk:schm-computing
1. 对$n = 1$和$m = 3$，手算@alg:schm-points。写出了哪些向量？
2. 如果$m$是素数，$\gcd(v_0, \dots, v_n, m) = 1$这个条件换成什么？
3. 截面$1/3$和$3$在哪里相交？相交的阶各是多少？
4. 两个截面在$\mathbb{Z}/8$上和$\mathbb{Z}/9$上都一致。关于$\delta$，你能得出什么？
:::
