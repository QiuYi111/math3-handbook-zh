---
title: 练习
---

::: exercise exr:sym-diagonalize-two {level=1}
求每矩阵的谱分解$A = Q\Lambda Q^{\mathsf T}$，并通过乘法验证。

1. $\begin{bmatrix} 1 & 2 \\ 2 & 1 \end{bmatrix}$
2. $\begin{bmatrix} 4 & -2 \\ -2 & 1 \end{bmatrix}$
:::

::: exercise exr:sym-diagonalize-three {level=1}
求$A = \begin{bmatrix} 1 & 0 & 1 \\ 0 & 1 & 0 \\ 1 & 0 & 1 \end{bmatrix}$的特征值及其一组正交归一的特征向量。将$A$表示为谱和@eq:spectral-sum。
:::

::: exercise exr:sym-classify-forms {level=1}
判断每一个二次型是正定、正半定、负定还是不定。

1. $2x^2 + 2xy + y^2$
2. $x^2 - 6xy + y^2$
3. $4x^2 + 4xy + y^2$
4. $-x^2 + 2xy - 3y^2$
:::

::: exercise exr:sym-real-condition {level=1}
设$A = \begin{bmatrix} 1 & a \\ b & 1 \end{bmatrix}$，其中$a$和$b$均为实数。

1. 当$a$、$b$取何值时，$A$的特征值为实数？
2. 当$a$、$b$取何值时，$A$有两个正交的特征向量？
:::

::: exercise exr:sym-five-tests {level=2}
设 $A = \begin{bmatrix} 1 & 1 & 1 \\ 1 & 2 & 2 \\ 1 & 2 & 3 \end{bmatrix}$。通过@thm:positive-definite-tests中的测试4和测试5证明$A$是正定矩阵。然后找出一个矩阵$R$，满足$A = R^{\mathsf T}R$，将能量$\mathbf{x}^{\mathsf T}A\mathbf{x}$表示为三个平方的和，并在不计算的情况下求出特征值的乘积和和。
:::

::: exercise exr:sym-conic {level=2}
求主轴，并命名每条曲线。给出椭圆的半轴长度以及双曲线的渐近线。

1. $3x^2 + 2xy + 3y^2 = 8$
2. $2x^2 - 4xy - y^2 = 6$
:::

::: exercise exr:sym-cholesky-hand {level=2}
1. 用@alg:cholesky求$A = \begin{bmatrix} 1 & 2 & 3 \\ 2 & 8 & 10 \\ 3 & 10 & 22 \end{bmatrix}$的Cholesky分解。
2. 用它求解$A\mathbf{x} = (4, 12, 25)$。
3. 对$\begin{bmatrix} 1 & 1 & 1 \\ 1 & 1 & 2 \\ 1 & 2 & 3 \end{bmatrix}$运行该算法，说明它在哪一步停止。再找这个矩阵的一个向量，使其能量为负。
:::

::: exercise exr:sym-spectral-powers {level=2}
设$A = \begin{bmatrix} 5 & 2 \\ 2 & 2 \end{bmatrix}$，为@ex:sym-ellipse的矩阵。

1. 用投影$P_k = \mathbf{q}_k\mathbf{q}_k^{\mathsf T}$（一个$2 \times 2$矩阵）写出$A = 6P_1 + P_2$。
2. 给出$A^m$的公式，并从谱和中求出$A^{-1}$。
3. 求具有正特征值且满足$B^2 = A$的对称矩阵$B$。
:::

::: exercise exr:sym-skew {level=2}
设$A$为一个实反对称矩阵，$A^{\mathsf T} = -A$。

1. 证明对任意实向量$\mathbf{x}$，都有$\mathbf{x}^{\mathsf T}A\mathbf{x} = 0$。
2. 将@thm:symmetric-real-eigenvalues的证明加以修改，以证明$A$的每一个特征值都具有形式$bi$，且$b$为实数。
3. 用$\begin{bmatrix} 0 & -1 \\ 1 & 0 \end{bmatrix}$检验第2部分。
:::

::: exercise exr:sym-rayleigh-bounds {level=2}
设$K$是@ex:sym-second-difference的矩阵。计算在$\mathbf{x} = (1, -1, 1)$和$\mathbf{x} = (1, 1.4, 1)$处的瑞利商。这两个数说明了$K$的特征值的什么信息？与真实特征值比较，并说明第二个估计值为什么这么接近。
:::

::: exercise exr:sym-hessian {level=2}
若$f$在原点处的一阶导数为零，则在原点附近有$f(\mathbf{x}) \approx f(\mathbf{0}) + \tfrac12 \mathbf{x}^{\mathsf T}H\mathbf{x}$，其中$H$是函数在原点处的二阶导数组成的对称矩阵。下列各函数在$(0, 0)$处的一阶导数均为零。用$H$判断$(0, 0)$是局部极小值、局部极大值还是鞍点。

