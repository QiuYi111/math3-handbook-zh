---
title: 正规算子
---

假设一个算子$T$具有正交归一的特征向量基。在此基下，它的矩阵$D$是对角阵，而算子$T^*$的矩阵是$\overline{D}$的共轭转置，同样为对角阵。两个对角矩阵可交换，因此$T^*T = TT^*$。这一必要条件构成了本章所讨论的算子类。

## 定义

::: definition def:spec-normal (正规算子)
有限维内积空间上的算子$T$是**正规的**，当且仅当$T^*T = TT^*$。满足$A^*A = AA^*$的复方阵$A$称为**正规矩阵**。
:::

::: lean def:spec-normal
:::

第8章中的大多数算子都是正规的：

- 一个自伴算子，因为$T^*T = T^2 = TT^*$；
- 一个斜自伴算子，因为$T^*T = -T^2 = TT^*$；
- 一个幺正算子，因为 $U^*U = I = UU^*$；
- 每个多项式$p(T)$都是正规算子$T$的多项式（@exr:spec-normal-poly）。

但正规算子不一定属于这些类型。矩阵$\begin{pmatrix} 1 & -1 \\ 1 & 1 \end{pmatrix}$是正规的。它既不是自伴的，也不是斜自伴的，也不是酉的，因为它把每个向量都放大为原来的$\sqrt2$倍。矩阵$\begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$不是正规的：$A^*A = \begin{pmatrix} 1 & 1 \\ 1 & 2 \end{pmatrix}$，但$AA^* = \begin{pmatrix} 2 & 1 \\ 1 & 1 \end{pmatrix}$。

@eq:cip-cartesian的笛卡尔分解$T = A + iB$给出另一种视角。简单计算可得$T^*T - TT^* = 2i(AB - BA)$。因此，$T$是正规的，当且仅当它的两个自伴部分可交换（@exr:spec-normal-parts）。用复数的语言来说，$z = x + iy$的两部分可交换，因为所有复数都可交换。对算子而言，只有正规算子才满足这一点。

## 范数检验

::: proposition prop:spec-normal-norm (范数检验)
一个算子$T$在有限维复内积空间上是正规的，当且仅当$\lVert Tv \rVert = \lVert T^*v \rVert$对每一个向量$v$成立。
:::

::: proof
对于每一个 $v$，
$$ \lVert Tv \rVert^2 - \lVert T^*v \rVert^2 = \langle Tv, Tv \rangle - \langle T^*v, T^*v \rangle = \langle v, (T^*T - TT^*)v \rangle . $$
算子$S = T^*T - TT^*$是自伴的。如果$T$是正规的，则$S = 0$，且两个范数一致。反之，若两个范数一致，则对每一个$v$都有$\langle v, Sv \rangle = 0$，因此由@thm:cip-self-adjoint-real之后的注记可知$S = 0$。
:::

::: lean prop:spec-normal-norm
:::

这个判别法对正规算子$T$有三个直接的推论。

::: proposition prop:spec-normal-eigen (正规算子的特征向量)
设$T$为正规的。则：

1. $\ker T = \ker T^*$;
2. 如果 $Tv = \lambda v$，那么 $T^*v = \overline{\lambda}v$；
3. 不同特征值对应的$T$的特征向量是正交的。
:::

::: proof
第一部分由范数判据得出：$Tv = 0$当且仅当$T^*v = 0$。对于第二部分，算子$T - \lambda I$是正规的，因为它的伴随算子是$T^* - \overline{\lambda}I$，且这两个算子可交换。将第一部分应用于该算子：$(T - \lambda I)v = 0$得到$(T^* - \overline{\lambda}I)v = 0$。对于第三部分，设$Tu = \lambda u$和$Tv = \mu v$，满足$\lambda \neq \mu$。由第二部分可知$T^*u = \overline{\lambda}u$，所以
$$ \lambda\langle u, v \rangle = \langle \overline{\lambda}u, v \rangle = \langle T^*u, v \rangle = \langle u, Tv \rangle = \mu\langle u, v \rangle . $$
因此 $(\lambda - \mu)\langle u, v \rangle = 0$，以及 $\langle u, v \rangle = 0$。
:::

::: lean prop:spec-normal-eigen
:::

第三部分说明：正规算子的各个特征空间两两垂直。@fig:spec-opening的矩阵$M$不满足这一点：它的特征向量$(1, 0)$和$(1, 1)$不正交，所以$M$不是正规的。

::: pitfall pit:spec-normal-sum (正规算子的和与积)
正规算子不构成一个子空间，它们也不闭合于乘积运算。$\begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$和$\begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix}$都是正规的，但它们的和$\begin{pmatrix} 0 & 2 \\ 0 & 0 \end{pmatrix}$不是。当正规算子互相交换时，它们的和与乘积也是正规的（@sec:spec-commuting）。
:::

::: check chk:spec-normal
$\begin{pmatrix} 1 & i \\ i & 1 \end{pmatrix}$是否是正规的？是否是自伴的？
:::
