---
title: 网格的曲率
---

电脑将一个表面存储为三角网格：一组顶点$\mathbf{x}_i$在$\mathbb{R}^3$中，以及一组三角形，每个三角形由三个顶点给出。网格并不平滑。其法向量在每个三角形内是常数，并在边界处跳跃，因此其形状算子在三角形内部为$0$，而在边上未定义。其曲率位于边和顶点上，我们必须在那里进行测量。

## 角缺陷

在内部顶点$\mathbf{x}_i$周围有若干三角形，这些三角形在$\mathbf{x}_i$处的角为$\theta_1, \ldots, \theta_m$。如果网格在$\mathbf{x}_i$附近是平的，则这些角之和为$2\pi$。

::: definition def:gcv-angle-defect (角亏)
**角缺陷**在顶点$\mathbf{x}_i$处为$D_i = 2\pi - (\theta_1 + \cdots + \theta_m)$。设$A_i$为顶点$\mathbf{x}_i$处所有三角形总面积的三分之一。商$D_i/A_i$是顶点$\mathbf{x}_i$处的离散高斯曲率。
:::

::: lean def:gcv-angle-defect
:::

沿一条边剪下三角形$\mathbf{x}_i$，将其铺平在平面上，每个三角形都有各自的边长，如图@fig:gcv-angle-defect所示。若$D_i > 0$出现间隙，则顶点为圆锥的顶点。若$D_i < 0$发生重叠，则顶点为鞍点。若$D_i = 0$闭合，则三角形可铺平而无需拉伸。

::: figure fig:gcv-angle-defect {fig=g3-gcv-angle-defect width=0.85}
左：网格的一个顶点，周围有五个三角形。右：将五个三角形沿一条边剪开并铺平，保持边长不变。该顶点处的角之和为$2\pi - D_i$，缺口就是角亏$D_i \approx 1.26$。
:::

在凸顶点处，角亏就是总曲率，如@thm:gcv-area-ratio所示。从外部与网格在$\mathbf{x}_i$处相切的平面的单位法向量，在$S^2$上填满一个多边形。它的各个角是各三角形的法向量，三角形法向量处的角为$\pi - \theta_j$。有$m$个角的球面多边形的面积等于其各角之和减去$(m - 2)\pi$，这是吉拉尔公式。所以这个多边形的面积是$\sum (\pi - \theta_j) - (m - 2)\pi = D_i$。

立方体的一个顶点有三个直角，所以它的角亏是$\pi/2$。八个顶点共给出$4\pi$，即球面的总曲率。@alg:gcv-discrete的检验验证了这一点，还发现每个环面网格的角亏之和为$0$，即环面的总曲率。第10章会解释这两个和。

## 余切公式

曲面的平均曲率说明它沿法线方向移动时面积如何变化（@thm:gcv-steiner）。在网格上，我们移动一个顶点，观察周围三角形面积的变化。

