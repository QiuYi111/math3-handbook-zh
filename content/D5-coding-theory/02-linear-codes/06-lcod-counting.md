---
title: 计数线性码
---

如果我们知道包含某个词的$[n, k]_q$码的数量，就可以随机选取一个码，并计算它具有小权重词的概率。第四章便通过这种方法证明了好的线性码是存在的。

## 码的个数

长度为$n$、维数为$k$的线性码是一个子空间，D2统计了子空间的个数。D2给出了域$\mathbb{F}_p$上的计数结果，其中$p$是素数（@thm:qan-subspace-count）。

::: theorem thm:lcod-count (线性码的个数) {lean="none: Mathlib has no Gaussian binomial coefficient and no count of the subspaces of a given dimension"}
对于$0 \le k \le n$，$[n, k]_q$码的个数是高斯二项式系数
$$ \binom{n}{k}_q = \frac{(q^n - 1)(q^n - q) \cdots (q^n - q^{k-1})}{(q^k - 1)(q^k - q) \cdots (q^k - q^{k-1})} . $$ {#eq:lcod-count}
:::

::: proof
兰兰证明D2仅使用了域中元素的个数。我们重复该证明，使用$q$。依次选取$\mathbb{F}_q^n$中的线性无关向量$v_1, v_2, \dots$。在选取了$i$个之后，它们张成的空间包含$q^i$个向量，每个对应于$\mathbb{F}_q$中一组$i$个系数的选择。下一个向量必须位于该张成空间之外，因此有$q^n - q^i$种选择。所以$\mathbb{F}_q^n$共有$N(n, k) = (q^n - 1)(q^n - q) \cdots (q^n - q^{k-1})$组长度为$k$的线性无关向量。每组序列恰好构成一个维数为$k$的子空间的一个有序基。每个这样的子空间同构于$\mathbb{F}_q^k$，因此有$N(k, k)$个有序基。子空间的总数为$N(n, k)/N(k, k)$。由@def:qan-gaussian-binomial可知，这等于$\binom{n}{k}_q$在数值$q$处的取值，我们在因式中约去了$q^i$和$q - 1$。
:::

::: example ex:lcod-1395 (二元[6,3]码)
对于$q = 2$、$n = 6$和$k = 3$，计数为$(63 \cdot 62 \cdot 60)/(7 \cdot 6 \cdot 4) = 234\,360/168 = 1395$。我们的程序遍历所有三元非零词，也得到了这个数。@fig:lcod-count列出了所有$k$对应的数。这些数是对称的，因为$C \mapsto C^{\perp}$是从$[n, k]_q$码到$[n, n - k]_q$码的双射（@prop:lcod-double-dual）。
:::

::: figure fig:lcod-count {fig=d5-lcod-count width=0.85}
长度为6的二元线性码按维数$k$的个数。
:::

## 一个随机码包含某个给定的词

随机选取一个$\binom{n}{k}_q$码，每个码出现的概率相同。这是一个有限概率空间，其基本事件是各种码。

::: proposition prop:lcod-random-contains (随机码中一个给定的词) {lean="none: rests on thm:lcod-count"}
设$1 \le k \le n$，设$C$是一个均匀随机的$[n, k]_q$码。对每个非零的$v \in \mathbb{F}_q^n$，
$$ \mathbb{P}(v \in C) = \frac{q^k - 1}{q^n - 1} . $$ {#eq:lcod-random-contains}
:::

::: proof
首先证明每个非零字都出现在同样多的码中。设$u$和$v$非零。把它们各自扩充为$\mathbb{F}_q^n$的一组基。把第一组基映到第二组基的线性映射$T$可逆，且$T(u) = v$。映射$C \mapsto T(C)$是$[n, k]_q$码集合上的双射，它的逆映射是$C \mapsto T^{-1}(C)$。它把包含$u$的码映到包含$v$的码上。所以这两个集合的大小相同，都是$N$。

现在用两种方法数满足$v \in C$且$v \ne 0$的对$(v, C)$。设$M = \binom{n}{k}_q$。每个码有$q^k - 1$个非零字，所以共有$M (q^k - 1)$对。每个非零字属于$N$个码，而非零字共有$q^n - 1$个，所以共有$(q^n - 1) N$对。因此$\mathbb{P}(v \in C) = N/M = (q^k - 1)/(q^n - 1)$。
:::

对于二元$[6, 3]$码，概率为$7/63 = 1/9$，因此每个非零码字位于$1395/9 = 155$码中。

::: example ex:lcod-random-distance (一个长度为100的随机码)
设$C$是一个随机的二元$[100, 50]$码。半径为10的球有$V_2(100, 10) \approx 1.94 \cdot 10^{13}$个字（@thm:chan-ball-volume）。由期望的线性性质，权重至多为10的非零码字的平均个数为$(V_2(100, 10) - 1)(2^{50} - 1)/(2^{100} - 1) \approx 0.017$。由马尔可夫不等式（@prop:dp-markov），至少存在一个这样的码字的概率至多为$0.017$。因此，超过98%的这类码满足$d \ge 11$，并能纠正5个错误。
:::

## 一个随机生成矩阵

画矩阵比画子空间容易：独立且均匀地选取$kn$个元素，每个元素取自$\mathbb{F}_q$。各行可能线性相关，但每个单独的非零消息都被映为均匀的字。

::: proposition prop:lcod-random-generator (一个随机生成矩阵)
设$G$是$\mathbb{F}_q$上的均匀随机$k \times n$矩阵，且$m \in \mathbb{F}_q^k$非零。则$mG$在$\mathbb{F}_q^n$上均匀分布：对每个$x \in \mathbb{F}_q^n$，都有$\mathbb{P}(mG = x) = q^{-n}$。
:::

::: proof
设$m_i \ne 0$。任意固定$G$中除第$i$行外的所有行，记它们的和为$z = \sum_{l \ne i} m_l g_l$。则$mG = x$成立当且仅当$g_i = m_i^{-1}(x - z)$。所以对每一组其他行的取值，$g_i$的$q^n$个取值中恰有一个可行。满足$mG = x$的矩阵有$q^{(k-1)n}$个，总共有$q^{kn}$个。
:::

::: lean prop:lcod-random-generator
:::

两个模型很接近。随机矩阵的秩为$k$的概率
$$ \frac{N(n, k)}{q^{kn}} = \prod_{i=0}^{k-1} \bigl( 1 - q^{i-n} \bigr) , $$ {#eq:lcod-full-rank}
其中的数$N(n, k)$取自@thm:lcod-count的证明。当$k = 50$、$n = 100$、$q = 2$时，它大于$1 - 2^{-50}$。已知秩为$k$，该码是均匀的$[n, k]_q$码，因为每个码都有$N(k, k)$个生成矩阵。当$k = n$时，这个乘积就是方阵可逆的概率。当$q = 2$时，它随$n$增大而从$1/2$降到$0.2888$。

::: check chk:lcod-counting
1. 有多少个$[3, 1]_3$码？按校验矩阵列出二进制$[3, 2]$码。
2. 一个随机的二进制$[10, 5]$码包含$1111111111$的概率是多少？
3. 对于哪些$k$，随机$[n, k]_q$码以概率1包含给定的非零词？
:::
