---
title: 答案与解法
---

## 自我检测

::: answer chk:axioms
1. 直线$y = 2x$是封闭的：$(a, 2a) + (b, 2b) = (a + b, 2(a + b))$，并且$c(a, 2a) = (ca, 2(ca))$。直线$y = 2x + 1$不是封闭的：$(0, 1) + (0, 1) = (0, 2)$不在它上面，$0(0, 1) = (0, 0)$也不在它上面。
2. 由规则1和规则4，$(-\mathbf{v}) + \mathbf{v} = \mathbf{v} + (-\mathbf{v}) = \mathbf{0}$。所以$\mathbf{v}$加上$-\mathbf{v}$得$\mathbf{0}$。再把@prop:zero-unique的第2部分用于向量$-\mathbf{v}$，得$\mathbf{v} = -(-\mathbf{v})$。
3. 规则 1、2、5、6 和 7 成立。每个和$(x, y) \oplus \mathbf{z}$的第二个分量都是 0，所以当$y \neq 0$时，不存在零向量，因此规则 3 和 4 不成立。规则 8 也不成立：$(1 + 1)(0, 1) = (0, 2)$，而$1(0, 1) \oplus 1(0, 1) = (0, 0)$。
:::

::: answer chk:examples
1. $2 - 2x + 2x^3 - 3x + 3x^2 = 2 - 5x + 3x^2 + 2x^3$，其中系数为$(2, -5, 3, 2)$。
2. 定义在$\{a, b\}$上的函数由它的两个值$(f(a), f(b))$确定，运算分别作用于每个值。因此，$\mathcal{F}(S)$其实就是$\mathbb{R}^2$。
3. 取权重$\alpha$和$\beta$，前两项给出$0\alpha + 2\beta = 1$和$\alpha + \beta = 3$，所以$\beta = \tfrac12$和$\alpha = \tfrac52$。两边都满足@eq:fibonacci-rule，且前两项相同，所以每一项都相同。
:::

::: answer chk:subspaces
1. 平面$x + y + z = 0$是子空间，它是$\begin{bmatrix} 1 & 1 & 1 \end{bmatrix}$的零空间。平面$x + y + z = 1$不包含$\mathbf{0}$。集合$xyz = 0$包含$(1, 1, 0)$和$(0, 0, 1)$，但不包含它们的和$(1, 1, 1)$。
2. 是的。零矩阵的迹是 0，$A + B$的迹是$\operatorname{tr} A + \operatorname{tr} B$，$cA$的迹是$c \operatorname{tr} A$。
3. 条件$p(0) = p(1)$是齐次方程$p(0) - p(1) = 0$，因此它构成一个子空间。条件$p(0) = 1$不是：零多项式不满足该条件。
:::

::: answer chk:span
1. $a(1, 0, 1) + b(0, 1, 1) = (a, b, a + b)$。代入$a = 1$和$b = 2$，得到$(1, 2, 3)$，所以是的。
2. 是的。$a(1 + x) + b(1 - x) = (a + b) + (a - b)x$等于$c_0 + c_1x$，其中$a = \tfrac12(c_0 + c_1)$，$b = \tfrac12(c_0 - c_1)$。特别地，$x = \tfrac12(1 + x) - \tfrac12(1 - x)$。
3. 这些组合是 $\begin{bmatrix} a & b \\ b & c \end{bmatrix}$，因此这三个矩阵张成对称 $2 \times 2$ 矩阵。
:::

::: answer chk:column-null
1. $N(A)$是直线$\operatorname{span}((-1, 1))$，即$y = -x$；$C(A)$是直线$\operatorname{span}((1, 1))$，即$y = x$。
2. $N(A) = \{\mathbf{0}\}$，因为$A\mathbf{x} = \mathbf{0}$给出$\mathbf{x} = A^{-1}\mathbf{0} = \mathbf{0}$；$C(A) = \mathbb{R}^n$，因为对于每个$\mathbf{b}$，$\mathbf{x} = A^{-1}\mathbf{b}$都给出了$A\mathbf{x} = \mathbf{b}$的解。
3. 不：$2 - 3 + 4 = 3 \neq 0$。
:::

::: answer chk:sums
1. $x$轴在平面$z = 0$内。所以$U + W = W$，并且$U \cap W = U$。这不是直和，因为$U \cap W \neq \{\mathbf{0}\}$。
2. 每个$p$都可以写成$p(0) + (p - p(0))$，即一个常数加上一个在 0 处取值为 0 的多项式。在 0 处取值为$c = 0$的常数$c$只能是零多项式，所以$U \cap W = \{0\}$，并且$\mathcal{P}_2 = U \oplus W$。
3. $(3, 1) = (x - y)(1, 0) + y(1, 1)$，其中$x = 3$，$y = 1$：两部分是$(2, 0)$和$(1, 1)$。
:::

