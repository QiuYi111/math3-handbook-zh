---
title: 练习
---

::: exercise exr:exot-zero-bundle {level=1}
证明$M_{0,0} \cong S^4 \times S^3$，并利用克尤恩定理写出其上同调群。将其与@prop:exot-homology-sphere比较。哪些其他的$M_{h,j}$具有相同的上同调群？
:::

::: exercise exr:exot-seven-values {level=1}
对$h = 1, 2, \dots, 7$计算$\ell(M_{h,1-h})$。在哪些$h$中，这个数能证明流形是奇异的？
:::

::: exercise exr:exot-chain-determinant {level=1}
将$TS^4$的盘丛的$m$个副本沿一条有$m$个顶点的链粘合。证明交积形式的矩阵行列式为$m + 1$。边界的$H_3$是什么群？
:::

::: exercise exr:exot-standard-classes {level=1}
证明$28\mu(M_{h,1-h}) = 0$当且仅当$h$在模$56$下等于$0$、$1$、$8$或$49$。求使得$M_{h,1-h}$与$S^7$微同胚的最小$h > 1$。
:::

::: exercise exr:exot-mirror-bundle {level=2}
1. 证明第一个图表中的$(u, v) \mapsto (\bar{u}, v)$可延拓为反转定向的微分同胚$M_{h,j} \to M_{-h,-j}$。定向来自两个流形第一个图表中的坐标$u$和$v$。
2. 同样地处理$(u, v) \mapsto (u, \bar{v})$。目标是什么？
3. 可得$M_{h,1-h}$与$M_{1-h,h}$在保持方向的情况下是微分同胚的。对比这个数值与$\ell$。
:::

::: exercise exr:exot-euler-number {level=2}
设$e = h + j > 0$，并设$c_1, \dots, c_e$为不同的实数。令
$$ v = s(u) = \frac{(\bar{u} - c_1) \cdots (\bar{u} - c_e)}{(1 + |u|^2)^{e/2}} . $$

1. 证明$s$可延拓为$E_{h,j}$在$S^4$上的光滑截面。证明它在点$u' = 0$处无零点。
2. 求它的零点及每个零点的符号。证明欧拉数$E_{h,j}$为$\pm e$。符号是什么？
3. 分别求出$e < 0$和$e = 0$时的截面。
:::

::: exercise exr:exot-tree-boundary {level=2}
设$W$是沿一棵树将盘束在$S^m$上的粘合，顶点处带有任意秩为$m$的定向向量丛，共$m \geq 3$个。利用van Kampen定理证明$\partial W$是单连通的。不要使用对偶柄。对于$m = 2$，哪一步失败？给出一个例子。

*提示。*沿$\partial W$的边界切开$S^{m-1} \times S^{m-1}$的乘积。
:::

::: exercise exr:exot-times-line {level=2}
设$\Sigma$为一个维数为$7$的奇异球面。证明$\Sigma \times \mathbb{R}$与$S^7 \times \mathbb{R}$是同胚但不是微分同胚。

*提示*。假设$F$是微分同胚。观察位于$F(\Sigma \times 0)$与远处球面$S^7 \times a$之间的部分。
:::

::: exercise exr:exot-codimension-one {level=2}
设$\Sigma$是$n \geq 5$维的同伦球。证明下列各项等价。

1. $\Sigma$与$S^n$是微分同胚的。
2. $\Sigma$是紧致单连通流形的边界，该流形的同调群同于一个点。
3. $\Sigma$微分同胚于$S^{n+1}$的一个子流形。

所以，维度为$n \geq 5$的非平凡球面不是$\mathbb{R}^{n+1}$中的超曲面。
:::

::: exercise exr:exot-other-functions {level=3}
1. 设$h + j = -1$。不用@exr:exot-mirror-bundle，证明$f = \operatorname{Re}(v)/\sqrt{1 + |u|^2}$是$M_{h,j}$上的光滑函数。使用坐标$u'' = v'u'$。求它的临界点、临界值和指标。
2. 设 $h + j = 1$。证明 $g = \operatorname{Re}(v')/\sqrt{1 + |u'|^2}$在 $M_{h,j}$上也是一个光滑函数，且恰好有两个临界点，且这两个临界点都是非简并的。它们位于何处？
:::

::: exercise exr:exot-e8-minors {level=3}
设$T_q$是有一中心顶点、三条臂长分别为$1$、$2$、$q$的树。设$A_q$为其矩阵，对角元为$2$，每条边对应元素$1$。因此$T_4$是图$E_8$。

1. 给顶点编号，使得第一根臂的单个顶点是最后一个顶点。证明主前导子式为$2, 3, \dots, q + 4$，最后为$\det A_q = 5 - q$。
2. 再次得出结论：$E_8$是正定的，所以它的符号差为$8$。
3. 将$TS^4$沿$T_6$的盘束进行复制。证明其边界是一个同伦球面，并计算其数值$\ell$。根据@thm:exot-eells-kuiper，它在$\Theta_7$中的有向类是什么？
:::

