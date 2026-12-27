---
title: 练习
---

和本书一贯的约定一样，$k$是代数闭域。

::: exercise exr:vdim-axes {level=1}
设$X = V(xy, yz, zx) \subseteq \mathbb{A}^3$。求$X$的不可约分量和维数。再找出两个多项式，使它们的公共零点集为$X$。
:::

::: exercise exr:vdim-sl {level=1}
求群 $\mathrm{SL}_n(k)$作为 $\mathbb{A}^{n^2}$的闭子集的维数。
:::

::: exercise exr:vdim-conics {level=1}
二次曲线$V(F) \subseteq \mathbb{P}^2$，其中$F \ne 0$是$2$次多项式，只差一个非零常数因子，构成$\mathbb{P}^5$。证明过两个给定点的二次曲线构成这个$\mathbb{P}^5$的一个线性子空间，并求它的维数。
:::

::: exercise exr:vdim-cusp {level=1}
设$C = V(y^2 - x^3) \subseteq \mathbb{A}^2$。证明由$x$和$y$给出的两个映射$C \to \mathbb{A}^1$都是有限映射。在任意特征下，$0$上的纤维有多少个点？$1$上的纤维有多少个点？
:::

::: exercise exr:vdim-proper-subset {level=2}
1. 设$X$为一个不可约的准射影簇，$Y \subsetneq X$为一个闭子集。证明$\dim Y < \dim X$。
2. 举一个可约的$X$，使得这一性质不成立的例子。
:::

::: exercise exr:vdim-product {level=2}
对非空的拟射影簇$X$和$Y$，证明@prop:vdim-product中的公式$\dim(X \times Y) = \dim X + \dim Y$。
:::

::: exercise exr:vdim-curve-finite {level=2}
设$X$是不可约射影曲线，$\varphi : X \to Y$是到某个拟射影簇的非常值态射。证明$\varphi$是有限态射，并且$\varphi(X)$是$Y$中的不可约闭曲线。
:::

::: exercise exr:vdim-plane-to-line {level=2}
设$n \ge 2$。证明每个态射$\mathbb{P}^n \to \mathbb{P}^1$都是常值的。
:::

::: exercise exr:vdim-two-surfaces {level=2}
1. 在$\mathbb{A}^4$中找出两个不可约曲面，它们恰好有一个公共点。与@thm:vdim-intersection比较。
2. 代数簇$Q = V(xw - yz) \subseteq \mathbb{A}^4$的维数为$3$。证明它包含平面$x = y = 0$和$z = w = 0$。由此推出：如果把$\mathbb{A}^4$换成$Q$，@thm:vdim-intersection的第1部分就不再成立。
:::

::: exercise exr:vdim-codimension-one {level=3}
设$n \ge 1$，设$X \subseteq \mathbb{P}^n$是维数为$n - 1$的等维射影簇。证明$X$是超曲面，并且理想$I(X)$由一个齐次多项式生成。
:::

::: exercise exr:vdim-semicontinuous {level=3}
证明@cor:vdim-semicontinuous。*提示：* 第1部分只需考虑不可约的$X$和支配态射$\varphi$，并对$\dim X$作归纳。
:::

::: exercise exr:vdim-nilpotent {level=3}
设$N \subseteq \mathbb{A}^{n^2}$是所有$n \times n$幂零矩阵的集合。证明$N$是不可约代数簇，维数为$n^2 - n$。*提示：* 求出$N$的$n$个方程。然后利用每个幂零矩阵都可写成$gug^{-1}$，其中$g$可逆，$u$是严格上三角矩阵。
:::

::: exercise exr:vdim-linear-subspace {level=3}
设$X \subseteq \mathbb{P}^n$是非空射影簇，维数为$r$。

1. 不用@thm:vdim-projection，只用超平面证明：存在一个维数为$n - r - 1$的线性子空间，它与$X$不相交。（空集的维数为$-1$。）
2. 证明：每一个维度至少为$n - r$的线性子空间都与$X$相交。
3. 把线性形式组$(L_0, \dots, L_r)$（共$r + 1$个）看作$\mathbb{A}^{(r + 1)(n + 1)}$中的点。证明在$X$中没有公共零点的那些线性形式组构成非空开集。
:::

::: exercise exr:vdim-two-quadrics {level=3}
证明挠三次曲线$C \subseteq \mathbb{P}^3$不是两个二次曲面的公共零点集。*提示：* 求出所有在$C$上为零的二次齐次多项式。把它们写成一个$3 \times 3$行列式，三行分别是$(c_1, c_2, c_3)$、$(x, y, z)$和$(y, z, w)$，其中$c_i$是常数。
:::