1. $f(x, y) = x^2 + 3xy + y^2$
2. $g(x, y) = x^2 + xy + y^2 + x^4$
3. $h(x, y) = -x^2 + xy - y^2$
:::

::: exercise exr:sym-jacobi-rotation {level=2}
设$A = \begin{bmatrix} 4 & 1 & 0 \\ 1 & 3 & 1 \\ 0 & 1 & 2 \end{bmatrix}$。

1. 求使元素$(1, 2)$变为零的旋转中@eq:jacobi-angle的$\tau$、$t$、$c$和$s$。
2. 计算$J^{\mathsf T}AJ$，精确到小数点后三位，并验证$\operatorname{off}(A)^2$从 4 降到了 2。
3. 旋转前，$(1, 3)$的值为零。旋转后它的值是多少？为什么发生了变化？
:::

::: exercise exr:sym-cholesky-tridiagonal {level=2 compute=true}
设$K_n$为$n \times n$二阶差分矩阵，对角线元素为 2，其相邻元素为$-1$。

1. 证明它的Cholesky分解只有两条非零对角线，元素分别为$l_{kk} = \sqrt{(k + 1)/k}$和$l_{k+1,k} = -\sqrt{k/(k + 1)}$。用到@eq:pivot-minors和$\det K_k = k + 1$。
2. 为包`chol`写一个 Go 测试：对$K_{100}$做分解，并检查这些元素和零元素。
:::

::: exercise exr:sym-ata {level=3 lean=true}
设$A$为一个$m \times n$实矩阵。

1. 证明$A^{\mathsf T}A$是半正定的。
2. 证明$A^{\mathsf T}A$是正定的，当且仅当$A$的列向量线性无关。
3. $AA^{\mathsf T}$何时为正定矩阵？当$m \neq n$成立时，$A^{\mathsf T}A$和$AA^{\mathsf T}$都能是正定矩阵吗？
:::

::: exercise exr:sym-sum-pd {level=3 lean=true}
设$A$和$B$为正定的$n \times n$矩阵。

1. 证明$A + B$是正定的。
2. 证明$A^{-1}$是正定的。
3. 设 $C$为 $n \times k$。证明 $C^{\mathsf T}AC$正定当且仅当 $C$的列向量线性无关。
4. $AB$是否正定？试算$A = \begin{bmatrix} 1 & 0 \\ 0 & 4 \end{bmatrix}$和$B = \begin{bmatrix} 2 & 1 \\ 1 & 1 \end{bmatrix}$。
:::

::: exercise exr:sym-square-root {level=3}
设$A$为半正定矩阵。证明恰有一个半正定矩阵$B$满足$B^2 = A$。
:::

::: exercise exr:sym-courant-fischer {level=4 source=hornjohnson2013}
设$A$为对称矩阵，特征值为$\lambda_1 \ge \dots \ge \lambda_n$，特征向量为正交归一的$\mathbf{q}_1, \dots, \mathbf{q}_n$。证明 Courant-Fischer 极小极大原理：
$$ \lambda_k = \max_{\dim V = k} \; \min_{\mathbf{x} \in V, \, \mathbf{x} \neq \mathbf{0}} R(\mathbf{x}) , $$
其中$V$取遍$\mathbb{R}^n$中所有$k$维子空间。当$k = 1$时，它就是@thm:rayleigh。用它证明：当$E$为对称矩阵时，$A + E$的特征值与$A$的特征值之差不超过$E$的最大$|\lambda|$。
:::

::: exercise exr:sym-sylvester-semidefinite {level=4 source=hornjohnson2013}
$A$的一个主[子式]{.idx}，是对行、列指标都取为$i_1 < \dots < i_k$的子矩阵的行列式，其中指标可以任意选取。

1. 证明一个正半定矩阵的所有主子式至少为 0。
2. 找出一个$3 \times 3$对称矩阵，它所有前主（顺序主子式）都至少为 0，但它不是半正定的。
3. 证明第 1 部分的逆命题。利用$\det(tI + A) = t^n + E_1t^{n-1} + \dots + E_n$，其中$E_k$是所有$k$阶主子式之和。
:::

## 谈谈它

- 向同伴解释：为什么对称矩阵在点积中可以从一边移到另一边，以及这一条规则如何推出@thm:symmetric-real-eigenvalues的两部分。然后试着找一个不对称、却仍有正交特征向量的矩阵。
- 和朋友一起，对几个点$(a, c)$画出曲线$ax^2 + 2xy + cy^2 = 1$，即@fig:conic-classification的图形。一人选点，另一人先猜曲线再计算。
- 讨论：@thm:positive-definite-tests的五个检验中，对$2 \times 2$矩阵、手算$10 \times 10$矩阵、以及用计算机算 1000 阶矩阵，各用哪个？
- 一个小项目：对阶数为 200、400 和 800 的相同正定矩阵，测量 Go 函数`Cholesky`和第三章中消去法的运行时间，并比较运行时间之比与运算次数之比。
