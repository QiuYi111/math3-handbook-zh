---
title: 能折叠的和
---

老式望远镜由能相互套入的管子组成。把它推在一起，一个长望远镜就变成一个短望远镜。有些和也是这样：几乎所有的项都相互抵消，只剩下一个短表达式。

## 差相互抵消

看这个和，把它各项写成差：
$$ (2^2 - 1^2) + (3^2 - 2^2) + (4^2 - 3^2) + (5^2 - 4^2). $$
第一个括号里的$+2^2$和第二个括号里的$-2^2$相互抵消，$+3^2$和$-3^2$相互抵消，$+4^2$和$-4^2$相互抵消。只剩下$5^2 - 1^2 = 24$。检查：括号里是$3 + 5 + 7 + 9 = 24$。

::: definition def:sig-telescoping (折叠和)
**折叠和**是如下形式的和：
$$ \sum_{k=1}^{n} \left(b_{k+1} - b_k\right), $$
其中每一项都是某一个数列$(b_k)$中相邻两项的差。
:::

::: theorem thm:sig-telescope (折叠和会折叠起来)
对每个数列$(b_k)$和每个整数$n \ge 1$，
$$ \sum_{k=1}^{n} \left(b_{k+1} - b_k\right) = b_{n+1} - b_1. $$
:::

::: proof
由@prop:sig-add，和是$\sum_{k=1}^{n} b_{k+1} - \sum_{k=1}^{n} b_k$。把第一个和的下标平移@prop:sig-shift，得到$\sum_{k=2}^{n+1} b_k$。现在，由@prop:sig-split，把第一个和的最后一项和第二个和的第一项单独拿出来：
$$ \sum_{k=2}^{n+1} b_k - \sum_{k=1}^{n} b_k = \left(\sum_{k=2}^{n} b_k + b_{n+1}\right) - \left(b_1 + \sum_{k=2}^{n} b_k\right) = b_{n+1} - b_1. $$
当$n = 1$时，中间的两个和是空的，都等于0，结果就是项$b_2 - b_1$本身。
:::

@fig:sig-telescope把这条定理画成数轴上的跳跃。项$b_{k+1} - b_k$是从$b_k$跳到$b_{k+1}$。有些跳跃向右，有些向左。所有跳跃合在一起，把我们从起点$b_1$带到终点$b_{n+1}$，所以它们的和是$b_{n+1} - b_1$。

::: figure fig:sig-telescope {fig=s20-sig-telescope width=0.75}
数轴上的数$b_1 = 2$、$b_2 = 5$、$b_3 = 4$、$b_4 = 8$、$b_5 = 7$，以及它们之间的跳跃$b_{k+1} - b_k$：$3, -1, 4, -1$。这些跳跃加起来是5，也就是从起点$b_1 = 2$到终点$b_5 = 7$的距离。
:::

## 求差值

要用这条定理，就得把项$a_k$看成差$b_{k+1} - b_k$。通常用一步代数就能看出来。

::: example ex:sig-unit-fractions (能折叠的分数)
计算 $\sum_{k=1}^{n} \frac{1}{k(k + 1)}$。对每一个 $k \ge 1$，
$$ \frac1k - \frac{1}{k + 1} = \frac{(k + 1) - k}{k(k + 1)} = \frac{1}{k(k + 1)}. $$
所以这一项是$b_k - b_{k+1}$加$b_k = \frac1k$。它是@thm:sig-telescope中形式的相反数，所以
$$ \sum_{k=1}^{n} \frac{1}{k(k + 1)} = -\left(b_{n+1} - b_1\right) = 1 - \frac{1}{n + 1} = \frac{n}{n + 1}. $$
对于$n = 4$：$\frac12 + \frac16 + \frac{1}{12} + \frac{1}{20} = \frac{30 + 10 + 5 + 3}{60} = \frac{48}{60} = \frac45$。
:::

@fig:sig-unit画出了长度为1的线段上的各部分$\frac12, \frac16, \frac{1}{12}, \dots$。前$n$部分铺满线段直到$1 - \frac{1}{n + 1}$，末尾留下的空隙是$\frac{1}{n + 1}$。随着$n$增大，空隙越来越小。第10章会问：当$n$一直延续下去时，这个和会怎样。

