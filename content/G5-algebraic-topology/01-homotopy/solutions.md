---
title: 答案与解法
---

## 自我检测

::: answer chk:htpy-examples
1. $H(x, t) = (1 - t) x^2$连续，$H_0(x) = x^2$且$H_1(x) = 0$。
2. 在环面中，四个角是同一个点，所以$(1, 0)$、$(0, 1)$和$(1, 1)$都粘到$(0, 0)$上。在射影平面中，四个角分成两类：$(0, 0)$粘到$(1, 1)$，$(1, 0)$粘到$(0, 1)$。
3. 不对。集合$q^{-1}(q(0))$是$\{ 0, 1 \}$，但$J(0, t) = 0$、$J(1, t) = 1 - t$，而$q(1 - t) \ne q(0)$对$0 < t < 1$成立。所以$q \circ J$在集合$q^{-1}(y) \times \{ t \}$上不是常值。
:::

::: answer chk:htpy-classes
1. 从$z$到$-z$的线段经过$0$：在$t = 1/2$处，直线同伦给出$\tfrac12 z - \tfrac12 z = 0$，它不在$S^1$中。
2. 一个点上的映射仍是点，这样的映射之间的同伦是路径。因此$[\{ * \}, Y]$是$Y$的路径连通分量集合。对于$S^0$它有$2$个元素，对于$S^1 \vee S^1$它有$1$个元素。
3. $F$在$S^1$上的限制是常值映射$1$，同伦$F((1 - t) x)$在终点处为常值映射$F(0) = 0$。
:::

::: answer chk:htpy-equivalence
1. 由@prop:htpy-composition可知，同伦等价$f \colon X \to Y$给出一个双射$[\{ * \}, X] \to [\{ * \}, Y]$，$[x] \mapsto [f(x)]$。集合$[\{ * \}, \{ 1 \}]$有$1$个元素，而$[\{ * \}, \mathbb{R} \setminus \{ 0 \}]$有$2$个，每一个对应一条射线。
2. 数字1是合同的。数字0、6和9同伦于圆。数字8同伦于八字形。
3. @prop:htpy-punctured-space的径向同伦$H(x, t) = (1 - t) x + t x / |x|$把圆环保持在自身之内，因为$|H(x, t)| = (1 - t)|x| + t$介于$1$和$|x|$之间。所以它到单位圆周是一个形变收缩，并且@lem:htpy-deformation-equivalence适用。
:::

::: answer chk:htpy-retraction
1. 不行：$[0, 1]$是连通的，而连通空间在映射下的像也是连通的，但$\{ 0, 1 \}$不是。可以，对于$\mathbb{R} \setminus \{ \tfrac12 \}$：当$x < \tfrac12$时令$r(x) = 0$，当$x > \tfrac12$时令$r(x) = 1$。它是连续的，因为两条半直线都是开集。
2. $H((z, s), t) = (z, (1 - t) s)$.
3. 在杆上取$H((x, 1), t) = ((1 - t) x, 1)$，在茎的每个点上取$H$。两个公式在$(0, 1)$处相等，即杆与茎相接处，因此$H$由粘贴引理连续。它从恒等变换开始，以茎结束，并保持茎上的点不变。
:::

::: answer chk:htpy-cylinder
1. $M_{\mathrm{id}}$同胚于$X \times I$（@exr:htpy-cone-cylinder）。对于将点$0$包含到$I$的映射，映射柱是线段$\{ 0 \} \times I$，其端点$(0, 1)$被粘贴到$I$上的点$0$。也就是说，两个线段在一端相连，结果又是一个闭合的线段。
2. 点$(z, 1)$与$z^2 = 1$，即$(1, 1)$和$(-1, 1)$。
3. $S(I)$同胚于闭圆盘$D^2$：$I$上的锥是一个三角形，沿一条边粘合的两个三角形构成一个正方形。
:::

