---
title: 多面体与网格
---

一个立方体有八个顶点，每个顶点处有三个正方形相交。它们的内角之和为$\frac{3\pi}{2}$，比一整圈少$\frac{\pi}{2}$。第6章把缺少的这个角叫做角亏（@def:gcv-angle-defect）。立方体的八个角亏之和为$8 \cdot \frac{\pi}{2} = 4\pi$，即球面的总曲率。正二十面体有十二个顶点，每个顶点处有五个三角形相交，每个顶点的角亏为$2\pi - \frac{5\pi}{3} = \frac{\pi}{3}$，总和仍为$12 \cdot \frac{\pi}{3} = 4\pi$。@fig:ggb-descartes展示了这两种情况。多面体的曲率集中在顶点处，其总和与光滑曲面相同。

::: figure fig:ggb-descartes {fig=g3-ggb-descartes width=1.0}
(a) 一个立方体，标出一个顶点处的三个正方形。(b) 三个正方形摊平：缺口就是角亏$\frac{\pi}{2}$。(c) 一个正二十面体，标出一个顶点处的五个三角形。(d) 五个三角形摊平，缺口为$\frac{\pi}{3}$。两种情况下，角亏之和都是$4\pi$。
:::

## 笛卡尔定理

对于凸多面体，顶点$\mathbf{v}$处的角亏是$2\pi$减去包含$\mathbf{v}$的各个面在$\mathbf{v}$处的内角之和。这些面是凸多边形，不限于三角形。对于三角形网格，这就是@def:gcv-angle-defect。下一个定理，**笛卡尔定理**，是高斯-博内定理最古老的形式。

::: theorem thm:ggb-descartes (笛卡尔定理) {lean="none: this library has only the count for a closed mesh with V - E + F = 2 as a hypothesis, not the theorem for a convex polyhedron"}
凸多面体的角亏之和为$4\pi$。
:::

::: proof
有$n_f$条边的面是凸多边形，所以它的内角之和为$(n_f - 2)\pi$。对所有面求和。由$\sum_f n_f = 2E$，所有面角之和为$2\pi E - 2\pi F$。角亏之和等于$2\pi V$减去这个和，由@thm:ggb-euler-polyhedra可知它等于$2\pi(V - E + F) = 4\pi$。
:::

这个定理比欧拉公式更早：它出现在笛卡尔约1630年的手稿中 [@federico1982]。@exr:ggb-euler-from-descartes将证明过程倒过来：直接证明笛卡尔定理就能推出欧拉公式。

角亏不一定为正。非凸多面体的某个顶点处，面的内角之和可以超过$2\pi$。这是一个鞍形顶点，角亏为负，就像相框孔洞内侧的角。凸多面体的每个凸顶点角亏为正，因为凸顶点处各面的内角之和小于$2\pi$。

## 离散高斯-博内定理

闭合网格是$\mathbb{R}^3$中由顶点给出的一组有限三角形，使得每条边恰好属于两个三角形。它在顶点$\mathbf{x}_i$处的角亏$D_i$是$2\pi$减去在$\mathbf{x}_i$处的各三角形的内角之和。

