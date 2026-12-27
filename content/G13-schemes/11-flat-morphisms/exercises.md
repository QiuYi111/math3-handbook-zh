---
title: 练习
---

::: exercise exr:flm-integers {level=1}
下列环$\mathbb{Z}[x]/(2x)$、$\mathbb{Z}[x]/(2x - 1)$和$\mathbb{Z}[x]/(x^2 - 2)$中，哪些是$\mathbb{Z}$上的平坦环？哪些是忠实平坦的？
:::

::: exercise exr:flm-two-points {level=1}
求仿射直线上$k$上点$0$和$t$当$t \to 0$时的平坦极限，以及$n$个点$0, t, 2t, \dots, (n - 1)t$当$k = \mathbb{Q}$时的平坦极限。
:::

::: exercise exr:flm-fibre-dimensions {level=1}
在代数闭域上，计算从$\mathbb{A}^2$到$\mathbb{A}^2$的态射$(x, y) \mapsto (x, xy)$和$(x, y) \mapsto (x^2, xy)$在$\mathbb{A}^2$的闭点处纤维的维数。这些态射平坦吗？
:::

::: exercise exr:flm-nodal-polynomial {level=1}
设$F \in k[w, x, y]$为次数为$d \ge 1$、具有$F(1, 0, 0) = 0$的形式，且设$I = (z^2, xz, yz, F) \subseteq k[w, x, y, z]$。在没有平坦族的情况下，计算$I$的希尔伯特多项式：先计算$z$的倍数。与@eq:flm-cubic-limit比较。
:::

::: exercise exr:flm-closed-open {level=2}
1. 设$i : Z \to X$是平坦且有限表示的闭浸入。证明$i(Z)$在$X$中是开集。对仿射片的理想，比较$I$和$I^2$。
2. 用$\prod_{n \ge 1}\mathbb{F}_2$中环@exr:flt-not-projective的例子说明，平坦的闭浸入不一定是开映射。
:::

::: exercise exr:flm-node {level=2}
设$k$为任意域，$A = k[x, y]/(y^2 - x^2(x + 1))$。证明$x \mapsto s^2 - 1$、$y \mapsto s^3 - s$定义了一个单射有限同态$A \to k[s]$，且它不是平坦的。
:::

::: exercise exr:flm-three-points {level=2}
求仿射平面中$t \to 0$的平坦极限。

1. 三个点$(0, 0)$、$(t, 0)$、$(0, t)$。
2. 三个点$(0, 0)$、$(t, t^2)$、$(-t, t^2)$，其中$\operatorname{char} k \neq 2$。

两个极限作为方案是否同构？
:::

::: exercise exr:flm-generic-fibre {level=2}
设$f : X \to S$是有限型平坦态射，且$X \neq \varnothing$与$S$不可约。证明$f(X)$包含$S$的泛点。“有限型”是必需的吗？举一个例子，说明“平坦”是必需的。
:::

::: exercise exr:flm-squares {level=2}
设$f : \mathbb{A}^2_k \to \mathbb{A}^2_k$，其中$(x, y) \mapsto (x^2, y^2)$，域$k$任意。

1. 证明$f$是平坦的，且$k[x, y]$在$k[x^2, y^2]$上是秩为$4$的自由模。
2. 描述原点处的纤维。$f$在何处光滑？区分情况$\operatorname{char} k = 2$。
:::

::: exercise exr:flm-degree {level=3}
设$f : X \to S$是有限且平坦的，设$S$是连通且局部诺特的。

1. 证明$f_\ast\mathcal{O}_X$是局部自由的，并且$\deg f = \dim_{\kappa(s)}\Gamma(X_s, \mathcal{O}_{X_s})$与$s$无关。
2. 证明若$X \neq \varnothing$成立，则$f$是满射；若$\deg f = 1$成立，则$f$是同构。
:::

::: exercise exr:flm-sequence {level=3}
设$A$、$B$、$M$和$\mathfrak{m}$如@lem:flm-slicing所述，并设$b_1, \dots, b_r \in \mathfrak{n}$。如果对所有$0 \le i < r$，$b_{i + 1}$在$M'/(b_1, \dots, b_i)M'$上是单射，就称序列在模$M'$上是*正则*的。

1. 设该序列在$M/\mathfrak{m}M$上是正则的。证明它在$M$上也是正则的，且$M/(b_1, \dots, b_r)M$关于$A$是平坦的。
2. 反过来，设该序列在$M$上是正则的，且对所有$i$，$M/(b_1, \dots, b_i)M$关于$A$是平坦的。证明该序列在$M/\mathfrak{m}M$上是正则的。
:::

::: exercise exr:flm-quotient {level=3}
设$\operatorname{char} k \neq 2$，并设$R$是由所有满足$F(-x, -y) = F(x, y)$的$F \in k[x, y]$组成的环。

