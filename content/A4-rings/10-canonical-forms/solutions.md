---
title: 答案与解法
---

## 自我检测

::: answer chk:canf-module
1. 是的。对$v = e_1 + e_2$，$Av = (1, 2)$与$v, Av$线性无关，因此$v$生成$V_A$。$\operatorname{Ann}(V_A) = (m_A) = ((x - 1)(x - 2))$，且$\operatorname{Ann}(e_1) = (x - 1)$，因为$Ae_1 = e_1$。
2. 这里$x$的作用相当于$1$，因此每个子空间都是子模，且$V_A = Fe_1 \oplus Fe_2$。每条直线$Fe_i$都是循环的，其零化子为$(x - 1)$，因此同构于$F[x]/(x - 1)$。对每个$v$，$F[x]\,v = Fv$的维数至多为$1$，因此没有$v$能生成$V_A$。
3. $A$-不变子空间：$0$、直线$\mathbb{R}e_1$和$\mathbb{R}^2$。满足$v = (a, b)$且$b \neq 0$的直线$\mathbb{R}v$不是不变的，因为$Av = (b, 0)$不是$v$的倍数。
:::

::: answer chk:canf-presentation
1. $xI - A = \begin{pmatrix} x - 1 & -1 \\ 0 & x - 1 \end{pmatrix}$。元素$-1$是一个单位，行列式为$(x - 1)^2$，因此史密斯标准形为$\operatorname{diag}(1, (x - 1)^2)$。
2. 模$K$，有$x e_1 \equiv Ae_1 = 2e_1$，因此$x^2 e_1 \equiv 4 e_1$，且$x e_2 \equiv 3 e_2$。所以$x^2 e_1 + x e_2 \equiv (4, 3)$。
3. 对角元素的乘积是$\det(xI - A) = \chi_A$乘以一个单位，且$\chi_A$是次数为$n$的首一多项式，因此它不是$0$。
:::

::: answer chk:canf-rational
1. $(x - 2)(x^2 + 3) = x^3 - 2x^2 + 3x - 6$，所以
$$ R(A) = (2) \oplus (2) \oplus \begin{pmatrix} 0 & 0 & 6 \\ 1 & 0 & -3 \\ 0 & 1 & 2 \end{pmatrix} . $$
2. $A$已处于有理标准形：它是伴随矩阵$C(d_1), \dots, C(d_s)$的分块对角矩阵，其中$d_1 \mid \dots \mid d_s$。
3. 次数之和为$2$，因此$d_1 = x - a$，$d_2 = x - a$。这些就是标量矩阵$aI$。
:::

::: answer chk:canf-similarity
1. 是的，两者都有 $\chi = (x - 2)^2$，且都不是标量，因此每个都只有一个不变因子 $(x - 2)^2$。
2. $\operatorname{diag}(x - 1, x - 2, x - 2)$的史密斯标准形为$\operatorname{diag}(1, x - 2, (x - 1)(x - 2))$。因此相似不变量为$x - 2$和$(x - 1)(x - 2)$。
3. 是的。最后一个不变因子是$m$，乘积是$\chi$。若$\deg m = 3$，列表为$(m)$。若$\deg m = 2$，列表为$(\chi/m, m)$。若$\deg m = 1$，列表为$(m, m, m)$。因此$\chi$和$m$确定了列表，且@thm:canf-similarity适用。
:::

::: answer chk:canf-jordan
1. $J_2(3) \oplus J_1(3) \oplus J_3(-1)$。不变因子是$x - 3$和$(x - 3)^2 (x + 1)^3$。
2. 这些滴答是$3$和$2$：三个方块，其中两个尺寸至少为$2$，没有一个尺寸至少为$3$。因此尺寸是$2, 2, 1$。
3. $r_{k-1} - r_k$是满足$e \geq k$的初等因子$(x - \lambda)^e$的个数，由@prop:canf-block-count可知。当$k$增大时，这个数不会变大。
:::

