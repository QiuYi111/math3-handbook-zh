---
title: 答案与解法
---

## 自我检测

::: answer chk:matrices-as-maps
1. $A = \begin{bmatrix} 2 & 3 & 4 \\ 3 & 4 & 5 \end{bmatrix}$，且$A(1, 0, -1) = (2 - 4, 3 - 5) = (-2, -2)$。
2. $\mathbf{e}_1$和$\mathbf{e}_2$的像就是列：$\begin{bmatrix} 1 & 0 \\ 2 & -1 \end{bmatrix}$。
3. $\begin{bmatrix} 1 & 0 \\ 0 & -1 \end{bmatrix}$，且$(3, 4)$被映到$(3, -4)$。
:::

::: answer chk:product
1. $AB = \begin{bmatrix} 4 & 1 \\ 2 & 2 \end{bmatrix}$和$BA = \begin{bmatrix} 3 & 3 \\ 1 & 3 \end{bmatrix}$。它们不同。
2. $AB$有定义，是$2 \times 4$矩阵。$BA$没有定义，因为$B$有4列，而$A$有2行。
3. $R_\alpha R_\beta$的$(1, 1)$项是$\cos\alpha\cos\beta - \sin\alpha\sin\beta = \cos(\alpha + \beta)$，$(2, 1)$项是$\sin\alpha\cos\beta + \cos\alpha\sin\beta = \sin(\alpha + \beta)$。第二列同理。乘积先旋转$\beta$，再旋转$\alpha$。
:::

::: answer chk:inverses
1. $ad - bc = 8 - 7 = 1$，所以逆矩阵是$\begin{bmatrix} 2 & -7 \\ -1 & 4 \end{bmatrix}$。它与$A$的乘积是$\begin{bmatrix} 8 - 7 & -14 + 14 \\ 2 - 2 & -7 + 8 \end{bmatrix} = I$。
2. 当$4 - t^2 = 0$时，即$t = 2$或$t = -2$。
3. $A^{-1} = A$，因为$AA = I$。交换$\begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix}$是一个例子：两个交换会恢复初始状态。
:::

