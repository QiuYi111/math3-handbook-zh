---
title: 定律及其使用方法
---

第三章用一个$a$的幂计算了$\left(\frac{a}{p}\right)$。这约需$2 \log_2 p$次模$p$的乘法，却不能告诉我们规律：对于哪些质数$p$，3是平方？@fig:qres-pattern按行看没有明显规律。本节的定律给出了这个规律。

::: theorem thm:rcp-reciprocity (二次互反律)
设$p$和$q$是不同的奇质数。则
$$
\left(\frac{p}{q}\right) \left(\frac{q}{p}\right) = (-1)^{\frac{p-1}{2} \cdot \frac{q-1}{2}}.
$$
所以当$p \equiv 1$或$q \equiv 1 \pmod 4$时，$\left(\frac{q}{p}\right) = \left(\frac{p}{q}\right)$；当$p \equiv q \equiv 3 \pmod 4$时，$\left(\frac{q}{p}\right) = -\left(\frac{p}{q}\right)$。
:::

这个结论就是**二次互反律**。指数$\frac{p-1}{2} \cdot \frac{q-1}{2}$为奇数，当且仅当两个因子都是奇数，即当$p \equiv q \equiv 3 \pmod 4$。这给出了第二种形式。@sec:rcp-lattice和@sec:rcp-gauss-proof用两种方法证明该定律。这里我们使用它。@fig:rcp-table显示了小于50的质数对应的符号$\left(\frac{p}{q}\right)$：表格关于对角线对称，只是在$\equiv 3 \pmod 4$的质数对处符号相反。

::: figure fig:rcp-table {fig=t1-rcp-table width=0.75}
小于50的奇质数$p$（行）和$q$（列）的符号$\left(\frac{p}{q}\right)$：暗格表示$+1$，浅格表示$-1$。沿对角线镜像后，表格数值不变，只是$p \equiv q \equiv 3 \pmod 4$的格子（用轮廓标出）中数值改变。
:::

简写形式常常很有用。对于奇质数$q$，令$q^* = (-1)^{(q-1)/2} q$，当$q \equiv 1 \pmod 4$时$q^* = q$，当$q \equiv 3 \pmod 4$时$q^* = -q$。于是两种情况下都有$q^* \equiv 1 \pmod 4$，并且
$$
\left(\frac{q^*}{p}\right) = \left(\frac{-1}{p}\right)^{\frac{q-1}{2}} \left(\frac{q}{p}\right) = (-1)^{\frac{p-1}{2} \cdot \frac{q-1}{2}} \left(\frac{q}{p}\right) = \left(\frac{p}{q}\right).
$$

## 用二次互反律计算

计算$\left(\frac{a}{p}\right)$时，将$a$对$p$取模，因式分解，并使用@prop:qres-multiplicative。因子$-1$和$2$由@thm:qres-supplements给出。对每个奇质因子$q$，该定律把$\left(\frac{q}{p}\right)$换成$\pm\left(\frac{p}{q}\right)$，且$p$可以对较小的$q$取模。如此重复，直到数变小。

::: example ex:rcp-219
219是模质数383的平方吗？这里$219 = 3 \cdot 73$。由于$383 \equiv 3 \pmod 4$和$3 \equiv 3 \pmod 4$，二次互反律给出
$$
\left(\frac{3}{383}\right) = -\left(\frac{383}{3}\right) = -\left(\frac{2}{3}\right) = 1.
$$
因为$73 \equiv 1 \pmod 4$，且$383 = 5 \cdot 73 + 18$，
$$
\left(\frac{73}{383}\right) = \left(\frac{383}{73}\right) = \left(\frac{18}{73}\right) = \left(\frac{2}{73}\right)\left(\frac{3}{73}\right)^2 = 1,
$$
因为$73 \equiv 1 \pmod 8$。所以$\left(\frac{219}{383}\right) = 1$，219 是模 383 的平方数。该定律并未说明哪个数是它的平方根；Tonelli-Shanks 算法可以找到一个。
:::

