---
title: 用二项式定理推恒等式
---

$\binom{n}{k}$的第三种读法是把它看作系数。一旦二项式系数出现在多项式中，就可以对它使用代数工具：给$x$代入数值、把多项式相乘、求导数。每一种工具都能把一个多项式之间的恒等式，变成许多个数值之间的恒等式。

## $(1 + x)^n$的展开式

::: proposition prop:bin-expansion ($1 + x$的幂的展开式)
对每个$n \ge 0$，作为$x$的多项式，有
$$ (1 + x)^n = \sum_{k=0}^{n} \binom{n}{k} x^k . $$ {#eq:bin-expansion}
:::

::: proof
把$(1 + x)^n$写成$n$个因子$(1 + x)$的乘积，从1到$n$编号，然后展开。乘积的每一项都从每个因子中取1或$x$，所以每一项对应$[n]$的一个子集$S$，其中$S$是取出$x$的那些因子组成的集合。对应于$S$的项是$x^{\lvert S \rvert}$。所以$x^k$的系数是$[n]$的$k$元子集的个数，由@thm:choose-counts-subsets知它是$\binom{n}{k}$。
:::

::: lean prop:bin-expansion
:::

这是F1第7章二项式定理中$a = x$、$b = 1$的情形，也是@thm:sel-multinomial-theorem中多项式定理的两个字母的情形。这里的证明用计数；F1中的证明用归纳法和帕斯卡法则。无论哪种方式，@eq:bin-expansion都是多项式恒等式，因此对每个实数$x$成立，也适用于乘积可交换的任何情形下的$x$，例如第6节中的模$p$整数。

## $x$的值

取值$x = 1$再次得到@cor:bin-row-sum的行和$\sum_k \binom{n}{k} = 2^n$。取值$x = -1$时，对$n \ge 1$，得到
$$ \sum_{k=0}^{n} (-1)^k \binom{n}{k} = (1 - 1)^n = 0 . $$ {#eq:bin-alternating}
这就是第一章的@prop:cnt-even-odd：非空集合中，偶数大小的子集和奇数大小的子集一样多。把两个和相加再除以2；当$n \ge 1$时，一行的偶数项$\binom{n}{0} + \binom{n}{2} + \binom{n}{4} + \dots$相加等于$2^{n-1}$。

::: example ex:bin-three-to-n (3的幂)
令$x = 2$：$\sum_k \binom{n}{k} 2^k = 3^n$。可以用计数来解释。右边计数的是由字母$a, b, c$组成、长度为$n$的词。按不等于$a$的位置组成的集合$S$来分类。一个有$k$个位置的集合$S$对应$2^k$个词，对应于用$b$或$c$填满这些位置的每一种方式；这样的集合有$\binom{n}{k}$个。
:::

某行一部分的交错和不为0，但它有闭式。

::: proposition prop:bin-partial-alternating (部分交错和)
对于$n \ge 1$和$m \ge 0$，
$$ \sum_{k=0}^{m} (-1)^k \binom{n}{k} = (-1)^m \binom{n-1}{m} . $$
:::

::: proof
由帕斯卡法则可知，$\binom{n}{k} = \binom{n-1}{k} + \binom{n-1}{k-1}$对所有$k$成立，且满足$\binom{n-1}{-1} = 0$。所以
$$ \sum_{k=0}^{m} (-1)^k \binom{n}{k} = \sum_{k=0}^{m} (-1)^k \binom{n-1}{k} - \sum_{k=0}^{m} (-1)^{k-1} \binom{n-1}{k-1} . $$
填入$b_k = (-1)^k \binom{n-1}{k}$。和为$\sum_{k=0}^{m} (b_k - b_{k-1}) = b_m - b_{-1} = b_m$，因为各项成对抵消且$b_{-1} = 0$。
:::

::: lean prop:bin-partial-alternating
:::

对于$n = 6$和$m = 2$：$1 - 6 + 15 = 10 = \binom{5}{2}$。对于$m \ge n$，右边是0，这又是@eq:bin-alternating。这类和在第五章会再次出现。在那里，包含与排除的项符号交替，部分和给出上下界。

## 导数

多项式恒等式两边求导后仍然成立。$x^k$的导数是$k x^{k-1}$，所以求导会带下一个因子$k$。

::: proposition prop:bin-moments (加权行和)
对于$n \ge 1$，
$$ \sum_{k=0}^{n} k \binom{n}{k} = n \, 2^{n-1} , $$ {#eq:bin-first-moment}
以及$n \ge 2$，
$$ \sum_{k=0}^{n} k (k-1) \binom{n}{k} = n (n-1) \, 2^{n-2} . $$ {#eq:bin-second-moment}
:::

::: proof
@eq:bin-expansion的导数是$n (1 + x)^{n-1} = \sum_k k \binom{n}{k} x^{k-1}$。将$x = 1$代入@eq:bin-first-moment。再次求导得到$n(n-1)(1 + x)^{n-2} = \sum_k k(k-1) \binom{n}{k} x^{k-2}$，而$x = 1$得出@eq:bin-second-moment。
:::

::: lean prop:bin-moments
:::

计数也能证明@eq:bin-first-moment。两边都计数数对$(S, c)$，其中$S$是$[n]$的子集，$c \in S$是它的主席。按$S$的大小$k$分类，共有$k \binom{n}{k}$个数对；按主席分类，有$n$位主席，每位主席可搭配其他元素的$2^{n-1}$个子集。同样，@eq:bin-second-moment计数的是有主席和秘书的子集。

这两个和告诉我们一行的各项如何分布。用@eq:bin-first-moment除以$2^n$：$[n]$的随机子集，其大小的平均值为$n/2$。展开$(k - n/2)^2 = k(k-1) + k - n k + n^2/4$，并结合@cor:bin-row-sum使用这两个和。由此得到
$$ \sum_{k=0}^{n} \Bigl(k - \frac{n}{2}\Bigr)^2 \binom{n}{k} = n(n-1) 2^{n-2} + n 2^{n-1} - n^2 2^{n-1} + \frac{n^2}{4} 2^n = n \, 2^{n-2} . $$
因此，$(k - n/2)^2$在所有子集上的平均值是$n/4$。典型子集的大小与$n/2$相差约$\sqrt{n}/2$。随着$n$增大，这一行变长，但大部分权重集中在中间附近，宽度约为$\sqrt{n}$。

@fig:binomial-rows说明了这一点。图(b)把每一行平移$n/2$，再按$\sqrt{n}/2$缩放，这两个数正是我们求出的。缩放后，各行几乎重合。共同的极限是钟形曲线$e^{-t^2/2}/\sqrt{2\pi}$，即P1第11章的棣莫弗-拉普拉斯定理。

::: figure fig:binomial-rows {fig=d1-binomial-rows width=0.95}
帕斯卡三角形的行作为曲线，$n = 10, 40, 160$。(a) 点$(k/n, \binom{n}{k}/2^n)$：每行之和为1，峰值在$k/n = 1/2$，且随着$n$增大，曲线变得更低更窄。(b) 同样的行，把$k$移到$t = (k - n/2)/(\sqrt{n}/2)$，高度乘以$\sqrt{n}/2$。三行几乎落在同一条钟形曲线上，用虚线画出。
:::

::: check chk:bin-algebra
1. 计算 $\sum_k \binom{7}{k}$、$\sum_k (-1)^k \binom{7}{k}$ 和 $\sum_k k \binom{7}{k}$。
2. 用两种方法计算$\binom{8}{0} - \binom{8}{1} + \binom{8}{2} - \binom{8}{3}$。
3. $x = 10$在@eq:bin-expansion中对数字$11^n$说了什么？验证$11^4$的数字是第4行，并解释为什么$11^5$的数字不是第5行。
:::
