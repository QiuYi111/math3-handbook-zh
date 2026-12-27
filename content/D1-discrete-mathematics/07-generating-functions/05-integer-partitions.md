---
title: 整数划分
---

以正整数之和表示 5，且不考虑顺序，共有多少种方法？有七种：$5$、$4 + 1$、$3 + 2$、$3 + 1 + 1$、$2 + 2 + 1$、$2 + 1 + 1 + 1$和$1 + 1 + 1 + 1 + 1$。这又是“找零”问题，只不过每次使用面值为$1, 2, 3, \dots$的硬币。第二章的十二种情形中，在“相同球放入相同盒子”（@fig:twelvefold-way）的情形里也遇到了这些和。

::: definition def:integer-partition (整数拆分)
设 $n \ge 0$ 为一个整数。$n$ 的一个**整数划分**是有限的一组正整数列表 $\lambda = (\lambda_1, \lambda_2, \dots, \lambda_\ell)$，满足 $\lambda_1 \ge \lambda_2 \ge \dots \ge \lambda_\ell$ 且 $\lambda_1 + \dots + \lambda_\ell = n$。这些 $\lambda_i$ 称为它的部分。我们用 $p(n)$ 表示 $n$ 的整数划分的个数。
:::

::: lean def:integer-partition
:::

部分从大到小列出，因此每一种将$n$表示为和的形式（忽略顺序）恰好对应一个列表。我们也将分区写成和的形式，即$3 + 1 + 1$。数字0有一个分区，即空列表，所以$p(0) = 1$。前几个值是
$$ p(0), p(1), \dots, p(12) = 1, 1, 2, 3, 5, 7, 11, 15, 22, 30, 42, 56, 77 . $$
这些不是 F1 第6章的集合划分；集合划分是把一个集合分成若干块，第8章比较这两者。

一个划分有图示。其费尔默图中，第$\lambda_i$部分对应一行$\lambda_i$个方格，从上往下排列，左对齐。@fig:gf-ferrers展示了5的七个划分。第八章按列读取这些图示，从而得到该数的一个另一个划分。

::: figure fig:gf-ferrers {fig=d1-ferrers width=0.95}
五个数的七种划分的费尔马图。每种划分有一行方格，对应一个部分，最大的部分在最上方。每个图都有五个方格。
:::

## 欧拉乘积

