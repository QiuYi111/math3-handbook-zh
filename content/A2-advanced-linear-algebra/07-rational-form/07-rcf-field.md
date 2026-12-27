---
title: 相似性不依赖于字段。
---

一个实矩阵也是复矩阵。两个实矩阵可能在$\mathbb{C}$上相似，对应于一个复矩阵$S$。它们在$\mathbb{R}$上是否能通过一个实矩阵$S$而相似？若尔当标准形无法直接回答这个问题，因为它存在于$\mathbb{C}$中。不变因子能立刻给出答案。

::: theorem thm:rcf-field-independent (相似性不依赖于字段。)
设$F \subseteq K$为域，设$A$和$B$为$n \times n$阶的$F$上矩阵。

1. $A$在$K$上的不变因子就是其在$F$上的不变因子。
2. 若$A$与$B$在$K$上相似，则它们在$F$上也相似。
3. $A$的最小多项式在$F$和$K$上相同。
:::

::: proof
1. 运行 @alg:rcf-smith 在 $xI - A$ 上关于 $F[x]$。每次操作也是关于 $K[x]$ 的初等运算，因为 $F[x] \subseteq K[x]$。结果是一个在 $F[x]$ 中的矩阵，它在 $K[x]$ 上等价于 $xI - A$。由 @thm:rcf-smith-form 在 $K$ 上的唯一性可知，它是关于 $K$ 的Smith形。
2. 若$A$和$B$在$K$上相似，则它们在$K$上的不变因子相同，由@thm:rcf-similarity在$K$上得出。由第1部分可知，它们在$F$上的不变因子也相同。由@thm:rcf-similarity在$F$上可知，它们在$F$上相似。
3. $m_A$是最后一个不变因子，由@thm:rcf-rational-form可知。
:::

::: lean thm:rcf-field-independent
:::

证明始终没有从 $K$ 上的矩阵构造一个 $F$ 上的矩阵 $S$。它比较的是两个域以相同方式算出的不变量。对 $F = \mathbb{R}$ 和 $K = \mathbb{C}$ 也可以直接证明：把 $S = S_1 + i S_2$ 写成 $S_1, S_2$ 为实数的形式，再找一个实的 $t$，使 $S_1 + t S_2$ 可逆。

::: example ex:rcf-field-rotation (两次四分之一转)
设$A = \begin{bmatrix} 0 & -1 \\ 1 & 0 \end{bmatrix}$和$B = \begin{bmatrix} 1 & -2 \\ 1 & -1 \end{bmatrix}$。在$\mathbb{C}$上，两者都有特征值$i$和$-i$，因此两者都与$\operatorname{diag}(i, -i)$相似，彼此也相似。在$\mathbb{Q}$上，两者有$\chi = x^2 + 1$，且无其他特征值。由于$\chi$的次数为$2$且无根$m = \chi$，所以每个矩阵都有唯一的不变因子$x^2 + 1$。因此，$A$和$B$在$\mathbb{Q}$上相似。矩阵$B$的循环向量$e_1$给出$S = [e_1 \; Be_1] = \begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}$，其具有$S^{-1} B S = C(x^2 + 1) = A$。
:::

“$A$与$B$相似？”这个问题在包含它们所有元素的最小域中只有一个答案。对于整数矩阵，这个域是$\mathbb{Q}$，其中的运算精确无误。因此，包`examples/A2/smith`在$\mathbb{Q}$上运行，而不是在浮点数上。第6.6节表明，浮点运算无法可靠地得到若尔当标准形。从矩阵$A$的元素出发，可以在$\mathbb{Q}$上精确计算出有理标准形。

@thm:rcf-field-independent也解释了第六章中的一个事实。一个实矩阵及其实若尔当标准形（@def:jor-real-form）在$\mathbb{C}$上相似，因为它们具有相同的复若尔当标准形。所以它们在$\mathbb{R}$上相似。

::: example ex:rcf-field-finite (一个域上$\mathbb{F}_2$的矩阵)
在$\mathbb{F}_2$上，设$A = \begin{bmatrix} 1 & 1 \\ 1 & 0 \end{bmatrix}$。则$\chi_A = x^2 + x + 1$，它在$\mathbb{F}_2$中无根：$0 + 0 + 1 = 1$和$1 + 1 + 1 = 1$。所以$x^2 + x + 1$不可约，$m_A = \chi_A$，且有理标准形为$C(x^2 + x + 1) = \begin{bmatrix} 0 & 1 \\ 1 & 1 \end{bmatrix}$，因为$-1 = 1$在$\mathbb{F}_2$中。矩阵$A$的若尔当形需要域$\mathbb{F}_4$，其中$x^2 + x + 1$有两个根。有理标准形仍位于$\mathbb{F}_2$。
:::

随着域的变化，不变因子会发生因式分解。因此，初等因子依赖于域（@pit:rcf-elementary-field），而若$\chi_A$在域中分裂，则存在若尔当标准形。不变因子是每个域所看到的结构部分。

::: check chk:rcf-field
1. 两个在$\mathbb{Q}$上的矩阵，在$\mathbb{C}$上具有相同的若尔当标准形。它们在$\mathbb{Q}$上相似吗？
2. $\begin{bmatrix} 0 & 2 \\ 1 & 0 \end{bmatrix}$在$\mathbb{R}$上是否与$\operatorname{diag}(\sqrt{2}, -\sqrt{2})$相似？在$\mathbb{Q}$上是否与一个$\mathbb{Q}$上的对角矩阵相似？
:::
