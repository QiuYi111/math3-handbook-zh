---
title: 和与交
---

从一个向量空间的两个子空间可以构造新的子空间。它们的交是一个子空间，由两个子空间的向量之和组成的集合也是一个子空间。并集一般不是子空间。本节研究和与交，以及和中的每个向量只能以唯一方式拆成两部分的情形。

::: definition def:subspace-sum (两个子空间的和)
设$U$和$W$是向量空间$V$的子空间。两个子空间$U$和$W$的**和**是集合
$$ U + W = \{\, \mathbf{u} + \mathbf{w} : \mathbf{u} \in U, \ \mathbf{w} \in W \,\}. $$
:::

交集$U \cap W$是同时位于$U$和$W$中的向量集合。

::: proposition prop:sum-intersection (和与交集)
设$U$和$W$是向量空间$V$的子空间。则$U + W$和$U \cap W$都是$V$的子空间。和$U + W$是包含$U$和$W$的最小子空间，交$U \cap W$是包含在二者之中的最大子空间。
:::

::: proof
我们使用@thm:subspace-test。该和包含$\mathbf{0} = \mathbf{0} + \mathbf{0}$。对于其中两个向量，
$$ (\mathbf{u}_1 + \mathbf{w}_1) + (\mathbf{u}_2 + \mathbf{w}_2) = (\mathbf{u}_1 + \mathbf{u}_2) + (\mathbf{w}_1 + \mathbf{w}_2), \qquad c(\mathbf{u}_1 + \mathbf{w}_1) = c\mathbf{u}_1 + c\mathbf{w}_1 , $$
由规则1、2和7，$\mathbf{u}_1 + \mathbf{u}_2$和$c\mathbf{u}_1$在$U$中，$\mathbf{w}_1 + \mathbf{w}_2$和$c\mathbf{w}_1$在$W$中。所以$U + W$是子空间。它包含$U$中的每个$\mathbf{u} = \mathbf{u} + \mathbf{0}$，也包含$W$中的每个$\mathbf{w} = \mathbf{0} + \mathbf{w}$。若子空间$X$包含$U$和$W$，由检验的条件2，它包含每个和$\mathbf{u} + \mathbf{w}$，所以$U + W \subseteq X$。

交集包含$\mathbf{0}$，它同时属于两者。如果$\mathbf{v}_1$和$\mathbf{v}_2$属于$U$和$W$，那么$\mathbf{v}_1 + \mathbf{v}_2$和$c\mathbf{v}_1$属于$U$，因为$U$是子空间，同样原因也属于$W$。因此$U \cap W$是子空间。位于$U$和$W$内的子空间也位于$U \cap W$内，这是交集定义的结果。
:::