::: answer chk:elementary-matrices
1. $E_{31}(4) = \begin{bmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ 4 & 0 & 1 \end{bmatrix}$，它的逆是$E_{31}(-4)$，其中$-4$在同一位置。
2. $P_{12}A = \begin{bmatrix} 3 & 4 \\ 1 & 2 \end{bmatrix}$交换行。$AP_{12} = \begin{bmatrix} 2 & 1 \\ 4 & 3 \end{bmatrix}$交换列。
3. $\begin{bmatrix} 1 & 0 \\ 3 & 2 \end{bmatrix} = E_{21}(3)\,D_2(2) = \begin{bmatrix} 1 & 0 \\ 3 & 1 \end{bmatrix} \begin{bmatrix} 1 & 0 \\ 0 & 2 \end{bmatrix}$。其他乘积形式也对。
:::

::: answer chk:transpose
1. $\begin{bmatrix} 1 & 3 \\ 0 & -1 \\ 2 & 4 \end{bmatrix}$.
2. $(A + A^{\mathsf T})^{\mathsf T} = A^{\mathsf T} + (A^{\mathsf T})^{\mathsf T} = A^{\mathsf T} + A$.
3. $\mathbf{u}\mathbf{u}^{\mathsf T} = \begin{bmatrix} 1 & 2 \\ 2 & 4 \end{bmatrix}$，且$\mathbf{u}^{\mathsf T}\mathbf{u} = 1 + 4 = 5$。
:::

::: answer chk:blocks
1. 两个分块是$\begin{bmatrix} 1 & 2 \\ 3 & 4 \end{bmatrix}$和$\begin{bmatrix} 5 \end{bmatrix}$。分别求各块的逆，得逆矩阵$\begin{bmatrix} -2 & 1 & 0 \\ \tfrac32 & -\tfrac12 & 0 \\ 0 & 0 & \tfrac15 \end{bmatrix}$。
2. $B$的行也必须按同样的方式分块，即$4 = 1 + 3$。
3. $\begin{bmatrix} I & B \\ 0 & I \end{bmatrix}^2 = \begin{bmatrix} I & B + B \\ 0 & I \end{bmatrix} = \begin{bmatrix} I & 2B \\ 0 & I \end{bmatrix}$.
:::

::: answer chk:lu
1. 乘数是$l_{21} = 2$，所以$L = \begin{bmatrix} 1 & 0 \\ 2 & 1 \end{bmatrix}$，且$U = \begin{bmatrix} 2 & 3 \\ 0 & 1 \end{bmatrix}$。
2. $L\mathbf{c} = (1, 3)$解得$\mathbf{c} = (1, 1)$。然后$U\mathbf{x} = (1, 1)$解得$x_2 = 1$，且$x_1 = (1 - 3)/2 = -1$。
3. $P = \begin{bmatrix} 0 & 0 & 1 \\ 1 & 0 & 0 \\ 0 & 1 & 0 \end{bmatrix}$的列是$P$、$\mathbf{e}_2$、$\mathbf{e}_3$、$\mathbf{e}_1$。$P^{\mathsf T}P$的第$(i, j)$个元素是列$i$与列$j$的点积，当为$i = j$时值为1，当为$i \neq j$时值为0。
:::

::: answer chk:walks
1. $A = \begin{bmatrix} 0 & 1 & 0 \\ 1 & 0 & 1 \\ 0 & 1 & 0 \end{bmatrix}$和$A^2 = \begin{bmatrix} 1 & 0 & 1 \\ 0 & 2 & 0 \\ 1 & 0 & 1 \end{bmatrix}$。$(A^2)_{13} = 1$数出长度为2的唯一一条行走$1, 2, 3$。
2. $1, 2, 1, 2$; $1, 3, 1, 2$; $1, 4, 1, 2$; $1, 2, 3, 2$; $1, 4, 3, 2$.
3. $A^{\mathsf T} = A$，所以由@prop:transpose-product得$(A^k)^{\mathsf T} = (A^{\mathsf T})^k = A^k$。用文字说：从$i$到$j$的行走倒过来，就是从$j$到$i$的行走。
:::

## 练习题

::: solution exr:products-small
1. $AB = \begin{bmatrix} 7 & 1 \\ -2 & 0 \end{bmatrix}$、$BA = \begin{bmatrix} 3 & 5 \\ 2 & 4 \end{bmatrix}$和$A^2 = \begin{bmatrix} 1 & 0 \\ 0 & 1 \end{bmatrix} = I$。所以$AB \neq BA$，而$A$是其自身的逆元。
2. $AC$有定义，因为$A$有2列，$C$有2行。结果是$2 \times 3$：$AC = \begin{bmatrix} -1 & 2 & 2 \\ 1 & -1 & 0 \end{bmatrix}$。$CA$无定义，因为$C$有3列，$A$有2行。
3. $A(2, -1) = 2(1, 0) - (2, -1) = (0, 1)$.
:::

::: solution exr:inverses-small
1. $ad - bc = 6 - 5 = 1$，所以由@eq:inverse-two可知其逆矩阵为$\begin{bmatrix} 2 & -1 \\ -5 & 3 \end{bmatrix}$。验证：$\begin{bmatrix} 3 & 1 \\ 5 & 2 \end{bmatrix} \begin{bmatrix} 2 & -1 \\ -5 & 3 \end{bmatrix} = \begin{bmatrix} 1 & 0 \\ 0 & 1 \end{bmatrix}$。
2. $ad - bc = 4 - 4 = 0$，因此没有逆矩阵。第二列是第一列的两倍，所以$A(2, -1) = \mathbf{0}$，且没有任何矩阵能将$\mathbf{0}$变回$(2, -1)$。
3. 对$[\,A \;\, I\,]$做高斯-约当消元：$R_1 \to R_1 - 2R_2$和$R_3 \to \tfrac13 R_3$。逆矩阵是$\begin{bmatrix} 1 & -2 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & \tfrac13 \end{bmatrix}$。
4. $R_1 \to R_1 - R_2$和$R_2 \to R_2 - R_3$在左边得到$I$。其逆为$\begin{bmatrix} 1 & -1 & 0 \\ 0 & 1 & -1 \\ 0 & 0 & 1 \end{bmatrix}$。$A$的第一行乘以该矩阵的列得到$1$、$-1 + 1 = 0$和$-1 + 1 = 0$，其他行依此类推。
:::

::: solution exr:lu-three
1. 第1列：$l_{21} = 2$和$l_{31} = 4$分别给出各行$(0, 1, 1)$和$(0, 3, 5)$。第2列：$l_{32} = 3$给出$(0, 0, 2)$。所以
$$ L = \begin{bmatrix} 1 & 0 & 0 \\ 2 & 1 & 0 \\ 4 & 3 & 1 \end{bmatrix}, \qquad U = \begin{bmatrix} 2 & 1 & 1 \\ 0 & 1 & 1 \\ 0 & 0 & 2 \end{bmatrix} . $$
2. $L\mathbf{c} = (4, 10, 24)$: $c_1 = 4$, $c_2 = 10 - 8 = 2$, $c_3 = 24 - 16 - 6 = 2$. $U\mathbf{x} = (4, 2, 2)$: $x_3 = 1$, $x_2 = 2 - 1 = 1$, $x_1 = (4 - 1 - 1)/2 = 1$。所以$\mathbf{x} = (1, 1, 1)$，且$A(1, 1, 1) = (4, 10, 24)$验证了它。
3. 假设$\begin{bmatrix} 0 & 1 \\ 1 & 1 \end{bmatrix} = \begin{bmatrix} 1 & 0 \\ l & 1 \end{bmatrix} \begin{bmatrix} a & b \\ 0 & d \end{bmatrix} = \begin{bmatrix} a & b \\ la & lb + d \end{bmatrix}$。第$(1, 1)$个元素给出$a = 0$，然后第$(2, 1)$个元素给出$1 = la = 0$，这矛盾。若$P = P_{12}$，则$PA = \begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}$已是上三角矩阵，因此$L = I$，$U = PA$。
:::