::: answer chk:htpy-extension
1. 对于$n = 1$，在$(0, 1)$处：$|x| = 0 \le \tfrac12$，因此$r = (0, 0)$。在$(\tfrac12, 1)$处：$|x| = \tfrac12 = 1 - \tfrac12$，两个公式都得到$(1, 0)$。在$(1, \tfrac12)$处：$|x| = 1 \ge \tfrac34$，所以$r = (1, 2 - \tfrac32) = (1, \tfrac12)$，是一个不动点。
2. 含$5$个顶点的完全图有$E = 10$，因此有$10 - 5 + 1 = 6$个圆。一个含$n$个顶点的环有$E = n$，因此有$1$个圆。
3. 商空间$S^1/A$仍然是一个圆。构造$S^1$，以$A$的端点为顶点，以$A$和其他弧为边。则$A$是包含所有顶点的子图，因此$(S^1, A)$具有性质@lem:htpy-graph-hep，且$A$是可缩的。由@thm:htpy-collapse可知，商映射$S^1 \to S^1/A$是同伦等价。
:::

::: answer chk:htpy-finite
1. 开集是向下集：$\varnothing$，$\{ a \}$，$\{ b \}$，$\{ a, b \}$，$\{ a, b, c \}$，$\{ a, b, d \}$和$S$。
2. 是的。如果$m$是最大元素，则$\mathrm{id} \le c_m$，其中$c_m$是常值映射到$m$。所以$\mathrm{id} \simeq c_m$由@lem:htpy-finite-order-homotopy，且该空间非空。
3. 三条边$01$、$02$和$12$。每条边仅有$012$一个点在其上方，因此每条边都是上击点。一个顶点位于两条边之下以及$012$，且这两条边没有最小元素。点$012$位于六个点之上，且这六个点中没有最大元素。
:::

## 练习题

::: solution exr:htpy-letters-word
字母 T、L、G 和 Y 是可缩的。字母 O（三次）和 P 具有圆的同伦类型。因此，该词有两个同伦类：$\{ T, L, G, Y \}$和$\{ O, P \}$。字母 O 和 P 具有相同的同伦类型，但不互为同胚。从 O 中移除任意一个点后，剩下的空间仍是连通的。从 P 中移除尾部与环连接的点后，会分成两部分：环的开弧段和尾部。同胚保持这一性质，因此 O 和 P 不是同胚的。同样，T 和 L 也不互为同胚：在 T 上移除一个点会将其分成三部分，而在 L 上无论移除哪个点都不会如此。
:::

::: solution exr:htpy-rn-contract
设 $H(x, t) = (1 - t) x + t c$。$H$的每个坐标都是$x$的坐标的多项式以及$t$的函数，因此$H$是连续的。则$H_0 = \mathrm{id}$、$H_1$是常值映射$c$，且$H(c, t) = (1 - t) c + t c = c$。
:::

::: solution exr:htpy-retract-closed
设$r \colon X \to A$为一个退化映射，$i \colon A \to X$为包含映射。若$x \in A$，则$r(x) = x$。若$r(x) = x$，则$x \in A$，因为$r(x) \in A$。所以$A = \{ x : r(x) = x \}$。设$x \notin A$。则$r(x) \ne x$，且由于$X$是豪斯多夫空间，存在不相交的开集$U \ni x$和$V \ni r(x)$。集合$W = U \cap (i r)^{-1}(V)$是开集且包含$x$。对于$y \in W$，有$y \in U$和$r(y) \in V$，所以$r(y) \ne y$和$y \notin A$。因此$A$的补集是开集。

对于一个非豪斯多夫空间，取两个点$a < b$，其开集为$\varnothing$、$\{ a \}$和$\{ a, b \}$。恒等映射到$a$是连续的，因此它是映射到$\{ a \}$的退化映射。但$\{ a \}$不是闭集，因为$\{ b \}$不是开集。
:::