::: exercise exr:exot-seven-classes {level=3}
只用$\ell$、连通和以及米尔诺的一个丛。

1. 证明存在至少七个维度为$7$的定向同伦球面，其中任意两个在保持定向的情况下不互为微分同胚。
2. 证明拓扑流形$S^7$至少有四种光滑结构，且这四种流形中任意两个都不互为微分同胚。
:::

::: exercise exr:exot-minus-point {level=3}
设$\Sigma$是$n \geq 6$维同伦球，且设$p \in \Sigma$。证明$\Sigma \setminus \{p\}$微分同胚于$\mathbb{R}^n$。所以$7$维奇异球是$\mathbb{R}^7$再加一个点。那么奇异在哪里？
:::

::: exercise exr:exot-mapping-class {level=3}
设$G$为$S^6$的所有保定向微分同胚在同痕意义下组成的群。

1. 证明$\varphi \mapsto [\Sigma_\varphi]$是从$G$到$\Theta_7$的一个良定义映射。
2. 证明$\Sigma_\varphi \# \Sigma_\psi \cong \Sigma_{\psi\varphi}$。因此该映射是同态。
3. 证明它是满射。它的核由哪些微分同胚代表？

*第2部分的提示。*去掉$\Sigma_\varphi$的第二个圆盘和$\Sigma_\psi$的第一个圆盘。
:::

::: exercise exr:exot-brieskorn {level=4 source=brieskorn1966}
证明@eq:exot-brieskorn与$r = 1, \dots, 28$的交链$\Sigma(6r - 1, 3, 2, 2, 2)$是同伦球，并代表$\Theta_7$中的$28$个元素。
:::

::: exercise exr:exot-gromoll-meyer {level=4 source=gromollmeyer1974}
设$Sp(2)$是所有满足$A\bar{A}^{T} = I$的$2 \times 2$四元数矩阵$A$组成的群。群$S^3$通过下式作用于它：
$$ q \cdot A = \begin{pmatrix} q & 0 \\ 0 & q \end{pmatrix} A \begin{pmatrix} \bar{q} & 0 \\ 0 & 1 \end{pmatrix} . $$
证明这个商流形是$7$维奇异球，并且它有一个截面曲率处处非正的度量。
:::

::: exercise exr:exot-boundary-orders {level=2 compute=true}
延伸@sec:exot-computing的表格。计算$bP_{4k}$在所有维度$4k - 1 \leq 99$下的阶。下列哪些$k$的阶是某个幂次的$2$与一个质数的乘积？维度$99$中阶有多少位数字？
:::

::: exercise exr:exot-lean-values {level=2 lean=true}
在 Lean 中证明：对每个奇整数 $k$，$k^2 - 1$ 模 $7$ 的结果是 $0$、$1$、$3$ 或 $6$，且 $45 \cdot 8$ 不能被 $7$ 整除。一个无限整数集合 $k$ 必须先变为有限列表。如何实现这一点？

```lean
import Mathlib.LinearAlgebra.Matrix.Cartan.Basic
import Mathlib.Algebra.Ring.Parity
import Mathlib.Tactic

theorem milnor_values (k : ℤ) (hk : Odd k) :
    (k ^ 2 - 1) % 7 = 0 ∨ (k ^ 2 - 1) % 7 = 1 ∨
      (k ^ 2 - 1) % 7 = 3 ∨ (k ^ 2 - 1) % 7 = 6 := by
  sorry

theorem all_values : ∀ r ∈ ({0, 1, 3, 6} : Finset ℤ),
    ∃ k : ℤ, Odd k ∧ (k ^ 2 - 1) % 7 = r := by
  sorry

theorem plumbing_does_not_close (p₂ : ℤ) : 45 * 8 ≠ 7 * p₂ := by
  sorry
```
:::

## 讨论

- 存在一个同胚映射 $M_{2,-1} \to S^7$。向朋友解释为何这样的映射不可能同时是光滑的，并且其逆映射也是光滑的。图像中的“角”在哪些地方有帮助，在哪些地方又具有误导性？
- 米尔诺是在寻找别的东西时发现奇异球的。他想理解满足$H^4 = \mathbb{Z}$的8维流形。在本章的哪一步还能看到第一个问题？
- 证明一个流形是奇异的过程很简短，一旦知道$W$即可。为什么知道$W$如此重要，而不是仅仅知道$M$？
- 当$n = 12$时有一个光滑球，当$n = 11$时有$992$个。是$\Theta_n$的哪一部分造成了这一差别？

*项目。*编写一个程序，输入一棵顶点上标有偶数的树。程序计算粘合矩阵的行列式和符号差。如果行列式为$\pm 1$，还要计算边界在$\Theta_7$中的类。为此需要$S^4$上具有其他欧拉数的丛，以及它们的类$p_1$。哪些丛$E_{h,j}$满足$p_1 = 0$？尽量为更多的$28$个类找出最小的树。
