---
title: 答案与解法
---

## 自我检测

::: answer chk:volume
1. 把$2 \cdot 3 - 5 \cdot 1 = 1$代入$(2, 5)$和$(1, 3)$；再试$1 \cdot 5 - 3 \cdot 2 = -1$，顺序不同。
2. 由$\mathbf{u} = (a, b)$，有$D(\mathbf{u}, 3\mathbf{u}) = a \cdot 3b - b \cdot 3a = 0$。这个平行四边形是扁的：它是一条在$\mathbf{u}$所在直线上的线段。
3. $(0, 2, 0) \times (1, 1, 3) = (6, 0, -2)$，且三重积是 $(1, 0, 0) \cdot (6, 0, -2) = 6$。体积为 6。
:::

::: answer chk:three-rules
1. 行是 $3\mathbf{e}_2$ 和 $2\mathbf{e}_1$。根据规则1，行列式是 $6\, D(\mathbf{e}_2, \mathbf{e}_1)$，且 $D(\mathbf{e}_2, \mathbf{e}_1) = -D(\mathbf{e}_1, \mathbf{e}_2) = -1$。因此它是 $-6$，与 $ad - bc = 0 - 6$ 一致。
2. $\det(2A) = 2^3 \cdot 5 = 40$，$\det(-A) = (-1)^3 \cdot 5 = -5$，两式相减得到$-5$。
3. 用第3行减去第1行，再减去第2行。这不会改变行列式，并且使第3行变成零行。所以$\det A = 0$。
:::

::: answer chk:det-elimination
1. $R_2 \to R_2 - 2R_1$和$R_3 \to R_3 - R_1$得出$(0, 1, 1)$和$(0, 2, 6)$，而$R_3 \to R_3 - 2R_2$得出$(0, 0, 4)$。行列式是$1 \cdot 1 \cdot 4 = 4$。
2. $(-1)^2 \cdot 3 \cdot (-1) \cdot 2 = -6$.
3. 由@prop:triangular-det可知，行列式是对角线元素的乘积，其中一个因子为0。在图中，以这些行为边的平行六面体是扁平的。
:::

::: answer chk:permutations
1. 逆序是$2 > 1$、$4 > 1$和$4 > 3$。共有三个，所以符号是$-1$。
2. 排列$3, 1, 2$有两个逆序：$3 > 1$和$3 > 2$。这一项是$+a_{13}a_{21}a_{32}$。
3. $1 \cdot 1 \cdot 1 + 0 \cdot 0 \cdot 0 + 2 \cdot 3 \cdot 2 - 1 \cdot 0 \cdot 2 - 0 \cdot 3 \cdot 1 - 2 \cdot 1 \cdot 0 = 13$.
:::

::: answer chk:cofactors
1. $M_{23} = \begin{vmatrix} 1 & 2 \\ 7 & 8 \end{vmatrix} = -6$，并且$C_{23} = (-1)^5 (-6) = 6$。
2. 沿第1行展开：$5 \cdot \begin{vmatrix} 2 & 3 \\ 0 & 1 \end{vmatrix} = 10$。
3. $C_{11} = d$ 和 $C_{12} = -c$，所以 $aC_{11} + bC_{12} = ad - bc$。
:::

::: answer chk:product-rule
1. $\det(AB) = -6$，$\det(A^{-1}B) = -\tfrac23$，$\det(A^{\mathsf T}B^2) = 3 \cdot 4 = 12$，和$\det(2A) = 2^4 \cdot 3 = 48$。
2. $\det(A^{\mathsf T}A) = \det A^{\mathsf T} \det A = (\det A)^2 \ge 0$.
3. 不对。这会得到$(\det A)^2 = \det(-I) = (-1)^3 = -1$，而没有实数满足这个等式。
:::

::: answer chk:cramer
1. $\det A = 1$，$\operatorname{adj} A = \begin{bmatrix} 1 & -3 \\ -1 & 4 \end{bmatrix}$，和$A^{-1} = \operatorname{adj} A$。
2. $\det A = -1 - 6 = -7$，$x = \begin{vmatrix} 4 & 2 \\ 5 & -1 \end{vmatrix} / (-7) = 2$和$y = \begin{vmatrix} 1 & 4 \\ 3 & 5 \end{vmatrix} / (-7) = 1$。
3. $\det A \det(\operatorname{adj} A) = \det(2I) = 2^3$，所以 $\det(\operatorname{adj} A) = 4$。
:::