::: solution exr:htpy-mobius-minus-core
在正方形$[0, 1] \times [-1, 1]$中，集合$M \setminus C$来自$U = \{ (s, y) : y \ne 0 \}$。它是一个开放集，并且是若干类的并集，因此限制在$U$上的商映射是映射到$M \setminus C$的商映射，如@ex:htpy-punctured-torus所示。在$U$上让
$$ J((s, y), t) = \Big(s, \frac{y}{|y|} \big((1 - t) |y| + t\big)\Big) . $$
它将每个点沿其竖直线段移动到$y = 1$或$y = -1$，并保持$|y| = 1$处的点不变。第二个坐标是$y$的奇函数，因此$J((0, y), t)$与$J((1, -y), t)$被粘合。由@cor:htpy-quotient-homotopy可知，$J$将$M \setminus C$变形为$E$的像，而$y = \pm 1$是两条边。

粘合将$(0, 1)$连接到$(1, -1)$，并将$(0, -1)$连接到$(1, 1)$，因此这两条边形成一个圆圈。利用$w(u) = (\cos 2 \pi u, \sin 2 \pi u)$，将$(s, 1)$映射到$w(s/2)$，并将$(s, -1)$映射到$w((s + 1)/2)$。这保持了粘合关系，因此得到一个连续的双射$E \to S^1$，依据@thm:spq-quotient-universal以及上述论证的闭合形式。空间$E$是紧致的，$S^1$是豪斯多夫的，所以$E \cong S^1$由@thm:tcpt-homeomorphism得出。
:::

::: solution exr:htpy-lean-contractible
数学库中有一个实例`RealTopologicalVectorSpace.contractibleSpace`，说明每个实拓扑向量空间都是合同的。其证明将`Convex.contractibleSpace`应用于整个空间。Lean为$\mathbb{R}^n$找到了该实例。

```lean
import Mathlib.Analysis.Convex.Contractible
import Mathlib.Analysis.InnerProductSpace.PiL2

example (n : ℕ) : ContractibleSpace (EuclideanSpace ℝ (Fin n)) := by
  infer_instance
```
:::

::: solution exr:htpy-punctured-explicit
设
$$ H(x, t) = p + \Bigl( (1 - t) + \frac{t \rho}{|x - p|} \Bigr) (x - p) . $$
大括号内的因式为正，所以 $H(x, t) \ne p$，且 $H$在 $(\mathbb{R}^n \setminus \{ p \}) \times I$上连续，因为 $|x - p| > 0$。我们有 $H_0 = \mathrm{id}$。点 $H_1(x) = p + \rho (x - p)/|x - p|$位于球面上。若 $|x - p| = \rho$，则该因式为 $(1 - t) + t = 1$，因此对每个 $t$都有 $H(x, t) = x$。
:::

::: solution exr:htpy-into-contractible
设$G$是从$\mathrm{id}_Y$到常值映射于$y_0$的同伦。则$G(f(x), t)$是从$f$到常值映射于$y_0$的同伦，因此$f$是零同伦的。两个映射$f, g \colon X \to Y$都同伦于同一个常值映射，所以$f \simeq g$由@thm:htpy-equivalence-relation得出。是的，从合同空间$X$出发的每一个映射$f$都是零同伦的。若$G$是从$\mathrm{id}_X$到常值映射于$x_0$的同伦，则$f(G(x, t))$是从$f$到常值映射于$f(x_0)$的同伦。
:::

::: solution exr:htpy-contractible-id
设$X \simeq \{ * \}$由$f \colon X \to \{ * \}$和$g \colon \{ * \} \to X$构成。则$X$包含$g(*)$，以及$\mathrm{id}_X \simeq g f$，这是在$g(*)$处的常值映射。反之，若$X$非空，且$\mathrm{id}_X$同伦于在点$x_0$处的常值映射$c$。设$f$为指向该点的映射，且$g(*) = x_0$。则$f g = \mathrm{id}$且$g f = c \simeq \mathrm{id}_X$。

设$H$是从$\mathrm{id}_X$到常值映射于$x_0$的同伦。对每个$x$，路径$t \mapsto H(x, t)$从$x$到$x_0$。因此$X$是路径连通的。
:::

