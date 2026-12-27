---
title: 答案与解法
---

## 自我检测

::: answer chk:inv-direct-sums
不对。向量$(1, 1, 0)$属于前两条直线的和空间，所以对$j = 3$，测试3不成立。测试4也不成立：三条直线张成平面$z = 0$，它的维数是$2$，不是$3$。任意两条直线只在$0$处相交，如@pit:inv-pairwise所示。
:::

::: answer chk:inv-projections
是的：$P^2 = \begin{bmatrix} 1 & 1 \\ 0 & 0 \end{bmatrix} = P$。它的像是过$(1, 0)$的直线，核是过$(1, -1)$的直线，因此它沿第二条直线把空间投影到第一条直线上。它不是正交投影，因为$P^{\mathsf T} \neq P$（@prop:inv-orthogonal-case）。
:::

::: answer chk:inv-invariant
$\begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}(1, 1) = (3, 3)$，所以这条直线是不变的：$(1, 1)$是特征向量。$\begin{bmatrix} 1 & 2 \\ 0 & 1 \end{bmatrix}(1, 1) = (3, 1)$不在这条直线上，所以这条直线在第二个矩阵下不是不变的。
:::

::: answer chk:inv-block-triangular
$Ae_1 = (1, 0, 4)$、$Ae_2 = (2, 3, 5)$和$Ae_3 = (0, 0, 6)$。只有$\operatorname{span}(e_1, e_3)$是不变的。在基$e_1, e_3, e_2$下，矩阵是$\begin{bmatrix} 1 & 0 & 2 \\ 4 & 6 & 5 \\ 0 & 0 & 3 \end{bmatrix}$。左上角的块$\begin{bmatrix} 1 & 0 \\ 4 & 6 \end{bmatrix}$的特征值是$1$和$6$，商空间的特征值是$3$。所以$A$的特征值是$1$、$6$和$3$。
:::

::: answer chk:inv-triangularization
它的特征多项式是$x^2 + 1$，它在$\mathbb{R}$上不能分解为一次因式的乘积。所以由@thm:inv-triangularization可知，它在$\mathbb{R}$上不能三角化。在$\mathbb{C}$上可以三角化，对角线上的元素为$i$和$-i$。
:::

::: answer chk:inv-commuting
$S$的特征子空间是$e_1$和$e_2$这两条直线。如果$ST = TS$成立，那么这两条直线在$T$下都不变，所以$Te_1$是$e_1$的倍数，$Te_2$是$e_2$的倍数，从而$T$是对角矩阵。每个对角矩阵$T$都与$S$可交换。所以答案是：所有对角矩阵。
:::

## 练习题

::: solution exr:inv-direct-test
1. 直接：这三个向量是三角矩阵的列向量，其行列式为$1$，因此它们构成一组基（测试5）。
2. 不是直和：$\dim U + \dim W = 3 + 2 > 4$。交集是过$(0, 0, 1, 1)$的直线，所以$(0, 0, 1, 1) = (0, 0, 1, 1) + 0 = 0 + (0, 0, 1, 1)$有两种分解方式。
3. 是直和：$1$、$x$和$1 + x + x^2$线性无关，所以它们构成$\mathcal{P}_2$的一组基。
4. 是直和：同时满足$A^{\mathsf T} = A$和$A^{\mathsf T} = -A$的矩阵满足$A = -A$，所以$A = 0$。和是整个空间，因为$A = \tfrac{1}{2}(A + A^{\mathsf T}) + \tfrac{1}{2}(A - A^{\mathsf T})$。
:::

::: solution exr:inv-projection-along
1. $M = \begin{bmatrix} 1 & 1 \\ 2 & -1 \end{bmatrix}$和$M^{-1} = \tfrac{1}{3}\begin{bmatrix} 1 & 1 \\ 2 & -1 \end{bmatrix}$。由@eq:inv-oblique得$P = \tfrac{1}{3}\begin{bmatrix} 1 & 1 \\ 2 & 2 \end{bmatrix}$。于是$P(1, -1) = 0$，$P(1, 2) = (1, 2)$，且$P^2 = P$。
2. 把$v = p + t(1, 0, 0)$画成平面内的$p$与它的和。$p$各元素之和为$0$，所以$t = v_1 + v_2 + v_3$，于是$Pv = (-v_2 - v_3, v_2, v_3)$。因此$P = \begin{bmatrix} 0 & -1 & -1 \\ 0 & 1 & 0 \\ 0 & 0 & 1 \end{bmatrix}$。
:::

