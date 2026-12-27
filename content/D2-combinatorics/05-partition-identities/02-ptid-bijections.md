---
title: 划分之间的双射
---

具有相同生成函数的两类划分，每种大小的划分个数相同。用级数计算可以证明这一点，但没有给出从一类到另一类的映射。双射能提供更多信息：它解释了数量为什么相等，常常还能追踪其他统计量，而且程序可以运行它。本节给出三个双射：共轭，对每个$k \ge 2$的 Glaisher 映射，以及针对奇数部分和互异部分的 Sylvester 映射。

## 共轭

共轭是划分之间的第一个双射。它把 Ferrers 图沿对角线反射，并交换部分个数与最大部分的值（@thm:conjugate-partition）。我们在@prop:ptid-at-most-k-parts中用到了它，@def:ptid-durfee-square的 Durfee 方块在这个变换下保持不变。满足$\lambda' = \lambda$的划分是自共轭的（@ex:ptn-self-conjugate）。Durfee 方块把一个自共轭划分分成一个正方形和两块互为共轭的部分，@exr:ptid-self-conjugate从两个角度计数这些划分。

## 对每个 k 的 Glaisher 双射

@thm:odd-equals-distinct指出，把一个数分成奇数部分的方案数，等于把它分成互异部分的方案数。它的证明比较了两个乘积，D1 第7章中 Glaisher 的映射给出了一个双射（@fig:gf-glaisher）。两者都可以推广到每个$k \ge 2$。一个部分能被$k$整除，或者不能；它出现少于$k$次，或者不少。当$k = 2$时，没有偶数部分的划分就是分成奇数部分的划分，没有部分重复的划分就是分成互异部分的划分。

