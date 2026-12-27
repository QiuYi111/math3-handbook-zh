---
title: 答案与解法
---

## 自我检测

::: answer chk:snf-two-forms
1. $xI - A = \operatorname{diag}(x - 2, x - 2)$已经是Smith标准形，因为$x - 2$整除$x - 2$。它表示模$\mathbb{Q}[x]/(x - 2) \oplus \mathbb{Q}[x]/(x - 2)$，它就是$\mathbb{Q}^2$，其中$x$的作用是乘以$2$，即模$V_A$。
2. 各项的最大公约数是 $2$，行列式是 $36 - 16 = 20$，因此该形式为 $\operatorname{diag}(2, 10)$。该群是 $\mathbb{Z}/2 \oplus \mathbb{Z}/10$，阶为 $20$。
3. 从第 $2$ 行减去第 $3$ 倍的 $1$ 行，得到 $\begin{pmatrix} 1 & 2 \\ 0 & -2 \end{pmatrix}$。从第 $2$ 列减去第 $2$ 倍的 $1$ 列，再把第 $2$ 行乘以 $-1$，得到 $\operatorname{diag}(1, 2)$。在 $\mathbb{Q}$ 上两个矩阵都可逆，可逆矩阵 $B$ 满足 $B^{-1} B I = I$。在 $\mathbb{Z}$ 上，等价矩阵的行列式相差一个单位 $\pm 1$。行列式 $-2$ 和 $2$ 都不是 $\pm 1$，所以两个矩阵都不等价于 $I$。
:::

::: answer chk:snf-submodules
1. 向量$N$的末项取遍$\mathbb{Z}$，因为$(-3, 0, 1) \in N$。$N$中末项为$0$的向量是满足$a + 2b = 0$的$(a, b, 0)$，它们的第二项取遍$\mathbb{Z}$，因为$(-2, 1, 0)$。末两项为$0$的向量只有$0$。所以$(-2, 1, 0)$和$(-3, 0, 1)$构成一组基，秩为$2$。
2. 是的。该理想是$(x - 1)$，因为$x - 1$整除$x^2 - 1$。整环的非零主理想$(a)$是自由模，以$a$为基，因为$ra = 0$迫使$r = 0$。
3. 子模$2\mathbb{Z} \oplus \mathbb{Z}$的秩为$2$，索引为$2$。子模$\mathbb{Z}(1, 1)$的秩为$1$。
:::

::: answer chk:snf-smith
1. 这里$g = 2 = 1 \cdot 10 + (-2) \cdot 4$，所以$s = 1$，$t = -2$，$U = \begin{pmatrix} 1 & -2 \\ -2 & 5 \end{pmatrix}$。于是$\det U = 5 - 4 = 1$，$U(10, 4) = (10 - 8, -20 + 20) = (2, 0)$。
2. 角上的元素$2$整除第一行和第一列其余的元素$0$，但不整除元素$3$。证明的第4步把第$2$行加到第$1$行上，得到$\begin{pmatrix} 2 & 3 \\ 0 & 3 \end{pmatrix}$。对列做Bézout操作，把最大公因数$1$放入角上。结果是$\operatorname{diag}(1, 6)$，因为行列式只改变符号，其绝对值仍为$6$。
3. 各元素的最大公因数是$\Delta_1 = 1$。$2 \times 2$阶子式为$60$、$90$和$60$，它们的最大公因数是$\Delta_2 = 30$。所以标准形是$\begin{pmatrix} 1 & 0 & 0 \\ 0 & 30 & 0 \end{pmatrix}$。
4. $xI - A$的行列式是特征多项式$\chi_A$，它是首一的$n$次多项式，因此不为$0$。Smith标准形的对角元之积是$\det(P(xI - A)Q)$，它等于$\chi_A$乘以一个单位。所以没有对角元为$0$。
:::

