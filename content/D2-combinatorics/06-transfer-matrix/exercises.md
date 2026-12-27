---
title: 练习
---

::: exercise exr:tfm-state-matrices {level=1}
1. 写出由 0 和 1 组成、不含因子 00 的词的转移矩阵，并数出长度为 3 的词的个数。
2. 写出由$a$、$b$和$c$组成、且$a$后面从不紧接$b$的词的转移矩阵，以最后一个字母为状态。用该矩阵数出长度为3的词的个数，再用删去含$ab$的词的方法数一遍。
:::

::: exercise exr:tfm-pay-twenty {level=1 compute=true}
1. 求用面值 1、2、5 的硬币凑成 20 的方法数，参考@eq:tfm-coins，对$j$枚面值 5 的硬币分别计数，其中$j = 0, \dots, 4$。
2. 与最接近$(n + 4)^2/20$的整数比较，方法见@sec:tfm-rational。
:::

::: exercise exr:tfm-domino-two-six {level=1}
1. 兰兰：$2 \times 6$条带的多米诺铺法有多少种？
2. 有多少个恰好有两个竖直多米诺骨牌？
3. 写出这样铺法的状态游走：左边放两个平放的多米诺骨牌，其余的都竖放。
:::

::: exercise exr:tfm-no-three-ones {level=2 lean=true}
设$b_n$为由0和1组成的、长度为$n$且不含三个连续1的单词的个数。

1. 使用状态 0、1 和 2，以及单词末尾的 1 的个数，写出一个转移矩阵。
2. 证明$\sum_n b_n x^n = (1 + x + x^2)/(1 - x - x^2 - x^3)$，并计算$n \le 7$时的$b_n$。
:::

::: exercise exr:tfm-cyclic-words {level=2}
长度为$n$的循环词是词$a_1 \cdots a_n$，其中$a_n$也算作与$a_1$相邻。

1. 证明：对于@fig:tfm-state-graph的矩阵，由 0 和 1 组成、没有两个相邻1的、长度为$n$的循环词的个数为$\operatorname{tr}(A^n)$。
2. 用@thm:tfm-cycle-trace证明这个数是卢卡斯数$L_n = \varphi^n + (-1/\varphi)^n$，其中$L_1 = 1$，$L_2 = 3$。
:::

::: exercise exr:tfm-multiples-of-three {level=2 lean=true}
把由 0 和 1 组成的词读成二进制数，第一个字母是最高位。

1. 构造一个有限自动机，状态 0、1、2 表示目前已读的数除以 3 的余数，它接受 3 的倍数。
2. 证明：它接受的、长度为$n$的词的数量为：当$n$为偶数时为$(2^n + 2)/3$，当$n$为奇数时为$(2^n + 1)/3$。
:::

::: lean exr:tfm-multiples-of-three
:::

::: exercise exr:tfm-short-patterns {level=2}
1. 求 010 和 011 的相关多项式。
2. 求避开这两个模式中每一个的二进制词的生成函数，以及它们的前八项系数。
3. 证明：长度为$n$且避开 011 的词有$F_{n+3} - 1$个。
:::

::: exercise exr:tfm-path-walks {level=2}
设$A$为顶点为1、2和3的路径的邻接矩阵。

1. 用@prop:tfm-cramer-entries计算$\det(I - xA)$，以及$(I - xA)^{-1}$的$(1, 3)$元。
2. 推导从 1 到 3 的长度为$n$的游走数。
:::

::: exercise exr:tfm-kasteleyn-small {level=2 compute=true}
1. 计算@eq:tfm-kasteleyn在$3 \times 4$和$4 \times 4$棋盘上的值。
2. 对同样的棋盘和$6 \times 6$棋盘运行`examples/D2/transfer`的`Domino`，并与@eq:tfm-kasteleyn比较。
:::

::: exercise exr:tfm-converse {level=3}
设$f$是一个周期为$N$、次数为$d$的拟多项式。

1. 证明$\sum_n n^j y^n$是分母为$(1 - y)^{j+1}$的多项式之商。
2. 令$y = x^N$，并推出在$\deg P < N(d + 1)$的条件下$\sum_n f(n) x^n = P(x)/(1 - x^N)^{d+1}$成立。
:::

::: exercise exr:tfm-domino-three-formula {level=3 compute=true}
1. 使用@eq:tfm-domino-3n证明$3 \times 2k$条带的铺砖数目为
$$ t_{2k} = \frac{(3 + \sqrt 3)(2 + \sqrt 3)^k + (3 - \sqrt 3)(2 - \sqrt 3)^k}{6} . $$
2. 推出$t_{2k}$是最接近$(3 + \sqrt 3)(2 + \sqrt 3)^k / 6$的整数，并对$k \le 5$进行验证。
:::

::: exercise exr:tfm-waiting-bounds {level=3}
1. 证明：长度为$k$的二进制模式的@prop:tfm-waiting-time平均等待时间介于$2^k$和$2^{k+1} - 2$之间。
2. 哪些模式能达到每个界？
3. 列出长度为3的八个模式的等待时间，并找出介于两个界之间、但不能达到的偶数。
:::

::: exercise exr:tfm-frobenius {level=3}
设$a$和$b$为正整数，且$\gcd(a, b) = 1$。

1. 每个整数$n$都可以表示为$n = ia + jb$，其中$0 \le i < b$有且仅有一种方式。
2. 推出：$n$能恰好用硬币$a$和$b$支付，当且仅当在上述形式中$j \ge 0$。
3. 证明$ab - a - b$无法支付，且每个更大的整数都可以支付。
:::

::: exercise exr:tfm-penney-replies {level=3 compute=true}
1. 用@cor:tfm-penney求出对长度为3的每个模式$abc$，回应$\bar b a b$的倍数比。
2. 证明：长度为3的模式没有一个能胜过所有其他模式，并且最佳回应的倍数比总是至少为$2 : 1$。
:::

::: exercise exr:tfm-overlaps {level=4 source=guibasodlyzko1981}
Guibas 和 Odlyzko 比较了避开两个等长模式的词的数量。

1. 证明：具有相同相关多项式的两个模式，在各个长度上被避开的词数都相同。
2. 将相关多项式$c_w$在$x = 1/2$处读作一个二进制数。证明若$c_u(1/2) > c_v(1/2)$，则当$n$足够大时，长度为$n$的词中避开$u$的数目多于$v$。
:::

::: exercise exr:tfm-kasteleyn-entropy {level=4 source=kasteleyn1961}
设$T_n$为$2n \times 2n$棋盘的多米诺骨牌铺放方案数。

1. 用@eq:tfm-kasteleyn把$\log T_n$写成双重和，并证明$(\log T_n)/(4n^2)$趋于$\frac{1}{\pi^2} \int_0^{\pi/2} \int_0^{\pi/2} \log(4 \cos^2 s + 4 \cos^2 t) \, ds \, dt$。
2. 使用积分的值$G/\pi$与卡塔兰常数$G$，比较$T_4^{1/64}$与$e^{G/\pi}$。
:::

::: exercise exr:tfm-cospectral {level=4 source=stanley2012}
1. 证明：邻接矩阵具有相同特征多项式的两个图，在每个长度上闭合游走的数量都相同。
2. 证明：星图$K_{1,4}$和带一个孤立顶点的环图$C_4$具有相同的特征多项式，尽管它们不同构。
3. 它们总共的长度为$n$的游走数相同吗？
:::