::: answer chk:fields
1. $(1, 1, 0) + (0, 1, 1) = (1, 0, 1)$和$(1, 0, 1) + (1, 0, 1) = (0, 0, 0)$成立。
2. $\{000, 111\}$是子空间：它包含$000$，并且$111 + 111 = 000$。集合$\{000, 100, 010\}$不是，因为$100 + 010 = 110$不在其中。
3. 这些数据分别放到位置 3、5、6、7，得到$0, 0, 0, 1$和$c_1 = c_2 = c_4 = 1$，所以码字是$1101001$。如果第 2 位改变，收到的词$1001001$在位置 1、4、7 处都是 1，校验子是第 1、4、7 列之和，即$(0, 1, 0)$，也就是数字 2。
:::

## 练习题

::: solution exr:which-subspaces
1. 这是一个子空间：它是$\begin{bmatrix} 1 & -2 & 0 \\ 0 & 0 & 1 \end{bmatrix}$的零空间，即由$(2, 1, 0)$张成的直线。
2. 不是子空间。它是直线$y = x$和$y = -x$的并集，而$(1, 1) + (1, -1) = (2, 0)$不在其中任何一条上。条件 2 不成立。
3. 这是一个子空间：它是$\begin{bmatrix} 1 & -1 & 3 \end{bmatrix}$的零空间。
4. 不是子空间。它含有$(1, 0)$和$(0, -1)$，但不含$(1, -1)$。条件 2 不成立；条件 1 和条件 3 成立。
5. 这是一个子空间。每个条件都是关于系数的齐次线性方程，因此各条件都给出一个子空间，这个集合是这些子空间的交集（@prop:sum-intersection）。
:::

::: solution exr:span-membership
1. $a(1, 0, 1) + b(1, 1, 2) = (a + b, b, a + 2b)$。对于$(3, 1, 5)$，前两个分量给出$b = 1$和$a = 2$，于是$a + 2b = 4 \neq 5$，因此它不在张成空间中。对于$(1, 2, 3)$，前两个分量给出$b = 2$和$a = -1$，于是$a + 2b = 3$：它在张成空间中，因为$-(1, 0, 1) + 2(1, 1, 2)$。
2. $a(1 + x) + b(x - x^2) + c(1 + x^2) = (a + c) + (a + b)x + (c - b)x^2$。方程$a + c = 2$、$a + b = 3$、$c - b = -1$对每个$t$都有解$a = t$、$b = 3 - t$、$c = 2 - t$。所以这个多项式在张成空间中，例如可以写成$3(x - x^2) + 2(1 + x^2)$，其中$t = 0$。权重不唯一，因为$1 + x^2 = (1 + x) - (x - x^2)$；第 5 章会研究这个问题。
3. $(x, y) = \tfrac12(x + y)(1, 1) + \tfrac12(x - y)(1, -1)$.
:::

::: solution exr:axioms-check
1. 加法和零向量都沿用$\mathbb{R}^2$的，所以规则 1 到 4 成立；又因为$1 \ge 0$，规则 5 成立。规则 7 成立：当$c < 0$时，两边都是$\mathbf{0}$。规则 6 不成立：$((-1)(-1)) \odot \mathbf{v} = \mathbf{v}$，但$(-1) \odot ((-1) \odot \mathbf{v}) = \mathbf{0}$。规则 8 不成立：$(1 + (-1)) \odot \mathbf{v} = \mathbf{0}$，但$1 \odot \mathbf{v} + (-1) \odot \mathbf{v} = \mathbf{v}$。
2. 零向量是 1，因为$x \oplus 1 = x$；而$x$的负向量是$1/x$，因为$x \oplus (1/x) = 1$。正数之和$xy$和正数的幂$x^c$都是正数。八条规则就是法则$xy = yx$、$(xy)z = x(yz)$、$x \cdot 1 = x$、$x \cdot (1/x) = 1$、$x^1 = x$、$x^{cd} = (x^d)^c$、$(xy)^c = x^cy^c$和$x^{c+d} = x^cx^d$。它们都成立，所以$V$是向量空间。
3. 零向量是$-1$，因为$x \oplus (-1) = x$；而$x$的负向量是$-x - 2$。令$\varphi(x) = x + 1$。则$\varphi(x \oplus y) = \varphi(x) + \varphi(y)$和$\varphi(c \odot x) = c\varphi(x)$，所以平移 1 之后，新运算就是通常的运算。每条规则都由实数上的同一规则推出；例如$(c + d) \odot x = (c + d)x + c + d - 1 = (c \odot x) \oplus (d \odot x)$。因此它是向量空间。
:::

