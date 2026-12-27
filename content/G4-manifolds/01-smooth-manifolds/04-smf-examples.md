---
title: 首批例子
---

本节汇集全书后面要用到的光滑流形的例子。大多数例子来自三种做法：取开子集、取图像、取乘积。

## 开集与向量空间

空间$\mathbb{R}^n$有由单个坐标图$(\mathbb{R}^n, \mathrm{id})$组成的图册。它的最大图册就是$\mathbb{R}^n$的标准光滑结构。$\mathbb{R}^n$的一个坐标图属于这个结构，当且仅当它是从$\mathbb{R}^n$的一个开集到$\mathbb{R}^n$的一个开集的微分同胚。

::: proposition prop:smf-open-subset (开集)
设$M$是光滑$n$-流形，$W \subseteq M$是它的开集。对$M$的光滑坐标图$(U, \varphi)$，它们限制得到的坐标图$(U \cap W, \varphi|_{U \cap W})$组成$W$的光滑图册。在这个结构下，$W$是光滑$n$-流形，是$M$的开子流形。
:::

::: proof
$W$是$M$的子空间，具有豪斯多夫性质且可数局部基。集合$U \cap W$在$U$中是开集，因此$\varphi(U \cap W)$在$\mathbb{R}^n$中是开集，且$\varphi$在$U \cap W$上限制为一个同胚。这些定义域覆盖了$W$。两个受限坐标图之间的过渡映射是$M$的过渡映射在某个开集上的限制，因此是光滑的。
:::

::: lean prop:smf-open-subset
:::

所以每个$\mathbb{R}^n$的开集都是光滑流形，每个$S^2$的开集也是如此，例如$S^2$去掉其极点后的情形。

一个$n$维实向量空间$V$没有指定的坐标系。每个基$\mathbf{b}_1, \dots, \mathbf{b}_n$都给出线性同构$E \colon \mathbb{R}^n \to V$，$E(\mathbf{x}) = x^1 \mathbf{b}_1 + \dots + x^n \mathbf{b}_n$。我们给$V$赋予使$E$成为同胚的拓扑，并取坐标图$(V, E^{-1})$。两个基给出的坐标图之间的过渡映射$E'^{-1} \circ E$是线性的且可逆，所以是光滑的，其逆也是光滑的。因此$V$的拓扑和光滑结构不依赖基的选择。这就是$V$的标准光滑结构。例如，所有实$m \times n$矩阵组成的空间$M(m \times n, \mathbb{R})$就是一个$mn$维流形，以矩阵的元素为坐标。

::: example ex:smf-gl (可逆矩阵)
可逆的$n \times n$矩阵构成集合
$$ \mathrm{GL}_n(\mathbb{R}) = \{ A \in M(n \times n, \mathbb{R}) : \det A \ne 0 \} . $$
行列式是$n^2$个元素的多项式，因此是连续的，而$\mathrm{GL}_n(\mathbb{R})$是开集$\mathbb{R} \setminus \{ 0 \}$的原像。所以它在$\mathbb{R}^{n^2}$中是开集，由@prop:smf-open-subset可知它是$n^2$维光滑流形。当$n = 1$时，它是$\mathbb{R} \setminus \{ 0 \}$，即两条开半直线。对每个$n$，集合$\det A > 0$和$\det A < 0$互不相交、是开集且非空，并且覆盖$\mathrm{GL}_n(\mathbb{R})$。所以它不连通。
:::

群 $SO(3)$位于 $\mathrm{GL}_3(\mathbb{R})$中，但在此处不是开集：旋转矩阵的一个元素发生微小变化后，得到的矩阵不再正交。因此 @prop:smf-open-subset不适用于它。@sec:smf-rotations以另一种方式给出了它的坐标卡。

## 图表

::: proposition prop:smf-graph-charts (光滑映射的图像) {lean="none: this library has not stated it yet"}
设$U \subseteq \mathbb{R}^n$是开集，$f \colon U \to \mathbb{R}^k$是光滑映射。它的图像
$$ \Gamma(f) = \{ (\mathbf{x}, f(\mathbf{x})) : \mathbf{x} \in U \} \subseteq \mathbb{R}^{n+k} $$
在子空间拓扑下是一个拓扑$n$-流形，且单张坐标图$\pi(\mathbf{x}, \mathbf{y}) = \mathbf{x}$是它的光滑图册。
:::

