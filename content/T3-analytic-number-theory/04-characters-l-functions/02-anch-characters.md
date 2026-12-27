---
title: 模 q 的特征
---

::: definition def:anch-character (模 q 的特征)
设 $q \ge 1$。模 $q$的狄利克雷特征，或称模 $q$的特征，是函数 $\chi \colon \mathbb{Z} \to \mathbb{C}$，其中

1. 对所有$m$和$n$，$\chi(mn) = \chi(m) \chi(n)$；
2. $\chi(n + q) = \chi(n)$ 对所有 $n$；
3. $\chi(n) \neq 0$当且仅当$\gcd(n, q) = 1$。
:::

**主特征**$\chi_0$（模$q$）在满足$\gcd(n, q) = 1$的每个$n$处取$1$，在其余$n$处取$0$。当$q = 1$时，它是唯一的特征，并且在每个整数处取$1$。

::: remark rem:anch-names (其他分卷)
N8 也讨论了狄利克雷特征，A5 则涉及一般群的特征。本书从原根出发证明所需内容。
:::

由$\chi(1) = \chi(1)^2 \neq 0$得$\chi(1) = 1$。若$\gcd(n, q) = 1$，则$n^{\varphi(q)} \equiv 1$模$q$，因此有$\chi(n)^{\varphi(q)} = 1$和$|\chi(n)| = 1$。共轭$\bar\chi$是一个特征，对这些$n$有$\bar\chi(n) = \chi(n)^{-1}$。两个模$q$的特征的乘积是模$q$的特征。最后，$\chi(-1)^2 = 1$。若$\chi(-1) = 1$，则称该特征为*偶*特征；若$\chi(-1) = -1$，则称其为*奇*特征。

## 有多少个

::: theorem thm:anch-count (字符的数量)
设 $q \ge 1$。

1. 模$q$恰好有$\varphi(q)$个特征。
2. 若$\gcd(a, q) = 1$且$a \not\equiv 1 \pmod q$，则存在模$q$的特征$\chi$，满足$\chi(a) \neq 1$。
3. 设$q = q_1 q_2$，其中$\gcd(q_1, q_2) = 1$。模$q$的特征是模$q_1$的特征$\chi_1$与模$q_2$的特征$\chi_2$的乘积$\chi_1 \chi_2$，并且$\chi$唯一决定$\chi_1$和$\chi_2$。
:::

::: proof
*第一步：具有原根的素数幂。* 对$q = 1$，定理显然成立。设$q$为$2$、$4$或奇素数的幂。则$q$有原根$g$（@prop:ord-lift-prime-power）。数$\omega = \chi(g)$决定$\chi$，也决定$\omega^{\varphi(q)} = 1$。现在设$\omega$为满足$\omega^{\varphi(q)} = 1$的$\varphi(q)$个复数中的任意一个。若$\gcd(n, q) = 1$，令$\chi(n) = \omega^{\operatorname{ind}_g(n)}$；否则令$\chi(n) = 0$。由@prop:ord-index-rules，这是特征。因此第1部分成立。若$a \equiv g^j$且$0 < j < \varphi(q)$，取$\omega = e(\frac{1}{\varphi(q)})$可得$\chi(a) = e(\frac{j}{\varphi(q)}) \neq 1$。

