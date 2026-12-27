---
title: 沃恩恒等式
---

因子$\Lambda(n)$不光滑，所以不能比较相邻项。但$\Lambda(n) = \sum_{d \mid n} \mu(d) \log \frac nd$（@ex:arf-mangoldt-inversion）。对于小除数$d$，数$m = \frac nd$填满一个长区间，对$m$的求和是等比级数。当$d$接近$N$时，只有少数几个$m$，这个方法失效。沃恩恒等式把大$d$的部分换成另一种结构的和。

## 恒等式

对于一个算术函数$f$和一个数$U \ge 1$，当$n \le U$时定义为$f_{\le U}(n) = f(n)$，否则为$n > U$，并令$f_{> U} = f - f_{\le U}$。

::: theorem thm:anex-vaughan (兰兰恒等式)
设 $U, V \ge 1$。对每一个整数 $n \ge 1$
$$ \Lambda(n) = \Lambda_{\le U}(n) + \sum_{\substack{d \mid n \\ d \le V}} \mu(d) \log \frac nd - \sum_{\substack{md \mid n \\ m \le U, \ d \le V}} \Lambda(m) \mu(d) + \sum_{\substack{mk = n \\ m > U, \ k > V}} \Lambda(m) \sum_{\substack{d \mid k \\ d > V}} \mu(d) . $$ {#eq:anex-vaughan}
:::

::: proof
卷积满足交换律和结合律（@prop:arf-convolution-rules）。又$\mu * \mathbf 1 = \delta$，即$\delta(1) = 1$且对$n > 1$时的$\delta(n) = 0$。由于$\log = \mathbf 1 * \Lambda_{\le U} + \mathbf 1 * \Lambda_{> U}$，函数$\mu_{\le V} * \log$等于$\mu_{\le V} * \mathbf 1 * \Lambda_{\le U} + \mu_{\le V} * \mathbf 1 * \Lambda_{> U}$。这里$\mu_{\le V} * \mathbf 1 = \delta - \mu_{> V} * \mathbf 1$。所以最后一项是$\Lambda_{> U} - \mu_{> V} * \mathbf 1 * \Lambda_{> U}$。解出$\Lambda_{> U}$再加上$\Lambda_{\le U}$：
$$ \Lambda = \Lambda_{\le U} + \mu_{\le V} * \log - \Lambda_{\le U} * \mu_{\le V} * \mathbf 1 + \Lambda_{> U} * (\mu_{> V} * \mathbf 1) . $$
这就是@eq:anex-vaughan。函数$\mu_{> V} * \mathbf 1$在每个$k \le V$处都为 0，所以在最后的和中只出现$k > V$。
:::

这是**沃恩恒等式**。$U$和$V$可以任取。若$n > U$，第一项为 0。若$n \le U$，第一项是$\Lambda(n)$，其余三项之和为 0。例如，取$U = 3$、$V = 4$和$n = 25$。第二项是$\log 25$，因为除数 5 对它来说太大。第三项为 0，第四项是$\Lambda(5) \mu(5) = -\log 5$。总和为$\log 5 = \Lambda(25)$。

$\mu$的恒等式形式不同。

::: lemma lem:anex-vaughan-mobius (莫比乌斯函数的恒等式)
设 $U, V \ge 1$。对每一个整数 $n \ge 1$
$$ \mu(n) = \mu_{\le U}(n) + \mu_{\le V}(n) - \sum_{\substack{md \mid n \\ m \le U, \ d \le V}} \mu(m) \mu(d) + \sum_{\substack{mk = n \\ m > U, \ k > V}} \mu(m) \sum_{\substack{d \mid k \\ d > V}} \mu(d) . $$ {#eq:anex-vaughan-mobius}
:::

::: proof
展开 $(\mu - \mu_{\le U}) * (\mu - \mu_{\le V}) * \mathbf 1$ 并使用 $\mu * \mathbf 1 = \delta$。得到 $\mu - \mu_{\le V} - \mu_{\le U} + \mu_{\le U} * \mu_{\le V} * \mathbf 1$。左边是 $\mu_{> U} * (\mu_{> V} * \mathbf 1)$。
:::

没有对数，且对于$n > \max(U, V)$仅剩下后两项。

## 两种和

将@eq:anex-vaughan乘以$e(n\alpha)$，对$n \le N$求和。结果是四个和的和。第二项和第三项形如
$$ \sum_{d \le D} a_d \sum_{m \le N/d} g(m) \, e(dm\alpha) $$ {#eq:anex-type-one}
用$g = \log$和$D = V$，或用$g = 1$和$D = UV$。这是一个**类型 I 的和**。第四个和具有如下形式
$$ \sum_{\substack{mn \le N \\ m > U, \ n > V}} a_m b_n \, e(mn\alpha) $$ {#eq:anex-type-two}
其中$a_m$和$b_n$任意。这是一个**类型 II 和**。两个变量都很大。@fig:anex-type-sums展示了这两个区域。

::: figure fig:anex-type-sums {fig=t3-anex-type-sums width=0.9}
双曲线$mn \le N$下方的点。左图：在类型 I 和中，变量$d$很小，每一行都是$m$中的一个长区间。右图：在类型 II 和中$m > U$且$n > V$，条带是块$M < m \le 2M$。
:::

::: lemma lem:anex-type-one (类型 I)
设 $|\alpha - \frac aq| \le \frac{1}{q^2}$，其中 $a$ 和 $q \ge 1$ 为整数，且 $\gcd(a, q) = 1$。设 $N, D \ge 1$ 为整数，设 $a_1, \dots, a_D$ 为复数，满足 $|a_d| \le A$。则
$$ \sum_{d \le D} |a_d| \, \Big|\sum_{m \le N/d} e(dm\alpha) \Big| \le 6A \Big( \frac Nq + D + q \Big) \log 8qD . $$ {#eq:anex-type-one-bound}
将$\log m \; e(dm\alpha)$代入$e(dm\alpha)$处，界限获得因子$2 \log N$。
:::

::: proof
由@lem:anex-geometric可知，内层和的绝对值至多为$\min(\frac Nd, \frac{1}{2 \lVert d\alpha \rVert})$。使用@lem:anex-sum-minima(b)并结合$X = N$与$M = D$。对于因子$\log m$，采用分部求和。若对所有$y \le Y$都有$|\sum_{m \le y} z_m| \le Z$，则有$|\sum_{m \le Y} z_m \log m| \le 2 Z \log Y$，因为$\log m$从0增长到至多$\log Y$。
:::

::: lemma lem:anex-type-two (类型 II)
设$\alpha$、$a$和$q$如@lem:anex-type-one所述。设$M$和$N$为整数，满足$1 \le M \le N$；对$M < m \le 2M$中的$a_m$，以及$1 \le n \le \frac NM$中的$b_n$，都是复数。则
$$ \Big|\sum_{M < m \le 2M} \ \sum_{n \le N/m} a_m b_n \, e(mn\alpha) \Big|^2 \le 3 \sum_m |a_m|^2 \sum_n |b_n|^2 \Big( \frac Nq + M + \frac NM + q \Big) \log 8q . $$ {#eq:anex-type-two-bound}
:::

::: proof
由$m$中的柯西-施瓦茨不等式可知，左边至多为
$$ \sum_m |a_m|^2 \sum_{M < m \le 2M} \Big|\sum_{n \le N/m} b_n \, e(mn\alpha) \Big|^2 = \sum_m |a_m|^2 \sum_{n, n'} b_n \overline{b_{n'}} \sum_{m \in I(n, n')} e(m (n - n') \alpha) . $$
这里$I(n, n')$是满足$M < m \le \min(2M, \frac Nn, \frac{N}{n'})$的整数集合。它是一个区间，条件$mn \le N$就只起这个作用。由@lem:anex-geometric，内层和的绝对值不超过$\min(M, \frac{1}{2 \lVert (n - n') \alpha \rVert})$。又$|b_n b_{n'}| \le \frac12 |b_n|^2 + \frac12 |b_{n'}|^2$，且这个界对$n$和$n'$对称。所以三重和至多为
$$ \sum_n |b_n|^2 \cdot \max_n \sum_{n' \le N/M} \min\Big( M, \frac{1}{2 \lVert (n - n') \alpha \rVert} \Big) \le \sum_n |b_n|^2 \Big( \frac{N}{Mq} + 1 \Big) (3M + q \log 8q) $$
由@lem:anex-sum-minima(a)。展开并使用$\log 8q \ge 1$。
:::

这个引理只需要$a_m$和$b_n$的平方平均值。但如果$M$接近1或接近$N$，该界就是平凡的。这就是为什么我们需要$m > U$和$n > V$。

::: pitfall pit:anex-hyperbola-condition
类型 II 的和不是两个和的乘积，因为$mn \le N$把变量联系在一起。在@lem:anex-type-two中，这只会使区间变短。但这个条件不能去掉，也不能在整个块内对所有$m$都换成$n \le \frac NM$。
:::

四个和必须相加等于$\sum_{n \le N} \Lambda(n) e(n\alpha)$，这是检验程序的一个好方法。

::: algorithm alg:anex-vaughan-split (一个素数求和的四个部分)
**输入：** 整数 $N, U, V \ge 1$ 和一个实数 $\alpha$。

1. 用筛法计算$n \le N$时的$\Lambda(n)$和$\mu(n)$。
2. 对于$d \le V$，在第二部分的$n = dm$处加上$\mu(d) \log m$，对所有$m \le \frac Nd$成立。
3. 对于 $m \le U$ 和 $d \le V$ 加上 $c(r) = \sum_{md = r} \Lambda(m) \mu(d)$。在所有 $r$ 的倍数处，从第三部分中减去 $c(r)$。
4. 对于$k > V$设$g(k) = \sum_{d \mid k, \, d > V} \mu(d)$。对于$m > U$在第四个部分的$n = mk$处加上$\Lambda(m) g(k)$。
5. 第一部分是$\Lambda(n)$除以$n \le U$。将每一部分乘以$e(n\alpha)$，并加在$n$上。

**输出：** 四个复数，其和为 $\sum_{n \le N} \Lambda(n) e(n\alpha)$。
:::

::: check chk:anex-vaughan
1. 求$n = 6$与$U = V = 2$的@eq:anex-vaughan的四项。
2. 哪一个$M$在@lem:anex-type-two中为有界系数提供最佳界限？
:::
