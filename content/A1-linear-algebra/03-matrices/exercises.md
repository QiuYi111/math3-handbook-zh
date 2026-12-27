---
title: 练习
---

::: exercise exr:products-small {level=1}
设$A = \begin{bmatrix} 1 & 2 \\ 0 & -1 \end{bmatrix}$、$B = \begin{bmatrix} 3 & 1 \\ 2 & 0 \end{bmatrix}$和$C = \begin{bmatrix} 1 & 0 & 2 \\ -1 & 1 & 0 \end{bmatrix}$。

1. 计算$AB$、$BA$和$A^2$。
2. 乘积$AC$和$CA$中，哪一个是明确定义的？计算这个乘积，并给出它的大小。
3. 计算$A\mathbf{x}$，把$\mathbf{x} = (2, -1)$表示为$A$各列的线性组合。
:::

::: exercise exr:inverses-small {level=1}
求每个矩阵的逆；如果某个矩阵没有逆，请说明。用一次乘法检查你求出的每个逆矩阵。

1. $\begin{bmatrix} 3 & 1 \\ 5 & 2 \end{bmatrix}$
2. $\begin{bmatrix} 2 & 4 \\ 1 & 2 \end{bmatrix}$
3. $\begin{bmatrix} 1 & 2 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 3 \end{bmatrix}$
4. $\begin{bmatrix} 1 & 1 & 1 \\ 0 & 1 & 1 \\ 0 & 0 & 1 \end{bmatrix}$
:::

::: exercise exr:lu-three {level=1}
1. 求矩阵$A = \begin{bmatrix} 2 & 1 & 1 \\ 4 & 3 & 3 \\ 8 & 7 & 9 \end{bmatrix}$的 LU 分解。
2. 利用分解出的因子，通过两个三角形方程组求解$A\mathbf{x} = (4, 10, 24)$。
3. 证明$\begin{bmatrix} 0 & 1 \\ 1 & 1 \end{bmatrix}$不存在 LU 分解，并找出一个排列矩阵$P$，使得$PA$存在 LU 分解。
:::

::: exercise exr:transpose-practice {level=1}
设 $A = \begin{bmatrix} 1 & 2 \\ 3 & 4 \\ 5 & 6 \end{bmatrix}$ 和 $B = \begin{bmatrix} 1 & 0 & -1 \\ 2 & 1 & 0 \end{bmatrix}$。

1. 计算 $(AB)^{\mathsf T}$ 和 $B^{\mathsf T}A^{\mathsf T}$，并验证它们相等。
2. 计算 $A^{\mathsf T}A$，并验证其对称性。
3. 计算对称矩阵$\begin{bmatrix} 1 & 0 \\ 0 & 2 \end{bmatrix}$与$\begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix}$的乘积。结果是对称矩阵吗？
:::

::: exercise exr:powers {level=1}
1. 对$A = \begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}$计算$A^2$和$A^3$，猜测$A^n$，并用数学归纳法证明你的猜测。
2. 对$D = \begin{bmatrix} 2 & 0 \\ 0 & -1 \end{bmatrix}$计算$D^n$。
3. 对@sec:matrices-as-maps中的旋转$R = R_{90}$，计算$R^2$和$R^4$，并说明它们对平面做了什么。
4. 找出一个$2 \times 2$矩阵$N \neq 0$，满足$N^2 = 0$。
:::

::: exercise exr:geometric-maps {level=2}
已知$\mathbf{e}_1$和$\mathbf{e}_2$的像，求平面中每个变换的矩阵。

1. 在$y$轴上的反射。
2. 旋转$45^\circ$。
3. 投影到直线$y = x$上，使每个点都投影到直线上离它最近的点。
4. 关于直线$y = x$的反射，接着是旋转$90^\circ$。把矩阵写成乘积并计算，再说出这是什么变换。
5. 设$P$为第 3 部分的矩阵。证明$P^2 = P$，并画一幅图来说明。
:::

::: exercise exr:commuting {level=2}
1. 求所有$2 \times 2$矩阵$B$，满足对$A = \begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}$有$AB = BA$。
2. 求所有$2 \times 2$矩阵$B$，满足对$D = \begin{bmatrix} 1 & 0 \\ 0 & 2 \end{bmatrix}$有$DB = BD$。
3. 证明：与每个$2 \times 2$矩阵都可交换的$2 \times 2$矩阵是单位矩阵的倍数$cI$。
:::

::: exercise exr:block-triangular-inverse {level=2}
1. 设$A$和$D$为可逆方阵。利用@prop:block-product检验@eq:block-triangular-inverse：按两种顺序把块矩阵与所给的逆矩阵相乘。
2. 用这个公式求下列矩阵的逆：
$$ M = \begin{bmatrix} 1 & 1 & 1 & 0 \\ 0 & 1 & 2 & 1 \\ 0 & 0 & 1 & 0 \\ 0 & 0 & 0 & 1 \end{bmatrix} . $$
3. 求块下三角矩阵$\begin{bmatrix} A & 0 \\ C & D \end{bmatrix}$的逆矩阵，其中$A$和$D$都可逆。
:::

