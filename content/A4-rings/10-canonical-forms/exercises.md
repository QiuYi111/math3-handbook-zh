---
title: 练习
---

::: exercise exr:canf-rational-from-factors {level=1}
矩阵$A$在$\mathbb{Q}$上的不变因子为$x + 1$、$(x + 1)(x - 2)$和$(x + 1)(x - 2)^2$。求它的阶，以及$\chi_A$和$m_A$，并写出它的有理标准形。
:::

::: exercise exr:canf-jordan-from-divisors {level=1}
矩阵$A$在$\mathbb{C}$上的初等因子是$(x - 1)^3$、$x - 1$、$(x + 2)^2$、$x + 2$和$x - i$。写出它的若尔当标准形和不变因子，并求出$\chi_A$和$m_A$。
:::

::: exercise exr:canf-similar-three {level=1}
在$\mathbb{Q}$上，这组矩阵中哪两个相似？请用不变因子判断。
$$ A = \begin{pmatrix} 2 & 1 & 0 \\ 0 & 2 & 0 \\ 0 & 0 & 2 \end{pmatrix}, \quad B = \begin{pmatrix} 2 & 0 & 1 \\ 0 & 2 & 0 \\ 0 & 0 & 2 \end{pmatrix}, \quad C = \begin{pmatrix} 2 & 1 & 0 \\ 0 & 2 & 1 \\ 0 & 0 & 2 \end{pmatrix} . $$
:::

::: exercise exr:canf-cayley-check {level=1}
设$A = \begin{pmatrix} 1 & 2 \\ 3 & 4 \end{pmatrix}$。求$\chi_A$，验证$\chi_A(A) = 0$，并求$A$的不变因子。
:::

::: exercise exr:canf-smith-three {level=2}
设
$$ A = \begin{pmatrix} 3 & 1 & 0 \\ -1 & 1 & 0 \\ 0 & 0 & 2 \end{pmatrix} . $$
通过行变换和列变换，把$xI - A$化为$\mathbb{Q}[x]$上的Smith标准形。然后写出$A$的有理标准形和若尔当标准形。
:::

::: exercise exr:canf-minpoly-from-smith {level=2}
设$A$是$\mathbb{Q}$上的$6 \times 6$矩阵，$xI - A$的Smith标准形为$\operatorname{diag}(1, 1, 1, x, x(x - 1), x(x - 1)^2)$。求$\chi_A$、$m_A$，以及$A$的若尔当标准形和秩。$A$是否可以对角化？
:::

::: exercise exr:canf-nilpotent-classes {level=2}
列出幂零$3 \times 3$矩阵的相似类，并给出每一类的不变因子以及$N$和$N^2$的秩。幂零$5 \times 5$矩阵有多少个类？
:::

::: exercise exr:canf-transpose {level=2}
证明：域上的每个方阵$A$都与它的转置$A^{\mathsf T}$相似，且@thm:canf-similarity。把你的证明与@exr:rcf-transpose比较。
:::

::: exercise exr:canf-f2-classes {level=2}
列出含$2$个元素的域上$2 \times 2$矩阵的相似类，每一类给出一个矩阵，并给出该类的大小。其中哪些类是$\mathrm{GL}_2$的共轭类？与对称群$S_3$的共轭类比较。
:::

::: exercise exr:canf-diagonalizable {level=2}
判断下列矩阵中哪些可以在$\mathbb{Q}$上对角化，哪些可以在$\mathbb{R}$上对角化，哪些可以在$\mathbb{C}$上对角化。

1. $\begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix}$.
2. $\begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$.
3. 一个矩阵$A$，其中$A^3 = A$。
4. $F^3$上循环置换$e_1 \mapsto e_2 \mapsto e_3 \mapsto e_1$的矩阵。

对于第3部分，在含$2$个元素的域上会有什么变化？
:::

::: exercise exr:canf-presentation-dimension {level=3}
这道题通过计算维数，来证明@thm:canf-presentation的第二个包含关系。

1. 设$K = (xI - A)F[x]^n$。证明常数列的类在$F$上张成$F[x]^n / K$，所以它的维数至多为$n$。
2. 由此推出，由$\varepsilon$诱导的满射$F[x]^n / K \to V_A$是同构。
3. 用另一种方法求$F[x]^n / K$的维数：利用$xI - A$的Smith标准形和$\det(xI - A)$的次数。
:::

::: exercise exr:canf-real-similar {level=3}
证明@prop:canf-field-extension的第2部分对$F = \mathbb{R}$和$E = \mathbb{C}$成立，不用不变因子。设$AS = SB$，其中$S = U + iV$可逆，且$U$和$V$都是实矩阵。证明对每个实数$t$，都有$A(U + tV) = (U + tV)B$。然后证明$\det(U + tV)$是$t$的多项式，但不恒等于$0$，并找出一个实数$t$，使$U + tV$可逆。
:::

