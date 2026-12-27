---
title: 计算
---

我们计算一个有限复形的链条件，以及一个有限集合的中心。

::: algorithm alg:catz-links (二维中的链条件)
输入：一个有限的正多边形列表，每个多边形都用复形的定向边表示成一个词，边长为$1$。输出：链中最短单射闭路的长度，或$\infty$。

1. 对于有$n$条边的多边形，在每对相邻边$s$和$t$之间形成的角处，用一条长度为$(1 - \frac2n)\pi$的边连接$s$的终点和$t$的起点。
2. 对于这个图的每条边，删去它，并计算它的两个端点在剩余图中的最短路径。再加上这条边的长度。
3. 返回这些和中的最小值。恰好当结果至少为$2\pi$时，该复形满足链条件。
:::

第1步的图是所有链的并。一个词中的大写字母表示一条从其终点到起点走过的边。长度是$\pi$的倍数。同一文件中的函数`ShortestLoop`执行第2步和第3步。

```go file=examples/G17/catzero/links.go region=links
// Edge is an edge of a link. Its length is an angle, in multiples of pi.
type Edge struct {
    U, V   int
    Length float64
}

// Links returns the edges of all links. The start of a is the vertex 0, its end is 1, the start of b is 2, and so on.
func Links(polygons []string) []Edge {
    var link []Edge
    for _, w := range polygons {
        n := len(w)
        for i := range w {
            s, t := w[i], w[(i+1)%n]
            end, start := 2*int(s|0x20-'a')+1, 2*int(t|0x20-'a')
            if s < 'a' {
                end--
            }
            if t < 'a' {
                start++
            }
            link = append(link, Edge{end, start, 1 - 2/float64(n)})
        }
    }
    return link
}
```

| 复形 | 词 | 角 | 最短闭路 | 链条件 |
|---|---|---|---|---|
| 环面 | $abAB$ | $4$ | $2\pi$ | 成立 |
| 立方体的表面 | 六个正方形 | $24$ | $\frac{3\pi}{2}$ | 不成立 |
| 七个三角形 | @ex:catz-seven | $21$ | $2\pi$ | 成立 |
| 由三个正方形构成的亏格$2$曲面 | $abAP$，$pBqD$，$cdCQ$ | $12$ | $6\pi$ | 成立 |
| 作为五边形的$BS(1, 2)$ | $taTAA$ | $5$ | $\frac{9\pi}{5}$ | 不成立 |

## 有限集合的中心

对于有限集合$Y$，设$R(x)$是$x$到$Y$中一点的最大距离。中心$c_Y$是使$R$最小的点。

::: algorithm alg:catz-centre (通往最远点的步骤)
输入：完备 CAT(0) 空间中的一个有限集$Y$，在该空间中我们能计算距离和测地线上的点，以及一个数$n$。输出：一个点$x_n$。

1. 设$x_1$是$Y$的任意一点。
2. 对于$i = 1, \dots, n - 1$，设$y$是$Y$中离$x_i$最远的点。设$x_{i+1}$是$[x_i, y]$上位于比例$\frac{1}{i+1}$处的点。
:::

::: proposition prop:catz-farthest (算法的误差)
对于@alg:catz-centre中的点，有$d(x_i, c_Y) \leq \frac{r_Y}{\sqrt i}$，所以$R(x_i) \leq r_Y \bigl( 1 + \frac{1}{\sqrt i} \bigr)$。
:::

::: proof
设$c = c_Y$，$r = r_Y$。我们先证明
$$ R(x)^2 \geq r^2 + d(x, c)^2 \qquad \text{for all } x . $$ {#eq:catz-far}
设$z$是$[c, x]$上位于比例$t > 0$处的点，并设$y \in Y$是离$z$最远的点。则由@eq:catz-fraction得$r^2 \leq d(y, z)^2 \leq (1 - t)r^2 + tR(x)^2 - t(1 - t)d(x, c)^2$。因此$R(x)^2 \geq r^2 + (1 - t)d(x, c)^2$。令$t \to 0$。

现在设$y$是离$x_i$最远的点，设$t = \frac{1}{i+1}$，$\delta_i = d(x_i, c)^2$。对顶点$c$，由@eq:catz-fraction；并且由@eq:catz-far
$$ \delta_{i+1} \leq (1 - t)\delta_i + tr^2 - t(1 - t)(r^2 + \delta_i) = (1 - t)^2\delta_i + t^2r^2 . $$
我们有 $\delta_1 \leq r^2$。如果 $\delta_i \leq \frac{r^2}{i}$，那么 $\delta_{i+1} \leq \frac{ir^2}{(i+1)^2} + \frac{r^2}{(i+1)^2} = \frac{r^2}{i+1}$。
:::

在树中答案是精确的：$c_Y$是两点$y, z \in Y$的中点$m$，这两点的距离最大。否则，对某个$w \in Y$有$d(m, w) > \frac12 d(y, z)$。从$m$到$w$的路径离开$m$的方向与$[m, y]$或$[m, z]$不同，所以$w$离$y$或$z$太远。在平面中这条规则不成立。对于边长为$1$的正三角形，半径是$\frac{1}{\sqrt3} = 0.577$，而不是$\frac12$。

```go file=examples/G17/catzero/centre.go region=centre
// Space is a geodesic space. Along(x, y, t) is the point at the fraction t of [x, y].
type Space[P any] interface {
    Dist(x, y P) float64
    Along(x, y P, t float64) P
}

// Farthest returns a farthest point of ys from x, and its distance.
func Farthest[P any](s Space[P], x P, ys []P) (P, float64) {
    far, r := ys[0], 0.0
    for _, y := range ys {
        if d := s.Dist(x, y); d > r {
            far, r = y, d
        }
    }
    return far, r
}

// Centre starts in ys[0] and moves toward the farthest point.
func Centre[P any](s Space[P], ys []P, steps int) P {
    x := ys[0]
    for i := 1; i <= steps; i++ {
        far, _ := Farthest(s, x, ys)
        x = s.Along(x, far, 1/float64(i+1))
    }
    return x
}
```

下表显示了@alg:catz-centre的结果：对于一棵有$5000$个顶点的随机树，取$1000$个随机顶点；以及在$\mathbb{H}^2$中半径为$3$的圆盘中取$1000$个随机点。

| 步骤 | 树中的$R$ | 与$c_Y$的距离 | 上界 | $R$在$\mathbb{H}^2$中 |
|---|---|---|---|---|
| $10$ | $15.364$ | $0.364$ | $4.523$ | $3.207$ |
| $100$ | $15.040$ | $0.040$ | $1.493$ | $3.007$ |
| $1000$ | $15.004$ | $0.004$ | $0.474$ | $3.000$ |

树中的精确半径是$15$。在这些例子中，算法比它的上界好得多。

::: check chk:catz-computing
1. 对于单个词$aaa$，@alg:catz-links的第1步给出什么图？最短闭路是什么？
2. 手动对$Y = \{0, 1\} \subset \mathbb{R}$、取$x_1 = 0$运行@alg:catz-centre。$x_2$、$x_3$和$x_4$各是什么？
:::