对于张成，和很容易描述。$\operatorname{span}(\mathbf{u}_1, \dots, \mathbf{u}_k) + \operatorname{span}(\mathbf{w}_1, \dots, \mathbf{w}_l)$的向量是$\mathbf{u}_i$的组合加上$\mathbf{w}_j$的组合，也就是合并后的列表的组合。所以
$$ \operatorname{span}(\mathbf{u}_1, \dots, \mathbf{u}_k) + \operatorname{span}(\mathbf{w}_1, \dots, \mathbf{w}_l) = \operatorname{span}(\mathbf{u}_1, \dots, \mathbf{u}_k, \mathbf{w}_1, \dots, \mathbf{w}_l). $$ {#eq:sum-of-spans}
特别地，$\mathbb{R}^3$中两条直线$U = \operatorname{span}(\mathbf{u})$和$W = \operatorname{span}(\mathbf{w})$的和是$\operatorname{span}(\mathbf{u}, \mathbf{w})$。当两个向量互不为倍数时，这就是过原点、包含这两条直线的平面，如@fig:sum-of-lines所示。

::: figure fig:sum-of-lines {fig=a1-sum-of-lines width=0.7}
$\mathbb{R}^3$中过原点的两条直线$U$和$W$的和，是包含这两条直线的平面。平面上的每个向量$\mathbf{u} + \mathbf{w}$都是一个$U$中的向量加一个$W$中的向量。
:::

交来自方程。如果$U$和$W$由齐次线性方程给出，那么$U \cap W$由这些方程合在一起给出。用矩阵表示，$N(A) \cap N(B) = N\left(\begin{bmatrix} A \\ B \end{bmatrix}\right)$，其中右边的矩阵先放$A$的各行，再放$B$的各行。

::: example ex:two-planes (两个平面相交于一条直线)
设$U$为平面$x + y + z = 0$，$W$为平面$x - y = 0$在$\mathbb{R}^3$中。当一个向量满足两个方程时，它位于$U \cap W$中。第二个方程给出$y = x$，然后第一个方程给出$z = -2x$。所以
$$ U \cap W = \{\, (x, x, -2x) : x \in \mathbb{R} \,\} = \operatorname{span}((1, 1, -2)), $$
这是由@fig:intersection-planes给出的直线。和$U + W$是整个$\mathbb{R}^3$。向量$(1, -1, 0)$在$U$中但不在$W$中，所以$U + W$是比平面$W$更大的子空间。由@rem:subspaces-of-r3，这样大的子空间只有$\mathbb{R}^3$。
:::

::: figure fig:intersection-planes {fig=a1-intersection-planes width=0.7}
平面$x + y + z = 0$与平面$x - y = 0$相交于由$(1, 1, -2)$张成的直线。标记点是$\tfrac12 (1, 1, -2)$。
:::

并集$U \cup W$一般不是子空间。@fig:subspace-or-not图(c)中两条坐标轴的并集不满足检验的条件2。事实上，两个子空间的并集只有在其中一个包含另一个时才是子空间（@exr:union-of-two）。和$U + W$是代替并集的子空间：它是包含该并集的最小子空间。

## 直和

$U + W$的每个向量都是和$\mathbf{u} + \mathbf{w}$，但两部分不必唯一。取$\mathbb{R}^3$中过原点、交于一条直线的两个平面。直线上的向量$\mathbf{v}$既是$\mathbf{v} + \mathbf{0}$，也是$\mathbf{0} + \mathbf{v}$，两次都是第一项在第一个平面内、第二项在第二个平面内。各部分唯一的和值得一个名称。

::: definition def:direct-sum-two (两个子空间的直和)
设$U$和$W$是向量空间$V$的子空间。如果$U + W$的每个向量都只有一种方式写成$\mathbf{u} + \mathbf{w}$，其中$\mathbf{u}$在$U$中，$\mathbf{w}$在$W$中，那么和$U + W$是直和。此时把和记作$U \oplus W$。如果和是直和且$U + W = V$，就说$V$是$U$和$W$的**直和**，并写作$V = U \oplus W$。
:::

下一个定理把每个分解的唯一性，化成对一个子空间的检验。

::: theorem thm:direct-sum-criterion (直和判据)
设$U$和$W$是向量空间$V$的子空间。和$U + W$是直和当且仅当$U \cap W = \{\mathbf{0}\}$。所以$V = U \oplus W$当且仅当$U \cap W = \{\mathbf{0}\}$和$U + W = V$。
:::

::: proof
假设和是直和，设$\mathbf{v}$在$U \cap W$中。则$\mathbf{v} = \mathbf{v} + \mathbf{0}$，其中$\mathbf{v}$在$U$中、$\mathbf{0}$在$W$中；又有$\mathbf{v} = \mathbf{0} + \mathbf{v}$，其中$\mathbf{0}$在$U$中、$\mathbf{v}$在$W$中。两种分解必须相同，所以$\mathbf{v} = \mathbf{0}$。

现在假设$U \cap W = \{\mathbf{0}\}$，且设$\mathbf{u}_1 + \mathbf{w}_1 = \mathbf{u}_2 + \mathbf{w}_2$，其中$\mathbf{u}_1$、$\mathbf{u}_2$在$U$中，$\mathbf{w}_1$、$\mathbf{w}_2$在$W$中。则
$$ \mathbf{u}_1 - \mathbf{u}_2 = \mathbf{w}_2 - \mathbf{w}_1 . $$
左边在$U$中，右边在$W$中，所以两边都在$U \cap W$中，且都等于$\mathbf{0}$。因此$\mathbf{u}_1 = \mathbf{u}_2$和$\mathbf{w}_1 = \mathbf{w}_2$。定理的第二句由第一句和定义推出。
:::

::: example ex:direct-sums (直和)
1. $\mathbb{R}^2$中过原点的两条不同直线。对于$U = \operatorname{span}((1, 0))$和$W = \operatorname{span}((1, 1))$，若向量$t(1, 0) = s(1, 1)$同时属于两者，由第二个分量得$s = 0$，再由$t = 0$。所以$U \cap W = \{\mathbf{0}\}$。每个$(x, y)$都是$(x - y)(1, 0) + y(1, 1)$，所以$U + W = \mathbb{R}^2$和$\mathbb{R}^2 = U \oplus W$。
2. 在$\mathbb{R}^3$中，$xy$平面与$z$轴：$(x, y, z) = (x, y, 0) + (0, 0, z)$，并且只有$\mathbf{0}$同时属于两者。因此，$\mathbb{R}^3$是一个平面与一条直线的直和。
3. 对称矩阵与反对称矩阵。由@exr:symmetric-split可知，每个方阵都可以写成$A = \tfrac12(A + A^{\mathsf T}) + \tfrac12(A - A^{\mathsf T})$，即一个对称矩阵与一个反对称矩阵之和。若一个矩阵既是对称矩阵又是反对称矩阵，则它满足$A = A^{\mathsf T} = -A$，因此$A = 0$。所以$\mathbb{R}^{n \times n}$是对称矩阵与反对称矩阵的直和。
4. 偶函数与奇函数。一个函数$f$在$\mathcal{F}(\mathbb{R})$上是偶函数，当且仅当$f(-x) = f(x)$对所有$x$成立；是奇函数，当且仅当$f(-x) = -f(x)$。这两种函数都构成子空间，且
$$ f(x) = \frac{f(x) + f(-x)}{2} + \frac{f(x) - f(-x)}{2} $$
将$f$分解为偶部分与奇部分。一个既是偶函数又是奇函数的函数满足$f(x) = f(-x) = -f(x)$，因此它等于 0。于是$\mathcal{F}(\mathbb{R})$是偶函数与奇函数的直和。对于$f(x) = e^x$，两个部分分别是$\tfrac12(e^x + e^{-x})$和$\tfrac12(e^x - e^{-x})$。
:::

例 3 和例 4 具有相同的模式。一个做两次就回到原状态的操作，例如转置和变换$x \mapsto -x$，会把空间分成两部分：它保持不变的向量，以及它使其反号的向量。@exr:even-odd进一步延续了这一模式。

::: pitfall pit:three-lines
对于三个或更多子空间，仅仅任意两个的交都只有$\mathbf{0}$还不够。$\mathbb{R}^2$中过$(1, 0)$、$(0, 1)$和$(1, 1)$的三条直线，两两相交时都只交于$\mathbf{0}$。可是
$$ (1, 0) + (0, 1) + (-1, -1) = \mathbf{0} = \mathbf{0} + \mathbf{0} + \mathbf{0} $$
兰兰用两种方式将$\mathbf{0}$写成三条直线上向量之和。多个子空间需要满足的正确条件，要用到第 5 章的线性无关性。
:::

本书的 Lean 库按文中的定义，把$U + W$定义为一组向量之和，并证明它等于 Mathlib 中的上确界`U ⊔ W`。Mathlib 用`U ⊓ W`表示$U \cap W$，用`⊥`表示$\{\mathbf{0}\}$，用`IsCompl U W`表示$V = U \oplus W$。相应的定理用这些记号证明了@thm:direct-sum-criterion的两个部分。

::: lean thm:direct-sum-criterion
:::

::: check chk:sums
1. 在$\mathbb{R}^3$中，令$U$为$x$轴，$W$为平面$z = 0$。$U + W$和$U \cap W$是什么？直和是否存在？
2. 在$\mathcal{P}_2$中，让$U$表示常数多项式，让$W$表示具有$p(0) = 0$的多项式。证明$\mathcal{P}_2 = U \oplus W$。
3. 将 $(3, 1)$ 拆分为一个 $\operatorname{span}((1, 0))$ 向量和一个 $\operatorname{span}((1, 1))$ 向量。
:::
