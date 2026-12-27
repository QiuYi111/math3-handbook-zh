---
title: 练习
---

::: exercise exr:htpy-letters-word {level=1}
把单词 TOPOLOGY 中的字母，按@fig:htpy-letters中的无衬线大写字母体排列，按同伦类型分类。找出单词中同伦等价但不同胚的两个字母，并证明它们不同胚。
:::

::: exercise exr:htpy-rn-contract {level=1}
构造一个从恒等映射$\mathbb{R}^n$到某点的常值映射$c$的同伦。验证该同伦是连续的，并且在每个时刻保持$c$不变。
:::

::: exercise exr:htpy-retract-closed {level=1}
证明@prop:htpy-retract-closed：豪斯多夫空间$X$的收缩核$A$是闭集。（证明$A = \{ x : r(x) = x \}$，并证明其补集是开集。）举一个例子：某个空间的收缩核不是闭集，而该空间不是豪斯多夫空间。
:::

::: exercise exr:htpy-mobius-minus-core {level=1}
设$M$为@ex:htpy-mobius的莫比乌斯带，$C$为其核心圈。证明$M \setminus C$同伦于$S^1$。将每个点沿远离核心的方向推向带状边缘。
:::

::: exercise exr:htpy-lean-contractible {level=1 lean=true}
在Lean中证明$\mathbb{R}^n$可缩。在Mathlib中，`EuclideanSpace ℝ (Fin n)`就是$\mathbb{R}^n$，而`ContractibleSpace X`说明$X$与一个点同伦等价。

```lean
import Mathlib.Analysis.Convex.Contractible
import Mathlib.Analysis.InnerProductSpace.PiL2

example (n : ℕ) : ContractibleSpace (EuclideanSpace ℝ (Fin n)) := by
  sorry
```
:::

::: exercise exr:htpy-punctured-explicit {level=2}
设 $p \in \mathbb{R}^n$ 和 $\rho > 0$。写出 $\mathbb{R}^n \setminus \{ p \}$ 到球面 $|x - p| = \rho$ 的一个显式变形收缩，并验证 @def:htpy-deformation-retraction 的三个条件。
:::

::: exercise exr:htpy-into-contractible {level=2}
设$Y$可缩。证明每个映射$f \colon X \to Y$都零伦，且任意两个映射$X \to Y$都同伦。从可缩空间到任意空间的每个映射都零伦吗？
:::

::: exercise exr:htpy-contractible-id {level=2}
证明空间$X$可缩，当且仅当$X$非空且$\mathrm{id}_X$零伦。然后证明可缩空间是路径连通的。
:::

::: exercise exr:htpy-solid-torus {level=2}
证明实心环面$S^1 \times D^2$可变形收缩到圆周$S^1 \times \{ 0 \}$。然后证明，由圆盘$(x - 2)^2 + z^2 \le 1$、$y = 0$绕$z$轴旋转得到的$\mathbb{R}^3$中的实心环面与$S^1 \times D^2$同胚。
:::

::: exercise exr:htpy-projective-minus-point {level=2}
射影平面$\mathbb{R}P^2$是把圆盘$D^2$上的$x$与$-x$对每个$x \in S^1$粘合起来得到的。证明$\mathbb{R}P^2$去掉中心点的类变形收缩到$S^1$的像上，且该像是一个圆周。
:::

::: exercise exr:htpy-cone-cylinder {level=2}
证明从$X$到一个点的映射的映射柱同胚于锥$C X$，且$\mathrm{id}_X$的映射柱同胚于$X \times I$。在两个方向上利用商空间的万有性质进行论证。
:::

::: exercise exr:htpy-core-compute {level=2 compute=true}
使用 Go 包`finitespace`中的函数`Core`，对十个复形的面空间进行计算。前五个分别是：一个点、一条边、由三个顶点构成的路径、三角形的边界、三角形。接下来三个分别是：正方形的边界、共边的两个三角形、共用一个顶点的两个三角形的边界。最后两个分别是：把每条边都分成两段的 theta 图、四面体的边界。列出每个面空间的点数，以及其核心的点数。哪些核心是单点？为什么这些复形是可收缩的？
:::

::: exercise exr:htpy-mapping-cylinder-proof {level=3}
证明@thm:htpy-mapping-cylinder。证明$H$的公式与粘合关系$[x, 1] = f(x)$相容，并利用@lem:htpy-quotient-product证明$H$在$M_f \times I$上连续。验证$H$是到$Y$上的变形收缩。
:::

::: exercise exr:htpy-disc-hep-proof {level=3}
完成@thm:htpy-disc-hep的证明。证明$r$的两个公式在$|x| = 1 - t/2$处一致，$r$把$D^n \times I$映射到$D^n \times \{ 0 \} \cup S^{n-1} \times I$中，且$r$不动这个集合中的点。还要证明$r(x, t)$在过$(0, 2)$和$(x, t)$的直线上。
:::

::: exercise exr:htpy-comb {level=3}
设$P$为梳状空间。证明$P$可以变形收缩到其底边上的任意一点$(x, 0)$。再证明当$0 < y \le 1$时，它不能变形收缩到点$(0, y)$，如@prop:htpy-comb-no-retraction所述。
:::

::: exercise exr:htpy-triangle-boundary-core {level=3}
设$X$是顶点为$0$、$1$和$2$的三角形边界的面空间。画出它的哈斯图。证明$X$没有击点，因此它是自身的核心，共有$6$个点。证明$X$与四点圆不同胚，并得出结论：这两个空间具有不同的同伦类型。再找一个由$8$个点构成的有限空间，它是极小有限空间，并且是正方形边界的模型。
:::

::: exercise exr:htpy-stong {level=4 source=stong1966}
证明：一个含有多个点的连通极小有限空间至少有四个点。再证明：恰好有四个点的连通极小有限空间同胚于四点圆。（从极小点$x$出发，考察$\hat{F}_x$的极小元素。）
:::

::: exercise exr:htpy-mccord {level=4 source=mccord1966}
设$S$为四点圆，其中$a, b < c, d$。它的链$\{ a, c \}$、$\{ a, d \}$、$\{ b, c \}$和$\{ b, d \}$依次是正方形$Q$的边，顶点依次为$a$、$c$、$b$和$d$。在顶点处用$\mu(v) = v$定义$\mu \colon Q \to S$；对边内一点$z$，令$\mu(z)$为该边较小的端点。证明$\mu$连续，且对$S$中的每一点$v$，$\mu^{-1}(U_v)$都可收缩。麦科德证明了：具有此性质的映射诱导出所有同伦群上的同构，而且同样的构造对每个有限$T_0$空间都成立。
:::
