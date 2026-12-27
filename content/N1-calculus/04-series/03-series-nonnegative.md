---
title: 非负项级数
---

$\sum 1/n^2 = 1 + \tfrac14 + \tfrac19 + \cdots$收敛吗？它的项趋于 0，但调和级数的项也趋于 0。部分和是$s_{10} = 1.5498$、$s_{100} = 1.6350$、$s_{1000} = 1.6439$。它们增长，但每次增加得越来越少，而且似乎一直小于 2。要证明这一点，把每一项与@ex:ser-telescoping的裂项级数的相应项比较。对$k \ge 2$，
$$ \frac{1}{k^2} < \frac{1}{k(k - 1)} = \frac{1}{k - 1} - \frac1k , $$
所以
$$ s_n < 1 + \Bigl(1 - \frac12\Bigr) + \Bigl(\frac12 - \frac13\Bigr) + \dots + \Bigl(\frac1{n-1} - \frac1n\Bigr) = 2 - \frac1n < 2 . $$
部分和递增，且始终小于 2。由@thm:monotone-convergence知它们收敛。欧拉在 1734 年发现这个和是$\pi^2/6 \approx 1.6449$；要知道这个和存在，我们并不需要它的值。

这个论证对每一项都是$a_n \ge 0$的所有级数都适用，本节把它变成判别法。

::: proposition prop:ser-nonneg-bounded (非负级数)
设 $a_n \ge 0$ 对所有 $n$ 成立。则 $\sum a_n$ 收敛当且仅当其部分和有上界。若无上界，则 $\sum a_n = \infty$。
:::

::: proof
由于$s_{n+1} = s_n + a_{n+1} \ge s_n$，部分和递增。由@thm:monotone-convergence，有上界的递增数列收敛。收敛数列有界（@prop:convergent-bounded），这就给出了逆命题。若部分和无界，则对每个$M$，总有某个$s_N$大于$M$，所有满足$n \ge N$的$s_n$也都如此；因此$s_n \to \infty$。
:::

::: lean prop:ser-nonneg-bounded
:::

所以，对非负项级数只有两种情况：和有限，或者和为$\infty$。它的和不会像$1 - 1 + 1 - \cdots$那样来回摆动。

## 比较

::: theorem thm:comparison-test (比较判别法)
设$0 \le a_n \le b_n$对所有$n \ge N$成立。

1. 如果$\sum b_n$收敛，则$\sum a_n$收敛，且$\sum_{n=N}^\infty a_n \le \sum_{n=N}^\infty b_n$。
2. 若$\sum a_n$发散，则$\sum b_n$发散。
:::

::: proof
由@prop:ser-tail可去掉$N$之前的项，并设$N = 1$。部分和满足$a_1 + \dots + a_n \le b_1 + \dots + b_n \le B$，其中$B = \sum b_n$。这是因为$\sum b_n$的部分和递增，每一项都不超过它的极限。所以$\sum a_n$的部分和以$B$为界，由@prop:ser-nonneg-bounded知$\sum a_n$收敛。由@prop:limit-preserves-le知，它的和至多为$B$。第二部分就是把第一部分倒过来读：若$\sum b_n$收敛，则$\sum a_n$也收敛。
:::

用这个判别法时，先估计$a_n$在$n$很大时的大小，再和一个你熟悉的级数比较。几何级数、调和级数和$\sum 1/n^2$是最先试的几个。

::: example ex:ser-comparison (三次比较)
1. $\sum \frac{1}{2^n + n}$收敛，因为 $\frac{1}{2^n + n} \le \frac{1}{2^n}$。
2. $\sum \frac{1}{\sqrt n}$发散，因为$\sqrt n \le n$得到$\frac{1}{\sqrt n} \ge \frac1n$。
3. $\sum \frac{1}{n!}$收敛，因为由$n! = 1 \cdot 2 \cdots n \ge 2^{n-1}$得$\frac{1}{n!} \le \frac{1}{2^{n-1}}$。在最前面加上项$\frac{1}{0!} = 1$，它的和就是@def:euler-number所定义的数$e$。第 16 章会讲到这一点。
:::

::: example ex:ser-comparison-wrong (一个无法决定任何问题的比较)
由$\frac{1}{n^2} \le \frac1n$和$\sum \frac1n$的发散，我们得不到关于$\sum \frac{1}{n^2}$的任何结论。比发散级数小的级数可能收敛，也可能发散。同样，比收敛级数大的级数也可能收敛，也可能发散。不等号的方向必须对。
:::

项的式子常常很复杂，但$n$很大时，它们的行为像一个更简单的数列。此时要找出精确的不等式很麻烦，用极限就能解决问题。

::: proposition prop:ser-limit-comparison (极限比较审敛法)
设$a_n > 0$和$b_n > 0$，设$a_n / b_n \to c$满足$0 < c < \infty$。则$\sum a_n$和$\sum b_n$要么都收敛，要么都发散。
:::

::: proof
在极限的定义中取$\varepsilon = c/2$。存在$N$，使$|a_n/b_n - c| < c/2$，所以对$n \ge N$，有$\tfrac{c}{2} b_n < a_n < \tfrac{3c}{2} b_n$。若$\sum b_n$收敛，则$\sum \tfrac{3c}{2} b_n$也收敛（@prop:ser-linear），再由右不等式和@thm:comparison-test，得$\sum a_n$收敛。若$\sum a_n$收敛，由左不等式同样可知$\sum b_n$收敛。
:::

