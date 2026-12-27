---
title: 手算有理标准形与若尔当标准形
---

## 方法

设$A$是域$F$上的$n \times n$矩阵。由@thm:canf-presentation，矩阵$xI - A$给出$F[x]$-模$V_A$的一个表示，其中$x$的作用是$A$。因此，只需计算$xI - A$在$F[x]$上的Smith标准形，就能得到全部信息：

1. 其首一对角项的次数至少为$1$的不变因子是$d_1 \mid \dots \mid d_s$，且$A$相似于$C(d_1) \oplus \dots \oplus C(d_s)$（@thm:canf-rational）；
2. $(x - \lambda)^e$在$d_i$的因式分解中的素数幂是初等因子，当它们都具有这种形式时，$A$相似于Jordan块$J_e(\lambda)$的和（@thm:canf-jordan）；
3. 两个矩阵相似当且仅当它们的矩阵$xI - A$和$xI - B$有相同的Smith标准形（@thm:canf-similarity）。

乘积$d_1 \cdots d_s$是特征多项式$\chi_A$，$d_s$是最小多项式。作为对Jordan标准形的检验，具有$e \geq k$的$J_e(\lambda)$块数为$\operatorname{rank}(A - \lambda I)^{k-1} - \operatorname{rank}(A - \lambda I)^k$（@prop:canf-block-count）。@fig:pidm-jordan展示了从对角形到块的过渡。

::: figure fig:pidm-jordan {fig=a6-pidm-jordan width=0.95}
从$xI - C$的Smith标准形到$C$的Jordan标准形。左：对角矩阵$1, 1, x - 1, (x - 1)^2(x + 1)$。中：按特征值排序的初等因子$x - 1$、$(x - 1)^2$和$x + 1$。右：Jordan标准形$J_1(1) \oplus J_2(1) \oplus J_1(-1)$，每个初等因子对应一个块。
:::

## 一个三阶矩阵

::: example ex:pidm-canonical-three (一个特征值，两个块)
设
$$ B = \begin{pmatrix} 3 & 1 & -1 \\ 0 & 2 & 0 \\ 1 & 1 & 1 \end{pmatrix}, \qquad xI - B = \begin{pmatrix} x - 3 & -1 & 1 \\ 0 & x - 2 & 0 \\ -1 & -1 & x - 1 \end{pmatrix} . $$
位置$(1, 2)$处的$-1$是单位元。交换$C_1$和$C_2$把它移到角落，再用$R_2 + (x - 2)R_1$和$R_3 - R_1$清除它的列，用$C_2 + (x - 3)C_1$和$C_3 + C_1$清除它的行：
$$ \begin{pmatrix} -1 & x - 3 & 1 \\ x - 2 & 0 & 0 \\ -1 & -1 & x - 1 \end{pmatrix} \to \begin{pmatrix} -1 & 0 & 0 \\ 0 & (x - 2)(x - 3) & x - 2 \\ 0 & -(x - 2) & x - 2 \end{pmatrix} . $$
剩下的块是$(x - 2)M$，并带有$M = \begin{pmatrix} x - 3 & 1 \\ -1 & 1 \end{pmatrix}$。矩阵$M$有单位元$1$，且$\det M = (x - 3) + 1 = x - 2$，因此它的Smith标准形是$\operatorname{diag}(1, x - 2)$，并且$M$的操作对应于$(x - 2)M$的操作。改变$R_1$的符号后，$xI - B$的Smith标准形为
$$ \operatorname{diag}\bigl(1, \ x - 2, \ (x - 2)^2\bigr) . $$
所以$B$的不变因子是$x - 2$和$(x - 2)^2$，并有$\chi_B = (x - 2)^3$和$m_B = (x - 2)^2$。它的有理标准形是$C(x - 2) \oplus C(x^2 - 4x + 4)$，Jordan标准形是$J_1(2) \oplus J_2(2)$。检验：$B - 2I = \begin{pmatrix} 1 & 1 & -1 \\ 0 & 0 & 0 \\ 1 & 1 & -1 \end{pmatrix}$的秩为$1$，因此有$3 - 1 = 2$个块，且$(B - 2I)^2 = 0$。
:::

## 两个四阶矩阵