::: answer chk:snf-stacked
1. 向量$(2, 3)$和$(1, 1)$构成$\mathbb{Z}^2$的一组基，因为$\det \begin{pmatrix} 2 & 1 \\ 3 & 1 \end{pmatrix} = -1$。向量$e_1 = (2, 3)$和$6e_2 = (6, 6)$位于$N$中。反之，$(2, 0) = -2e_1 + 6e_2$和$(0, 3) = 3e_1 - 6e_2$也成立。因此，向量$e_1$和$6e_2$张成$N$，且它们线性无关，所以它们构成$N$的一组基。
2. $\mathbb{Z}^2$的任意一组基$e_1, e_2$都适用于$d_1 = d_2 = 2$：向量$2e_1$与$2e_2$构成$2\mathbb{Z}^2$的一组基，因为一个向量属于$2\mathbb{Z}^2$，当且仅当它在基$e_1, e_2$下的两个坐标都是偶数。
3. 由@cor:snf-quotient-of-stacked（取$r = n$），得$\mathbb{Z}^n / N \cong \mathbb{Z}/d_1 \oplus \dots \oplus \mathbb{Z}/d_n$，它有$|d_1 \cdots d_n|$个元素。
:::

::: answer chk:snf-invariant
1. 质数幂分别是：由$6$得$2, 3$，由$10$得$2, 5$，由$15$得$3, 5$。每个质数出现两次，指数为$1$，因此不变因子是$30, 30$。
2. 矩阵已处于Smith标准形，因为$x$整除$x(x - 1)$。不变因子是$x$和$x(x - 1)$，且$\operatorname{Ann}(M) = (x(x - 1))$被@prop:snf-annihilator整除。
3. 不变因子是$2, 12$，因此零化子是$12\mathbb{Z}$。元素$(1, 1)$的阶是$\operatorname{lcm}(4, 6) = 12$，所以它的零化子也是$12\mathbb{Z}$。
:::

::: answer chk:snf-elementary
1. 这里 $12 = 4 \cdot 3$ 和 $18 = 2 \cdot 9$，所以初等因数是 $2, 4, 3, 9$。不变因子是 $2 \cdot 3 = 6$ 和 $4 \cdot 9 = 36$。
2. 最大的不变因子取每个素数的最高幂次：$8 \cdot 9 = 72$。然后$4 \cdot 3 = 12$，然后$2$。因此不变因子为$2, 12, 72$，群的阶是$2 \cdot 12 \cdot 72 = 1728 = 2 \cdot 4 \cdot 8 \cdot 3 \cdot 9$。
3. $x^3 - x = x(x - 1)(x + 1)$是三个两两互素的因子的乘积，所以初等因子是$x$、$x - 1$和$x + 1$。
:::

::: answer chk:snf-uniqueness
1. 是的。两者有相同的初等因子$2, 3, 4$。
2. $2$的幂次对应的共轭类大小是$8$和$2$，即$3$个和$1$个方块的行。所以$c_1(2) = 2$、$c_2(2) = 1$、$c_3(2) = 1$和$c_1(3) = 1$。
3. $T/3T$对第一个群是$\mathbb{Z}/3 \oplus \mathbb{Z}/3$，对第二个群是$\mathbb{Z}/3$。它们在$\mathbb{F}_3$上的维数$2$和$1$不同，所以这两个群不同构。
:::

::: answer chk:snf-corollaries
1. $\mathbb{Z}/10 \oplus \mathbb{Z}/21$是循环的，因为$\gcd(10, 21) = 1$。$\mathbb{Z}/10 \oplus \mathbb{Z}/15$不是，因为$\gcd(10, 15) = 5$。$\mathbb{Z} \oplus \mathbb{Z}/2$不是，因为$s + t = 2$。
2. 挠部分的初等因子是$2, 4, 3, 9$，不变因子是$6, 36$。加上自由部分，共有$s + t = 1 + 2 = 3$个生成元。
3. $F = \mathbb{Z}(1, 0)$和$F = \mathbb{Z}(1, 1)$。每一个的秩均为$1$，仅在$0 \oplus \mathbb{Z}/2$处相交于$0$，且与之共同张成$M$。
:::

