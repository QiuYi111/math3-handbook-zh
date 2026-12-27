---
title: 局部环
---

## 定义

环中的单位双侧都有逆（@def:rng-unit）。在$\mathbb{Z}_{(2)}$中，分母$b$为奇数的分数$a/b$，构成元素；其中分子$a$也为奇数的分数是单位，分子$a$为偶数的分数不是单位（@prop:idom-local）。两个非单位的和，分子仍是偶数（@fig:flen-local）。这正是证明 Krull–Schmidt 定理所需的性质。

::: definition def:flen-local-ring (局部环)
环$R \neq 0$是**局部环**，当且仅当$R$中两个非单位之和仍是非单位。
:::

::: lean def:flen-local-ring
:::

::: figure fig:flen-local {fig=a6-flen-local width=0.85}
$\mathbb{Z}_{(2)}$中的分数$a/b$，满足$|a| \leq 6$和$b \in \{1, 3, 5, 7\}$。图中点$(a, b)$处。非单位（$a$为偶数）以强调色标出其所处的列。它们对加法封闭，并构成理想$2\mathbb{Z}_{(2)}$。
:::

::: proposition prop:flen-local-ideal (局部环的最大理想) {lean="none: Mathlib has the maximal ideal of a local ring only for commutative rings"}
设$R$为局部环，$\mathfrak{m}$为其非单位元素的集合。

1. 一侧有逆的元素是单位。
2. $\mathfrak{m}$是双边理想，且它是$R$的唯一极大左理想。
3. $R/\mathfrak{m}$是一个除环。
:::

::: proof
首先，$0$和$1$是仅有的幂等元。事实上，若$e^2 = e$且$e \neq 0, 1$，则$e(1 - e) = 0$且$1 - e \neq 0$，所以$e$不是单位；同理$1 - e$也不是单位。但它们的和$1$是单位。

对于第1部分，设$yx = 1$。则$(xy)^2 = x(yx)y = xy$，所以$xy = 0$或$xy = 1$。若$xy = 0$，则$x = x(yx) = (xy)x = 0$，且$1 = yx = 0$，这与$R \neq 0$矛盾。所以$xy = 1$，且$x$是单位。若改为$x$有右逆，则交换两者的角色。

第二部分中，设$x \in \mathfrak{m}$和$r \in R$。若$rx$是单位$u$，则$(u^{-1}r)x = 1$，由第一部分可知$x$也是单位。所以$rx \in \mathfrak{m}$，同样地，$xr \in \mathfrak{m}$也成立。又$0 \in \mathfrak{m}$，且$-x = (-1)x \in \mathfrak{m}$。根据定义，$\mathfrak{m}$是双边理想，且$\mathfrak{m} \neq R$，因为$1 \notin \mathfrak{m}$。左理想$L \neq R$不含单位，所以$L \subseteq \mathfrak{m}$。因此$\mathfrak{m}$是唯一的极大左理想。第三部分中，若$x \notin \mathfrak{m}$，则$x$是单位，所以$x + \mathfrak{m}$是$R/\mathfrak{m}$的单位。
:::

## 例子

1. 一个除环是局部环，其$\mathfrak{m} = 0$。
2. 由@prop:idom-local可知，$\mathbb{Z}_{(p)}$是局部环，其$\mathfrak{m} = p\mathbb{Z}_{(p)}$。
3. 域上的$k[[x]]$是局部环。级数$a_0 + a_1x + \cdots$是单位当且仅当$a_0 \neq 0$，因此$\mathfrak{m} = (x)$。
4. $k[x]/(x^n)$是局部环，其$\mathfrak{m} = (x)/(x^n)$。若$a_0 \neq 0$，则$a = a_0(1 - y)$，其中$y \in (x)$，且$y^n = 0$，因此$a^{-1} = a_0^{-1}(1 + y + \dots + y^{n-1})$。同样地，$\mathbb{Z}/p^k$是局部环，其$\mathfrak{m} = (p)$。
5. $\mathbb{Z}$、$\mathbb{Z}/6$和$k \times k$都不是局部环。在$\mathbb{Z}$中，非单位元$3$和$-2$的和是$1$。在$\mathbb{Z}/6$中，$3 + 4 = 1$；在$k \times k$中，$(1, 0) + (0, 1) = (1, 1)$。
6. 当$n \geq 2$时，$T_n(k)$不是局部环。乘积的对角线是各对角线的乘积，因此到对角线的映射是同态$T_n(k) \to k^n$。它把单位映为单位，因此$E_{11}$和$I - E_{11}$都是非单位元，其和为$I$。

含有幂等元$e \neq 0, 1$的环绝不是局部环，这由证明的第一步可知。因此，由@thm:lmod-summands-idempotents可知，可分解模的自同态环不是局部环。

## 不可分解模的自同态

::: theorem thm:flen-local-endomorphisms (局部自同态环) {lean="none: the proof needs the theory of noncommutative local rings, which Mathlib does not have"}
设$M$的长度有限。则$M$不可分解当且仅当$\operatorname{End}_R(M)$是局部环。这时$\operatorname{End}_R(M)$中的非单位元就是幂零自同态。
:::

::: proof
如果$\operatorname{End}_R(M)$是局部的，则它不是$0$，因此$M \neq 0$，且它的唯一幂等元是$0$和$1$。所以$M$由@thm:lmod-summands-idempotents不可分解。

现在设$M$不可分解。则$\operatorname{End}_R(M) \neq 0$，且由@cor:flen-nilpotent-or-unit可知，它的非单位元就是幂零自同态。设$f$和$g$为非单位元，并假设$f + g = u$是单位元。则$u^{-1}f + u^{-1}g = 1$。映射$h = u^{-1}f$不是单位元，因为$f = uh$，所以对某个$m$有$h^m = 0$。于是$u^{-1}g = 1 - h$是单位元，其逆为$1 + h + \dots + h^{m-1}$。因此$g = u(1 - h)$是单位元，这与事实不符。
:::

例如，$\operatorname{End}(\mathbb{Z}/8) \cong \mathbb{Z}/8$是局部的，而$\operatorname{End}(\mathbb{Z}) \cong \mathbb{Z}$不是，尽管$\mathbb{Z}$不可分解。

::: check chk:flen-local
1. $\mathbb{Z}/9$、$\mathbb{Z}/10$和$\mathbb{Q}[x]/(x^2 + 1)$中哪些是局部环？
2. 找出$\mathbb{F}_2[x]/(x^3)$的非单位，并验证它们构成一个理想。
3. 设$R$是定义在$k$上的矩阵环$\begin{bmatrix} a & b \\ 0 & a \end{bmatrix}$。证明$R$是局部环，并求出$\mathfrak{m}$。
:::
