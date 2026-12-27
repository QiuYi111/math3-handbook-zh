---
title: 高斯二项式系数
---

二项式系数$\binom{n}{k}$等于$n!/(k!\,(n - k)!)$。把每个阶乘换成 q-阶乘（写成$q$-阶乘），就得到它的$q$-模拟。本节说明，结果是一个系数为非负整数的多项式；办法是找出这些系数在数什么。

## 定义

::: definition def:qan-gaussian-binomial (高斯二项系数)
对于整数 $0 \le k \le n$，**高斯二项系数** 定义为
$$ \binom{n}{k}_q = \frac{[n]_q!}{[k]_q! \, [n - k]_q!} . $$ {#eq:qan-gaussian}
当$k < 0$或$k > n$时，我们约定$\binom{n}{k}_q = 0$。
:::

::: lean def:qan-gaussian-binomial
:::

高斯二项系数也叫 q-二项系数或高斯多项式（q 写作$q$）。按定义，它们是多项式的商。例如，
$$ \binom{4}{2}_q = \frac{[4]_q \, [3]_q}{[2]_q \, [1]_q} = \frac{(1 + q)(1 + q^2)(1 + q + q^2)}{1 + q} = 1 + q + 2q^2 + q^3 + q^4 , $$
这是@fig:qan-opening中的多项式。这里，$1 + q$整除$[4]_q = (1 + q)(1 + q^2)$，商是一个多项式。本节的第一个定理说明，这种情形总是成立。有两种情形很直接：$\binom{n}{0}_q = \binom{n}{n}_q = 1$，以及$\binom{n}{1}_q = [n]_q!/[n - 1]_q! = [n]_q$。

## 字词的逆序

设$W(n, k)$是所有这样的词的集合：词$u = u_1 u_2 \cdots u_n$由$k$个 1 和$n - k$个 0 组成。它共有$\binom{n}{k}$个元素，因为选好 1 所在的位置，就确定了一个词。词$u$的[逆序]{.idx}，是指这样一对位置$i < j$：$u_i > u_j$，和@def:pst-inversion中排列的逆序定义一样。对于 0 和 1 组成的词，逆序就是一个 1 出现在一个 0 的前面。我们用$\operatorname{inv}(u)$表示逆序的个数。词$0^{n-k} 1^k$没有逆序，词$1^k 0^{n-k}$有最多的逆序，共$k (n - k)$个。

::: theorem thm:qan-inversions-of-words (字词的逆序)
对于$0 \le k \le n$，
$$ \sum_{u \in W(n, k)} q^{\operatorname{inv}(u)} = \binom{n}{k}_q . $$ {#eq:qan-words}
:::

::: proof
我们构造一个双射$\Phi$，从$S_n$到所有满足$u \in W(n, k)$、$w' \in S_k$和$w'' \in S_{n-k}$的三元组$(u, w', w'')$。把$n - k + 1, \dots, n$中的数叫做大数，$1, \dots, n - k$中的数叫做小数。对于$w \in S_n$：

- 当$w_i$是大数时，$u_i = 1$；当$w_i$是小数时，$u_i = 0$；
- $w'$由$w$中的大数按它们在$w$中出现的先后顺序排列而成，再将每个大数减去$n - k$，得到$[k]$的一个排列；
- $w''$由$w$中的小数按它们在$w$中出现的先后顺序排列而成，它是$[n - k]$的一个排列。

例如，取$n = 5$和$k = 2$，排列$w = 41523$给出$u = 10100$、$w' = 12$和$w'' = 123$。给定这三个数，我们就能求出$w$。把$w'$的各项各加上$n - k$，按顺序放到$u$中 1 的位置，再把$w''$的各项放到 0 的位置。所以$\Phi$是一个双射。

现在，按$w_i$和$w_j$的大小，把$w$的逆序对$(i, j)$分类。如果两者都是大数，那么这一对是$w'$的逆序，而且$w'$的每个逆序恰好以这种方式出现一次。如果两者都是小数，那么这一对是$w''$的逆序。如果一个大、一个小，那么这对位置恰好能构成逆序，当且仅当大数排在前面，也就是$u_i = 1$且$u_j = 0$。所以
$$ \operatorname{inv}(w) = \operatorname{inv}(u) + \operatorname{inv}(w') + \operatorname{inv}(w'') . $$
在$S_n$上对$q^{\operatorname{inv}(w)}$求和，并借助双射$\Phi$。转换为对三元组求和后，求和式可以分开计算，由@eq:qan-factorial-inversions得到
$$ [n]_q! = \Bigl( \sum_{u \in W(n, k)} q^{\operatorname{inv}(u)} \Bigr) \, [k]_q! \, [n - k]_q! . $$
再除以$[k]_q! \, [n - k]_q!$，它不是多项式。
:::

::: lean thm:qan-inversions-of-words
:::

该定理回答了@exr:pst-maj-q-binomial的第一部分。第二部分说明，主要指数在$W(n, k)$上具有相同的多项式，因此高斯二项式系数对字也具有马洪性质。

::: proposition prop:qan-polynomial (高斯二项式是多项式)
对于$0 \le k \le n$，$\binom{n}{k}_q$是关于$q$的次数为$k (n - k)$的多项式。它的系数都是非负整数，常数项和首项系数都是 1；而$q^i$的系数，是$W(n, k)$中逆序数为$i$的词的个数。
:::

::: proof
由@thm:qan-inversions-of-words可知，$q^i$的系数计数逆序数为$i$的词。没有逆序的词只有$0^{n-k} 1^k$，逆序数为$k (n - k)$的词只有$1^k 0^{n-k}$，因为这是可能的最大逆序数。
:::

::: lean prop:qan-polynomial
:::

::: corollary cor:qan-q-to-one (q = 1 时的值)
当$q = 1$时，有$[n]_1 = n$、$[n]_1! = n!$和$\binom{n}{k}_1 = \binom{n}{k}$。
:::

::: proof
前两个按项相加成立。对于第三个，$\binom{n}{k}_q$的系数相加得到$|W(n, k)| = \binom{n}{k}$，依据是@prop:qan-polynomial。
:::

::: lean cor:qan-q-to-one
:::

## q-帕斯卡法则

帕斯卡法则$\binom{n}{k} = \binom{n-1}{k-1} + \binom{n-1}{k}$有两个$q$-类比。它们在$q$的幂次上不同，但在$q = 1$处一致。

::: theorem thm:qan-pascal (q-帕斯卡法则)
对于$1 \le k \le n - 1$，
$$ \binom{n}{k}_q = \binom{n-1}{k-1}_q + q^k \binom{n-1}{k}_q , $$ {#eq:qan-pascal-1}
$$ \binom{n}{k}_q = q^{n-k} \binom{n-1}{k-1}_q + \binom{n-1}{k}_q . $$ {#eq:qan-pascal-2}
:::

::: proof
按最后一个字母对单词$u \in W(n, k)$进行排序。如果$u_n = 1$，则最后一个字母无逆序，且$u_1 \cdots u_{n-1}$是$W(n - 1, k - 1)$中具有相同逆序数的任意一个词。如果$u_n = 0$，则最后一个字母与每一个$k$形成逆序，且$u_1 \cdots u_{n-1}$是$W(n - 1, k)$中的任意一个词。将$q^{\operatorname{inv}(u)}$按这两种情况求和，并使用@thm:qan-inversions-of-words：得到@eq:qan-pascal-1。改为按第一个字母排序。第一个字母为1会与每一个$n - k$个零形成逆序，而第一个字母为0则无逆序。得到@eq:qan-pascal-2。
:::

::: lean thm:qan-pascal
:::

也可以用代数方法证明。从@eq:qan-pascal-1式右边提出公因子$[n - 1]_q! / ([k]_q! \, [n - k]_q!)$。剩下的是$[k]_q + q^k [n - k]_q$，由@eq:qan-q-add可知它等于$[n]_q$。对于@eq:qan-pascal-2，使用$[n]_q = [n - k]_q + q^{n-k} [k]_q$。结合边界值$\binom{n}{0}_q = \binom{n}{n}_q = 1$，两条规则中任取一条，都能用关于$n$的归纳法确定所有高斯二项系数。

第一条规则给出一个类似帕斯卡三角形的图形，如@fig:qan-q-pascal所示。每个项等于它左上方的一项，加上$q^k$乘右上方的一项。彩色的项说明$\binom{5}{2}_q = \binom{4}{1}_q + q^2 \binom{4}{2}_q$：字符串$1122211$等于$1111$加上$11211$向右移两格的字符串。

::: figure fig:qan-q-pascal {fig=d2-qan-q-pascal width=1.0}
这里列出$0 \le k \le n \le 6$时的高斯二项系数$\binom{n}{k}_q$。每个项从左到右依次列出$q^0, q^1, q^2, \dots$的各次系数，所以$11211$等于$1 + q + 2q^2 + q^3 + q^4$。彩色的项是@eq:qan-pascal-1的一个例子。
:::

`examples/D2/qbinom`的程序`Gaussian`用`examples/D2/poly`中的多项式，按@eq:qan-pascal-1逐行构造。乘以$q^j$会把系数向上移$j$位。

```go file=examples/D2/qbinom/qbinom.go region=pascal
row := []poly.Poly{poly.New(1)} // row 0 of the q-Pascal triangle
for m := 1; m <= n; m++ {
    next := make([]poly.Poly, m+1)
    next[0], next[m] = poly.New(1), poly.New(1)
    for j := 1; j < m; j++ {
        // [m j] = [m-1 j-1] + q^j [m-1 j]
        shifted := poly.Mul(poly.Monomial(1, j), row[j])
        next[j] = poly.Add(row[j-1], shifted)
    }
    row = next
}
```

这些测试将每一项与通过多项式除法计算出的商@eq:qan-gaussian，以及所有$W(n, k)$的字的逆序进行比较，针对$n \le 12$。

## 对称性与单峰性

::: proposition prop:qan-symmetry (对称性)
对于$0 \le k \le n$，
$$ \binom{n}{k}_q = \binom{n}{n - k}_q \qquad \text{and} \qquad q^{k(n-k)} \binom{n}{k}_{1/q} = \binom{n}{k}_q . $$ {#eq:qan-symmetry}
:::

::: proof
第一个等式成立，是因为定义@eq:qan-gaussian在$k$和$n - k$上对称。对第二个等式，写出$\binom{n}{k}_q = \sum_i a_i q^i$，其中$a_i$是$W(n, k)$中逆序对数为$i$的词的数量。把字母倒过来写，仍然得到$W(n, k)$中的词。一个词有$k(n - k)$对“1在前、0在后”的数对。一个数对在倒过来写的词中是逆序对，当且仅当对应的数对在$u$中不是逆序对。所以$i$个逆序对变成$k(n - k) - i$个。因此$a_i = a_{k(n-k)-i}$，这就是第二个等式。
:::

::: lean prop:qan-symmetry
:::

第二个等式说明，系数正着读和倒着读一样：这个多项式是回文多项式。@fig:qan-coefficients给出了$\binom{8}{4}_q$的系数。系数先上升到中间，再下降。

::: figure fig:qan-coefficients {fig=d2-qan-coefficients width=1.0}
$\binom{8}{4}_q$的系数，从$q^0$到$q^{16}$。它们加起来等于$\binom{8}{4} = 70$，正着读和倒着读都一样，并且在中间项 8 之前从不下降。
:::

一个序列$a_0, a_1, \dots, a_m$是单峰的，意思是它先上升到最大值再下降：存在一个$j$，使得$a_0 \le a_1 \le \dots \le a_j \ge a_{j+1} \ge \dots \ge a_m$。二项式系数的每一行都是单峰的，可由比值$\binom{n}{k+1} / \binom{n}{k} = (n - k)/(k + 1)$看出。高斯二项式的系数没有这样的比值，已知的单峰性证明都很长。

::: theorem thm:qan-unimodal (西尔维斯特定理) {lean="none: Sylvester's theorem needs sl2 representations or O'Hara's proof, long"}
对于$0 \le k \le n$，$\binom{n}{k}_q$的系数构成一个单峰序列。
:::

我们不证明@thm:qan-unimodal。J. J. Sylvester 在 1878 年利用二元形式的不变量证明了它[@sylvester1878b]。后来的证明使用了李代数的表示。1990 年，K. O'Hara 通过分拆的显式映射给出了一个证明[@ohara1990]。@exr:qan-unimodal概述了用线性代数给出的证明。`examples/D2/qbinom`中的检验在$n \le 12$的范围内验证了这一定理。

::: check chk:qan-gaussian-binomial
1. 由@eq:qan-gaussian和@eq:qan-pascal-2计算$\binom{5}{2}_q$。
2. 列出$W(5, 2)$中逆序数为 3 的词。
3. 当$1 \le k \le n - 1$时，$\binom{n}{k}_q$中$q$的系数是多少？
:::