*第二步：2的幂。* 设$q = 2^k$，其中$k \ge 3$。由@prop:ord-two-power，每个奇数$n$恰好与一个数$(-1)^i 5^j$同余，其中$0 \le i < 2$且$0 \le j < 2^{k - 2}$。相乘时，指数$i$模$2$相加，指数$j$模$2^{k - 2}$相加。与第一步一样，特征就是这些函数
$$ \chi\big( (-1)^i 5^j \big) = \varepsilon^i \omega^j , \qquad \varepsilon = \pm 1 , \quad \omega^{2^{k - 2}} = 1 . $$ {#eq:anch-two-power}
它们的数量是$2 \cdot 2^{k - 2} = \varphi(2^k)$。若$a \not\equiv 1$有$i = 1$，取$\varepsilon = -1$和$\omega = 1$。若它有$i = 0$和$j > 0$，取$\omega = e(2^{2 - k})$。

*步骤3：积。* 设$q = q_1 q_2$如第3部分所述。则$\gcd(n, q) = 1$当且仅当$n$与$q_1$、$q_2$互素，因此$\chi_1 \chi_2$是模$q$的特征。现在设$\chi$为模$q$的特征。对于与$q_1$互素的$n$，设$n'$为方程$n' \equiv n \pmod{q_1}$和$n' \equiv 1 \pmod{q_2}$的解。该解在模$q$下存在且唯一，由@thm:zn-crt-map可知。若$\chi = \chi_1 \chi_2$，则$\chi_1(n) = \chi_1(n') \chi_2(n') = \chi(n')$。因此$\chi_1$唯一，$\chi_2$也唯一。关于存在的证明，定义$\chi_1(n) = \chi(n')$和$\chi_2(n) = \chi(n'')$，使其满足$n'' \equiv 1 \pmod{q_1}$和$n'' \equiv n \pmod{q_2}$。两者均为特征。由于$n'n'' \equiv n$模$q$，可得$\chi = \chi_1 \chi_2$。

*第四步：所有模数。* 由第3部分，特征的数量相乘，$\varphi$也相乘。这就得到第1部分。若$a \not\equiv 1$模$q$不成立，则$a \not\equiv 1$模$q$中的某个素数幂不成立。对这个素数幂取满足$\chi_1(a) \neq 1$的特征，其余部分取主特征。
:::

证明给出了一个公式。设$m_1, \dots, m_r$为$q$中各素数幂对应的数$\varphi(p^k)$，其中$2^k$与$k \ge 3$给出两个数$2$和$2^{k - 2}$。每个与$q$互素的$n$在模每个$m_i$下都有指数$\operatorname{ind}_i(n)$。这些特征为
$$ \chi(n) = e\Big( \frac{j_1 \operatorname{ind}_1(n)}{m_1} + \cdots + \frac{j_r \operatorname{ind}_r(n)}{m_r} \Big) , \qquad 0 \le j_i < m_i . $$ {#eq:anch-index-form}

::: example ex:anch-five-eight-twelve (模 5、8 和 12 的四个特征)
第4.1节的表格列出了模$5$的四个特征。模$8$的单位是$1$、$3 \equiv -5$、$5$和$7 \equiv -1$，由@eq:anch-two-power得：

| $n$模$8$ | $1$ | $3$ | $5$ | $7$ |
|---|---|---|---|---|
| $\varepsilon = 1$, $\omega = 1$ | $1$ | $1$ | $1$ | $1$ |
| $\varepsilon = -1$, $\omega = 1$ | $1$ | $-1$ | $1$ | $-1$ |
| $\varepsilon = 1$, $\omega = -1$ | $1$ | $-1$ | $-1$ | $1$ |
| $\varepsilon = -1$, $\omega = -1$ | $1$ | $1$ | $-1$ | $-1$ |

模$12 = 3 \cdot 4$时，这些特征是乘积。它们在$5, 7, 11$处的值为$1, 1, 1$和$-1, 1, -1$（来自$3$），为$1, -1, -1$（来自$4$），以及$-1, -1, 1$（乘积）。模$8$和模$12$时，所有值都是实数，因为对每个单位$n$都有$n^2 \equiv 1$（@fig:anch-table）。
:::

::: figure fig:anch-table {fig=t3-anch-table width=0.95}
模$5$（左）和模$8$（右）的特征。每条箭头表示单位圆上的值$\chi(n)$，每个点表示值$0$。各行按两个表格中特征的顺序排列。
:::

## 正交性

::: theorem thm:anch-orthogonality (特征的正交性)
设$q \ge 1$，设$\chi$和$\psi$为模$q$的特征，设$a$和$n$为整数，且$\gcd(a, q) = 1$。则
$$ \sum_{n \bmod q} \chi(n) \overline{\psi(n)} = \begin{cases} \varphi(q) & \text{if } \chi = \psi , \\ 0 & \text{if } \chi \neq \psi , \end{cases} $$ {#eq:anch-orthogonality-n}
$$ \sum_{\chi} \overline{\chi(a)} \, \chi(n) = \begin{cases} \varphi(q) & \text{if } n \equiv a \pmod q , \\ 0 & \text{otherwise.} \end{cases} $$ {#eq:anch-orthogonality-chi}
:::

::: proof
对于@eq:anch-orthogonality-n，特征$\chi\bar\psi$是主特征当且仅当$\chi = \psi$。因此设$\psi = \chi_0$和$S = \sum_n \chi(n)$。若$\chi = \chi_0$，则$S = \varphi(q)$。若$\chi \neq \chi_0$，则存在与$q$互素的$b$，满足$\chi(b) \neq 1$。当$n$遍历所有类时，$bn$也遍历所有类。因此$\chi(b) S = \sum_n \chi(bn) = S$，且$S = 0$。

对于@eq:anch-orthogonality-chi，取$a'$，使$aa' \equiv 1$模$q$成立。则$\overline{\chi(a)} \chi(n) = \chi(a'n)$，且$a'n \equiv 1$当且仅当$n \equiv a$。因此设$a = 1$和$S = \sum_\chi \chi(n)$。若$n \equiv 1$，所有$\varphi(q)$项都是$1$。若$\gcd(n, q) > 1$，所有项都是$0$。在其他情况下，@thm:anch-count给出特征$\psi$，满足$\psi(n) \neq 1$。当$\chi$遍历所有特征时，$\psi\chi$也遍历所有特征。因此$\psi(n) S = S$，且$S = 0$。
:::

对于@eq:anch-orthogonality-n，将表格的两行相乘（@fig:anch-orthogonality）。

::: figure fig:anch-orthogonality {fig=t3-anch-orthogonality width=0.9}
左：模$7$的六个特征的表格，满足$\chi_j(3^k) = e(\frac{jk}{6})$。各列是$3$的幂，每格显示值的方向。右：$\chi_1$和$\bar\chi_3$两行及其在横线下方的乘积。六个方向相加得$0$。
:::

第二个关系是第五章的工具。对于每一个收敛绝对的序列$c_n$，以及$\gcd(a, q) = 1$，
$$ \sum_{n \equiv a \, (q)} c_n = \frac{1}{\varphi(q)} \sum_\chi \overline{\chi(a)} \sum_n c_n \chi(n) . $$ {#eq:anch-class-sum}

对于$\chi \neq \chi_0$，一个完整周期内的和为$0$，因此只需计算最后一个不完整周期：
$$ \Big| \sum_{M < n \le M + N} \chi(n) \Big| \le \varphi(q) < q \qquad (\chi \neq \chi_0, \text{ all integers } M \text{ and } N \ge 0). $$ {#eq:anch-trivial-sum}

::: check chk:anch-characters
1. 模$24$的特征有多少个？它们可能取哪些值？
2. 求$\sum_\chi \chi(n)^2$，其中$n = 2$和$n = 4$取遍模$5$的所有特征。
:::