::: answer chk:snf-abelian
1. $72 = 2^3 \cdot 3^2$。阶为$8$的部分有$3$种取法，阶为$9$的部分有$2$种取法，因此共有$6$个群。
2. $\sigma(6) = 1 + 2 + 3 + 6 = 12$。所有商群都是循环群，因为$6$没有平方因子。
3. 可以，取$a = 2$、$b = 2$和$d = 4$，因为$0 \leq 2 < 4$。这里$\gcd(2, 2, 4) = 2$，所以$d_1 = 2$，$d_2 = 8/2 = 4$。商群是$\mathbb{Z}/2 \oplus \mathbb{Z}/4$。
:::

## 解法

::: solution exr:snf-two-by-two
1. $\Delta_1 = 3$和$\det = 36 - 54 = -18$，所以形式是$\operatorname{diag}(3, 6)$，群是$\mathbb{Z}/3 \oplus \mathbb{Z}/6$。
2. $\Delta_1 = 2$和$\det = 56 - 60 = -4$，所以标准形是$\operatorname{diag}(2, 2)$，群是$\mathbb{Z}/2 \oplus \mathbb{Z}/2$。
3. $\Delta_1 = 1$和$\det = 35$，所以标准形是$\operatorname{diag}(1, 35)$，群是$\mathbb{Z}/35$。这就是中国剩余定理：$\mathbb{Z}/5 \oplus \mathbb{Z}/7 \cong \mathbb{Z}/35$。
:::

::: solution exr:snf-z4-z6-z9
1. 质数幂依次是$4$，然后$2$和$3$，然后$9$。因此初等因子是$2, 4, 3, 9$，不变因子是$2 \cdot 3 = 6$和$4 \cdot 9 = 36$。
2. $\mathbb{Z}/12 \oplus \mathbb{Z}/18$的初等因子是$4, 3, 2, 9$，列表相同。因此由@thm:snf-uniqueness，这些群同构。
:::

::: solution exr:snf-order-60
$60 = 2^2 \cdot 3 \cdot 5$。阶为$4$的那部分是$\mathbb{Z}/4$或$\mathbb{Z}/2 \oplus \mathbb{Z}/2$。所以共有两个群：$\mathbb{Z}/60$，其初等因子为$4, 3, 5$；以及$\mathbb{Z}/2 \oplus \mathbb{Z}/30$，其初等因子为$2, 2, 3, 5$。
:::

::: solution exr:snf-cyclic-sums
1. $\mathbb{Z}/6 \oplus \mathbb{Z}/35 \cong \mathbb{Z}/210$是循环的，因为$\gcd(6, 35) = 1$。$\mathbb{Z}/6 \oplus \mathbb{Z}/9 \cong \mathbb{Z}/3 \oplus \mathbb{Z}/18$不是循环的，因为$\gcd(6, 9) = 3$。
2. 循环群。多项式$x^2 + 1$和$x - 1$互素，所以由@prop:snf-crt-split，它们的和是$\mathbb{Q}[x]/((x^2 + 1)(x - 1))$。
3. 不是循环群。不变因子是$x - 1, x - 1$，因此$t = 2$，且@cor:snf-cyclic-test适用。
:::

::: solution exr:snf-order-360
$360 = 2^3 \cdot 3^2 \cdot 5$。阶为$8$的部分的初等因子是$8$，或$2, 4$，或$2, 2, 2$。阶为$9$的部分的初等因子是$9$，或$3, 3$。由此得到$6$个群，其不变因子为
$$ 360; \quad 3, 120; \quad 2, 180; \quad 6, 60; \quad 2, 2, 90; \quad 2, 6, 30 . $$
只有第一个是循环的。
:::

