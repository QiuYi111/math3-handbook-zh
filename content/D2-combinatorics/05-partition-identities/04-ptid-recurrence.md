---
title: 欧拉对 p(n) 的递推公式
---

五边形数定理把$p(n)$的生成函数的逆表示成一个稀疏级数。两者相乘，就得到$p(n)$的递推关系，约有$\sqrt{n}$项。本节证明这个递推关系，把它变成算法，并用同一定理得到另一个递推关系，用来计算$n$的正因数之和。

## 递推关系

::: theorem thm:ptid-euler-recurrence (欧拉递推公式)
约定$p(m) = 0$，当$m < 0$时。对每个$n \ge 1$，
$$ p(n) = \sum_{k \ge 1} (-1)^{k+1} \Bigl( p\bigl(n - \tfrac{k(3k-1)}{2}\bigr) + p\bigl(n - \tfrac{k(3k+1)}{2}\bigr) \Bigr) , $$ {#eq:ptid-euler-recurrence}
也就是说，$p(n) = p(n - 1) + p(n - 2) - p(n - 5) - p(n - 7) + p(n - 12) + p(n - 15) - \dots$。
:::

::: proof
由@eq:ptid-euler-product得$(q; q)_\infty \cdot \sum_{m \ge 0} p(m) q^m = 1$。将第一个因式写成@eq:ptid-pentagonal，并比较$q^n$中$n \ge 1$的系数。
$$ \sum_{k = -\infty}^{\infty} (-1)^k \, p\bigl(n - k(3k - 1)/2\bigr) = 0 . $$
$k = 0$这一项是$p(n)$。把其他项移到右边，并把$k$与$-k$合并。
:::

::: lean thm:ptid-euler-recurrence
:::

当五边形数超过 $n$时，级数和就停止。对$n = 30$，不超过 30 的广义五边形数是 $1, 2, 5, 7, 12, 15, 22, 26$，所以
$$ p(30) = p(29) + p(28) - p(25) - p(23) + p(18) + p(15) - p(8) - p(4) . $$
代入数值$4565, 3718, 1958, 1255, 385, 176, 22, 5$，得$5604$。@fig:ptid-recurrence在$p(n)$的图像上标出了这八个点。

::: figure fig:ptid-recurrence {fig=d2-ptid-recurrence width=0.95}
划分函数值$p(n)$在$n \le 60$范围内的图像，用对数刻度显示。@eq:ptid-euler-recurrence中$p(30) = 5604$这一行用到的八项用颜色标出：符号为$+$的项实心，符号为$-$的项空心。最大的项来自最小的五边形数。
:::

较大的$p$项排在前面，前两项之和就已超过$p(n)$。成对的符号$+ + - - + + \dots$使部分和在$p(n)$上下摆动，每次摆动的幅度都更小。这并没有证明什么，但说明了各项如何相互抵消。

## 一个算法

递推式按顺序计算$p(0), p(1), \dots, p(n)$。计算$p(m)$需要用到不超过$m$的广义五边形数。这类数大约有$2\sqrt{2m/3}$个，因为$k(3k - 1)/2 \le m$表示$k \lesssim \sqrt{2m/3}$。

::: algorithm alg:ptid-euler-recurrence (用欧拉递推式计算分拆数)
1. 输入：$n \ge 0$
2. $p_0 \leftarrow 1$
3. 对$m = 1, 2, \dots, n$循环：
4. | $s \leftarrow 0$
5. | 当$k(3k - 1)/2 \le m$时，对$k = 1, 2, \dots$循环：
6. | | 对$k(3k - 1)/2$和$k(3k + 1)/2$中的$g$，当$g \le m$时：
7. | | | 若$k$为奇数：$s \leftarrow s + p_{m-g}$，否则$s \leftarrow s - p_{m-g}$
8. | $p_m \leftarrow s$
9. 返回 $p_0, \dots, p_n$
:::

该算法大约做$\frac{4}{3}\sqrt{2/3} \, n^{3/2}$次加法和减法。@alg:partition-numbers中的方法将$n$个因子$1/(1 - q^j)$相乘，大约做$n^2/2$次加法，所以递推法约快$\sqrt{n}$倍。两种方法都适用于大整数，因为$p(n)$约有$1.1 \sqrt{n}$个十进制位。函数`Numbers`在输入`examples/D2/partitions`上按该算法计算，类型为`big.Int`：

```go file=examples/D2/partitions/partitions.go region=recurrence
p[0] = big.NewInt(1)
for m := 1; m <= n; m++ {
    s := new(big.Int)
    for k := 1; Pentagonal(k) <= m; k++ {
        for _, g := range []int{Pentagonal(k), Pentagonal(-k)} {
            if g > m {
                continue
            }
            if k%2 == 1 {
                s.Add(s, p[m-g])
            } else {
                s.Sub(s, p[m-g])
            }
        }
    }
    p[m] = s
}
```

这些测试将`Numbers`与$1/(1 - q^j)$中各种级数在$n \le 1000$时的乘积比较，也与逐一列出的$n \le 30$的分拆数比较。它们还检查这些值
$$ \begin{gathered} p(100) = 190569292 , \quad p(200) = 3972999029388 , \\ p(1000) = 24061467864032622473692149727991 . \end{gathered} $$
D1 用乘积方法在`examples/D1/partitions`中计算了$p(n)$。那个程序和这个程序的结果一致，上一节的定理说明了原因。

## 麦克马洪表

1918年，G. H. Hardy 和 S. Ramanujan 发现了一个公式，把$p(n)$表示为若干项之和，这些项的增长趋势类似于$\exp(\pi\sqrt{2n/3})$[@hardyramanujan1918]。为了检验这个公式，他们需要精确值。P. A. MacMahon 用欧拉递推式手算了所有$n \le 200$的$p(n)$，论文中印出了他的表。由公式算出的$p(200) = 3972999029388$误差约为 0.004，所以公式的前八项和递推式给出了相同的整数。用@alg:ptid-euler-recurrence的计算器只需几毫秒就能核对同一张表。第11章还会讨论$p(n)$的增长以及 Hardy 和 Ramanujan 的公式。

## 约数和

设$\sigma(n)$为$n$的所有正约数之和，因此有$\sigma(6) = 1 + 2 + 3 + 6 = 12$。这个函数来自乘法，而$p(n)$来自加法，但欧拉发现$\sigma(n)$满足$p(n)$的递推关系，只需改动一处。

::: theorem thm:ptid-sigma-recurrence (约数和的欧拉递推式) {lean="none: needs the logarithmic derivative of the Euler product"}
当$m < 0$时，令$\sigma(m) = 0$。对每个$n \ge 1$，
$$ \sigma(n) = \sum_{k \ge 1} (-1)^{k+1} \Bigl( \sigma\bigl(n - \tfrac{k(3k-1)}{2}\bigr) + \sigma\bigl(n - \tfrac{k(3k+1)}{2}\bigr) \Bigr) , $$ {#eq:ptid-sigma-recurrence}
其中$\sigma(0)$一项读作$n$。
:::

::: proof
固定$N \ge n$，令$P(q) = (q; q)_N$，这是一个多项式。由导数的乘法法则，
$$ q P'(q) = P(q) \sum_{j=1}^{N} \frac{-j q^j}{1 - q^j} = -P(q) \sum_{j=1}^{N} \sum_{i \ge 1} j q^{ij} . $$
二重和中$q^m$的系数是$j \le N$的约数之和，即$m$的$\sigma(m)$，对应$m \le N$时。记作$P(q) = \sum_i e_i q^i$。当$j > N$时，这些因子不影响$q^N$之前的系数，所以由@eq:ptid-pentagonal可知，当$i = k(3k - 1)/2 \le N$时$e_i = (-1)^k$，而其余$i \le N$都有$e_i = 0$。$q^n$的系数给出
$$ n e_n = -\sum_{i=0}^{n-1} e_i \, \sigma(n - i) , \qquad \text{so} \qquad \sigma(n) = -\sum_{i=1}^{n-1} e_i \, \sigma(n - i) - n e_n , $$
因为$e_0 = 1$。项$-n e_n$仅在$n = k(3k \mp 1)/2$时非零，此时它的值为$(-1)^{k+1} n$。这就是把项$\sigma(0)$读作$n$，其符号包含在@eq:ptid-sigma-recurrence中。
:::

对于$n = 12$，递推关系给出
$$ \sigma(12) = \sigma(11) + \sigma(10) - \sigma(7) - \sigma(5) + 12 = 12 + 18 - 8 - 6 + 12 = 28 , $$
并且确实有$1 + 2 + 3 + 4 + 6 + 12 = 28$。欧拉称这一结果是数的一个极为奇妙的定律。证明说明了它成立的原因：$\sigma(n)$通过$(q; q)_\infty$的对数导数出现，而五边形定理使那个乘积变得稀疏。T1 用数论工具研究$\sigma(n)$。

::: check chk:ptid-recurrence
1. 用 D1 第7章中$p(0), \dots, p(12)$的值计算$p(13)$。
2. 当$n = 100$时，@eq:ptid-euler-recurrence有多少项？
3. 用@eq:ptid-sigma-recurrence计算$\sigma(13)$。
:::
