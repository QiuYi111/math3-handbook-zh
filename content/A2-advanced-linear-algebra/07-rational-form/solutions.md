---
title: 答案与解法
---

## 自我检测

::: answer chk:rcf-module
$A^2 = 0$，所以$(x^2 + 3x + 5) \cdot (a, b) = (3A + 5I)(a, b) = (5a + 3b, 5b)$。使每个向量都为零的多项式是$m_A = x^2$的倍数。子模就是不变子空间（@prop:rcf-dictionary）：$\{0\}$、由$e_1$张成的直线和$\mathbb{Q}^2$。不变直线就是特征直线，而唯一的特征直线是$\ker A$。
:::

::: answer chk:rcf-cyclic
1. $C = \begin{bmatrix} 0 & 0 & -5 \\ 1 & 0 & 2 \\ 0 & 1 & 0 \end{bmatrix}$。把$xI - C$的第$1$行加上$x$倍的第$2$行，再加上$x^2$倍的第$3$行，得到$(0, 0, x^3 - 2x + 5)$。第$2, 3$行、第$1, 2$列的子式为$\det \begin{bmatrix} -1 & x \\ 0 & -1 \end{bmatrix} = 1$，所以$\chi_C = x^3 - 2x + 5$。
2. 不是：$e_1$是特征向量，所以$Z(e_1)$是一条直线，并不是平面。没有循环向量，因为$m_A = (x - 1)(x - 2)$的次数是$2$，所以对每个$v$都有$\dim Z(v) = \deg m_{A,v} \leq 2$。
:::

::: answer chk:rcf-smith
对于$\operatorname{diag}(x, x + 1)$：$D_1 = \gcd(x, x + 1) = 1$，且$D_2 = x(x + 1)$，所以 Smith 标准形为$\operatorname{diag}(1, x^2 + x)$。对于$\operatorname{diag}(x - 1, x - 1)$：$D_1 = x - 1$，且$D_2 = (x - 1)^2$，所以该矩阵已经是 Smith 标准形。
:::

::: answer chk:rcf-invariant-factors
三个数的乘积是 $\chi_A$，所以 $d_3 = (x - 3)^3 (x^2 + 1)^2 / \big((x - 3) \cdot (x - 3)(x^2 + 1)\big) = (x - 3)(x^2 + 1)$。次数相加得 $1 + 3 + 3 = 7$，且 $m_A = d_3 = (x - 3)(x^2 + 1)$。
:::

::: answer chk:rcf-rational-form
由$xI - A = \operatorname{diag}(x - 1, x - 1, x - 2)$得$D_1 = 1$、$D_2 = x - 1$和$D_3 = (x - 1)^2 (x - 2)$。不变因子是$x - 1$和$(x - 1)(x - 2) = x^2 - 3x + 2$，有理标准形是$[1] \oplus \begin{bmatrix} 0 & -2 \\ 1 & 3 \end{bmatrix}$。它不是循环矩阵，因为它有两个不变因子。
:::

::: answer chk:rcf-elementary-divisors
$x$的指数是$2, 2, 1$，$x - 1$和$x^2 - 2$各出现一次。因此$d_3 = x^2 (x - 1)(x^2 - 2)$、$d_2 = x^2$和$d_1 = x$，其尺寸为$5 + 2 + 1 = 8$。关于$\mathbb{R}$、$x^2 - 2 = (x - \sqrt{2})(x + \sqrt{2})$，其若尔当标准型为$J_1(0) \oplus J_2(0) \oplus J_2(0) \oplus J_1(1) \oplus J_1(\sqrt{2}) \oplus J_1(-\sqrt{2})$。
:::

::: answer chk:rcf-field
1. 是的，它们在$\mathbb{C}$上相似，因此在$\mathbb{Q}$上相似，依据@thm:rcf-field-independent。
2. 在$\mathbb{R}$上，是的：$\chi = x^2 - 2$有两个实根$\pm\sqrt{2}$，所以该矩阵在$\mathbb{R}$上可对角化。在$\mathbb{Q}$上，否：一个在$\mathbb{Q}$上的对角矩阵具有有理特征值，而$\pm\sqrt{2}$不是有理数。
:::

## 练习题

::: solution exr:rcf-companion
$C(x^2 - 3x + 2) = \begin{bmatrix} 0 & -2 \\ 1 & 3 \end{bmatrix}$，迹为$3$，行列式为$2$。$C(x^3 + 1) = \begin{bmatrix} 0 & 0 & -1 \\ 1 & 0 & 0 \\ 0 & 1 & 0 \end{bmatrix}$。由于$(x - 1)^3 = x^3 - 3x^2 + 3x - 1$，$C((x - 1)^3) = \begin{bmatrix} 0 & 0 & 1 \\ 1 & 0 & -3 \\ 0 & 1 & 3 \end{bmatrix}$。在每种情况下，@thm:rcf-cyclic-companion的证明中的行变换都得到$\chi$。
:::