::: solution exr:transpose-practice
1. $AB = \begin{bmatrix} 5 & 2 & -1 \\ 11 & 4 & -3 \\ 17 & 6 & -5 \end{bmatrix}$，所以$(AB)^{\mathsf T} = \begin{bmatrix} 5 & 11 & 17 \\ 2 & 4 & 6 \\ -1 & -3 & -5 \end{bmatrix}$。取$B^{\mathsf T} = \begin{bmatrix} 1 & 2 \\ 0 & 1 \\ -1 & 0 \end{bmatrix}$和$A^{\mathsf T} = \begin{bmatrix} 1 & 3 & 5 \\ 2 & 4 & 6 \end{bmatrix}$，乘积$B^{\mathsf T}A^{\mathsf T}$给出相同的矩阵。
2. $A^{\mathsf T}A = \begin{bmatrix} 1 + 9 + 25 & 2 + 12 + 30 \\ 2 + 12 + 30 & 4 + 16 + 36 \end{bmatrix} = \begin{bmatrix} 35 & 44 \\ 44 & 56 \end{bmatrix}$。每一项都是$A$的两列的点积，而点积与顺序无关。
3. $\begin{bmatrix} 1 & 0 \\ 0 & 2 \end{bmatrix} \begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix} = \begin{bmatrix} 0 & 1 \\ 2 & 0 \end{bmatrix}$。它不是对称矩阵（@pit:symmetric-product）。
:::

