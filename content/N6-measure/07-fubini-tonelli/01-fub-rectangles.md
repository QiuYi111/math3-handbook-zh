---
title: 矩形与截面
---

本章中$(X, \mathcal{A}, \mu)$和$(Y, \mathcal{B}, \nu)$是测度空间。在$X \times Y$上最简单的集合是矩形$A \times B$，矩形的面积应为$\mu(A) \nu(B)$。

## 乘积 σ-代数

::: definition def:fub-product-sigma (乘积 σ-代数)
**可测矩形**是形如$A \times B$的集合，其中$A \in \mathcal{A}$且$B \in \mathcal{B}$。**乘积 σ-代数**$\mathcal{A} \otimes \mathcal{B}$是$X \times Y$上由可测矩形生成的 σ-代数。
:::

矩形便于处理，@fig:fub-rectangles说明了这一点。两个矩形的交集仍是矩形，
$$ (A \times B) \cap (A' \times B') = (A \cap A') \times (B \cap B') , $$
所以矩形构成 π-系。矩形的补集是两个不相交矩形的并，
$$ (X \times Y) \setminus (A \times B) = \big((X \setminus A) \times Y\big) \cup \big(A \times (Y \setminus B)\big) . $$
所以矩形的有限个不相交并构成代数（@exr:fub-rectangle-algebra）。

::: figure fig:fub-rectangles {fig=n6-fub-rectangles width=0.95}
左：矩形$[0, 2] \times [0, 1.2]$和$[1.2, 3] \times [0.6, 1.8]$。它们的并被分成三个互不相交的矩形，面积$1.44 + 1.44 + 1.2$之和为$4.08 = 2.4 + 2.16 - 0.48$。右：在正方形$X \times Y = [0, 3]^2$中，$A \times B = [1, 2]^2$的补集是$(X \setminus A) \times Y$（一种色调）与$A \times (Y \setminus B)$（另一种色调）的不相交并。
:::

对于直线和平面，乘积 σ-代数就是常见的 σ-代数。

::: proposition prop:fub-borel-plane
$\mathbb{R}^2$的博雷尔集正是$\mathcal{B}(\mathbb{R}) \otimes \mathcal{B}(\mathbb{R})$中的集合。同理，$\mathcal{B}(\mathbb{R}^{j + k}) = \mathcal{B}(\mathbb{R}^j) \otimes \mathcal{B}(\mathbb{R}^k)$。
:::

::: proof
$\mathbb{R}^2$的每个开集都是可数个有理端点的开矩形$(a, b) \times (c, d)$的并。这些矩形是博雷尔集的矩形，所以每个开集、进而每个博雷尔集，都属于乘积 σ-代数。反之，投影$p(x, y) = x$连续，所以当$A$是博雷尔集时，$A \times \mathbb{R} = p^{-1}(A)$是博雷尔集（@prop:mfn-continuous-borel）。同理，$\mathbb{R} \times B$是博雷尔集，从而$A \times B = (A \times \mathbb{R}) \cap (\mathbb{R} \times B)$也是。所以乘积 σ-代数的生成元都是博雷尔集。$\mathbb{R}^{j + k}$的证明相同。
:::

## 截面

用竖直线切割集合，就是固定$x$，保留满足$(x, y) \in E$的点$y$。

::: definition def:fub-section (截面)
设$E \subseteq X \times Y$，$x \in X$，$y \in Y$。集合$E$在$x$处和在$y$处的**截面**是
$$ E_x = \{ y \in Y : (x, y) \in E \}, \qquad E^y = \{ x \in X : (x, y) \in E \} . $$
对于$X \times Y$上的函数$f$，其截面为$f_x(y) = f(x, y)$和$f^y(x) = f(x, y)$。
:::

所以$E_x$是$Y$的子集，$E^y$是$X$的子集，如@fig:fub-sections所示。矩形的截面很简单：当$x \in A$时，$(A \times B)_x$为$B$；当$x \notin A$时为空集。

::: figure fig:fub-sections {fig=n6-fub-sections width=0.95}
左图：两曲线之间的区域$E$。其在$x = 1.6$处的竖直部分$E_x$是一个区间，再次画在$y$轴上。其在$y = 0.8$处的水平部分$E^y$由下曲线的凸起分割为两个区间，并再次画在$x$轴上。右图：矩形$A \times B$，其边界为$A = [0.4, 1] \cup [1.4, 1.9]$和$B = [0.5, 1.3]$。每个竖直部分是$B$或为空，每个水平部分是$A$或为空。
:::

::: proposition prop:fub-sections
若$E \in \mathcal{A} \otimes \mathcal{B}$，则对每一个$x \in X$有$E_x \in \mathcal{B}$，对每一个$y \in Y$有$E^y \in \mathcal{A}$。若$f : X \times Y \to \overline{\mathbb{R}}$是$\mathcal{A} \otimes \mathcal{B}$-可测的，则每一个$f_x$都是$\mathcal{B}$-可测的，每一个$f^y$都是$\mathcal{A}$-可测的。
:::

::: proof
固定 $x$，设 $\mathcal{G}$为所有满足 $E \subseteq X \times Y$且具有 $E_x \in \mathcal{B}$的集合族。它包含每一个矩形。它是一个σ-代数，因为截面与补集以及并集可交换：
$$ \big((X \times Y) \setminus E\big)_x = Y \setminus E_x, \qquad \Big(\bigcup_n E_n\Big)_x = \bigcup_n (E_n)_x . $$
所以$\mathcal{G}$包含$\mathcal{A} \otimes \mathcal{B}$。对于一个函数$\{f_x > t\} = \{f > t\}_x$，它属于$\mathcal{B}$。$E^y$和$f^y$的证明是相同的。
:::

这个证明是常用方法的一个实例：要证明每个σ-代数中的集合都具有某个性质，只需证明具有该性质的集合构成一个σ-代数，并且包含生成元。

::: check chk:fub-rectangles
1. 求三角形$E = \{(x, y) : 0 \le y \le x \le 1\}$的两部分$E_x$和$E^y$。
2. 证明对角线$\{(x, x) : x \in \mathbb{R}\}$在$\mathcal{B}(\mathbb{R}) \otimes \mathcal{B}(\mathbb{R})$中。
3. 设$f(x, y) = \mathbf{1}_{\mathbb{Q}}(x - y)$。$f$在$\mathbb{R}^2$上是否Borel可测？它的截面$f_x$是什么？
:::
