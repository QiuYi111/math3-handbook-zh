---
title: 共形度量与曲率
---

每个模型都有一种自然的长度度量方式，商空间继承这种度量。因此，每一个黎曼曲面都具有常曲率的几何结构。最终，这种几何结构给出了关于整函数的皮卡定理。

## 共形度量

::: definition def:unfm-conformal-metric (共形度量)
一个**共形度量**$m$在黎曼面上$X$给出每个坐标图$z$上定义在该图域$z$上的光滑函数$\lambda_z > 0$，使得在两个坐标图的重叠区域中
$$ \lambda_z = \lambda_{w} \left| \frac{dw}{dz} \right| . $$ {#eq:unfm-metric-change}
我们写作 $m = \lambda_z \, |dz|$。折线光滑路径 $\gamma$ 的长度是 $\int_\gamma \lambda_z \, |dz|$，集合 $A$ 的面积是 $\int_A \lambda_z^2 \, dx \, dy$。
:::

::: lean def:unfm-conformal-metric
:::

由@eq:unfm-metric-change和变量替换公式（其雅可比行列式为$|dw/dz|^2$），长度和面积不依赖于坐标图。共形度量等同于黎曼度量$\lambda_z^2 (dx^2 + dy^2)$，在每个坐标图中都保持角度。

局部双全纯映射$F \colon Y \to X$把$m = \lambda_w |dw|$拉回到$Y$上的度量$F^* m = (\lambda_w \circ F) \left| \frac{dF}{dz} \right| |dz|$。若$F^* m = m$，则双全纯映射$F \colon X \to X$是$m$的等距变换。

::: definition def:unfm-curvature (曲率)
共形度量$m = \lambda |dz|$的*曲率*是函数
$$ K = - \frac{\Delta \log \lambda}{\lambda^2} , \qquad \Delta = \frac{\partial^2}{\partial x^2} + \frac{\partial^2}{\partial y^2} . $$ {#eq:unfm-curvature}
:::

::: lean def:unfm-curvature
:::

曲率在每张坐标图中都相同，且$F^* m$的曲率为$K \circ F$。事实上，对局部双全纯的$F$，设$\mu = (\lambda \circ F) |F'|$。函数$\log |F'|$是调和的，且对每个光滑的$u$有$\Delta (u \circ F) = |F'|^2 (\Delta u) \circ F$。所以$\Delta \log \mu = |F'|^2 (\Delta \log \lambda) \circ F$，再除以$\mu^2 = |F'|^2 \, \lambda^2 \circ F$。对坐标图的变换，这就是第一个论断。

## 各模型的度量

::: proposition prop:unfm-hyperbolic-metric (双曲度量) {lean="none: Mathlib has the hyperbolic distance on the upper half-plane but no curvature of a conformal metric"}
设$m_{\mathbb{D}} = \frac{2 |dz|}{1 - |z|^2}$为$\mathbb{D}$上的度量，$m_H = \frac{|dz|}{\operatorname{Im} z}$为$H$上的度量。
1. 从$H$到$\mathbb{D}$的映射$C(z) = \frac{z - i}{z + i}$满足$C^* m_{\mathbb{D}} = m_H$。两个度量的曲率均为$-1$。
2. $\mathbb{D}$和$H$的自同构是这些度量的等距变换。对每个全纯映射$f \colon \mathbb{D} \to \mathbb{D}$和每条路径$\gamma$，$f \circ \gamma$的长度至多为$\gamma$的长度。
3. 在$\mathbb{D}$中从$z$到$w$的路径的最短长度，是@def:conf-hyperbolic-distance的双曲距离$d(z, w)$。在$H$上对应的距离是
$$ \cosh d(z, w) = 1 + \frac{|z - w|^2}{2 \operatorname{Im} z \operatorname{Im} w} . $$ {#eq:unfm-cosh}
:::

::: proof
1. 我们有$C'(z) = \frac{2i}{(z + i)^2}$和$|z + i|^2 - |z - i|^2 = 4 \operatorname{Im} z$。所以
$$ \frac{2 |C'(z)|}{1 - |C(z)|^2} = \frac{4}{|z + i|^2 - |z - i|^2} = \frac{1}{\operatorname{Im} z} . $$
对$m_H$我们得到$\Delta \log \lambda = - \frac{\partial^2}{\partial y^2} \log y = \frac{1}{y^2} = \lambda^2$，所以$K = -1$。拉回不改变这一点。
2. 根据施瓦茨-皮克引理（@thm:conf-schwarz-pick），$\frac{2 |f'|}{1 - |f|^2} \leq \frac{2}{1 - |z|^2}$。沿$\gamma$积分。对于自同构，成立等式。由第1部分可知，对$H$也成立。
3. 由第2部分和@cor:conf-hyperbolic-contraction，自同构不改变两边。所以可以取$z = 0$和$w = r \geq 0$。沿从$0$到$r$的路径，有$|dz| \geq |d|z||$，所以它的长度至少为$\int_0^r \frac{2 \, dt}{1 - t^2} = \log \frac{1 + r}{1 - r} = d(0, r)$。线段正好有这个长度。对$z, w \in H$，计算得$\rho = \left| \frac{C(z) - C(w)}{1 - \overline{C(w)} C(z)} \right| = \left| \frac{z - w}{z - \bar{w}} \right|$，而$d = 2 \operatorname{artanh} \rho$意味着$\cosh d = \frac{1 + \rho^2}{1 - \rho^2}$。现在用$|z - \bar{w}|^2 - |z - w|^2 = 4 \operatorname{Im} z \operatorname{Im} w$。
:::

证明还说明了哪些路径最短：$\mathbb{D}$的直径线段及其在自同构下的像。整条直径及其像（它们或是直径，或是与单位圆正交的弧）是$\mathbb{D}$的*测地线*（@fig:unfm-geodesics）。

::: figure fig:unfm-geodesics {fig=g6-unfm-geodesics width=0.9}
测地线。（a）在$\mathbb{D}$中，它们是直径以及与单位圆正交相交的弧。实线曲线经过一点$a$，虚线曲线不与经过$a$的直径相交。（b）在$H$中，它们是圆心在实轴上的半圆和竖直的半直线。
:::

::: algorithm alg:unfm-hyperbolic-distance (双曲距离)
输入：$H$中的点$z$和$w$。输出：$d(z, w)$。
1. 计算 $\rho = |z - w| / |z - \bar{w}|$。
2. 返回 $2 \operatorname{artanh} \rho$。
:::

::: lean alg:unfm-hyperbolic-distance
:::

```go file=examples/G6/uniformize/uniformize.go region=distance
// Distance returns the hyperbolic distance of two points of the upper
// half-plane.
func Distance(z, w complex128) float64 {
    rho := cmplx.Abs(z-w) / cmplx.Abs(z-cmplx.Conj(w))
    return 2 * math.Atanh(rho)
}
```

例如，$d(i, 2i) = \log 2$。对于$i$和$3 + i$，公式@eq:unfm-cosh给出$\cosh d = 1 + \frac{9}{2} = \frac{11}{2}$和$d = 2.3895$。测试验证这两个值，并且算法与@eq:unfm-cosh一致。它们还比较$\mathbb{D}$上两点与其在$f(z) = z^2$下的像，如@fig:unfm-pick所示。

::: figure fig:unfm-pick {fig=g6-unfm-pick width=0.95}
$f(z) = z^2$的Schwarz–Pick引理。（a）点$z = 0.2 + 0.3i$和$w = -0.5 + 0.4i$以及它们之间的测地线，其中$d(z, w) = 1.744$。（b）它们的像，其中$d(f(z), f(w)) = 1.130$。实线曲线是像之间的测地线。虚线曲线是（a）中测地线的像。它的长度也至多为$1.744$。
:::

::: proposition prop:unfm-area (双曲面积) {lean="none: Mathlib has the hyperbolic distance on the upper half-plane but no hyperbolic area measure"}
$m_{\mathbb{D}}$和$m_H$的面积元素是
$$ \frac{4 \, dx \, dy}{(1 - x^2 - y^2)^2} \quad \text{and} \quad \frac{dx \, dy}{y^2} . $$ {#eq:unfm-area}
$\mathbb{D}$和$H$的自同构保持每个集合的面积。双曲半径为$R$的圆盘面积为$2 \pi (\cosh R - 1)$。
:::

::: proof
前几个公式就是定义$\lambda^2 \, dx \, dy$。等距变换保持面积。因此，可以取$\mathbb{D}$中圆盘的圆心$0$。它是$\{ |z| < r \}$，其中$R = \log \frac{1 + r}{1 - r}$，其面积为
$$ \int_0^r \frac{4 \cdot 2 \pi t \, dt}{(1 - t^2)^2} = 4 \pi \Big( \frac{1}{1 - r^2} - 1 \Big) = \frac{4 \pi r^2}{1 - r^2} = 2 \pi \Big( \frac{1 + r^2}{1 - r^2} - 1 \Big) = 2 \pi (\cosh R - 1) . $$
:::

在平面上的面积是$\pi R^2$。双曲面积更大，并且按$\pi e^R$增长。

## 每个曲面上的度量

::: theorem thm:unfm-curvature-metric (常曲率的度量) {lean="none: the proof uses the uniformization theorem and the curvature of the hyperbolic metric, which Mathlib does not have"}
设$X$为一个黎曼面，$\pi \colon M \to X$为其模型覆盖。
1. $X$具有曲率为$K$的常曲率共形度量：若$M = \mathbb{P}^1$，则$K = 1$；若$M = \mathbb{C}$，则$K = 0$；若$M = \mathbb{D}$，则$K = -1$。
2. 如果$X$是双曲的，那么在$X$上存在唯一的共形度量$m$，满足$\pi^* m = m_{\mathbb{D}}$。该度量不依赖于$\pi$的选择，且$X$的每一个自同构都是它的等距变换。
:::

::: proof
1. 在$M$上取度量$m_M$：在$\mathbb{P}^1$上为$\frac{2 |dz|}{1 + |z|^2}$，在$\mathbb{C}$上为$|dz|$，在$\mathbb{D}$上为$m_{\mathbb{D}}$。第一个度量在$\infty$处也是度量：在$w = 1/z$下，我们有$|dz| = |dw|/|w|^2$，而该公式变为$\frac{2 |dw|}{1 + |w|^2}$。由$\Delta \log(1 + x^2 + y^2) = \frac{4}{(1 + x^2 + y^2)^2}$得$K = 1$。在第二种情形下，$K = 0$。第三种是@prop:unfm-hyperbolic-metric。群$\Gamma$由$m_M$的等距变换组成：在$\mathbb{P}^1$上它是平凡的，在$\mathbb{C}$上它由平移组成，在$\mathbb{D}$上所有自同构都是等距变换。

   在均匀覆盖的连通集$U$上方的一张片$V$上，令$m = ((\pi|_V)^{-1})^* m_M$。覆盖$U$的另一张片是$gV$，其中$g \in \Gamma$，它给出相同的度量，因为$g^* m_M = m_M$。因此$m$在$X$上是良定义的，满足$\pi^* m = m_M$，并且具有$m_M$的曲率。
2. 条件$\pi^* m = m_{\mathbb{D}}$决定了$m$在每个$U$上的取值。另一个覆盖映射是$\pi \circ g$，其中$g \in \operatorname{Aut}(\mathbb{D})$，且$(\pi \circ g)^* m = g^* m_{\mathbb{D}} = m_{\mathbb{D}}$。若$F$是$X$的自同构，则$F \circ \pi$是另一个覆盖映射，因此$\pi^* (F^* m) = (F \circ \pi)^* m = m_{\mathbb{D}}$，且$F^* m = m$。
:::

第 2 部分中的度量是$X$的*双曲度量*。因此，亏格为$g \geq 2$的紧致曲面具有$K = -1$的共形度量。第 10.5 节从多边形计算它的面积，得到$2 \pi (2g - 2)$，它只依赖于$g$。

## 皮卡定理

::: theorem thm:unfm-picard (皮卡小定理) {lean="none: Mathlib has no little theorem of Picard, and the proof in the book uses the uniformization theorem"}
设$f \colon \mathbb{C} \to \mathbb{C}$为整函数，$a \neq b$为$f$不取的两个数。则$f$为常数。
:::

::: proof
映射$z \mapsto \frac{z - a}{b - a}$把$a$映到$0$，把$b$映到$1$。因此可以假设$a = 0$且$b = 1$。则$f$是从$\mathbb{C}$到$X = \mathbb{C} \setminus \{ 0, 1 \}$的全纯映射。由@prop:unfm-list，存在全纯覆盖映射$\pi \colon \mathbb{D} \to X$。由于$\mathbb{C}$是单连通的，$f$有连续提升$\tilde{f} \colon \mathbb{C} \to \mathbb{D}$，满足$\pi \circ \tilde{f} = f$（@cor:covr-simply-connected-lift）。由@lem:unfm-cover，该提升是全纯的。它是有界整函数，因此是常数（@thm:cif-liouville），$f = \pi \circ \tilde{f}$也是常数。
:::

函数$e^z$遗漏一个值$0$，因此需要两个值。证明只用到$X$是双曲的：从$\mathbb{C}$到双曲黎曼面的每个全纯映射都是常数。例如，没有非常数整函数$x(t)$、$y(t)$满足$y^2 = x^5 - 1$。@fig:unfm-picard显示了$\mathbb{C} \setminus \{ 0, 1 \}$的覆盖。

::: figure fig:unfm-picard {fig=g6-unfm-picard width=0.95}
圆盘对$\mathbb{C} \setminus \{ 0, 1 \}$的覆盖。(a) 顶点在单位圆上的测地三角形。每个阴影三角形映到上半平面，每个白色三角形映到下半平面。图中只画了较大的三角形。(b) 去掉$0$和$1$后的平面。三角形的三条边分别映到实轴上的三个区间。中间三角形顶点处的标签表示该映射在该处的极限。
:::

::: check chk:unfm-metrics
1. 求度量 $\frac{4 |dz|}{1 - |z|^2}$ 在 $\mathbb{D}$ 上的曲率。
2. 计算 $d(i, 1 + 2i)$ 在 $H$ 中的值。
3. 设$f$和$g$为整函数，且满足$e^f + e^g = 1$。证明二者均为常数。
:::
