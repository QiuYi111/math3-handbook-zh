---
title: 练习
---

::: exercise exr:gsub-slopes {level=1}
求经过$(0, 0)$点、斜率为$1/2$和斜率为$\pi$的直线在$T^2 = \mathbb{R}^2/\mathbb{Z}^2$中的闭包。其中哪一条是圆？它的周长是多少？
:::

::: exercise exr:gsub-stiefel-dimensions {level=1}
求$V_2(\mathbb{R}^4)$和$V_2(\mathbb{C}^3)$的维数：一次由@eq:gsub-stiefel得到，一次通过数方程$A^*A = I$。
:::

::: exercise exr:gsub-su3-so3 {level=1}
证明$SU(3)/SO(3)$是一个维数为$5$的紧致流形。基点处的切空间是什么？
:::

::: exercise exr:gsub-stabilizers-so3 {level=1}
设$SO(3)$作用于$\mathbb{R}^3$。求向量$e_3$的稳定子和直线$\mathbb{R}e_3$的稳定子。这两个商空间是什么流形？
:::

::: exercise exr:gsub-hausdorff {level=2}
设$H$是李群$G$的任意子群。则$G/H$配备商拓扑时是 Hausdorff 空间，当且仅当$H$是闭集。
:::

::: exercise exr:gsub-connected-quotient {level=2}
设$H$是$G$的一个闭子群。若$H$和$G/H$均连通，则$G$连通。反之成立吗？
:::

::: exercise exr:gsub-complex-structures {level=2}
一个复结构在$\mathbb{R}^4$上是指一个线性映射$J$，满足$J^2 = -I$。我们要求$J$是正交的。对于每一个这样的$J$，存在一个$\mathbb{R}^4$的基$v, Jv, w, Jw$，且它固定了一个定向。证明具有$\mathbb{R}^4$定向的$J$的空间与$S^2$微分同胚。所有正交$J$的空间是什么？提示：考虑$J \mapsto Je_1$。
:::

::: exercise exr:gsub-opq-compact {level=2}
证明$O(p) \times O(q)$是$O(p, q)$的一个极大紧子群，不依赖于@thm:gsub-polar。提示：任何一个包含$A$的紧子群$L \supseteq O(p) \times O(q)$也包含矩阵$R = \operatorname{diag}(-I_p, I_q)$，因此$B = RA^{-1}RA$。求$B$的特征值。
:::

::: exercise exr:gsub-gl-pi1 {level=2}
求每个$n \ge 1$对应的$GL(n, \mathbb{R})$的恒等分量的基本群。
:::

::: exercise exr:gsub-frames {level=2}
设$T^1S^2$为满足$p \in S^2$且$v$是$p$处单位切向量的点对$(p, v)$的集合。证明它是一个与$SO(3)$微分同胚的流形，并且映射$(p, v) \mapsto p$没有连续右逆。这说明了$S^2$上的向量场具有什么性质？
:::

::: exercise exr:gsub-so12 {level=2}
求 $SO(1, 2)$ 在 $\mathbb{R}^{1,2}$ 上的轨道，其形式为 $x_0^2 - x_1^2 - x_2^2$，并求每个轨道中一点的稳定子。与恒等连通分量的轨道比较。
:::

::: exercise exr:gsub-sp-u {level=3}
证明$U(n)$作为实$2n \times 2n$矩阵群，是$Sp(2n, \mathbb{R})$的一个极大紧子群。由此可得$Sp(2n, \mathbb{R})$连通，且$\pi_1(Sp(2n, \mathbb{R})) \cong \mathbb{Z}$。求$\dim \mathfrak{p}$。
:::

::: exercise exr:gsub-lagrangian {level=3}
$\mathbb{R}^{2n} = \mathbb{C}^n$ 的拉格朗日子空间是 $L$ 的一个实子空间，维数为 $n$，且对所有 $v, w \in L$ 满足 $\operatorname{Im}(v^*w) = 0$。证明：这些子空间构成的集合 $\Lambda(n)$ 是 $U(n)/O(n)$，其基本群是 $\mathbb{Z}$。提示：$SU(n)/SO(n)$ 是单连通的，而 $\det^2$ 定义在 $\Lambda(n)$ 上。
:::

::: exercise exr:gsub-transitive-subgroup {level=3}
设$H$和$L$是紧群$G$的闭子群，且$L$与每个陪集$gH$相交。证明$L/(L \cap H)$与$G/H$微分同胚。给出三个例子，其中$G/H$是球面，且$L \ne G$。
:::

::: exercise exr:gsub-sphere-groups {level=4 source=montgomerysamelson1943}
群 $SO(n)$、$SU(n)$ 和 $Sp(n)$ 中，哪些群在哪些球面上传递作用？

1. 让他们对 $\mathbb{R}^n$、$\mathbb{C}^n$ 和 $\mathbb{H}^n$ 作用于矩阵。对于哪些 $n \ge 1$，该作用在单位球面上是传递的？稳定子是什么？
2. 找出$Sp(2)$在$S^4$上的传递作用及其稳定子。提示：考虑单位向量$v \in \mathbb{H}^2$，并考察矩阵$2vv^* - I$。
3. 设紧致连通李群$G$作用于$S^m$上且具有$m \ge 3$，令$H$为稳定子。证明$H$是连通的，且$\pi_1(H) \cong \pi_1(G)$。从而得出圆圈群不能作用于这样的球面上实现传递性。
:::

::: exercise exr:gsub-arcwise {level=4 source=yamabe1950}
设$H$是李群$G$的子群，使得每个$h \in H$对某条取值于$H$、满足$c(0) = e$的光滑曲线$c \colon [0, 1] \to G$都有$c(1)$。证明$H$是$G$的连通李子群。提示：令$\mathfrak{h}$为所有这些曲线的向量$c'(0)$的集合。证明它是子代数，并使用@prop:lgp-subalgebra。
:::

::: exercise exr:gsub-cubic-orbits {level=2 compute=true}
$SL(3, \mathbb{R})$作用在$x, y, z$中的三次型上，这是一个维数为$10$的空间。计算这十个形式的轨道维数：$0$、$x^3$、$x^2y$、$x^3 + y^3$、$xyz$、$x(x^2 + yz)$、$y(x^2 - yz)$、$y^2z - x^3 - x^2z$、$y^2z - x^3$和$x^3 + y^3 + z^3$。你找到的最大维数是多少？为什么它不能更大？
:::

::: exercise exr:gsub-lean {level=1 lean=true}
用 Lean 证明拓扑群的开的子群是闭的。

```lean
import Mathlib.Topology.Algebra.Group.Basic

example {G : Type*} [Group G] [TopologicalSpace G] [IsTopologicalGroup G]
    (H : Subgroup G) (h : IsOpen (H : Set G)) : IsClosed (H : Set G) := by
  sorry
```
:::

::: lean exr:gsub-lean
:::
