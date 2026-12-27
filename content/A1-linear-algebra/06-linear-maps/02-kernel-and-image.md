---
title: 核与像
---

第四章为每个矩阵给出了两个子空间：零空间$N(A)$，即$A\mathbf{x} = \mathbf{0}$的解；列空间$C(A)$，即向量$A\mathbf{x}$。每个线性映射都有这两个子空间。它们告诉我们映射丢失了哪些信息，以及它能到达哪些向量。

::: definition def:kernel (核)
设$T \colon V \to W$为一个线性映射。$T$的**核**是将向量$T$映射到零向量的那些向量的集合。
$$ \ker T = \{\, \mathbf{v} \in V \mid T\mathbf{v} = \mathbf{0} \,\} . $$
:::

::: definition def:image (像)
设$T \colon V \to W$为线性映射。$T$的**像**是$T$的所有取值组成的集合，
$$ \operatorname{im} T = \{\, T\mathbf{v} \mid \mathbf{v} \in V \,\} . $$
:::

核位于定义域$V$中，像位于目标空间$W$中。对于矩阵$A$的映射，核是零空间，像是列空间：$\ker A = N(A)$和$\operatorname{im} A = C(A)$。有些书把像称为$T$的值域，也有些书把核称为$T$的零空间。

::: proposition prop:kernel-image-subspaces (核与像都是子空间)
设$T \colon V \to W$是线性映射。那么$\ker T$是$V$的子空间，$\operatorname{im} T$是$W$的子空间。
:::

::: proof
我们使用@thm:subspace-test。由@prop:linear-map-rules，$T\mathbf{0} = \mathbf{0}$，所以$\mathbf{0}$同时属于这两个集合。如果$T\mathbf{u} = \mathbf{0}$且$T\mathbf{v} = \mathbf{0}$，那么$T(\mathbf{u} + \mathbf{v}) = \mathbf{0} + \mathbf{0} = \mathbf{0}$且$T(c\mathbf{u}) = c\mathbf{0} = \mathbf{0}$，所以核对加法和数乘封闭。对于像，$T\mathbf{u}$与$T\mathbf{v}$之和为$T(\mathbf{u} + \mathbf{v})$，且$c\,T\mathbf{u} = T(c\mathbf{u})$，所以值的和与数乘仍是值。
:::

@fig:kernel-image展示了一个从$\mathbb{R}^3$到自身的线性映射的核与像。这个映射把空间压平到一个平面上，整条直线上的向量都被映射到原点。

::: figure fig:kernel-image {fig=a1-kernel-image width=0.95}
矩阵$A = \begin{bmatrix} 1 & 0 & 1 \\ 0 & 1 & 1 \\ 1 & 1 & 2 \end{bmatrix}$对应的映射的核与像。（a）在定义域中，核是经过$(1, 1, -1)$的直线；$A$把这条直线上的每个点都映射到$\mathbf{0}$。（b）在目标空间中，像是平面$z = x + y$，由像向量$A\mathbf{e}_1$、$A\mathbf{e}_2$、$A\mathbf{e}_3$张成，它们分别是矩阵$A$的列。
:::

::: example ex:kernel-image (核与像)
1. 对于导数$D \colon \mathcal{P}_n \to \mathcal{P}_n$，核是常数多项式组成的集合，因为$p' = 0$当且仅当$p$是常数。像是$\mathcal{P}_{n-1}$：每个次数不超过$n - 1$的多项式都是某个次数不超过$n$的多项式的导数，并且没有导数的次数为$n$。
2. 对于在$a$处的求值，核是满足$p(a) = 0$的多项式组成的集合。这些多项式都是$(x - a)q$的形式，即$x - a$的倍数。像是整个$\mathbb{R}$，因为常数多项式$c$的值为$c$。
3. 对于$\mathbb{R}^{2 \times 2}$上的迹，核是形如$\begin{bmatrix} a & b \\ c & -a \end{bmatrix}$的矩阵组成的集合，像是$\mathbb{R}$。
4. 对于零映射$V \to W$，核是$V$，像是$\{\mathbf{0}\}$。对于恒等映射，核是$\{\mathbf{0}\}$，像是$V$。
:::

## 单射与满射

如果不同的向量有不同的像，映射$T \colon V \to W$就是[单射]{.idx}，即只有当$\mathbf{u} = \mathbf{v}$时才有$T\mathbf{u} = T\mathbf{v}$。如果$W$中的每个向量都是某个向量的像，即$\operatorname{im} T = W$，它就是[满射]{.idx}。既是单射又是满射的映射称为[双射]{.idx}。这些术语对任意函数都适用。对于线性映射，核决定它是不是单射。

::: proposition prop:kernel-injective (单射)
线性映射$T$是单射，当且仅当$\ker T = \{\mathbf{0}\}$。
:::

