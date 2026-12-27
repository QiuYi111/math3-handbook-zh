---
title: 子空间
---

遵循斐波那契规则的数列都在所有数列的空间中。$A\mathbf{x} = \mathbf{0}$的解在$\mathbb{R}^n$中，多项式在$\mathbb{R}$上的函数空间中。在每种情况下，一个较小的向量空间都位于一个较大的向量空间之中，并使用后者的运算。本节给这类集合命名，并给出一个简单的判定方法。

::: definition def:subspace (子空间)
设$V$是向量空间。$V$的一个**子空间**是$V$的一个子集$S$，它使用$V$中的加法和数乘运算，本身也是向量空间。
:::

要按定义逐一检验，我们需要检查$S$中向量的和与数乘仍在$S$中，找出$S$中的零向量和负向量，再检验八条规则。大部分工作已经完成：这些规则对$V$中的全部向量都成立，而$S$中的向量也在其中。下一个定理只处理剩下的部分。

::: theorem thm:subspace-test (子空间检验)
设$V$是向量空间。$S$是$V$的子集，当且仅当满足以下条件时，它是子空间：

1. $S$包含$V$的零向量$\mathbf{0}$；
2. 对$S$中的任意$\mathbf{u}$和$\mathbf{v}$，$\mathbf{u} + \mathbf{v}$都在$S$中；
3. 对$S$中的任意$\mathbf{v}$和任意实数$c$，$c\mathbf{v}$都在$S$中。
:::

::: proof
首先假设$S$是子空间。条件2和条件3成立，因为当$S$是具有这些运算的向量空间时，$V$的运算必须产生属于$S$的向量。对于条件1，设$\mathbf{z}$是向量空间$S$的零向量。根据$S$中的规则3可得$\mathbf{z} + \mathbf{z} = \mathbf{z}$，这是一关于$V$的方程，因此由@eq:self-sum得$\mathbf{z} = \mathbf{0}$。故$\mathbf{0}$属于$S$。

现在假设三个条件都成立。由条件2和条件3，$V$的运算作用在$S$中的向量上时，结果仍在$S$中。由条件1，零向量$\mathbf{0}$在$S$中。对$S$中的$\mathbf{v}$，由条件3，它的负向量$-\mathbf{v} = (-1)\mathbf{v}$（即@prop:scalar-rules）在$S$中。八条规则对$V$中的所有向量都成立，所以也对$S$中的向量成立。因此，$S$以$V$的运算构成向量空间。
:::

条件1可以换成“$S$非空”。如果$S$含有某个向量$\mathbf{v}$，在条件3中取$c = 0$，就得到$0\mathbf{v} = \mathbf{0}$在$S$中。实际使用时，条件1最快，应当先查：一个集合如果不含$\mathbf{0}$，就不是子空间，不必再查其他条件。

条件2和条件3合起来说明：$S$对线性组合封闭。如果$\mathbf{v}_1, \dots, \mathbf{v}_k$都在$S$中，由条件3，每个$c_i\mathbf{v}_i$都在$S$中；再由条件2，把$k - 1$个向量相加，它们的和仍在$S$中。所以，子空间包含其向量的每一个线性组合。

## 例子

::: example ex:subspaces (子空间)
1. 在每一个向量空间$V$中，集合$\{\mathbf{0}\}$和$V$本身都是子空间。我们称$\{\mathbf{0}\}$为零子空间。
2. 设$\mathbb{R}^n$中的$\mathbf{v} \neq \mathbf{0}$不为零。过原点的直线$\{t\mathbf{v} : t \in \mathbb{R}\}$是子空间：它包含$0\mathbf{v} = \mathbf{0}$，并且$s\mathbf{v} + t\mathbf{v} = (s + t)\mathbf{v}$和$c(t\mathbf{v}) = (ct)\mathbf{v}$都在这条直线上。
3. 设$A$是$m \times n$矩阵。方程$A\mathbf{x} = \mathbf{0}$的解构成$\mathbb{R}^n$的子空间。它包含$\mathbf{0}$，条件2和条件3分别由@prop:homogeneous-closed给出。@sec:column-and-null-space称它为$A$的零空间。
4. 对称的$n \times n$矩阵组成$\mathbb{R}^{n \times n}$的一个子空间。零矩阵是对称的；如果$A^{\mathsf T} = A$且$B^{\mathsf T} = B$，那么$(A + B)^{\mathsf T} = A^{\mathsf T} + B^{\mathsf T} = A + B$且$(cA)^{\mathsf T} = cA^{\mathsf T} = cA$。
5. 每个$\mathcal{P}_n$都是$\mathcal{P}$的子空间，$\mathcal{P}$是$\mathcal{F}(\mathbb{R})$的子空间，运算都按函数值逐点进行。
6. $\mathcal{P}_2$中满足$p(1) = 0$的多项式$p$构成一个子空间。零多项式在1处的值为0；如果$p(1) = q(1) = 0$，那么$(p + q)(1) = 0 + 0 = 0$，并且$(cp)(1) = c \cdot 0 = 0$。
7. 满足斐波那契规则@eq:fibonacci-rule的数列构成数列空间的一个子空间，依据是@ex:fibonacci-sum。
:::