该方法需要$a$的因子。@sec:rcp-jacobi用雅可比符号免去了这一需要。

## 哪些素数满足 a 是模它们的平方？

该定律将关于$p$模多个数的问题，转化为关于$p$模一个数的问题。

::: proposition prop:rcp-three-five (当 3 和 5 是平方时)
设$p$为一个质数。

1. 对于$p > 3$，$\left(\frac{3}{p}\right) = 1$当且仅当$p \equiv \pm 1 \pmod{12}$。
2. 对于$p \neq 2, 5$，$\left(\frac{5}{p}\right) = 1$当且仅当$p \equiv \pm 1 \pmod 5$。
:::

::: proof
1. 由于$3^* = -3$，$\left(\frac{-3}{p}\right) = \left(\frac{p}{3}\right)$，当且仅当$p \equiv 1 \pmod 3$时它等于1。然后$\left(\frac{3}{p}\right) = \left(\frac{-1}{p}\right)\left(\frac{p}{3}\right)$。当$p \equiv 1 \pmod 4$和$p \equiv 1 \pmod 3$，或者$p \equiv 3 \pmod 4$和$p \equiv 2 \pmod 3$时，它等于1。由中国剩余定理，这些情况分别是$p \equiv 1$和$p \equiv 11 \pmod{12}$。
2. 由于 $5 \equiv 1 \pmod 4$，$\left(\frac{5}{p}\right) = \left(\frac{p}{5}\right)$。模 5 的平方数是 1 和 4。
:::

同样的论证适用于每一个$a$。将$a$写成$\pm 2^e q_1 \cdots q_r$，其中$q_i$为奇素数。因子$\left(\frac{\pm 1}{p}\right)$取决于$p$模4的余数，因子$\left(\frac{2}{p}\right)$取决于$p$模8的余数，而$\left(\frac{q_i}{p}\right) = \left(\frac{-1}{p}\right)^{(q_i-1)/2} \left(\frac{p}{q_i}\right)$取决于$p$模$4 q_i$的余数。因此$\left(\frac{a}{p}\right)$仅取决于$p$模$4|a|$的余数。欧拉正是以这种形式发现了这一规律，他依据的是能整除$x^2 - a$的素数表。

## 历史

欧拉在1740年代从表格中发现这一规律，并于1783年在一篇论文中提出。勒让德于1785年提出该规律，并在其1798年的《试论》中使用了自己的符号[@legendre1798]。他的证明依赖于关于等差数列中素数的一些事实，而这些事实他未能证明。高斯在学生时代独立发现了这一规律。他于1796年4月8日，年仅十八岁时证明了它，并将其发表在1801年的《算术研究》中[@gauss1801]，书中称其为基本定理。他在同一本书中给出了第二个证明，并在后来的几年里又给出了六个证明。

@fig:rcp-history展示了其中一些证明。艾森斯坦1844年的证明@eisenstein1844是用@sec:rcp-lattice中的格点的证明。在@sec:rcp-gauss-proof中的高斯和证明，遵循了高斯第四个和第六个证明的思想。莱默迈尔2000年的书列出了196个已发表的证明@lemmermeyer2000，到2015年他的清单已超过300个。其中许多证明仅略有不同，但该定律始终吸引着新的思路。它向更高次幂及数域的推广，引出了二十世纪的类域论。

::: figure fig:rcp-history {fig=t1-rcp-history width=0.95}
二次互反律的时间线，从欧拉的陈述到莱默迈尔对证明数量的统计。
:::

::: check chk:rcp-statement
1. 用此法则计算 $\left(\frac{13}{17}\right)$、$\left(\frac{7}{19}\right)$ 和 $\left(\frac{-46}{17}\right)$。
2. 30 是模素数 71 的平方数吗？
3. 对于哪些素数$p$，$-3$是模$p$的平方？答案写成$p$的一个剩余类。
:::