::: proof
假设$T$是单射，设$T\mathbf{v} = \mathbf{0}$。又因为$T\mathbf{0} = \mathbf{0}$，由单射性得$\mathbf{v} = \mathbf{0}$。所以核是$\{\mathbf{0}\}$。反过来，假设$\ker T = \{\mathbf{0}\}$且$T\mathbf{u} = T\mathbf{v}$。那么$T(\mathbf{u} - \mathbf{v}) = T\mathbf{u} - T\mathbf{v} = \mathbf{0}$，所以$\mathbf{u} - \mathbf{v}$在核中，从而$\mathbf{u} = \mathbf{v}$。
:::

对于一般的函数，判断单射要考察每一对点。对于线性映射，只要看映射到$\mathbf{0}$的点就够了。在$\mathcal{P}_n$上的导数不是单射，因为$D1 = D0 = 0$。积分$J \colon \mathcal{P}_n \to \mathcal{P}_{n+1}$是单射：如果$Jp = 0$，那么$p = DJp = 0$。它不是满射，因为每个值$Jp$都满足$(Jp)(0) = 0$，而常数多项式$1$不是任何向量的值。

## $T\mathbf{v} = \mathbf{w}$的解

第二章发现，$A\mathbf{x} = \mathbf{b}$的解是某个特解加上$A\mathbf{x} = \mathbf{0}$（@thm:solution-structure）的解。该证明仅使用了线性性质，因此对每个线性映射都成立。

::: proposition prop:fibers (线性方程的解)
设$T \colon V \to W$为线性映射，并设$T\mathbf{v}_0 = \mathbf{w}$。那么$T\mathbf{v} = \mathbf{w}$当且仅当$\mathbf{v} - \mathbf{v}_0$在$\ker T$中。因此，$T\mathbf{v} = \mathbf{w}$的解是形如$\mathbf{v}_0 + \mathbf{k}$的向量，其中$\mathbf{k}$在$\ker T$中。
:::

::: proof
由线性性，$T(\mathbf{v} - \mathbf{v}_0) = T\mathbf{v} - \mathbf{w}$。这等于$\mathbf{0}$，当且仅当$T\mathbf{v} = \mathbf{w}$。
:::

因此，当$\mathbf{w}$不在像中时，$T\mathbf{v} = \mathbf{w}$的解集为空集；否则它是核的一个副本，由$\mathbf{v}_0$平移得到。@fig:fibers展示了平面到直线的映射中的这些副本。每个解集都是一条与核平行的直线，这些直线填满平面且互不相交。

::: figure fig:fibers {fig=a1-fibers width=0.6}
$T(x, y) = x + 2y = w$的解集为$w = -2, -1, \dots, 3$。核，即直线$x + 2y = 0$，用粗线标出。其余每个解集都是将核平移一个解$\mathbf{v}_0$得到的，这里为$\mathbf{v}_0 = (w, 0)$。
:::

::: example ex:differential-equation (一个微分方程)
求$\mathcal{P}_3$中所有满足$p' = 3x^2 + 1$的多项式$p$。一个解是$p_0 = x^3 + x$。$D$的核是常数构成的集合，所以由@prop:fibers可知，解为$x^3 + x + c$，其中$c$为任意数。这就是微积分中的积分常数。在这里，它表现为导数的核。
:::

同样的情形也适用于微积分和物理中的线性微分方程。这类方程的所有解，都是一个特解加上齐次方程的解，因为方程的左边是函数的线性映射。

::: pitfall pit:kernel-in-domain
核与像位于不同的空间中。对于$T \colon \mathbb{R}^3 \to \mathbb{R}^2$，核是$\mathbb{R}^3$的子空间，像是$\mathbb{R}^2$的子空间。除非$V = W$，否则一个向量不可能同时属于这两个集合。即使是算子，这两个子空间也可能相交：对于$T(x, y) = (y, 0)$，两者都是$x$轴。
:::

::: pitfall pit:kernel-zero
核$\{\mathbf{0}\}$不是空的：它包含零向量。每个核和每个像都是子空间，因此都包含$\mathbf{0}$。核永远不会是空集。
:::

本书的Lean库把核与像定义为集合，证明它们就是Mathlib中的`LinearMap.ker`和`LinearMap.range`，并证明了@prop:kernel-image-subspaces和@prop:kernel-injective。

::: lean def:kernel
:::

::: check chk:kernel-and-image
1. 求从$\mathbb{R}^3$到$\mathbb{R}^2$的映射$(x, y, z) \mapsto (x - y, y - z)$的核与像。
2. 从$\mathcal{P}_2$到$\mathbb{R}^2$的映射$p \mapsto (p(0), p(1))$是单射吗？是满射吗？
3. 找出$\mathcal{P}_2$中所有$p$，使用一个解和在$0$处的求值核$p(0) = 2$。
:::