::: solution exr:snf-qx-two
1. $xI - A = \begin{pmatrix} x - 1 & -1 \\ 0 & x - 1 \end{pmatrix}$中有元素$-1$，所以$\Delta_1 = 1$，且$\det = (x - 1)^2$。标准形是$\operatorname{diag}(1, (x - 1)^2)$，且$V_A \cong \mathbb{Q}[x]/((x - 1)^2)$是循环群。
2. $xI - A = \begin{pmatrix} x & 1 \\ -1 & x \end{pmatrix}$中$\Delta_1 = 1$且$\det = x^2 + 1$。标准形是$\operatorname{diag}(1, x^2 + 1)$，且$V_A \cong \mathbb{Q}[x]/(x^2 + 1)$。
3. $xI - A = \operatorname{diag}(x - 2, x - 3)$。各元素的最大公因数是$1$，且$\det = (x - 2)(x - 3)$。标准形是$\operatorname{diag}(1, (x - 2)(x - 3))$，且$V_A \cong \mathbb{Q}[x]/((x - 2)(x - 3)) \cong \mathbb{Q}[x]/(x - 2) \oplus \mathbb{Q}[x]/(x - 3)$。矩阵是对角的，但模是循环模。
:::

::: solution exr:snf-stacked-basis
以$(3, 1)$和$(1, 3)$为列的矩阵满足$\Delta_1 = 1$和$\det = 8$，所以$d_1 = 1$和$d_2 = 8$。取$e_1 = (1, 3)$和$e_2 = (0, 1)$。它们构成$\mathbb{Z}^2$的一组基，因为$\det \begin{pmatrix} 1 & 0 \\ 3 & 1 \end{pmatrix} = 1$。向量$e_1 = (1, 3)$和$8e_2 = (0, 8)$属于$N$，因为$(0, 8) = 3 \cdot (1, 3) - (3, 1)$。反之$(1, 3) = e_1$，且$(3, 1) = 3e_1 - 8e_2$。所以$e_1$和$8e_2$构成$N$的一组基，且由@cor:snf-quotient-of-stacked得$\mathbb{Z}^2 / N \cong \mathbb{Z}/8$。
:::

::: solution exr:snf-z3-quotient
各元素的最大公因数是$\Delta_1 = 2$。连续@alg:snf-smith次得到$D = \operatorname{diag}(2, 6, 12)$。所以$\mathbb{Z}^3 / N \cong \mathbb{Z}/2 \oplus \mathbb{Z}/6 \oplus \mathbb{Z}/12$，其初等因子为$2, 2, 4, 3, 3$。阶为$2 \cdot 6 \cdot 12 = 144$，按第一行展开行列式得$\det A = 2(-96 + 48) - 4(96 - 120) + 4(24 - 60) = -144$。
:::

::: solution exr:snf-index-p
1. 群$\mathbb{Z}^n / N$的阶为$p$，所以由拉格朗日定理，$p$使它的每个元素都变为零元。因此对每个$v$，有$pv \in N$，且$p\mathbb{Z}^n \subseteq N$。阶为素数的群是循环群，所以$\mathbb{Z}^n / N \cong \mathbb{Z}/p$。
2. 由第1部分和对应定理，指数为$p$的子群对应于$\mathbb{Z}^n / p\mathbb{Z}^n = \mathbb{F}_p^n$的指数为$p$的子群。$\mathbb{F}_p^n$的子群对标量$0, 1, \dots, p - 1$的乘法封闭，所以它是子空间，而指数$p$意味着维数为$n - 1$。这样的子空间是某个非零线性形式的核，且两个形式有相同的核当且仅当其中一个是另一个的非零倍数。共有$p^n - 1$个非零形式和$p - 1$个非零标量，因此共有$(p^n - 1)/(p - 1)$个子空间。
3. 对于$n = 2$的计数是$p + 1 = \sigma(p)$。
:::

::: solution exr:snf-not-pid
假设 $P \begin{pmatrix} 2 & x \end{pmatrix} Q = \begin{pmatrix} d & 0 \end{pmatrix}$，其中 $P$ 是单位 $R$，且 $Q$ 可逆。元素 $d$ 是 $2$ 与 $x$ 的组合，因此 $d \in (2, x)$。另外 $\begin{pmatrix} 2 & x \end{pmatrix} = P^{-1} \begin{pmatrix} d & 0 \end{pmatrix} Q^{-1}$，所以 $2$ 和 $x$ 都是 $d$ 的倍数。因此 $(2, x) = (d)$。但 $d \mid 2$ 要求 $d$ 为常数，即 $\pm 1$ 或 $\pm 2$，而 $d \mid x$ 又迫使 $d = \pm 1$。于是 $1 \in (2, x)$。这不成立：每一个元素 $2f + xg$ 的常数项都是偶数。
:::