::: solution exr:powers
1. $A^2 = \begin{bmatrix} 1 & 2 \\ 0 & 1 \end{bmatrix}$和$A^3 = \begin{bmatrix} 1 & 3 \\ 0 & 1 \end{bmatrix}$。猜测是$A^n = \begin{bmatrix} 1 & n \\ 0 & 1 \end{bmatrix}$。它对$n = 1$成立。如果它对$n$成立，那么$A^{n+1} = A^nA = \begin{bmatrix} 1 & 1 + n \\ 0 & 1 \end{bmatrix}$。每个幂都是一个剪切，而剪切会相加。
2. $D^n = \begin{bmatrix} 2^n & 0 \\ 0 & (-1)^n \end{bmatrix}$。对角矩阵的每个对角元变为它的幂。
3. $R^2 = \begin{bmatrix} -1 & 0 \\ 0 & -1 \end{bmatrix} = -I$，即旋转$180^\circ$，把每个点$\mathbf{x}$变为$-\mathbf{x}$。$R^4 = (-I)^2 = I$：旋转四次四分之一圈，每个点都回到原位。
4. $N = \begin{bmatrix} 0 & 1 \\ 0 & 0 \end{bmatrix}$。它将$\mathbf{e}_2$变为$\mathbf{e}_1$，将$\mathbf{e}_1$变为$\mathbf{0}$，所以经过两步，每个向量都变为$\mathbf{0}$。
:::

::: solution exr:geometric-maps
1. $\mathbf{e}_1 \mapsto -\mathbf{e}_1$和$\mathbf{e}_2 \mapsto \mathbf{e}_2$，所以矩阵是$\begin{bmatrix} -1 & 0 \\ 0 & 1 \end{bmatrix}$。
2. $\mathbf{e}_1 \mapsto \tfrac{1}{\sqrt2}(1, 1)$和$\mathbf{e}_2 \mapsto \tfrac{1}{\sqrt2}(-1, 1)$，所以矩阵是$\tfrac{1}{\sqrt2} \begin{bmatrix} 1 & -1 \\ 1 & 1 \end{bmatrix}$。这就是$R_\theta$，其中$\theta = 45^\circ$。
3. 直线上离$\mathbf{e}_1$最近的点是$(\tfrac12, \tfrac12)$，离$\mathbf{e}_2$最近的也是它。所以$P = \begin{bmatrix} \tfrac12 & \tfrac12 \\ \tfrac12 & \tfrac12 \end{bmatrix}$。
4. 关于$y = x$的反射是$P_{12} = \begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix}$，而且它先作用，所以写在右边：$R_{90}P_{12} = \begin{bmatrix} 0 & -1 \\ 1 & 0 \end{bmatrix} \begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix} = \begin{bmatrix} -1 & 0 \\ 0 & 1 \end{bmatrix}$。这是第一部分中关于$y$轴的反射。对点而言：$(x, y) \mapsto (y, x) \mapsto (-x, y)$。
5. $P^2$的每一项都是$\tfrac14 + \tfrac14 = \tfrac12$，因此$P^2 = P$。第一个投影将每个点映射到直线上，而直线上的一点就是它自身的最近点，因此第二个投影不会移动它。
:::

::: solution exr:commuting
1. 写出$A = I + N$，其中$N = \begin{bmatrix} 0 & 1 \\ 0 & 0 \end{bmatrix}$。则$AB = BA$当且仅当$NB = BN$。设$B = \begin{bmatrix} a & b \\ c & d \end{bmatrix}$，则$NB = \begin{bmatrix} c & d \\ 0 & 0 \end{bmatrix}$和$BN = \begin{bmatrix} 0 & a \\ 0 & c \end{bmatrix}$。所以$c = 0$且$d = a$：答案是所有形如$\begin{bmatrix} a & b \\ 0 & a \end{bmatrix}$的矩阵。
2. $DB = \begin{bmatrix} a & b \\ 2c & 2d \end{bmatrix}$和$BD = \begin{bmatrix} a & 2b \\ c & 2d \end{bmatrix}$。所以$b = 2b$和$2c = c$，得出$b = c = 0$：答案是所有对角矩阵。
3. 若矩阵$B$与每个矩阵都可交换，则它与$A$和$D$都可交换。由第2部分，它是对角矩阵，所以$b = 0$；由第1部分，$d = a$。所以$B = aI$。反之，对每个$M$，$(cI)M = cM = M(cI)$都成立。
:::

