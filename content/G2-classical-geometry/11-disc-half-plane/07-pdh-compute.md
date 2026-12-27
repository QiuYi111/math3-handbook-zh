---
title: 电脑绘图
---

本章的图形由少数几个公式画出：关于三元组的反演、过两点的直线，以及距离。包 examples/G2/disc 用 Go 语言实现了这些，包 examples/G2/hyper（第10章）则用于双曲面。它的测试验证双曲面、圆盘和半平面给出相同的距离。

## 关于三元组的反演

广义圆以其三元组$(A, B, C)$存储，所以圆和直线不需要分别处理。@sec:pdh-inversion中的公式同时给出反演和反射。

::: algorithm alg:pdh-inversion (关于广义圆的反演)
1. 已知三元组$(A, B, C)$及一点$z$，设$w = \overline{z}$
2. 计算分母$A w + \overline{B}$；如果它等于$0$，则$z$是圆心，像是$\infty$
3. 返回 $-(B w + C) / (A w + \overline{B})$
:::

```go file=examples/G2/disc/disc.go region=invert
// Invert returns the image of z under the inversion in g, or under the
// reflection in g when g is a line: z -> -(B conj(z) + C)/(A conj(z) + conj(B)).
// The centre of a circle goes to infinity, returned as cmplx.Inf().
func Invert(g GCircle, z complex128) complex128 {
    zc := cmplx.Conj(z)
    den := complex(g.A, 0)*zc + cmplx.Conj(g.B)
    if den == 0 {
        return cmplx.Inf()
    }
    return -(g.B*zc + complex(g.C, 0)) / den
}

// Value returns A|z|^2 + conj(B) z + B conj(z) + C, which is zero exactly on g.
func (g GCircle) Value(z complex128) float64 {
    return g.A*real(z*cmplx.Conj(z)) + 2*real(cmplx.Conj(g.B)*z) + g.C
}
```

测试用 Value 检查一个点是否在圆上。它们还检查每次反演都是对合，并固定与它的圆正交的每个圆（@thm:pdh-orthogonal-fixed）。

## 过两点的直线

$\mathbb{D}$中的直线有对应的三元组$(A, B, A)$，点$z$位于其上当且仅当
$$A (1 + |z|^2) + 2 \operatorname{Re} B \operatorname{Re} z + 2 \operatorname{Im} B \operatorname{Im} z = 0.$$
这说明向量$(A, \operatorname{Re} B, \operatorname{Im} B)$与提升向量$\lambda(z) = (1 + |z|^2, 2 \operatorname{Re} z, 2 \operatorname{Im} z)$正交。所以经过$z$和$w$的直线来自叉积。相差因子$1 - |z|^2$和坐标次序，提升向量是双曲面上的点$\sigma^{-1}(z)$，叉积是@prop:hyb-unique-line的法向量$n$。

::: algorithm alg:pdh-geodesic (过圆盘内两点的直线)
1. 给定$\mathbb{D}$中两个不同的点$z$和$w$，计算$c = \lambda(z) \times \lambda(w)$
2. 返回三元组$(c_1, c_2 + i c_3, c_1)$；当$c_1 = 0$时，它是一条直径。
3. 要画出弧，当$A \ne 0$时取圆心$-B/A$和半径$\sqrt{|B|^2 - A^2}/|A|$，再画出圆内两点$\mathbb{D}$之间的弧
:::

```go file=examples/G2/disc/disc.go region=geodesic
// lift returns the vector (1 + |z|^2, 2 Re z, 2 Im z). A generalized circle
// with A = C passes through z when (A, Re B, Im B) is orthogonal to it.
func lift(z complex128) [3]float64 {
    return [3]float64{1 + real(z*cmplx.Conj(z)), 2 * real(z), 2 * imag(z)}
}

// Geodesic returns the line of the disc through the distinct points z and w:
// the generalized circle with A = C, orthogonal to the unit circle, whose
// vector (A, Re B, Im B) is the cross product of the lifts of z and w.
func Geodesic(z, w complex128) GCircle {
    u, v := lift(z), lift(w)
    c := hyper.Cross(hyper.Vec(u), hyper.Vec(v))
    return GCircle{c[0], complex(c[1], c[2]), c[0]}
}
```

