---
title: 球面三角形的计算机求解
---

示例包 examples/G2/sphere 根据三角形的顶点计算它的边、角和面积，并进行球极投影。其测试检查象限三角形、球面三角学中的@sec:sph-trigonometry以及小三角形。

## 无需反余弦求距离

公式$d(x, y) = \arccos \langle x, y \rangle$是精确的，但对于接近的点会丢失精度。对于一个小的$d$，内积为$\cos d \approx 1 - d^2/2$。在$1$附近，float64类型的数值间距约为$10^{-16}$，因此$d^2$的误差约为$10^{-16}$，而$d$的误差约为$10^{-8}$。在地球上，这相当于$6$厘米，两个相距$1$毫米的点其距离被计算为$0$。

对于单位向量$|x \times y| = \sin d$和$\langle x, y \rangle = \cos d$，所以$d$是平面中点$(\langle x, y \rangle, |x \times y|)$的角度。函数atan2能对$[0, \pi]$中的每一个$d$以高精度计算该角度。角点处的角度使用相同的函数，结合@sec:sph-trigonometry的法向量来计算。

::: algorithm alg:sph-solve (根据顶点求解三角形)
1. 对每条边，计算其长度为叉积长度与两个端点内积的 atan2 值。
2. 对每个顶点$C$和另外两个顶点$A$、$B$，计算法向量$C \times A$和$C \times B$
3. 计算$C$处的角度为两个法向量的叉积长度与点积的atan2值。
:::

```go file=examples/G2/sphere/sphere.go region=solve
// Dist returns the spherical distance arccos <x, y> of two points. It uses
// atan2, which keeps its precision for points that are close together.
func Dist(x, y Vec) float64 {
    return math.Atan2(Norm(Cross(x, y)), Dot(x, y))
}

// Angle returns the angle at the vertex c of the triangle abc: the angle
// between the planes through 0, c, a and through 0, c, b.
func Angle(a, b, c Vec) float64 {
    n1, n2 := Cross(c, a), Cross(c, b)
    return math.Atan2(Norm(Cross(n1, n2)), Dot(n1, n2))
}
```

对于象限三角形，该包的 Solve 函数返回三条边和三个角，结果为$\pi/2$，精确到$10^{-12}$。对于没有对称性的三角形，测试检查@thm:sph-law-cosines、@thm:sph-dual-law-cosines和@thm:sph-law-sines，精确到$10^{-12}$。

::: example ex:sph-london-tokyo (从伦敦到东京)
伦敦的纬度是$51.5074^\circ$N，经度是$0.1278^\circ$W；东京的纬度是$35.6762^\circ$N，经度是$139.6503^\circ$E。纬度为$\varphi$、经度为$\lambda$的点是$(\cos \varphi \cos \lambda, \cos \varphi \sin \lambda, \sin \varphi)$。程序计算出内积为$0.0704$，距离为$1.5003$，即$85.96^\circ$。在半径为$6371$公里的球面上，该距离为$9559$公里。

大圆航线从伦敦出发，航向为$31.7^\circ$，到达北纬$70.9^\circ$。始终保持同一罗盘航向的船则沿等角航线航行。从伦敦到东京，等角航线长$11294$公里，比大圆航线长$18$%。@fig:sph-navigation展示了两条航线。
:::

::: figure fig:sph-navigation {fig=g2-sph-navigation width=0.5}
从北亚上空俯瞰地球，伦敦至东京的航线。彩色的大圆航线长$9559$公里，到达北纬$70.9^\circ$。黑色的等角航线保持同一罗盘航向，长$11294$公里。
:::

## 三角形的面积

为检验@thm:sph-girard，该程序还计算不依赖它的面积。它把三角形按$k$次四等分，并在$\mathbb{R}^3$中把$4^k$个顶点相同的平面三角形的面积相加。

::: algorithm alg:sph-area (用两种方法求三角形的面积)
1. 按吉拉德定理：将@alg:sph-solve得到的三个角相加，再减去$\pi$
2. 按切割法：若$k = 0$，返回$(B - A) \times (C - A)$长度的一半
3. 否则，连接各边中点并把它们投影到球面上，将三角形分成四个部分，返回这四个部分面积之和，以$k - 1$计算
:::

```go file=examples/G2/sphere/sphere.go region=area
// FlatArea cuts the triangle ABC k times into four, with the midpoints of the
// sides pushed out to the sphere, and returns the sum of the areas of the
// 4^k flat triangles with the same corners.
func FlatArea(A, B, C Vec, k int) float64 {
    if k == 0 {
        return Norm(Cross(Vec{B[0] - A[0], B[1] - A[1], B[2] - A[2]},
            Vec{C[0] - A[0], C[1] - A[1], C[2] - A[2]})) / 2
    }
    mid := func(u, v Vec) Vec { return Unit(Vec{u[0] + v[0], u[1] + v[1], u[2] + v[2]}) }
    ab, bc, ca := mid(A, B), mid(B, C), mid(C, A)
    return FlatArea(A, ab, ca, k-1) + FlatArea(ab, B, bc, k-1) +
        FlatArea(ca, bc, C, k-1) + FlatArea(ab, bc, ca, k-1)
}
```

对于象限三角形，$k = 0, 1, \dots, 5$时各平面三角形的面积为
$$0.8660, \quad 1.3022, \quad 1.4944, \quad 1.5510, \quad 1.5658, \quad 1.5695,$$
吉拉德定理给出 $\pi/2 = 1.5708$。误差在每一步大约减少 $4$ 倍。该测试对 $k$ 从 $7$ 进行验证。

::: check chk:sph-compute
1. 为什么程序不把切向量内积的$\arccos$作为$C$处的角度？
2. 两座城市位于赤道上，经度分别为$0^\circ$和$90^\circ$E。求在半径为$6371$公里的球面上它们之间的大圆距离和等角航线距离。
3. 兰兰把象限三角形切割一次，使用@alg:sph-area。证明中间那个平面三角形是等边的，并求出它的边长。
:::