::: solution exr:inv-diagonal-invariant
1. $De_j = d_j e_j$位于$e_j$的张成空间中，所以任意子集的张成都是不变的。子集共有$2^3 = 8$个，从空集（张成子空间$\{0\}$）到全集。
2. 一条不变直线由一个特征向量（@prop:inv-eigen-line）张成。特征值$1, 2, 3$互不相同，因此每个特征子空间是一条直线，不变直线就是三条坐标轴。
3. 否：$D(1, 1, 0) = (1, 2, 0)$不在平面$x = y$内。
4. 设$U$是不变子空间。由@lem:inv-restriction-diagonalizable的证明可知$U = (U \cap E_1) \oplus (U \cap E_2) \oplus (U \cap E_3)$，其中$E_j$是$e_j$的轴。每个$U \cap E_j$要么是$\{0\}$，要么是这个轴，所以$U$是$\{e_1, e_2, e_3\}$中某个子集的张成空间。
:::

::: solution exr:inv-check-invariant
$Ae_1 = 2e_1$，所以$\operatorname{span}(e_1)$是不变子空间，其上限制为$[2]$。$Ae_2 = (1, 2, 0)$不是$e_2$的倍数，所以$\operatorname{span}(e_2)$不是不变子空间。$\operatorname{span}(e_1, e_2)$是不变子空间，其上限制为$\begin{bmatrix} 2 & 1 \\ 0 & 2 \end{bmatrix}$。$Ae_3 = 3e_3$，所以$\operatorname{span}(e_3)$是不变子空间，其上限制为$[3]$。$A(1, 0, 1) = (2, 0, 3)$不是$(1, 0, 1)$的倍数，所以$\operatorname{span}(e_1 + e_3)$不是不变子空间。
:::

::: solution exr:inv-rotation
1. $R$的矩阵是分块对角矩阵：旋转块在$xy$平面上，$1$在$z$轴上。它的特征多项式是$(x - 1)(x^2 - 2x\cos\theta + 1)$。二次因式的判别式为$4\cos^2\theta - 4 < 0$，所以$1$是唯一的实特征值。它的特征子空间是$L$，因为$R - I$的秩为$2$。
2. 由第1部分和@prop:inv-eigen-line可知，唯一的不变直线是$L$。平面$L^\perp$在@ex:inv-rotations下不变。设$U$是一个不变平面，且$U \neq L^\perp$。过$0$的两个不同平面在$\mathbb{R}^3$中相交于一条直线，所以$U \cap L^\perp$是一条直线，由@prop:inv-sum-intersection可知它是不变子空间。于是它是$L$，但$L$不在$L^\perp$中。所以不存在这样的$U$。
3. 对于$\theta = \pi$，$R = \operatorname{diag}(-1, -1, 1)$。$xy$平面上的每条直线都是$-1$的特征子空间直线，所以不变子空间多得多：$L^\perp$中的每条直线、$L$中的每条直线、包含$L$的每个平面，以及$L^\perp$。
:::

::: solution exr:inv-derivative
每个$\mathcal{P}_k$在@ex:inv-derivative下都不变。设$U \neq \{0\}$是不变子空间，并取$p$为$U$中次数最高的多项式，次数为$k$。那么$p, Dp, \dots, D^k p$都在$U$中，次数分别为$k, k - 1, \dots, 0$。不同次数的多项式线性无关，所以这$k + 1$个多项式构成$\mathcal{P}_k$的一组基，从而$\mathcal{P}_k \subseteq U$。每个$U$中的多项式次数至多为$k$，所以$U \subseteq \mathcal{P}_k$，因此$U = \mathcal{P}_k$。
:::