::: proof
$\Gamma(f)$作为$\mathbb{R}^{n+k}$的子空间，是 Hausdorff 的，也是第二可数的。映射$\pi \colon \Gamma(f) \to U$是线性映射的限制，所以连续。它是一一对应且满的，其逆映射为$\mathbf{x} \mapsto (\mathbf{x}, f(\mathbf{x}))$，而这个逆映射是连续的，因为$f$连续。所以$\pi$是同胚，映到开集$U$上，从而$\Gamma(f)$是局部欧氏的。只含一张图卡的图册是光滑的。
:::

$S^2$的上半球$\{ z > 0 \}$是$f(x, y) = \sqrt{1 - x^2 - y^2}$在开单位圆盘上的图像。因此@sec:smf-four-examples的图像坐标图就是这一类。

## 乘积

::: proposition prop:smf-product (乘积)
设$M_1, \dots, M_k$为维数为$n_1, \dots, n_k$的光滑流形。乘积坐标图
$$ \big( U_1 \times \dots \times U_k, \ \varphi_1 \times \dots \times \varphi_k \big) , $$
对$M_i$的光滑坐标图$(U_i, \varphi_i)$，这些乘积坐标图与积拓扑一起构成$M_1 \times \dots \times M_k$的光滑图册。在这个结构下，乘积是$n_1 + \dots + n_k$维光滑流形。
:::

::: proof
Hausdorff 空间的有限乘积是 Hausdorff 的，第二可数空间的有限乘积是第二可数的：可数基中集合的所有乘积构成一个可数基。同胚$\varphi_i \colon U_i \to \varphi_i(U_i)$的乘积是同胚，把开集$U_1 \times \dots \times U_k$映到$\mathbb{R}^{n_1 + \dots + n_k}$的开集$\varphi_1(U_1) \times \dots \times \varphi_k(U_k)$上。这些定义域覆盖该乘积。两张乘积图卡的转移映射是
$$ (\psi_1 \times \dots \times \psi_k) \circ (\varphi_1 \times \dots \times \varphi_k)^{-1} = (\psi_1 \circ \varphi_1^{-1}) \times \dots \times (\psi_k \circ \varphi_k^{-1}) , $$
如果一个映射的每个分量都是互不相关的一组变量的光滑函数，那么这个映射是光滑的。
:::

::: lean prop:smf-product
:::

圆$S^1$具有@sec:smf-charts中的两个立体投影坐标图，取$n = 1$。它还有角度坐标图。映射$\theta \mapsto (\cos\theta, \sin\theta)$分别是从$(0, 2\pi)$到$S^1 \setminus \{ (1, 0) \}$以及从$(-\pi, \pi)$到$S^1 \setminus \{ (-1, 0) \}$的同胚。它们的逆映射$\alpha_0$和$\alpha_\pi$是坐标图。在上半圆上，过渡映射$\alpha_\pi \circ \alpha_0^{-1}$是$\theta \mapsto \theta$；在下半圆上，它是$\theta \mapsto \theta - 2\pi$。因此它是光滑的，同样，它的逆也是光滑的。@exr:smf-circle-charts表明角度坐标图与立体投影坐标图相容。所以这四个坐标图处在$S^1$的同一个光滑结构中。

::: example ex:smf-torus (环面 $T^n$)
环面$T^n = S^1 \times \dots \times S^1$有$n$个因子，由@prop:smf-product，它是$n$维光滑流形。角度图卡的乘积给出$2^n$张图卡，每张图卡对每个角度选择区间$(0, 2\pi)$或$(-\pi, \pi)$。它们的转移映射在其定义域的每一块上都是平移，平移量为$2\pi$的整数倍。对于$n = 2$，这些就是@sec:smf-four-examples的四张图卡，通过$S^1 \times S^1$到旋转环面@eq:smf-torus的同胚得到。@fig:smf-torus-charts展示了这四个定义域。
:::

::: figure fig:smf-torus-charts {fig=g4-smf-torus-charts width=1.0}
四幅环面的角度图。每幅图都着色标出一个坐标图的定义域。如图注所述，每个坐标图都略去了管上$u = 0$或$u = \pi$处的圆，以及孔周围$v = 0$或$v = \pi$处的圆。环面上的每个点都至少落在一个定义域内。
:::

其他乘积给出更多例子：柱面$S^1 \times \mathbb{R}$，维数为$3$的流形$S^2 \times S^1$，以及维数为$4$的$S^2 \times S^2$。

## 球面$S^n$