::: solution exr:block-triangular-inverse
1. 由@prop:block-product，
$$ \begin{bmatrix} A & B \\ 0 & D \end{bmatrix} \begin{bmatrix} A^{-1} & -A^{-1}BD^{-1} \\ 0 & D^{-1} \end{bmatrix} = \begin{bmatrix} AA^{-1} & -AA^{-1}BD^{-1} + BD^{-1} \\ 0 & DD^{-1} \end{bmatrix} = \begin{bmatrix} I & 0 \\ 0 & I \end{bmatrix} . $$
按相反的顺序相乘，角块是$A^{-1}B - A^{-1}BD^{-1}D = 0$，对角块是$I$。
2. 将$M$切成$2 \times 2$块：$A = \begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}$、$B = \begin{bmatrix} 1 & 0 \\ 2 & 1 \end{bmatrix}$和$D = I$。然后$A^{-1} = \begin{bmatrix} 1 & -1 \\ 0 & 1 \end{bmatrix}$和$-A^{-1}B = -\begin{bmatrix} -1 & -1 \\ 2 & 1 \end{bmatrix}$，所以
$$ M^{-1} = \begin{bmatrix} 1 & -1 & 1 & 1 \\ 0 & 1 & -2 & -1 \\ 0 & 0 & 1 & 0 \\ 0 & 0 & 0 & 1 \end{bmatrix} . $$
3. $\begin{bmatrix} A & 0 \\ C & D \end{bmatrix}^{-1} = \begin{bmatrix} A^{-1} & 0 \\ -D^{-1}CA^{-1} & D^{-1} \end{bmatrix}$。要找到它，可设逆矩阵形如$\begin{bmatrix} A^{-1} & 0 \\ X & D^{-1} \end{bmatrix}$。乘积的角块是$CA^{-1} + DX$，当$X = -D^{-1}CA^{-1}$时它为$0$。按相反的顺序相乘时，角块是$XA + D^{-1}C = 0$。也可以取第1部分中转置的结果。
:::

::: solution exr:counting-walks
1. 邻接矩阵是 $A = \begin{bmatrix} 0 & 1 & 0 & 0 \\ 1 & 0 & 1 & 0 \\ 0 & 1 & 0 & 1 \\ 0 & 0 & 1 & 0 \end{bmatrix}$。其平方是 $A^2 = \begin{bmatrix} 1 & 0 & 1 & 0 \\ 0 & 2 & 0 & 1 \\ 1 & 0 & 2 & 0 \\ 0 & 1 & 0 & 1 \end{bmatrix}$。其立方是 $A^3 = \begin{bmatrix} 0 & 2 & 0 & 1 \\ 2 & 0 & 3 & 0 \\ 0 & 3 & 0 & 2 \\ 1 & 0 & 2 & 0 \end{bmatrix}$。
2. 这些路径是$1, 2, 1, 2$和$1, 2, 3, 2$。也就是说有两条路径，以及$(A^3)_{12} = 2$。
3. $(A^2)_{ii} = \sum_k a_{ik}a_{ki} = \sum_k a_{ik}^2 = \sum_k a_{ik}$，因为$a_{ki} = a_{ik}$，且每一项都是0或1。最后的求和计算的是$i$的邻居个数。用语言说：从$i$回到$i$、长度为2的途径，是先到一个邻居，再返回。
4. 每条边都连接一个奇顶点和一个偶顶点。所以途径每走一步，顶点编号的奇偶性就改变一次。从$i$出发、长度为$k$的途径终点是$j$，其编号与$j - i - k$同奇偶。当$k + i + j$为奇数时，$j - i - k$也是奇数，所以不存在这样的途径，对应元素为0。$A^2$和$A^3$的棋盘格局说明了这一点。
:::