::: answer chk:canf-cayley-hamilton
1. 每一个$d_i$整除$(x - 1)^2$，且次数至少为$1$，所有次数相加等于$6$，且满足$d_s = (x - 1)^2$。列表为$(x - 1)^2, (x - 1)^2, (x - 1)^2$；然后是$x - 1, x - 1, (x - 1)^2, (x - 1)^2$；接着是$x - 1, x - 1, x - 1, x - 1, (x - 1)^2$。
2. 不对。由@cor:canf-char-min可知，$m_A$整除$\chi_A$，而$x^3 - x$不整除$x^3$。
3. $A^2 = A$说明$x^2 - x = x(x - 1)$零化$A$，因此$m_A$整除$x(x - 1)$。这个多项式的因子互不相同且都是一次因子，所以$A$可对角化。
:::

::: answer chk:canf-dictionary
1. 由$\mathbb{Z}/2 \leftrightarrow F[x]/(x)$和$\mathbb{Z}/4 \leftrightarrow F[x]/(x^2)$可知，该算子是零幂的，即大小为$3$的$J_1(0) \oplus J_2(0)$。
2. 每一个算子$T$都存在向量$v$，使得$m_{T,v} = m_T$。
3. $3$的划分有$3$、$2 + 1$和$1 + 1 + 1$。因此有$3$组、共$3$类幂零矩阵。
:::

::: answer chk:canf-finite-fields
1. 有$5^2 + 5 = 30$个相似类，以及$5^2 - 1 = 24$个$\mathrm{GL}_2$中的共轭类。
2. $A^2 = I$表示$m_A$在此域上整除$x^2 - 1 = (x - 1)^2$。所以是$m_A = x - 1$或$(x - 1)^2$：$I$的类，以及包含$3$个元素的$J_2(1)$的类。
3. $1 + 1 + 8 + 8 + 12 + 6 + 6 + 6 = 48$。对。
:::

## 练习题

::: solution exr:canf-rational-from-factors
大小是$1 + 2 + 3 = 6$。$\chi_A = (x + 1)^3 (x - 2)^3$，$m_A = (x + 1)(x - 2)^2$。由于$(x + 1)(x - 2) = x^2 - x - 2$，且$(x + 1)(x - 2)^2 = x^3 - 3x^2 + 4$，所以
$$ R(A) = (-1) \oplus \begin{pmatrix} 0 & 2 \\ 1 & 1 \end{pmatrix} \oplus \begin{pmatrix} 0 & 0 & -4 \\ 1 & 0 & 0 \\ 0 & 1 & 3 \end{pmatrix} . $$
:::

::: solution exr:canf-jordan-from-divisors
Jordan 形式是 $J_3(1) \oplus J_1(1) \oplus J_2(-2) \oplus J_1(-2) \oplus J_1(i)$，大小为 $8$。根据@thm:snf-elementary的规则，每个因子的最高次幂进入最后一个不变因子，其余部分进入前一个不变因子。因此 $d_1 = (x - 1)(x + 2)$和$d_2 = (x - 1)^3 (x + 2)^2 (x - i)$。然后 $\chi_A = (x - 1)^4 (x + 2)^3 (x - i)$和$m_A = d_2$。
:::

::: solution exr:canf-similar-three
$A - 2I$和$B - 2I$的秩都为$1$，平方都为零矩阵$0$。因此$A$和$B$的块分别是$J_2(2)$和$J_1(2)$，不变因子分别是$x - 2$和$(x - 2)^2$。$C = J_3(2)$只有一个不变因子$(x - 2)^3$。所以$A$和$B$相似，而$C$与它们都不相似。
:::

::: solution exr:canf-cayley-check
$\chi_A = x^2 - 5x - 2$。又有$A^2 = \begin{pmatrix} 7 & 10 \\ 15 & 22 \end{pmatrix}$，以及$A^2 - 5A - 2I = \begin{pmatrix} 7 - 5 - 2 & 10 - 10 \\ 15 - 15 & 22 - 20 - 2 \end{pmatrix} = 0$。因为$A$不是数量矩阵，所以$s = 1$，唯一的不变因子是$x^2 - 5x - 2$。
:::

