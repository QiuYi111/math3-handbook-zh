---
title: 边界行为与科贝函数
---

映射定理对边界没有说明。本节先说明当边界是一条曲线时边界处的情形，然后给出单叶映射的像的大小的界。

## Jordan区域

设$J$是 Jordan 曲线。由 Jordan 曲线定理（@thm:jordan-curve），它的补集有两个分支：有界的内部$U$和无界的外部，且$J$是这两个分支的边界。$U$的补集是$J$与外部之并。这个集合闭、连通且无界，所以由@ex:rmt-complement，$U$单连通。因此 Jordan 曲线的内部有黎曼映射。

::: theorem thm:rmt-caratheodory (卡拉泰奥多里) {lean="none: the theorem of Caratheodory on the boundary is not in Mathlib; the proof is long"}
设$U$为Jordan曲线$J$的内部，且$f \colon U \to \mathbb{D}$是共形的。则$f$可延拓为$\bar U = U \cup J$到闭单位圆盘$\bar{\mathbb{D}}$的同胚。
:::

我们这里不证明该定理。关键一步证明$f^{-1}$在$\mathbb{D}$上一致连续，并对小圆弧的像的长度给出估计，而@exr:rmt-caratheodory正是通过这一步证明的。

该延拓把$J$映到单位圆周上，并保持其上点的顺序。因此，Jordan 区域的黎曼映射由三个边界值确定。在$J$上按正序取三点，在单位圆周上按正序取三点。那么恰好有一个从$U$到$\mathbb{D}$的共形映射把前三点组映到后三点组，因为圆盘的自同构在边界点三元组上的作用与@thm:conf-disc-automorphisms中的莫比乌斯变换相同。

对多边形$P$，该定理给出 Schwarz-Christoffel 公式（@thm:conf-schwarz-christoffel）的条件。将$P$的黎曼映射与凯莱映射复合。所得映射把$P$的内部共形映到$\mathbb{H}$，并可延拓到边界；它的逆把实轴上的某些点$x_1 < \dots < x_n$映到多边形的顶点。所以每个多边形都是$\mathbb{H}$在某个 Schwarz-Christoffel 积分下的像。该定理证明了合适的预顶点$x_k$存在，但没有计算它们。

## Koebe 函数

一个单连通区域从某一点观察时的大小，由共形半径来度量。对于有界的凸区域，这个数值接近到边界的距离。下一个函数展示了两者可能相差多大。

::: definition def:rmt-koebe-function (Koebe 函数)
**Koebe 函数**为
$$ k(z) = \frac{z}{(1 - z)^2} = \sum_{n=1}^{\infty} n z^n, \qquad z \in \mathbb{D}. $$ {#eq:rmt-koebe}
:::

::: lean def:rmt-koebe-function
:::

::: proposition prop:rmt-koebe-image (Koebe 函数的像) {lean="none: this library has only the value and the derivative at 0, not the image of the function"}
Koebe 函数在$\mathbb{D}$上是单叶的，满足$k(0) = 0$和$k'(0) = 1$，并且$k(\mathbb{D}) = \mathbb{C} \setminus (-\infty, -\frac14]$。
:::

::: proof
对$z \in \mathbb{D}$，我们有
$$ k(z) = \frac14 \left( \left( \frac{1 + z}{1 - z} \right)^2 - 1 \right). $$
莫比乌斯变换$z \mapsto \frac{1 + z}{1 - z}$把$\mathbb{D}$双射映到右半平面$\{ \operatorname{Re} w > 0 \}$。映射$w \mapsto w^2$把右半平面双射映到$\mathbb{C} \setminus (-\infty, 0]$。最后一步$v \mapsto \frac14 (v - 1)$把$\mathbb{C} \setminus (-\infty, 0]$映到$\mathbb{C} \setminus (-\infty, -\frac14]$。单射映射的复合是单射。幂级数给出$k(0) = 0$和$k'(0) = 1$。
:::

@fig:rmt-koebe-function展示了圆和半径的像。靠近边界的圆绕过切口折叠，从$0$到$-1$的半径终止于切口的尖端$-\frac14$。

::: figure fig:rmt-koebe-function {fig=n5-rmt-koebe-function width=1}
Koebe 函数把圆$|z| = 0.2, 0.4, 0.6, 0.8$和单位圆盘的十二条半径映到去掉射线$(-\infty, -\frac14]$的平面。虚线圆的半径为$\frac14$；从$0$到$-1$的半径的像终止于它的点$-\frac14$。
:::

所以 Koebe 函数是一个归一化的单叶映射，其像包含$D(0, \frac14)$，但不包含以$0$为中心的更大的圆盘。下一个定理说明这是最坏的情形。

::: theorem thm:rmt-koebe-quarter (Koebe 四分定理) {lean="none: the area theorem and the bound of Bieberbach are not in Mathlib; the proof is long"}
设$f$在$\mathbb{D}$上单叶，且满足$f(0) = 0$与$f'(0) = 1$。则$f(\mathbb{D}) \supseteq D(0, \frac14)$成立。柯比函数表明常数$\frac14$不能再增大。
:::

我们称@thm:rmt-koebe-quarter为**柯比四分之一定理**。柯比证明了存在某个常数使结论成立，比贝尔巴赫找到了这个值$\frac14$。证明用到了单叶映射的系数面积估计，而@exr:rmt-quarter由此得出。我们只在下一条推论中用到这个定理。

::: corollary cor:rmt-conformal-radius (共形半径和距离) {lean="none: rests on thm:rmt-koebe-quarter"}
设$U \ne \mathbb{C}$单连通，$a \in U$，$d$是点$a$到$\mathbb{C} \setminus U$的距离，$f$是$U$上以$a$为基点的黎曼映射。则
$$ \frac{1}{4d} \le f'(a) \le \frac{1}{d}. $$ {#eq:rmt-conformal-radius}
所以共形半径 $R = 1/f'(a)$ 满足 $d \le R \le 4d$。
:::

::: proof
圆盘$D(a, d)$位于$U$中。映射$z \mapsto f(a + dz)$把$\mathbb{D}$映入$\mathbb{D}$，并把$0$映到$0$，所以由施瓦茨引理（@thm:conf-schwarz-lemma），它在$0$处的导数$d f'(a)$至多为$1$。于是得到$f'(a) \le 1/d$。

反函数$g = f^{-1}$把$\mathbb{D}$映满$U$，且$g(0) = a$、$g'(0) = R$。映射$(g - a)/R$单叶且已正规化，所以由@thm:rmt-koebe-quarter，其像包含$D(0, \frac14)$。因此$U$包含$D(a, \frac{R}{4})$，且$d \ge \frac{R}{4}$。
:::

两个界都能取到。对于以$a$为心的圆盘，有$R = d$。对于割平面$\mathbb{C} \setminus (-\infty, 0]$和$a = 1$，有$d = 1$，且黎曼映射$\frac{\sqrt{z} - 1}{\sqrt{z} + 1}$在$1$处的导数为$\frac14$，所以$R = 4 = 4d$。

::: check chk:rmt-boundary
设$f$是$\mathbb{D}$上的单叶映射，满足$f(0) = 0$和$f'(0) = 2$。以$0$为心的圆盘中，哪一个一定包含在$f(\mathbb{D})$中？
:::