::: solution exr:translation-trick
1. $T(a, b)(x, y, 1) = (x + a \cdot 1, y + b \cdot 1, 1) = (x + a, y + b, 1)$.
2. 两个矩阵的乘积第三列是$(a + c, b + d, 1)$，前两列是$\mathbf{e}_1$和$\mathbf{e}_2$，所以乘积是$T(a + c, b + d)$。先平移$(a, b)$，再平移$(c, d)$，就是平移这两者之和。所以$T(a, b)T(-a, -b) = T(0, 0) = I$，且$T(a, b)$的逆是$T(-a, -b)$。
3. 由@prop:block-product，$\hat M \begin{bmatrix} \mathbf{x} \\ 1 \end{bmatrix} = \begin{bmatrix} M\mathbf{x} + \mathbf{0} \\ \mathbf{0}^{\mathsf T}\mathbf{x} + 1 \end{bmatrix} = \begin{bmatrix} M\mathbf{x} \\ 1 \end{bmatrix}$。
4. 第一次平移先进行，所以写在右边：矩阵是$T(1, 0)\,\hat R_{90}\,T(-1, 0)$。然后
$$ \hat R_{90}\,T(-1, 0) = \begin{bmatrix} 0 & -1 & 0 \\ 1 & 0 & -1 \\ 0 & 0 & 1 \end{bmatrix}, \qquad T(1, 0)\,\hat R_{90}\,T(-1, 0) = \begin{bmatrix} 0 & -1 & 1 \\ 1 & 0 & -1 \\ 0 & 0 & 1 \end{bmatrix} . $$
它将$(1, 0, 1)$变为$(0 + 0 + 1, 1 + 0 - 1, 1) = (1, 0, 1)$，所以保持$(1, 0)$不动。它将原点变为$(1, -1)$，这就是原点绕$(1, 0)$旋转$90^\circ$后的位置。
:::

::: solution exr:symmetric-split
1. $S^{\mathsf T} = \tfrac12 (A^{\mathsf T} + A) = S$，且$K^{\mathsf T} = \tfrac12 (A^{\mathsf T} - A) = -K$。和是$S + K = \tfrac12 A + \tfrac12 A = A$。
2. 由$S + K = S' + K'$得$X = S - S' = K' - K$。这个$X$是对称矩阵之差，所以对称；也是反对称矩阵之差，所以反对称。因此$X = X^{\mathsf T} = -X$，进而$X = 0$。所以$S' = S$，$K' = K$。
3. $\begin{bmatrix} 1 & 2 \\ 4 & 3 \end{bmatrix} = \begin{bmatrix} 1 & 3 \\ 3 & 3 \end{bmatrix} + \begin{bmatrix} 0 & -1 \\ 1 & 0 \end{bmatrix}$.
4. 数$\mathbf{x}^{\mathsf T}K\mathbf{x}$是一个$1 \times 1$矩阵，所以它等于它的转置$\mathbf{x}^{\mathsf T}K^{\mathsf T}\mathbf{x} = -\mathbf{x}^{\mathsf T}K\mathbf{x}$。因此它是0。于是$\mathbf{x}^{\mathsf T}A\mathbf{x} = \mathbf{x}^{\mathsf T}S\mathbf{x} + \mathbf{x}^{\mathsf T}K\mathbf{x} = \mathbf{x}^{\mathsf T}S\mathbf{x}$。
:::