::: solution exr:inv-shift
1. $La = \lambda a$意味着对所有$k$都有$a_{k+1} = \lambda a_k$，所以$a = a_0(1, \lambda, \lambda^2, \dots)$。每个$\lambda$都是特征值，对应的特征向量是几何数列。
2. 如果$a$满足该规则，那么$La$也满足，因为$La$在$k$处的规则就是$a$在$k + 1$处的规则。该规则在加法和数乘下保持，所以$U$是子空间。由$U$中的元素构成的序列由$a_0$和$a_1$唯一确定，所以$a \mapsto (a_0, a_1)$是从$U$到$\mathbb{R}^2$的同构，并且$\dim U = 2$。
3. $Lf = (0, 1, 1, 2, \dots) = g$和$Lg = (1, 1, 2, 3, \dots) = f + g$。所以$[L|_U] = \begin{bmatrix} 0 & 1 \\ 1 & 1 \end{bmatrix}$，其特征多项式为$x^2 - x - 1$，特征值为$\tfrac{1}{2}(1 \pm \sqrt{5})$。
:::

::: solution exr:inv-quotient-matrix
1. 第一列是$e_1$，所以$U$是不变子空间，由@prop:inv-quotient-block可知$A/U$的矩阵是$\begin{bmatrix} 4 & 5 \\ 6 & 7 \end{bmatrix}$。由@cor:inv-charpoly-factors得$\chi_A = (x - 1)(x^2 - 11x - 2)$。
2. $A(1, 1, 1) = (2, 2, 2)$，所以$U$是不变量，其特征值为$2$。在基$(1, 1, 1), e_2, e_3$下：$Ae_2 = (1, 0, 1) = (1, 1, 1) - e_2$和$Ae_3 = (1, 1, 0) = (1, 1, 1) - e_3$。因此$A/U$的矩阵是$-I$，$A$的特征值为$2$、$-1$和$-1$。
:::

::: solution exr:inv-projection-eigen
1. 若$Pv = \lambda v$且$v \neq 0$，则$\lambda v = Pv = P^2 v = \lambda^2 v$，所以$\lambda^2 = \lambda$，且$\lambda$为$0$或$1$。
2. 由@thm:inv-projection-correspondence得$V = \operatorname{im} P \oplus \ker P$。$\operatorname{im} P$中每个非零向量都是$1$的特征向量，$\ker P$中每个非零向量都是$0$的特征向量。$\operatorname{im} P$的一组基后面接上$\ker P$的一组基，得到矩阵$\operatorname{diag}(1, \dots, 1, 0, \dots, 0)$，其中有$r = \operatorname{rank} P$个1。
3. 相似矩阵具有相同的迹，对角矩阵的迹是$r$。
:::

::: solution exr:inv-compute-oblique
1. 这四个向量线性无关，程序返回
$$ P = \frac{1}{2}\begin{bmatrix} 1 & -1 & 1 & 1 \\ -1 & 1 & 1 & 1 \\ 1 & -1 & 1 & 1 \\ -1 & 1 & 1 & 1 \end{bmatrix} . $$
$W$的列映射到$0$，$U$的列映射到自身，$P^2 = P$，迹为$2 = \dim U$。
2. 不：$p_{14} = \tfrac{1}{2}$和$p_{41} = -\tfrac{1}{2}$，所以$P^{\mathsf T} \neq P$。
3. 现在 $(1, 0, 1, 0) + (0, 1, 0, 1) = (1, 1, 0, 0) + (0, 0, 1, 1)$，因此 $U \cap W$ 包含 $(1, 1, 1, 1)$。矩阵 $M$ 是奇异的，函数返回错误 `ErrNotComplement`。
:::