::: exercise exr:vdim-lang-weil {level=4 source=langweil1954}
设$k$是$\mathbb{F}_q$的一个代数闭包，设$X \subseteq \mathbb{A}^n$是系数在$\mathbb{F}_q$中的多项式的非空零点集，其维数为$r$。

1. 证明存在一个常数$c$，使得对所有$m \ge 1$有$\lvert X(\mathbb{F}_{q^m}) \rvert \le c\, q^{mr}$。
2. 假设$X$的每个不可约分量都是一组多项式的零点集，这些多项式的系数在$\mathbb{F}_q$中，且恰有$l$个分量的维数为$r$。不用证明（直接引用）朗（Lang）和魏尔（Weil）的定理@eq:vdim-lang-weil，证明$\lvert X(\mathbb{F}_{q^m}) \rvert = l\,q^{mr} + R_m$，其中$\lvert R_m \rvert \le c'\, q^{m(r - 1/2)}$，$c'$为常数。
3. 设$q = 3$和$X = V(x^2 + y^2) \subseteq \mathbb{A}^2$。对每个$m$求$\lvert X(\mathbb{F}_{3^m}) \rvert$。虽然$x^2 + y^2$在$\mathbb{F}_3$上不可约，但@eq:vdim-lang-weil的哪条假设不成立？
:::

::: exercise exr:vdim-n-hypersurfaces {level=4 source=eisenbudevans1973}
设 $n \ge 1$。证明埃森伯格与埃文斯关于射影空间的定理：每一个非空的射影变种 $X \subseteq \mathbb{P}^n$ 是 $n$ 个形式的公共零点集。（允许形式 $0$。）你可以使用以下步骤。

1. 设$p = [0 : \dots : 0 : 1] \in X$，$\pi$是以$p$为中心的投影。对闭集$B \subseteq \mathbb{P}^{n - 1}$，定义$C_B = \{ p \} \cup \pi^{-1}(B)$。证明只需证明如下命题：*存在$I(X)$中的$\dim B + 1$个多项式，它们在$C_B$中的公共零点恰好是$X \cap C_B$中的点。*
2. 设$B$不可约。把$I(X)$中的多项式看作$x_n$的多项式，系数在模去$I(B)$的意义下。证明：存在闭集$B' \subsetneq B$，使得在$C_{B'}$之外，一个多项式$g \in I(X)$就够了。
3. 把第2步推广到可约的$B$，并对$\dim B$作归纳来证明这个命题。
:::

::: exercise exr:vdim-monomials {level=2 compute=true}
对于$n \ge 2$，设$P_n \subseteq \mathbb{A}^n$为单项式$x_1x_2, x_2x_3, \dots, x_{n - 1}x_n$的零点集。

1. 用@alg:vdim-monomial求$n = 2, \dots, 6$时的$\dim P_n$，并通过列出所有点，数出$P_n$在$\mathbb{F}_2$、$\mathbb{F}_3$和$\mathbb{F}_5$上的点数。
2. 设 $N_n(q)$为 $P_n$在 $\mathbb{F}_q$上的点的个数。求 $N_n(q)$的递推关系并证明它。当 $n \le 6$成立时，将 $N_n(q)$表示为 $q$的多项式，并将其次数与首项系数与 $P_n$比较。
:::

::: exercise exr:vdim-lean {level=2 lean=true}
在 Mathlib 中，`topologicalKrullDim X`是拓扑空间`X`的不可约闭子集链长度的上确界。证明子空间的维数不会超过原空间。引理`Topology.IsInducing.topologicalKrullDim_le`处理诱导拓扑的映射。

```lean
import Mathlib.Topology.KrullDimension

example {X : Type*} [TopologicalSpace X] (Y : Set X) :
    topologicalKrullDim Y ≤ topologicalKrullDim X := by
  sorry
```
:::

## 谈谈它

- 向朋友解释：空间中两个方程的公共零点为什么可能包含一个平面，而每个方程单独却只描述一个曲面。
- 与小组讨论：映射$(x, y) \mapsto (x, xy)$把一条直线压成一个点。你们还知道哪些曲面间的映射有这种过大的纤维？这样的点可能出现在目标空间的哪些位置？
- 用自己的话讲清楚主要思想：怎样不解出每个矩阵的元素，就能求出一组矩阵的维数？
- 项目：自选三个方程组，用程序分别数出它们在$\mathbb{F}_2$、$\mathbb{F}_3$、$\mathbb{F}_5$和$\mathbb{F}_7$上的零点个数。画出零点个数的对数关于$\log q$的图，从每条直线的斜率读出一个维数，再与证明比较。
