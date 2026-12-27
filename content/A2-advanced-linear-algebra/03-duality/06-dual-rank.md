---
title: 不使用坐标求秩
---

数学A1证明了矩阵的行空间和列空间维数相同（@thm:row-rank-column-rank）。它的证明数了简化阶梯形中的主元个数。这个结论讲的是$A$和$A^{\mathsf T}$，而@thm:dual-map-matrix说明$A^{\mathsf T}$是对偶映射的矩阵。所以这个定理应该讲的是$T$和$T'$。本节不用行化简，而以这种形式证明它。

## 对偶映射的秩

::: theorem thm:dual-map-rank (映射与其对偶映射的秩相同)
设$V$和$W$为有限维的，设$T \colon V \to W$为线性的。则
$$ \operatorname{im} T' = (\ker T)^0 \qquad \text{and} \qquad \operatorname{rank} T' = \operatorname{rank} T . $$ {#eq:dual-rank}
:::

::: proof
由@prop:dual-map-kernel，$\ker T' = (\operatorname{im} T)^0$。对$T'$用秩-零度定理，并把@thm:dual-annihilator-dimension用于$\operatorname{im} T$在$W$中，
$$ \operatorname{rank} T' = \dim W^{*} - \dim (\operatorname{im} T)^0 = \dim W - (\dim W - \operatorname{rank} T) = \operatorname{rank} T . $$
对于这个图像：如果$\psi$在$W^{*}$中，且$v$在$\ker T$中，则$T'(\psi)(v) = \psi(Tv) = 0$。所以$\operatorname{im} T' \subseteq (\ker T)^0$。由$T$和@eq:dual-annihilator-dimension的秩-零度定理，得$\dim (\ker T)^0 = \dim V - \dim \ker T = \operatorname{rank} T$。这等于$\operatorname{rank} T'$，所以这两个子空间相等。
:::

::: lean thm:dual-map-rank
:::

现在把它用到矩阵上。设$A$是域$F$上的$m \times n$矩阵，设$T \colon F^n \to F^m$是$Tx = Ax$。映射$T$的秩等于$A$的列空间的维数。由@thm:dual-map-matrix，$T'$在对偶标准基下的矩阵是$A^{\mathsf T}$，所以$T'$的秩等于$A^{\mathsf T}$的列空间的维数，而它就是$A$的行空间。

::: corollary cor:dual-row-rank (行秩等于列秩)
对于每一个域上的矩阵$A$，其行空间和列空间具有相同的维数。
:::

::: lean cor:dual-row-rank
:::

证明不用阶梯形，也不用主元。它用到两点：子空间与其零化子的维数之和为全空间维数，以及$T'$的核恰好是那些在$T$的像上恒为零的泛函。其余部分就是秩-零度定理。

## 行是函数泛函

@eq:dual-rank还说明了哪些线性泛函是各行的线性组合。矩阵$A$的第$i$行是线性泛函$x \mapsto (Ax)_i$，它等于$T'(e_i^{*})$，其中$e_i^{*}$是$F^m$上的第$i$个坐标泛函。因此，把$A$的行空间看作线性泛函空间时，它就是$T'$的像。该定理指出，这个行空间等于$(\ker A)^0$：一个线性泛函是各行的线性组合，当且仅当它在零空间上为零。

::: example ex:dual-rank-example (秩为1的矩阵)
设
$$ A = \begin{pmatrix} 1 & 2 & 1 \\ 2 & 4 & 2 \end{pmatrix} . $$
零空间是$\mathbb{R}^3$中的平面$x + 2y + z = 0$，维数为2。它的零化子维数为$3 - 2 = 1$，且由线性泛函$x + 2y + z$张成。行$(1, 2, 1)$和$(2, 4, 2)$张成同一条直线。两者的秩都是1。
:::

在$\mathbb{R}^n$中，A1 第10章把这个事实表述为“行空间和零空间是正交补”。这里的版本不需要点积，因此对任意域都成立。在$\mathbb{F}_2$上，正交补可能与子空间本身相交，如@pit:dual-annihilator-not-complement所示，但零化子的结论仍然成立。

::: remark rem:dual-rank-infinite (无限维)
@prop:dual-map-kernel在任意维数下都成立。有了基的存在性，$\operatorname{im} T' = (\ker T)^0$也成立：在$\ker T$上为零的线性泛函经由$V/\ker T \cong \operatorname{im} T$分解，子空间$\operatorname{im} T$上的线性泛函可以通过扩充基延拓到$W$。秩是一个基数，需要更细致的处理，我们没有用到它。
:::

::: check chk:dual-rank
1. 一个$4 \times 6$矩阵的零空间维数为3。它的行空间维数是多少？$A^{\mathsf T}$的零空间维数是多少？
2. 函数$x - y$是否是$\begin{pmatrix} 1 & 1 & 0 \\ 0 & 1 & 1 \end{pmatrix}$的行的组合？使用零空间来判断。
3. 设$T \colon V \to W$是满射的，且$V$与$W$为有限维的。$\ker T'$是什么？
:::