::: proposition prop:ptid-k-regular (不能被k整除的部分)
设$k \ge 2$。那么
$$ \prod_{j \ge 1} \frac{1 - q^{kj}}{1 - q^j} = \prod_{k \nmid j} \frac{1}{1 - q^j} . $$ {#eq:ptid-k-regular}
因此，对每个$n$，满足“没有任何部分出现$k$次或更多次”的$n$的划分个数，等于$n$的不含任何能被$k$整除的部分的划分个数。
:::

::: proof
分子$(q^k; q^k)_\infty$对$k$的每个倍数$m$，取因子$1 - q^m$的乘积。其中$k \mid j$的因子与$(q; q)_\infty$中的因子约去，剩下$k \nmid j$的因子。左边每个因子是$(1 - q^{kj})/(1 - q^j) = 1 + q^j + \dots + q^{(k-1)j}$，它允许部分$j$最多出现$0, 1, \dots, k - 1$次。右边的部分是$k$不能整除的数，个数不限。
:::

::: lean prop:ptid-k-regular
:::

Glaisher 映射把每个部分的份数写成$k$进制。每个正整数$b$恰好可写成$a k^i$，其中$a$唯一，满足$k \nmid a$且$i \ge 0$：用$k$不断除$b$，直到商不再是整数。每个数$c \ge 0$都恰好有一种展开$c = c_0 + c_1 k + c_2 k^2 + \dots$，其各位数字满足$0 \le c_i < k$。

::: theorem thm:ptid-glaisher (Glaisher 双射) {lean="none: Mathlib has the count, already tied as prop:ptid-k-regular. The map `G_k`, with base-`k` digits of the multiplicities, is long"}
设$k \ge 2$。设$\lambda$是$n$的一个划分，不含能被$k$整除的部分。设部分$a$出现了$c = c_0 + c_1 k + c_2 k^2 + \dots$次，其进制数字为$0 \le c_i < k$。对每个$i$，把这$c$个部分换成$c_i$个$a k^i$。这样得到双射$G_k$：从$n$的、不含能被$k$整除的部分的划分，到$n$的、没有任何部分出现$k$次或更多次的划分。
:::

::: proof
各部分之和不变，因为$\sum_i c_i \, a k^i = a c$。像中的一个部分$b$唯一确定满足$b = a k^i$和$k \nmid a$的$a$与$i$。因此，$b$在像中恰好出现$c_i$次，且$c_i < k$。反过来，把满足$k \nmid a$的划分$\mu$中的每个部分$b = a k^i$换成$k^i$个$a$。如果部分$a k^i$在$\mu$中出现$c_i < k$次，那么结果中$a$出现$c = \sum_i c_i k^i$次，且$c$在$k$进制下的各位数字就是$c_i$。所以这两个映射互为逆映射。
:::

@fig:ptid-glaisher展示了$G_2$在 25 的划分$5 + 5 + 3 + 3 + 3 + 1 + 1 + 1 + 1 + 1 + 1$上的结果。部分 5 出现$2 = 2^1$次，部分 3 出现$3 = 2^0 + 2^1$次，部分 1 出现$6 = 2^1 + 2^2$次。像为$10 + 6 + 4 + 3 + 2$。

::: figure fig:ptid-glaisher {fig=d2-ptid-glaisher width=0.9}
Glaisher 映射$G_2$作用在 25 的分成奇数部分的划分$5 + 5 + 3 + 3 + 3 + 1 + 1 + 1 + 1 + 1 + 1$上。相同的部分按个数中出现的 2 的幂合并成组。像$10 + 6 + 4 + 3 + 2$中的每个部分都画成由它而来的小片，并按对应的奇数部分着色。
:::

函数`Glaisher`作用于`examples/D2/partitions`，统计每个部分出现的次数，并把次数写成$k$进制：

```go file=examples/D2/partitions/partitions.go region=glaisher
mult := map[int]int{}
for _, a := range lam {
    mult[a]++
}
var out []int
for a, c := range mult {
    for b := a; c > 0; b, c = b*k, c/k {
        for range c % k {
            out = append(out, b)
        }
    }
}
```

测试对$n \le 30$的所有不含能被$k$整除的部分的划分，在$k = 2, 3, 4$时运行$G_k$及其逆映射。测试检查每个像中没有任何部分出现$k$次，逆映射能还原原划分，并且两类划分的个数相同。

## Sylvester 双射

Glaisher 映射会丢失划分的形状：有$2^j$个部分的划分$1 + 1 + \dots + 1$的像，是单独一个部分$2^j$。J. J. Sylvester 发现了从奇数部分到互异部分的第二个双射，它保留了更多信息 [@sylvester1882]。我们用@fig:ptid-sylvester中的图来描述它。把每个奇数部分$2m + 1$画成一行格子，以某一列为中心，中心两侧各有$m$个格子。

::: figure fig:ptid-sylvester {fig=d2-ptid-sylvester width=0.9}
Sylvester 映射作用在 22 的分成奇数部分的划分$7 + 5 + 5 + 3 + 1 + 1$上。每个部分是一行格子，居中在一列上。格子被切成若干角，每个角染一种颜色：一个角是由某一行往下的一列，加上该行在这一列一侧的格子。这些角分别有$9, 6, 4, 2, 1$个格子，$9 + 6 + 4 + 2 + 1$就是像。
:::

格子被切成若干角，两边的角交替出现。第一个角是中心列与顶行右半部分的和。第二个角是中心左边的一列，从第二行往下，再加上顶行的左半部分。剩下的行$2, 3, \dots$仍然是奇数部分居中的图。每行都少了两个格子：中心列的格子和它左边的一个；只有一个格子的行则消失了。对剩下的部分重复。

用数字表示，设$\lambda = (\lambda_1, \dots, \lambda_\ell)$的各部分都是奇数，设$\lambda_1 = 2m_1 + 1$，并设$\ell_3$为不小于 3 的部分个数。第一个角有$d_1 = \ell + m_1$个格子。如果$\lambda_1 = 1$，就没有第二个角，映射到此结束。否则第二个角有$d_2 = (\ell_3 - 1) + m_1$个格子，剩下的仍然是划分
$$ \lambda^- = (\lambda_2 - 2, \lambda_3 - 2, \dots, \lambda_{\ell_3} - 2) $$ {#eq:ptid-sylvester-rest}
且各部分都是奇数。映射$S$把$\lambda$送到$d_1, d_2$，后面再接$S(\lambda^-)$。对于$7 + 5 + 5 + 3 + 1 + 1$，前两个角分别有$6 + 3 = 9$和$3 + 3 = 6$个格子，剩下的是$3 + 3 + 1$。于是得到$4$和$2$，剩下的是$1$，进而得到$1$。所以$S(\lambda) = 9 + 6 + 4 + 2 + 1$。

把互异部分划分中的连续整数构成的最大一段称为一个 run。像$9 + 6 + 4 + 2 + 1$有四个 run：$9$、$6$、$4$和$2 + 1$，而划分$7 + 5 + 5 + 3 + 1 + 1$有四个不同的部分$7, 5, 3, 1$。这并非偶然。

::: theorem thm:ptid-sylvester (Sylvester 双射) {lean="none: this library has only the equality of the two counts, not the bijection of Sylvester"}
映射$S$是从$n$的分成奇数部分的划分，到$n$的分成互异部分的划分的双射。$\lambda$的不同部分个数，等于$S(\lambda)$的 run 个数。
:::

::: proof
每个格子恰好属于一个角，所以$S(\lambda)$是$n$的划分。我们证明它的各部分严格递减。首先，$d_1 - d_2 = \ell - \ell_3 + 1 \ge 1$。如果$\lambda^-$是空的，那么$d_2 = m_1 \ge 1$是最后一个部分。否则$\lambda^-$有$\ell_3 - 1$个部分，最大部分为$\lambda_2 - 2 = 2(m_2 - 1) + 1$，且$\lambda_2 = 2m_2 + 1$。所以它的第一个角有$d_3 = (\ell_3 - 1) + (m_2 - 1)$个格子，且$d_2 - d_3 = m_1 - m_2 + 1 \ge 1$。对$n$归纳，$S(\lambda^-)$的各部分严格递减，从而$S(\lambda)$的各部分也严格递减。

接着证明$S$是单射。如果$S(\lambda)$只有一个部分$d_1$，那么$\lambda = 1 + \dots + 1$，且有$d_1$个部分。否则，由归纳假设，$(d_3, d_4, \dots) = S(\lambda^-)$唯一确定$\lambda^-$。然后$m_1 = d_2 - (\ell_3 - 1)$，其中$\ell_3 - 1$是$\lambda^-$的部分个数，而$\lambda$等于$d_1 - d_2 - 1 = \ell - \ell_3$。这些数唯一确定$\lambda$。由@thm:odd-equals-distinct，两类都是同样大小的有限集，所以单射$S$是双射。

对于这些运行，注意$d_1 - d_2 - 1$是$\lambda$的1个部分，也是$d_2 - d_3 - 1 = m_1 - m_2 = (\lambda_1 - \lambda_2)/2$。因此，在$d_1$之后出现空隙，当且仅当1是一个部分；在$d_2$之后出现空隙，当且仅当$\lambda_1 > \lambda_2$。运行的总数是1加上空隙的数量。由归纳法可知，$S(\lambda^-)$的运行数等于$\lambda^-$的不同部分数，而$\lambda^-$的不同部分数比$\lambda_2, \dots, \lambda_{\ell_3}$少2。加上这两个空隙，会包含部分1以及当它与$\lambda_2$不同时的部分$\lambda_1$。具有$\ell_3 \le 1$的情况在像中至多有两个部分，且情况类似。
:::

单射的证明用到了@thm:odd-equals-distinct的计数来得到双射。@exr:ptid-sylvester-bijection直接构造了逆映射，所以这个定理给出了该计数的另一种证明。函数`Sylvester`按下面的递归描述：

```go file=examples/D2/partitions/partitions.go region=sylvester
var out []int
for len(lam) > 0 {
    m := (lam[0] - 1) / 2 // the right half of the top row
    l3 := 0               // the number of parts >= 3
    for l3 < len(lam) && lam[l3] >= 3 {
        l3++
    }
    out = append(out, len(lam)+m)
    if m == 0 {
        break
    }
    out = append(out, l3+m-1)
    rest := make([]int, 0, l3)
    for _, a := range lam[1:l3] {
        rest = append(rest, a-2)
    }
    lam = rest
}
```

测试把`Sylvester`及其逆映射作用于$n \le 40$的所有分成奇数部分的划分。测试检查像的各部分互异，往返一次能还原原划分，并且 run 的个数与不同部分个数一致。

::: check chk:ptid-bijections
1. 将$G_2$应用于$3 + 3 + 3 + 3 + 1$，并将$G_3$应用于$2 + 2 + 2 + 2$。
2. 把 Sylvester 映射作用于$3 + 3 + 3$，并数出像的 run 个数。
3. Sylvester 映射把哪个分成奇数部分的划分送到$5 + 4 + 3$？
:::
