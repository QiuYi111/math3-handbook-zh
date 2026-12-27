---
title: 练习
---

如本书始终所言，$k$是一个代数闭域。

::: exercise exr:tspc-cone {level=1}
设 $X = V(xy - z^3) \subseteq \mathbb{A}^3$。求 $T_pX$在原点及在 $(1, 1, 1)$处的值，对每种特征皆然。在 $X$的哪些点上，切空间与 $(1, 1, 1)$处的 $k^3$中的子空间相同？
:::

::: exercise exr:tspc-singular-cubic {level=1}
求曲线$y^2 = x^3 - 3x + 2$在$\mathbb{A}^2$中的所有特征下的一切奇点。将奇点移至原点，并判断其是节点还是尖点。
:::

::: exercise exr:tspc-umbrella {level=1}
求表面$x^2w = y^2z$在$\mathbb{P}^3$中的奇点集，在每种特征下。
:::

::: exercise exr:tspc-cusp-map {level=1}
设$C = V(y^2 - x^3) \subseteq \mathbb{A}^2$和$\varphi : \mathbb{A}^1 \to C$：$t \mapsto (t^2, t^3)$。对每个$t$，求$d_t\varphi$。对哪些$t$，它是单射？对哪些$t$，它满射到$T_{\varphi(t)}C$上？也考察特征$2$和$3$。
:::

::: exercise exr:tspc-product {level=2}
证明@prop:tspc-product。*提示：* 使用映射$x \mapsto (x, q)$和$y \mapsto (p, y)$。
:::

::: exercise exr:tspc-chain {level=2}
证明 @prop:tspc-chain。
:::

::: exercise exr:tspc-orthogonal {level=2}
设 $\mathrm{O}_n(k) = \{ A : A^{\mathsf{T}}A = E \} \subseteq \mathbb{A}^{n^2}$。

1. 设$\operatorname{char} k \ne 2$。证明在$E$处的切空间是由满足$A^{\mathsf{T}} = -A$的矩阵构成的空间，并求$\dim_E \mathrm{O}_n(k)$。*提示：* 数一数方程个数，得到下界。
2. 设$\operatorname{char} k = 2$且$n = 1$。会出什么问题？
:::

::: exercise exr:tspc-linear-space {level=2}
设$F$是$x_0, \dots, x_n$中次数为$d \ge 2$的型，且在一个维数为$m \ge n/2$、$\mathbb{P}^n$的线性子空间上恒为零。证明$F$是奇异型。$\mathbb{P}^3$中包含平面的光滑曲面有哪些？这里所有连通分量的维数都是$2$。
:::

::: exercise exr:tspc-euler {level=2}
设$\operatorname{char} k = p > 0$，又设$F$是$n + 1$个变量的次数为$d \ge 2$的型。

1. 假设$p \nmid d$。证明$F$恰在其偏导数的公共零点处奇异。
2. 假设$p \mid d$和$d \ge 3$。证明$x^d + y^{d - 1}z + z^{d - 1}x$是光滑型，尽管它的偏导数在$\mathbb{P}^2$中有公共零点。
3. 假设$p \mid d$，设$q$是$F$的偏导数的公共零点。求一个次数为$d/p$的型$G$，使得$F + G^p$及其所有导数在$q$处都为零。
:::

::: exercise exr:tspc-one-equation {level=3}
设$X \subseteq \mathbb{A}^n$是仿射簇，且$p \in X$。证明下面两个命题等价。

1. $p$是$X$的光滑点，且$\dim_p X = n - 1$。
2. 存在多项式$f \in I(X)$，满足$d_pf \ne 0$，它在局部环$\mathcal{O}_{\mathbb{A}^n,p}$中生成$X$的理想。
:::

::: exercise exr:tspc-determinantal {level=3}
设$1 \le r < \min(m, n)$，设$M_r \subseteq \mathbb{A}^{mn}$为秩至多为$r$的$m \times n$矩阵构成的簇。证明$\operatorname{Sing} M_r = M_{r - 1}$。*提示：* 对秩更小的矩阵$A$，考察直线$A + tE_{ij}$。对秩为$r$的情形，在两边乘以可逆矩阵。
:::

::: exercise exr:tspc-finite-iso {level=3}
设$\varphi : X \to Y$是双射的有限态射，且对每个$p \in X$，$d_p\varphi$是单射。证明$\varphi$是同构。对到尖点的映射$t \mapsto (t^2, t^3)$，哪一条假设不成立？
:::