一个分区$n$由其等于$k$的部份数量$m_k$固定，对于$k = 1, 2, \dots$，这些数量满足$1 \cdot m_1 + 2 \cdot m_2 + 3 \cdot m_3 + \dots = n$。对于最多有$K$个部分的分区，@prop:gf-change取值$1, \dots, K$时成立。
$$ \sum_{n \ge 0} p_{\le K}(n) \, x^n = \prod_{k=1}^{K} \frac{1}{1 - x^k} , $$ {#eq:gf-partitions-at-most}
其中$p_{\le K}(n)$是$n$的所有部分都不超过$K$的划分数目。$n$的划分中没有部分大于$n$。因此，对每个$K \ge n$，都有$p_{\le K}(n) = p(n)$，且@eq:gf-partitions-at-most中$x^n$的系数一旦$K \ge n$就不再改变。

我们用这一点来定义级数的无穷乘积。设 $B_1(x), B_2(x), \dots$ 为一个级数，且对每个 $n$，$x^n$ 在 $B_1(x) \cdots B_K(x)$ 中的系数对所有足够大的 $K$ 都相同。那么 $\prod_{k \ge 1} B_k(x)$ 是一个级数，其 $x^n$ 的系数就是这个共同值。以这种意义，我们已经证明了欧拉定理。

::: theorem thm:euler-partition-product (欧拉关于划分的乘积公式)
划分数的生成函数是
$$ \sum_{n \ge 0} p(n) \, x^n = \prod_{k \ge 1} \frac{1}{1 - x^k} = \frac{1}{(1 - x)(1 - x^2)(1 - x^3) \cdots} . $$ {#eq:gf-euler-product}
:::

::: lean thm:euler-partition-product
:::

同样的推理可以用于满足其他部分条件的划分。如果部分必须属于一组正整数$S$，则仅保留因子$\frac{1}{1 - x^k}$中满足$k \in S$的部分。如果每个部分最多出现一次，那么部分$k$最多使用$m_k = 0$或$1$次。那么部分$k$对应的因子是$1 + x^k$，且
$$ \sum_{n \ge 0} q(n) \, x^n = \prod_{k \ge 1} (1 + x^k) , $$ {#eq:gf-distinct-product}
其中$q(n)$表示将$n$划分为不同部分的分拆数。$x^n$在$\prod_{k=1}^{K} (1 + x^k)$中的系数再次在$K \ge n$时停止变化。

## 奇数部分与不同部分

6 的奇数划分是 $5 + 1$、$3 + 3$、$3 + 1 + 1 + 1$ 和 $1 + 1 + 1 + 1 + 1 + 1$。6 的不同部分划分是 $6$、$5 + 1$、$4 + 2$ 和 $3 + 2 + 1$。每种划分都有四个，这并非偶然。

::: theorem thm:odd-equals-distinct (奇数部分与不同部分)
对于每一个$n \ge 0$，将$n$分成奇数部分的方案数等于将$n$分成不同部分的方案数。
:::

::: proof
对每一个$k \ge 1$，$1 + x^k = \frac{1 - x^{2k}}{1 - x^k}$，因为$(1 + x^k)(1 - x^k) = 1 - x^{2k}$。固定$K \ge 1$，并乘以$k = 1, \dots, K$：
$$ \prod_{k=1}^{K} (1 + x^k) = \frac{(1 - x^2)(1 - x^4) \cdots (1 - x^{2K})}{(1 - x)(1 - x^2) \cdots (1 - x^K)} . $$
分母中每个与 $j$ 为偶数的因子 $1 - x^{j}$ 都与分子中的因子 $1 - x^{j}$ 相消，因为 $j \le K \le 2K$。剩下的部分是
$$ \prod_{k=1}^{K} (1 + x^k) = \prod_{\substack{j \le K \\ j \text{ odd}}} \frac{1}{1 - x^j} \cdot \prod_{K < 2k \le 2K} (1 - x^{2k}) . $$
最后一个乘积是 1 加上次数大于 $K$ 的各项。比较两边 $x^n$ 的系数，关于 $n \le K$。将 $n$ 分成至多 $K$ 个不同部分的分拆数目，等于将 $n$ 分成至多 $K$ 个奇数部分的分拆数目。由于 $n \le K$，对部分的上界 $K$ 不再是限制条件，定理得证。
:::

::: lean thm:odd-equals-distinct
:::

这个证明是关于级数的计算，它并未提示如何将一种划分转化为另一种划分。J. W. L. Glaisher 在1883年找到了这样的双射关系[@glaisher1883]。它利用了两个事实：每个正整数恰好可以以一种方式表示为$m \cdot 2^j$，其中$m$为奇数且$j \ge 0$；并且恰好可以以一种方式表示为互不相同的2的幂之和，即它的二进制形式。

::: proof (Glaisher 的证明)
设 $\lambda$ 是将 $n$ 分成奇数部分的划分，且奇数部分 $m$ 出现 $r_m$ 次。将 $r_m$ 写成二进制形式，作为若干不同幂次 $2^{j}$ 的和。将每个 $r_m$ 部分 $m$ 替换为对应于 $r_m$ 中每个幂次 $2^j$ 的部分 $m \cdot 2^{j}$。部分的总和不变，因为 $\sum_j m 2^j = m r_m$。新得到的部分互不相同：其中两个部分是 $m 2^j$ 和 $m' 2^{j'}$，且 $m$ 与 $m'$ 为奇数，若它们相等，则有 $m = m'$ 与 $j = j'$。反之，设 $\mu$ 是将 $n$ 划分为互不相同的部分的划分。将每个部分写成 $m 2^j$，其中 $m$ 为奇数，并将其替换为 $2^j$ 个部分 $m$。这样得到一个奇数部分的划分。对于每个奇数 $m$，$\mu$ 中的部分 $m 2^j$ 具有互不相同的 $j$，因此产生 $r_m = \sum 2^j$ 个部分 $m$，而 $r_m$ 的二进制形式会还原出相同的部分。因此，这两个映射相互抵消，是双射。
:::

@fig:gf-glaisher展示了15的划分$5 + 3 + 3 + 1 + 1 + 1 + 1$的图示。部分5出现一次并保持不变。部分3出现$2 = 2^1$次，并变为$3 \cdot 2 = 6$。部分1出现$4 = 2^2$次，并变为$1 \cdot 4 = 4$。像为$6 + 5 + 4$。

::: figure fig:gf-glaisher {fig=d1-odd-distinct width=0.9}
兰兰对 15 的奇数划分$5 + 3 + 3 + 1 + 1 + 1 + 1$进行双射。相等的部分被分组，分组大小是其数量中的 2 的幂：两个部分 3 合并为一个部分 6，四个部分 1 合并为一个部分 4。像$6 + 5 + 4$具有互异的部分。
:::

## 计算分割数

欧拉乘积也给出了一个算法。从数列 1 开始，乘以 $\frac{1}{1 - x^k}$ 对应 $k = 1, 2, \dots, n$，并保留系数直到 $x^n$。乘以 $\frac{1}{1 - x^k}$ 是乘以 $1 - x^k$ 的逆运算。若 $B(x) = \frac{A(x)}{1 - x^k}$，则 $B(x) = A(x) + x^k B(x)$，即 $b_m = a_m + b_{m-k}$。按 $m = k, k + 1, \dots, n$ 的递增顺序处理时，当需要某个值 $b_{m-k}$ 时，该值已经已知。因此，可以原地覆盖系数。

::: algorithm alg:partition-numbers (分割数)
1. 给定 $n \ge 0$
2. 设定$r_0 = 1$和$r_m = 0$用于$1 \le m \le n$。
3. 对于$k$从1到$n$
4. | 对于 $m$ 从 $k$ 到 $n$
5. | | 集合 $r_m = r_m + r_{m-k}$
6. 返回 $r_0, \dots, r_n$，它们是 $p(0), \dots, p(n)$
:::

::: lean alg:partition-numbers
:::

经过$k$次传递后，数$r_m$变为$p_{\le k}(m)$，将$m$划分为至多$k$个部分的划分数为@eq:gf-partitions-at-most。该算法大约进行$n^2/2$次加法运算。这些数值增长迅速，因此在`examples/D1/partitions`中的Go版本使用了`math/big`包中的大整数：

```go file=examples/D1/partitions/partitions.go region=dp
row := make([]*big.Int, n+1)
for m := range row {
    row[m] = big.NewInt(0)
}
row[0].SetInt64(1) // the empty partition

// multiply by 1/(1 - x^k) for k = 1, ..., n
for k := 1; k <= n; k++ {
    for m := k; m <= n; m++ {
        row[m].Add(row[m], row[m-k]) // use the part k once more
    }
}
return row
```

同一个包以另一种方式计算$p(n)$，通过欧拉五边形递推关系@exr:gf-pentagonal，测试验证两种方法在$n \le 1000$处结果一致。它们还通过相同的循环检查@thm:odd-equals-distinct在$n \le 200$处的值，使用@eq:gf-distinct-product及其奇数部分的因子。该包中的示例打印出$p(100)$和$p(200)$，然后打印$p(1000)$及其位数：

```text
190569292 3972999029388
24061467864032622473692149727991 32
```

所以$p(n)$的增长远比$2^n$慢，但比每一个$n$的幂快。G. H. Hardy 和 S. Ramanujan 在1918年[@hardyramanujan1918]发现了它的增长规律：
$$ p(n) \approx \frac{1}{4n\sqrt{3}} \, e^{\pi \sqrt{2n/3}} , $$
就其两旁之商趋于1而言。@fig:gf-partition-growth比较两边。对于$n = 1000$，商约为$0.986$。

::: figure fig:gf-partition-growth {fig=d1-partition-growth width=0.85}
分区数 $p(n)$ 与 $n \le 200$ 在对数尺度上以点的形式表示。曲线是 Hardy 和 Ramanujan 的估计值。$p(n)$ 与该估计值的比值在 $100 \le n \le 200$ 时介于 0.9 到 1 之间，并趋近于 1。
:::

::: check chk:gf-partitions
1. 列出将 7 分成不同部分的分拆方式，以及将 7 分成奇数部分的分拆方式。
2. 将 Glaisher 映射应用于 $3 + 3 + 3 + 1 + 1$，并将其逆映射应用于 $12 + 5$。
3. 用手使用@alg:partition-numbers求$p_{\le 2}(m)$对于$m \le 6$。
:::