::: solution exr:htpy-solid-torus
同伦$H((z, w), t) = (z, (1 - t) w)$停留在$S^1 \times D^2$，保持每个点$(z, 0)$固定，并结束于$(z, 0)$。因此它是一个变形收缩到$S^1 \times \{ 0 \}$。

设 $\Phi((\cos \theta, \sin \theta), (u, v)) = ((2 + u) \cos \theta, (2 + u) \sin \theta, v)$。它连续，并将点映射到实心环面 $T$，因为该点到 $z$轴的距离为 $2 + u$且为 $(2 + u - 2)^2 + v^2 \le 1$。其反函数将 $(x, y, z) \in T$映射到 $((x, y)/r, (r - 2, z))$，且满足 $r = \sqrt{x^2 + y^2} \ge 1$，该映射连续。因此 $\Phi$是同胚。
:::

::: solution exr:htpy-projective-minus-point
设$q \colon D^2 \to \mathbb{R}P^2$为商映射且$U = D^2 \setminus \{ 0 \}$。集合$U$在$D^2$中是开集，并且是若干类的并集，因此如同@ex:htpy-punctured-torus所述，$q$在$U$上的限制是商映射，将其映射到$\mathbb{R}P^2$，但排除了$0$的类。同伦$J(x, t) = (1 - t) x + t x / |x|$作用于$U$时固定$S^1$上的每个点，因此$q \circ J$在每个类$\{ x, -x \}$上保持不变。由@cor:htpy-quotient-homotopy可知，它给出了$q(U)$的一个同伦，该同伦是将$q(S^1)$上的变形收缩。

图像$q(S^1)$是$S^1$经由$z$与$-z$粘合而成。圆$S^1$在$D^2$中闭合，并是若干类的并集，因此$q$在$S^1$上的限制是一个商映射，映射到$q(S^1)$，方式相同。映射$z \mapsto z^2$将$S^1$映到自身是满射，且仅在这样的配对上取相同值。由@thm:spq-quotient-universal可知，它给出了从$q(S^1)$到$S^1$的连续双射。空间$q(S^1)$是紧致的，而$S^1$是豪斯多夫空间，因此这是一个同胚（@thm:tcpt-homeomorphism）。
:::

::: solution exr:htpy-cone-cylinder
设$f$把$X$映到点$*$。空间$M_f$是$X \times I$与$*$，并把每个$(x, 1)$粘到$*$上。商映射$X \times I \to M_f$在$X \times \{ 1 \}$上为常值，所以由@thm:spq-quotient-universal给出一个映射$\alpha \colon C X \to M_f$。另一方面，商映射$X \times I \to C X$和把$* \mapsto$映到顶点的映射与粘合相容，所以它们给出$\beta \colon M_f \to C X$。$\alpha \beta$和$\beta \alpha$在$X \times I$的点所在的类以及$*$的类上都是恒等映射，所以$\alpha$是同胚。

对于$\mathrm{id}_X$，空间$M_{\mathrm{id}}$是$X \times I$与$X$通过$(x, 1)$粘贴到$x$而得到的。映射$X \times I \to M_{\mathrm{id}}$是连续的。从不相交并集到$X \times I$的映射，在$X \times I$上取恒等映射，并将$x \in X$映射到$(x, 1)$，与粘贴方式一致，因此给出一个映射$M_{\mathrm{id}} \to X \times I$。这两个映射互为逆映射。
:::

::: solution exr:htpy-core-compute
测试文件中的函数`ExampleCore`会打印出这个表格，从面空间到其核心。

| 复数 | 点 | 核心 |
|---|---|---|
| 一个点 | 1 | 1 |
| 边 | 3 | 1 |
| 3个顶点的路径 | 5 | 1 |
| 三角形的边界 | 6 | 6 |
| 三角形 | 7 | 1 |
| 正方形的边界 | 8 | 8 |
| 两个三角形共用一条边 | 11 | 1 |
| 一个顶点处有两个三角形边界 | 11 | 11 |
| 泰勒图，切割 | 11 | 11 |
| 四面体的边界 | 14 | 14 |