::: solution exr:canf-smith-three
$$ xI - A = \begin{pmatrix} x - 3 & -1 & 0 \\ 1 & x - 1 & 0 \\ 0 & 0 & x - 2 \end{pmatrix} . $$
交换前两行。用$x - 3$乘新的第一行，再从第二行减去；用$x - 1$乘第一列，再从第二列减去。$(2, 2)$处的元素变为$-1 - (x - 3)(x - 1) = -(x - 2)^2$。所以$xI - A \approx \operatorname{diag}(1, -(x - 2)^2, x - 2)$。交换最后两行和两列，并把各元素化为首一多项式：Smith 标准形是$\operatorname{diag}(1, x - 2, (x - 2)^2)$。于是
$$ R(A) = (2) \oplus \begin{pmatrix} 0 & -4 \\ 1 & 4 \end{pmatrix}, \qquad J = J_1(2) \oplus J_2(2) . $$
:::

::: solution exr:canf-minpoly-from-smith
不变因子是$x$、$x(x - 1)$和$x(x - 1)^2$。因此$\chi_A = x^3 (x - 1)^3$和$m_A = x(x - 1)^2$。初等因子是$x, x, x, x - 1, (x - 1)^2$，Jordan 形是$J_1(0) \oplus J_1(0) \oplus J_1(0) \oplus J_1(1) \oplus J_2(1)$。$A$的核维数为$3$，每个$0$处的块贡献一维，所以秩为$3$。$A$不可对角化，因为$(x - 1)^2$整除$m_A$。
:::

::: solution exr:canf-nilpotent-classes
$3$的划分构成三个类。

| 块 | 不变因子 | $\operatorname{rank} N$ | $\operatorname{rank} N^2$ |
| --- | --- | --- | --- |
| $J_3(0)$ | $x^3$ | $2$ | $1$ |
| $J_2(0) \oplus J_1(0)$ | $x, x^2$ | $1$ | $0$ |
| $0$ | $x, x, x$ | $0$ | $0$ |

对于大小为$5$的情况，共有$7$个类，分别对应每个划分$5$、$4 + 1$、$3 + 2$、$3 + 1 + 1$、$2 + 2 + 1$、$2 + 1 + 1 + 1$和$1 + 1 + 1 + 1 + 1$。
:::

::: solution exr:canf-transpose
$xI - A^{\mathsf T} = (xI - A)^{\mathsf T}$。若$P(xI - A)Q = D$，则$Q^{\mathsf T}(xI - A^{\mathsf T})P^{\mathsf T} = D^{\mathsf T} = D$，且$P^{\mathsf T}$、$Q^{\mathsf T}$可逆。所以$xI - A$和$xI - A^{\mathsf T}$有相同的 Smith 标准形，由@thm:canf-similarity得$A \sim A^{\mathsf T}$。证明表明这样的$S$存在，且满足$A^{\mathsf T} = S^{-1}AS$，但没有把它构造出来。
:::

::: solution exr:canf-f2-classes
由@prop:canf-classes-gl2与$q = 2$可知，共有$6$类：

| 不变因子 | 矩阵 | 块的大小 |
| --- | --- | --- |
| $x, x$ | $0$ | $1$ |
| $x + 1, x + 1$ | $I$ | $1$ |
| $x^2$ | $J_2(0)$ | $3$ |
| $(x + 1)^2$ | $J_2(1)$ | $3$ |
| $x(x + 1)$ | $\operatorname{diag}(0, 1)$ | $6$ |
| $x^2 + x + 1$ | $\begin{pmatrix} 0 & 1 \\ 1 & 1 \end{pmatrix}$ | $2$ |

各块大小合计为$16 = 2^4$。可逆的是$I$、$J_2(1)$和$C(x^2 + x + 1)$的类，块大小分别为$1$、$3$和$2$。群$\mathrm{GL}_2$置换$F^2$的$3$个非零向量，只有$I$固定所有这些向量。因此$\mathrm{GL}_2 \cong S_3$，各类正好对应：单位元$3$个对换，以及$3$个长度为$2$的循环。
:::