::: answer chk:volume-scaling
1. 面积是$|-3| \cdot 2 = 6$。符号为负，所以$A$会反转方向。
2. 椭圆是单位圆在$\begin{bmatrix} 2 & 0 \\ 0 & 3 \end{bmatrix}$作用下的像，所以它的面积是$6\pi$。
3. 以这些向量为行的矩阵是$P_{23}$，其行列式为$-1$。这个向量组不构成右手系。
:::

## 练习

::: solution exr:det-two-by-two
1. $6 - 5 = 1$.
2. $36 - 36 = 0$.
3. $\cos^2 t + \sin^2 t = 1$.
4. $akb - bka = 0$.

第一个和第三个矩阵可逆。第三个矩阵使平面旋转角度$t$。旋转保持面积和边的顺序，所以行列式是$+1$。
:::

::: solution exr:det-three-by-three
由@eq:det-three，得$\det A = 1 + 0 + 0 - 8 - 6 - 0 = -13$。通过消元法，$R_2 \to R_2 - 3R_1$得到$(0, -5, 4)$，$R_3 \to R_3 + \tfrac25 R_2$得到$(0, 0, \tfrac{13}{5})$。主元的乘积为$1 \cdot (-5) \cdot \tfrac{13}{5} = -13$。

由@eq:det-three，得$\det B = 6 + 0 + 1 - 4 - 0 - 3 = 0$。用消元法，$R_2 \to R_2 - \tfrac12 R_1$和$R_3 \to R_3 - \tfrac12 R_1$分别得到$(0, 3, \tfrac32)$和$(0, 1, \tfrac12)$，而$R_3 \to R_3 - \tfrac13 R_2$得到零行。倒推回去，得$\mathbf{r}_3 - \tfrac12\mathbf{r}_1 - \tfrac13(\mathbf{r}_2 - \tfrac12\mathbf{r}_1) = \mathbf{0}$，即$\mathbf{r}_1 + \mathbf{r}_2 - 3\mathbf{r}_3 = \mathbf{0}$。验证：$(2 + 1 - 3, 0 + 3 - 3, 1 + 2 - 3) = (0, 0, 0)$。
:::

::: solution exr:triangle-area
1. $\tfrac12 |4 \cdot 3 - 1 \cdot 1| = \tfrac{11}{2}$.
2. 由$(1, 2)$出发的两条边是$(2, 3)$和$(4, 6)$，计算得$2 \cdot 6 - 3 \cdot 4 = 0$。面积为0：三个点共线。
3. 以$(1, 0, 0)$、$(0, 2, 0)$、$(1, 1, 3)$为边的平行六面体体积为6（@chk:volume），四面体的体积是它的六分之一：体积为1。
:::

::: solution exr:row-operations-effect
1. 一次交换：$-4$。
2. 规则1：$3 \cdot 4 = 12$
3. 把一行的倍数加到另一行：$4$。
4. 因子 2 得到 $2\det(\mathbf{r}_3, \mathbf{r}_1, \mathbf{r}_2)$。两次交换使 $\mathbf{r}_3, \mathbf{r}_1, \mathbf{r}_2$ 变为 $\mathbf{r}_1, \mathbf{r}_2, \mathbf{r}_3$，符号不变，答案是 $8$。
:::

::: solution exr:det-from-pivots
1. 用第2、3、4行分别减去第1行，再用第3、4行分别减去第2行，最后用第4行减去第3行。结果是上三角矩阵，主元为$1, 1, 1, 1$，且没有交换行。行列式为1。
2. 交换第1行和第2行。然后$R_3 \to R_3 - 2R_1$得到$(0, -1, -1)$，$R_3 \to R_3 + R_2$得到$(0, 0, 1)$。主元是$3, 1, 1$，经过一次交换，所以行列式是$-3$。
:::

::: solution exr:singular-parameter
沿第1行展开得$1 \cdot (1 - t^2) - t \cdot (t - 0) = 1 - 2t^2$。当且仅当$t = \tfrac{1}{\sqrt 2}$或$t = -\tfrac{1}{\sqrt 2}$时，矩阵奇异。
:::

