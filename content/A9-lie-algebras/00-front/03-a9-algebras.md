---
title: 本书中的代数
---

本页的代数贯穿全书。每章在陈述定理之前先接触它们，每条定理都在它们上面验证。本页列出每个代数及其维数、括号、中心$Z(L)$、导出代数$[L, L]$、基灵型$\kappa$，以及用到它的章节。Go程序包`examples/A9/algebras`从矩阵重新计算本页的每个数值。@fig:a9-root-systems画出本书最常用的三个秩2根系。

| 代数 | 维数 | $Z(L)$ | $[L, L]$ | $\kappa$ |
| --- | --- | --- | --- | --- |
| $[x, y] = y$ | 2 | 0 | $\langle y \rangle$ | 退化 |
| $\mathfrak{b}_2$ | 3 | 标量 | $\langle E_{12} \rangle$ | 退化 |
| 海森堡 | 3 | $\langle z \rangle$ | $\langle z \rangle$ | 0 |
| $\mathfrak{so}_3$ | 3 | 0 | $\mathfrak{so}_3$ | $-2\, u \cdot v$ |
| $\mathfrak{sl}_2$ | 3 | 0 | $\mathfrak{sl}_2$ | $4 \operatorname{tr}(xy)$ |
| $\mathfrak{gl}_n$ | $n^2$ | 标量 | $\mathfrak{sl}_n$ | $2n \operatorname{tr}(xy) - 2 \operatorname{tr} x \operatorname{tr} y$ |
| $\mathfrak{sl}_3$ | 8 | 0 | $\mathfrak{sl}_3$ | $6 \operatorname{tr}(xy)$ |
| $\mathfrak{so}_4$ | 6 | 0 | $\mathfrak{so}_4$ | $2 \operatorname{tr}(xy)$ |
| $\mathfrak{sp}_4$ | 10 | 0 | $\mathfrak{sp}_4$ | $6 \operatorname{tr}(xy)$ |
| $\mathfrak{so}_5$ | 10 | 0 | $\mathfrak{so}_5$ | $3 \operatorname{tr}(xy)$ |

## 二维代数具有$[x, y] = y$

这个代数以$x, y$为基，只有一个括号$[x, y] = y$。它是矩阵$\begin{pmatrix} a & b \\ 0 & 0 \end{pmatrix}$构成的代数，其中$x = E_{11}$，$y = E_{12}$。它的中心是0，导出代数是由$y$张成的直线。在基$x, y$下，映射$\operatorname{ad} x$的矩阵是$\operatorname{diag}(0, 1)$，所以$\kappa(x, x) = 1$；对任意满足$y$的一对元素，$\kappa$都为零。第1章表明，每个非交换的二维李代数都是这个代数。它是可解的但不是幂零的，第1、3和4章用到它。

## 上三角代数 $\mathfrak{b}_2$

$\mathfrak{b}_2$是上三角$2 \times 2$矩阵构成的代数，基为$E_{11}$、$E_{22}$和$E_{12}$。它的括号为$[E_{11}, E_{12}] = E_{12}$、$[E_{22}, E_{12}] = -E_{12}$和$[E_{11}, E_{22}] = 0$。它的中心是由单位矩阵张成的直线，导出代数是由$E_{12}$张成的直线。它的基灵型为$\kappa(x, y) = (x_{11} - x_{22})(y_{11} - y_{22})$。它是它的中心与由$E_{11}$和$E_{12}$张成的理想的直和，后者就是上一节中的代数。第1、3、4和5章用到它。

## 海森堡代数

海森堡代数$\mathfrak{n}_3$是严格上三角$3 \times 3$矩阵构成的代数。取$x = E_{12}$、$y = E_{23}$和$z = E_{13}$，它唯一的括号是$[x, y] = z$。它的中心和导出代数都是由$z$张成的直线。它是幂零的，基灵型为0。它的导子构成一个维数为6的空间，内导子构成一个维数为2的子空间。第1、3、4和6章用到它。

## 代数 $\mathfrak{so}_3$ 和叉积

$\mathbb{R}^3$配上叉积构成一个李代数，其中$[e_1, e_2] = e_3$、$[e_2, e_3] = e_1$、$[e_3, e_1] = e_2$。把$u$映成$v \mapsto u \times v$的矩阵的映射，使它成为实反对称$3 \times 3$矩阵构成的代数$\mathfrak{so}_3$。它的中心是0，且等于它的导出代数。它的基灵型是$-2$乘以点积，行列式为$-8$，所以是负定的。在$\mathbb{C}$上，这个代数变成$\mathfrak{sl}_2$。第1、4和5章用到它。

## 代数$\mathfrak{sl}_2$

$\mathfrak{sl}_2$是迹为0的$2 \times 2$矩阵构成的代数，基为$e = E_{12}$、$h = E_{11} - E_{22}$和$f = E_{21}$。它的括号为$[h, e] = 2e$、$[h, f] = -2f$和$[e, f] = h$。它的中心是0，它等于它的导出代数；在特征不为2的域上，它是单的。在基$e, h, f$下，$\kappa$的矩阵为$\begin{pmatrix} 0 & 0 & 4 \\ 0 & 8 & 0 \\ 4 & 0 & 0 \end{pmatrix}$，行列式为$-128$，且$\kappa(x, y) = 4 \operatorname{tr}(xy)$。每一章都用到它。

