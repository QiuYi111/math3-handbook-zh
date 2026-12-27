---
title: 练习
---

::: exercise exr:cvxs-hyperbola-region {level=1}
设 $C = \{ (x, y) \in \mathbb{R}^2 : xy \ge 1 , \ x > 0 \}$。

1. 证明$C = \{ (x, y) : x > 0 , \ y \ge 1/x \}$，并对$C$中的每一点证明$y > 0$。
2. 证明$C$是凸集。可以利用$t \mapsto 1/t$在$(0, \infty)$上是凸函数，也可以直接证明$(1 - t)(x_1, y_1) + t (x_2, y_2)$满足$xy \ge 1$。
3. $\{ (x, y) : xy \ge 1 \}$是凸集吗？
:::

::: exercise exr:cvxs-project-disc {level=1}
1. 求$(3, 4)$在单位圆盘上的投影及其到圆盘的距离。
2. 求$(3, 4)$在正方形$[-1, 1]^2$上的投影，并在角点$(-1, -1)$处验证判据@eq:cvxs-obtuse。
3. 圆盘在正方形内部。先投影到正方形上、再投影到圆盘上，是否等于直接投影到圆盘上？试一下点$(3, 0.5)$。
:::

::: exercise exr:cvxs-simplex-example {level=2}
1. 用@prop:cvxs-simplex-projection求$y = (0.5, 1.5, -1)$在$\Delta_3$上的投影。写出排序后的列表，并给出$\tau$的值。
2. 用@thm:cvxs-projection的判据检验答案：证明对$\Delta_3$的每个顶点$z = e_i$，都有$\langle y - p, z - p \rangle \le 0$，并说明为什么这已足够。
:::

::: exercise exr:cvxs-hull-five {level=2}
设$X$为由五个点$(\pm 1, \pm 1)$和$(0, 2)$组成的集合。

1. 画出$\operatorname{conv} X$，找出它的极点。把它写成五个线性不等式的解集。
2. 把点$(0, 1.5)$写成$X$中三个点的凸组合，正如@thm:cvxs-caratheodory所说的那样。
3. 把点$(0, 3)$加入$X$。现在凸包有多少个极点？
:::

::: exercise exr:cvxs-dual-wedge {level=2}
设$c > 0$，并令$K_c = \{ (x, y) \in \mathbb{R}^2 : |y| \le c x \}$。

1. 证明$K_c$是由$(1, c)$和$(1, -c)$生成的锥。
2. 求对偶锥$K_c^*$由@eq:cvxs-dual-finite给出，并证明$K_c^* = K_{1/c}$。
3. 对于哪个$c$，$K_c$是自对偶的？画出$K_2$和$K_2^*$。
:::

::: exercise exr:cvxs-psd-not-polyhedral {level=2}
把对称矩阵$\begin{bmatrix} a & b \\ b & c \end{bmatrix}$看作点$(a, b, c) \in \mathbb{R}^3$。

1. 证明矩阵半正定当且仅当$a \ge 0$、$c \ge 0$和$ac \ge b^2$，并证明这些点组成的集合$\mathbb{S}^2_+$是闭凸锥。
2. 证明：用平面$a + c = 2$截$\mathbb{S}^2_+$得到的截面，是由满足$u^2 + b^2 \le 1$的点$(1 + u, b, 1 - u)$组成的集合，它是某个圆盘在单射仿射映射下的像。
3. 多面体锥$\{ z : Gz \le 0 \}$与平面相交得到一个多面体。利用@prop:cvxs-extreme-active证明$\mathbb{S}^2_+$不是多面体锥。
:::

::: exercise exr:cvxs-caratheodory-boundary {level=3}
设 $X \subseteq \mathbb{R}^n$。

1. 设$X$位于一个$d$维仿射集内。证明$\operatorname{conv} X$中的每个点都是$X$中至多$d + 1$个点的凸组合。仿照@thm:cvxs-caratheodory的证明。
2. 设点$x \in \operatorname{conv} X$不在$\operatorname{conv} X$的内部。证明$x$是$X$中至多$n$个点的凸组合。利用@thm:cvxs-supporting找到过$x$的超平面$H$，证明在表示$x$的组合中，凡权为正的$X$中的点都落在$H$内，再应用第1部分的结论。
3. 用$\mathbb{R}^2$中的一个例子说明：内部的一点可能需要$n + 1 = 3$个点。
:::

::: exercise exr:cvxs-farkas-inequality-form {level=3}
直接从分离定理证明下列形式的@thm:cvxs-farkas：对于一个$m \times k$矩阵$A$和$b \in \mathbb{R}^m$，恰好其中一个系统成立。