::: solution exr:block-triangular
由@prop:block-product，乘积$\begin{bmatrix} I & 0 \\ 0 & D \end{bmatrix} \begin{bmatrix} A & B \\ 0 & I \end{bmatrix}$等于$\begin{bmatrix} A & B \\ 0 & D \end{bmatrix}$。把$\begin{bmatrix} I & 0 \\ 0 & D \end{bmatrix}$的行列式看作$D$的行的函数，它满足大小为$q$的行列式的三条规则：对$D$的每一行都是线性的；$D$的两行相等时，大矩阵的两行也相等；$D = I$得到$I$。由@thm:det-unique可知，它等于$\det D$。在$\begin{bmatrix} A & B \\ 0 & I \end{bmatrix}$中，用前$p$行分别减去$q$行的若干倍，把$B$消去。这不会改变行列式，剩下的矩阵是$\begin{bmatrix} A & 0 \\ 0 & I \end{bmatrix}$；用相同的论证考察$A$的行，可知它的行列式是$\det A$。由乘积法则，得$\det D \det A$。
:::

::: solution exr:tridiagonal
1. $K_n$的第1行是$(2, -1, 0, \dots, 0)$，所以$\det K_n = 2M_{11} + M_{12}$。这里$M_{11} = \det K_{n-1}$。$M_{12}$的矩阵第一列是$(-1, 0, \dots, 0)$，去掉第一行和第一列后得到$K_{n-2}$。沿这一列展开得$M_{12} = -\det K_{n-2}$。所以$\det K_n = 2\det K_{n-1} - \det K_{n-2}$。如果$\det K_{n-1} = n$且$\det K_{n-2} = n - 1$，那么$\det K_n = 2n - (n - 1) = n + 1$，由归纳法对每个$n$都有$\det K_n = n + 1$。
2. 同样地，$\det F_n = 1 \cdot \det F_{n-1} - 1 \cdot M_{12}$，并且$M_{12} = -\det F_{n-2}$。所以$\det F_n = \det F_{n-1} + \det F_{n-2}$，其中$\det F_1 = 1$，$\det F_2 = 1 + 1 = 2$。这些值是$1, 2, 3, 5, 8, 13, 21$：斐波那契数。
:::

::: solution exr:cramer-two
1. $\det A = 3 + 8 = 11$、$x = \begin{vmatrix} 1 & -2 \\ 6 & 1 \end{vmatrix} / 11 = \tfrac{13}{11}$和$y = \begin{vmatrix} 3 & 1 \\ 4 & 6 \end{vmatrix} / 11 = \tfrac{14}{11}$。验证：$3 \cdot 13 - 2 \cdot 14 = 11$和$4 \cdot 13 + 14 = 66$。
2. $x = \dfrac{ed - bf}{ad - bc}$ 和 $y = \dfrac{af - ce}{ad - bc}$。
3. $\det A = 7$，以及三个行列式 $\det B_1, \det B_2, \det B_3$分别为 $7$、$14$ 和 $21$。所以 $(x, y, z) = (1, 2, 3)$。验证：$1 + 2 + 3 = 6$、$1 - 2 + 6 = 5$ 和 $2 + 2 - 3 = 1$。
:::

::: solution exr:scalar-multiple
矩阵$cA$的行是$c\mathbf{r}_1, \dots, c\mathbf{r}_n$。规则1可以从$n$行中的每一行提出因子$c$，所以$\det(cA) = c^n \det A$。当$c = -1$且$n$为奇数时，$(-1)^n = -1$。当$n = 2$时，$A = I$得到$\det(-I) = 1 = \det I$。
:::

::: solution exr:inverse-adjugate
1. $\det A = 2 \cdot 3 - 1 \cdot 2 = 4$和$\operatorname{adj} A = \begin{bmatrix} 3 & -2 & 1 \\ -2 & 4 & -2 \\ 1 & -2 & 3 \end{bmatrix}$，所以$A^{-1} = \tfrac14 \operatorname{adj} A$。$A$的第1行乘以三个列，得到$\tfrac14(6 - 2) = 1$、$\tfrac14(-4 + 4) = 0$和$\tfrac14(2 - 2) = 0$；其他行也可同样验证。
2. 由@prop:adjugate和乘积法则，$\det A \det(\operatorname{adj} A) = \det((\det A) I) = (\det A)^n$。两边同除以$\det A \neq 0$。
:::