点对应的核心属于点、边、路径、三角形以及共边两个三角形。这些复形是可收缩的：前三个是树（@lem:htpy-tree），后两个可以画成平面上的凸集。其他复形分别具有$S^1$、$S^1 \vee S^1$和$S^2$的同伦类型（图的情形见@prop:htpy-graph-wedge），它们的面空间就是自身的核心，因此按@cor:htpy-core-unique，面空间不可收缩。McCord定理（@exr:htpy-mccord）说明了这两个答案为何一致。
:::

::: solution exr:htpy-mapping-cylinder-proof
设$\pi \colon (X \times I) \sqcup Y \to M_f$为商映射。用$J((x, s), t) = \pi(x, (1 - t) s + t)$和$J(y, t) = \pi(y)$在$((X \times I) \sqcup Y) \times I$上定义$J$。它在两部分上各自连续。在粘合点处，$J((x, 1), t) = \pi(x, 1) = \pi(f(x)) = J(f(x), t)$。所以$J$在每个集合$(\pi \times \mathrm{id})^{-1}(z, t)$上为常值。由@lem:htpy-quotient-product，映射$\pi \times \mathrm{id}$是商映射，所以由@thm:spq-quotient-universal，$J$在$M_f \times I$上给出一个连续映射$H$，而$H$正是定理中的公式。

然后 $H_0 = \mathrm{id}$。接着，$H_1([x, s]) = [x, 1] = f(x)$，因此 $H_1$将 $M_f$映射到 $Y$。最后，对每个 $y \in Y$ 和每个 $t$，都有 $H(y, t) = y$。所以 $H$是变形收缩到 $Y$，且 $M_f \simeq Y$由 @lem:htpy-deformation-equivalence得出。
:::

::: solution exr:htpy-disc-hep-proof
经过$(0, 2)$和$(x, t)$的直线是点集$(\lambda x, 2 - \lambda (2 - t))$。它与底边相交，其中最后一个坐标是$0$，交于$\lambda = 2/(2 - t)$，对应点为$(2x/(2 - t), 0)$。该点位于$D^n$当且仅当$|x| \le 1 - t/2$。对于$x \ne 0$，直线与侧边相交，其中$|\lambda x| = 1$，交于$\lambda = 1/|x|$，对应点为$(x/|x|, 2 - (2 - t)/|x|)$。这两个就是公式。

当$|x| = 1 - t/2 = (2 - t)/2$时，第一个公式给出$(x/|x|, 0)$，第二个公式给出$(x/|x|, 2 - 2) = (x/|x|, 0)$。所以二者一致。两种情形的集合都是闭集，且在第二组情形中$|x| \ge 1 - t/2 \ge \tfrac12$成立，所以该公式是连续的。由@thm:tmap-pasting可知，$r$是连续的。

第一种情形中，$r(x, t)$位于$D^n \times \{ 0 \}$内。第二种情形中，$|x| \le 1$给出$(2 - t)/|x| \ge 2 - t \ge 1$，且$|x| \ge (2 - t)/2$给出$(2 - t)/|x| \le 2$。因此最后一个坐标位于$[0, 1]$，且位于$r(x, t) \in S^{n-1} \times I$。点$(x, 0)$满足$|x| \le 1$属于第一种情形，且$r(x, 0) = (x, 0)$。点$(x, t)$满足$|x| = 1$属于第二种情形，且$r(x, t) = (x, 2 - (2 - t)) = (x, t)$。所以$r$是一个收缩。
:::

::: solution exr:htpy-comb
设$x_0 \in [0, 1]$。在$P$的收缩到@sec:htpy-retraction的形变收缩中，将后半段替换为$H((x, y), t) = ((2 - 2t) x + (2t - 1) x_0, 0)$（$t \ge \tfrac12$），使基点在其内部移动到$(x_0, 0)$。两半在$t = \tfrac12$处一致，所以由粘贴引理知$H$连续。它从恒等映射变到取值$(x_0, 0)$的常值映射，且两半都保持$(x_0, 0)$不动。