::: hint exr:one-sided-inverse-proof
1. 用$A$从左边乘以$B\mathbf{x} = \mathbf{0}$：$\mathbf{x} = AB\mathbf{x} = A\mathbf{0} = \mathbf{0}$。
2. 系数矩阵为$[\,B \;\, \mathbf{y}\,]$的齐次方程组有$n + 1$个未知数、$n$个方程，所以有非零解$(\mathbf{w}, t)$，其中$B\mathbf{w} + t\mathbf{y} = \mathbf{0}$。若$t = 0$，则$B\mathbf{w} = \mathbf{0}$，且$\mathbf{w} \neq \mathbf{0}$，与第1部分矛盾。所以$t \neq 0$，且$\mathbf{z} = -\mathbf{w}/t$成立。
3. $BA\mathbf{y} = BAB\mathbf{z} = B(AB)\mathbf{z} = B\mathbf{z} = \mathbf{y}$. 观察 $\mathbf{y} = \mathbf{e}_j$ 可知，矩阵 $BA$ 的第 $j$ 列是 $\mathbf{e}_j$。Lean 的陈述位于 math3-lean 库的 `Exercises` 中。
:::

::: hint exr:nilpotent
1. 展开相乘。求和后中间项相互抵消，结果为$I - N^k = I$。按相反顺序相乘，得到的是同一个和；或者使用@thm:one-sided-inverse。
2. $N^2 = \begin{bmatrix} 0 & 0 & 3 \\ 0 & 0 & 0 \\ 0 & 0 & 0 \end{bmatrix}$和$N^3 = 0$，所以$(I - N)^{-1} = I + N + N^2 = \begin{bmatrix} 1 & 1 & 5 \\ 0 & 1 & 3 \\ 0 & 0 & 1 \end{bmatrix}$。用一个乘积来验证一下。
3. 由$k$进行归纳法证明$(N^k)_{ij} = 0$，当$j - i < k$成立时。归纳步骤使用@eq:product-entry：在$(N^kN)_{ij} = \sum_l (N^k)_{il}\,n_{lj}$中，非零项需要$l - i \geq k$和$j - l \geq 1$。
4. 若$N$可逆，则$N^k$可逆，由@prop:inverse-product可知。但$N^k = 0$，且对每一个$\mathbf{x}$都有$0\mathbf{x} = \mathbf{0}$。
:::

::: hint exr:second-difference-lu
1. 在步骤$k$之前，第$k$行是$(0, \dots, 0, p_k, -1, 0, \dots)$，主元为$p_k$，位于第$k$列，且第$k + 1$行到第$n$行仍然是$K_n$的行。步骤$k$仅改变第$k + 1$行，乘数为$-1/p_k$，新的主元是$p_{k+1} = 2 - 1/p_k$。结合$p_1 = 2$和$p_k = \tfrac{k+1}{k}$，得到$p_{k+1} = 2 - \tfrac{k}{k+1} = \tfrac{k+2}{k+1}$。
2. $U$的对角线上是主元，上方是$-1$。$L$的对角线下方是乘数。乘积$2 \cdot \tfrac32 \cdot \tfrac43 \cdots \tfrac{n+1}{n}$相消后得到$n + 1$。第7章表明，这个数是$K_n$的行列式。
3. 用$K_3$的第2行乘以$\begin{bmatrix} 3 & 2 & 1 \\ 2 & 4 & 2 \\ 1 & 2 & 3 \end{bmatrix}$的各列，得到$-3 + 4 - 1 = 0$、$-2 + 8 - 2 = 4$和$-1 + 4 - 3 = 0$。第1行和第3行也这样做。
:::