设$S^n = \{ \mathbf{x} \in \mathbb{R}^{n+1} : \lVert \mathbf{x} \rVert = 1 \}$，坐标为$\mathbf{x} = (x^1, \dots, x^{n+1})$。它有两个自然的坐标图集。立体投影图集有两个坐标图
$$ \varphi_N(\mathbf{x}) = \frac{(x^1, \dots, x^n)}{1 - x^{n+1}} , \qquad \varphi_S(\mathbf{x}) = \frac{(x^1, \dots, x^n)}{1 + x^{n+1}} , $$ {#eq:smf-stereo-n}
逆映射为$\varphi_N^{-1}(\mathbf{u}) = \big( 2\mathbf{u}, \lVert \mathbf{u} \rVert^2 - 1 \big)/\big( \lVert \mathbf{u} \rVert^2 + 1 \big)$，如@ex:smf-stereographic所示。坐标图集有$2n + 2$个坐标图。对$i = 1, \dots, n + 1$，令$U_i^\pm = \{ \mathbf{x} \in S^n : \pm x^i > 0 \}$，这是一个开半球面；再令$\gamma_i^\pm \colon U_i^\pm \to B^n$为忽略坐标$x^i$的映射，其中$B^n$是$\mathbb{R}^n$中的开单位球。逆映射把它恢复：
$$ (\gamma_i^\pm)^{-1}(u^1, \dots, u^n) = \big( u^1, \dots, u^{i-1}, \ \pm\sqrt{1 - \lVert \mathbf{u} \rVert^2}, \ u^i, \dots, u^n \big) . $$
由@prop:smf-graph-charts可知，每一个$\gamma_i^\pm$都是映射到$B^n$的同胚。

这两个图册有一个共同特点。每张图卡都是$\mathbb{R}^{n+1}$的一个开集上一个光滑映射限制到$S^n$上的结果，而每张逆图卡作为映入$\mathbb{R}^{n+1}$的映射都是光滑的。这就足以保证相容性。

::: lemma lem:smf-ambient-charts (来自外围空间的坐标图) {lean="none: this library has not stated it yet"}
设$M \subseteq \mathbb{R}^N$为带有子空间拓扑的拓扑$n$-流形。设$(U, \varphi)$和$(V, \psi)$为$M$的坐标图，使得$\varphi^{-1}$和$\psi^{-1}$作为映射到$\mathbb{R}^N$是光滑的。假设$\varphi$和$\psi$分别是定义在$\mathbb{R}^N$中开集$O_\varphi \supseteq U$和$O_\psi \supseteq V$上的光滑映射$\Phi$和$\Psi$的限制。则这两个坐标图是光滑相容的。
:::

::: proof
在开集$\varphi(U \cap V)$上，有$\psi \circ \varphi^{-1} = \Psi \circ \varphi^{-1}$，因为$\varphi^{-1}$的取值在$U \cap V \subseteq O_\psi$中。这是光滑映射的复合，因此是光滑的。交换两个坐标图，就得到另一个过渡映射。
:::

::: theorem thm:smf-sphere (球面上的一个光滑结构) {lean="none: Mathlib has the stereographic atlas of the sphere, but not the graph charts"}
$S^n$的球极投影图卡和图图卡一起构成一个光滑图册。所以球极投影图册和图图册在$S^n$上定义了同一个光滑结构，即标准光滑结构。
:::

::: proof
我们验证@lem:smf-ambient-charts的条件。关于$\varphi_N$的公式@eq:smf-stereo-n在$\mathbb{R}^{n+1}$的开集$\{ x^{n+1} < 1 \}$上有意义，且在该开集上光滑。$\varphi_S$在$\{ x^{n+1} > -1 \}$上也同样如此。逆映射$\varphi_N^{-1}$是两个多项式之商，分母至少为$1$，所以它在$\mathbb{R}^n$上光滑，$\varphi_S^{-1}$也一样。坐标图$\gamma_i^\pm$是$\mathbb{R}^{n+1}$的一个线性映射（它略去一个坐标）的限制。它的逆映射在$B^n$上光滑，因为那里有$1 - \lVert \mathbf{u} \rVert^2 > 0$，而平方根在$(0, \infty)$上光滑。所以，这$2n + 4$个坐标图中任意两个都相容，且它们覆盖$S^n$。由@thm:smf-maximal-atlas可知，立体投影图集、坐标图集以及它们的并集都包含在同一个极大坐标图集中。
:::

证明中从未写出过渡映射。直接计算仍然有用，可以做检验，也能提供具体数值。取$n = 2$。$\varphi_N^{-1}(\mathbf{u})$的第三个坐标是$(\lVert \mathbf{u} \rVert^2 - 1)/(\lVert \mathbf{u} \rVert^2 + 1)$，它为正恰好当$\lVert \mathbf{u} \rVert > 1$。所以，$U_N$与上半球面$U_3^+$的交集是北半球坐标图中的集合$\lVert \mathbf{u} \rVert > 1$，不是单位圆盘；并且在该集合上$\gamma_3^+ \circ \varphi_N^{-1}(\mathbf{u}) = 2\mathbf{u}/(\lVert \mathbf{u} \rVert^2 + 1)$。计算机检验能发现这样的错误定义域。

程序包`examples/G4/atlas`以这种形式给出了$S^2$的八个坐标图。它对每个有序对运行@alg:smf-transition。在$8 \cdot 7 = 56$个有序对中，恰好有$50$对有重叠：只有相对的两个坐标图$U_i^+$和$U_i^-$互不相交。在每个重叠区域上，雅可比行列式都远离$0$，正如@thm:smf-sphere所预言的。

```go file=examples/G4/atlas/atlas.go region=charts
// Chart is a chart of S^2: its domain as a test on points of S^2, the map Phi to R^2, the inverse Inv, and a test
// for the points of R^2 in the image.
type Chart struct {
    Name  string
    In    func(p Vec3) bool
    Phi   func(p Vec3) Vec2
    Inv   func(u Vec2) Vec3
    Image func(u Vec2) bool
}

// North is the stereographic projection from the north pole (0, 0, 1), defined on S^2 minus that pole.
var North = Chart{
    Name: "north",
    In:   func(p Vec3) bool { return p[2] < 1-1e-9 },
    Phi:  func(p Vec3) Vec2 { return Vec2{p[0] / (1 - p[2]), p[1] / (1 - p[2])} },
    Inv: func(u Vec2) Vec3 {
        r := u[0]*u[0] + u[1]*u[1]
        return Vec3{2 * u[0] / (r + 1), 2 * u[1] / (r + 1), (r - 1) / (r + 1)}
    },
    Image: func(u Vec2) bool { return true },
}

// South is the stereographic projection from the south pole (0, 0, -1), defined on S^2 minus that pole.
var South = Chart{
    Name: "south",
    In:   func(p Vec3) bool { return p[2] > -1+1e-9 },
    Phi:  func(p Vec3) Vec2 { return Vec2{p[0] / (1 + p[2]), p[1] / (1 + p[2])} },
    Inv: func(u Vec2) Vec3 {
        r := u[0]*u[0] + u[1]*u[1]
        return Vec3{2 * u[0] / (r + 1), 2 * u[1] / (r + 1), (1 - r) / (r + 1)}
    },
    Image: func(u Vec2) bool { return true },
}

// Graph returns the graph chart of S^2 on the open hemisphere where the coordinate i has the sign s (+1 or -1). The
// chart forgets the coordinate i, and the inverse puts it back as s sqrt(1 - |u|^2).
func Graph(i int, s float64) Chart {
    keep := [2]int{(i + 1) % 3, (i + 2) % 3}
    if keep[0] > keep[1] {
        keep[0], keep[1] = keep[1], keep[0]
    }
    name := [3]string{"x", "y", "z"}[i]
    if s > 0 {
        name += "+"
    } else {
        name += "-"
    }
    return Chart{
        Name: name,
        In:   func(p Vec3) bool { return s*p[i] > 1e-9 },
        Phi:  func(p Vec3) Vec2 { return Vec2{p[keep[0]], p[keep[1]]} },
        Inv: func(u Vec2) Vec3 {
            var p Vec3
            p[keep[0]], p[keep[1]] = u[0], u[1]
            p[i] = s * math.Sqrt(1-u[0]*u[0]-u[1]*u[1])
            return p
        },
        Image: func(u Vec2) bool { return u[0]*u[0]+u[1]*u[1] < 1 },
    }
}

// GraphAtlas returns the six graph charts of S^2.
func GraphAtlas() []Chart {
    var out []Chart
    for i := 0; i < 3; i++ {
        out = append(out, Graph(i, 1), Graph(i, -1))
    }
    return out
}

// Inversion is the closed form u / |u|^2 of the transition map from the north chart to the south chart.
func Inversion(u Vec2) Vec2 {
    r := u[0]*u[0] + u[1]*u[1]
    return Vec2{u[0] / r, u[1] / r}
}
```

::: check chk:smf-examples
1. 元素恰好为$2 \times 2$且秩恰为$1$的矩阵全体，是$M(2 \times 2, \mathbb{R})$的开子集吗？
2. 乘积$T^3$从$S^1$的两个角度坐标图得到多少个角度坐标图？它的维数是多少？
3. 对$S^2$计算$\gamma_3^+ \circ \varphi_S^{-1}(\mathbf{u})$，并求出它定义在哪些$\mathbf{u}$上。
:::