::: solution exr:null-column-small
1. $\operatorname{rref}(A) = \begin{bmatrix} 1 & 2 \\ 0 & 0 \end{bmatrix}$，且$\mathbf{s} = (-2, 1)$。$C(A)$是经过$(1, 3)$的直线，方程为$3b_1 - b_2 = 0$。
2. $A$已经是最简形，其中$x_3$是自由变量，$\mathbf{s} = (1, -2, 1)$。有两个主元，所以$C(A) = \mathbb{R}^2$，没有其他方程。
3. 两列都有主元，所以$N(A) = \{\mathbf{0}\}$，没有特解。对$[A \mid \mathbf{b}]$消元，最后一行变为$0 = b_1 - 2b_2 + b_3$，即平面$C(A)$的方程。
:::

::: solution exr:f2-arithmetic
1. $(1, 0, 1, 1) + (1, 1, 0, 1) = (0, 1, 1, 0)$。张成空间是$\{0000, 1100, 0110, 1010\}$。
2. 加法：$0 + a = a$，$1 + 1 = 2$，$1 + 2 = 0$，$2 + 2 = 1$。乘法：$0a = 0$，$1a = a$，$2 \cdot 2 = 1$。逆元是$1^{-1} = 1$和$2^{-1} = 2$。其他规则成立，因为它们在整数中成立，而和或积的余数只取决于各数的余数，例如$\mathbb{F}_2$。
3. 共有$3^2 = 9$个向量。过原点的每条直线都是$\{\mathbf{0}, \mathbf{v}, 2\mathbf{v}\}$，含有两个非零向量；8 个非零向量分布在$8/2 = 4$条直线上。
:::

::: solution exr:sum-intersection-small
1. $(x, y, z) = (x, y - z, 0) + z(0, 1, 1)$，所以$U + W = \mathbb{R}^3$。若$t(0, 1, 1)$是$U$中的向量，则$t = 0$，所以$U \cap W = \{\mathbf{0}\}$，并且$\mathbb{R}^3 = U \oplus W$。
2. $W'$是平面$x - y + z = 0$。$U + W' = \mathbb{R}^3$，因为它包含$U$和$(0, 1, 1)$。$U \cap W'$由$z = 0$和$x = y$确定，即由$(1, 1, 0)$张成的直线。这个和不是直和。
:::

::: solution exr:null-column-space
1. 由$R_2 \to R_2 - 2R_1$、$R_3 \to R_3 - 3R_1$和$R_3 \to R_3 - R_2$得到$\operatorname{rref}(A) = \begin{bmatrix} 1 & 2 & 0 & 3 \\ 0 & 0 & 1 & -2 \\ 0 & 0 & 0 & 0 \end{bmatrix}$。特解是$\mathbf{s}_1 = (-2, 1, 0, 0)$和$\mathbf{s}_2 = (-3, 0, 2, 1)$，并且$N(A) = \operatorname{span}(\mathbf{s}_1, \mathbf{s}_2)$。
2. $C(A) = \operatorname{span}((1, 2, 3), (0, 1, 1))$，即主元列。对$[A \mid \mathbf{b}]$做同样的步骤，得到$0 = -b_1 - b_2 + b_3$，所以$C(A)$是平面$b_1 + b_2 - b_3 = 0$。
3. $(1, 3, 4)$通过，因为$1 + 3 - 4 = 0$；而$(1, 3, 5)$不通过。对于$(1, 3, 4)$，约化增广矩阵的最后一列是$(1, 1, 0)$，所以算法返回$\mathbf{x} = (1, 0, 1, 0)$，并且$A\mathbf{x} = \mathbf{a}_1 + \mathbf{a}_3 = (1, 3, 4)$。全部解是$(1, 0, 1, 0) + c_1\mathbf{s}_1 + c_2\mathbf{s}_2$。
:::

