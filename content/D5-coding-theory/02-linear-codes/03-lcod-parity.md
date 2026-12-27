---
title: 奇偶校验矩阵
---

接收方问：这个字是码字吗？A1的汉明码用三个方程来回答这个问题。

::: definition def:lcod-parity-check (奇偶校验矩阵)
**校验矩阵**是指一个$[n, k]_q$码$C$（$k < n$）的$(n - k) \times n$矩阵$H$；它在$\mathbb{F}_q$上定义，秩为$n - k$，且满足
$$ C = \{ x \in \mathbb{F}_q^n : H x^{\mathsf T} = 0 \} . $$ {#eq:lcod-check}
:::

::: lean def:lcod-parity-check
:::

$H$的每一行是一个线性方程，也就是一个奇偶校验，所有码字都满足它。设$H$是在$\mathbb{F}_q$上的$r \times n$矩阵，秩为$r$。由@thm:null-space-subspace的证明可知，它的零空间是一个子空间；该证明对任意域都成立。映射$x \mapsto H x^{\mathsf T}$的像是$\mathbb{F}_q^r$，所以由@thm:rank-nullity-maps可知，零空间的维数是$k = n - r$。因此，每个这样的$H$都是某个$[n, n - r]_q$码的校验矩阵。我们还需要证明：每个码都有校验矩阵。

## 从生成矩阵到校验矩阵

::: proposition prop:lcod-parity-from-generator (从系统形式求校验矩阵)
设$C$为一个$[n, k]_q$码，具有$1 \le k < n$，生成矩阵为$G = [\, I_k \mid A \,]$。则
$$ H = [\, -A^{\mathsf T} \mid I_{n-k} \,] $$ {#eq:lcod-check-systematic}
是$C$的校验矩阵。每个满足$k < n$的$[n, k]_q$码都有校验矩阵。
:::

::: proof
$H$的最后$n - k$列构成单位矩阵，所以$H$的秩为$n - k$。由上面的计数，它的零空间$N$的维数为$k$。其次，$H G^{\mathsf T} = -A^{\mathsf T} I_k + I_{n-k} A^{\mathsf T} = 0$，所以$G$的每一行都在$N$中，并且$C \subseteq N$。两个空间的维数都是$k$，所以$C = N$。

对一般的码$k \ge 1$，交换位置使其化为形式$[\, I_k \mid A \,]$（@thm:lcod-systematic），按上面取$H$，再把逆置换作用于$H$的列。当$k = 0$时，取$H = I_n$。
:::

::: lean prop:lcod-parity-from-generator
:::

::: example ex:lcod-check-examples (三个校验矩阵)
1. 在@ex:lcod-systematic中，矩阵$A$的行是101、110、111和011。在$\mathbb{F}_2$中符号没有影响，因此矩阵$H = [\, A^{\mathsf T} \mid I_3 \,]$的列就是这四个词以及100、010、001：即$\mathbb{F}_2^3$中的七个非零向量，顺序与@eq:hamming-matrix不同。
2. 长度为$n$的偶权码的校验矩阵为$[\, 1 \ 1 \cdots 1 \,]$，共有一行。
3. @ex:lcod-first的四元码有$G = \begin{bmatrix} 1 & 0 & 1 & 1 \\ 0 & 1 & 1 & 2 \end{bmatrix}$。这里符号很重要：$-1 = 2$和$-2 = 1$在$\mathbb{F}_3$中，所以
$$ H = \begin{bmatrix} 2 & 2 & 1 & 0 \\ 2 & 1 & 0 & 1 \end{bmatrix} . $$ {#eq:lcod-tetracode-check}
:::

如果$B$是大小为$n - k$的可逆矩阵，则$BH$具有相同的零空间，因此它也是一个校验矩阵。

::: pitfall pit:lcod-sign (负号)
许多二进制码的文献中写成 $[\, A^{\mathsf T} \mid I \,]$。当 $q$是2的幂时，这是正确的，因为此时 $-1 = 1$在 $\mathbb{F}_q$中成立。当 $q$为奇数时，一旦遇到 $A \ne 0$，该式就错误了。对于四元码，这种形式的第一行是 $(1, 1, 1, 0)$，码字 $(1, 0, 1, 1)$产生 $1 + 1 = 2 \ne 0$。
:::

## 用列求最小距离

记$H$的列为$h_1, \dots, h_n$。则
$$ H x^{\mathsf T} = x_1 h_1 + x_2 h_2 + \dots + x_n h_n , $$ {#eq:lcod-column-combination}
所以码字是列之间的线性关系，它的权重就是这个关系用到的列数。

::: theorem thm:lcod-columns (最小距离与线性相关列)
设$C \ne \{0\}$是线性码，校验矩阵为$H$。$C$的最小距离是使$H$中某$d$列线性相关的最小$d$。
:::

::: proof
不同位置的列算作不同的列，即使它们作为向量相等。设$w$是非零码字的最小权重，由@thm:lcod-min-weight知它等于最小距离；设$\delta$是线性相关列的最少列数。

设$c$是权重为$w$的码字。由@eq:lcod-column-combination得$\sum_{c_j \ne 0} c_j h_j = 0$，其中系数都不为零。所以，在满足$c_j \ne 0$的位置上的$w$列线性相关，因此$\delta \le w$。

反过来，设某个集合$J$满足$\lvert J \rvert = \delta$，且其位置上的列线性相关。则存在$x_j$（$j \in J$），不全为零，使得$\sum_{j \in J} x_j h_j = 0$。当$j \notin J$时，令$x_j = 0$。向量$x$是非零码字，权重至多为$\delta$，所以$w \le \delta$。
:::

::: lean thm:lcod-columns
:::

当且仅当$H$没有零列时，有$d \ge 2$。当且仅当此外没有任何列是另一列的倍数时，有$d \ge 3$。当$q = 2$时，也就是说各列非零且互不相同。

::: example ex:lcod-hamming-columns (再看汉明矩阵)
在@eq:hamming-matrix中，第$j$列就是$j$的二进制表示。七列非零且互不相同，所以$d \ge 3$。第1、2、3列之和为零，所以$d = 3$，这个关系对应码字$1110000$（@fig:lcod-columns）。同样，以$\mathbb{F}_2^6$的63个非零向量为列的矩阵给出一个$[63, 57, 3]$码，它有$2^{57}$个码字。
:::

::: figure fig:lcod-columns {fig=d5-lcod-columns width=0.85}
汉明码的校验矩阵@eq:hamming-matrix的各列。第1、2、3列之和为零，这个关系对应码字$c = 1110000$。
:::

::: check chk:lcod-parity
1. 给出长度为 4、在 $\mathbb{F}_2$ 上的重复码的奇偶校验矩阵。
2. 二进制校验矩阵的列是$100$、$010$、$001$、$110$和$011$，从上往下读。求$n$、$k$和$d$。
3. 哪一种$H$的变换对应于$C$中各位置的置换，哪一种对应于重新选择奇偶校验？
:::