现在设$0 < y_0 \le 1$，$c = (0, y_0)$，且$H$是$P$到$c$的形变收缩。设$U$为$P$中满足$y > y_0/2$的点集。它在$P$中开，并包含$c$。集合$H^{-1}(U)$是开集且包含$\{ c \} \times I$，所以由@thm:tcpt-tube，它包含$W \times I$，其中$W \ni c$是开集。当$n$足够大时，点$q = (1/n, y_0)$位于$W$中，路径$t \mapsto H(q, t)$在$U$中，从$q$到$c$。但$U$是线段$\{ 1/m \} \times (y_0/2, 1]$和$\{ 0 \} \times (y_0/2, 1]$的并，而满足$x = 1/n$的线段在$U$中既开又闭。从该线段内出发的$U$中的路径始终留在其内，因此无法到达$c$。这是矛盾。
:::

::: solution exr:htpy-triangle-boundary-core
点是顶点$0$、$1$、$2$和边$01$、$02$、$12$，当顶点是某条边的端点时，该顶点位于该边之下。哈斯图是一个由六条边构成的环，依次经过$0$、$01$、$1$、$12$、$2$、$02$并回到$0$，顶点在下方，边在上方。每个顶点位于两条边之下，这两条边没有最小元；每条边位于两个顶点之上，这两个顶点没有最大元。因此没有击点，$X$是一个有$6$个点的极小有限空间。所以按核的定义，它就是自身的核。同胚是双射，所以$X$不同胚于四点圆，由@thm:htpy-stong，这两个空间有不同的同伦类型。正方形的边界的面空间有$4$个顶点和$4$条边，同样是一个有$8$个点的环，且没有击点。
:::

::: solution exr:htpy-stong
设$X$是一个至少有两个点的连通极小有限空间，$x$是一个极小点。若$\hat{F}_x$为空，则$\{ x \} = U_x$是开集，其补集是下集，因此也是开集。这不可能，因为$X$连通。所以$\hat{F}_x$非空，且它没有最小元，因为$x$不是击点。有限偏序若只有唯一极小元，则该元就是最小元，所以$\hat{F}_x$有两个极小元$c \ne d$，二者不可比。点$x$是$\hat{U}_c$中的极大元：满足$x < z < c$的点$z$会落在$\hat{F}_x$中且在$c$之下。由于$c$不是击点，$\hat{U}_c$还有第二个极大元$b \ne x$。于是$b \ne d$，因为$b < c$，且$d$与$c$不可比。所以$x$、$b$、$c$和$d$是四个不同的点。

设 $X = \{ x, b, c, d \}$。点 $x$ 和 $b$ 不可比，因为它们在 $\hat{U}_c$ 中都是极大元。集合 $\hat{U}_d$ 包含 $x$ 且没有最大元素，因此它包含另一个点。这个点是 $b$，因为 $c$ 与 $d$ 不可比。所以顺序是 $x, b < c, d$，除此之外无其他关系，且 $X$ 是四点圆。
:::

::: solution exr:htpy-mccord
$S$的开集列在@chk:htpy-finite的答案中，集合$U_v$是$\{ a \}$、$\{ b \}$、$\{ a, b, c \}$和$\{ a, b, d \}$。原像$\mu^{-1}(\{ a \})$是$a$连同边$ac$和$ad$的内部，是以$a$为中心的一条开弧。同样，$\mu^{-1}(\{ b \})$是以$b$为中心的一条开弧。$\{ a, b, c \}$的原像是$Q \setminus \{ d \}$，$\{ a, b, d \}$的原像是$Q \setminus \{ c \}$。$S$的每个开集都是集合$U_v$的并，所以其原像开，因此$\mu$连续。开弧同胚于开区间，圆周去掉一个点同胚于开区间，所以每个原像$\mu^{-1}(U_v)$都可缩。一般地，McCord使用有限$T_0$空间的*序复形*，其单纯形是它的链，并把每个点映到包含它的开单纯形的最小顶点[@mccord1966]。
:::
