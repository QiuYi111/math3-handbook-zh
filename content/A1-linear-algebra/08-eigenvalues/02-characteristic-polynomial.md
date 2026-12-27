---
title: 特征多项式
---

在@ex:eig-test中，我们检验了一个数$\lambda$：看$(A - \lambda I)\mathbf{v} = \mathbf{0}$是否有非零解。第 7 章把这个检验变成一 个方程。方阵有非零零空间，当且仅当它不可逆；由@thm:det-invertible，这也当且仅当它的行列式为 0。所以我们要找使行列式为 0 的数$\lambda$。对$A = \begin{bmatrix} 4 & 1 \\ 2 & 3 \end{bmatrix}$，
$$ \det(\lambda I - A) = \begin{vmatrix} \lambda - 4 & -1 \\ -2 & \lambda - 3 \end{vmatrix} = (\lambda - 4)(\lambda - 3) - 2 = \lambda^2 - 7\lambda + 10 . $$
这是一个关于$\lambda$的多项式，它可以因式分解为$(\lambda - 5)(\lambda - 2)$。它的根是5和2，这两个就是我们通过尝试找到的特征值，现在我们知道没有其他特征值了。

## 多项式

::: definition def:characteristic-polynomial (特征多项式)
设$A$为一个$n \times n$矩阵。$A$的**特征多项式**是
$$ p_A(\lambda) = \det(\lambda I - A) . $$ {#eq:eig-charpoly}
方程 $p_A(\lambda) = 0$是 $A$的特征方程。
:::

许多书改用$\det(A - \lambda I)$。两者相差一个因子$(-1)^n$，因为对于一个$n \times n$矩阵$M$，有$A - \lambda I = -(\lambda I - A)$和$\det(-M) = (-1)^n \det M$。所以它们的根相同。我们选用$\det(\lambda I - A)$，因为它的首项系数是1，如下一命题所示，而且Lean和Mathlib也采用它。

::: theorem thm:eigenvalue-root (特征值是根。)
设$A$为一个$n \times n$矩阵，$\lambda$是一个数。则$\lambda$是$A$的特征值，当且仅当$p_A(\lambda) = 0$。
:::

::: proof
由@def:eigenvalue可知，$\lambda$是特征值当且仅当存在一个$\mathbf{v} \neq \mathbf{0}$满足$A\mathbf{v} = \lambda\mathbf{v}$，即满足$(\lambda I - A)\mathbf{v} = \mathbf{0}$。由@thm:invertible-elementary可知，这样的$\mathbf{v}$存在当且仅当$\lambda I - A$不可逆。由@thm:det-invertible可知，这成立当且仅当$\det(\lambda I - A) = 0$。
:::

::: lean thm:eigenvalue-root
:::

求特征值的过程就是求一个多项式的根。其最简单的系数是一个你在@exr:trace-ab和第六章中遇到的数。

::: definition def:trace (迹)
**迹**是$n \times n$矩阵$A$对角线元素的和。
$$ \operatorname{tr} A = a_{11} + a_{22} + \dots + a_{nn} . $$
:::

$\begin{bmatrix} 4 & 1 \\ 2 & 3 \end{bmatrix}$的迹是 7，行列式是 10。它们就是$\lambda^2 - 7\lambda + 10$中的数。下一个命题说明这不是偶然，还说明了每个$n$的其他系数是什么。$A$的一个$k$阶[主子式]{.idx}，是$k \times k$矩阵$A_T$的行列式，这个矩阵保留编号在指标集$T$（含$k$个指标）中的行和列。对$3 \times 3$矩阵，2 阶主子式就是第 7 章中的子式$M_{11}$、$M_{22}$和$M_{33}$；1 阶主子式就是对角元。

::: proposition prop:eig-charpoly-coefficients (系数)
设$A$为一个$n \times n$矩阵。则
$$ p_A(\lambda) = \lambda^n - s_1 \lambda^{n-1} + s_2 \lambda^{n-2} - \dots + (-1)^n s_n , $$
其中$s_k$是$A$的所有阶为$k$的主子式之和。特别地，$p_A$的次数为$n$，首项系数为1，$\lambda^{n-1}$的系数为$-\operatorname{tr} A$，常数项为$p_A(0) = (-1)^n \det A$。
:::

::: proof
这个证明需要一些努力。初次阅读时，你可以手动验证$n = 2$和$n = 3$的情况，稍后再回来继续研究。

第$j$列的$\lambda I - A$是$\lambda\mathbf{e}_j - \mathbf{a}_j$，其中$\mathbf{a}_j$是第$j$列的$A$。行列式对每一列都是线性的，依据第7章规则及@prop:det-transpose。将每列$n$拆分为两部分。这把$\det(\lambda I - A)$表示为$2^n$个行列式的和，每个对应一组$S$列，我们取其中的$\lambda\mathbf{e}_j$部分：
$$ \det(\lambda I - A) = \sum_{S} \lambda^{|S|} \det M_S , $$
其中，$M_S$在$S$中有$j$对应的列$\mathbf{e}_j$，在$j$不在$S$时有列$-\mathbf{a}_j$。沿一列$\mathbf{e}_j$按余子式展开$\det M_S$（@prop:cofactor-expansion），该列在$S$处有元素$j$。这一列只有一个非零元素：位于第$j$行、值为1，符号为$(-1)^{j+j} = 1$。因此，$\det M_S$等于$M_S$去掉第$j$行和第$j$列后的子矩阵的行列式。在这个较小的矩阵中，其他列$\mathbf{e}_i$（对应$i$在$S$中）的1仍在主对角线上。对$S$的每个元素重复这一步。剩下的是只保留行和列都属于指标集合$T$（即不在$S$中的指标）的矩阵$-A$，所以$\det M_S = \det(-A_T) = (-1)^{|T|} \det A_T$。当$T$为空时，$S$包含全部$n$列，$M_S = I$，且$\det M_S = 1$。按$k = |T|$把各项分组，于是$|S| = n - k$：
$$ \det(\lambda I - A) = \sum_{k=0}^{n} (-1)^k \Big( \sum_{|T| = k} \det A_T \Big) \lambda^{n-k} , $$
这就是公式。对于$k = 1$，一阶主子式是对角线元素，它们的和是$\operatorname{tr} A$。对于$k = n$，唯一的集合是$T = \{1, \dots, n\}$，其值为$\det A_T = \det A$。
:::

次数为$n$的多项式最多有$n$个根。结合@thm:eigenvalue-root，可得第一个计数结果。

::: corollary cor:eig-at-most-n (至多 $n$ 个特征值)
一个$n \times n$矩阵最多有$n$个不同的特征值。
:::

对于小矩阵，该命题给出一个包含少数余子式而无需展开的多项式$\det(\lambda I - A)$：
$$ \begin{aligned} n = 2: &\quad p_A(\lambda) = \lambda^2 - (\operatorname{tr} A)\lambda + \det A , \\ n = 3: &\quad p_A(\lambda) = \lambda^3 - (\operatorname{tr} A)\lambda^2 + (M_{11} + M_{22} + M_{33})\lambda - \det A . \end{aligned} $$ {#eq:eig-charpoly-small}

::: algorithm alg:charpoly-small (小矩阵的特征多项式)
1. 计算 $t = \operatorname{tr} A$ 和 $d = \det A$
2. 如果$n = 2$，返回系数$1, -t, d$
3. 若$n = 3$，计算$m = M_{11} + M_{22} + M_{33}$并返回$1, -t, m, -d$
:::

在Go中，对于一个$3 \times 3$矩阵：

```go file=examples/A1/eigen/charpoly.go region=three
t := a[0][0] + a[1][1] + a[2][2]         // the trace
m := a[1][1]*a[2][2] - a[1][2]*a[2][1] + // M11
    a[0][0]*a[2][2] - a[0][2]*a[2][0] + // M22
    a[0][0]*a[1][1] - a[0][1]*a[1][0] // M33
d := a[0][0]*(a[1][1]*a[2][2]-a[1][2]*a[2][1]) -
    a[0][1]*(a[1][0]*a[2][2]-a[1][2]*a[2][0]) +
    a[0][2]*(a[1][0]*a[2][1]-a[1][1]*a[2][0]) // det A along row 1
return [4]float64{1, -t, m, -d}
```

::: example ex:eig-three-by-three (一个$3 \times 3$矩阵)
设 $B = \begin{bmatrix} 2 & 1 & 0 \\ 1 & 3 & 1 \\ 0 & 1 & 2 \end{bmatrix}$。其迹为 7。余子式为 $M_{11} = 3 \cdot 2 - 1 \cdot 1 = 5$、$M_{22} = 2 \cdot 2 - 0 \cdot 0 = 4$ 和 $M_{33} = 2 \cdot 3 - 1 \cdot 1 = 5$，其和为 14。沿第一行，$\det B = 2 \cdot 5 - 1 \cdot 2 + 0 = 8$。所以
$$ p_B(\lambda) = \lambda^3 - 7\lambda^2 + 14\lambda - 8 . $$
一个整数根能整除常数项 8。尝试 $\lambda = 1$: $1 - 7 + 14 - 8 = 0$。除以 $\lambda - 1$ 得到 $\lambda^2 - 6\lambda + 8 = (\lambda - 2)(\lambda - 4)$。特征值为 1、2 和 4。@fig:charpoly-graph 显示了 $p_B$ 的图像及其与坐标轴的三个交点。作为验证，$1 + 2 + 4 = 7 = \operatorname{tr} B$ 和 $1 \cdot 2 \cdot 4 = 8 = \det B$。
:::

::: figure fig:charpoly-graph {fig=a1-charpoly-graph width=0.7}
@ex:eig-three-by-three中矩阵$B$的$p_B(\lambda) = \lambda^3 - 7\lambda^2 + 14\lambda - 8$的图像。它在特征值1、2和4处与横轴相交，并在$p_B(0) = -\det B = -8$处与纵轴相交。
:::

例题末尾的检验是一个普遍事实，@thm:trace-det-eigenvalues证明了对每一个$n$都成立：特征值的和等于迹，乘积等于行列式。对于$n = 2$你现在可以看清楚了。如果$p_A(\lambda) = (\lambda - \lambda_1)(\lambda - \lambda_2) = \lambda^2 - (\lambda_1 + \lambda_2)\lambda + \lambda_1\lambda_2$，则与@eq:eig-charpoly-small比较可得$\lambda_1 + \lambda_2 = \operatorname{tr} A$和$\lambda_1\lambda_2 = \det A$。

## 三角矩阵

::: proposition prop:eig-triangular (三角矩阵的特征值)
上三角或下三角矩阵的特征值是其对角线上的元素。
:::

::: proof
若$A$是三角矩阵，则$\lambda I - A$也是三角矩阵，其对角线元素为$\lambda - a_{ii}$。由@prop:triangular-det，$p_A(\lambda) = (\lambda - a_{11})(\lambda - a_{22}) \cdots (\lambda - a_{nn})$，其根为$a_{11}, \dots, a_{nn}$。应用@thm:eigenvalue-root。
:::

这就是为什么@pit:eig-row-operations很重要。消元使$A$变为上三角矩阵，其对角线容易读取，但该对角线是另一个具有不同特征值的矩阵的对角线。

## 一个$2 \times 2$矩阵的迹和行列式

对于$n = 2$，二次公式从$t = \operatorname{tr} A$和$d = \det A$求出特征值，无需其他项：
$$ \lambda = \frac{t \pm \sqrt{t^2 - 4d}}{2} . $$ {#eq:eig-quadratic}
$t^2 - 4d$的符号将$2 \times 2$矩阵分为三类。若$t^2 > 4d$，则有两个不同的实特征值。若$t^2 = 4d$，则有一个实特征值$t/2$，为二重根。若$t^2 < 4d$，则无实特征值，且@sec:complex-eigenvalues可求得两个复特征值。@fig:trace-det-plane将每个矩阵表示为平面上的点$(t, d)$，其中抛物线$d = t^2/4$分隔了这三类。

::: figure fig:trace-det-plane {fig=a1-trace-det-plane width=0.75}
迹-行列式平面。一个$2 \times 2$矩阵对应点$(\operatorname{tr} A, \det A)$。在抛物线$d = t^2/4$的下方，特征值是互不相同的实数；在抛物线上，它们相等；在抛物线上方，它们是复数。图中的点分别是本章的矩阵$A$，坐标为$(7, 10)$；投影$P$，坐标为$(1, 0)$；反射$R$，坐标为$(0, -1)$；剪切$S$，坐标为$(2, 1)$，在抛物线上；以及旋转$Q$，坐标为$(0, 1)$。
:::

## 多项式相同的矩阵

第六章称$A$和$P^{-1}AP$为可逆$P$的相似矩阵（@def:similar），并说明它们是同一线性映射在两个基下的矩阵表示。因此，它们应具有相同的特征值，因为特征向量是映射本身的性质，而非基的性质。特征多项式证实了这一点，并推广了@prop:similar-trace。

::: proposition prop:similar-charpoly (一个关于$A$和$P^{-1}AP$的多项式)
设$A$为一个$n \times n$矩阵，$P$为可逆的$n \times n$矩阵。则$P^{-1}AP$与$A$具有相同的特征多项式。因此它们具有相同的特征值、相同的迹和相同的行列式。
:::

::: proof
由于 $P^{-1}(\lambda I)P = \lambda I$，我们有 $\lambda I - P^{-1}AP = P^{-1}(\lambda I - A)P$。根据乘积法则 @thm:det-product，
$$ \det(\lambda I - P^{-1}AP) = \det P^{-1} \det(\lambda I - A) \det P = \det(\lambda I - A) , $$
因为 $\det P^{-1} \det P = \det I = 1$。特征值是根（@thm:eigenvalue-root），迹和行列式是系数（@prop:eig-charpoly-coefficients）。
:::

逆命题不成立，例子见@pit:similar-invariants。恒等矩阵$I$和剪切矩阵$S$的特征多项式都是$(\lambda - 1)^2$，但对每个$P^{-1}IP = I$都有$P$，所以没有基变换能把$I$变成$S$。

::: remark rem:eig-no-formula (程序如何求解特征值)
当$n \le 4$时，多项式的根有求根公式；当$n \ge 5$时，一般没有。问题在更早的一步就出现了。多项式的一个系数稍有变化，根就可能移动很远，所以一个程序如果先算出$p_A$，再求它的根，就会损失精度。程序通过直接在矩阵上迭代来求特征值，比如@sec:power-method提出的幂法，以及第10章将要讲到的@trefethenbau1997，第25讲介绍的QR算法。特征多项式是用来做证明和手算小矩阵的工具。
:::

::: pitfall pit:eig-lambda-diagonal
在$\lambda I - A$中，数字$\lambda$只出现在对角线上。对每个元素都加上$\det A - \lambda$或减去$\lambda$，会得到错误的多项式。对于$\begin{bmatrix} 4 & 1 \\ 2 & 3 \end{bmatrix}$，正确的矩阵是$\begin{bmatrix} \lambda - 4 & -1 \\ -2 & \lambda - 3 \end{bmatrix}$。
:::

::: pitfall pit:eig-sum-product
$A + B$的特征值不是$A$和$B$的特征值之和，也不是$AB$的特征值之积。$\begin{bmatrix} 0 & 1 \\ 0 & 0 \end{bmatrix}$和$\begin{bmatrix} 0 & 0 \\ 1 & 0 \end{bmatrix}$的特征值均为0，但它们的和具有特征值1和$-1$。它们的乘积$\begin{bmatrix} 1 & 0 \\ 0 & 0 \end{bmatrix}$的特征值为1和0，而第一个矩阵的每一个特征值与第二个矩阵的每一个特征值的乘积均为0。
:::

::: check chk:eig-charpoly
1. 求$\begin{bmatrix} 1 & 2 \\ 3 & 2 \end{bmatrix}$的特征多项式及其特征值。
2. 一个$3 \times 3$矩阵的特征值是1、1和3。求它的迹和行列式。
3. 不进行计算，求$\begin{bmatrix} 2 & 7 & 1 \\ 0 & -1 & 4 \\ 0 & 0 & 5 \end{bmatrix}$的特征值。
:::
