---
title: 两个Smith标准形，同一个定理
---

我们并列呈现前几册中的两个化简过程。第一个在环$\mathbb{Q}[x]$上进行，第二个在环$\mathbb{Z}$上进行。

::: example ex:snf-two-reductions (两个化简过程)
1. 设$A = \begin{pmatrix} 2 & 1 \\ 0 & 2 \end{pmatrix}$，于是$xI - A = \begin{pmatrix} x - 2 & -1 \\ 0 & x - 2 \end{pmatrix}$在$\mathbb{Q}[x]$上。次数最低的元素是$-1$。交换两列，将$x - 2$倍的第$1$行加到第$2$行，将$x - 2$倍的第$1$列加到第$2$列，再把第$1$行变号：
$$ \begin{pmatrix} -1 & x - 2 \\ x - 2 & 0 \end{pmatrix} \to \begin{pmatrix} -1 & x - 2 \\ 0 & (x - 2)^2 \end{pmatrix} \to \begin{pmatrix} -1 & 0 \\ 0 & (x - 2)^2 \end{pmatrix} \to \begin{pmatrix} 1 & 0 \\ 0 & (x - 2)^2 \end{pmatrix} . $$
2. 设$B = \begin{pmatrix} 4 & 6 \\ 6 & 4 \end{pmatrix}$在$\mathbb{Z}$上。绝对值最小的元素是$4$。相除得$6 = 1 \cdot 4 + 2$，因此从第$2$行减去第$1$行。余数$2$小于$4$，所以交换这两行。然后从第$2$行减去$2$倍的第$1$行，并把第$1$列加到第$2$列：
$$ \begin{pmatrix} 4 & 6 \\ 2 & -2 \end{pmatrix} \to \begin{pmatrix} 2 & -2 \\ 4 & 6 \end{pmatrix} \to \begin{pmatrix} 2 & -2 \\ 0 & 10 \end{pmatrix} \to \begin{pmatrix} 2 & 0 \\ 0 & 10 \end{pmatrix} . $$
:::

@fig:snf-two-forms把两个结果并排放在一起。在第一种情形下，$\mathbb{Q}[x]^2 / (xI - A)\mathbb{Q}[x]^2 \cong \mathbb{Q}[x]/((x - 2)^2)$，因此第8章中的模$V_A$是循环模，且$A$与$(x - 2)^2$的友矩阵相似。在第二种情形下，$\mathbb{Z}^2 / B\mathbb{Z}^2 \cong \mathbb{Z}/2 \oplus \mathbb{Z}/10$，这是一个阶为$20 = |\det B|$的群，正如第8章用@alg:modh-quotient-order所求得的那样。

::: figure fig:snf-two-forms {fig=a4-snf-two-forms width=0.9}
两个环中的一次化简。左图：$\mathbb{Q}[x]$上的矩阵$xI - A$及其Smith标准形$\operatorname{diag}(1, (x - 2)^2)$。右图：整数矩阵$B$及其Smith标准形$\operatorname{diag}(2, 10)$。每个矩阵下方是它所表示的模。
:::

这两个过程都用到环的三条性质。每个非零元素都有一个大小：多项式的次数，或整数的绝对值。做除法时，余数的大小更小。并且，单位元（即非零常数或$\pm 1$）可以除出去，使对角元素成为首一的或正的。这些正是欧几里得整环（@def:ufd-euclidean）的性质。下表列出了对应关系。

| | $\mathbb{Z}$ | $F[x]$ |
| --- | --- | --- |
| $a \neq 0$的大小 | $\lvert a \rvert$ | $\deg a$ |
| 单位 | $\pm 1$ | 非零常数 |
| 选定的同伴 | $a > 0$ | $a$ 首一 |
| 不可约元素 | 原素 $p$ | 不可约多项式 |
| 一个模 | 一个阿贝尔群 | 带算子$T$的空间$V$ |
| 循环模 | $\mathbb{Z}/(d)$ | $F[x]/(d)$，伴随矩阵 |
| 展示 | 生成元之间的关系 | $xI - A$ |

本章对每个主理想整环证明一次该定理。主理想整环不一定有带余除法：由第4章，$\mathbb{Z}[\tfrac{1 + \sqrt{-19}}{2}]$是主理想整环，但不是欧几里得整环。因此，我们改用贝祖等式，它在每个主理想整环中成立（@prop:ufd-pid-bezout）。对于欧几里得整环$\mathbb{Z}$和$F[x]$，带余除法的算法仍然是最快的计算方法。

## 等价矩阵

在本章中，$R$是主理想整环，除非我们特别说明。下一个定义适用于每一个交换环。

::: definition def:snf-equivalent (等价矩阵)
设$R$是交换环。$R$上的两个$n \times k$矩阵$A$和$B$称为*等价*的，如果存在$R$上的可逆$n \times n$矩阵$P$和可逆$k \times k$矩阵$Q$，使得$B = PAQ$。
:::

::: lean def:snf-equivalent
:::

因为每个阶数的可逆矩阵构成一个群，所以相等价是一种等价关系。由@prop:modh-free-matrices，$R$上的方阵可逆，当且仅当它的行列式是$R$的单位元。由@prop:modh-change-presentation，等价的矩阵表示同构的模。反过来不对：$1 \times 1$矩阵$(2)$和$2 \times 2$矩阵$\operatorname{diag}(1, 2)$都表示$\mathbb{Z}/2$，而不同阶数的矩阵绝不相等价。@sec:snf-uniqueness找到了模的正确不变量。

在$R$上，矩阵行的*初等运算*如下：

1. 交换两行；
2. 用$R$中的一个单位元乘某一行；
3. 把某一行乘以$c$后加到另一行，其中$c \in R$。

每个初等运算都是把矩阵左乘一个可逆矩阵：$EA$，其中$E$可逆；列的初等运算则是乘积$AE$。所以，一系列初等运算把$A$变成与它等价的矩阵。在主理想整环上，我们还需要一步，它同时作用于两行。这就是@sec:snf-smith中的贝祖步骤。

::: check chk:snf-two-forms
1. 求$xI - A$在$\mathbb{Q}[x]$上的Smith标准形，其中$A = \begin{pmatrix} 2 & 0 \\ 0 & 2 \end{pmatrix}$。它表示哪个模？
2. 求$\begin{pmatrix} 6 & 4 \\ 4 & 6 \end{pmatrix}$在$\mathbb{Z}$上的Smith标准形，以及它所表示的群的阶。
3. 证明$\begin{pmatrix} 1 & 2 \\ 3 & 4 \end{pmatrix}$和$\begin{pmatrix} 1 & 0 \\ 0 & 2 \end{pmatrix}$在$\mathbb{Z}$上等价。证明在$\mathbb{Q}$上两者都等价于单位矩阵，而在$\mathbb{Z}$上两者都不等价。
:::