::: solution exr:rcf-three-by-three
1. $xI - 2I = (x - 2) I$有$D_j = (x - 2)^j$。不变因子是$x - 2$，三次出现，其形式为$2I$本身。
2. 矩阵$P$将$e_1 \to e_2 \to e_3 \to e_1$映射，因此$e_1$是循环向量，具有$m_{P, e_1} = x^3 - 1$。唯一的不变因子是$x^3 - 1$，且$C(x^3 - 1) = P$。
3. $m = \chi = (x - 1)^2 (x - 2) = x^3 - 4x^2 + 5x - 2$，因此有一个不变因子，其形式为 $\begin{bmatrix} 0 & 0 & 2 \\ 1 & 0 & -5 \\ 0 & 1 & 4 \end{bmatrix}$。
:::

::: solution exr:rcf-cyclic-vector
$Ae_1 = e_1$，所以$Z(e_1)$是一条直线。对于$v = (0, 1, 1)$：$Av = (1, 1, 2)$且$A^2 v = (2, 1, 4)$。矩阵$S$以这三个向量为列，且$\det S = -1$，所以它们构成一组基，且$v$是循环的。由@thm:rcf-cyclic-companion得$S^{-1} A S = C(x^3 - 4x^2 + 5x - 2)$。
:::

::: solution exr:rcf-smith-forms
1. 枢轴$x$将其他项分割。用行$2$减去$x^2$倍的行$1$，并用列$2$减去$x$倍的列$1$。得到$\operatorname{diag}(x, x^5 - x^4)$，且$x$整除$x^4(x - 1)$。验证时，$D_1 = x$和$D_2 = x^6 - x^5$。
2. $D_1 = 1$。第$1, 2$行和第$2, 3$列的子式为$\det \begin{bmatrix} 1 & 0 \\ x & 1 \end{bmatrix} = 1$，所以$D_2 = 1$。沿第$1$行展开得$D_3 = x \cdot x^2 - 1 \cdot (0 - 1) = x^3 + 1$。史密斯标准形为$\operatorname{diag}(1, 1, x^3 + 1)$。
:::

::: solution exr:rcf-similar-pairs
四个矩阵都有$\chi = (x - 1)^2$。$B = I$的不变因子是$x - 1, x - 1$。$A$、$C$和$D$都不是标量矩阵，所以$m = (x - 1)^2 = \chi$，且每一个都只有一个不变因子$(x - 1)^2$。因此$A$、$C$和$D$彼此相似，而它们都不与$B$相似。
:::

::: solution exr:rcf-dictionary
1. 在$V_T$中存在$v \neq 0$，满足$(x - \lambda) \cdot v = 0$。
2. $V_T$是子模$W_1$与子模$W_2$的直和。
3. 某个幂$x^k$使$V_T$中的每个元素归零。
4. $S$是模映射$V_T \to V_T$（@prop:rcf-dictionary的第二部分）。
:::

::: solution exr:rcf-min-char
大小为$1 + 2 + 3 = 6$。$\chi_A = (x + 1)^3 (x - 2)^3$，且$m_A = (x + 1)(x - 2)^2$。初等因子是三次的$x + 1$、$x - 2$和$(x - 2)^2$。若尔当标准形是$J_1(-1) \oplus J_1(-1) \oplus J_1(-1) \oplus J_1(2) \oplus J_2(2)$。
:::

::: solution exr:rcf-count-classes
1. 两个。由于$x^2 + 1$在$\mathbb{Q}$上不可约，这些列表分别是单个多项式$(x^2 + 1)^2$，对应形式$C(x^4 + 2x^2 + 1)$（即开头的矩阵$B$）；以及$x^2 + 1, x^2 + 1$，对应形式$C(x^2 + 1) \oplus C(x^2 + 1)$（即矩阵$A$）。
2. 四个。$x$的初等因子是$x^2$或$x, x$，$x - 1$的初等因子是$(x - 1)^2$或$x - 1, x - 1$。四组不变因子列表是：$x^2 (x - 1)^2$；$x$和$x(x - 1)^2$；$x - 1$和$x^2 (x - 1)$；以及两次的$x(x - 1)$。
:::

