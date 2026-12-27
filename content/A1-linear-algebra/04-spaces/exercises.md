---
title: 练习
---

::: exercise exr:which-subspaces {level=1}
下列哪些集合是子空间？对每一个集合，证明它满足@thm:subspace-test，或指出它不满足的条件，并给出一个例子。

1. $\mathbb{R}^3$中满足$x = 2y$且$z = 0$的向量$(x, y, z)$。
2. $\mathbb{R}^2$中满足$x^2 = y^2$的向量$(x, y)$。
3. $\mathbb{R}^3$中满足$x - y + 3z = 0$的向量$(x, y, z)$。
4. $\mathbb{R}^2$中满足$xy \ge 0$的向量$(x, y)$。
5. $\mathcal{P}_3$中满足$p(2) = 0$和$p(-2) = 0$的多项式$p$。
:::

::: exercise exr:span-membership {level=1}
1. $(3, 1, 5)$在$(1, 0, 1)$和$(1, 1, 2)$张成的空间里吗？$\mathbb{R}^3$中的$(1, 2, 3)$呢？
2. $2 + 3x - x^2$在$\mathcal{P}_2$中由$1 + x$、$x - x^2$和$1 + x^2$张成的空间里吗？如果在，请找出相应的权重。
3. 证明$(1, 1)$和$(1, -1)$张成$\mathbb{R}^2$。
:::

::: exercise exr:axioms-check {level=1}
1. 在集合$\mathbb{R}^2$上，保持通常的加法，对$c \ge 0$定义$c \odot (x, y) = (cx, cy)$，对$c < 0$定义$c \odot (x, y) = (0, 0)$。八条规则中有哪些不成立？
2. 在正实数集合$V$上，定义和$x \oplus y = xy$与数乘$c \odot x = x^c$。求零向量与$x$的负向量，并检查八条规则。$V$是向量空间吗？
3. 在集合$\mathbb{R}$上，定义$x \oplus y = x + y + 1$和$c \odot x = cx + c - 1$。求零向量，并判断带有这两种运算的$\mathbb{R}$是不是向量空间。
:::

::: exercise exr:null-column-small {level=1}
对每个矩阵，找出张成$N(A)$的特解，以及$C(A)$的方程。

1. $A = \begin{bmatrix} 1 & 2 \\ 3 & 6 \end{bmatrix}$.
2. $A = \begin{bmatrix} 1 & 0 & -1 \\ 0 & 1 & 2 \end{bmatrix}$.
3. $A = \begin{bmatrix} 1 & 1 \\ 1 & 2 \\ 1 & 3 \end{bmatrix}$.
:::

::: exercise exr:f2-arithmetic {level=1}
1. 在$\mathbb{F}_2^4$中计算$(1, 0, 1, 1) + (1, 1, 0, 1)$，并列出$\operatorname{span}((1, 1, 0, 0), (0, 1, 1, 0))$的四个向量。
2. 写出$\mathbb{F}_3 = \{0, 1, 2\}$（除以 3 所得的余数）的加法表和乘法表。求出每个非零元素的逆元，并得出$\mathbb{F}_3$是一个域。
3. $\mathbb{F}_3^2$有多少个向量？它有多少条过原点的直线？
:::

::: exercise exr:sum-intersection-small {level=1}
在$\mathbb{R}^3$中，令$U = \operatorname{span}((1, 0, 0), (0, 1, 0))$和$W = \operatorname{span}((0, 1, 1))$。

1. 求 $U + W$ 和 $U \cap W$。和是否是直和？
2. 现在令 $W' = \operatorname{span}((1, 1, 0), (0, 1, 1))$。求 $U + W'$ 和 $U \cap W'$。
:::

::: exercise exr:null-column-space {level=2}
设 $A = \begin{bmatrix} 1 & 2 & 0 & 3 \\ 2 & 4 & 1 & 4 \\ 3 & 6 & 1 & 7 \end{bmatrix}$。

1. 求$\operatorname{rref}(A)$和特解。把$N(A)$写成张成形式。
2. 把$C(A)$写成$A$的两列的张成，并求出它满足的方程$\alpha b_1 + \beta b_2 + \gamma b_3 = 0$。
3. 判断@alg:column-space-test是否使得$(1, 3, 4)$和$(1, 3, 5)$位于$C(A)$中。对于其中成立的情况，给出$A\mathbf{x} = \mathbf{b}$的一个解，然后给出所有解。
:::

