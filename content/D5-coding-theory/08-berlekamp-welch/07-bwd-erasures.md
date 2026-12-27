---
title: 擦除与唯一解码的极限
---

有时接收端知道某个字母是坏的，例如内部解码器报告失败时。如果这样的擦除，它付出的代价只有错误的一半。

::: proposition prop:bwd-erasures (错误与擦除)
发送$\operatorname{RS}_q[n, k]$的一个码字，擦除$s$个字母，其余字母中有$e$个出错。若$2e + s \le n - k$，则对剩下的$n - s$个字母及其对应点应用@alg:bwd-welch，可恢复消息。
:::

::: proof
去掉被擦除的位置后，发送的字是$\operatorname{RS}_q[n - s, k]$在剩余点上的码字。我们有$n - s \ge k + 2e \ge k$，所以这是一个里德-所罗门码。这$n - s$个字母中有$e \le (n - s - k)/2$个错误，@thm:bwd-welch适用。
:::

::: lean prop:bwd-erasures
:::

::: algorithm alg:bwd-erasures (错误与擦除)
1. 输入：点，$k$，码字$y$以及被擦除位置的集合
2. 从点和$y$中删除被擦除的位置；若剩余字母少于$k$个，则报告失败
3. 对其余部分运行@alg:bwd-welch，并计算它所返回的多项式的$n$个值
:::

::: lean alg:bwd-erasures
:::

这与任何码的计数一致（@prop:chan-erasures）。对于$s = n - k$，不允许出现错误，算法通过$k$个字母进行插值（@fig:bwd-erasures）。

::: figure fig:bwd-erasures {fig=d5-bwd-erasures width=0.7}
$n - k = 16$的里德-所罗门码能纠正的$s$个擦除和$e$个错误的组合。它们分布在直线$2e + s = 16$上及其下方。
:::

较短的码一般不一定是循环码。为了保留带校验值的解码器，可以使用GRS码的校验值（第8.3节），或者将$S$乘以擦除位置的多项式（@exr:bwd-erasure-locator）。

## BCH码

$\mathbb{F}_q$上的BCH码的零点位于扩域中，其校验值也位于扩域中。

::: proposition prop:bwd-bch-decode (BCH码的解码) {lean="none: rests on thm:bwd-pgz, thm:bwd-sugiyama and thm:bwd-massey"}
设$C$是$\mathbb{F}_q$上长度为$n$的BCH码，设计距离为$\delta \ge 3$，起始指数为$b = 1$；设$\alpha$是其定义中阶为$n$的元素，且设$t = \lfloor (\delta - 1)/2 \rfloor$。若$y = c + e$，其中$c \in C$、$\operatorname{wt}(e) \le t$，则第8.4至8.6节的解码器可由$S_j = y(\alpha^j)$、$1 \le j \le 2t$求得$e$。
:::

::: proof
设$F$是包含$\alpha$的扩域。由于$2t \le \delta - 1$，数$1, \dots, 2t$都属于定义集。因此$c(\alpha^j) = 0$，且$S_j = e(\alpha^j) = \sum_l Y_l X_l^j$，其中$X_l = \alpha^{i_l} \in F$互不相同，$Y_l \in \mathbb{F}_q$非零。第8.3至8.6节只在用此公式时用到该码，其中域取为$F$。因此它们给出$\Lambda$，福尼公式给出具体值。
:::

对于$q = 2$，所有误差值都是1，所以只需知道$\Lambda$的零点，不需要求值多项式。另外，$S_{2j} = S_j^2$（@prop:ffc-conjugate-spectrum），所以只需计算奇数下标的校验值。

::: example ex:bwd-bch (三个出错的比特)
二元BCH码$[15, 5, 7]$是@ex:rsb-fifteen的码，其$t = 3$。设$\alpha^4 = \alpha + 1$，并设第2、5和11位出错。校验值$S_1, \dots, S_6$为$\alpha^6, \alpha^{12}, \alpha^8, \alpha^9, \alpha^{10}, \alpha$。这里$S_6 = S_3^2 = \alpha^{16} = \alpha$。Berlekamp-Massey算法求出$L = 3$，并得到
$$ \Lambda = 1 + \alpha^6 x + \alpha^2 x^2 + \alpha^3 x^3 = (1 + \alpha^2 x)(1 + \alpha^5 x)(1 + \alpha^{11} x) . $$
:::

错误超过$t$个时，解码器仍可能输出字母。程序会检查这些字母是否在$\mathbb{F}_q$中，以及新码字是否在所有$\alpha^1, \dots, \alpha^{\delta - 1}$处都为0。否则就报告失败。对于@ex:bwd-bch中4个错误的1365种模式，它525次返回错误的码字，840次报告失败。

## 超出距离的一半

错误多于$(n - k)/2$个时，两个码字可能同样接近$y$。第13章返回半径更大的范围内所有码字的短列表，并从第8.2节的方程出发。另一种方式利用每个字母的可靠性。Forney的广义最小距离解码[@forney1966gmd]擦除最不可靠的字母并解码，然后增加擦除数并重复。

本章没有介绍运算次数少于约$t^2$的解码器，这类解码器使用多项式的快速乘法。本章也没有介绍电路。

::: check chk:bwd-erasures
1. 如果擦除10个字母，$\operatorname{RS}_{256}[255, 223]$能纠正多少个错误？
2. 一个二元BCH码有$\delta = 6$。解码器能纠正多少个错误，使用多少个校验值？
3. @prop:bwd-erasures的证明在哪里分别用到了$e$和$s$？
:::