::: hint exr:triangular-products
1. 在$(LM)_{ij} = \sum_k l_{ik}m_{kj}$中，非零项需要$k \leq i$和$j \leq k$，所以$j \leq i$。当$i = j$时，只剩下$k = i$，因此对角元相乘。
2. 将一个单位下三角矩阵写作$L = I - N$，其中$N$是对角元为零的下三角矩阵。@exr:nilpotent中第3部分的转置给出$N^n = 0$，所以$L^{-1} = I + N + \dots + N^{n-1}$。由第1部分可知，每一项都是下三角矩阵。
3. 写作$U = DV$，其中$D$是$U$的对角线，$V = D^{-1}U$是单位上三角矩阵。于是$U^{-1} = V^{-1}D^{-1}$，而第2部分的转置处理$V^{-1}$。
4. 既是下三角矩阵又是上三角矩阵的矩阵是对角矩阵；“单位”指其对角元为1。在@thm:lu中，$L_1U_1 = L_2U_2$给出$L_2^{-1}L_1 = U_2U_1^{-1}$。左边是单位下三角矩阵，右边是上三角矩阵，所以两者都是$I$。
:::

::: hint exr:trace-ab
1. $\operatorname{tr}(AB) = \sum_{i=1}^m \sum_{j=1}^n a_{ij}b_{ji}$和$\operatorname{tr}(BA) = \sum_{j=1}^n \sum_{i=1}^m b_{ji}a_{ij}$。这两个二重和含有相同的项。
2. 由第1部分，$\operatorname{tr}(AB - BA) = 0$，但$\operatorname{tr} I = n$。
3. 试一试$A = \begin{bmatrix} 1 & 0 \\ 0 & 0 \end{bmatrix}$、$B = \begin{bmatrix} 0 & 1 \\ 0 & 0 \end{bmatrix}$和$C = \begin{bmatrix} 0 & 0 \\ 1 & 0 \end{bmatrix}$。则$ABC = A$的迹为1，且$ACB = 0$，因为$AC = 0$。由第1部分，取两个因子$A$和$BC$，从$ABC$到$BCA$的循环变换从不改变迹。
:::

::: hint exr:strassen
1. 展开每个$M_k$并合并同类项。例如，$M_1 + M_4 - M_5 + M_7$共有十二项，除$a_{11}b_{11} + a_{12}b_{21}$外，其余都成对抵消。$M_k$中的每个乘积左边保留一个$a$，右边保留一个$b$，因此这个证明也适用于分块矩阵。
2. 经过$k$级，每个大小为$n$的乘积变成7个大小为$n/2$的乘积，因此剩下$7^k$个大小为1的乘积。使用$7^k = 2^{k\log_2 7} = n^{\log_2 7}$。
3. 这18次加法加的是大小为$n/2$的块，所以$T(n) = 7T(n/2) + 18(n/2)^2$。求等比数列的和：$T(2^k) \leq 7^k + 18 \cdot 4^{k-1} \sum_{i=0}^{k-1} (7/4)^i \leq 7 \cdot 7^k$。
4. 与@alg:matrix-product比较，并与@sec:blocks的分块乘积比较。$s$的典型值在几百。快速方法的误差随$n$增长得比@alg:matrix-product的误差快；[@golubvanloan2013，第1.3节]讨论了快速乘积。
:::

::: hint exr:band-lu-count
1. 对步骤$k$用归纳法。第$k$行只有第$k$列到第$k + w$列有非零元，且只有第$k + 1$行到第$k + w$行在第$k$列有非零元。因此，这一步只改变$U$中行和列为$k + 1$到$k + w$的$w \times w$块，它位于带宽之内。
2. 每一步产生$w$个乘数，每个乘数通过一次乘法和一次减法改变$w$个元素。每步约需$2w^2$次运算，总共约$2nw^2$次运算。当$w = 1$时：因式分解每行需3次运算，用$L$求解需2次，用$U$求解需3次。
3. 取$\begin{bmatrix} 1 & 1 & 0 \\ 2 & 1 & 1 \\ 0 & 1 & 1 \end{bmatrix}$。部分主元法交换第1行和第2行，新的第1行$(2, 1, 1)$在对角线右边两格处有非零元。步骤$k$的主元行来自$A$的第$k$行到第$k + w$行之一，所以它的非零元最远到第$k + 2w$列。用前面的主元行变换一行不会超出这个范围。[@golubvanloan2013，第4.3节]给出了完整论证。
:::
