---
title: 对角部分与幂零部分
---

关于小模的两个观察引出了本章的两个定理。

## $\mathfrak{sl}_2$中的两种元素

由@eq:ssla-vm可知，在$V(m)$上$h$的特征值为$m, m - 2, \dots, -m$，且$e$把每个$v_i$映到$v_{i-1}$的倍数。因此$h$是对角的，且在每一个$V(m)$上都有$e^{m+1} = 0$。其他元素的表现也一样。

::: example ex:ssla-sl2-types ($\mathfrak{sl}_2$的每一个元素都有一种类型)
设 $x \in \mathfrak{sl}_2(\mathbb{C})$。其特征多项式为 $t^2 + \det x$，因此 $x^2 = -(\det x) I$。

1. 若$\det x \neq 0$，则$x$有两个不同的特征值$\pm\lambda$。因此，对于可逆矩阵$g$，有$x = g(\lambda h)g^{-1}$，且$x$是可对角化的。例如，$e + f$的特征值为$\pm 1$。
2. 若$\det x = 0$，则$x^2 = 0$，且$x$是幂零的。

所以$\mathfrak{sl}_2$中的元素要么可对角化，要么幂零，并且只有$0$两者兼具。现在考虑$x = e + h$在$V(2)$上的作用。由@eq:ssla-vm可知，它的矩阵是
$$ \begin{bmatrix} 2 & 2 & 0 \\ 0 & 0 & 1 \\ 0 & 0 & -2 \end{bmatrix} . $$
它有三个不同的特征值$2, 0, -2$，所以也可对角化。从$V(1)$到$V(2)$，类型没有改变。
:::

在$\mathfrak{sl}_3$中，一个元素可能不属于任何类型。那么它有两个部分。

::: example ex:ssla-sl3-parts (矩阵$\mathfrak{sl}_3$的两个部分)
设
$$ x = \begin{bmatrix} 1 & 1 & 1 \\ 0 & 1 & 0 \\ 0 & 0 & -2 \end{bmatrix} \in \mathfrak{sl}_3(\mathbb{C}) . $$
它的特征多项式是 $(t - 1)^2(t + 2)$。乔丹-舍瓦利埃分解（A2, @thm:minp-jordan-chevalley）将 $x = s + n$写成 $s$可对角化，$n$幂零，且 $sn = ns$。部分 $s$是 $x$的多项式。我们需要一个多项式 $p$，使得 $p(t) - 1$能被 $(t - 1)^2$和 $p(-2) = -2$整除。选择 $p(t) = 1 - \tfrac13(t - 1)^2$是可行的，因为 $1 - \tfrac13 \cdot 9 = -2$。所以
$$ s = I - \tfrac13(x - I)^2 = \begin{bmatrix} 1 & 0 & 1 \\ 0 & 1 & 0 \\ 0 & 0 & -2 \end{bmatrix}, \qquad n = x - s = \begin{bmatrix} 0 & 1 & 0 \\ 0 & 0 & 0 \\ 0 & 0 & 0 \end{bmatrix} . $$
我们验证这些说法。乘积 $(s - I)(s + 2I)$ 等于 $0$，所以 $s$ 可对角化，其特征值为 $1, 1, -2$。同样地，$n^2 = 0$ 和 $sn = E_{12} = ns$ 也成立。矩阵 $s$ 不是 $x$ 的对角矩阵，这是 A2 警告要避免的错误（@pit:minp-diagonal-part）。
:::

两部分都有迹 $0$，因此都位于 $\mathfrak{sl}_3$（@fig:ssla-jordan）中。这对每一个 $x \in \mathfrak{sl}_n(\mathbb{C})$都成立：$n$是幂零的，所以 $\operatorname{tr} n = 0$，然后得到 $\operatorname{tr} s = \operatorname{tr} x = 0$。

::: figure fig:ssla-jordan {fig=a9-ssla-jordan width=0.9}
矩阵$x$是@ex:ssla-sl3-parts的矩阵，把它写成了可对角部分$s$与幂零部分$n$之和。非零元素已加底纹。这三个矩阵的迹都是$0$，所以它们的和仍在$\mathfrak{sl}_3$中。
:::

## 各个部分可以依赖于模块

对于一个非半单的李代数，元素的类型是模块的性质，而非元素本身的性质。

::: example ex:ssla-line-types (一条直线和三个模块)
设$L = \mathbb{C}x$为维数为$1$的李代数。空间$V$上的每一个算子都使$V$成为$L$-模：让$x$以该算子作用。在$V = \mathbb{C}^2$上依次取
$$ \begin{bmatrix} 1 & 0 \\ 0 & -1 \end{bmatrix}, \qquad \begin{bmatrix} 0 & 1 \\ 0 & 0 \end{bmatrix}, \qquad \begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix} . $$
同一个$x$先以可对角化算子作用，再以幂零算子作用。在第三个模中，该算子的两个部分是$I$和$E_{12}$。它们都不是该算子的倍数，所以$L$的像不包含它们。
:::

这构成了本章的第一个问题。设$L$是半单的且$x \in L$。$x$是否在$L$内部有两个部分，这些部分不依赖于模，而在每一个模上都变成$x$的两个部分？

## 每一个模都分解吗？

第二个问题是关于子模的。

::: example ex:ssla-v1-v1 (一个可分解的张量积)
设$V = V(1) \otimes V(1)$定义在$\mathbb{C}$上，作用为$x(v \otimes w) = xv \otimes w + v \otimes xw$。令
$$ w = v_0 \otimes v_1 - v_1 \otimes v_0 . $$
由$ev_0 = 0$和$ev_1 = v_0$得$ew = v_0 \otimes v_0 - v_0 \otimes v_0 = 0$，以及$fw = v_1 \otimes v_1 - v_1 \otimes v_1 = 0$。因此$hw = [e, f]w = 0$也成立，且直线$\mathbb{C}w$是与$V(0)$同构的子模。

由$v_0 \otimes v_0$、$v_0 \otimes v_1 + v_1 \otimes v_0$和$v_1 \otimes v_1$张成的空间$U$也是子模。算子$f$把第一个向量映到第二个，把第二个映到$2 v_1 \otimes v_1$。把这三个向量记作$v_0, v_1, v_2$，这就是$m = 2$时的@eq:ssla-vm。所以$U \cong V(2)$，且
$$ V(1) \otimes V(1) \cong V(0) \oplus V(2) . $$
:::

这里直线$\mathbb{C}w$有补空间。在@ex:ssla-line-types的第二个模中，直线$\mathbb{C}e_1$是子模，但它没有补空间，因为它是$E_{12}$唯一的特征直线。第二个问题是：半单代数的模的每一个子模都有补空间吗？

两个问题的答案都是肯定的，适用于$\mathbb{C}$且在有限维情形下。第一个问题在第5.2节中针对$L$本身，以及在第5.6节中针对其模进行解答。第5.5节回答了第二个问题。

::: check chk:ssla-opening
1. 求$\begin{bmatrix} 2 & 0 & 0 \\ 0 & -1 & 5 \\ 0 & 0 & -1 \end{bmatrix}$的可对角化部分和幂零部分。
2. $e - f$ 在 $\mathbb{C}$ 上可对角化吗？它是幂零矩阵吗？
3. 找出一个矩阵$x \in \mathfrak{b}_2$，其两个部分都位于$\mathfrak{b}_2$内，且均不为零。
:::