::: figure fig:sig-unit {fig=s20-sig-unit width=0.8}
从0到1的一条线段。各段$\frac{1}{1 \cdot 2}, \frac{1}{2 \cdot 3}, \frac{1}{3 \cdot 4}, \dots$一个接一个地摆放。放5段后，末端在$\frac56$，到1还差$\frac16$。
:::

::: example ex:sig-again-gauss (高斯第四次)
对每一个$k$，都有$(k + 1)^2 - k^2 = 2k + 1$。因此由@thm:sig-telescope与$b_k = k^2$，
$$ \sum_{k=1}^{n} (2k + 1) = (n + 1)^2 - 1 = n^2 + 2n. $$
根据规则，左边是$2\sum_{k=1}^{n} k + n$。所以$2\sum_{k=1}^{n} k = n^2 + n$，于是又有$\sum_{k=1}^{n} k = \frac{n(n + 1)}{2}$。第九章用同样的思路和$(k + 1)^3 - k^3$来求平方和。
:::

::: example ex:sig-powers-fold (用折叠求幂的和)
设$r \ne 1$。那么$r^{k+1} - r^k = r^k(r - 1)$。由@thm:sig-telescope，取$b_k = r^k$并按从0开始的下标，
$$ (r - 1)\sum_{k=0}^{n-1} r^k = \sum_{k=0}^{n-1} \left(r^{k+1} - r^k\right) = r^n - 1. $$
除以$r - 1$，就再一次得到@prop:cmpd-sum。第S18卷中“乘以$r$再相减”的证明，是同样的抵消。
:::

::: pitfall pit:sig-gap-two (看两端)
兰兰计算$\sum_{k=1}^{n} \left(\frac1k - \frac{1}{k + 2}\right)$，写下$1 - \frac{1}{n + 2}$。但隔两个位置的项会相互抵消。写出来看看：$\left(1 - \frac13\right) + \left(\frac12 - \frac14\right) + \left(\frac13 - \frac15\right) + \dots$。开头剩两项，$1 + \frac12$；结尾剩两项，$-\frac{1}{n + 1} - \frac{1}{n + 2}$。抵消之前，先写出前三项和后三项。
:::

## 和抵消差

每个和都是裂项相消的和。设$S_n = \sum_{k=1}^{n} a_k$为数列各项的和，且$S_0 = 0$。在第三章中我们看到$a_k = S_k - S_{k-1}$。所以，项$a_k$是两个相邻部分和的差，而@thm:sig-telescope会还原出$S_n - S_0 = S_n$。

这很有用。如果我们能猜出一个求和公式$F(n)$，就可以用相邻两项的差来检验它。

::: proposition prop:sig-guess (检验一个求和公式)
设 $F(0) = 0$，且对每一个 $k \ge 1$，有 $F(k) - F(k - 1) = a_k$。则对每一个 $n \ge 1$，有 $\sum_{k=1}^{n} a_k = F(n)$。
:::

::: proof
由定理@thm:sig-telescope，取$b_k = F(k - 1)$，
$$ \sum_{k=1}^{n} a_k = \sum_{k=1}^{n} \left(F(k) - F(k - 1)\right) = F(n) - F(0) = F(n). $$
:::

::: example ex:sig-test-guess (检验一个猜测)
本猜测$\sum_{k=1}^{n} (3k^2 - 3k + 1) = n^3$。设$F(n) = n^3$。则$F(0) = 0$，且
$$ F(k) - F(k - 1) = k^3 - (k^3 - 3k^2 + 3k - 1) = 3k^2 - 3k + 1. $$
所以这个猜想对每一个$n$都成立。对于$n = 3$：$1 + 7 + 19 = 27$。
:::

第一章中，我们计算了数列的差分序列。这里，我们把一个数列相加，得到其和。这两个操作互为逆运算，就像减法可以抵消加法一样：对和求差分会恢复原始项，对差分求和会恢复起始到结束的变化量。

::: check chk:sig-telescoping
1. 计算 $\sum_{k=1}^{20} \left(\sqrt{k + 1} - \sqrt{k}\right)$。
2. 计算 $\sum_{k=1}^{9} \frac{1}{k(k + 1)}$。
3. 将$\frac{1}{(k + 1)(k + 2)}$写成两个分数的差，并计算$\sum_{k=1}^{n} \frac{1}{(k + 1)(k + 2)}$。
4. 使用@prop:sig-guess证明$\sum_{k=1}^{n} 2k = n^2 + n$。
:::