在例6中，条件$p(1) = 0$是系数的线性方程：$a_0 + a_1 + a_2 = 0$。在例4中，条件$A^{\mathsf T} = A$是一组线性方程$a_{ij} - a_{ji} = 0$。斐波那契规则是一组线性方程$a_{k+2} - a_{k+1} - a_k = 0$，每项对应一个$k$。在所有这些情况下，子空间是齐次线性方程的解集，而@prop:homogeneous-closed的证明对其成立。当方程的右边不是0时，该集合不满足条件1。具有$p(1) = 1$的多项式不构成子空间，因为零多项式具有$p(1) = 0$。

@fig:subspace-or-not展示了平面的四个子集，其中一个为子空间，其余三个则不满足。每个不满足的情况对应测试中的不同条件。

::: figure fig:subspace-or-not {fig=a1-subspace-or-not width=0.95}
$\mathbb{R}^2$的一个子空间和三个不是子空间的子集。(a) 过原点的直线$y = x/2$包含$\mathbf{u}$、$\mathbf{v}$和$\mathbf{u} + \mathbf{v}$。(b) 直线$y = x/2 + 1$不经过$\mathbf{0}$，它上面两点的和（空心点）不在直线上。(c) 两条坐标轴的并集包含$\mathbf{u}$和$\mathbf{v}$，但不包含$\mathbf{u} + \mathbf{v}$。(d) 四分之一平面$x \ge 0$，$y \ge 0$对加法封闭，但包含$\mathbf{v}$，不包含$-\mathbf{v}$。
:::

::: example ex:not-subspaces (未能通过检验的子集)
1. 直线$y = x/2 + 1$不满足条件1。它也不满足条件2：$(-1.6, 0.2)$和$(0.8, 1.4)$在直线上，但它们的和$(-0.8, 1.6)$满足$x/2 + 1 = 0.6 \neq 1.6$。
2. $x$轴和$y$轴的并集包含$\mathbf{0}$，并且对数乘封闭，因为坐标轴上的点乘以一个数后仍在这条轴上。它不满足条件 2：$(1, 0) + (0, 1) = (1, 1)$不在任何一条坐标轴上。
3. 由满足$x \ge 0$和$y \ge 0$的向量$(x, y)$组成的象限包含$\mathbf{0}$，并且对向量加法封闭。它不满足条件3：$(-1)(1, 1) = (-1, -1)$不在其中。
4. 具有整数坐标的向量$\mathbb{R}^2$包含$\mathbf{0}$，且对向量和与相反向量封闭，但不包含$\tfrac12 (1, 0)$。它们不满足条件3。
:::

::: pitfall pit:sums-not-enough
对加法封闭不能保证是子空间，对数乘封闭也不能。上面的例3和例4对加法封闭，却不满足条件3；例2对数乘封闭，却不满足条件2。要检查全部三个条件，并且$S$中的向量、$c$中的数都要任取，不能只取几个。只检验一对向量，可以说明一个集合不是子空间，却不能说明它是子空间。
:::

::: remark rem:subspaces-of-r3
$\mathbb{R}^2$的子空间是零子空间、过原点的直线和$\mathbb{R}^2$本身（@exr:subspaces-of-plane）。$\mathbb{R}^3$的子空间是零子空间、过原点的直线、过原点的平面和$\mathbb{R}^3$。不经过原点的直线或平面绝不是子空间，因为它不经过$\mathbf{0}$。证明$\mathbb{R}^3$没有其他子空间要用到第 5 章的维数。
:::

本书的Lean库给出了子集`S`的定义`V`。当该集合是Mathlib`Submodule`中的向量集合时，它就是一个子空间，Mathlib形式的子空间。该库以文本中提到的三个条件陈述了子空间的判定准则，并在两个方向上进行了证明。它适用于任意域`K`代替$\mathbb{R}$，如同@sec:other-fields所做。

::: lean thm:subspace-test
:::

::: check chk:subspaces
1. $\mathbb{R}^3$中满足$x + y + z = 0$的向量$(x, y, z)$组成的集合是子空间吗？换成$x + y + z = 1$呢？换成$xyz = 0$呢？
2. 迹满足$a_{11} + a_{22} = 0$的$2 \times 2$矩阵集合，是$\mathbb{R}^{2 \times 2}$的子空间吗？
3. $\mathcal{P}_3$中满足$p(0) = p(1)$的多项式集合是子空间吗？换成$p(0) = 1$呢？
:::
