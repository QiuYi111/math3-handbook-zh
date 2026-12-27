---
title: 陪集
---

本章中，$V$是域$F$上的向量空间，$W$是$V$的子空间。A1 已经见过集合$v + W$：线性方程组的解集是一个解加上零空间（@thm:solution-structure）。本节给这些集合起个名字，并证明它们把$V$分成互不相交的几块。

## 陪集及其背后的关系

::: definition def:quo-coset (陪集)
对于$v$在$V$中的情况，$W$通过$v$的**陪集**是集合
$$ v + W = \{v + w : w \in W\} . $$
:::

::: lean def:quo-coset
:::

对于直线$W$在$\mathbb{R}^2$中的陪集，是与$W$平行的直线，如图@fig:quo-opening所示。对于平面$W$在$\mathbb{R}^3$中的陪集，是与$W$平行的平面（@fig:quo-cosets-planes）。陪集$0 + W$就是$W$本身。

::: figure fig:quo-cosets-planes {fig=a2-quo-cosets-planes width=0.75}
由$z = 0$给出的平面$W$在$\mathbb{R}^3$中的陪集是平面$z = c$。向量$v$和$v'$落在同一个平面上，所以$v + W = v' + W$。最上面的平面是$2v + W$。
:::

当$u - v$在$W$时，写$u \sim v$。这是F1（@def:equivalence-relation）意义上的等价关系。它具有自反性，因为$v - v = 0$在$W$中。它具有对称性，因为$v - u = -(u - v)$。它具有传递性，因为$u - x = (u - v) + (v - x)$。每一步都使用了子空间的一个规则：$W$包含0，并且对负数和和封闭。这些类就是该关系的陪集。

::: proposition prop:quo-coset-equal (相等的陪集)
对于$u$和$v$在$V$中，下列条件等价：（1）$u + W = v + W$；（2）$u$位于$v + W$；（3）$u - v$位于$W$。两个陪集要么相等，要么互不相交，且$W$的陪集覆盖$V$。
:::

::: proof
若（1）成立，则$u = u + 0$属于$u + W = v + W$，即为（2）。若（2）成立，则$u = v + w$对某个$w$在$W$中成立，且$u - v = w$，即为（3）。若（3）成立，则$u + W$是关系$\sim$的$u$类，$v + W$是$v$类，且$u \sim v$；因此这些类相等（@thm:equivalence-partition）。等价关系的类要么相等，要么互不相交，且每个$v$都位于其自身的类$v + W$中。
:::

::: lean prop:quo-coset-equal
:::

所以一个陪集有很多名字。陪集中的每个向量都是它的一个代表元，且只有当$v - v'$在$W$中时才有$v + W = v' + W$。在@fig:quo-cosets-planes中，向量$v$和$v'$相差平面$z = 0$中的一个向量，所以它们表示同一个平面。

::: example ex:quo-solution-set (一个系统的解集)
设$A$是一个$m \times n$矩阵，定义在$F$上，其零空间为$N(A)$，设$x_p$是$Ax = b$的一个解。由@thm:solution-structure可知，解集是陪集$x_p + N(A)$。例如，在$\mathbb{R}$上，方程$x + y + z = 3$的解构成平面$(1, 1, 1) + W$，其中$W$是平面$x + y + z = 0$。代表元$(3, 0, 0)$也表示同一个陪集，因为$(3, 0, 0) - (1, 1, 1) = (2, -1, -1)$属于$W$。
:::

子空间的陪集也称为仿射子空间。A1 把方程组的解集画成不经过原点的直线和平面；这些就是仿射子空间。

::: pitfall pit:quo-coset-not-subspace (陪集很少是子空间。)
陪集 $v + W$ 只有当它是 $W$ 时才是子空间。子空间包含 0，而 0 属于 $v + W$ 当且仅当 $-v$，因此 $v$ 也属于 $W$。于是由 @prop:quo-coset-equal 得 $v + W = W$。平面 $x + y + z = 3$ 不是 $\mathbb{R}^3$ 的子空间，但它是下一节商空间中的一个元素。
:::

::: check chk:quo-cosets
1. 设$W$是$(1, 2)$在$\mathbb{R}^2$中的张成。$(3, 1) + W = (5, 5) + W$？$(3, 1) + W = (4, 4) + W$？
2. 描述由$(0, 0, 1)$生成的直线在$\mathbb{R}^3$中的陪集。
3. 在$\mathbb{F}_2$上，$\mathbb{F}_2^4$的二维子空间有多少个陪集？每个陪集含有多少个向量？
:::