::: example ex:pidm-canonical-four (相同特征多项式，不相似)
设
$$ C = \begin{pmatrix} 0 & 1 & 0 & 0 \\ -1 & 2 & 0 & 0 \\ 0 & 0 & 1 & 0 \\ 3 & -1 & 2 & -1 \end{pmatrix}, \qquad D = \begin{pmatrix} 0 & 1 & 0 & 0 \\ 0 & 1 & 1 & 0 \\ 1 & -1 & 2 & 0 \\ 3 & -1 & 2 & -1 \end{pmatrix} . $$
两者都有$\chi = (x - 1)^3(x + 1)$。每个矩阵的最后一列都是$-e_4$，所以$\chi$等于$x + 1$乘左上角$3 \times 3$块的特征多项式，且两个块的特征多项式都是$(x - 1)^3$。

对于$C$，交换$xI - C$的$C_1$和$C_2$，把元素$-1$移到角落，并用$R_2 + (x - 2)R_1$、$R_4 + R_1$和$C_2 + xC_1$清除。第$2$行变为$(0, (x - 1)^2, 0, 0)$，因为$1 + x(x - 2) = (x - 1)^2$。剩下的$3 \times 3$块是
$$ \begin{pmatrix} (x - 1)^2 & 0 & 0 \\ 0 & x - 1 & 0 \\ x - 3 & -2 & x + 1 \end{pmatrix} . $$
它的元素$-2$是$\mathbb{Q}[x]$的单位。用乘数$\tfrac{x - 1}{2}$、$\tfrac{x - 3}{2}$和$\tfrac{x + 1}{2}$清除它的列和行，得到单位$-2$和$2 \times 2$块
$$ (x - 1) \begin{pmatrix} x - 1 & 0 \\ \tfrac{x - 3}{2} & \tfrac{x + 1}{2} \end{pmatrix} . $$
在内矩阵中，用第$1$列减去第$2$列，使元素$(2, 1)$等于$-2$，这是一个单位，其行列式为$\tfrac{1}{2}(x - 1)(x + 1)$。因此它的Smith标准形是$\operatorname{diag}(1, (x - 1)(x + 1))$，而$xI - C$的Smith标准形是
$$ \operatorname{diag}\bigl(1, \ 1, \ x - 1, \ (x - 1)^2(x + 1)\bigr) . $$
初等因数是 $x - 1$、$(x - 1)^2$ 和 $x + 1$，因此 $C$ 与 $J_1(1) \oplus J_2(1) \oplus J_1(-1)$ 相似，如同 @fig:pidm-jordan。检验：$C - I$ 的秩为 $2$，所以特征值 $1$ 有 $4 - 2 = 2$ 个块。

对于$D$，我们使用子式。$xI - D$在行$1, 2, 3$和列$1, 2, 3$上的$3 \times 3$子式是$(x - 1)^3$，在行$1, 2, 4$和列$2, 3, 4$上的子式是$x + 1$：
$$ \det \begin{pmatrix} x & -1 & 0 \\ 0 & x - 1 & -1 \\ -1 & 1 & x - 2 \end{pmatrix} = (x - 1)^3, \qquad \det \begin{pmatrix} -1 & 0 & 0 \\ x - 1 & -1 & 0 \\ 1 & -2 & x + 1 \end{pmatrix} = x + 1 . $$
它们互素，所以 $\Delta_3 = 1$，且Smith标准形为 $\operatorname{diag}(1, 1, 1, (x - 1)^3(x + 1))$。因此 $D$有一个不变因子，$V_D$是循环群，且$D$与$J_3(1) \oplus J_1(-1)$相似。验证：$D - I$的秩为 $3$，所以特征值 $1$对应一个块。

由@thm:canf-similarity可知，$C$与$D$不相似，尽管它们具有相同的特征多项式。它们甚至没有相同的最小多项式：$m_C = (x - 1)^2(x + 1)$与$m_D = (x - 1)^3(x + 1)$。
:::

这两个例子展示了两种计算方法。操作得到$P$和$Q$，我们在此没有记录，但它们需要注意单位的问题。当一个子式是单位或两个子式互素时，子式法能快速得到对角形，但大小为$k$的子式共有$\binom{n}{k}^2$个。

::: check chk:pidm-canonical
1. 求矩阵$xI - J_2(5)$和$xI - 5I_2$的Smith标准形，并由此得出这两个矩阵不相似。
2. 一个$3 \times 3$矩阵的不变因子为$x$和$x^2$。给出它的有理标准形和若尔当标准形。
3. 一个$3 \times 3$矩阵能否有不变因子$x - 1$和$(x - 2)^2$？
:::
