---
title: 多重集、集合与循环
---

一个序列保持各项的顺序。整数的划分是忽略顺序的组合；项链是绕成圆圈的珠子序列，没有第一颗珠子。本节介绍这些对象的构造：多重集、不同对象组成的集合和循环。这些对象在生成函数上的运算，用到了对所有$k$的级数$B(x^k)$，以及形式指数和形式对数。

## 形式指数与形式对数

设$A(x)$是一个常数项为0的形式幂级数。则$A^k$中没有低于$x^k$的项，因此各项的和
$$ \exp A = \sum_{k \ge 0} \frac{A^k}{k!} , \qquad \log \frac{1}{1 - A} = \sum_{k \ge 1} \frac{A^k}{k} $$ {#eq:smb-exp-log}
都是形式幂级数，且每个级数中$x^n$的系数都是关于$k \le n$的有限和。当$A = x$时，第一个就是@prop:gf-exp-add的级数$E(x)$。

::: lemma lem:smb-exp-log (exp 与 log 的运算法则) {lean="none: needs `exp` and `log` of power series under `subst`; `log` is not in Mathlib"}
设$A$和$B$为常数项为0的形式幂级数。

1. $\exp(A + B) = \exp A \cdot \exp B$.
2. $(\exp A)' = A' \exp A$.
3. $\exp \bigl( \log \frac{1}{1 - A} \bigr) = \frac{1}{1 - A}$.
:::

::: proof
1. 由形式级数交换环中的二项式定理，有$(A + B)^n/n! = \sum_{k=0}^{n} \frac{A^k}{k!} \frac{B^{n-k}}{(n-k)!}$。对$n$求和，再比较每个$x^m$的系数；这些系数都是有限和。
2. 由@prop:gf-derivative的乘积法则得$(A^k)' = k A^{k-1} A'$。因此$(\exp A)' = \sum_{k \ge 1} A^{k-1} A'/(k-1)! = A' \exp A$。
3. 设 $L = \log \frac{1}{1 - A}$。则 $L' = \sum_{k \ge 1} A^{k-1} A' = A'/(1 - A)$。设 $G = (1 - A) \exp L$。由第2部分可知，$G' = -A' \exp L + (1 - A) L' \exp L = 0$。导数为0的级数为其常数项，因为 $n g_n = 0$ 对于 $n \ge 1$ 成立。所以 $G = 1$。
:::

## 多重集

::: definition def:smb-multiset (多重集构造)
设$\mathcal{B}$是一个类，且$b_0 = 0$。**多重集构造**$\operatorname{MSET}(\mathcal{B})$是$\mathcal{B}$中所有有限多重集构成的类。这样的多重集为每个$\beta \in \mathcal{B}$选定一个重数$m_\beta \ge 0$，且只有有限多个$m_\beta \ne 0$；它的大小是$\sum_\beta m_\beta \lvert \beta \rvert$。
:::

::: lean def:smb-multiset
:::

多重集就是 D1 所说的多重集：其中的对象可以重复出现，顺序不同不算不同。@fig:smb-multiset展示了一个树的多重集。

::: figure fig:smb-multiset {fig=d2-smb-multiset width=0.85}
一个由有根树组成的、大小为 10 的多重集，其中大小指顶点个数。树按种类分组，每种颜色代表一种类型，其重数$m_\beta$标在组下。每种类型$\beta$给出@eq:smb-multiset中的因子$1/(1 - x^{\lvert \beta \rvert})$，多重集从中取出项$x^{m_\beta \lvert \beta \rvert}$。
:::

::: theorem thm:smb-multiset (多重集的构造) {lean="none: needs Euler products over an infinite class, and `exp`/`log`"}
设$\mathcal{B}$是一个具有$b_0 = 0$的类。则$\operatorname{MSET}(\mathcal{B})$是一个类，其生成函数是
$$ \operatorname{MSET}(\mathcal{B})(x) = \prod_{n \ge 1} \frac{1}{(1 - x^n)^{b_n}} = \exp \Bigl( \sum_{k \ge 1} \frac{B(x^k)}{k} \Bigr) . $$ {#eq:smb-multiset}
:::

::: proof
固定$N$。大小不超过$N$的多重集对每个满足$\lvert \beta \rvert > N$的$\beta$都有$m_\beta = 0$。因此，它是在有限多个满足$\lvert \beta \rvert \le N$的$\beta$中选定重数，且每个重数都不超过$N$。每种大小都只有有限多个多重集。

对于一个对象$\beta$，$m_\beta$的所有选择构成一个类，它与$\operatorname{SEQ}(\{\beta\})$同构，级数为$1/(1 - x^{\lvert \beta \rvert})$。大小不超过$N$的多重集是一个重数元组，对每个满足$\lvert \beta \rvert \le N$的$\beta$各有一个重数。由@thm:smb-sum-product可知，多重集的级数与$1/(1 - x^{\lvert \beta \rvert})$的有限乘积在$x^N$以前各项相同。这共有$b_n$个因子$1/(1 - x^n)$，其中满足$n > N$的因子不影响$x^N$以前的项。由于$N$是任意的，就得到了@eq:smb-multiset中的乘积。

对于第二种形式，在@lem:smb-exp-log的第 3 部分中取$A = x^n$，得到$1/(1 - x^n) = \exp \bigl( \sum_{k \ge 1} x^{nk}/k \bigr)$。由第 1 部分，这些因子的乘积在$n = N$以前各项等于下面这个级数的指数：
$$ \sum_{n=1}^{N} b_n \sum_{k \ge 1} \frac{x^{nk}}{k} = \sum_{k \ge 1} \frac{1}{k} \sum_{n=1}^{N} b_n x^{nk} , $$
这与$\sum_k B(x^k)/k$在$x^N$处一致。
:::

@eq:smb-multiset右边的级数是$B$的[波利亚指数]{.idx}。它不是$\exp B(x)$。含$k \ge 2$的项修正了重复对象带来的差别。第 8 章将说明，普通级数$\exp B(x)$计数的是有标号对象的集合。整数划分是第一个例子。

::: corollary cor:smb-partitions-again (划分作为多重集) {lean="none: rests on the log derivative of the Euler product"}
设$\mathcal{I}$为正整数类。则$\operatorname{MSET}(\mathcal{I})$是整数划分类，其生成函数为欧拉乘积@eq:gf-euler-product。此外
$$ n \, p(n) = \sum_{k=1}^{n} \sigma(k) \, p(n - k) \qquad (n \ge 1) , $$ {#eq:smb-sigma-recurrence}
其中$\sigma(k)$是$k$的约数之和。
:::

::: proof
$n$的划分是若干个正整数构成的多重集，这些正整数之和为$n$。这里对所有$n \ge 1$都有$b_n = 1$，因此@eq:smb-multiset等于$\prod_n 1/(1 - x^n)$。这个递推关系是下面@alg:smb-polya-exp中当$b_d = 1$时的情形，其中$c_k = \sum_{d \mid k} d = \sigma(k)$。
:::

对于$n = 4$，@eq:smb-sigma-recurrence表示为$4 \cdot 5 = 1 \cdot 3 + 3 \cdot 2 + 4 \cdot 1 + 7 \cdot 1$。@eq:smb-multiset的乘积形式有利于证明，而指数形式则给出系数的快速递推关系。

::: algorithm alg:smb-polya-exp (波利亚指数)
1. 输入：一个类$\mathcal{B}$的数$b_1, \dots, b_N$
2. 对于$k = 1, \dots, N$：
3. | $c_k \gets \sum_{d \mid k} d \, b_d$
4. $a_0 \gets 1$
5. 对于$n = 1, \dots, N$：
6. | $a_n \gets \frac{1}{n} \sum_{k=1}^{n} c_k \, a_{n-k}$
7. 返回$\operatorname{MSET}(\mathcal{B})$的数$a_0, \dots, a_N$
:::

设$L = \sum_k B(x^k)/k$，则多重集的级数是$M = \exp L$。于是
$$ x L'(x) = \sum_{k \ge 1} x^k B'(x^k) = \sum_{k \ge 1} \sum_{d \ge 1} d \, b_d \, x^{dk} = \sum_{n \ge 1} c_n x^n , $$
并由@lem:smb-exp-log的第2部分得$x M' = (x L') M$。两边$x^n$的系数在第6行。该算法使用约$N^2$次整数运算，每次$a_n$都得出一个整数。在`examples/D2/symbolic`中，第一个循环将$d \, b_d$加到每个$d$的倍数上：

```go file=examples/D2/symbolic/symbolic.go region=polyaexp
c := zeros(len(b))
for d := 1; d < len(b); d++ {
    db := new(big.Int).Mul(big.NewInt(int64(d)), b[d])
    for k := d; k < len(b); k += d {
        c[k].Add(c[k], db) // c_k is the sum of d b_d over d | k
    }
}
return eulerTransform(c) // n a_n = c_1 a_{n-1} + ... + c_n a_0
```

## 不同物体的集合

::: definition def:smb-powerset (幂集构造法)
设$\mathcal{B}$是一个具有$b_0 = 0$的类。**幂集构造**$\operatorname{PSET}(\mathcal{B})$是$\mathcal{B}$的所有有限子集的类，子集的大小为其元素大小之和。
:::

::: lean def:smb-powerset
:::

子集是每个$m_\beta \in \{0, 1\}$的多重集。因此$\beta$的因子是$1 + x^{\lvert \beta \rvert}$。同样的证明给出下面的定理；@exr:smb-powerset-proof要求你自行验证。

::: theorem thm:smb-powerset (幂集构造法) {lean="none: this library has only the product for classes with finitely many objects, not the general formula"}
设$\mathcal{B}$为一个具有$b_0 = 0$的类，则
$$ \operatorname{PSET}(\mathcal{B})(x) = \prod_{n \ge 1} (1 + x^n)^{b_n} = \exp \Bigl( \sum_{k \ge 1} \frac{(-1)^{k-1}}{k} B(x^k) \Bigr) . $$ {#eq:smb-powerset}
:::

当$\mathcal{B} = \mathcal{I}$时，这就是划分成互不相同部分的级数$\prod_n (1 + x^n)$，@eq:gf-distinct-product。借助词典，欧拉定理（@thm:odd-equals-distinct）指出，奇数部分和互不相同部分的计数相同；这也就是说，奇整数的$\operatorname{MSET}$与所有整数的$\operatorname{PSET}$是同构的类。

## 循环

::: definition def:smb-cycle (循环构造)
设$\mathcal{B}$是一个类，且$b_0 = 0$。$\mathcal{B}$的循环是将序列$(\beta_1, \dots, \beta_k)$（其中$k \ge 1$）在旋转下视为相同：序列$(\beta_1, \dots, \beta_k)$和$(\beta_{j+1}, \dots, \beta_k, \beta_1, \dots, \beta_j)$给出同一个循环。**循环构造**$\operatorname{CYC}(\mathcal{B})$是这些循环构成的类，其大小取序列的大小。
:::

::: lean def:smb-cycle
:::

::: theorem thm:smb-cycle (循环构造) {lean="none: needs `log` of power series and the Möbius computation"}
设$\mathcal{B}$为一个具有$b_0 = 0$的类，设$\varphi$为欧拉函数。则
$$ \operatorname{CYC}(\mathcal{B})(x) = \sum_{k \ge 1} \frac{\varphi(k)}{k} \log \frac{1}{1 - B(x^k)} . $$ {#eq:smb-cycle}
:::

::: proof
固定$k \ge 1$，设旋转$\rho$把$(\beta_1, \dots, \beta_k)$变成$(\beta_2, \dots, \beta_k, \beta_1)$。有$k$项的循环是序列在$\rho$的各次幂作用下的等价类。对于一个序列$s$，满足$\rho^j s = s$的$j \in \{0, \dots, k-1\}$的集合对模$k$加法封闭。令$d$是这个集合中最小的正元素；若集合为$\{0\}$，则取$d = k$。那么$d$整除$k$，且该集合由$d$的倍数组成。因此$s, \rho s, \dots, \rho^{d-1} s$互不相同，$s$所在的循环有$d$个序列，每个都被$k/d$个旋转保持不变。所以每个循环恰好给出$k$个满足$\rho^j s = s$的数对$(s, j)$，而有$k$项的循环则是这些数对的$1/k$倍。

按$j$计数数对。令$g = \gcd(j, k)$。一个序列被$\rho^j$保持不变，当且仅当$\beta_i = \beta_{i+g}$对所有$i$成立（下标按模$k$计算），因为$j$的倍数模$k$正好是$g$的倍数。这样的序列是由$g$项组成的一块，重复$k/g$次，其级数是$B(x^{k/g})^g$。满足$\gcd(j, k) = g$的$j$就是满足$\gcd(j', k/g) = 1$的$g j'$，共有$\varphi(k/g)$个。令$d = k/g$，则有$k$项的循环的级数是
$$ \frac{1}{k} \sum_{d \mid k} \varphi(d) \, B(x^d)^{k/d} . $$
对$k$求和，并令$k = dm$。这给出$\sum_{d \ge 1} \frac{\varphi(d)}{d} \sum_{m \ge 1} \frac{B(x^d)^m}{m}$；由@eq:smb-exp-log，它就是@eq:smb-cycle。
:::

证明的第一段是[伯恩赛德引理]{.idx}的一个特例；第 10 章将对任意有限群证明它。对于$\operatorname{CYC}(\mathcal{Z} + \mathcal{Z})$（其中$B(x) = 2x$）的二进制[项链]{.idx}，@eq:smb-cycle中$x^n$的系数是
$$ \frac{1}{n} \sum_{d \mid n} \varphi(d) \, 2^{n/d} , $$ {#eq:smb-necklaces}
当$n = 6$时，这个系数是$(64 + 8 + 2 \cdot 4 + 2 \cdot 2)/6 = 14$。第 10 章计数在旋转和翻转下视为相同的项链，也计数有多种颜色珠子的项链。

::: check chk:smb-multiset
1. 利用$p(0), \dots, p(4)$中的@alg:smb-polya-exp，求 5 的划分数。
2. 一个类$\mathcal{B}$有两个大小为1的对象，没有其他大小的对象。$\operatorname{MSET}(\mathcal{B})$有多少个大小为3的对象？$\operatorname{PSET}(\mathcal{B})$有多少个大小为3的对象？
3. 使用@eq:smb-necklaces计算长度为4的二进制项链的数量，并列出它们。
:::