::: solution exr:canf-diagonalizable
1. $m = x^2 + 1$。它在$\mathbb{Q}$和$\mathbb{R}$上不可约，所以该矩阵在那里不可对角化。在$\mathbb{C}$上，$m = (x - i)(x + i)$，此时可对角化。
2. $m = (x - 1)^2$，所以在任何域上都不可对角化。
3. $m_A$整除$x^3 - x = x(x - 1)(x + 1)$。在$\mathbb{Q}$中，三个根互不相同，因此$A$在所有三个域上均可对角化。在含有$2$个元素的域上，$x^3 - x = x(x + 1)^2$和$A = J_2(1)$满足$A^2 = I$，所以$A^3 = A$，但它不可对角化。
4. $e_1$是循环向量，因此$m = \chi = x^3 - 1 = (x - 1)(x^2 + x + 1)$。因子$x^2 + x + 1$在$\mathbb{Q}$和$\mathbb{R}$上不可约，所以矩阵在那里不可对角化。在$\mathbb{C}$上，1 的三个立方根$1$互不相同，此时可对角化。
:::

::: solution exr:canf-presentation-dimension
1. @thm:canf-presentation的证明表明，每个$f$模$K$都同余于一个常数列。因此$e_1, \dots, e_n$的类张成$F$上的$F[x]^n / K$。
2. 由于$K \subseteq \ker \varepsilon$，映射$\varepsilon$诱导线性映射$\bar\varepsilon: F[x]^n / K \to V_A$；因为$\varepsilon$是满射，这个诱导映射也是满射。定义域维数至多为$n$，值域维数为$n$。所以$\bar\varepsilon$是双射，于是$\ker \varepsilon = K$。
3. Smith 正规形 $\operatorname{diag}(1, \dots, 1, d_1, \dots, d_s)$、$F[x]^n / K \cong \bigoplus F[x]/(d_i)$，维数为 $\sum \deg d_i = \deg \det(xI - A) = n$。
:::

::: solution exr:canf-real-similar
$AS = SB$的实部和虚部分别给出$AU = UB$和$AV = VB$。所以对每个实数$t$都有$A(U + tV) = (U + tV)B$。函数$p(t) = \det(U + tV)$是关于$t$的多项式，次数不超过$n$，且$p(i) = \det S \neq 0$。所以$p$不是零多项式，至多有$n$个根。选一个不是根的实数$t$，则$R = U + tV$是实数且可逆，且$B = R^{-1}AR$。
:::

::: solution exr:canf-classes-three
由@thm:canf-similarity可知，只需数出次数和为$3$的首一多项式组$d_1 \mid \dots \mid d_s$。

- $s = 1$：任意首一三次多项式，由$q^3$给出。
- $s = 2$：$\deg d_1 = 1$和$\deg d_2 = 2$，其中$d_1 = x - a$整除$d_2 = (x - a)(x - b)$，共有$q^2$组。
- $s = 3$：$d_1 = d_2 = d_3 = x - a$，共$q$组。

所以共有$q^3 + q^2 + q$个类。对于$\mathrm{GL}_3$，去掉以$0$为根的组，剩下$q^3 - q^2$个常数项非零的三次多项式，即$(q - 1)^2$对取值$a, b \neq 0$和$q - 1$，满足$a \neq 0$。总和为$q^3 - q$。对于$q = 2$，计数是$14$，如@exr:rcf-f2-classes中一样，即$6$。
:::

::: solution exr:canf-commuting
1. $v \mapsto Sv$是$F$-线性的。当且仅当对一切$v$都有$S(Av) = A(Sv)$，也就是$SA = AS$时，它才保持与$x$的乘积。这时它保持与任意多项式的乘积。
2. 同态$\varphi$被$\bar g = \varphi(\bar 1)$固定，因为$\varphi(\bar f) = f \cdot \varphi(\bar 1) = \bar f \bar g$。每个$\bar g$都给出一个同态。在$V_A$中，这也就是说$S = g(A)$。两个多项式给出同一矩阵，当且仅当$d = m_A$整除它们的差，所以这些矩阵构成的空间同构于$F[x]/(d)$，维数为$\deg d = n$。
3. 由第 1 部分可知，与$A$可交换的矩阵正是$V_A \cong \bigoplus_i F[x]/(d_i)$的自同态。它们是同态$F[x]/(d_i) \to F[x]/(d_j)$的矩阵。这样的同态被$\bar g = \varphi(\bar 1)$固定，因为$d_i \bar g = 0$在$F[x]/(d_j)$中成立，也就是$d_j \mid d_i g$。由$h = \gcd(d_i, d_j)$可知，这等价于$(d_j / h) \mid g$。所以这些同态构成空间$(d_j/h)F[x] / (d_j)$，它同构于$F[x]/(h)$，维数为$\deg h$。对$i$和$j$求和，得到$\sum_{i,j} \deg \gcd(d_i, d_j)$。
:::