1. $Ax \le b$, $x \ge 0$,
2. $y \ge 0$, $A^{\mathsf T} y \ge 0$, $b^{\mathsf T} y < 0$,

有解。使用集合$\{ Ax + s : x \ge 0 , \ s \ge 0 \}$、由$A$和$I$的列生成的锥，以及@prop:cvxs-cone-closed和@thm:cvxs-separation。
:::

::: exercise exr:cvxs-farkas-1902 {level=4 source=farkas1902}
阅读 Farkas 1902 年关于简单不等式理论的论文。Farkas 把引理表述为：“若$a_i^{\mathsf T} x \ge 0$（$i = 1, \dots, m$）的每个解都满足$c^{\mathsf T} x \ge 0$，则$c = \sum_i \lambda_i a_i$，其中$\lambda_i \ge 0$。”

1. 证明此形式等价于@thm:cvxs-farkas。
2. 概述 Farkas 的证明，说明它用到了极限，还是只用了有序域的代数。把它和@sec:cvxs-farkas的证明作比较。
:::

::: exercise exr:cvxs-vertices-compute {level=2 compute=true}
设$P$是立方体$[0, 1]^3$被不等式$x + y + z \le 2$所截得的部分。

1. 使用包`examples/C4/convex`中的`Vertices`列出$P$的顶点，并在每个顶点处打印有效的约束条件。
2. 计算能构成一个顶点的行三元组：这些行线性无关，且解是可行的。为什么这个数量大于顶点的数量？
3. 对照 hull 的输出检查列表。对 7 个不等式中的每一个，统计它在哪些顶点上取等号，并验证每个不等式都对应一个面，且至少 3 个顶点不在同一条直线上。根据这些计数计算边数$E$，并验证欧拉公式$V - E + F = 2$。
:::

::: exercise exr:cvxs-farkas-compute {level=2 compute=true}
设
$$ A = \begin{bmatrix} 1 & -1 & 0 & 2 \\ 2 & 1 & -1 & 0 \\ 0 & 1 & 1 & -1 \end{bmatrix} , \qquad b = \begin{bmatrix} 0 \\ -1 \\ 0 \end{bmatrix} . $$

1. 使用包`examples/C4/convex`中的`NNLS`，将$b$投影到由$A$的列生成的锥上。打印$x$，即投影结果$p = Ax$，以及距离$\lVert b - p \rVert$。
2. 利用`Farkas`求出证书$y$，并手算验证$A^{\mathsf T} y \ge 0$和$b^{\mathsf T} y < 0$。用精确分数写出$y$。
3. $p$中使用了哪些列？$(A^{\mathsf T} y)_j = 0$适用于哪些列？请结合@eq:cvxs-nnls的条件解释答案。
:::

::: exercise exr:cvxs-lean-inter {level=2 lean=true}
Mathlib 用`Convex ℝ s`表示实向量空间中的凸集`s`，而`Convex.inter`说明两个凸集的交集仍是凸集。利用它，以及关于半空间的两条事实`convex_halfSpace_ge`和`convex_halfSpace_le`，证明由$x \ge 0$、$y \ge 0$、$x + y \le 1$围成的三角形是凸的。先把三角形写成三个半平面的交集。

```lean
import Mathlib

theorem triangle_eq :
    {p : ℝ × ℝ | 0 ≤ p.1 ∧ 0 ≤ p.2 ∧ p.1 + p.2 ≤ 1} =
      {p : ℝ × ℝ | 0 ≤ p.1} ∩ {p : ℝ × ℝ | 0 ≤ p.2} ∩ {p : ℝ × ℝ | p.1 + p.2 ≤ 1} := by
  sorry

theorem convex_triangle :
    Convex ℝ {p : ℝ × ℝ | 0 ≤ p.1 ∧ 0 ≤ p.2 ∧ p.1 + p.2 ≤ 1} := by
  sorry
```
:::

::: lean exr:cvxs-lean-inter
:::

## 讨论

- 一个朋友说：“集合没有洞，就是凸集。”找出一个没有洞但不是凸的集合。再找出平面上一个你会说“没有角”的凸集。每个例子检验了定义中的哪一部分？
- @thm:cvxs-separation需要集合是闭集。讨论开半平面$y > 0$和点$(0, 0)$的情况，以及集合$\{ (x, y) : y > 0 \} \cup \{ (0, 0) \}$和点$(1, 0)$的情形。
- Farkas 引理的证书只需几次乘法就能验算，但找出它可能很难。把这一点和本章开头饮食问题中的乘子$(1, 1, 0)$作比较，也和其他“检验答案比找答案容易”的情形作比较。
