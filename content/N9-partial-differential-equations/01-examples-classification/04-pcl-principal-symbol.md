---
title: 更多变量
---

在$n$个变量的情形中，阶为$2$的线性方程是
$$ Lu = \sum_{i,j=1}^{n} a_{ij}(x) u_{x_i x_j} + \sum_{i=1}^{n} b_i(x) u_{x_i} + c(x) u = f(x) , \qquad x \in U \subseteq \mathbb{R}^n . $$ {#eq:pcl-linear-n}
由于$u \in C^2$，导数的次序无关紧要，所以可以把$a_{ij}$换成$\frac12 (a_{ij} + a_{ji})$。从现在起取$a_{ij} = a_{ji}$。时间可以是其中一个变量。

## 主符号

::: definition def:pcl-symbol (主符号)
设$L = \sum_{|\alpha| \le m} a_\alpha(x) D^\alpha$是$U$上一个阶为$m$的线性算子。它的**主符号**是函数
$$ \sigma(x, \xi) = \sum_{|\alpha| = m} a_\alpha(x) \xi^\alpha , \qquad x \in U , \ \xi \in \mathbb{R}^n , \quad \xi^\alpha = \xi_1^{\alpha_1} \cdots \xi_n^{\alpha_n} . $$
:::

::: lean def:pcl-symbol
:::

主符号是把最高阶项中的$\partial_{x_j}$换成数$\xi_j$得到的。有些书用$i \xi_j$，它把$\sigma$乘以$i^m$。当@eq:pcl-linear-n时，主符号是二次型$\sigma(x, \xi) = \sum a_{ij}(x) \xi_i \xi_j$，其对应的矩阵是$M(x) = (a_{ij}(x))$。因为$M(x)$是实对称矩阵，所以它的特征值都是实数。

::: definition def:pcl-types-n ($n$个变量的情形)
设 $n \ge 2$。在点 $x$处，设 $n_+$、$n_-$ 和 $n_0$分别为矩阵 $M(x)$的正、负和零特征值的个数（计入重数）。方程 @eq:pcl-linear-n是

1. 在$x$处为椭圆，当且仅当$n_+ = n$或$n_- = n$成立；
2. 在$x$处为双曲型，若$n_0 = 0$成立，且$n_+$与$n_-$中一个为$1$，另一个为$n - 1$；
3. 在$x$处是抛物型的，如果$n_0 = 1$成立，并且其余$n - 1$个特征值同号。
:::

::: lean def:pcl-types-n
:::

当$n = 2$时，两个特征值的乘积是$\det M = ac - b^2$，所以这个定义与@def:pcl-types一致。当$n \ge 3$时，存在不属于这三种类型中任何一种的方程，例如符号为$(+, +, -, -)$的情形。阶为$m$的任意算子称为在$x$处是椭圆的，如果对所有实的$\xi \ne 0$都有$\sigma(x, \xi) \ne 0$。当$m = 2$且$n \ge 2$时，这又回到了第一部分的情形，因为除了$0$之外没有实零点的二次型必定同号。

::: remark rem:pcl-parabolic (抛物情形下的一阶项)
热方程 $k \Delta u - u_t = 0$ 的特征值为 $k, \dots, k, 0$。在变量 $(x, t)$ 中的方程 $u_{xx} = 0$ 也具有符号 $(+, 0)$。为了排除这种情况，许多书籍额外要求在零特征值方向上出现阶数为 $1$ 的导数。
:::

::: proposition prop:pcl-sylvester (符号的个数与标准形式) {lean="none: Mathlib has no Sylvester law of inertia for real quadratic forms with the numbers of positive and negative eigenvalues"}
1. 变量替换 $y = y(x)$ 属于类 $C^2$，且雅可比矩阵可逆，则不会改变 $n_+$、$n_-$ 和 $n_0$ 在某点的值。
2. 如果$a_{ij}$都是常数，那么存在可逆的线性变量替换，把@eq:pcl-linear-n化为如下形式
$$ v_{y_1 y_1} + \dots + v_{y_p y_p} - v_{y_{p+1} y_{p+1}} - \dots - v_{y_{p+q} y_{p+q}} + \text{terms of order at most } 1 = f , $$
其中$p = n_+$，$q = n_-$。
:::

::: proof
第一部分：如同 1.3 节中那样，链式法则给出新的矩阵$J M J^{\mathsf T}$，其中$J = (\partial y_k / \partial x_i)$。这是同一个二次型在另一组基下的矩阵。由西尔维斯特惯性定律（@thm:form-sylvester）可知，正个数、负个数和零的个数与基无关。在由特征向量构成的正交归一基中，它们分别是$n_+$、$n_-$和$n_0$。

第二部分：由@thm:spectral-real可知，$M = O \Lambda O^{\mathsf T}$成立，其中$O$是正交矩阵，$\Lambda = \operatorname{diag}(\lambda_1, \dots, \lambda_n)$。把特征值排序，正特征值在前，零特征值在后。当$\lambda_k \ne 0$时取$s_k = |\lambda_k|^{-1/2}$，当$\lambda_k = 0$时取$s_k = 1$。取$S = \operatorname{diag}(s_k)$和$y = S O^{\mathsf T} x$时，新的矩阵是$S O^{\mathsf T} M O S = S \Lambda S$，其对角线上的元素是$1$、$-1$和$0$。函数$y$的二阶导数是$0$。
:::

当系数依赖于$x$时，第二部分只能在一点处这样做。当$n \ge 3$时，一般不存在能使方程在一点附近化为标准形式的变量替换。

::: example ex:pcl-three (三个变量的符号)
把$\mathbb{R}^3$中的$u_{xy} + u_{yz} + u_{zx} = 0$乘以$2$。然后
$$ M = \begin{bmatrix} 0 & 1 & 1 \\ 1 & 0 & 1 \\ 1 & 1 & 0 \end{bmatrix} . $$
矩阵$M + I$的所有元素都是$1$，所以它有特征值$3$，对应的特征向量是$(1, 1, 1)$；还有特征值$0$，重数是$2$。所以$M$的特征值是$2, -1, -1$，方程是双曲型的。在以$\frac{1}{\sqrt 3}(1, 1, 1)$为首的正交基坐标$(\tau, y_2, y_3)$下，方程是$2 v_{\tau\tau} - v_{y_2 y_2} - v_{y_3 y_3} = 0$。这是一个波动方程，时间是$\tau$，波速是$1/\sqrt 2$。
:::

## 特征面

设$S = \{ x \in U : \varphi(x) = 0 \}$，其中$\varphi \in C^2(U)$，且在$S$上有$\nabla \varphi \ne 0$。曲面$S$在点$x$处的法向量是$\nu = \nabla \varphi(x) / |\nabla \varphi(x)|$。

::: definition def:pcl-characteristic-surface (特征面)
设 $L$ 是一个阶数为 $m$ 且主符号为 $\sigma$ 的线性算子。若 $\sigma(x, \nabla \varphi(x)) = 0$，则称曲面 $S$ 在点 $x \in S$ 处是 $L$ 的特征曲面。若该性质在 $S$ 的每一点上成立，则称为**特征曲面**；若在任何一点都不成立，则称为非特征曲面。
:::

::: lean def:pcl-characteristic-surface
:::

由于$\sigma(x, s\xi) = s^m \sigma(x, \xi)$，只有法向量的方向有关，与函数$\varphi$无关。

::: example ex:pcl-characteristic-models (模型方程)
椭圆算子按定义没有特征面。对于热算子$\partial_t - k\Delta$，它的符号是$-k |\xi|^2$，其中$\xi$是法向量在空间方向上的部分。它只有在$\xi = 0$时才为$0$，所以特征面是平面$t = \text{const}$的各个部分。对于波动算子$\partial_t^2 - c^2 \Delta$，条件是$\varphi_t^2 = c^2 |\nabla \varphi|^2$。满足$|\omega| = 1$的平面$\omega \cdot x - ct = \text{const}$满足这个条件，去掉尖顶后的锥面$|x - x_0| = \pm c(t - t_0)$也满足这个条件。
:::

$u$在$S$上的柯西数据是$u$及其在$S$上的法向导数$\partial_\nu u = \nabla u \cdot \nu$。这些数据与方程是否能确定$u$在$S$上的二阶导数？

::: proposition prop:pcl-cauchy-data (柯西数据与二阶导数) {lean="none: Mathlib has no Cauchy data on a hypersurface and no computation of second derivatives from them"}
设@eq:pcl-linear-n和$f$的系数在$S$的点$P$附近连续。

1. 设$S$在$P$处不是特征的，又设$u$和$w$是在$P$附近属于$C^2$类的解，它们在$S$上有相同的柯西数据。则它们在$P$处的所有二阶导数都相等。
2. 如果$S$在$P$处是特征的，则存在一个属于$C^2$类的函数$z$，它在$S$上的柯西数据和$(Lz)(P) = 0$都为零，但它在$P$处的二阶导数不全为$0$。所以$P$处的数据和方程不能确定该处的二阶导数。
:::

::: proof
我们给出平面$S = \{ x_n = 0 \}$的证明。@exr:pcl-cauchy-data讨论的是曲面。

第一部分：设$z = u - w$。则$z = 0$和$z_{x_n} = 0$在$S$上成立。沿$S$对这两个函数求导得$0$，因此$z_{x_i} = 0$在$S$上对所有$i$成立。此外，$z_{x_i x_j} = 0$在$S$上对所有数对$(i, j)$成立，除了$(n, n)$。方程$Lz = 0$在$P$处变为$a_{nn}(P) z_{x_n x_n}(P) = 0$。其中$a_{nn}(P) = \sigma(P, e_n) \ne 0$，其中$e_n$是$S$的法向量。所以$z_{x_n x_n}(P) = 0$。

第二部分：设 $z = x_n^2$。则 $z = z_{x_n} = 0$在 $S$上成立，且 $(Lz)(P) = 2 a_{nn}(P) = 2\sigma(P, e_n) = 0$，但 $z_{x_n x_n} = 2$。
:::

在第二部分中，方程是对数据的一个条件。对于$t = 0$上的热方程，数据$u(x, 0) = g(x)$和$u_t(x, 0) = h(x)$必须满足$h = k \Delta g$。对于$t = 0$上的波动方程，两个数据都可以任意给定。

::: check chk:pcl-symbol
1. 找出$\mathbb{R}^3$中$u_{xx} + u_{yy} + 2 u_{zz} + 4 u_{xy} = 0$的类型。
2. 直线$y = 0$是特里科米方程$y u_{xx} + u_{yy} = 0$的特征线吗？
3. $\partial_t^2 + \Delta^2$ 的主符号是什么？哪些平面是特征平面？
:::