::: solution exr:snf-subgroups-q
1. 设$a_1/b_1, \dots, a_k/b_k$生成$H \subseteq \mathbb{Q}$，并设$b = b_1 \cdots b_k$。则$H \subseteq \frac{1}{b}\mathbb{Z}$，且$q \mapsto bq$是同构$\frac{1}{b}\mathbb{Z} \to \mathbb{Z}$。因为$\mathbb{Z}$是循环群，所以它的子群$H$也是循环群。
2. 如果$\mathbb{Q}$是有限生成的，那么由第1部分可知，它是循环群，即$\mathbb{Q} = \mathbb{Z}q$，其中$q \neq 0$。但$q/2$不是$q$的整数倍。
3. 如果$nq = 0$，其中$n \neq 0$，那么$q = 0$。所以$\mathbb{Q}$无挠。这里不成立的假设是：$\mathbb{Q}$是有限生成的。
:::

::: solution exr:snf-unimodular-row
设 $a = \begin{pmatrix} a_1 & \dots & a_n \end{pmatrix}$。由 @thm:snf-smith可知，存在一个单位 $u$ 和一个可逆阵 $Q$，满足 $uaQ = \begin{pmatrix} d & 0 & \dots & 0 \end{pmatrix}$。由 @prop:snf-minors可知 $d \sim \Delta_1 = 1$，所以 $d$是单位。因此 $a = w \cdot (\text{row } 1 \text{ of } Q^{-1})$，其中单位 $w = u^{-1}d$。把 $Q^{-1}$ 的第一行乘以 $w$。所得矩阵的第一行是 $a$，行列式为 $w \det Q^{-1}$，它是单位。

对于$(6, 10, 15)$的矩阵
$$ \begin{pmatrix} 6 & 10 & 15 \\ 1 & 1 & 1 \\ 0 & 1 & 2 \end{pmatrix} $$
这个矩阵可行：沿第三行作余子式展开，得 $\det = -(6 - 15) + 2(6 - 10) = 9 - 8 = 1$。
:::

::: solution exr:snf-hom-count
1. 从直和出发的同态，由它在各个直和项上的限制决定，而这些限制可以是任意同态。到直和的同态，由它的各个坐标决定，而这些坐标也可以是任意同态。因此，$\operatorname{Hom}(G, H)$与一族映射 $\mathbb{Z}/m_i \to \mathbb{Z}/n_j$ 一一对应。由 @prop:modh-hom-cyclic可知，每种有 $\gcd(m_i, n_j)$个。
2. $\gcd(4, 6) \gcd(4, 8) \gcd(6, 6) \gcd(6, 8) = 2 \cdot 4 \cdot 6 \cdot 2 = 96$.
3. 把$G$按初等因子写出。对于$q = p^k$，只有阶为$p$的幂的直和项，才给出不等于$1$的因子。一个直和项$\mathbb{Z}/p^e$给出$p^{\min(k, e)}$。所以$|\operatorname{Hom}(\mathbb{Z}/p^k, G)| = p^{c_1 + \dots + c_k}$，其中$c_j = c_j(p)$是@fig:snf-young中第$j$列的格子数。$k = 1, 2, \dots$的计数给出所有$c_k(p)$，而这些数又给出初等因子，方法如同@thm:snf-uniqueness的证明。所以$G \cong G'$。
:::

