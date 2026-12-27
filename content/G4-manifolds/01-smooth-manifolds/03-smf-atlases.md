---
title: 光滑坐标系
---

拓扑流形有坐标图，我们希望在坐标图中做微积分。如果对$p$处的坐标图$(U, \varphi)$，$f \circ \varphi^{-1}$是光滑的，就应该说$M$上的函数$f$在$p$附近是光滑的。要使这有意义，答案不能依赖所选的坐标图。若$(V, \psi)$是另一个在$p$处的坐标图，那么$f \circ \psi^{-1} = (f \circ \varphi^{-1}) \circ (\varphi \circ \psi^{-1})$在$\psi(p)$附近。因此我们需要坐标变换$\varphi \circ \psi^{-1}$是光滑的。

## 过渡映射

::: definition def:smf-transition (过渡映射)
设$(U, \varphi)$和$(V, \psi)$是拓扑$n$-流形$M$的坐标图。从$\varphi$到$\psi$的**过渡映射**是
$$ \psi \circ \varphi^{-1} \colon \varphi(U \cap V) \to \psi(U \cap V) . $$
:::

::: lean def:smf-transition
:::

集合$\varphi(U \cap V)$和$\psi(U \cap V)$是$\mathbb{R}^n$的开集，因为$U \cap V$是$U$和$V$的开集，并且$\varphi$和$\psi$是同胚。过渡映射是它们之间的同胚，其逆映射是$\varphi \circ \psi^{-1}$。它是$\mathbb{R}^n$的开集之间的映射，所以N2告诉我们，它光滑是什么意思。

::: definition def:smf-compatible (光滑兼容的坐标图)
拓扑流形的两张坐标图$(U, \varphi)$和$(V, \psi)$被称为**光滑相容**，当$U \cap V = \emptyset$，或者两个过渡映射$\psi \circ \varphi^{-1}$和$\varphi \circ \psi^{-1}$都光滑。此时，每个过渡映射都是$\mathbb{R}^n$的开集之间的微分同胚。
:::

::: lean def:smf-compatible
:::

两个方向都需要。从$\mathbb{R}$到$\mathbb{R}$的映射$t \mapsto t^3$是光滑的，也是同胚，但它的逆映射在$0$处不光滑。

