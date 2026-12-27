---
title: 定理结束之处
---

本节说明：@sec:nsol-lie中用到的$\mathbb{C}$的两个性质都不能省略；此外，恩格尔定理考察的是每一个元素，而不是一组基。

设$k$的特征为$p > 0$。将$V = k^p$的基编号为$e_0, e_1, \dots, e_{p-1}$，且下标模$p$运算。设$x$为循环移位，$y$为对角映射。

$$
x e_i = e_{i+1}, \qquad y e_i = i\, e_i \qquad (i = 0, 1, \dots, p - 1).
$$

对于$p = 3$，各列给出$e_0, e_1, e_2$的像。

$$
x = \begin{pmatrix} 0 & 0 & 1 \\ 1 & 0 & 0 \\ 0 & 1 & 0 \end{pmatrix}, \qquad y = \begin{pmatrix} 0 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 2 \end{pmatrix}, \qquad yx - xy = \begin{pmatrix} 0 & 0 & -2 \\ 1 & 0 & 0 \\ 0 & 1 & 0 \end{pmatrix}.
$$

在$\mathbb{Q}$上，角点处是$-2$。模$3$时为$1$，然后是$[y, x] = x$（@fig:nsol-char-p）。

::: figure fig:nsol-char-p {fig=a9-nsol-char-p width=0.9}
映射$x$和$y$对$p = 3$作用在基$e_0, e_1, e_2$上，画在一个圆上。映射$x$的箭头绕圆一周，而$y$把$e_i$乘以$i$。括号$[y, x]$对$i = 0, 1$把$e_i$映为$(i + 1 - i)e_{i+1}$，并把$e_2$映为$(0 - 2)e_0 = e_0$，因为模$3$有$-2 = 1$。所以$[y, x] = x$。
:::

::: proposition prop:nsol-char-p (没有公共特征向量的可解代数) {lean="none: an explicit example in characteristic p; Mathlib has no such example"}
设$k$为特征为$p > 0$的域，设$x$和$y$为作用在$V = k^p$上的上述映射。则$[y, x] = x$，因此$x$与$y$的张成空间$L$是$\mathfrak{gl}(V)$的一个可解子代数，其维数为$2$。但$x$与$y$没有公共特征向量。
:::

::: proof
对于$i = 0, \dots, p - 2$，$[y, x] e_i = y e_{i+1} - x(i e_i) = (i + 1) e_{i+1} - i e_{i+1} = e_{i+1}$。对于$i = p - 1$，$[y, x] e_{p-1} = y e_0 - (p - 1) e_0 = (1 - p) e_0 = e_0$，因为$p = 0$在$k$中。所以$[y, x] e_i = x e_i$对每一个$i$成立，且$[y, x] = x$。然后$[L, L] = kx$和$[kx, kx] = 0$，因此$L$是可解的。映射$x$和$y$是独立的，因为$y$是对角矩阵而$x$不是。

$y$的特征值$0, 1, \dots, p - 1$是$k$中互不相同的元素。因此，$y$的每个特征向量都是某个$e_i$的非零倍数。但$x e_i = e_{i+1}$不是$e_i$的倍数，因为$p \ge 2$。因此，$y$的任何特征向量都不是$x$的特征向量。
:::

@thm:nsol-lie的证明在引理处中断了。这里$K = [L, L] = kx$。由于$x^p = 1$，$x$的特征多项式是$t^p - 1 = (t - 1)^p$，其特征向量是$u = e_0 + e_1 + \dots + e_{p-1}$的倍数。所以$W = ku$。但$yu = e_1 + 2e_2 + \dots + (p - 1)e_{p-1}$不在$W$中。在@lem:nsol-invariance的证明中，以$w = u$和$y$代替$x$，向量$u, yu, \dots, y^{p-1}u$张成$V$。所以$m = p$，而$m\lambda([x, y]) = p \cdot (-1) = 0$在$k$中没有提供信息。

兰兰的 Go 函数`CommonEigenvectorsMod`对$p = 2, 3, 5, 7$尝试$\mathbb{F}_p^p$的所有直线。它找到$y$的$p$条特征线、$x$的一条特征线，但没有公共特征线。

在$\mathbb{R}$上，特征值可能不存在。实数倍的四分之一转$J$

$$
L = \mathbb{R} J, \qquad J = \begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix},
$$

形成一个阿贝尔、可解的子代数，属于 $\mathfrak{gl}_2(\mathbb{R})$。$J$ 的特征多项式是 $t^2 + 1$，没有实根，因此 $L$ 在 $\mathbb{R}^2$ 中没有公共特征向量。在 $\mathbb{C}$ 上，$J$ 的特征向量是 $(1, -i)$ 和 $(1, i)$。

::: example ex:nsol-sl2-nilpotent-basis (幂零矩阵的一组基)
设$k$的特征不是$2$。在$\mathfrak{sl}_2$中取

$$
e = \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix}, \qquad f = \begin{pmatrix} 0 & 0 \\ 1 & 0 \end{pmatrix}, \qquad h + e - f = \begin{pmatrix} 1 & 1 \\ -1 & -1 \end{pmatrix}.
$$

每个矩阵的平方都等于$0$：对第三个矩阵，乘积的四个元素是$1 - 1$、$1 - 1$、$-1 + 1$和$-1 + 1$。这三个矩阵线性无关，因为$h = (h + e - f) - e + f$，所以它们构成$\mathfrak{sl}_2$的一组基。由@lem:nsol-ad-of-nilpotent，它们都是ad-幂零元。然而，由@ex:nsol-solvable-examples可知，$\mathfrak{sl}_2$既不是幂零的，甚至也不是可解的。元素$h$不是ad-幂零元：$\operatorname{ad} h$的特征值为$2$、$0$和$-2$，对应的特征向量为$e$、$h$和$f$。
:::

::: check chk:nsol-limits
1. 对$p = 2$，写出$x$和$y$，并验证在$\mathbb{F}_2$上$[y, x] = x$。
2. 代数$\mathbb{R}J$在$\mathbb{R}^2$中加上单位矩阵后是否有公共特征向量？
3. $e + f$是一个幂零矩阵吗？它是否是$\mathfrak{sl}_2(\mathbb{C})$中的ad-幂零元素？
:::
