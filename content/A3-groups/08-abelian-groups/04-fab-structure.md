---
title: 结构定理
---

设$G$是由两个生成元$x$和$y$以及下面两个关系给出的阿贝尔群：
$$ 2x + 4y = 0, \qquad 6x + 8y = 0 . $$
也就是说，$G = \mathbb{Z}^2 / L$，其中$L$是由$(2, 4)$和$(6, 8)$生成的子群。这个群是哪个群？我们不断改变关系和生成元，直到能直接看出答案。把第二个关系减去第一个关系的3倍：$-4y = 0$。令$x' = x + 2y$，于是第一个关系变成$2x' = 0$。现在的关系是$2x' = 0$和$4y = 0$，而$x'$和$y$仍然生成$G$。因此$G \cong \mathbb{Z}/2 \times \mathbb{Z}/4$。这些就是Smith标准形对生成元和关系所进行的步骤。

## 关系矩阵

设$G$由$g_1, \dots, g_n$生成，设$K \leq \mathbb{Z}^n$为关系子群，如@prop:fab-quotient-of-zn所述。由@thm:fab-subgroup-free可知，$K$有有限基$k_1, \dots, k_m$。以$k_1, \dots, k_m$为行的$m \times n$矩阵$A$是$G$的一个关系矩阵。对于任意$m \times n$整数矩阵$A$，记
$$ R(A) = \{ aA : a \in \mathbb{Z}^m \} \leq \mathbb{Z}^n $$
为由行生成的子群。则$G \cong \mathbb{Z}^n / R(A)$。关系矩阵的行数也可能多于$K$的一个基，只要它的行生成$K$。

::: lemma lem:fab-change-presentation (改变关系与生成元)
设$A$是$m \times n$整数矩阵，且$P$和$Q$都是单模矩阵。则
$$ \mathbb{Z}^n / R(A) \cong \mathbb{Z}^n / R(PAQ) . $$
:::

::: proof
$PA$的行是$A$的行的整数线性组合，因此$R(PA) \subseteq R(A)$。由于$A = P^{-1}(PA)$，也得$R(A) \subseteq R(PA)$，二者相等。映射$\psi \colon \mathbb{Z}^n \to \mathbb{Z}^n$、$\psi(v) = vQ$是同构，其逆为$v \mapsto v Q^{-1}$。它将$R(A)$映射到$R(AQ)$，因为$(aA) Q = a(AQ)$。所以$\psi$诱导出同构$\mathbb{Z}^n / R(A) \to \mathbb{Z}^n / R(AQ) = \mathbb{Z}^n / R(PAQ)$。
:::

对$A$做行运算，就是把关系换成生成同一子群的一组新关系。列运算就是改变生成元。在示例中，列运算“从第2列减去第1列的2倍”对应新的生成元$x' = x + 2y$。

## 定理