当$z$或$w$位于单位圆上时，同一公式也成立，因为理想点的提升是有定义的。图中的曲线用它来画出从一端到另一端的整条直线。

## 密铺

密铺$\{p, q\}$由一块砖经过各边上的反射生成，正如@thm:pdh-tilings的证明所构造的那样。程序并不知道庞加莱定理，它只按中心去掉重复的砖。

::: algorithm alg:pdh-tiling (由反射得到的密铺)
1. 给定$p$和$q$且$1/p + 1/q < 1/2$，用$\cosh R = \cot(\pi/p) \cot(\pi/q)$计算$R$，并把第一块砖放在$0$处，顶点为$\tanh(R/2) e^{2\pi i k/p}$
2. 设 front 为深度$k$的砖的列表，从第一块砖开始
3. 对 front 中的每块砖及其每条边，用@alg:pdh-geodesic计算该边的直线，并把砖的中心关于这条直线作反演
4. 如果没有砖的中心在像的$10^{-6}$之内，就把反演后的砖加入列表和下一个 front
5. 用下一个 front 重复第3步，共$k + 1$次，深度为$k + 1$
:::

```go file=examples/G2/disc/disc.go region=tiling
// A Tile is a regular polygon of the tiling: its vertices and its centre.
type Tile struct {
    V      []complex128
    Centre complex128
}

// Tiling builds the tiling {p, q} of the disc, with 1/p + 1/q < 1/2, to the
// given depth. The first tile has its centre at 0. A tile of depth k + 1 is
// the reflection of a tile of depth k in one of its sides. Counts[k] is the
// number of tiles of depth at most k.
func Tiling(p, q, depth int) (tiles []Tile, counts []int) {
    coshR := 1 / (math.Tan(math.Pi/float64(p)) * math.Tan(math.Pi/float64(q)))
    rho := math.Tanh(math.Acosh(coshR) / 2) // the vertices in the disc
    first := Tile{Centre: 0}
    for k := range p {
        first.V = append(first.V, cmplx.Rect(rho, 2*math.Pi*float64(k)/float64(p)))
    }
    tiles = []Tile{first}
    counts = []int{1}
    front := tiles
    for range depth {
        var next []Tile
        for _, t := range front {
            for k := range p {
                side := Geodesic(t.V[k], t.V[(k+1)%p])
                c := Invert(side, t.Centre)
                if seen(tiles, c) {
                    continue
                }
                n := Tile{Centre: c}
                for _, v := range t.V {
                    n.V = append(n.V, Invert(side, v))
                }
                tiles = append(tiles, n)
                next = append(next, n)
            }
        }
        front = next
        counts = append(counts, len(tiles))
    }
    return tiles, counts
}

// seen reports whether a tile of the list has its centre at c.
func seen(tiles []Tile, c complex128) bool {
    for _, t := range tiles {
        if DistDisc(t.Centre, c) < 1e-6 {
            return true
        }
    }
    return false
}
```

对于$\{7, 3\}$，程序在深度$0$到$5$找到的砖数依次为$1$、$8$、$29$、$85$、$232$和$617$。各层依次有$7$、$21$、$56$、$147$和$385$块砖，是斐波那契数$1$、$3$、$8$、$21$、$55$的$7$倍。每层大约是前一层的$2.6$倍，这体现了砖数中出现的@prop:pdh-circumference的指数增长。该测试检查这些计数，并检查所有砖的所有边都具有相同的双曲长度。

单位圆附近的中心点需要小心处理。当$|z| = 1 - \varepsilon$时，两点的双曲距离由@prop:pdh-distance-disc中的公式根据$1 - |z|^2 \approx 2\varepsilon$计算得出，而$|z|^2$中$10^{-16}$的舍入误差在这一点上造成的相对误差为$10^{-16}/\varepsilon$。在深度$5$时，中心点在$10^{-3}$上方的量为$\varepsilon$，所以重复检测是安全的。对于深度很大的铺砌，程序应像第10章那样，把瓷砖存为$\mathrm{O}^+(2,1)$的矩阵，只在绘制时才进行投影。

::: check chk:pdh-compute
1. 求过$0$和$1/2$且斜率为@alg:pdh-geodesic的直线$\mathbb{D}$。
2. 求过$1/2$和$i/2$且以@alg:pdh-geodesic为$\mathbb{D}$的直线，并给出其圆心和半径。
:::
