---
title: Plotkin 界
---

一个码中所有距离不可能都大于平均距离。当最小距离较大时，这给出很强的界。令
$$ \theta = 1 - \frac{1}{q} . $$ {#eq:cbd-theta}
两个随机字母不同的概率是$\theta$，因此长度为$n$的两个随机词的平均距离是$\theta n$。对于二进制码$\theta n = n/2$。

::: theorem thm:cbd-plotkin (Plotkin界)
设$C$是由$M \ge 1$个长度为$n$的词组成的集合，字母表有$q$个字母。假设$C$中任意两个不同词的距离至少为$d$，且$d > \theta n$。则
$$ M \le \left\lfloor \frac{d}{d - \theta n} \right\rfloor . $$ {#eq:cbd-plotkin}
这是**Plotkin界**。
:::

::: proof
设$S$为$d(x, y)$在$C$的所有有序词对上的和。满足$x \ne y$的对有$M(M - 1)$个，所以$S \ge M(M - 1) d$。

现在按坐标计数$S$（@fig:cbd-plotkin）。固定一个坐标，设$m_a$是在该坐标上取字母$a$的码字个数。则$\sum_a m_a = M$，在该坐标上不同的有序对个数为$M^2 - \sum_a m_a^2$。由
$$ 0 \le \sum_a \Bigl( m_a - \frac{M}{q} \Bigr)^2 = \sum_a m_a^2 - \frac{M^2}{q} $$
可知这个数至多为$M^2 - M^2/q = \theta M^2$。对$n$个坐标求和，$S \le \theta n M^2$。

所以$M(M - 1) d \le \theta n M^2$。两边除以$M$，得$M(d - \theta n) \le d$。由于$d - \theta n > 0$，有$M \le d/(d - \theta n)$。因为$M$是整数，可把右边向下取整。
:::

::: lean thm:cbd-plotkin
:::

::: figure fig:cbd-plotkin {fig=d5-cbd-plotkin width=0.85}
长度为 6 的四个词，两两距离都是 4。每列有两个 0 和两个 1，所以它区分了$2 \cdot 2 = 4$对行。6 列之和为 24，6 个距离之和也是 24。
:::

对图中的码，$n/2 = 3$，界是$4/(4 - 3) = 4$。所以这个码已达到最大。向下取整只能在最后用，那时所有数都已代入。这也是改变长度可能有帮助的原因。

::: example ex:cbd-plotkin-ten (用奇偶校验位改进)
当$n = 9$且$d = 5$时，定理给出$5/(5 - 4.5) = 10$。由@lem:cbd-change-length，有$A_2(9, 5) = A_2(10, 6)$，此时定理给出$6/(6 - 5) = 6$。这是真实值。当$n = 10$且$d = 5$时，定理不适用，因为$d = n/2$。下一个命题处理此情形，并给出$A_2(10, 5) \le 12$代替 18，这是真实值。
:::

::: proposition prop:cbd-plotkin-2d (距离等于长度的一半) {lean="none: rests on lem:cbd-change-length"}
对于每一个$d \ge 1$，我们有$A_2(2d, d) \le 4d$。如果$d$是奇数，则$A_2(2d, d) \le 2d + 2$。
:::

::: proof
若$d = 1$，则$A_2(2, 1) = 4$，两个界都成立。设$d \ge 2$。由@lem:cbd-change-length的第二部分，$A_2(2d, d) \le 2 A_2(2d - 1, d)$。对长度$2d - 1$，有$d - \theta n = d - (2d - 1)/2 = 1/2$，所以$A_2(2d - 1, d) \le 2d$。这证明了对所有$d$（无论奇偶）第一条结论成立。

设$d$为奇数。由引理的第三部分，$A_2(2d, d) = A_2(2d + 1, d + 1)$。这里$(d + 1) - (2d + 1)/2 = 1/2$，所以定理给出至多$2(d + 1)$个词。
:::

当$d = 3$时，第二个界是 8，且$A_2(6, 3) = 8$。当$d = 4$时，第一个界是 16，且$A_2(8, 4) = 16$。对奇数$d \ge 3$，没有码能达到$4d$，因为$2d + 2 < 4d$。

::: example ex:cbd-plotkin-equality (取等号的码，来自第 3 章和第 9 章)
第 3 章的单纯码长度为$n = (q^r - 1)/(q - 1)$，有$q^r$个码字，任意两个不同码字的距离为$d = q^{r-1}$。这里$\theta n = (q^r - 1)/q = d - 1/q$，所以 Plotkin 界是$d q = q^r$。当$q = 2$且$r = 3$时，这就是$[7, 3, 4]$码。第 9 章中，哈达玛矩阵对许多偶数$d$给出满足$A_2(2d, d) = 4d$的二元码。
:::

## 更小的距离

对于$d \le \theta n$，该定理对整个码没有任何说明。但我们可固定一些坐标，并将其应用于较短的码。

::: proposition prop:cbd-plotkin-asymptotic (长码的Plotkin界) {lean="none: rests on lem:cbd-change-length"}
设$1 \le d \le n$，$(d - 1)/\theta \le n$，令$m = \lfloor (d - 1)/\theta \rfloor$。则
$$ A_q(n, d) \le d \, q^{n - m} . $$ {#eq:cbd-plotkin-short}
所以长度为$n$、相对距离为$\delta \le \theta$的码，其码率为
$$ R \le 1 - \frac{\delta}{\theta} + \frac{\log_q n + 3}{n} . $$ {#eq:cbd-plotkin-rate}
:::

::: proof
设$C$是含$A_q(n, d)$个码字的码。长度为$n - m$的末段有$q^{n - m}$种可能，所以至少有$|C|/q^{n - m}$个码字有相同的末段。删去这段末段，得到一个长度为$m$的词集，其任意两词距离至少为$d$。由于$\theta m \le d - 1 < d$，@thm:cbd-plotkin适用，该集合至多有$d/(d - \theta m) \le d$个词。当$m = 0$时，只有空词，界$1 \le d$也成立。这就证明了@eq:cbd-plotkin-short。

设$d = \delta n$满足$\delta \le \theta$。则$(d - 1)/\theta \le n$。我们有$m > (d - 1)/\theta - 1$、$1/\theta \le 2$和$d \le n$。所以
$$ \log_q A_q(n, d) \le n - \frac{\delta n}{\theta} + \frac{1}{\theta} + 1 + \log_q d \le n - \frac{\delta n}{\theta} + 3 + \log_q n . $$
除以$n$。
:::

对于$\delta > \theta$，该定理给出$M \le \delta/(\delta - \theta)$，这个界不依赖于$n$。因此，固定$\delta > \theta$时，长码的速率趋于0。这就是为什么速率-距离平面只对$\delta < \theta$感兴趣。

::: check chk:cbd-plotkin
1. 计算$A_3(4, 3)$的 Plotkin 界。哪个码达到这个界？
2. 一个长度为 20、最小距离为 12 的二进制码能否有 7 个码字？
3. @thm:cbd-plotkin的证明在哪里用到$d > \theta n$？
:::