设$D = PAQ$是$A$的Smith标准形，对角元为$d_1, \dots, d_r$，其中$r = \min(m, n)$。$D$的行是$d_1 e_1, \dots, d_r e_r$，可能还有零行，所以
$$ R(D) = d_1 \mathbb{Z} \times \dots \times d_r \mathbb{Z} \times \{0\} \times \dots \times \{0\} , $$
当$\{0\}$$n - r$个因子时$n > r$。两个子群乘积的商，等于各商群的乘积。所以
$$ \mathbb{Z}^n / R(A) \cong \mathbb{Z}/d_1 \times \dots \times \mathbb{Z}/d_r \times \mathbb{Z}^{n - r} . $$ {#eq:fab-quotient}
当$d_i = 1$时，该因子是平凡群，可以略去；当$d_i = 0$时，该因子是$\mathbb{Z}/0 = \mathbb{Z}$。

::: theorem thm:fab-structure (有限生成阿贝尔群)
每个有限生成阿贝尔群$G$都同构于
$$ \mathbb{Z}^s \times \mathbb{Z}/d_1 \times \dots \times \mathbb{Z}/d_t $$
其中$s \geq 0$为整数，$d_1, \dots, d_t \geq 2$为整数且满足$d_1 \mid d_2 \mid \dots \mid d_t$。数$s$和数$d_1, \dots, d_t$由$G$唯一确定。
:::

::: proof
存在性。选取生成元和关系矩阵$A$，使得$G \cong \mathbb{Z}^n / R(A)$。由@thm:fab-smith和@lem:fab-change-presentation，$G \cong \mathbb{Z}^n / R(D)$，其中$D$是$A$的Smith标准形。方程@eq:fab-quotient给出乘积。去掉含$d_i = 1$的因子，并合并$\mathbb{Z}$的因子，包括含$d_i = 0$的因子和最后的$n - r$。剩下的$d_i \geq 2$仍依次互相整除。

唯一性。在这个乘积中，扭点子群是$\{0\} \times \mathbb{Z}/d_1 \times \dots \times \mathbb{Z}/d_t$，因为一个元素具有有限阶当且仅当它在$\mathbb{Z}^s$中的坐标为$0$。同构把扭点元素映为扭点元素。所以$T(G)$在同构意义下由$G$唯一确定，$G / T(G) \cong \mathbb{Z}^s$也一样。由@thm:fab-rank-invariant，$s$是唯一确定的。有限群$T(G) \cong \mathbb{Z}/d_1 \times \dots \times \mathbb{Z}/d_t$通过下一节的@thm:fab-uniqueness确定$d_i$。
:::

::: definition def:fab-invariant-factors (不变因子)
@thm:fab-structure中的数$d_1, \dots, d_t$是$G$的**不变因子**，而$s$是$G$的*秩*。
:::

对自由阿贝尔群，“秩”的这两种含义是一致的。结构定理有三个推论，我们经常用到。

::: corollary cor:fab-torsion-free (无挠群是自由群)
设$G$是秩为$s$的有限生成阿贝尔群。

1. 扭点子群$T(G)$是有限的，且$G \cong \mathbb{Z}^s \times T(G)$。
2. 如果$G$是无挠的，则$G$是秩为$s$的自由群。
3. 如果$G$是有限的，则$s = 0$和$|G| = d_1 d_2 \cdots d_t$。
:::

::: proof
按@thm:fab-structure把$G \cong \mathbb{Z}^s \times H$写成$H = \mathbb{Z}/d_1 \times \dots \times \mathbb{Z}/d_t$。唯一性的证明表明$T(G) \cong H$，且它是有限的，这就得到第1部分。若$G$无挠，则$H$是平凡的，且$G \cong \mathbb{Z}^s$。若$G$有限，则$\mathbb{Z}^s$有限，所以$s = 0$，且$|G| = |H| = d_1 \cdots d_t$。
:::

第二部分对非有限生成群不成立：$\mathbb{Q}$是无挠的但不是自由群（@exr:fab-q-not-free）。

## 读出群的结构

::: algorithm alg:fab-structure (关系矩阵的群)
输入：一个$m \times n$整数矩阵$A$。输出：秩$s$以及$\mathbb{Z}^n / R(A)$的不变因子。

1. 用@alg:fab-smith计算$A$的Smith标准形$D$。
2. 令$s$等于$n$减去$D$中非零对角元的个数。
3. 返回$s$，以及$D$中不小于2的对角元（按顺序）。
:::

`smith`包中的函数`Structure`按以下步骤执行。

::: example ex:fab-structure (由关系定义的群)
1. 对于本节开头的两个关系$(2, 4)$和$(6, 8)$，$A = \begin{pmatrix} 2 & 4 \\ 6 & 8 \end{pmatrix}$。第2行减去第1行的3倍，然后第2列减去第1列的2倍，再把第2行乘以$-1$倍，得到$D = \operatorname{diag}(2, 4)$。所以$G \cong \mathbb{Z}/2 \times \mathbb{Z}/4$，且$|G| = 8 = |\det A|$。列变换对应矩阵$Q = \begin{pmatrix} 1 & -2 \\ 0 & 1 \end{pmatrix}$，所以映射$(a, b) \mapsto (a, b - 2a)$后接模2和模4的约化，是$\mathbb{Z}^2$到$\mathbb{Z}/2 \times \mathbb{Z}/4$的满同态，其核为$L$。
2. $\mathbb{Z}^3$中的行$(2, 4, 4)$和$(-6, 6, 12)$有Smith标准形，对角元为$2, 6$。所以$\mathbb{Z}^3 / R(A) \cong \mathbb{Z}/2 \times \mathbb{Z}/6 \times \mathbb{Z}$，秩为1。
3. 群$\mathbb{Z}/6 \times \mathbb{Z}/10 \times \mathbb{Z}/15$的关系矩阵是$\operatorname{diag}(6, 10, 15)$。这个矩阵是对角矩阵，但不是Smith标准形。它的元素满足$\gcd$$1$，它的$2 \times 2$阶子式为$60$，$90$和$150$的$\gcd$$30$，而它的行列式为$900$。所以Smith标准形是$\operatorname{diag}(1, 30, 30)$，这个群是$\mathbb{Z}/30 \times \mathbb{Z}/30$。
:::

## 子格的指数

::: proposition prop:fab-index-det (指数就是行列式)
设$A$为一个$n \times n$整数矩阵。若$\det A \neq 0$，则$\mathbb{Z}^n / R(A)$是有限的，阶为$|\det A|$。若$\det A = 0$，则是无限的。
:::

::: proof
设$D = PAQ$是Smith标准形。则$\det D = \det P \det A \det Q = \pm \det A$。若$\det A \neq 0$，所有$d_i$都为正，由@eq:fab-quotient知商群有$d_1 \cdots d_n = |\det A|$个元素。若$\det A = 0$，则$d_n = 0$，商群就有因子$\mathbb{Z}$。
:::

这个命题配了一幅图。$A$的各行张成一个平行四边形；在高维情形下，它张成一个平行多面体。它的体积由@thm:det-volume可知为$|\det A|$。取点$s_1 a_1 + \dots + s_n a_n$，其中$0 \leq s_i < 1$，而$a_1, \dots, a_n$是这些行。模$R(A)$的每个陪集与这个盒子恰好交于一点：从$v$中减去其坐标$s_i$的整数部分。因此，这个盒子中有$|\det A|$个点属于$\mathbb{Z}^n$，每个点对应$\mathbb{Z}^n / R(A)$中的一个元素。在@fig:fab-opening中，盒子里有 5 个点；在@fig:fab-torus中，有 12 个。

取由$(2, 4)$和$(4, 2)$张成的$L$，其中$\det = 4 - 16 = -12$。把第2列减去第1列的2倍，再把第2行减去第1行的2倍：
$$ \begin{pmatrix} 2 & 4 \\ 4 & 2 \end{pmatrix} \to \begin{pmatrix} 2 & 0 \\ 4 & -6 \end{pmatrix} \to \begin{pmatrix} 2 & 0 \\ 0 & -6 \end{pmatrix} . $$
所以$\mathbb{Z}^2 / L \cong \mathbb{Z}/2 \times \mathbb{Z}/6$。取$Q = \begin{pmatrix} 1 & -2 \\ 0 & 1 \end{pmatrix}$，则映射
$$ f(x, y) = (x \bmod 2, \ (y - 2x) \bmod 6) $$
把$\mathbb{Z}^2$满射到$\mathbb{Z}/2 \times \mathbb{Z}/6$，核为$L$。@fig:fab-torus用各点的像给盒子里的12个点做标记。若把盒子的对边粘合起来，就得到一个环面，环面上的这12个点构成群$\mathbb{Z}/2 \times \mathbb{Z}/6$。

::: figure fig:fab-torus {fig=a3-fab-torus width=1.0}
当$L$由$(2, 4)$和$(4, 2)$张成时，商群为$\mathbb{Z}^2 / L$。(a) 盒子中由两个向量张成的区域里有$\mathbb{Z}^2$的12个点，用$f(x, y) = (x \bmod 2, (y - 2x) \bmod 6)$标记，没有标签重复。(b) 群$\mathbb{Z}/2 \times \mathbb{Z}/6$。虚线箭头表示加$(0, 1)$，并且到一行末尾时绕回下一行；实线箭头表示加$(1, 0)$。
:::

::: check chk:fab-structure
1. 求$A = \begin{pmatrix} 3 & 6 \\ 6 & 3 \end{pmatrix}$对应的群$\mathbb{Z}^2 / R(A)$。
2. 求一个群，其生成元为$x, y, z$，关系为$2x = 0$、$3y = 0$和$x + y + z = 0$。
3. 当$A$是@fig:fab-smith-steps的矩阵时，$\mathbb{Z}^3 / R(A)$有多少个元素？
:::
