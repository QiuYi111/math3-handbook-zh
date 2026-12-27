---
title: 筛法
---

这些和$S(\frac aq)$不可能都很大。现在我们证明，如果满足$a_n \ne 0$的整数$n$避开某些类，那么这些和很大。

## 一个素数

假设没有满足$a_n \ne 0$的$n$能被 3 整除。设$A_1$和$A_2$分别是$a_n$在模 3 余 1 和余 2 两类上的和。则$|S(\frac13)|^2 + |S(\frac23)|^2 = 3(|A_1|^2 + |A_2|^2) - |A_1 + A_2|^2$。这至少为$\frac12 |A_1 + A_2|^2 = \frac12 |S(0)|^2$。一般地，我们有如下结论。

::: lemma lem:anls-classes
设$q$为无平方因子整数。对每个素数$p \mid q$，设$\nu(p)$是一个满足$0 \le \nu(p) < p$的数，使得对至少$\nu(p)$个模$p$的剩余类中的所有$n$，都有$a_n = 0$。则
$$ {\sum_{a \bmod q}}^{\!\!*} \, \Big| S\Big(\frac aq\Big) \Big|^2 \ge h(q) \, |S(0)|^2 , \qquad h(q) = \prod_{p \mid q} \frac{\nu(p)}{p - \nu(p)} . $$ {#eq:anls-classes}
:::

::: proof
我们对每个实数$\beta$，证明$S(\beta + \frac aq)$与$S(\beta)$之间的界。把系数换成$a_n e(n\beta)$后，这是同样的命题。

设$q = p$为素数，设$A_b$为$a_n e(n\beta)$对$n \equiv b \pmod p$的和。对所有模$p$的$a$求和$e(\frac{a(b - c)}p)$，其结果为：当$b = c$时为$p$，否则为 0。所以$\sum_{a \bmod p} |S(\beta + \frac ap)|^2 = p \sum_b |A_b|^2$。在$A_b$中，至多有$p - \nu(p)$个不为 0，由柯西-施瓦茨不等式得$|S(\beta)|^2 = |\sum_b A_b|^2 \le (p - \nu(p)) \sum_b |A_b|^2$。所以对所有$a$的求和至少为$\frac p{p - \nu(p)} |S(\beta)|^2$。再减去$a = 0$对应的项。

设$q = q_1 q_2$且$\gcd(q_1, q_2) = 1$，并假设该命题对$q_1$和$q_2$成立。由中国剩余定理，和$\frac{a_1}{q_1} + \frac{a_2}{q_2}$模 1 遍历分数$\frac aq$（满足$\gcd(a, q) = 1$），每个恰好出现一次。我们先对$q_2$在点$\beta + \frac{a_1}{q_1}$处用该命题，再对$q_1$在$\beta$处用该命题。结果是$h(q_1) h(q_2) |S(\beta)|^2$。因此该命题对所有无平方因子的$q$成立。对$q = 1$，此时是等号。
:::

## 定理

::: theorem thm:anls-sieve (大筛法作为一种筛法)
设$\mathcal Z$为区间$(M, M + N]$内的一组$Z$个整数，设$Q \ge 1$为一个整数。对每个素数$p \le Q$，设$\nu(p)$为一个整数，满足$0 \le \nu(p) < p$，使得$\mathcal Z$在模$p$意义下至少遗漏$\nu(p)$个剩余类。则
$$ Z \le \frac{N + Q^2}L , \qquad L = \sum_{q \le Q} \mu(q)^2 \prod_{p \mid q} \frac{\nu(p)}{p - \nu(p)} . $$ {#eq:anls-sieve}
:::

::: proof
当$a_n = 1$时，取$n \in \mathcal Z$；否则取$a_n = 0$。则有$S(0) = Z = \sum |a_n|^2$。对平方自由数$q \le Q$求和@eq:anls-classes，并使用@cor:anls-farey：
$$ Z^2 L \le \sum_{q \le Q} {\sum_{a \bmod q}}^{\!\!*} \, \Big| S\Big(\frac aq\Big) \Big|^2 \le (N + Q^2) Z . $$
将$Z > 0$除以$ZL$。项$q = 1$表明$L \ge 1$。
:::

只有缺失类别的数量是关键。较大的$Q$会使$L$和$Q^2$都变大。最佳的$Q$在只有一个类别缺失时远低于$\sqrt N$，而在一半类别缺失时接近$\sqrt N$。@fig:anls-sieve展示了一个小例子。我们从105个整数中移除模3、模5和模7余0的类别，剩下48个。使用$Q = 7$得到$L = 1 + \frac12 + \frac14 + \frac16 = \frac{23}{12}$，上界为$154 \cdot \frac{12}{23} = 80.3$。

::: figure fig:anls-sieve {fig=t3-anls-sieve width=0.9}
从1到105的整数，每行15个排列。带标记的格子被移除：3的倍数画一条线，5的倍数画一个叉，7的倍数画一个圈。剩下的填满的格子有48个。
:::

::: example ex:anls-squares (一半的剩余类)
假设$\mathcal Z$在每个奇素数$p \le \sqrt N$模下至少遗漏$\frac{p - 1}2$个剩余类。平方数具有这一性质。这里$\frac{\nu(p)}{p - \nu(p)} = \frac{p - 1}{p + 1}$对于大的$p$接近1，因此$L$大约和$Q$一样大。详细来说，令$f(q)$为$\frac{p - 1}{p + 1}$在$p \mid q$上的乘积，若$q$是奇数且无平方因子，否则取$f(q) = 0$。则$f = 1 * g$，其中$g$是乘性函数。对于奇数$p$，它满足$g(p) = -\frac2{p + 1}$、$g(p^2) = -\frac{p - 1}{p + 1}$，之后全为零。还满足$g(2) = -1$和$g(2^k) = 0$，对所有$k \ge 2$成立。因此$\sum \frac{|g(n)|}n$收敛，且@thm:ands-mean-value给出$L \sim cQ$，其中$c = \frac12 \prod_{p > 2} \big(1 - \frac1p\big) \big(1 + \frac{p - 1}{p(p + 1)}\big) = 0.307\dots$。取$Q = \lfloor \sqrt N \rfloor$时，定理给出$Z = O(\sqrt N)$。平方数表明$\sqrt N$的阶是正确的。对于不超过$10^4$的平方数，最佳的$Q$是113，上界为627.6。真实数值是100。
:::

## 区间内的素数

设 $x \ge 0$ 和 $y > 0$。$(x, x + y]$ 中最多有多少个素数？当 $x$ 远大于 $y$ 时，素数定理无法回答这个问题。一个素数 $p' > Q$ 对每个 $p \le Q$ 都不属于同余类 0，因此 $\nu(p) = 1$。
$$ L = \sum_{q \le Q} \frac{\mu(q)^2}{\varphi(q)} . $$
我们用 $\pi(x; q, a)$ 表示具有 $p \equiv a \pmod q$ 的素数个数 $p \le x$。

::: theorem thm:anls-brun-titchmarsh (布伦-蒂奇马什不等式)
存在一个绝对常数$C$，使得对所有满足$\gcd(a, q) = 1$的整数$q \ge 1$和$a$，所有实数$x \ge 0$及所有$y \ge 3q$
$$ \pi(x + y; q, a) - \pi(x; q, a) \le \frac{2y}{\varphi(q) \log(y/q)} \Big(1 + C \, \frac{\log\log(y/q)}{\log(y/q)}\Big) . $$ {#eq:anls-brun-titchmarsh}
对所有$y > q$，左边是$O\big(\frac y{\varphi(q) \log(y/q)}\big)$，其中常数是绝对常数。
:::

这是**Brun-Titchmarsh（布伦-蒂奇马什）不等式**。括号内的因子对$\frac yq \to \infty$为$1 + o(1)$，关于$x$、$a$、$q$一致成立。

::: proof
令$w = \frac yq$。区间$(x, x + y]$中满足$n \equiv a \pmod q$的整数是$n = a + qm$，对应$m$落在至多含$w + 1$个整数的区间中。设$Q \ge 2$为一个整数，设$\mathcal Z$是那些使$a + qm$为大于$Q$的素数的$m$的集合。若$p \le Q$是满足$p \nmid q$的素数，则$\mathcal Z$遗漏余数$m$所在的剩余类，其中$a + qm \equiv 0 \pmod p$。对这些$p$取$\nu(p) = 1$，对$p \mid q$取$\nu(p) = 0$。不超过$Q$的素数至多有$Q$个，因此由@thm:anls-sieve可得
$$ \pi(x + y; q, a) - \pi(x; q, a) \le \frac{w + 1 + Q^2}{L_q} + Q , \qquad L_q = \sum_{\substack{k \le Q \\ \gcd(k, q) = 1}} \frac{\mu(k)^2}{\varphi(k)} . $$ {#eq:anls-bt-raw}

*和$L_1$。* 我们有$\frac1{p - 1} = \frac1p + \frac1{p^2} + \cdots$。因此对无平方因子的$k$，数$\frac1{\varphi(k)}$是所有与$k$具有相同素因子的$n$的$\frac1n$之和。每个$n \le Q$属于一个$k \le Q$，因此$L_1 \ge \sum_{n \le Q} \frac1n \ge \log Q$。

*和$L_q$。* 把每个无平方因子的$k \le Q$写成$k = dm$，其中$d = \gcd(k, q)$。则$\gcd(m, q) = 1$且$m \le Q$，所以
$$ L_1 \le \sum_{d \mid q} \frac{\mu(d)^2}{\varphi(d)} \, L_q = \prod_{p \mid q} \Big(1 + \frac1{p - 1}\Big) L_q = \frac q{\varphi(q)} L_q . $$
因此 $L_q \ge \frac{\varphi(q)}q \log Q$。

*$Q$的选取。* 对绝对值超过某绝对界的$w$，令$Q = \lfloor \sqrt{w/\log w} \rfloor \ge 2$。则$Q^2 \le \frac w{\log w}$且$\log Q = \frac12 \log w + O(\log\log w)$。@eq:anls-bt-raw的第一项至多为
$$ \frac q{\varphi(q)} \cdot \frac{w + 1 + w/\log w}{\log Q} = \frac q{\varphi(q)} \cdot \frac{2w}{\log w} \Big(1 + O\Big(\frac{\log\log w}{\log w}\Big)\Big) , $$
且$Q \le \sqrt w$并入误差项。由$qw = y$，这就是所要的结论。对处于有界范围内的$w$，左边至多为$w + 1 \le 2w$。对$3 \le w$，当$C$充分大时结论成立，因为$\varphi(q) \le q$且$\log\log w \ge \log\log 3 > 0$。对$1 < w \le 3$，我们有$\frac y{\varphi(q) \log w} \ge \frac w{\log 3}$，这给出最后的结论。
:::

蒙哥马利与沃恩去掉了误差项：对所有$y > q$[@montgomeryvaughan1973]，左边小于$\frac{2y}{\varphi(q) \log(y/q)}$。我们引用这一结果，但不使用它。该定理甚至对$q = y^{0.9}$也成立，而前几章对模一个剩余类中的素数没有任何结论。

表中取$q = 1$。第二列是$\frac{y + Q^2}L$在$Q$上的最小值，它对所有$x \ge Q$给出了区间$(x, x + y]$中素数个数的上界。最后一列是对$10^6 \le x \le 1.1 \cdot 10^6$的真实的最大素数个数。

| $y$ | 筛法界限 | 与 $Q$ | $2y/\log y$ | 靠近 $10^6$ 的最大素数个数 |
| --- | --- | --- | --- | --- |
| $10^2$ | 41.8 | 6 | 43.4 | 15 |
| $10^3$ | 295.8 | 15 | 289.5 | 92 |
| $10^4$ | 2281.5 | 35 | 2171.5 | 753 |
| $10^5$ | 18474.5 | 87 | 17371.8 | 7252 |

在区间$(10^6, 10^6 + 1000]$内有75个质数。这个上界是前者的4倍。其中一个因子2来自$x$的大小，因为$\log 10^6 = 2 \log 1000$。另一个来自筛法造成的损失。@fig:anls-brun-titchmarsh给出了长度不超过2000的全部情形。

::: figure fig:anls-brun-titchmarsh {fig=t3-anls-brun-titchmarsh width=0.85}
长度为$y$的区间内的素数。实线：$2y/\log y$。虚线：当$10^6 \le x \le 1.1 \cdot 10^6$时，$(x, x + y]$内素数个数的最大值。点线：不超过$y$的素数个数，即$x = 0$的情形。
:::

## 孪生素数

::: corollary cor:anls-twin (布鲁恩孪生素数上界)
在$p \le x$满足$p + 2$为素数的素数个数为$O\big(\frac x{\log^2 x}\big)$，其中$x \ge 2$，且大O中的常数是绝对常数。
:::

::: proof
我们可以假设$x \ge 16$。令$Q = \lfloor \sqrt x \rfloor$。如果$n > Q$和$n + 2$都是素数，那么$n$在每个素数$p \le Q$的模下都不取余数0和$-2$。因此，当$p > 2$时，$\nu(2) = 1$，且$\nu(p) = 2$。$p > 2$在$L$中的因式为
$$ \frac2{p - 2} \ge \frac{2p - 1}{(p - 1)^2} = \Big(1 - \frac1p\Big)^{-2} - 1 = \sum_{k \ge 1} \frac{\tau(p^k)}{p^k} , $$
因为$2(p - 1)^2 - (2p - 1)(p - 2) = p \ge 0$。与上一个证明相同，我们对具有相同质因数的所有$n$求和，得到对所有奇数$n \le Q$的求和$L \ge \sum \frac{\tau(n)}n$。偶数$n$不改变阶：令$n = 2^j m$，我们有
$$ \sum_{n \le Q} \frac{\tau(n)}n \le \sum_{j \ge 0} \frac{j + 1}{2^j} \sum_{\substack{m \le Q \\ m \text{ odd}}} \frac{\tau(m)}m \le 4L . $$
左边是$\sum_{ab \le Q} \frac1{ab} \ge \big(\sum_{a \le \sqrt Q} \frac1a\big)^2 \ge \frac14 \log^2 Q$。所以$L \ge \frac1{16} \log^2 Q$。因为$x \ge 16$，我们有$Q \ge \frac12 \sqrt x \ge x^{1/4}$和$L \ge \frac1{256} \log^2 x$。由@thm:anls-sieve，孪生素数的个数至多为$\sqrt x + \frac{2x}L = O\big(\frac x{\log^2 x}\big)$。
:::

由分部求和，$\frac1p$在所有满足$p + 2$为素数的$p$上的和收敛。我们不知道是否有无穷多对孪生素数。

::: check chk:anls-sieve
1. 长度为$N$的区间内的整数集合在模2、模3和模5时各遗漏一个剩余类。对于$Q = 6$，@thm:anls-sieve给出什么？
2. 在@thm:anls-brun-titchmarsh的证明中，为什么$p \mid q$时$\nu(p) = 0$？
:::