::: exercise exr:recurrence-subspace {level=2}
设$W$为满足$a_{k+2} = a_{k+1} + 2a_k$对所有$k \ge 0$成立的序列$(a_0, a_1, a_2, \dots)$的集合。

1. 证明$W$是序列空间的一个子空间。
2. 找出使数列$(1, r, r^2, r^3, \dots)$属于$W$的数$r$。
3. 把$W$写成第 2 问中两个数列的组合，其中$a_0 = 0$、$a_1 = 3$。然后给出$a_k$的公式。
:::

::: exercise exr:matrix-subspaces {level=2}
下列哪些$2 \times 2$矩阵的集合是$\mathbb{R}^{2 \times 2}$的子空间？每个答案都要给出理由，并对每个子空间列出一组张成它的矩阵。

1. 对称矩阵。
2. 迹满足$a_{11} + a_{22} = 0$的矩阵。
3. 上三角矩阵。
4. 可逆矩阵。
5. 满足$A^2 = 0$的矩阵$A$。
6. 对固定矩阵$B = \begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}$，满足$AB = BA$的矩阵$A$。
:::

::: exercise exr:function-subspaces {level=2}
哪些集合是$\mathcal{F}(\mathbb{R})$的子空间？为每个答案给出理由。

1. 满足$f(0) = 0$的函数$f$。
2. 满足$f(0) = 1$的函数$f$。
3. 对所有$x$都满足$f(x + 1) = f(x)$的函数$f$。
4. 对所有$x$都满足$f(x) \ge 0$的函数$f$。
5. 除有限多个点外处处为 0 的函数$f$。
6. 对所有$x$都满足$\lvert f(x) \rvert \le 1$的函数$f$。
:::

::: exercise exr:even-odd {level=2}
1. 把$f(x) = x^3 + 2x^2 - x + 5$和$g(x) = 1/(1 - x)$，以及$x \neq 1$和$x \neq -1$，分成偶部和奇部。
2. 在$\mathcal{P}_n$中，证明偶多项式由$x$的偶次幂张成，奇多项式由奇次幂张成，并且$\mathcal{P}_n$是它们的直和。
3. 设$P$是把$\mathbb{R}^n$中向量的分量顺序颠倒的矩阵，所以$P^2 = I$。证明$\mathbb{R}^n$是满足$P\mathbf{v} = \mathbf{v}$的向量与满足$P\mathbf{v} = -\mathbf{v}$的向量数成的直和。分解$(1, 2, 3, 4)$。
:::

::: exercise exr:negatives-from-axioms {level=2}
用八条规则和@sec:axioms中的结果证明每个命题。说出你用到的每条规则的名称。

1. 如果 $c\mathbf{v} = \mathbf{0}$，那么 $c = 0$ 或 $\mathbf{v} = \mathbf{0}$。
2. $(-c)\mathbf{v} = -(c\mathbf{v}) = c(-\mathbf{v})$.
3. 如果$\mathbf{u} + \mathbf{w} = \mathbf{v} + \mathbf{w}$，那么$\mathbf{u} = \mathbf{v}$。
4. 如果$\mathbf{v} \neq \mathbf{0}$且$c\mathbf{v} = d\mathbf{v}$，那么$c = d$。
:::

::: exercise exr:union-of-two {level=3 lean=true}
设$U$和$W$是向量空间$V$的子空间。

1. 证明$U \cup W$是子空间当且仅当$U \subseteq W$或$W \subseteq U$。
2. 由此可得：$V$永远不会是两个都不等于$V$的子空间的并。
3. 证明$U + W$是$U \cup W$的张成，也就是说，它是包含$U \cup W$的最小子空间。
:::

::: exercise exr:hamming-distance {level=3}
$\mathbb{F}_2^n$中两个字的距离是它们不同的位置数，一个字的权是其中 1 的个数。

1. 证明$\mathbf{u}$与$\mathbf{v}$之间的距离等于$\mathbf{u} + \mathbf{v}$的权。
2. 证明汉明码中每个非零码字的权至少为 3。利用这一点：权为 1 或 2 的码字会使$H$的某一列为零，或使两列相等。
3. 由此可得：两个不同的码字至少有三个位置不同，而含有一位错误的字离发送的码字比离任何其他码字都近。
4. 列出16个码字，并统计每种权值的个数。
:::

::: exercise exr:same-null-space {level=3}
设$A$为一个$m \times n$矩阵。