::: solution exr:recurrence-subspace
1. 零序列满足这个规则。如果$\mathbf{a}$和$\mathbf{b}$都满足，那么$a_{k+2} + b_{k+2} = (a_{k+1} + b_{k+1}) + 2(a_k + b_k)$和$ca_{k+2} = ca_{k+1} + 2ca_k$也满足。所以由@thm:subspace-test，$W$是子空间。
2. $(1, r, r^2, \dots)$满足的规则是$r^{k+2} = r^{k+1} + 2r^k$。取$k = 0$时，这成为$r^2 = r + 2$，所以$r = 2$或$r = -1$；此时每个方程都是第一个方程的$r^k$倍。
3. $W$中的序列由$a_0$和$a_1$唯一确定，因为递推规则会依次给出其余各项。组合$\alpha(2^k) + \beta((-1)^k)$满足$a_0 = \alpha + \beta = 0$和$a_1 = 2\alpha - \beta = 3$，所以$\alpha = 1$且$\beta = -1$。因此$a_k = 2^k - (-1)^k$，从而得到$0, 3, 3, 9, 15, \dots$。
:::

::: solution exr:matrix-subspaces
记$E_{ij}$为第$(i, j)$个位置是 1、其余位置是 0 的矩阵。

1. 一个由$E_{11}$、$E_{12} + E_{21}$和$E_{22}$张成的子空间。
2. 这是一个子空间，因为取迹保持加法和数乘。它由$E_{11} - E_{22}$、$E_{12}$和$E_{21}$张成。
3. 一个由$E_{11}$、$E_{12}$和$E_{22}$张成的子空间。
4. 不是子空间：零矩阵不可逆。
5. 不是子空间：$E_{12}^2 = 0$和$E_{21}^2 = 0$，但$(E_{12} + E_{21})^2 = I$。
6. 这是一个子空间：如果$AB = BA$和$A'B = BA'$，则$(A + A')B = B(A + A')$和$(cA)B = B(cA)$。取$B = I + E_{12}$时，条件变成$AE_{12} = E_{12}A$，即$\begin{bmatrix} 0 & a_{11} \\ 0 & a_{21} \end{bmatrix} = \begin{bmatrix} a_{21} & a_{22} \\ 0 & 0 \end{bmatrix}$。所以$a_{21} = 0$且$a_{11} = a_{22}$，该子空间由$I$和$E_{12}$张成。
:::

::: solution exr:function-subspaces
1. 一个子空间：在点 0 处满足$0 + 0 = 0$和$c \cdot 0 = 0$。
2. 不是子空间：零函数不满足条件。
3. 子空间：条件是线性的，零函数满足该条件。
4. 不是子空间：其中包含常数 1，而$-1$乘以它却不在其中。
5. 一个子空间：和仅在$f$或$g$非零的点处非零，且这样的点是有限个。
6. 不是子空间：其中包含常数 1，而$2$乘以它却不在其中。
:::

::: solution exr:even-odd
1. $f$具有偶部$2x^2 + 5$和奇部$x^3 - x$。对于$g$，$g(-x) = 1/(1 + x)$，因此偶部是$\tfrac12\left(\frac{1}{1 - x} + \frac{1}{1 + x}\right) = \frac{1}{1 - x^2}$，奇部是$\frac{x}{1 - x^2}$。
2. 设$p = a_0 + a_1x + \dots + a_nx^n$。则$p(x) - p(-x) = 2\sum_{k \text{ odd}} a_kx^k$。所以$p$是偶函数当且仅当它的奇次系数全为 0，这时它是偶次幂的组合。同样，奇多项式是奇次幂的组合。只有零多项式同时是偶多项式和奇多项式，而$p$等于它的偶次项与奇次项之和，所以$\mathcal{P}_n$是直和。
3. 这两个集合是$N(P - I)$和$N(P + I)$，所以它们是子空间。每个$\mathbf{v}$都等于$\tfrac12(\mathbf{v} + P\mathbf{v}) + \tfrac12(\mathbf{v} - P\mathbf{v})$，而$P$保持第一部分不变，并把第二部分变成它的相反向量，因为$P^2 = I$。满足$P\mathbf{v} = \mathbf{v} = -\mathbf{v}$的向量是$\mathbf{0}$。对于$(1, 2, 3, 4)$，两部分是$(2.5, 2.5, 2.5, 2.5)$和$(-1.5, -0.5, 0.5, 1.5)$。
:::