::: solution exr:sign-of-permutation
1. $3, 1, 4, 2$有逆序$3 > 1$、$3 > 2$、$4 > 2$，所以它的符号是$-1$。$2, 3, 4, 5, 1$中末尾的1与前面四个数形成四个逆序，所以它的符号是$+1$。
2. $\binom n2 = n(n-1)/2$对中的每一对都是逆序。当且仅当$n$除以4的余数为0或1时，这个数是偶数。
3. @thm:det-formula的证明表明$D(\mathbf{e}_{\sigma(1)}, \dots, \mathbf{e}_{\sigma(n)}) = \operatorname{sgn} \sigma$。$P_\sigma P_\tau$的第$i$行是$\mathbf{e}_{\sigma(i)}^{\mathsf T} P_\tau$，也就是$P_\tau$的第$\sigma(i)$行，即$\mathbf{e}_{\tau(\sigma(i))}^{\mathsf T}$。所以$P_\sigma P_\tau = P_\rho$，由乘积法则得$\operatorname{sgn} \rho = \operatorname{sgn} \sigma \operatorname{sgn} \tau$。
:::

::: hint exr:vandermonde
对于$k = n - 1, n - 2, \dots, 1$，从第$k + 1$列减去$x_1$倍的第$k$列。第$i$行变成$(1, x_i - x_1, x_i(x_i - x_1), \dots, x_i^{n-2}(x_i - x_1))$，第1行变成$(1, 0, \dots, 0)$。沿第1行展开，从每一行提出因子$x_i - x_1$，然后对$n$用归纳法。对于这个多项式，$p$的系数$c_0, \dots, c_{n-1}$满足一个方程组，其矩阵是范德蒙德矩阵。
:::

::: hint exr:skew-symmetric-odd
使用$\det A = \det A^{\mathsf T} = \det(-A) = (-1)^n \det A$。大小为2时，试一下$\begin{bmatrix} 0 & 1 \\ -1 & 0 \end{bmatrix}$。
:::

::: hint exr:det-not-linear
1. 展开$(a_{11} + b_{11})(a_{22} + b_{22}) - (a_{12} + b_{12})(a_{21} + b_{21})$。
2. 试一下$\begin{bmatrix} 1 & 0 \\ 0 & 0 \end{bmatrix}$和$\begin{bmatrix} 0 & 0 \\ 0 & 1 \end{bmatrix}$。
3. 这样的规则会对第2问中你的两个矩阵给出$\det(A + B) = \det A + \det B$。
:::

::: hint exr:integer-inverse
若$\det A = \pm 1$，使用@eq:inverse-adjugate：余子式是整数矩阵的行列式，所以由@eq:det-formula可知它们是整数。若$A^{-1}$的元素都是整数，则$\det A$和$\det A^{-1}$都是整数，且乘积为1。
:::

::: hint exr:dodgson-condensation
1. 第一步得到$\begin{bmatrix} -3 & -3 \\ -3 & 2 \end{bmatrix}$。第二步得到$(-6 - 9)/5 = -3$，其中的5是$A$的中间元素。
2. 元素都是整数时，每次除法都能整除，所以用整数运算能得到精确结果。与四舍五入后再消元的结果作比较。
3. 试一下$\begin{bmatrix} 1 & 1 & 1 \\ 1 & 0 & 1 \\ 1 & 1 & 0 \end{bmatrix}$，它的中间元素是0，并交换它的最后两行；这次交换会改变结果的符号。
:::

::: hint exr:lindstrom-gessel-viennot
1. 从$P$到$Q$的一条路径是由$a$步$(1, 0)$和$b$步$(0, 1)$组成的词。
2. $e(P_1, Q_1) = e(P_2, Q_2) = \binom42 = 6$和$e(P_1, Q_2) = e(P_2, Q_1) = \binom41 = 4$，所以行列式是$36 - 16 = 20$。
3. 从$P_1$到$Q_2$的路径和从$P_2$到$Q_1$的路径总会相交。在第一个公共点之后交换两条路径的后半段，不会移动这个公共点，所以交换两次就会回到原来的两条路径。
:::