::: solution exr:rcf-compute-similar
1. 兰兰、本和小金都有$\chi = x^4 - 2x^3 - x^2 + 4x - 2 = (x - 1)^2 (x^2 - 2)$。
2. $A$和$B$的不变因子是$x - 1$和$x^3 - x^2 - 2x + 2 = (x - 1)(x^2 - 2)$。$C$有一个不变因子$\chi$，因此它是循环群。所以$A \sim B$，而$C$既不与之相似。
3. $x^2 - 2$没有有理根，因此$\chi$在$\mathbb{Q}$上不分解。在$\mathbb{R}$上，同样的相似矩阵对由@thm:rcf-field-independent可知仍然相似。在$\mathbb{R}$上，$A$和$B$的若尔当标准形为$\operatorname{diag}(1, 1, \sqrt{2}, -\sqrt{2})$，$C$的若尔当标准形为$J_2(1) \oplus \operatorname{diag}(\sqrt{2}, -\sqrt{2})$。
:::

::: solution exr:rcf-lean
对$2 \times 2$矩阵利用公式$\chi_M = x^2 - (\operatorname{tr} M) x + \det M$改写，然后计算迹和行列式：

```lean
open Polynomial Matrix

example (a₀ a₁ : ℚ) :
    (!![0, -a₀; 1, -a₁] : Matrix (Fin 2) (Fin 2) ℚ).charpoly = X ^ 2 + C a₁ * X + C a₀ := by
  rw [Matrix.charpoly_fin_two]
  simp [Matrix.trace_fin_two, Matrix.det_fin_two]
```

迹是 $-a_1$，行列式是 $0 \cdot (-a_1) - (-a_0) \cdot 1 = a_0$。
:::

::: hint exr:rcf-transpose
$xI - A^{\mathsf T} = (xI - A)^{\mathsf T}$。若$P(xI - A)Q = D$为对角形，则取转置。初等矩阵的转置仍是初等矩阵，且$D^{\mathsf T} = D$。
:::

::: hint exr:rcf-f2-classes
数一数$\mathbb{F}_2$上次数之和为$3$的不变因子列表。次数为$3$的单个因子：$8$个首一三次多项式。次数为$1$的因子$d_1$整除次数为$2$的$d_2$：$2 \cdot 2 = 4$个。三个次数相同的因子，次数为$1$：$2$种。
:::

::: hint exr:rcf-commutant
设$v$是循环的。则对某个$p$有$Sv = p(T)v$。证明对每个$k$，$S T^k v = p(T) T^k v$成立。对于第二部分，在$F^2$上取$T = I$。
:::

::: hint exr:rcf-max-vector
因式分解$m_T = q_1^{e_1} \cdots q_r^{e_r}$。由于$(m_T / q_j)(T) \neq 0$，存在某个$u_j$满足$(m_T / q_j)(T) u_j \neq 0$。证明$w_j = (m_T / q_j^{e_j})(T) u_j$具有$m_{T, w_j} = q_j^{e_j}$。然后证明$w = w_1 + \dots + w_r$具有$m_{T,w} = m_T$，且满足@lem:minp-coprime-kernels。
:::

::: hint exr:rcf-cancellation
由@thm:rcf-elementary-form可知，块对角矩阵的初等因数是各块初等因数的合并。从两个列表中去掉$C$的项。
:::

::: hint exr:rcf-frobenius
两轮除法后，$(xI - B)(P_1 - Q_1)(xI - A) = (xI - B)R - S(xI - A)$。右边在$x$中次数最多为$1$。因此$P_1 = Q_1$，且$x$与$1$的系数给出$R = S$和$BS = SA$。对于矩阵多项式$W(x) = \sum_k W_k x^k$，令$W_\ell(B) = \sum_k B^k W_k$；则$S = P_\ell(B)$。对$P(x)^{-1}$同样操作，交换$A$与$B$，得到$S'$。取$I = P(x) P(x)^{-1}$在$B$处的值，并利用$B^k S = S A^k$，得$S S' = I$。
:::

::: hint exr:rcf-smith-integers
1. 用行$2$减去$3$倍的行$1$，再用列$2$减去$2$倍的列$1$，并改变符号：$\operatorname{diag}(2, 4)$。最大公约数是$D_1 = 2$和$D_2 = |\det M| = 8$。
2. 如果$PMQ = D$，其中$P$和$Q$在$\mathbb{Z}$上可逆，那么$v \mapsto Pv$把$M \mathbb{Z}^2$映满到$D \mathbb{Z}^2 = 2\mathbb{Z} \oplus 4\mathbb{Z}$上，正如@thm:rcf-rational-form的证明中那样。
:::
