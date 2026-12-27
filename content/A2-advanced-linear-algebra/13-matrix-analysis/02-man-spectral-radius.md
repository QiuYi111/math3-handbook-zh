---
title: 谱半径
---

对于可对角化的矩阵$A = V \Lambda V^{-1}$，其幂为$A^k = V \Lambda^k V^{-1}$，因此决定这些幂如何增长的是模最大的特征值。本节说明，对任意矩阵，决定$A^k$在极限$k \to \infty$下如何增长的也是同一个数，并用它来求级数$I + A + A^2 + \cdots$的和。我们讨论复矩阵；实矩阵就是元素全为实数的复矩阵。

::: definition def:man-spectral-radius (谱半径)
复$n \times n$矩阵$A$的**谱半径**为
$$ \rho(A) = \max \{ |\lambda| : \lambda \text{ is an eigenvalue of } A \} . $$
:::

::: lean def:man-spectral-radius
:::

旋转矩阵$\begin{bmatrix} 0 & -1 \\ 1 & 0 \end{bmatrix}$的特征值是$\pm i$和$\rho = 1$。矩阵$\begin{bmatrix} 0 & 1 \\ 0 & 0 \end{bmatrix}$满足$\rho = 0$，但该矩阵不是零矩阵，所以$\rho$不是范数。它是每个算子范数的一个下界。

::: proposition prop:man-rho-norm (谱半径与范数)
设$\lVert \cdot \rVert$是$\mathbb{C}^n$上的一个范数。对于每个$n \times n$矩阵$A$，有$\rho(A) \le \lVert A \rVert$在算子范数下成立。
:::

::: proof
设$Ax = \lambda x$，其中$x \ne 0$。则$|\lambda| \, \lVert x \rVert = \lVert Ax \rVert \le \lVert A \rVert \, \lVert x \rVert$，因此$|\lambda| \le \lVert A \rVert$。
:::

::: lean prop:man-rho-norm
:::

这个上界可能很差，例如矩阵$\begin{bmatrix} 0 & 100 \\ 0 & 0 \end{bmatrix}$。但对每个矩阵，都存在一个范数，使这个上界与谱半径相差不大。

::: lemma lem:man-norm-near-rho (靠近谱半径的范数) {lean="none: the proof needs the Schur triangular form and a scaling by a diagonal matrix, and it is long"}
设$A$为复$n \times n$矩阵，且$\varepsilon > 0$。存在$\mathbb{C}^n$上的一个范数，其算子范数具有$\lVert A \rVert \le \rho(A) + \varepsilon$。
:::

::: proof
由@thm:spec-schur知，$A = U T U^*$，其中$U$为酉矩阵、$T$为上三角矩阵，且$T$的对角线元素为$A$的特征值。对于$t > 0$，令$D = \operatorname{diag}(1, t, \dots, t^{n-1})$。矩阵$D^{-1} T D$的第$(i, j)$个元素为$t^{j-i} t_{ij}$。因此$D^{-1} T D$的对角线元素与$T$的相同，其上三角部分的元素在$t \to 0$时趋于0。选取$t$足够小，使每行中这些元素的大小之和小于$\varepsilon$。则由@eq:man-norm-formulas得$\lVert D^{-1} T D \rVert_\infty \le \rho(A) + \varepsilon$。令$S = U D$和$\lVert x \rVert = \lVert S^{-1} x \rVert_\infty$，这是一个范数。由于$S^{-1} A S = D^{-1} T D$，
$$ \lVert A x \rVert = \lVert D^{-1} T D \, S^{-1} x \rVert_\infty \le (\rho(A) + \varepsilon) \lVert x \rVert . $$
:::

## 盖尔范德公式