::: solution exr:snf-sublattice-count
1. 若$\mathbb{Z}^2 / N \cong \mathbb{Z}/n$，则先取商映射再复合该同构，得到满射，其核为$N$。反之，一个核为$N$的满射$f$给出$\mathbb{Z}^2 / N \cong \mathbb{Z}/n$。若$f$和$g$都是满射，且核同为$N$，则它们诱导同构$\bar f, \bar g: \mathbb{Z}^2/N \to \mathbb{Z}/n$，并且$g = \alpha \circ f$，其中自同构$\alpha = \bar g \circ \bar f^{-1}$。由于$f$是满射，不同的$\alpha$给出不同的$\alpha \circ f$。
2. 同态$f$由$(f(e_1), f(e_2)) = (x, y) \in (\mathbb{Z}/n)^2$决定；当$x$和$y$生成$\mathbb{Z}/n$时，它是满射，也就是当$\gcd(x, y, n) = 1$时。由中国剩余定理，这个计数关于$n$是乘性的。对于$n = p^k$，两数不能同时是$p$的倍数，这样剩下$p^{2k} - p^{2k - 2} = p^{2k}(1 - 1/p^2)$对。
3. $\mathbb{Z}/n$有$\varphi(n) = n \prod_{p \mid n} (1 - 1/p)$个自同构，每个自同构对应一个单位。每个子群恰好是$\varphi(n)$个满射的核，因此计数为$n^2 \prod (1 - 1/p^2) / (n \prod (1 - 1/p)) = n \prod_{p \mid n} (1 + 1/p)$。当$n = 4$时，这个数是$4 \cdot 3/2 = 6$，也就是@ex:snf-index-four的六个子群，其商群为$\mathbb{Z}/4$。
:::

::: solution exr:snf-smith1861
史密斯研究各阶方子矩阵的行列式及其最大公因数。他的矩阵不变量是这些最大公因数之商，即我们的$d_k = \Delta_k / \Delta_{k-1}$，也就是@prop:snf-minors。他证明，在左右两侧分别作单模变换，可把矩阵化为具有这些不变量的对角形。本章中@thm:snf-smith的证明用了贝祖步和长度$\ell(a)$，因此对每个主理想整环都成立。在$\mathbb{Z}$上，两种论证有一个共同的事实：子式的最大公因数在可逆行、列变换下不变。
:::

::: solution exr:snf-frobenius1879
弗罗贝尼乌斯把商$d_k = \Delta_k / \Delta_{k-1}$称为矩阵的初等因子（Elementartheiler）。在本章中，这些商是不变因子，而初等因子是它们各自的素数幂部分，正如魏尔斯特拉斯对多项式矩阵所做的那样。弗罗贝尼乌斯证明：$\Delta_k$在可逆行、列变换下不变，因此等价的矩阵有相同的不变因子；反过来，对角形也能得到原矩阵。@thm:snf-uniqueness的证明则把不变量赋予模$R^n / \operatorname{im} A$，因此也适用于不同大小的表示。
:::

::: solution exr:snf-kaplansky1949
1. 在主理想整环上，@thm:snf-smith把每个矩阵化为史密斯标准形，即对角线满足$d_1 \mid d_2 \mid \dots$的对角矩阵。因此，主理想整环是初等因子环。
2. 设 $a, b \in R$。矩阵 $\begin{pmatrix} a & b \end{pmatrix}$ 等价于 $\begin{pmatrix} d & 0 \end{pmatrix}$。如同@exr:snf-not-pid的解答，$d$是 $a$ 与 $b$ 的组合，且 $a$ 与 $b$ 都是 $d$ 的倍数。所以 $(a, b) = (d)$ 是主理想。
:::

::: solution exr:snf-compute
1. $6 \times 6$阶最大公因数矩阵的史密斯标准形是$\operatorname{diag}(1, 1, 2, 2, 2, 4)$。乘积为$32 = 1 \cdot 1 \cdot 2 \cdot 2 \cdot 4 \cdot 2$，即$\varphi(1), \dots, \varphi(6)$的乘积。
2. 对于$8 \times 8$，史密斯标准形是$\operatorname{diag}(1, 1, 2, 2, 2, 2, 4, 12)$，乘积为$768 = \varphi(1) \cdots \varphi(8)$。前面的不变因子不变，后面的不变因子改变。
3. 在一次对$20000$个随机矩阵的测试中，有$19600$个满足$\det A \neq 0$；其中$17911$个，约占$0.914$，给出循环商群。由@prop:snf-minors可知，商群是循环群，当且仅当四个元素的$1$为 1。由于元素较小，这个估计略低于$0.924$。若元素取$-1000$到$1000$，同样的计数给出约$0.925$。
:::