::: solution exr:canf-weierstrass
1. 取$P = B^{-1}$和$Q = I$：$B^{-1}(xB - A) = xI - B^{-1}A$。
2. 若$P(xB - A)Q = xB' - A'$，其中$P$和$Q$是常数可逆的，则$P$和$Q$在$F[x]$上可逆，且由@prop:snf-minors可知两个束有相同的 Smith 标准形。反之，由第 1 部分，这两个束分别严格等价于$xI - M$和$xI - M'$，其中$M = B^{-1}A$和$M' = B'^{-1}A'$，它们有相同的 Smith 标准形。由@thm:canf-similarity得，对某个常数可逆的$S$有$M' = S^{-1}MS$。于是$xI - M' = S^{-1}(xI - M)S$，两个束严格等价。
3. 论文把这些因子称作$(x - \lambda)^e$*Elementartheiler*，"初等因子"这一名称正源于此。论文用双变量的束来讨论，按我们的记号即$uB - vA$，只要求其行列式不恒等于$0$。
:::

::: solution exr:canf-frobenius
1. 由@prop:snf-minors可知，$\Delta_{n-1}$是 Smith 标准形前$n - 1$个对角元$d_1 \cdots d_{s-1}$的乘积，而$\Delta_n = \chi_A$是所有对角元的乘积。所以由@thm:canf-cayley-hamilton可得$\chi_A / \Delta_{n-1} = d_s = m_A$。
2. $(xI - A)\operatorname{adj}(xI - A) = \chi_A I$，所以 $\Delta_{n-1}(xI - A)C(x) = \Delta_{n-1} m_A I$。由于 $F[x]$是一个整环，可以约去 $\Delta_{n-1} \neq 0$。
3. 对于矩阵@ex:canf-ranks，$\operatorname{adj}(xI - A)$中的每一个元素都是$x - 2$的倍数。$(4, 4)$处的元素是$(x - 2)^3$，$(1, 2)$处的元素是$(x - 2)(x + 1)$，因此$\Delta_3 = x - 2$，且$m_A = (x - 2)^3(x + 1)/(x - 2) = (x - 2)^2(x + 1)$，如示例所示。
:::

::: solution exr:canf-compute
1. 对于$A$，该包提供$x - 2$和$x^3 - 3x^2 + 4 = (x - 2)^2(x + 1)$，以及
$$ R(A) = (2) \oplus \begin{pmatrix} 0 & 0 & -4 \\ 1 & 0 & 0 \\ 0 & 1 & 3 \end{pmatrix} . $$
对称矩阵$A + A^{\mathsf T}$的单一不变因子为$x^4 - 10x^3 + 3x^2 + 92x - 32 = (x - 4)(x^3 - 6x^2 - 21x + 8)$，因此其有理标准形是该多项式的伴随矩阵，其最后一列是$(32, -92, -3, 10)$。
2. `Jordan`返回块$J_3(1)$、$J_2(1)$、$J_1(-2)$，并报告这些块填满$\mathbb{Q}^6$，对每一个$S$都成立。该包的测试在$300$个随机情形下做了这一检验。
3. 用$2 \times 10^4$个样本做的一次试验，得到约$99.5\%$个循环矩阵，约$13\%$个特征多项式$\chi_A$分裂的矩阵。只有当$\chi_A$有重根且矩阵还满足特殊条件时，矩阵才不是循环矩阵，所以这种情况很罕见。随机的三次多项式$\chi_A$很少有三个有理根。
:::