::: exercise exr:canf-classes-three {level=3}
设$F$是含$q$个元素的有限域。证明$F$上的$3 \times 3$矩阵有$q^3 + q^2 + q$个相似类，且$\mathrm{GL}_3(F)$有$q^3 - q$个共轭类。用@exr:rcf-f2-classes验证第一个计数。
:::

::: exercise exr:canf-commuting {level=3}
设$A$是$F$上的$n \times n$矩阵。

1. 证明$n \times n$矩阵$S$与$A$可交换，当且仅当$v \mapsto Sv$是$F[x]$-模同态$V_A \to V_A$。
2. 设$V_A$是循环的，$V_A \cong F[x]/(d)$。证明每个同态$F[x]/(d) \to F[x]/(d)$都是由某个类$\bar g$给出的乘法。由此推出，与$A$可交换的矩阵都是多项式$g(A)$，并且它们构成一个维数为$n$的空间。
3. 对一般的$A$，其不变因子为$d_1, \dots, d_s$。证明与$A$可交换的矩阵构成一个维数为$\sum_{i, j} \deg \gcd(d_i, d_j)$的空间。利用$\operatorname{Hom}(F[x]/(a), F[x]/(b)) \cong F[x]/(\gcd(a, b))$，就像@prop:modh-hom-cyclic中的循环群情形那样。
:::

::: exercise exr:canf-weierstrass {level=4 source=weierstrass1868}
韦伊斯特拉斯用$xB - A$在$F[x]$上的初等因子，对二次型对进行了分类，也就是对称矩阵的线性束$xB - A$的分类[@weierstrass1868]。两个$F$上的$n \times n$矩阵线性束$xB - A$和$xB' - A'$称为*严格等价*，如果$P(xB - A)Q = xB' - A'$，其中$P$和$Q$是可逆常数矩阵。

1. 设$B$和$B'$可逆。证明$xB - A$与$xI - B^{-1}A$严格等价。
2. 证明这类线性束的魏尔斯特拉斯定理：$xB - A$和$xB' - A'$严格等价，当且仅当它们在$F[x]$上有相同的Smith标准形。
3. 找出论文给初等因子起的名称，以及论文在“$B$可逆”这一条件处所要求的、关于线性束行列式的条件。
:::

::: exercise exr:canf-frobenius {level=4 source=frobenius1879}
弗罗贝尼乌斯从$xI - A$的各阶子式的最大公因式中读出不变因子[@frobenius1879]。其中最后一个给出极小多项式。设$\Delta_{n-1}$为$xI - A$的$(n - 1) \times (n - 1)$子式的首一最大公因式。

1. 证明$m_A = \chi_A / \Delta_{n-1}$，并结合@prop:snf-minors与@thm:canf-cayley-hamilton。
2. 伴随矩阵$\operatorname{adj}(xI - A)$的元素是这些余子式，带符号。因此$\operatorname{adj}(xI - A) = \Delta_{n-1} C(x)$对矩阵$C(x)$在域$F[x]$上成立。证明$(xI - A) C(x) = m_A(x) I$。
3. 检查@ex:canf-ranks中矩阵$A$的这两个部分。
:::

::: exercise exr:canf-compute {level=2 compute=true}
使用包 `examples/A4/canonical`。

1. 求@ex:canf-ranks中矩阵$A$以及$A + A^{\mathsf T}$的不变因子和有理标准形。
2. 构建 $J = J_3(1) \oplus J_2(1) \oplus J_1(-2)$，并用一个随机可逆整数矩阵 $S$将其隐藏为 $SJS^{-1}$。验证 `Jordan`能否再次找到 $J$的块。
3. 取$10^4$个随机$3 \times 3$矩阵，元素取自$-2$到$2$。统计$V_A$是循环的频次，即$A$只有一个不变因子的频次，以及`Jordan`报告$\chi_A$在$\mathbb{Q}$上分裂的频次。
:::

## 讨论

- A2 给出了三种证明：一种针对有理标准形，一种针对若尔当标准形，一种针对凯利-哈密顿定理。本章给出一个定理，并从中推出这三种结论。与朋友讨论：每种方法揭示了什么，又是其他方法所掩盖的？
- 约当形式需要特征值，而有理形式不需要。讨论在精确算术中应计算哪种形式，在浮点运算中应计算哪种形式，其中对$A$的微小改变可能改变块的结构。
- 一个小项目：对$q = 2, 3, 5$，列出$q$元域上所有$2 \times 2$矩阵，按不变因子分类，并将各类大小与@prop:canf-classes-gl2比较。