::: exercise exr:counting-walks {level=2}
取有四个顶点的路径，边为$1$-$2$、$2$-$3$和$3$-$4$。

1. 写出它的邻接矩阵 $A$，并计算 $A^2$ 和 $A^3$。
2. 列出从顶点 1 到顶点 2、长度为 3 的途径，并与$A^3$比较。
3. 证明：对任何图，$(A^2)_{ii}$都是顶点$i$的度数。
4. 解释为什么当$k + i + j$为奇数时，这条路径满足$(A^k)_{ij} = 0$。
:::

::: exercise exr:translation-trick {level=2}
把平面中的点$(x, y)$表示为$\mathbb{R}^3$中的向量$(x, y, 1)$。对于数$a$和$b$，设
$$ T(a, b) = \begin{bmatrix} 1 & 0 & a \\ 0 & 1 & b \\ 0 & 0 & 1 \end{bmatrix} . $$

1. 证明$T(a, b)$将$(x, y, 1)$映射到$(x + a, y + b, 1)$，因此它使平面沿向量$(a, b)$平移。
2. 证明$T(a, b)T(c, d) = T(a + c, b + d)$，并求$T(a, b)$的逆。
3. 对于$2 \times 2$矩阵$M$，设$\hat M$为$3 \times 3$块矩阵$\begin{bmatrix} M & \mathbf{0} \\ \mathbf{0}^{\mathsf T} & 1 \end{bmatrix}$。证明$\hat M$在$(x, y)$上按$M$作用，并保持最后一个元素为 1。
4. 绕点$(1, 0)$旋转$90^\circ$的变换是：“把$(1, 0)$移到原点，旋转，再移回去”。把它的矩阵写成三个矩阵的乘积，计算这个矩阵，并验证它使$(1, 0)$保持不变。
:::

::: exercise exr:symmetric-split {level=2}
1. 设$A$为一个方阵。证明$S = \tfrac12 (A + A^{\mathsf T})$是对称矩阵，$K = \tfrac12 (A - A^{\mathsf T})$是反对称矩阵，且$A = S + K$。
2. 证明这个分解是唯一的：若$A = S' + K'$，且$S'$是对称矩阵、$K'$是反对称矩阵，则$S' = S$且$K' = K$。
3. 用这种方法把$\begin{bmatrix} 1 & 2 \\ 4 & 3 \end{bmatrix}$分解。
4. 证明：对每个反对称矩阵$K$和每个向量$\mathbf{x}$，都有$\mathbf{x}^{\mathsf T}K\mathbf{x} = 0$。由此推出$\mathbf{x}^{\mathsf T}A\mathbf{x} = \mathbf{x}^{\mathsf T}S\mathbf{x}$。
:::

::: exercise exr:one-sided-inverse-proof {level=3 lean=true}
从@cor:more-unknowns证明@thm:one-sided-inverse，不使用简化行阶梯形。设$A$和$B$是$n \times n$矩阵，且$AB = I$。

1. 证明$B\mathbf{x} = \mathbf{0}$仅对$\mathbf{x} = \mathbf{0}$成立。
2. 设$\mathbf{y}$是$\mathbb{R}^n$中的向量。把@cor:more-unknowns应用于$n \times (n + 1)$矩阵$[\,B \;\, \mathbf{y}\,]$，并证明对某个$\mathbf{z}$有$\mathbf{y} = B\mathbf{z}$。
3. 推出对每个$\mathbf{y}$都有$BA\mathbf{y} = \mathbf{y}$，因此$BA = I$。
:::

::: exercise exr:nilpotent {level=3}
一个方阵$N$称为幂零矩阵，如果对某个$k \geq 1$有$N^k = 0$。

1. 证明当$N^k = 0$时，$(I - N)(I + N + N^2 + \dots + N^{k-1}) = I$。因此$I - N$可逆。
2. 求$N = \begin{bmatrix} 0 & 1 & 2 \\ 0 & 0 & 3 \\ 0 & 0 & 0 \end{bmatrix}$的$(I - N)^{-1}$。
3. 证明每个对角元素为零的$n \times n$上三角矩阵都满足$N^n = 0$。
4. 证明幂零矩阵不可逆。
:::

::: exercise exr:second-difference-lu {level=3}
设$K_n$是@sec:lu中的$n \times n$二阶差分矩阵，它的对角元素为 2，紧邻对角线的元素为$-1$。

1. 用归纳法对$k$证明：对$K_n$进行消元不需要交换行，第$k$个主元是$\tfrac{k+1}{k}$，第$k + 1$行的乘数是$-\tfrac{k}{k+1}$。
2. 推出$L$和$U$具有@fig:lu-pattern的形式，并且各主元的乘积是$n + 1$。
3. 验证$K_3$的逆是$\tfrac14 \begin{bmatrix} 3 & 2 & 1 \\ 2 & 4 & 2 \\ 1 & 2 & 3 \end{bmatrix}$，并且它的每个元素都不为零。
:::

