---
title: 线性泛函
---

一个映射到数域上的线性映射是最简单的线性映射。它将每一个向量映射为一个数。本节定义这类映射，收集主要例子，并展示它们在平面上的表现。

## 泛函与对偶空间

设$V$为数域$F$上的向量空间。数域$F$本身是其上的向量空间，维数为1。

::: definition def:dual-functional (线性泛函)
在$V$上的**线性泛函**是$\varphi \colon V \to F$。
:::

::: lean def:dual-functional
:::

::: definition def:dual-space (对偶空间)
$V$的**对偶空间**是$V$上线性泛函构成的空间$V^{*} = \operatorname{Hom}(V, F)$。
:::

::: lean def:dual-space
:::

由@def:fld-hom-space可知，$V^{*}$是一个向量空间：$(\varphi + \psi)(v) = \varphi(v) + \psi(v)$和$(c\varphi)(v) = c\,\varphi(v)$。它的零元素是将每个向量映射到0的函数。这种函数也称为余向量或线性形式。

::: example ex:dual-rows (F^n 上的泛函是行)
在$F^n$上，固定标量$a_1, \dots, a_n$，并令
$$ \varphi(x) = a_1 x_1 + a_2 x_2 + \dots + a_n x_n . $$ {#eq:dual-row}
这是线性的，因此是一个泛函。每个作用在$F^n$上的泛函都具有这种形式。设$e_1, \dots, e_n$为标准基，且令$a_j = \varphi(e_j)$。则有$\varphi(x) = \varphi(\sum_j x_j e_j) = \sum_j a_j x_j$。因此，作用在$F^n$上的泛函是一行$(a_1, \dots, a_n)$，而$\varphi(x)$是该行与列向量$x$的乘积。特别地，坐标函数$x \mapsto x_j$都是泛函。
:::

把泛函与行向量对应起来，可以换一个角度看线性方程组。方程$a_1 x_1 + \dots + a_n x_n = b$对某个泛函$\varphi$来说是$\varphi(x) = b$。含$m$个方程的方程组，就是$m$个泛函取给定值。

::: example ex:dual-evaluation (某点处的取值)
设$V = F[x]$是多项式空间，并固定$F$中的$t$。映射$\operatorname{ev}_t(p) = p(t)$是线性泛函，因为$(p + q)(t) = p(t) + q(t)$和$(cp)(t) = c\,p(t)$。映射$p \mapsto p'(t)$取$t$处的导数，也是线性泛函。
:::

::: example ex:dual-integral (积分)
设$V = C[0, 1]$是$[0, 1]$上连续函数构成的实向量空间。积分
$$ I(f) = \int_0^1 f(x) \, dx $$
是线性泛函，因为积分是线性的。对每个固定的连续$g$，$f \mapsto \int_0^1 g(x) f(x) \, dx$也是线性泛函。这里$V$是无限维的，它的线性泛函不是行向量。
:::

::: example ex:dual-trace (迹)
在方阵空间$F^{n \times n}$上，迹$\operatorname{tr} X = x_{11} + x_{22} + \dots + x_{nn}$是一个线性泛函。对每个固定的下标对$i, j$，$X \mapsto x_{ij}$也是线性泛函；对每个固定的矩阵$A$，$X \mapsto \operatorname{tr}(AX)$也是线性泛函。
:::

请注意，像$p \mapsto p(0)^2$或$X \mapsto \det X$这样的映射在$n \geq 2$时不是泛函：它不满足线性性质。泛函必须尊重和与倍数关系。

## 等高线

一个非零函数在$\mathbb{R}^2$上的形式为$\varphi(x, y) = ax + by$，其中$(a, b) \neq (0, 0)$。对每个数$k$，集合$\varphi = k$是一条直线，且这些直线互相平行。直线$\varphi = 0$是核，直线$\varphi = k$是核的一个陪集（依照第二章的意义）。@fig:dual-opening为整数$k$画出了这些直线。这些直线等间距分布，因为$\varphi(v + w) = \varphi(v) + \varphi(w)$：沿固定向量移动会使$\varphi$增加一个固定值。

所以，平面上的泛函是一叠平行直线，向量是一支箭头；$\varphi(v)$带符号地数出$v$穿过了多少条直线。直线越密，泛函越大。把$\varphi$加倍，它的直线间距就减半。

函数泛函的和也有图像。在@fig:dual-functional-sum中，竖直线是$\varphi(x, y) = x$的等值线，水平线是$\psi(x, y) = y$的等值线。直线$\varphi = i$与直线$\psi = j$的交点给出$\varphi + \psi$的值$i + j$。因此，等值线$\varphi + \psi = k$经过所有与$i + j = k$的交点，它是一张网格的对角线。

::: figure fig:dual-functional-sum {fig=a2-dual-functional-sum width=0.6}
函数泛函$\varphi(x, y) = x$与$\psi(x, y) = y$的和。函数$\varphi + \psi$的等值线是网格交叉点处的对角线。标出的线$\varphi + \psi = 1$经过$(0, 1)$、$(1, 0)$和$(2, -1)$。
:::

## 泛函的核

非零泛函$\varphi$取到某个非零值$\varphi(v) = c$。于是对每个标量$a$都有$\varphi(a c^{-1} v) = a$，所以$\varphi$是$F$上的满射。由第一同构定理（@thm:quo-first-isomorphism），$V / \ker \varphi \cong F$。所以非零泛函的核余维为 1。在$\mathbb{R}^3$中，它是过原点的平面；在$\mathbb{R}^n$中，它是$n - 1$维子空间。@sec:dual-interpolation由此给出了所有余维为 1 的子空间的描述。

::: pitfall pit:dual-not-vectors (泛函不是这个空间中的向量)
在$\mathbb{R}^n$上，泛函$\varphi(x) = a \cdot x$与向量$a$具有相同的分量，因此容易让人觉得它们是同一个东西。其实不是。向量是一个箭头，泛函是一叠等值线。匹配$a \mapsto (x \mapsto a \cdot x)$用的是点积，只要基变换不保持点积，这个匹配就会被破坏。在没有内积的空间中，例如$F[x]$或$\mathbb{F}_5^3$，根本不存在首选的匹配。第八章说明，内积给出一种匹配，而且只有内积才行。
:::

::: check chk:dual-functionals
1. 在$\mathbb{R}^3$上，下列哪些映射是泛函：$x_1 - 2x_3$、$x_1 x_2$、$x_2 + 1$、$0$？
2. 在$\mathbb{R}^2$上，泛函$\varphi$满足$\varphi(1, 0) = 3$和$\varphi(0, 1) = -1$。求$\varphi(2, 5)$以及$\varphi$的核。
3. 将泛函$p \mapsto p(1) + p'(0)$在次数不超过2的多项式空间中，关于基$1, x, x^2$写成一行。
:::