1. 证明$R = k[x^2, xy, y^2]$，并证明$\operatorname{Spec} k[x, y] \to \operatorname{Spec} R$是有限的且不平坦的。
2. 证明它在一点之外是平坦的。
:::

::: exercise exr:flm-isomorphism {level=3}
1. 设$A \to B$忠实平坦，且$q : \operatorname{Spec} B \to \operatorname{Spec} A$。设$Z \subseteq \operatorname{Spec} A$是一个集合，使$q^{-1}(Z) = V(J)$是闭集。证明$Z$是闭集。利用$I = J \cap A$之上的极小素理想，并用向下性质。
2. 设$K/k$为任意的域扩张，$f : X \to Y$是定义在$k$上的方案态射，且$f_K : X_K \to Y_K$是同构。证明$f$是同构。
:::

::: exercise exr:flm-finite {level=3}
设$A \to A'$忠实平坦。

1. 设$B$是$A$-代数，且$B \otimes_A A'$是有限$A'$-代数。证明$B$是有限$A$-代数。因此，“有限”对仿射方案的态射是可以下降的。
2. 说明“自由”不具有向下传递性：找出$A \to A'$和一个有限生成的$A$-模$M$，它不是自由模，但其某个子模$M \otimes_A A'$是自由模。
:::

::: exercise exr:flm-real-forms {level=3}
设$Y$是$\mathbb{P}^1_{\mathbb{R}}$在$\mathbb{C}$上的一个形式。固定同构$Y_{\mathbb{C}} \cong \mathbb{P}^1_{\mathbb{C}}$。

1. 证明：$Y_{\mathbb{C}}$上的共轭变为$\mathbb{P}^1_{\mathbb{C}}$上的$v \mapsto M\bar{v}$，其中$M \in \operatorname{GL}_2(\mathbb{C})$且$M\overline{M} = \lambda \cdot 1$；并证明$\lambda$是实数。证明可以取$\lambda = \pm 1$。
2. 当$\lambda = 1$时，证明$Y \cong \mathbb{P}^1_{\mathbb{R}}$。
3. 证明当$\lambda = -1$时，$Y$同构于@ex:flm-conic中的二次曲线$Q$。因此恰好有两种形式。
:::

::: exercise exr:flm-miracle {level=4 source=matsumura1986}
诺特局部环$B$如果$B$的某个参数系在$B$上是正则序列，就称为*Cohen-Macaulay*环。你可以使用以下事实：此时每个参数系都是正则序列。设$(A, \mathfrak{m}) \to (B, \mathfrak{n})$是诺特局部环的局部同态，其中$A$正则，$B$是Cohen-Macaulay环，且$\dim B = \dim A + \dim B/\mathfrak{m}B$。

1. 证明：$\mathfrak{m}$的极小生成系$x_1, \dots, x_d$在$B$中映为某个参数系的一部分。
2. 证明$B$对$A$是平坦的。用$d$和@exr:flt-local-criterion进行归纳。
3. 设$X$和$S$是域$k$上有限型的不可约光滑方案，设$f : X \to S$是态射，且所有非空纤维的维数都是$\dim X - \dim S$。证明$f$是平坦的。
:::

::: exercise exr:flm-random {level=2 compute=true}
1. 取$w, x, y, z$中的两个线性形式，系数取$\mathbb{Q}[t]$中次数为$1$的随机数。计算在$t = 0$处的平坦极限及其希尔伯特函数。会出现哪些希尔伯特多项式？对一个由线性形式和二次形式给出的圆锥曲线做同样的计算。
2. 选择形式，使它们在$t = 0$时线性相关。此时把$t = 0$代入方程会得到错误答案。程序会给出什么结果？
:::

::: exercise exr:flm-lean {level=2 lean=true}
在Lean中证明：一个平坦模在基变换后仍保持平坦，并用它完成两步$A \to B \to C$。

```lean
import Mathlib

open TensorProduct

example (A B C M : Type*) [CommRing A] [CommRing B] [CommRing C] [Algebra A B] [Algebra B C]
    [AddCommGroup M] [Module A M] [Module.Flat A M] : Module.Flat C (C ⊗[B] (B ⊗[A] M)) := by
  sorry
```
:::

::: lean exr:flm-lean
:::

## 讨论

1. “平坦族是没有意外的族。”平坦性禁止了哪些意外，又允许了哪些意外？用$xy = t$、$tx = 1$和吹胀来说明。
2. 扭三次曲线的极限中有一个点记录了一个方向。向朋友解释，为什么方程的极限比点的极限包含更多信息。
3. 一个层由若干片粘合而成，而通过半线性映射，可以在复向量空间中找到实向量空间。这两件事在何种意义上是相同的？

项目：在$\mathbb{P}^3$中选两条移动的曲线，使它们在$t = 0$处相交，例如一条直线和一条二次曲线。用程序对几种相交方式求平坦极限。嵌入点在哪里？把极限的希尔伯特多项式与约化曲线的希尔伯特多项式相比较，并用两曲线相交的点数解释其差异。
