---
title: M-矩阵
---

五点矩阵的对角元为正，非对角元$\le 0$，其逆矩阵的元素均为正。这些符号性质足以证明雅可比法和高斯-赛德尔法收敛。记$B \ge C$（当且仅当对所有$i, j$都有$b_{ij} \ge c_{ij}$），记$x > 0$表示向量$x$的每个分量都为正。

## 非负矩阵

A2（@thm:man-perron-frobenius）的佩龙-福布斯定理适用于不可约矩阵。我们对所有非负矩阵需要三个较弱的事实。

::: lemma lem:cit-nonnegative (非负矩阵)
设$B \ge 0$为一个方阵。

1. $\rho(B)$是$B$的一个特征值，对应的特征向量$v \ge 0$，$v \ne 0$。
2. 如果 $0 \le B \le C$，那么 $\rho(B) \le \rho(C)$。
3. 若$x > 0$且$Bx < sx$（其中$s$是一个数），则$\rho(B) < s$。
:::

::: proof
1. 设$E$为全1矩阵。对于$\varepsilon > 0$，矩阵$B + \varepsilon E$为正矩阵，因此是不可约的，并且存在属于$\rho(B + \varepsilon E)$的特征向量$x_\varepsilon > 0$，其分量之和为1。这些向量位于紧集内，因此序列$\varepsilon_j \to 0$产生$x_{\varepsilon_j} \to v$，满足$v \ge 0$且分量之和为1。特征值依赖于矩阵元素的连续变化，故$\rho(B + \varepsilon_j E) \to \rho(B)$，且特征方程的极限为$Bv = \rho(B) v$。

2. 由$0 \le B \le C$可得$0 \le B^{k} \le C^{k}$，因此$\lVert B^{k} \rVert_\infty \le \lVert C^{k} \rVert_\infty$。取$k$次方根，并在格尔福德公式（@thm:man-gelfand）中令$k \to \infty$。

3. 设$X$是对角元为$x$的各元素的对角矩阵。矩阵$X^{-1} B X \ge 0$的行和为$(Bx)_i / x_i < s$，因此$\lVert X^{-1} B X \rVert_\infty < s$。相似矩阵的谱半径相同，且$\rho \le \lVert \cdot \rVert_\infty$。
:::

## Z-矩阵和M-矩阵

::: definition def:cit-m-matrix (M-矩阵)
一个实方阵$A$若满足对所有$i \ne j$都有$a_{ij} \le 0$，则称为**Z-矩阵**。$A = sI - B$且$s > \rho(B)$，其中$B \ge 0$，则称它为**M-矩阵**。
:::

每一个M矩阵都是一个Z矩阵。五点矩阵是$4I - B$，其中$B$对每一对邻点都有一个1，且$\rho(B) = 4 \cos \pi h < 4$由@eq:cit-jacobi-eig得到。因此它是一个M矩阵。

::: theorem thm:cit-m-matrix (M矩阵的三种形式)
对于Z-矩阵$A$，下列条件等价。

1. $A$是M矩阵。
2. $A$可逆且$A^{-1} \ge 0$。
3. 存在向量$x > 0$，使$Ax > 0$。
:::

::: proof
(1) 推出 (2)。把$A = s(I - B/s)$写成$\rho(B/s) < 1$的形式。诺伊曼级数（@prop:man-neumann）给出$A^{-1} = s^{-1} \sum_{k \ge 0} (B/s)^{k}$，它是非负矩阵之和。

(2) 推出 (3)。设$e$为全1向量，令$x = A^{-1} e \ge 0$。若$x_i = 0$，则$A^{-1} \ge 0$的第$i$行为零，这对可逆矩阵是不可能的。所以$x > 0$，且$Ax = e > 0$。

(3) 推出 (1)。设$s$是$A$的最大对角元，令$B = sI - A$。则$B \ge 0$，因为$A$是Z-矩阵。条件$Ax > 0$表明$Bx < sx$，再由@lem:cit-nonnegative得到$\rho(B) < s$。
:::

条件3最容易检验。对于对角元为正且严格对角占优的Z-矩阵，全1向量给出$Ax > 0$（@exr:cit-dominant-m）。五点矩阵只是弱对角占优：内部行的$A e$为0。取$x$，其各分量为$\sin(i\pi h) \sin(j\pi h)$，即可行，因为它是特征向量，由@prop:itm-laplacian-eigen知$Ax = (8 \sin^{2}(\pi h/2)) x > 0$。

条件2是离散最大值原理：若$Au = f$且$f \ge 0$，则$u \ge 0$。对于泊松方程，非负源项给出非负解。

::: proposition prop:cit-five-point-m (五点矩阵)
$m \times m$网格的五点矩阵是M-矩阵，其逆矩阵的所有元素均为正。
:::

::: proof
我们看到$A = 4I - B$且$\rho(B) < 4$。由@thm:cit-m-matrix的证明可得$A^{-1} = \frac{1}{4} \sum_{k} (B/4)^{k}$。元素$(B^{k})_{ij}$是从点$i$到点$j$沿网格边长度为$k$的路径数。网格连通，所以对每个$i, j$，都存在一个幂次使$(B^{k})_{ij} > 0$。
:::

@fig:cit-m-matrix展示了$A$和$A^{-1}$对于$m = 3$的情况。

::: figure fig:cit-m-matrix {fig=c3-cit-m-matrix width=0.85}
$3 \times 3$网格的五点矩阵，$n = 9$。(a) 符号模式：对角元为4（高亮），24个邻接元素为$-1$（灰色）。(b) 逆矩阵的热力图：所有元素均为正，从中心的$3/224 \approx 0.013$到$3/8$。
:::

反例：Z-矩阵$\begin{pmatrix} 1 & -2 \\ -2 & 1 \end{pmatrix}$不是M-矩阵。它的逆是$\frac{1}{3} \begin{pmatrix} -1 & -2 \\ -2 & -1 \end{pmatrix}$，而对于$x > 0$，向量$Ax = (x_1 - 2x_2, x_2 - 2x_1)$不可能有两个正分量。

## A2 中的非负矩阵 {#sec:cit-link-a2 link=A2}

A2 证明了不可约矩阵的 Perron-Frobenius 定理（@def:man-irreducible），其 Perron 根对应一个正特征向量。@lem:cit-nonnegative是非负矩阵的极限情形：特征向量可能含零元素。引理的第3项是 Collatz-Wielandt 界的一半（@cor:man-collatz-wielandt）。若$sI - B$不可约且满足$B$，则其逆的元素为正，证明方法同@prop:cit-five-point-m。

::: check chk:cit-m-matrices
1. $\begin{pmatrix} 3 & -1 \\ -2 & 3 \end{pmatrix}$ 是一个 M-矩阵吗？给出 $s$、$B$ 和 $\rho(B)$。
2. 为何M矩阵具有正对角线元素？
3. 一个M矩阵的逆是否总是每个元素都为正？
:::