::: exercise exr:tspc-group {level=3}
*代数群*是一个带有群结构的准射影簇$G$，使得乘法$G \times G \to G$和求逆$G \to G$都是态射。证明$G$是光滑的，其连通分量互不相交，且维数都相同。
:::

::: exercise exr:tspc-pencil {level=3}
设$\operatorname{char} k \ne 2$，$n \ge 2$，$a_0, \dots, a_n \in k$。证明：对不同的$a_i$，簇
$$ X = V\Big( \sum_{i = 0}^n x_i^2 , \ \sum_{i = 0}^n a_ix_i^2 \Big) \subseteq \mathbb{P}^n $$
是纯维数为$n - 2$的光滑簇。证明当$n = 3$、$a_0 = a_1$且$a_0, a_2, a_3$互不相同时，$X$奇异。
:::

::: exercise exr:tspc-biduality {level=4 source=harris1992}
设$\operatorname{char} k = 0$，设$X \subsetneq \mathbb{P}^n$是非空不可约射影簇。令$C_X \subseteq \mathbb{P}^n \times \check{\mathbb{P}}^n$是如下点对$(p, H)$构成的集合的闭包：其中$p$是$X$的光滑点，且$\mathbb{T}_pX \subseteq H$。

1. 证明$C_X$是不可约的，维数为$n - 1$，其在$\check{\mathbb{P}}^n$中的像为$X^*$。
2. 设$(p, H)$是$C_X$的一般点。证明$\mathbb{T}_HX^*$包含所有满足$p \in H'$的$H'$组成的超平面。*提示：* 对$\sum_i h_ip_i = 0$求导，并利用@lem:tspc-generic-surjective。
3. 由此推出，交换两个因子后，$C_X$与$C_{X^*}$相等，且$X^{**} = X$。
:::

::: exercise exr:tspc-kleiman {level=4 source=kleiman1974}
设$\operatorname{char} k = 0$，设$X, Y \subseteq \mathbb{P}^n$是光滑不可约射影簇，且$G = \mathrm{GL}_{n + 1}(k)$。证明存在非空开集$V \subseteq G$，使得对每个$g \in V$，$gX$与$Y$要么横截相交，要么不相交。*提示：* 令$W = \{ (g, x) \in G \times X : gx \in Y \}$。证明$W$是光滑的，并研究投影$W \to G$。
:::

::: exercise exr:tspc-cubic-count {level=2 compute=true}
$x, y, z$上系数在$\mathbb{F}_q$中的三次型有$10$个系数。差一个常数因子，这样的型有$(q^{10} - 1)/(q - 1)$个。

1. 设$F$是在$\mathbb{F}_q$的代数闭包上奇异的型。证明它有一个奇点，其坐标在$\mathbb{F}_q$、$\mathbb{F}_{q^2}$或$\mathbb{F}_{q^3}$中。
2. 用程序统计$q = 2$和$q = 3$时光滑与奇异的三次型各有多少个。奇异型占多大比例？与$1/q$比较。
:::

::: exercise exr:tspc-fermat-lean {level=2 lean=true}
在 Lean 中证明：系数域中$3 \ne 0$成立时，$x^3 + y^3 + z^3$的偏导数只有公共零点$0$。

```lean
import Mathlib.Algebra.MvPolynomial.PDeriv

open MvPolynomial in
example {K : Type*} [Field K] (h3 : (3 : K) ≠ 0) (v : Fin 3 → K) :
    (∀ i, eval v (pderiv i (∑ j, X j ^ 3 : MvPolynomial (Fin 3) K)) = 0) ↔ v = 0 := by
  sorry
```
:::

## 讨论

- 向朋友解释：为什么锥面除一个点外，每一点都有切平面？不要用"极限"这个词。
- 与小组讨论：一条曲线的真实图像看起来没有拐角，但该点却是奇点。这种情况如何发生？你应该相信哪种检验方法？
- 用自己的话讲出主要思想：为什么点对（点，超平面）的计数能证明光滑曲面的大多数平面截面是光滑的？
- 项目：选一族含单参数$t$的平面曲线，例如$y^2 = x^3 + tx + 1$。对较小的$p$，在$\mathbb{C}$上和$\overline{\mathbb{F}}_p$上分别找出使曲线奇异的$t$值。寻找一个素数，使你所选族中的每条曲线都是奇异的。