::: exercise exr:triangular-products {level=3}
1. 证明两个$n \times n$下三角矩阵的乘积是下三角矩阵，并且两个单位下三角矩阵的乘积仍是单位下三角矩阵。
2. 证明单位下三角矩阵可逆，并且它的逆也是单位下三角矩阵。
3. 对对角元素非零的上三角矩阵，证明同样的结论。
4. 证明既是单位下三角矩阵又是上三角矩阵的矩阵是$I$。结合第 1 至第 3 部分，就完成了@thm:lu中唯一性的证明。
:::

::: exercise exr:trace-ab {level=3}
方阵$A$的迹$\operatorname{tr} A$是它的对角元素之和。

1. 证明：对于$m \times n$矩阵$A$和$n \times m$矩阵$B$，有$\operatorname{tr}(AB) = \operatorname{tr}(BA)$，即使$AB$和$BA$的大小不同也成立。
2. 证明没有两个$n \times n$矩阵满足$AB - BA = I$。
3. 找出$2 \times 2$矩阵$A$、$B$、$C$，使$\operatorname{tr}(ABC) \neq \operatorname{tr}(ACB)$。所以，迹并不允许所有改变相乘顺序的做法。
:::

::: exercise exr:strassen {level=4 compute=true source=strassen1969}
1969 年，Volker Strassen 发现两个$2 \times 2$矩阵可以只用 7 次乘法相乘，而不需要 8 次乘法[@strassen1969]。设$A$和$B$为$2 \times 2$，并设
$$ \begin{aligned} M_1 &= (a_{11} + a_{22})(b_{11} + b_{22}), & M_2 &= (a_{21} + a_{22})\,b_{11}, & M_3 &= a_{11}(b_{12} - b_{22}), \\ M_4 &= a_{22}(b_{21} - b_{11}), & M_5 &= (a_{11} + a_{12})\,b_{22}, & M_6 &= (a_{21} - a_{11})(b_{11} + b_{12}), \\ M_7 &= (a_{12} - a_{22})(b_{21} + b_{22}) . \end{aligned} $$

1. 证明$AB = \begin{bmatrix} M_1 + M_4 - M_5 + M_7 & M_3 + M_5 \\ M_2 + M_4 & M_1 - M_2 + M_3 + M_6 \end{bmatrix}$。验证证明中从未使用$xy = yx$，所以当元素是大小相同的方块时，这些公式仍然成立。
2. 对于$n = 2^k$，把公式用于大小为$n/2$的块，并在每个块乘积内再次使用这些公式。证明两个$n \times n$矩阵的乘积需要$7^k = n^{\log_2 7}$次数的乘法，其中$\log_2 7 \approx 2.807$。
3. 每一步还要做 18 次块的加法。证明总运算次数至多是$n^{\log_2 7}$的常数倍。
4. 编写一个程序：当块较大时使用这些公式，当大小小于$s$时使用@alg:matrix-product。通过实验，在你的计算机上找出最佳的$s$，以及程序从多大的$n$开始比@alg:matrix-product更快。还要用随机元素测量与直接乘积相比的最大误差。
:::

::: exercise exr:band-lu-count {level=4 source=golubvanloan2013}
一个$n \times n$矩阵$A$，如果对$|i - j| > w$都有$a_{ij} = 0$，就说它的带宽为$w$。假设对$A$进行消元不需要交换行。

1. 证明$L$和$U$保持带状性质：对$i - j > w$有$l_{ij} = 0$，对$j - i > w$有$u_{ij} = 0$。
2. 在@alg:lu中，当跳过带状区域外的元素时，计算消去操作的次数。当$w$远小于$n$时，该次数约为$2nw^2$。对于三对角情形$w = 1$，因式分解及两次三角求解总共约需$8n$次运算。
3. 现在允许交换行来进行部分主元选取。用一个$w = 1$的例子说明，$U$在它的主对角线上方可以有两条非零对角线。解释为什么它不会超过$2w$条。

戈卢布与范·洛恩在[@golubvanloan2013, 第4.3节]中讨论了带状矩阵及其相关计数。
:::

## 谈谈它

- 向朋友解释：为什么两张平面上的映射——一个是旋转，一个是剪切——通常使$AB$和$BA$不同。在方格纸上画一座房子，按两种顺序各操作一遍。
- 与同伴讨论：为什么乘积的逆会颠倒顺序，$(AB)^{-1} = B^{-1}A^{-1}$。你先穿袜子，再穿鞋子；脱的时候是什么顺序？
- 教别人理解：矩阵会移动平面上的每个点。画一个网格和一幅小图，让对方选一个$2 \times 2$矩阵，再一起画出变换后的图。
- 一个小项目：邀请一组朋友，记录谁认识谁，用邻接矩阵表示。用程序计算$A^2$和$A^3$，找出拥有最多共同朋友的两个人。将结果展示给小组，如果大家不希望透露姓名，则可省略名字。
