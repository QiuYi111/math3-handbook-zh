---
title: 可对角化
---

A1通过数特征向量来判断可对角化性：当一个矩阵每个特征值的几何重数等于其代数重数时，它就是可对角化的（A1，@cor:eig-diagonalizable-multiplicities）。最小多项式给出了一个不需要特征向量的判别法。

::: theorem thm:minp-diagonalizable (可对角化) {lean="none: Mathlib has no diagonalizable operators in the sense of a basis of eigenvectors"}
有限维空间（在$F$上）上的算子$T$可对角化，当且仅当其最小多项式在$F$上分裂成互异的根：
$$ m_T = (x - \lambda_1)(x - \lambda_2) \cdots (x - \lambda_k), \qquad \lambda_i \neq \lambda_j \text{ for } i \neq j. $$
:::

::: proof
设$T$有特征向量基，并设$\lambda_1, \dots, \lambda_k$为其互异的特征值。令$p = (x - \lambda_1) \cdots (x - \lambda_k)$。对于属于特征值$\lambda_j$的特征向量$v$，$p(T)$的因子可交换，且$(T - \lambda_j I) v = 0$，因此$p(T) v = 0$。于是$p(T)$在基上为零，故$p(T) = 0$。所以$m_T$整除$p$，且它有互异的根。由@thm:minp-minimal-polynomial，它以每个$\lambda_j$为根，因此实际上$m_T = p$。

反之，设$m_T = (x - \lambda_1) \cdots (x - \lambda_k)$，其中$\lambda_i$互异。因子$x - \lambda_i$不可约且互异，每个的重数均为$1$。由@thm:minp-primary-decomposition，$V$是各空间$\ker(T - \lambda_i I)$的直和，这些空间正是特征空间。拼合每个特征空间的一个基，就得到$V$的特征向量基。
:::

::: example ex:minp-diagonalizable (三种判别法)
1. 投影$P$满足$P^2 = P$，所以$m_P$整除$x^2 - x = x(x - 1)$。这个多项式有不同的根，因此每个投影都可对角化，特征值为$0$和$1$。
2. 若$F$的特征不是$2$，则满足$A^2 = I$的矩阵可对角化：$m_A$整除$x^2 - 1 = (x - 1)(x + 1)$，且$1 \neq -1$。
3. 剪切$\begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}$有$m = (x - 1)^2$，根重复。它不可对角化（@fig:minp-roots）。
4. 旋转90°的旋转矩阵有$m = x^2 + 1$。它在$\mathbb{R}$上不分裂，因此该旋转在$\mathbb{R}$上不可对角化。在$\mathbb{C}$上它是$(x - i)(x + i)$，且该旋转在$\mathbb{C}$上可对角化。
:::

::: pitfall pit:minp-char-two (特征为 2)
在$\mathbb{F}_2$上，矩阵$A = \begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}$满足$A^2 = \begin{bmatrix} 1 & 2 \\ 0 & 1 \end{bmatrix} = I$。但在$\mathbb{F}_2$上$x^2 - 1 = (x + 1)^2$，因此$m_A = (x + 1)^2$，且$A$不可对角化。第2部分的判别法需要$1 \neq -1$。
:::

::: figure fig:minp-roots {fig=a2-minp-roots width=0.9}
两个特征多项式相同$(x - 1)^2$、最小多项式不同的矩阵。左：$I$，其中$m = x - 1$；每一条直线都不变。右：剪切$\begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}$，其中$m = (x - 1)^2$；网格上的点沿水平直线移动，只有横轴是特征直线。
:::

不变子空间上限制$T|_U$的最小多项式整除$m_T$，因为$m_T$消去$T|_U$。互异因子$x - \lambda_i$的乘积的因式仍是这样的乘积。这给出了第四章一个引理的简短证明（@lem:inv-restriction-diagonalizable）。

::: corollary cor:minp-restriction (限制) {lean="none: Mathlib has the restriction of a semisimple operator, but no diagonalizable operators in the sense of a basis of eigenvectors"}
如果$T$是可对角化的，且$U$在$T$下不变，则$T|_U$是可对角化的。
:::

## 不需要求根的判别法

要应用@thm:minp-diagonalizable，我们必须知道$m_T$是否有重根。这可以不求根来判断。若$\lambda$是$m$的重根，且$m = (x - \lambda)^2 g$，则它是导数$m' = 2(x - \lambda) g + (x - \lambda)^2 g'$的根。这里$m'$是形式导数，由系数按$(x^k)' = k x^{k-1}$定义，它在每个域上满足乘积法则。

::: proposition prop:minp-squarefree (重根)
设$F$为$\mathbb{Q}$、$\mathbb{R}$或$\mathbb{C}$。非零多项式$m$（在$F$上）在$\mathbb{C}$中有重根，当且仅当$\gcd(m, m') \neq 1$。
:::

::: proof
最大公因式在$F$上和$\mathbb{C}$上相同，因为欧几里得算法在$F$上进行，在$\mathbb{C}$上得到的余式相同。若$m = (x - \lambda)^2 g$，则$x - \lambda$同时整除$m$和$m'$。反之，设$x - \lambda$同时整除$m$和$m'$，并写成$m = (x - \lambda) h$。则$m' = h + (x - \lambda) h'$，所以$x - \lambda$整除$h$，且$\lambda$是重根。
:::

::: lean prop:minp-squarefree
:::

因此，有理矩阵在$\mathbb{C}$上可对角化，当且仅当$\gcd(m_A, m_A') = 1$。$m_A$和最大公因式都来自$\mathbb{Q}$上的精确计算：Krylov 法和欧几里得算法。开头的矩阵有$m_A = x^2 - 5x - 2$和$m_A' = 2x - 5$，余式为常数$-\tfrac{33}{4}$，因此它在$\mathbb{R}$上可对角化，特征值为$\tfrac{1}{2}(5 \pm \sqrt{33})$。

::: check chk:minp-diagonalizable
不求特征向量，判断下列实矩阵中哪些可对角化：$\begin{bmatrix} 2 & 0 \\ 0 & 3 \end{bmatrix}$，$\begin{bmatrix} 2 & 5 \\ 0 & 2 \end{bmatrix}$，$\begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix}$，以及一个满足$A^3 = A$的实$3 \times 3$矩阵。
:::
