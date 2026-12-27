---
title: 半单加上幂零
---

剪切$\begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}$是$I + N$，其中$N = \begin{bmatrix} 0 & 1 \\ 0 & 0 \end{bmatrix}$由一个可对角化部分和一个幂零部分组成，并且这两部分可交换。本节说明，每个复算子都以这种方式分解，而且分解方式唯一。

::: definition def:minp-semisimple (半单算子)
在$F$上的有限维空间中的一个算子$S$称为**半单算子**，当且仅当它的最小多项式是$F$上互不相同的首一不可约多项式的乘积。
:::

::: lean def:minp-semisimple
:::

在$\mathbb{C}$上，不可约多项式的次数为$1$，因此由@thm:minp-diagonalizable，复空间上的算子半单当且仅当它可对角化。在$\mathbb{R}$上，旋转90°的旋转矩阵是半单的，有$m = x^2 + 1$，但不可对角化。实矩阵半单当且仅当它在$\mathbb{C}$上可对角化（@exr:minp-semisimple-real）。这个名称来自第7章的模理论：一个算子半单，当且仅当每个不变子空间都有不变补空间。

::: theorem thm:minp-jordan-chevalley (若尔当-谢瓦莱分解) {lean="none: Mathlib has the Jordan-Chevalley decomposition with S semisimple over a perfect field, but not the form with S diagonalizable for a split characteristic polynomial"}
设$T$是有限维空间$V$（在$F$上）上的算子，且其特征多项式在$F$上分裂。则存在唯一的算子$S$和$N$，满足

1. $T = S + N$;
2. $S$可对角化且$N$幂零；
3. $SN = NS$.

$S$和$N$都是$T$的多项式。
:::

::: proof
存在性。设$m_T = (x - \lambda_1)^{e_1} \cdots (x - \lambda_k)^{e_k}$，其中$\lambda_i$互异，并设$V_1, \dots, V_k$和$E_1, \dots, E_k$分别为@thm:minp-primary-decomposition的主分量和投影。令
$$ S = \lambda_1 E_1 + \dots + \lambda_k E_k, \qquad N = T - S. $$
两者都是$T$的多项式，因为$E_i$是多项式，所以它们可交换。在$V_i$上，$S$作用为$\lambda_i I$。因此，由各$V_i$的基拼成的基由$S$的特征向量组成，$S$可对角化。在$V_i$上，$N$作用为$T - \lambda_i I$，且$(T - \lambda_i I)^{e_i}$在$V_i$上为零。取$e = \max e_i$，则$N^e$在每个$V_i$上为零，所以$N^e = 0$。

唯一性。设$T = S' + N'$是另一组这样的对。则$S'$与$T = S' + N'$可交换，因此与$T$的每个多项式可交换，特别是与$S$和$N$可交换。同样，$N'$与$S$和$N$可交换。现在$S - S' = N' - N$。左边可对角化，因为$S$和$S'$可对角化且可交换，所以它们有共同的特征向量基（第四章，@thm:inv-simultaneous-diagonal）。右边幂零：若$N^a = 0$且$N'^b = 0$，则对可交换的$N'$和$-N$用二项式公式可得$(N' - N)^{a + b} = 0$。唯一特征值为$0$的可对角化算子是$0$。因此$S = S'$且$N = N'$。
:::

数对$(S, N)$是$T$的**若尔当-谢瓦莱分解**，$S$和$N$分别是它的半单部分和幂零部分。在每个主分量$V_i$上，半单部分按$\lambda_i$倍伸缩，幂零部分做剪切（@fig:minp-stretch-shear）。

::: figure fig:minp-stretch-shear {fig=a2-minp-stretch-shear width=0.95}
矩阵$A = \begin{bmatrix} 3 & 1 \\ -1 & 1 \end{bmatrix}$满足$m_A = (x - 2)^2$，可写成$S + N$，其中$S = 2I$，$N = A - 2I$，且$N^2 = 0$。一个单位正方形及其像：在$S$下（伸缩$2$倍），在$N$下（映射到$(1, -1)$方向的直线上，且$N^2 = 0$），以及在$A = S + N$下。
:::

::: example ex:minp-jordan-chevalley (一个 3×3 的分解)
设$A = \begin{bmatrix} 2 & 1 & 0 \\ 0 & 2 & 0 \\ 0 & 0 & 3 \end{bmatrix}$，且$m_A = (x - 2)^2 (x - 3)$。对$(x - 2)^2$和$x - 3$的贝祖等式为$(x - 2)^2 - (x - 1)(x - 3) = 1$。因此$E_1 = -(A - I)(A - 3I) = \operatorname{diag}(1, 1, 0)$，$E_2 = (A - 2I)^2 = \operatorname{diag}(0, 0, 1)$。于是$S = 2E_1 + 3E_2 = \operatorname{diag}(2, 2, 3)$，$N = A - S$，其中在第$1$行第$2$列有一个$1$。
:::

::: pitfall pit:minp-diagonal-part (对角线不是半单部分)
对于三角矩阵，对角部分和对角线以上的部分不一定可交换。对$A = \begin{bmatrix} 1 & 1 \\ 0 & 2 \end{bmatrix}$，对角部分$D = \operatorname{diag}(1, 2)$和$A - D = \begin{bmatrix} 0 & 1 \\ 0 & 0 \end{bmatrix}$不可交换。这里$m_A = (x - 1)(x - 2)$，所以$A$可对角化：$S = A$且$N = 0$。在@ex:minp-jordan-chevalley中，两部分可交换，因为非对角部分$1$位于特征值$2$对应的块内。
:::

## 指数

A1对可对角化的$A$（A1，@thm:exp-diagonal）计算了$e^{tA}$。该分解对所有复$A$都给出了这一结论。由于$S$和$N$可交换，所以$e^{t(S + N)} = e^{tS} e^{tN}$，证明与数的情形相同。而当$N^e = 0$时，$e^{tN}$的级数终止：
$$ e^{tA} = e^{tS} \left( I + tN + \frac{t^2}{2!} N^2 + \dots + \frac{t^{e-1}}{(e-1)!} N^{e-1} \right). $$
对于剪切，$S = I$且$N^2 = 0$，所以$e^{tA} = e^t (I + tN) = \begin{bmatrix} e^t & t e^t \\ 0 & e^t \end{bmatrix}$。因子$t e^t$是新的：它不可能来自可对角化矩阵。第六章把$N$写成最简形式，即平移的和，并由此读出$x' = Ax$的全部解。

::: check chk:minp-jordan-chevalley
求$\begin{bmatrix} 5 & 4 \\ -1 & 1 \end{bmatrix}$的乔丹-切瓦利分解。其特征多项式为$(x - 3)^2$。
:::