::: proposition prop:gcv-cotangent (面积的梯度)
设$\mathbf{x}_i$为网格的一个内顶点，设$A$为与$\mathbf{x}_i$相邻的三角形总面积，把它看作$\mathbf{x}_i$的函数，其余顶点固定。对于从$\mathbf{x}_i$到$\mathbf{x}_j$的每条边，设$\alpha_{ij}$和$\beta_{ij}$分别是含这条边的两个三角形中与该边相对的角。那么
$$ \nabla_{\mathbf{x}_i} A = \frac{1}{2}\sum_j \big( \cot\alpha_{ij} + \cot\beta_{ij} \big) (\mathbf{x}_i - \mathbf{x}_j) . $$ {#eq:gcv-cotangent}
:::

::: proof
取一个三角形$\mathbf{x}_i\mathbf{x}_j\mathbf{x}_k$，在$\mathbf{x}_j$处的角为$\theta_j$，在$\mathbf{x}_k$处的角为$\theta_k$。它的面积等于底$b = \lVert \mathbf{x}_k - \mathbf{x}_j \rVert$乘高$h$的一半，高是$\mathbf{x}_i$到经过$\mathbf{x}_j$和$\mathbf{x}_k$的直线的距离。让$\mathbf{x}_i$沿这条直线移动，或移出三角形所在平面，都不会使$h$在一阶近似下改变。所以梯度是$\frac{b}{2h}(\mathbf{x}_i - \mathbf{f})$，其中$\mathbf{f}$是从$\mathbf{x}_i$所作的高线的垂足。

垂足把底边分为两段有向长度：从$\mathbf{x}_j$起算为$h\cot\theta_j$，从$\mathbf{x}_k$起算为$h\cot\theta_k$。所以$b = h(\cot\theta_j + \cot\theta_k)$，并且
$$ \mathbf{f} = \frac{\cot\theta_k\,\mathbf{x}_j + \cot\theta_j\,\mathbf{x}_k}{\cot\theta_j + \cot\theta_k} . $$
于是梯度是$\frac12(\cot\theta_j + \cot\theta_k)(\mathbf{x}_i - \mathbf{f}) = \frac12\big( \cot\theta_k(\mathbf{x}_i - \mathbf{x}_j) + \cot\theta_j(\mathbf{x}_i - \mathbf{x}_k) \big)$。角$\theta_k$与边$\mathbf{x}_i\mathbf{x}_j$相对。对所有三角形求和：从$\mathbf{x}_i$出发的每条边都在两个三角形中，它们与这条边相对的角分别是$\alpha_{ij}$和$\beta_{ij}$。
:::

设$\mathbf{L}_i = -\nabla_{\mathbf{x}_i} A = \frac12\sum_j (\cot\alpha_{ij} + \cot\beta_{ij})(\mathbf{x}_j - \mathbf{x}_i)$。在光滑曲面上，@thm:gcv-steiner的证明表明：一块面积为$A_i$、位于某点附近的小曲面，沿其法线移动距离$t$后，面积约改变$-2HA_i\,t$。在网格上，把$\mathbf{x}_i$沿$t\,\mathbf{N}_i$移动，顶点处单位法向量为$\mathbf{N}_i$，则面积约改变$-t\,\langle \mathbf{L}_i, \mathbf{N}_i \rangle$。所以$\langle \mathbf{L}_i, \mathbf{N}_i \rangle/(2A_i)$是**离散平均曲率**，$\mathbf{L}_i/A_i$是向量$2H\mathbf{N}$的离散形式。对于平坦的三角形星形$\mathbf{L}_i = \mathbf{0}$，有$\mathbf{x}_i$。在平面内移动面积不变，移出平面在一阶上不改变面积。

## 电脑计算曲率

::: algorithm alg:gcv-discrete (网格的离散曲率)
输入：一个闭合网格，包括顶点$\mathbf{x}_i$和各三角形。

1. 为每个顶点设定$D_i = 2\pi$、$A_i = 0$和$\mathbf{L}_i = \mathbf{0}$。
2. 对每个三角形和它的三个顶点$\mathbf{x}_l$中的每一个，其对边为$\mathbf{x}_i\mathbf{x}_j$：求顶点$\mathbf{x}_l$处的角$\theta$及其余切。从$D_l$中减去$\theta$，把三角形面积的三分之一加到$A_l$上，把$\frac12\cot\theta\,(\mathbf{x}_j - \mathbf{x}_i)$加到$\mathbf{L}_i$上，并从$\mathbf{L}_j$中减去它。
3. 返回 $A_i$、$D_i$ 和 $\mathbf{L}_i$。然后 $D_i/A_i$ 近似于 $K$，且 $\langle \mathbf{L}_i, \mathbf{N}_i \rangle/(2A_i)$ 近似于 $H$。
:::

::: lean alg:gcv-discrete
:::

每个角都用`atan2`由叉积的模和点积算出，对大角和小角都准确。

```go file=examples/G3/mesh/mesh.go region=mesh
// Mesh is a triangle mesh: the vertices V and the triangles T, each a triple of indices into V. On a closed
// mesh every edge lies in exactly two triangles.
type Mesh struct {
    V []Vec
    T [][3]int
}

// angle returns the angle at a of the triangle a, b, c, and its cotangent.
func angle(a, b, c Vec) (theta, cot float64) {
    p, q := b.Sub(a), c.Sub(a)
    cos, sin := p.Dot(q), p.Cross(q).Norm()
    return math.Atan2(sin, cos), cos / sin
}
```

```go file=examples/G3/mesh/mesh.go region=discrete
// Curvatures returns, at each vertex i, the barycentric area A_i (a third of the areas of the triangles at i),
// the angle defect D_i = 2 pi minus the sum of the angles at i, and the cotangent vector
// L_i = (1/2) sum_j (cot alpha_ij + cot beta_ij) (x_j - x_i), where alpha_ij and beta_ij are the angles opposite
// the edge ij. D_i / A_i approximates K, and L_i / A_i approximates 2 H N.
func (m Mesh) Curvatures() (area, defect []float64, lap []Vec) {
    n := len(m.V)
    area, defect, lap = make([]float64, n), make([]float64, n), make([]Vec, n)
    for i := range defect {
        defect[i] = 2 * math.Pi
    }
    for _, t := range m.T {
        x := [3]Vec{m.V[t[0]], m.V[t[1]], m.V[t[2]]}
        a := x[1].Sub(x[0]).Cross(x[2].Sub(x[0])).Norm() / 2
        for k := 0; k < 3; k++ {
            i, j, l := k, (k+1)%3, (k+2)%3
            theta, cot := angle(x[l], x[i], x[j]) // the angle at l, opposite the edge ij
            defect[t[l]] -= theta
            area[t[l]] += a / 3
            d := x[j].Sub(x[i]).Scale(cot / 2)
            lap[t[i]] = lap[t[i]].Add(d)
            lap[t[j]] = lap[t[j]].Sub(d)
        }
    }
    return area, defect, lap
}
```

该包的检验在$(u, v)$中由$n \times n/2$个点组成的网格上，构建参数为$A = 2$和$R = 0.8$的环面网格，并把$D_i/A_i$和$\langle \mathbf{L}_i, \mathbf{N}_i \rangle/(2A_i)$与@eq:gcv-torus比较。当网格正方形的所有对角线的方向都相同时，每个顶点有六个三角形，最大误差如下。

| $n$ | $K$中的误差 | $H$中的误差 |
|---:|---:|---:|
| 16 | 0.060 | 0.024 |
| 32 | 0.0171 | 0.00674 |
| 64 | 0.00441 | 0.00173 |
| 128 | 0.00111 | 0.000437 |

当$n$加倍时，每个误差约缩小到原来的 1/$4$，因此是$1/n^2$量级。当对角线像国际象棋棋盘那样交替时，顶点有四个或八个三角形，对所有$n$，$K$的误差都保持接近$0.52$，$0.4$的误差保持接近$H$。@fig:gcv-convergence展示了这两种情形。

::: figure fig:gcv-convergence {fig=g3-gcv-convergence width=0.7}
在torus网格上，离散曲率相对于网格步数$n$的最大误差，对数坐标轴表示。实心点：所有对角线方向相同。空心点：交替对角线方向。实线：$K$中的误差；虚线：$H$中的误差。
:::

所以，离散曲率仅在三角形以规则方式排列的网格上收敛。在交替网格上，误差来源于每个顶点的星形结构形状，而这种形状在网格变细时不会改变。然而，在每一个环面网格上，角度亏量之和为 $0$。一个网格即使在每个点上失去曲率，仍能精确保持总曲率。

::: check chk:gcv-discrete
1. 求正八面体一个顶点处的角亏，以及六个顶点处的角亏之和。
2. 六个等边三角形在平面上共点。证明$D_i = 0$和$\mathbf{L}_i = \mathbf{0}$。
:::
