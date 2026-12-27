---
title: 未被发现的错误
---

只检测错误的码只有一种出错方式：信道把发送的码字变成另一个码字。此时所有校验都成立，错误未被检测到。由@thm:chan-correct-detect，这至少需要$d$个错误字母。其概率取决于各距离上的码字个数。

::: definition def:macw-weight-distribution (权重分布)
设$C$是$\mathbb{F}_q$上长度为$n$的线性码，$A_i$是汉明权为$i$的码字个数。列表$(A_0, A_1, \dots, A_n)$是$C$的**重量分布**。
:::

::: lean def:macw-weight-distribution
:::

因此$A_0 = 1$，且$\sum_i A_i = |C|$。如果$C \ne \{0\}$的最小距离为$d$，那么当$0 < i < d$时$A_i = 0$，且$A_d > 0$。

::: definition def:macw-weight-enumerator (权重生成函数)
$C$的**重量枚举式**是多项式
$$ W_C(x, y) = \sum_{c \in C} x^{n - \operatorname{wt}(c)} y^{\operatorname{wt}(c)} = \sum_{i=0}^{n} A_i \, x^{n-i} y^i . $$ {#eq:macw-enumerator}
:::

::: lean def:macw-weight-enumerator
:::

每个零字母贡献因子$x$，每个非零字母贡献因子$y$。码$\{0\}$的重量枚举式是$x^n$。整个空间$\mathbb{F}_q^n$的重量枚举式是$(x + (q - 1)y)^n$，因为每个字母是0或其余$q - 1$个值之一。二元重复码的重量枚举式是$x^n + y^n$，$[7, 4]$汉明码的重量枚举式是$x^7 + 7x^4y^3 + 7x^3y^4 + y^7$。

::: proposition prop:macw-undetected (未检测到的错误概率)
设$C$是长度为$n$的二元线性码。一个码字经交叉概率为$p$的二元对称信道发送。无论发送哪个码字，收到不同码字的概率都相同，即
$$ P_{\mathrm{ud}}(C, p) = \sum_{i=1}^{n} A_i \, p^i (1 - p)^{n-i} = W_C(1 - p, p) - (1 - p)^n . $$ {#eq:macw-undetected}
:::

::: proof
发送$c \in C$，收到$c + z$（@def:chan-bsc）。由于$C$是线性的，$c + z \in C$当且仅当$z \in C$。因此，错误未被检测到当且仅当$z$是非零码字。固定的权为$i$的字$z$出现的概率为$p^i (1 - p)^{n-i}$，而权为$i$的码字有$A_i$个。
:::

::: lean prop:macw-undetected
:::

::: example ex:macw-hamming-undetected (长度为7的汉明码)
这里$P_{\mathrm{ud}} = 7p^3(1 - p)^4 + 7p^4(1 - p)^3 + p^7$。对于$p = 0.01$，一个块以概率$1 - 0.99^7 \approx 0.0679$出错到达。它出错且通过所有校验的概率约为$6.8 \cdot 10^{-6}$，是前者的万分之一。对于$p = 1/2$，全部128个字以相同概率到达，其中15个是错误码字。由此得到$15/128$。
:::

同样地，对每个二元线性码有$P_{\mathrm{ud}}(C, 1/2) = (|C| - 1)/2^n$。对于$p \le 1/2$，这不总是最坏情况。码$\{00\dots0, 10\dots0\}$有$P_{\mathrm{ud}} = p(1 - p)^{n-1}$，其最大值在$p = 1/n$处取得。

对于词数较少的码，程序会访问这些词。每行从0开始取一个词就足够了，因为一个词的$q - 1$非零倍数具有相同的权重。

::: algorithm alg:macw-distribution (枚举法求权重分布)
1. 输入：行向量为$g_1, \dots, g_k$、定义在$\mathbb{F}_q$上的生成矩阵
2. 令$N_0 = \dots = N_n = 0$
3. 对于$r = 1, \dots, k$：遍历每个满足$m_j \in \mathbb{F}_q$的字$g_r + m_{r+1} g_{r+1} + \dots + m_k g_k$，并在$N_w$中对其权$w$加1
4. 输出：$A_0 = 1$，以及$w \ge 1$时的$A_w = (q - 1) N_w$
:::

这需要$(q^k - 1)/(q - 1)$次访问，因此适用于最多约$k = 24$个二进制码。汉明码$[127, 120, 3]$有$2^{120}$个码字，但其对偶码——单形码——仅有128个。后两节将证明这些数量已足够。

::: check chk:macw-opening
1. 求长度为 3 的所有偶权二进制码的权值生成函数。
2. 哪些线性码对所有$p$都有$P_{\mathrm{ud}}(C, p) = 0$？
3. 为何最小距离为$d$的码具有$P_{\mathrm{ud}}(C, p) \le (|C| - 1) p^d$的$0 \le p \le 1$？
:::