::: theorem thm:ggb-discrete-gauss-bonnet (离散高斯-博内定理)
设$M$为闭合网格，有$V$个顶点、$E$条边和$F$个三角形，设$D_1, \dots, D_V$为其角亏。则
$$ \sum_{i=1}^{V} D_i = 2\pi(V - E + F) . $$ {#eq:ggb-discrete-gauss-bonnet}
:::

::: proof
每个三角形的内角之和为$\pi$，所以所有顶点处的角之和为$\pi F$，且$\sum_i D_i = 2\pi V - \pi F$。每个三角形有三条边，每条边属于两个三角形，所以$3F = 2E$，且$\pi F = 2\pi E - 2\pi F$。因此$\sum_i D_i = 2\pi V - 2\pi E + 2\pi F$。
:::

::: lean thm:ggb-discrete-gauss-bonnet
:::

这个证明是@thm:ggb-gauss-bonnet-region的证明的离散版本：那里也按顶点把角归类，剩下的由计数$3F = 2E_i + E_b$完成。

这个定理揭示了第6章通过实验发现的事实。商$D_i/A_i$只在具有规则模式的网格上，在顶点处近似于$K$，但$D_i$之和对任何闭合网格都是精确的，无论网格多粗糙、多不规则。

## 计算机检验

::: algorithm alg:ggb-discrete (网格的欧拉示性数与总角亏)
输入：一个网格，包括顶点$\mathbf{x}_i$和三角形。

1. 对每个三角形和它的三条边$\{i, j\}$，边的记法为$i < j$，把$1$加到$\{i, j\}$的计数上。
2. 如果每个计数都是$2$，网格就是闭合的。$E$是有计数的边的数目。
3. 返回$\chi = V - E + F$，以及@alg:gcv-discrete的角亏之和$D_i$。
4. 对于闭合网格，检查$\lvert \sum_i D_i - 2\pi\chi \rvert$是否等于$0$（不计舍入误差）。
:::

::: lean alg:ggb-discrete
:::

第1步的计数是一个从索引对到整数的映射。每条边从它的两个三角形中各被找到一次。

```go file=examples/G3/mesh/topology.go region=euler
// EdgeCounts returns each edge {i, j} of m, written with i < j, with the number of triangles that contain it.
func (m Mesh) EdgeCounts() map[[2]int]int {
    c := make(map[[2]int]int)
    for _, t := range m.T {
        for k := 0; k < 3; k++ {
            i, j := t[k], t[(k+1)%3]
            if i > j {
                i, j = j, i
            }
            c[[2]int{i, j}]++
        }
    }
    return c
}

// Closed reports whether every edge of m lies in exactly two triangles.
func (m Mesh) Closed() bool {
    for _, n := range m.EdgeCounts() {
        if n != 2 {
            return false
        }
    }
    return true
}

// EulerCharacteristic returns V - E + F for the vertices, edges and triangles of m.
func (m Mesh) EulerCharacteristic() int {
    return len(m.V) - len(m.EdgeCounts()) + len(m.T)
}

// DefectSum returns the sum of the angle defects of the vertices of m.
func (m Mesh) DefectSum() float64 {
    _, d, _ := m.Curvatures()
    s := 0.0
    for _, x := range d {
        s += x
    }
    return s
}
```

对于每种亏格的测试网格，我们取由单位立方体组成的立体的表面。这个立体有三行，每行$2g + 1$个立方体，中间一行每隔一个立方体缺少一个，留下$g$个正方形孔洞。表面上的每个正方形分成两个三角形，方向由外法向确定。

```go file=examples/G3/mesh/topology.go region=genus
// Slab returns the closed mesh of the boundary of a solid made of unit cubes: the cells (i, j, 0) with
// 0 <= i < 3 and 0 <= j < 2g + 1, without the g cells (1, 2k + 1). The solid has g holes, so its boundary
// has the genus g. Each square of the boundary is cut into two triangles, oriented by the outer normal.
func Slab(g int) Mesh {
    full := func(i, j, k int) bool {
        if i < 0 || i >= 3 || j < 0 || j >= 2*g+1 || k != 0 {
            return false
        }
        return !(i == 1 && j%2 == 1)
    }
    var m Mesh
    index := make(map[[3]int]int)
    vertex := func(p [3]int) int {
        if n, ok := index[p]; ok {
            return n
        }
        index[p] = len(m.V)
        m.V = append(m.V, Vec{float64(p[0]), float64(p[1]), float64(p[2])})
        return index[p]
    }
    for i := 0; i < 3; i++ {
        for j := 0; j < 2*g+1; j++ {
            if !full(i, j, 0) {
                continue
            }
            cell := [3]int{i, j, 0}
            for a := 0; a < 3; a++ {
                for _, s := range []int{1, -1} {
                    nb := cell
                    nb[a] += s
                    if full(nb[0], nb[1], nb[2]) {
                        continue
                    }
                    // The face of the cell across the axis a, with b, c the next axes in cyclic order.
                    b, c := (a+1)%3, (a+2)%3
                    corner := func(db, dc int) int {
                        p := cell
                        if s > 0 {
                            p[a]++
                        }
                        p[b] += db
                        p[c] += dc
                        return vertex(p)
                    }
                    q := [4]int{corner(0, 0), corner(1, 0), corner(1, 1), corner(0, 1)}
                    if s < 0 {
                        q[1], q[3] = q[3], q[1]
                    }
                    m.T = append(m.T, [3]int{q[0], q[1], q[2]}, [3]int{q[0], q[2], q[3]})
                }
            }
        }
    }
    return m
}
```

软件包的测试检查：每个网格是否闭合，每条边是否被它的两个三角形沿两个方向各遍历一次，是否$\chi = 2 - 2g$，以及角亏之和是否为$2\pi\chi$。结果：

| $g$ | $V$ | $E$ | $F$ | $\chi$ | $\sum_i D_i$ | $2\pi\chi$ |
|---:|---:|---:|---:|---:|-------:|-------:|
| 0 | 16 | 42 | 28 | 2 | 12.566370614359 | 12.566370614359 |
| 1 | 32 | 96 | 64 | 0 | 0.000000000000 | 0 |
| 2 | 48 | 150 | 100 | -2 | -12.566370614359 | -12.566370614359 |
| 3 | 64 | 204 | 136 | -4 | -25.132741228718 | -25.132741228718 |

每个孔增加$16$个顶点、$54$条边和$36$个三角形，以及$16 - 54 + 36 = -2$。@fig:ggb-mesh-check展示了四个网格及其总和。测试还检查了第6章的环面网格，两种对角线分法下都有$\chi = 0$，角亏之和为$0$；还检查了正二十面体，它有十二个角亏，每个为$\frac{\pi}{3}$。

::: figure fig:ggb-mesh-check {fig=g3-ggb-mesh-check width=1.0}
由单位立方体组成的立体表面的网格，有$g = 0, 1, 2, 3$个孔。角亏为正的顶点用深色点标出，角亏为负的顶点用浅色点标出。每个网格下方标有$V - E + F$和角亏之和，即$\chi = 2 - 2g$和$2\pi\chi$。
:::

::: pitfall pit:ggb-mesh-not-closed
离散定理要求每条边恰好属于两个三角形。有裂缝的网格，或者同一顶点的多个副本没有合并的网格，会破坏计数$3F = 2E$，这时角亏之和就没有意义了。如果文件给每个三角形单独存储三个顶点，应先合并相同的顶点。@alg:ggb-discrete的第2步能检测出这两种错误。
:::

::: check chk:ggb-discrete
1. 求正八面体一个顶点的角亏，以及正十二面体（各面为正五边形）一个顶点的角亏，并验证@thm:ggb-descartes。
2. 一个闭合网格只在六个三角形相交的顶点处有顶点，每个三角形都是等边三角形。它的欧拉示性数是多少？
3. 为什么表中立体的每个孔增加$16$个顶点？
:::