## 代数 $\mathfrak{gl}_n$ 和 $\mathfrak{sl}_n$

$\mathfrak{gl}_n$是所有$n \times n$矩阵构成的代数，维数为$n^2$。它的中心是标量矩阵构成的一维空间，导出代数为$\mathfrak{sl}_n$，维数为$n^2 - 1$。它的基灵型为$2n \operatorname{tr}(xy) - 2 \operatorname{tr} x \operatorname{tr} y$，当$x$为单位矩阵时为零。经典代数$\mathfrak{sl}_n$、$\mathfrak{so}_n$和$\mathfrak{sp}_{2n}$的维数分别为$n^2 - 1$、$n(n - 1)/2$和$n(2n + 1)$。它们的基灵型分别为$2n \operatorname{tr}(xy)$、$(n - 2) \operatorname{tr}(xy)$和$(2n + 2) \operatorname{tr}(xy)$。第1、4、5和6章用到它们。

## 代数 $\mathfrak{sl}_3$

$\mathfrak{sl}_3$的维数为8，中心为0，且它等于自身的导出代数。它的基灵型为$6 \operatorname{tr}(xy)$。在由六个$E_{ij}$（$i \neq j$）以及$E_{11} - E_{22}$和$E_{22} - E_{33}$构成的基下，$\kappa$的矩阵行列式为$-5038848 = -3 \cdot 6^8$。$\mathfrak{sl}_3$的每个导子都是内导子。迹为0的对角矩阵通过六个根$\varepsilon_i - \varepsilon_j$作用于$E_{ij}$，这些根构成根系$A_2$。第1、2、4、5、6、7、9、11和12章使用$\mathfrak{sl}_3$及其模。

::: figure fig:a9-root-systems {fig=a9-front-root-systems width=0.95}
平面中秩为2的根系，按同一尺度画出：(a) $A_2$，(b) $B_2$，(c) $G_2$。简单根$\alpha_1$和$\alpha_2$用彩色画出，其他正根用黑色，负根用灰色。短根的长度为1；在$B_2$中长根的长度为$\sqrt{2}$，在$G_2$中则为$\sqrt{3}$。
:::

## 代数$\mathfrak{so}_4$、$\mathfrak{so}_5$和$\mathfrak{sp}_4$

在$\mathbb{C}$上，维数为6的代数$\mathfrak{so}_4$同构于$\mathfrak{sl}_2 \times \mathfrak{sl}_2$。它的四个根$\pm(\varepsilon_1 - \varepsilon_2)$和$\pm(\varepsilon_1 + \varepsilon_2)$构成两对互相正交的根对，组成根系$A_1 \times A_1$。所以$\mathfrak{so}_4$是半单的，但不是单的。代数$\mathfrak{sp}_4$和$\mathfrak{so}_5$的维数都是$10 = 2 + 8$，各有八个根。$\mathfrak{sp}_4$的根是长根$\pm 2\varepsilon_1$和$\pm 2\varepsilon_2$，以及短根$\pm \varepsilon_1 \pm \varepsilon_2$。$\mathfrak{so}_5$的根是短根$\pm \varepsilon_1$和$\pm \varepsilon_2$，以及长根$\pm \varepsilon_1 \pm \varepsilon_2$。旋转45度并改变尺度，可以把一组根变成另一组。所以类型$B_2$和$C_2$相同；由第9章的同构定理，代数$\mathfrak{sp}_4$和$\mathfrak{so}_5$同构。第1、4、5、6、7、9、11和12章中至少有一章用到这些代数。

## 秩为2的根系：$G_2$和$E_8$

按布尔巴基的编号，$A_2$、$B_2$和$G_2$的嘉当矩阵分别为$\begin{pmatrix} 2 & -1 \\ -1 & 2 \end{pmatrix}$、$\begin{pmatrix} 2 & -2 \\ -1 & 2 \end{pmatrix}$和$\begin{pmatrix} 2 & -1 \\ -3 & 2 \end{pmatrix}$，行列式为3、2和1。这三个根系各有6、8和12个根。它们的韦伊群分别是阶为6、8和12的二面体群。它们的最高根分别为$\alpha_1 + \alpha_2$、$\alpha_1 + 2\alpha_2$和$3\alpha_1 + 2\alpha_2$。

类型为$G_2$的单李代数的嘉当子代数维数为2，有十二个根，所以它的维数为$2 + 12 = 14$。$\mathbb{R}^8$中的根系$E_8$有240个根，类型为$E_8$的单李代数的维数为$8 + 240 = 248$。$E_8$的韦伊群的阶为696729600。第9章用塞尔定理得到这两种代数；第6、7、8、9、11和12章把平面中的$G_2$当作最难的例子。