::: example ex:ser-limit-comparison (主要项起决定作用)
对$a_n = \frac{2n + 1}{n^3 + n}$，取$b_n = \frac{1}{n^2}$。则$\frac{a_n}{b_n} = \frac{2n^3 + n^2}{n^3 + n} \to 2$，由$\sum \frac{1}{n^2}$收敛知$\sum a_n$收敛。对$a_n = \frac{1}{2n - 1}$，取$b_n = \frac1n$；比值趋于$\tfrac12$，所以$1 + \tfrac13 + \tfrac15 + \cdots$和调和级数一样发散。
:::

## 压缩判别法与p级数

证明了@prop:harmonic-diverges的分组方法对每个递减数列都成立。@fig:ser-condensation为$a_k = k^{-3/2}$画出了它。

::: figure fig:ser-condensation {fig=n1-condensation width=1}
$a_k = 1/k^{3/2}$在$[k, k + 1]$上的柱形，以$1, 2, 4, 8$为长度$2^j \le k < 2^{j+1}$分块。每块中第一根柱最高，所以整块都在宽$2^j$、高$a_{2^j}$的虚线矩形内，面积为$2^j a_{2^j}$。
:::

::: proposition prop:ser-condensation (柯西压缩判别法)
设$(a_n)$随$a_n \ge 0$递减。则$\sum_{n=1}^\infty a_n$收敛当且仅当$\sum_{j=0}^\infty 2^j a_{2^j}$收敛。
:::

::: proof
设$s_n$为$\sum a_n$的部分和，并设$t_k = \sum_{j=0}^{k} 2^j a_{2^j}$。下标块$2^j \le n < 2^{j+1}$有$2^j$项，每一项至多为$a_{2^j}$，如图所示。把$j = 0, \dots, k$的块相加，得
$$ s_{2^{k+1} - 1} \le t_k . $$
块$2^{j-1} < n \le 2^j$有$2^{j-1}$项，每一项至少为$a_{2^j}$。将这样的块累加$j = 1, \dots, k$次得到
$$ s_{2^k} \ge a_1 + \sum_{j=1}^{k} 2^{j-1} a_{2^j} \ge \frac12 t_k . $$
若$(t_k)$有界，第一个不等式对$n \le 2^{k+1} - 1$时的$s_n$给出界，从而对所有$n$都有界。若$(s_n)$有界，第二个不等式给出$(t_k)$的界。由@prop:ser-nonneg-bounded，两个级数同时收敛或同时发散。
:::

压缩级数$\sum 2^j a_{2^j}$只取下标为2的幂的项，但每一项计$2^j$次。当$a_n = 1/n$时，它是$\sum 1$，发散：这又是调和级数。当$a_n = 1/n^p$时，它是等比级数。

::: proposition prop:p-series (p级数)
设$p$为一个有理数。级数$\sum_{n=1}^\infty \frac{1}{n^p}$在$p > 1$时收敛，在$p \le 1$时发散。
:::

::: proof
若$p \le 0$，则$1/n^p = n^{-p} \ge 1$，所以各项不趋于0，由@prop:ser-terms-to-zero知级数发散。设$p > 0$。则$n^p$随$n$增大而增大，所以$a_n = 1/n^p$递减，可应用压缩判别法。压缩级数为
$$ \sum_{j=0}^\infty 2^j \frac{1}{(2^j)^p} = \sum_{j=0}^\infty \bigl(2^{1-p}\bigr)^j , $$
一个公比为$r = 2^{1-p}$的几何级数。它在$r < 1$时收敛，即当$1 - p < 0$时收敛。由@prop:ser-condensation可知，$p$级数恰好在$p > 1$时收敛。
:::

这个命题只要求 $p$ 是有理数，是因为实指数的幂 $x^p$ 到第16章才会讲。把 $p$ 换成实数，证明也不变。@fig:ser-p-series-map 展示了最要紧的三种情形。

::: figure fig:ser-p-series-map {fig=n1-p-series-map width=1}
(a) 当$p = \tfrac12, 1, 2$时，$\sum 1/k^p$的部分和到$n = 40$，其中$s_{40} \approx 11.27$、$4.279$和$1.620$。当$p = 2$时，它们趋近于2以下；当$p = 1$和$p = \tfrac12$时，它们无界增长。(b) 指数轴：当$p \le 1$时发散，当$p > 1$时收敛。
:::

边界情形$p = 1$属于发散。因此，$p$级数给出一个尺度：各项大小如$1/n^{1.01}$的级数收敛，而各项大小如$1/n$的级数发散。实际比较时，大多与$p$级数或等比级数比较。

::: pitfall pit:ser-comparison-signs
比较判别法要求各项满足$a_n \ge 0$，或至少从某一项起满足。对正负交替的项，它可能失效。各项$(-1)^n$满足$(-1)^n \le \frac{1}{n^2}$，且$\sum \frac{1}{n^2}$收敛，但$\sum (-1)^n$发散。对于各项正负交替的级数，应改为比较$|a_n|$（@sec:series-absolute）。
:::

::: check chk:ser-nonnegative
1. 通过比较来判断：$\sum \frac{1}{n^2 + 5}$，$\sum \frac{n}{n^2 + 1}$，$\sum \frac{1}{3^n - 2}$。
2. 求$\sum \frac{1}{n^{3/2}}$的压缩级数及其和。
3. 对于哪些有理数$p$，$\sum \frac{n}{n^{p} + 1}$收敛？
:::