::: proposition prop:smf-stereographic-transition (球极投影的过渡映射) {lean="none: this library has not stated it yet"}
$S^2$的球极投影坐标图$\varphi_N$和$\varphi_S$的重叠区域为$S^2 \setminus \{ N, S \}$，它们的像为$\mathbb{R}^2 \setminus \{ \mathbf{0} \}$。过渡映射为
$$ \varphi_S \circ \varphi_N^{-1}(\mathbf{u}) = \frac{\mathbf{u}}{\lVert \mathbf{u} \rVert^2} , \qquad \mathbf{u} \ne \mathbf{0} , $$ {#eq:smf-inversion}
而且它等于自己的逆。它的雅可比行列式是 $-1/\lVert \mathbf{u} \rVert^4$。因此这两个坐标图是光滑相容的。
:::

::: proof
设$p = (x, y, z) = \varphi_N^{-1}(\mathbf{u})$，其中$\mathbf{u} \ne \mathbf{0}$，因此$z \ne \pm 1$。由@ex:smf-stereographic，有$\lVert \mathbf{u} \rVert^2 = (1 + z)/(1 - z)$。所以
$$ \varphi_S(p) = \frac{(x, y)}{1 + z} = \frac{(x, y)}{1 - z} \cdot \frac{1 - z}{1 + z} = \frac{\mathbf{u}}{\lVert \mathbf{u} \rVert^2} . $$
映射$\iota(\mathbf{u}) = \mathbf{u}/\lVert \mathbf{u} \rVert^2$满足$\lVert \iota(\mathbf{u}) \rVert = 1/\lVert \mathbf{u} \rVert$，因此$\iota(\iota(\mathbf{u})) = \mathbf{u}$。它的坐标是分母为$\lVert \mathbf{u} \rVert^2 \ne 0$的多项式商，所以$\iota$是光滑的。记$r^2 = (u^1)^2 + (u^2)^2$，它的雅可比矩阵为
$$ \frac{1}{r^4} \begin{pmatrix} r^2 - 2(u^1)^2 & -2u^1u^2 \\ -2u^1u^2 & r^2 - 2(u^2)^2 \end{pmatrix} , $$
其行列式为$\big( (r^2 - 2(u^1)^2)(r^2 - 2(u^2)^2) - 4(u^1u^2)^2 \big)/r^8 = (r^4 - 2r^4)/r^8 = -1/r^4$。
:::

映射$\iota$是单位圆的反演。@fig:smf-transition展示了它对极坐标网格的作用。从$0$出发的每条射线都映到自身，半径为$r$的圆映到半径为$1/r$的圆，单位圆保持不变。雅可比行列式的符号为负：$\iota$会反转定向。

::: figure fig:smf-transition {fig=g4-smf-transition width=0.9}
两个球极投影坐标图之间的过渡映射$\mathbf{u} \mapsto \mathbf{u}/\lVert \mathbf{u} \rVert^2$。（a）半径为$0.5$、$1$和$2$的极坐标网格，其中有一个阴影扇形。（b）其像：半径为$0.5$和$2$的圆互换，射线和单位圆保持不变，扇形移到单位圆外。
:::

## 图册

::: definition def:smf-atlas (光滑图册)
拓扑$n$维流形$M$的一个**光滑图册**是一族坐标图$\mathcal{A} = \{ (U_\alpha, \varphi_\alpha) \}$，它们的定义域覆盖$M$，并且任意两张坐标图都光滑相容。
:::

::: lean def:smf-atlas
:::

由@prop:smf-stereographic-transition，这两张球极投影坐标图构成$S^2$的一个光滑图册。同一个空间可以有许多图册。按@sec:smf-four-examples，$S^2$的六张图像坐标图构成第二个光滑图册，@sec:smf-examples表明它给出的微积分与第一个相同。为了说清“相同”是什么意思，我们收集所有与一个图册相容的坐标图。

::: lemma lem:smf-compatible-pair (与图册相容的两张坐标图)
设$\mathcal{A}$是$M$的一个光滑图册，$(U, \varphi)$和$(V, \psi)$是$M$上的坐标图，且它们与$\mathcal{A}$中每张坐标图都光滑相容。则$(U, \varphi)$和$(V, \psi)$彼此光滑相容。
:::

::: proof
设$\mathbf{x} \in \varphi(U \cap V)$，并设$p = \varphi^{-1}(\mathbf{x})$。选取$\mathcal{A}$中的一张坐标图$(W, \theta)$，满足$p \in W$。在包含$\mathbf{x}$的开集$\varphi(U \cap V \cap W)$上，有
$$ \psi \circ \varphi^{-1} = (\psi \circ \theta^{-1}) \circ (\theta \circ \varphi^{-1}) . $$
由假设，两个因子都是光滑的。因此$\psi \circ \varphi^{-1}$在其定义域上每一点附近都光滑，而光滑性是局部性质。将$\varphi$和$\psi$互换，同样的论证表明$\varphi \circ \psi^{-1}$是光滑的。
:::

::: lean lem:smf-compatible-pair
:::

相容性一般不具有传递性：$\mathbb{R}$上的坐标图$t \mapsto t^3$和$t \mapsto t$分别都与开集$(1, 2)$上的坐标图$t \mapsto t^3$相容，但它们彼此不相容。该引理需要中间坐标图的定义域覆盖$M$。

::: definition def:smf-maximal-atlas (极大图册)
$M$的一个光滑图册$\mathcal{A}$称为**极大图册**，是指它不包含在任何更大的光滑图册中。此时，凡是与$\mathcal{A}$中所有坐标图都光滑相容的坐标图，都已经属于$\mathcal{A}$。
:::

::: lean def:smf-maximal-atlas
:::

::: theorem thm:smf-maximal-atlas (每个图册都包含在一个极大图册中) {lean="none: this library has not stated it yet"}
设$\mathcal{A}$是拓扑流形$M$的一个光滑坐标系。

1. $M$中所有与$\mathcal{A}$中每张坐标图都光滑相容的坐标图构成的族$\overline{\mathcal{A}}$是一个极大光滑图册。它是唯一包含$\mathcal{A}$的极大光滑图册。
2. 两个光滑图册$\mathcal{A}$和$\mathcal{B}$给出相同的极大图册，当且仅当$\mathcal{A} \cup \mathcal{B}$是光滑图册。
:::

::: proof
1. 由图册的定义，$\mathcal{A}$中的每张坐标图都与$\mathcal{A}$中其他坐标图相容；由于它到自身的过渡映射是恒等映射，它也跟自己相容。因此$\mathcal{A} \subseteq \overline{\mathcal{A}}$，而且$\overline{\mathcal{A}}$的定义域覆盖$M$。由@lem:smf-compatible-pair，$\overline{\mathcal{A}}$中的任意两张坐标图彼此相容。因此$\overline{\mathcal{A}}$是光滑图册。

它是极大的。设$(U, \varphi)$是一张与$\overline{\mathcal{A}}$中每张坐标图都相容的坐标图。那么它与$\mathcal{A} \subseteq \overline{\mathcal{A}}$中每张坐标图都相容，因此属于$\overline{\mathcal{A}}$。极大图册是唯一的。设$\mathcal{M}$是满足$\mathcal{A} \subseteq \mathcal{M}$的一个极大图册。$\mathcal{M}$中每张坐标图都与$\mathcal{A}$中每张坐标图相容，所以$\mathcal{M} \subseteq \overline{\mathcal{A}}$。由于$\mathcal{M}$是极大的，而$\overline{\mathcal{A}}$是图册，故$\mathcal{M} = \overline{\mathcal{A}}$。

2. 假设$\mathcal{A} \cup \mathcal{B}$是光滑图册。它的极大图册包含$\mathcal{A}$和$\mathcal{B}$，因此由第1部分，它等于$\overline{\mathcal{A}}$和$\overline{\mathcal{B}}$。反过来，假设$\overline{\mathcal{A}} = \overline{\mathcal{B}}$。那么$\mathcal{A} \cup \mathcal{B}$属于这个极大图册，所以它的坐标图两两相容，且它们的定义域覆盖$M$。
:::

::: definition def:smf-smooth-structure (光滑结构)
拓扑流形$M$上的**光滑结构**是$M$的一个极大光滑图册。
:::

::: lean def:smf-smooth-structure
:::

::: definition def:smf-smooth-manifold (光滑流形)
$n$维**光滑流形**是一个拓扑$n$流形$M$，连同$M$上的一个光滑结构。
:::

::: lean def:smf-smooth-manifold
:::

::: definition def:smf-chart (光滑坐标图)
设$M$是光滑流形。$M$的一张**光滑坐标图**是属于其光滑结构的坐标图。**光滑坐标球**是光滑坐标图$(U, \varphi)$的定义域$U$，其中$\varphi(U)$是$\mathbb{R}^n$中的开球。
:::

::: lean def:smf-chart
:::

实际上，我们从不写出极大图册。它太大了：例如，它包含每张光滑坐标图限制到其定义域每个开子集上的坐标图。我们给出一个光滑图册，由@thm:smf-maximal-atlas它确定一个光滑结构。所以，带有这两张球极投影坐标图的$S^2$是光滑流形。当我们说“$S^2$的一张光滑坐标图”时，指的是与这两张坐标图相容的任意坐标图。光滑流形的每一点都位于某个光滑坐标球内，因为可以把一张光滑坐标图限制到$\varphi(U)$中以$\varphi(p)$为中心的一个球上。

从现在起，除非另有说明，“流形”指光滑流形，“流形的坐标图”指光滑坐标图。

## 直线上的两种结构

::: proposition prop:smf-cube-root (坐标图$t^3$) {lean="none: this library has not stated it yet"}
地图$\varphi(t) = t$和$\psi(t) = t^3$是$\mathbb{R}$的图表，定义域为$\mathbb{R}$。每一个都是独立的光滑坐标系，且二者不光滑兼容。因此，它们在$\mathbb{R}$上给出了两种不同的光滑结构。
:::

::: proof
映射$\psi$是$\mathbb{R}$上的连续双射，其连续逆映射为$t \mapsto t^{1/3}$，所以它是同胚，并且$(\mathbb{R}, \psi)$是一张图卡。只含一张图卡的图册是光滑图册，因为一张图卡到自身的转移映射是恒等映射。转移映射$\varphi \circ \psi^{-1}(t) = t^{1/3}$在$0$处的差商是$h^{1/3}/h = h^{-2/3}$，当$h \to 0$时它无界。所以它在$0$处不可微，这些图卡不相容。由@thm:smf-maximal-atlas，这两个极大图册不同。
:::

@fig:smf-cube-root展示了两张坐标图之间的两个过渡映射。立方根在$0$处有竖直切线。这两种结构是不同的坐标图集合。第二章表明，映射$t \mapsto t^{1/3}$是从带坐标图$\psi$的$\mathbb{R}$到带坐标图$\varphi$的$\mathbb{R}$的微分同胚，所以这两个流形在微分同胚意义下相同。

::: figure fig:smf-cube-root {fig=g4-smf-cube-root width=0.8}
$\mathbb{R}$的坐标图$\varphi(t) = t$和$\psi(t) = t^3$之间的过渡映射。（a）$\psi \circ \varphi^{-1}(t) = t^3$是光滑的。（b）$\varphi \circ \psi^{-1}(t) = t^{1/3}$在$0$处有竖直切线，因此不光滑。
:::

带两个原点的直线以另一种形式体现了同样的道理。

::: proposition prop:smf-two-origins (带两个原点的直线有一个光滑图册) {lean="none: this library has not stated it yet"}
设$L$为带两个原点的直线，坐标图$\varphi_i \colon U_i \to \mathbb{R}$把$0_i$映到$0$，并把其他每个点$x$映到$x$。这两张坐标图构成一个光滑图册，而$L$是第二可数的，却不是豪斯多夫的。
:::

::: proof
重叠区域$U_1 \cap U_2$是去掉两个原点的$L$，并且$\varphi_1(U_1 \cap U_2) = \mathbb{R} \setminus \{ 0 \}$。过渡映射$\varphi_2 \circ \varphi_1^{-1}$是$\mathbb{R} \setminus \{ 0 \}$上的恒等映射，因此是光滑的。另外两个结论见@prop:spq-two-origins和@sec:smf-charts中的说明。
:::

所以光滑过渡映射并不能使一个空间成为豪斯多夫空间。这就是为什么光滑流形的定义从拓扑流形开始。

## 坐标图引理

我们常常有一个集合，带有自然的坐标映射，但还没有拓扑。下一个定理一步就构造出拓扑和光滑结构。@sec:smf-projective将它用于格拉斯曼流形。

::: theorem thm:smf-chart-lemma (光滑流形坐标图引理) {lean="none: this library has not stated it yet"}
设$M$是一个集合，$\{ U_\alpha \}$是$M$的一族子集，并带有映射$\varphi_\alpha \colon U_\alpha \to \mathbb{R}^n$。假设：

1. 每个$\varphi_\alpha$都是单射，且$\varphi_\alpha(U_\alpha)$在$\mathbb{R}^n$中是开集；
2. 对所有的$\alpha$和$\beta$，集合$\varphi_\alpha(U_\alpha \cap U_\beta)$在$\mathbb{R}^n$中是开集；
3. 当$U_\alpha \cap U_\beta \ne \emptyset$时，映射$\varphi_\beta \circ \varphi_\alpha^{-1} \colon \varphi_\alpha(U_\alpha \cap U_\beta) \to \varphi_\beta(U_\alpha \cap U_\beta)$是光滑的；
4. 这些集合$U_\alpha$中有可数多个覆盖$M$；
5. 对于$p \ne q$中的$M$，存在包含$p$和$q$的$U_\alpha$，或者存在不相交的集合$U_\alpha \ni p$和$U_\beta \ni q$。

于是，$M$上恰好存在一个拓扑，使得每个$U_\alpha$都是开集，并且每个$\varphi_\alpha$都是到其像上的同胚。在这个拓扑下，$M$是拓扑$n$-流形，$\{ (U_\alpha, \varphi_\alpha) \}$是$M$的光滑图册。
:::

::: proof
令$\mathcal{B}$是集合$\varphi_\alpha^{-1}(V)$所成的族，其中$V$在$\mathbb{R}^n$中开。我们证明$\mathcal{B}$是一个拓扑的基。这些集合覆盖$M$，因为$U_\alpha = \varphi_\alpha^{-1}(\varphi_\alpha(U_\alpha))$也覆盖它。对于其中两个集合，
$$ \varphi_\alpha^{-1}(V) \cap \varphi_\beta^{-1}(W) = \varphi_\alpha^{-1}\Big( V \cap (\varphi_\beta \circ \varphi_\alpha^{-1})^{-1}(W) \Big) , $$
其中$\varphi_\beta \circ \varphi_\alpha^{-1}$是$\varphi_\alpha(U_\alpha \cap U_\beta)$上的映射，由条件3给出。由条件2和条件3可知，这个映射在开集上连续，因此$W$的原像在$\mathbb{R}^n$中是开集。所以这个交集包含于$\mathcal{B}$，并且$\mathcal{B}$是基。

在这个拓扑中，每个$U_\alpha$都是开集。映射$\varphi_\alpha$在$U_\alpha$上连续，因为$\varphi_\alpha^{-1}(V)$是基中的集合。它也是开映射：取$V = \varphi_\alpha(U_\alpha)$时，上面的公式表明$\varphi_\alpha$把$U_\alpha \cap \varphi_\beta^{-1}(W)$映到开集上。所以$\varphi_\alpha$是到其开像上的同胚。在具有这两个性质的任意拓扑中，$\mathcal{B}$中的每个集合都是开集，并且每个开集$O$都是$O \cap U_\alpha = \varphi_\alpha^{-1}(\varphi_\alpha(O \cap U_\alpha))$这类集合的并，而这些集合都属于$\mathcal{B}$。因此这个拓扑是唯一的。

尚需验证流形的条件。$M$由坐标卡可知，它是局部欧几里得的。它是豪斯多夫的：同一个$U_\alpha$中两个点，在$U_\alpha$中各有互不相交的邻域；而$\mathbb{R}^n$中某个开集与它是同胚的；此外，不相交集合$U_\alpha$和$U_\beta$中的两个点可由这两个邻域分开。它是第二可数的：每个$U_\alpha$都有可数基，因为它同胚于$\mathbb{R}^n$中某个开集；并且，可数多个$U_\alpha$覆盖$M$。最后，由条件3，坐标卡之间是光滑相容的。
:::

在有两个原点的直线上，条件5对点$0_1$和$0_2$不成立。

## 用计算机检验图册

用计算机检验图册能很快发现错误，例如坐标图里的符号错误或定义域错误。软件包`examples/G4/atlas`用四个函数描述$S^2$的一个坐标图：对其定义域内各点的检验、映射$\varphi$、逆映射$\varphi^{-1}$，以及对其像内各点的检验。

::: algorithm alg:smf-transition (检验图册中过渡映射的方法)
两个图表$(U, \varphi)$和$(V, \psi)$的$S^2$，一个正方形$[-L, L]^2$，一个网格尺寸$n$和一个边距$m > 0$。

1. 对$[-L, L]^2$中$n \times n$网格的每个点$\mathbf{u}$，检验$\mathbf{u}$以及距它$m$的八个点是否都在$\varphi(U \cap V)$中。若不是，就到下一个点。
2. 计算 $p = \varphi^{-1}(\mathbf{u})$，并记录 $\lVert \varphi(p) - \mathbf{u} \rVert$。
3. 用步长$h = 10^{-6}$的中心差分法，计算$\psi \circ \varphi^{-1}$在$\mathbf{u}$处的雅可比矩阵，并记录其行列式的绝对值。
4. 返回测试的点的数量、第2步的最大误差以及第3步的最小行列式。
:::

```go file=examples/G4/atlas/atlas.go region=transition
// Transition returns the transition map from chart a to chart b, u -> b.Phi(a.Inv(u)), and reports whether u lies
// in the image under a of the overlap of the two domains.
func Transition(a, b Chart, u Vec2) (Vec2, bool) {
    if !a.Image(u) {
        return Vec2{}, false
    }
    p := a.Inv(u)
    if !a.In(p) || !b.In(p) {
        return Vec2{}, false
    }
    return b.Phi(p), true
}

// Jacobian returns the 2 by 2 Jacobian matrix of the transition from a to b at u, by central differences with the
// step h, and its determinant.
func Jacobian(a, b Chart, u Vec2, h float64) (j [2][2]float64, det float64) {
    for c := 0; c < 2; c++ {
        up, um := u, u
        up[c] += h
        um[c] -= h
        fp, _ := Transition(a, b, up)
        fm, _ := Transition(a, b, um)
        for r := 0; r < 2; r++ {
            j[r][c] = (fp[r] - fm[r]) / (2 * h)
        }
    }
    return j, j[0][0]*j[1][1] - j[0][1]*j[1][0]
}

// Report is the result of a test of one transition map.
type Report struct {
    From, To   string
    Samples    int     // the sample points that lie in the overlap
    MaxRoundup float64 // the largest |a.Phi(a.Inv(u)) - u|
    MinAbsDet  float64 // the smallest |det| of the Jacobian at the samples
}

// Check evaluates the transition map from a to b at the n by n points of the grid [-L, L]^2 that lie in the image of
// the overlap, at a distance at least margin from the edge of that image. It checks that a.Inv is a right inverse of
// a.Phi there, and records the smallest |det| of the Jacobian of the transition map.
func Check(a, b Chart, n int, L, margin float64) Report {
    rep := Report{From: a.Name, To: b.Name, MinAbsDet: math.Inf(1)}
    for i := 0; i < n; i++ {
        for k := 0; k < n; k++ {
            u := Vec2{-L + 2*L*(float64(i)+0.5)/float64(n), -L + 2*L*(float64(k)+0.5)/float64(n)}
            if !inside(a, b, u, margin) {
                continue
            }
            rep.Samples++
            back := a.Phi(a.Inv(u))
            rep.MaxRoundup = math.Max(rep.MaxRoundup, math.Hypot(back[0]-u[0], back[1]-u[1]))
            _, det := Jacobian(a, b, u, 1e-6)
            rep.MinAbsDet = math.Min(rep.MinAbsDet, math.Abs(det))
        }
    }
    return rep
}

// inside reports whether the disc of radius margin about u lies in the image of the overlap, tested at its centre
// and eight points of its edge.
func inside(a, b Chart, u Vec2, margin float64) bool {
    if _, ok := Transition(a, b, u); !ok {
        return false
    }
    for k := 0; k < 8; k++ {
        t := float64(k) * math.Pi / 4
        if _, ok := Transition(a, b, Vec2{u[0] + margin*math.Cos(t), u[1] + margin*math.Sin(t)}); !ok {
            return false
        }
    }
    return true
}
```

在两个立体投影图中，测试在1000个随机点上与@prop:smf-stereographic-transition一致。下表给出了四个雅可比矩阵。每个矩阵都是一个反射的倍数，因为$\iota$保持角度但反转了方向。

| $\mathbf{u}$ | $\varphi_S \circ \varphi_N^{-1}$的雅可比矩阵 | 行列式 |
| --- | --- | --- |
| $(1, 0)$ | $\begin{pmatrix} -1 & 0 \\ 0 & 1 \end{pmatrix}$ | $-1$ |
| $(2, 0)$ | $\begin{pmatrix} -1/4 & 0 \\ 0 & 1/4 \end{pmatrix}$ | $-1/16$ |
| $(1, 1)$ | $\begin{pmatrix} 0 & -1/2 \\ -1/2 & 0 \end{pmatrix}$ | $-1/4$ |
| $(1/2, 0)$ | $\begin{pmatrix} -4 & 0 \\ 0 & 4 \end{pmatrix}$ | $-16$ |

行列式很小，说明过渡映射可能在某一点不是微分同胚。在网格点上检验无法证明光滑性，因为网格可能漏掉像$t^{1/3}$这样的映射的唯一坏点。

::: check chk:smf-atlases
1. 求过渡映射$\varphi_S \circ \varphi_N^{-1}$及其在$\mathbf{u} = (3, 4)$处的雅可比行列式。
2. $\psi(t) = t^3 + t$与$\mathbb{R}$的恒等坐标图是否光滑相容？
3. 设$\mathcal{A}$是$\mathbb{R}$上的图册$\{ (\mathbb{R}, t \mapsto t) \}$。坐标图$(0, \infty) \to \mathbb{R}$，$t \mapsto \log t$，是否在$\mathcal{A}$的最大图册中？
:::