1. 证明对每个可逆$m \times m$矩阵$E$，$N(EA) = N(A)$。由此可得$N(A) = N(\operatorname{rref}(A))$。
2. 证明对每个$n \times p$矩阵$B$，$C(AB) \subseteq C(A)$，并且$N(B) \subseteq N(AB)$。
3. 证明当$B$可逆时$C(AB) = C(A)$，并给出一个$C(AB) \neq C(A)$的例子。
4. 证明 $N(A^{\mathsf T}A) = N(A)$。利用 $\mathbf{x}^{\mathsf T}A^{\mathsf T}A\mathbf{x} = \lVert A\mathbf{x} \rVert^2$。
:::

::: exercise exr:subspaces-of-plane {level=3}
设$S$是$\mathbb{R}^2$的一个子空间。

1. 假设 $S \neq \{\mathbf{0}\}$，取$S$中的$\mathbf{v} \neq \mathbf{0}$。证明$S$包含直线$\operatorname{span}(\mathbf{v})$。
2. 假设$S$中还包含一个不在这条直线上的向量$\mathbf{w}$。证明$\mathbf{v}$和$\mathbf{w}$张成$\mathbb{R}^2$，因此$S = \mathbb{R}^2$成立。你可以直接使用这个事实：如果$2 \times 2$矩阵的各列互不成倍数，那么这个矩阵可逆。
3. 由此可得，$\mathbb{R}^2$的子空间有$\{\mathbf{0}\}$、所有过原点的直线，以及$\mathbb{R}^2$。
:::

::: exercise exr:finite-union {level=4 source=roman2008}
本题把@exr:union-of-two推广到更多子空间。

1. 设$U_1, \dots, U_k$是实向量空间$V$的子空间，且每个子空间都不等于$V$。证明$V \neq U_1 \cup \dots \cup U_k$。一种思路：取$U_1$外的向量$\mathbf{u}$，并用归纳法取$U_2 \cup \dots \cup U_k$外的向量$\mathbf{w}$；考察$k + 1$个不同数$t$对应的向量$\mathbf{w} + t\mathbf{u}$，证明其中有两个向量位于同一个$U_i$中。
2. 证明使用了$\mathbb{R}$的什么性质？证明$\mathbb{F}_2^2$是它过原点的三条直线的并集。
3. 设$F$是一个含有$q$个元素的域。证明$F^2$恰好有$q + 1$条过原点的直线，且这些直线构成其全体。

罗马研究了任意大小域上子空间的并集 [@roman2008，第1章]。
:::

::: exercise exr:fibonacci-space {level=4 compute=true source=hefferon2020}
设$W$是满足$a_{k+2} = a_{k+1} + a_k$的序列组成的子空间。

1. 证明一个$W$中的序列由$a_0$和$a_1$唯一确定，并且映射$\mathbf{a} \mapsto (a_0, a_1)$是$W$到$\mathbb{R}^2$的一一对应，保持加法和数乘。
2. 找出两个数$r$，使得$(1, r, r^2, \dots)$属于$W$，并把斐波那契数列写成这两个数列的线性组合。由此得到比奈公式$F_k = (\varphi^k - \psi^k)/\sqrt5$，其中$\varphi = (1 + \sqrt5)/2$，$\psi = (1 - \sqrt5)/2$。
3. 编写一个程序，用整数运算按该规则计算$F_k$，并在`float64`中用比奈公式计算。找出使该公式的舍入值与$F_k$不同的最小$k$，并解释原因。
4. 利用该公式，证明$F_{k+1}/F_k$趋于$\varphi$。

赫弗隆在他的书中用向量空间求解线性递推关系，见 [@hefferon2020，专题：线性递推关系]。
:::

## 讨论一下

- 与同伴讨论：为什么向量空间的八条规则不涉及向量的长度、角度或两个向量的乘积？第一章中的哪些结果在函数空间中仍然成立，哪些需要更多内容？
- 向朋友解释：为什么子空间必须经过原点。用平面中一条不过原点的直线，指出它最先不满足检验法中的哪个条件。
- 讨论为什么汉明码对 4 个数据位恰好需要 3 个校验位。如果改为 4 个校验位、共 15 个位置，会发生什么变化？
- 用平面中的三个集合向别人讲解子空间检验法：一条过原点的直线、一个圆和两条坐标轴。让对方找出每个集合不满足的条件。
- 一个小项目：通过朋友制作的“噪声线路”发送一条短消息，朋友在每个 7 位块中可能改动一位。把每个字母编成两个汉明码块，用伴随式解码，并把收到的消息与原消息进行比较。