::: solution exr:negatives-from-axioms
1. 假设$c\mathbf{v} = \mathbf{0}$和$c \neq 0$。那么由规则5、6和@prop:scalar-rules可得$\mathbf{v} = 1\mathbf{v} = (c^{-1}c)\mathbf{v} = c^{-1}(c\mathbf{v}) = c^{-1}\mathbf{0} = \mathbf{0}$。
2. 由规则8和@prop:scalar-rules可得$c\mathbf{v} + (-c)\mathbf{v} = (c + (-c))\mathbf{v} = 0\mathbf{v} = \mathbf{0}$，所以由@prop:zero-unique的第2部分可得$(-c)\mathbf{v} = -(c\mathbf{v})$。由规则7和4可得$c\mathbf{v} + c(-\mathbf{v}) = c(\mathbf{v} + (-\mathbf{v})) = c\mathbf{0} = \mathbf{0}$，所以也可得$c(-\mathbf{v}) = -(c\mathbf{v})$。
3. 在等式两边都加上$-\mathbf{w}$。由规则2、4和3，左边变为$\mathbf{u} + (\mathbf{w} + (-\mathbf{w})) = \mathbf{u} + \mathbf{0} = \mathbf{u}$，右边变为$\mathbf{v}$。
4. 由$c\mathbf{v} = d\mathbf{v}$，在两边都加上$-(d\mathbf{v}) = (-d)\mathbf{v}$：由规则8得$(c - d)\mathbf{v} = \mathbf{0}$。因为$\mathbf{v} \neq \mathbf{0}$，由第1部分得$c - d = 0$。
:::

::: hint exr:union-of-two
第 1 问，假设两个子空间互不包含。取$\mathbf{u}$属于$U$但不属于$W$，再取$\mathbf{w}$属于$W$但不属于$U$。想想$\mathbf{u} + \mathbf{w}$可能落在哪里。如果它属于$U$，那么$\mathbf{w} = (\mathbf{u} + \mathbf{w}) - \mathbf{u}$也属于这个子空间。第 2 问，$V$本身就是子空间，可以套用第 1 问。第 3 问用@prop:sum-intersection。Lean 库中前两问的证明分别是`Math3.A1.union_isSubspace_iff`和`Math3.A1.union_ne_univ`。
:::

::: hint exr:hamming-distance
对于第1部分，当且仅当两个码字在该位置不同时，位置$\mathbf{u} + \mathbf{v}$的值为1。对于第2部分，重量为1的码字$\mathbf{e}_j$的$H\mathbf{e}_j$等于列$j$，该列不为零；重量为2的码字$\mathbf{e}_i + \mathbf{e}_j$给出两列之和。对于第3部分，两个码字之和仍是码字，因为该码是一个子空间。重量分别为0、3、4和7的码字各有1个、7个、7个和1个。
:::

::: hint exr:same-null-space
对于第1部分，用$E^{-1}$乘$EA\mathbf{x} = \mathbf{0}$，并回想第三章中对于初等矩阵的乘积$E$有$\operatorname{rref}(A) = EA$。对于第2部分，$AB\mathbf{x} = A(B\mathbf{x})$。对于第3部分，将第2部分应用于$(AB)B^{-1}$，并尝试$A = I$和$B = 0$。对于第4部分，$A^{\mathsf T}A\mathbf{x} = \mathbf{0}$给出$\lVert A\mathbf{x} \rVert^2 = 0$。
:::

::: hint exr:subspaces-of-plane
对于第1部分，使用@thm:subspace-test的条件3。对于第2部分，以$\mathbf{v}$和$\mathbf{w}$为列的矩阵是可逆的，所以每个$\mathbf{b}$都是$\mathbf{v}$和$\mathbf{w}$的线性组合，并且这个线性组合属于$S$。
:::

::: hint exr:finite-union
对$k$用数学归纳法。如果$k + 1$个向量$\mathbf{w} + t\mathbf{u}$和$\mathbf{w} + t'\mathbf{u}$中有两个落在同一个$U_i$里，它们的差$(t - t')\mathbf{u}$也落在里面，所以$\mathbf{u}$在$U_i$中，于是$\mathbf{w}$也在$U_i$中。当$i = 1$时，第一个结论不成立；当$i \ge 2$时，第二个结论不成立。这个证明需要$k + 1$个不同的标量，而$\mathbb{F}_2$只有两个。在$F^2$中，过原点的每条直线都包含$q^2 - 1$个非零向量中的$q - 1$个，并且每个非零向量都落在一条这样的直线上。
:::

::: hint exr:fibonacci-space
对于第2部分，这些数是$r^2 = r + 1$的根，即$\varphi$和$\psi$，而权重来自$F_0 = 0$和$F_1 = 1$。对于第3部分，一个`float64`约有16位有效数字。计算所得的$\varphi^k / \sqrt5$的相对误差保持在$10^{-16}$附近，所以它的绝对误差随$F_k$增大，并在$F_k$约有15位时超过$\tfrac12$。按平时使用库函数求幂的方式，舍入后的公式首次在$k = 71$处失效，此时$F_{71} = 308061521170129$，而公式给出的值多1。对于第4部分，$\lvert \psi \rvert < 1$，所以$\psi^k$趋于0。
:::