::: solution exr:inv-lean-kernel
如果$Tu = 0$，则$T(Su) = S(Tu) = 0$，所以$Su$在$\ker T$中。如果$v = Tx$，则$Sv = STx = T(Sx)$在$\operatorname{im} T$中。以这个例子来看，令$T = \begin{bmatrix} 1 & 0 \\ 0 & 0 \end{bmatrix}$，其中$\ker T = \operatorname{span}(e_2)$，且$S = \begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix}$。那么$Se_2 = e_1$不在$\ker T$中。这里$ST = \begin{bmatrix} 0 & 0 \\ 1 & 0 \end{bmatrix} \neq TS = \begin{bmatrix} 0 & 1 \\ 0 & 0 \end{bmatrix}$。
:::

::: hint exr:inv-projection-family
用$P_j$乘$P_1 + \dots + P_k = I$得到$P_j^2 = P_j$。每个$v$都是$P_1 v + \dots + P_k v$，所以这些像张成$V$。若$v_1 + \dots + v_k = 0$且$v_i = P_i x_i$，则作用$P_j$：除$P_j v_j = v_j$外所有项都消失。然后用@thm:inv-direct-sum-many中的测试2。
:::

::: hint exr:inv-real-odd
1. 特征多项式的次数是奇数，系数是实数，所以它既取正值也取负值，因此有一个实根。2. 特征向量是$(1, \omega^2, \omega)$。它的实部和虚部分别是$(1, -\tfrac{1}{2}, -\tfrac{1}{2})$和$(0, -\tfrac{\sqrt{3}}{2}, \tfrac{\sqrt{3}}{2})$。它们张成平面$x + y + z = 0$。
:::

::: hint exr:inv-quotient-diagonalizable
1. 由@lem:inv-restriction-diagonalizable的证明，可得$U = (U \cap E_1) \oplus \dots \oplus (U \cap E_r)$。在$E_l$内选取$U \cap E_l$的一个补空间$W_l$，令$W = W_1 \oplus \dots \oplus W_r$。2. $W$的一组特征向量基所对应的陪集，是$T/U$的一组特征向量基，该基由$V/U$中的基向量的陪集组成。3. 使用对角线上方元素全为 1、其余元素全为 0 的$3 \times 3$矩阵，其中$U = \operatorname{span}(e_1)$。
:::

::: hint exr:inv-triangularize-3
$\chi_A = (x - 2)^3$，且$A - 2I$的秩为$1$。特征子空间是平面$x = y$，由$e_3$和$(1, 1, 0)$张成。取$Q = [\,e_3 \;\; (1, 1, 0) \;\; e_1\,]$，可得$Q^{-1} A Q = \begin{bmatrix} 2 & 0 & 1 \\ 0 & 2 & -1 \\ 0 & 0 & 2 \end{bmatrix}$。
:::

::: hint exr:inv-commuting-projections
$(PQ)^2 = PQPQ = P^2 Q^2 = PQ$。对核，写成$v = (v - Qv) + Qv$。对例子，取$P = \begin{bmatrix} 1 & 0 \\ 0 & 0 \end{bmatrix}$和沿过$(1, 1)$的直线所作的正交投影$Q$。
:::

::: hint exr:inv-common-eigenvector-family
$\mathcal{F}$中的算子张成一个子空间，它是所有算子构成的空间的子空间，而所有算子构成的空间维数有限。从$\mathcal{F}$中取$T_1, \dots, T_r$，作为这个张成空间的一组基。$T_1, \dots, T_r$的公共特征向量，就是它们每个组合的公共特征向量。对$r$用归纳法求它：$T_1$的特征子空间在$T_2, \dots, T_r$下不变，且它们在该子空间上互相交换。对于三角基，重复@prop:inv-simultaneous-triangular的证明。
:::

::: hint exr:inv-nilpotent-chain
设$U \neq \{0\}$不变。在$U$的非零向量中，选$u$，使其第一个非零分量位于最靠前的位置$p$。则$u, Su, \dots, S^{n-p} u$的第一个非零分量分别在位置$p, p + 1, \dots, n$，所以它们线性无关，并张成$V_{n-p+1}$。由$p$的选取可知，$U \subseteq V_{n-p+1}$。对于$\operatorname{diag}(0, 0, 1)$，取$e_1$和$e_3$所在的直线。
:::