::: theorem thm:man-gelfand (盖尔范德公式)
设$A$为复$n \times n$矩阵，$\lVert \cdot \rVert$为$n \times n$矩阵上的一个范数。则
$$ \rho(A) = \lim_{k \to \infty} \lVert A^k \rVert^{1/k} . $$ {#eq:man-gelfand}
此外，$A^k \to 0$当且仅当$\rho(A) < 1$时，$k \to \infty$。
:::

::: proof
设$\varepsilon > 0$，设$\lVert \cdot \rVert_N$为@lem:man-norm-near-rho的算子范数。矩阵上的两个范数等价，因此对所有$B$有$c \lVert B \rVert_N \le \lVert B \rVert \le C \lVert B \rVert_N$，其中常数$c, C > 0$。$A^k$的特征值是$\lambda^k$，由三角形式$T^k$可知$\rho(A^k) = \rho(A)^k$。由@prop:man-rho-norm和@prop:man-operator-norm-rules，
$$ c \, \rho(A)^k \le c \lVert A^k \rVert_N \le \lVert A^k \rVert \le C \lVert A \rVert_N^k \le C (\rho(A) + \varepsilon)^k . $$
取$k$次方根。由于$c^{1/k} \to 1$和$C^{1/k} \to 1$，当$k$较大时得到$\rho(A) - \varepsilon \le \lVert A^k \rVert^{1/k} \le \rho(A) + 2\varepsilon$。这证明了@eq:man-gelfand。

若$\rho(A) < 1$，选取$\varepsilon$满足$\rho(A) + \varepsilon < 1$。则$\lVert A^k \rVert_N \le (\rho(A) + \varepsilon)^k \to 0$。若$\rho(A) \ge 1$，令$Ax = \lambda x$满足$|\lambda| \ge 1$且$x \ne 0$。则$A^k x = \lambda^k x$不趋于0，所以$A^k$也不趋于0。
:::

::: lean thm:man-gelfand
:::

谱半径告诉你最终会发生什么，而不是一开始的情况。@fig:man-gelfand展示了一个三角矩阵，其特征值为$\rho(A) = 0.9$，它的幂先增长到超过$\lVert A \rVert_2$的五倍，然后才衰减。这种增长需要非正规矩阵。对正规矩阵，由@exr:man-normal-powers知，$\lVert A^k \rVert_2 = \rho(A)^k$对所有$k$成立。

::: figure fig:man-gelfand {fig=a2-man-gelfand width=0.95}
$A = \begin{bmatrix} 0.9 & 2 \\ 0 & 0.8 \end{bmatrix}$的幂，其中$\rho(A) = 0.9$、$\lVert A \rVert_2 = 2.31$。（a）$\lVert A^k \rVert_2$在$k = 6$时增长到5.42，然后像$0.9^k$（虚线）那样衰减。（b）$\lVert A^k \rVert_2^{1/k}$从上方趋于$\rho(A)$，且很慢：在$k = 20$时为1.04，在$k = 80$时为0.934。
:::

## 诺伊曼级数

对于满足$|a| < 1$的数$a$，几何级数给出$1/(1 - a) = 1 + a + a^2 + \cdots$。对矩阵也成立。

::: proposition prop:man-neumann (诺伊曼级数)
设$\rho(A) < 1$。则$I - A$可逆，且
$$ (I - A)^{-1} = \sum_{k=0}^{\infty} A^k , $$ {#eq:man-neumann}
其中级数逐项收敛。若算子范数下$\lVert A \rVert < 1$，则$\lVert (I - A)^{-1} \rVert \le 1 / (1 - \lVert A \rVert)$。
:::

::: proof
设$S_m = I + A + \dots + A^{m-1}$。则$(I - A) S_m = I - A^m$。选取$\varepsilon$和$\lVert \cdot \rVert_N$如@thm:man-gelfand的证明中那样，满足$q = \rho(A) + \varepsilon < 1$。矩阵$B$的每个元素大小至多为$C' \lVert B \rVert_N$，其中$C'$为常数，因此矩阵$A^k$的每个元素大小至多为$C' q^k$。与几何级数比较可知，$S_m$逐项收敛于矩阵$S$。由于$A^m \to 0$，$(I - A) S_m = I - A^m$的极限为$(I - A) S = I$。关于上界，$\lVert S_m \rVert \le \sum_{k < m} \lVert A \rVert^k \le 1 / (1 - \lVert A \rVert)$，且极限的范数满足相同的上界。
:::

::: lean prop:man-neumann
:::

级数说明了迭代何时收敛。为求解$x = Bx + c$，一种方法从任意$x_0$出发，计算$x_{k+1} = B x_k + c$。误差$e_k = x_k - x$满足$e_{k+1} = B e_k$，所以$e_k = B^k e_0$。由@thm:man-gelfand知，该方法从任意初值都收敛当且仅当$\rho(B) < 1$，此时$x = (I - B)^{-1} c = \sum_k B^k c$。@exr:man-iteration将这一点应用于雅可比法。

::: check chk:man-spectral-radius
1. 求$\rho(A)$，对$\begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}$和$\begin{bmatrix} 0 & 2 \\ 2 & 0 \end{bmatrix}$分别计算。
2. 兰兰对$A = \begin{bmatrix} 0.5 & 100 \\ 0 & 0.5 \end{bmatrix}$，$A^k \to 0$成立吗？$\lVert A \rVert_\infty$是多少？
3. 对$A = \begin{bmatrix} 0 & 0.5 \\ 0.5 & 0 \end{bmatrix}$求级数$\sum_k A^k$的和。
:::
