---
title: 渐近情形
---

长度为100时，每个界都是一个数。对于长码，我们比较速率，每个界就变成一条曲线。固定$q$和相对距离$\delta$，其中$0 < \delta < 1$，并令
$$ \alpha_q(\delta) = \limsup_{n \to \infty} \frac{1}{n} \log_q A_q(n, \lceil \delta n \rceil) . $$ {#eq:cbd-alpha}
这是相对距离至少为$\delta$的任意长码所能接近的最佳速率。如前，$\theta = 1 - 1/q$，而$h_q$是$q$元熵函数（@def:chan-entropy）。

::: theorem thm:cbd-asymptotic (长码的界) {lean="none: rests on thm:chan-ball-entropy"}
设 $q \ge 2$ 和 $0 < \delta < \theta$。

1. 对每个$n \ge 1$，都有$A_q(n, \lceil \delta n \rceil) \ge q^{(1 - h_q(\delta)) n}$。若$q$是素数幂且$\delta n > 1$，则存在一个长度为$n$、定义在$\mathbb{F}_q$上的线性码，其相对距离至少为$\delta$，速率至少为$1 - h_q(\delta)$。
2. 本章的上界给出
$$ \alpha_q(\delta) \le \min \Bigl\{ 1 - \delta , \; 1 - h_q\Bigl( \frac{\delta}{2} \Bigr) , \; 1 - \frac{\delta}{\theta} \Bigr\} . $$ {#eq:cbd-asymptotic-upper}

所以$1 - h_q(\delta) \le \alpha_q(\delta)$，并且$\alpha_q(\delta)$不超过括号中三个数中的任何一个。
:::

::: proof
令$d = \lceil \delta n \rceil$，于是$1 \le d \le n$且$d - 1 < \delta n \le d$。

*下界。* 设 $x = (d - 1)/n$。则 $0 \le x < \delta < \theta$。由 @thm:chan-ball-entropy，且由于 $h_q$在 $[0, \theta]$上递增（@prop:chan-entropy-increasing），
$$ V_q(n, d - 1) \le q^{h_q(x) n} \le q^{h_q(\delta) n} . $$ {#eq:cbd-ball-upper}
现在由@thm:cbd-gv得到第一个结论。

对于线性码，由$\delta n > 1$得$d \ge 2$。@thm:cbd-varshamov的条件对$k = 1$成立，因为$d - 2 < n - 1$，且半径小于$n - 1$的球不是长度为$n - 1$的整个空间。设$k \le n - 1$是满足该条件的最大维数。则$V_q(n - 1, d - 2) \ge q^{n - k - 1}$。当$k < n - 1$时，这是因为$k + 1$不成立；当$k = n - 1$时，右边等于1。接下来，把以0为中心的半径为$d - 1$的球中的字按最后一个字母分类。若这个字母是$q - 1$个非零字母之一，则其余部分的重量至多为$d - 2$。若它是0，则其余部分的重量至多为$d - 1$。所以
$$ V_q(n, d - 1) = V_q(n - 1, d - 1) + (q - 1) V_q(n - 1, d - 2) \ge q \, V_q(n - 1, d - 2) \ge q^{n - k} . $$ {#eq:cbd-ball-split}
由@eq:cbd-ball-upper得$q^k \ge q^n / V_q(n, d - 1) \ge q^{(1 - h_q(\delta)) n}$。

*单点集*。由@thm:cbd-singleton、$\frac{1}{n} \log_q A_q(n, d) \le 1 - \delta + 1/n$和$1/n \to 0$可知。

*汉明.* 设 $t = \lfloor (d - 1)/2 \rfloor$。则 $t \ge (d - 2)/2 \ge \delta n/2 - 1$ 和 $t < n/2 \le \theta n$。对于 $n \ge 2/\delta$，我们有 $0 \le \delta/2 - 1/n \le t/n \le \theta$。@thm:chan-ball-entropy中的下界估计及$h_q$的单调性给出
$$ V_q(n, t) \ge \frac{1}{n + 1} \, q^{h_q(t/n) n} \ge \frac{1}{n + 1} \, q^{h_q(\delta/2 - 1/n) n} . $$
所以由@thm:cbd-hamming
$$ \frac{1}{n} \log_q A_q(n, d) \le 1 - h_q\Bigl( \frac{\delta}{2} - \frac{1}{n} \Bigr) + \frac{\log_q (n + 1)}{n} . $$ {#eq:cbd-hamming-rate}
如$n \to \infty$所示，最后一项趋于0，且$h_q$连续，因此右边趋于$1 - h_q(\delta/2)$。

*普洛特金*。我们有$(d - 1)/\theta < \delta n/\theta < n$，所以@eq:cbd-plotkin-short成立，其中$m > (d - 1)/\theta - 1 \ge \delta n/\theta - 3$，因为$d \ge \delta n$且$1/\theta \le 2$。所以$\frac{1}{n} \log_q A_q(n, d) \le 1 - \delta/\theta + (\log_q n + 3)/n$，且最后一项趋于0。
:::

@fig:cbd-asymptotic展示了$q = 2$的界限。下界对所有长度都成立，且无误差项。上界存在误差项，因为短码的速率可能高于极限曲线。$[7, 4, 3]$码具有$\delta = 3/7$和$R = 4/7 \approx 0.571$，而$1 - 2\delta = 1/7$。

::: figure fig:cbd-asymptotic {fig=d5-cbd-asymptotic width=1}
长二进制码的界限。曲线$\alpha_2$位于粗线曲线与其它曲线中最下方的那条之间。阴影区域内存在码。虚线曲线和点划线曲线如下所述，不作证明。
:::

对于$q = 2$，汉明界在小$\delta$时优于普洛特金界，两条曲线在$\delta \approx 0.313$处相交。因为$\theta < 1$，辛格尔顿界在每个$q$上都位于普洛特金线之上。当$q$较大时，两者差距很小。

## 更好的上界

图中还画出了两个更紧的上界。第一个上界改进了每一个$\delta$的汉明界。P. Elias 和 L. A. Bassalygo 独立地得到了这个结果。

::: proposition prop:cbd-elias (Elias-Bassalygo界，如所述) {lean="none: rests on prop:ldec-elias-bassalygo"}
设 $q \ge 2$ 和 $0 < \delta < \theta$。则
$$ \alpha_q(\delta) \le 1 - h_q\bigl( \theta - \sqrt{\theta (\theta - \delta)} \bigr) . $$ {#eq:cbd-elias}
对于$q = 2$括号内的数字是$\frac{1}{2} (1 - \sqrt{1 - 2\delta})$。
:::

第13章从一个球内所含码字个数的上界出发证明了这一点，这个上界也限制了列表解码。

::: proposition prop:cbd-mrrw (麦克埃利斯、罗德米奇、拉姆齐和韦尔奇界，如下所述) {lean="none: needs the asymptotic behaviour of the zeros of the Krawtchouk polynomials, which Mathlib does not have"}
设$0 < \delta < 1/2$，则
$$ \alpha_2(\delta) \le h\Bigl( \frac{1}{2} - \sqrt{\delta (1 - \delta)} \Bigr) . $$ {#eq:cbd-mrrw}
:::

这个1977年的界来自线性规划，使用了第10章的多项式[@mceliece1977]。当$\delta > 0.150$时，它低于Elias-Bassalygo界；当$\delta$较小时，它高于该界。下表比较了二进制码的数值。

| $\delta$ | 兰兰-瓦什马夫 | 萨林顿 | 波特金 | 哈明 | 艾利斯-巴萨利戈 | @eq:cbd-mrrw |
|:--|:--|:--|:--|:--|:--|:--|
| $0.1$ | $0.531$ | $0.900$ | $0.800$ | $0.714$ | $0.702$ | $0.722$ |
| $0.2$ | $0.278$ | $0.800$ | $0.600$ | $0.531$ | $0.492$ | $0.469$ |
| $0.3$ | $0.119$ | $0.700$ | $0.400$ | $0.390$ | $0.312$ | $0.250$ |
| $0.4$ | $0.029$ | $0.600$ | $0.200$ | $0.278$ | $0.150$ | $0.081$ |

下一个算法计算这些数值。

::: algorithm alg:cbd-curves (边界曲线)
输入：$q \ge 2$和$0 < \delta < \theta$。输出：$\alpha_q(\delta)$的下界和上界。

1. 由@def:chan-entropy计算$h_q(x)$，其中$0 \log_q 0$项的值为0。
2. 返回 $1 - h_q(\delta)$ 作为下界。
3. 返回$1 - \delta$、$1 - h_q(\delta/2)$、$1 - \delta/\theta$、@eq:cbd-elias的右边部分，以及在$q = 2$时@eq:cbd-mrrw的右边部分，作为上界。
:::

::: lean alg:cbd-curves
:::

```go file=examples/D5/bounds/bounds.go region=curves
theta := 1 - 1/float64(q)
c := Curves{
    GV:        1 - Entropy(q, delta),
    Singleton: 1 - delta,
    Hamming:   1 - Entropy(q, delta/2),
    Plotkin:   1 - delta/theta,
    Elias:     1 - Entropy(q, theta-math.Sqrt(theta*(theta-delta))),
    MRRW:      math.NaN(),
}
if q == 2 {
    c.MRRW = Entropy(2, 0.5-math.Sqrt(delta*(1-delta)))
}
return c
```

## 好的码（渐近意义下）

::: definition def:cbd-asymptotically-good (渐近好的码族)
设$C_1, C_2, \dots$为固定字母表上的码，其长度趋于无穷大。若存在数$R_0 > 0$和$\delta_0 > 0$，使得每一个$C_i$的速率至少为$R_0$，且相对距离至少为$\delta_0$，则这些码构成一个**渐近好的码族**。
:::

::: lean def:cbd-asymptotically-good
:::

这类码在每个长度上都发送固定比例的消息符号，并能纠正固定比例的错误。由@thm:cbd-asymptotic可知，对每个$q$都存在这样的码。我们还可以进一步说明：大多数线性码构成这样的码族。

::: proposition prop:cbd-random-good (随机线性码是好的) {lean="none: rests on prop:cbd-random-linear"}
设$q$为素数幂，$0 < \delta < \theta$，$0 < \varepsilon < 1 - h_q(\delta)$。设$n$足够大，使得$k = \lfloor (1 - h_q(\delta) - \varepsilon) n \rfloor \ge 1$成立。则一个均匀随机的$[n, k]_q$码，其相对距离至少为$\delta$的概率不低于$1 - q^{-\varepsilon n}$。
:::

::: proof
设 $d_0 = \lceil \delta n \rceil$。距离是整数，因此它至少为 $\delta n$，当且仅当它至少为 $d_0$。由于 $k \le n$，我们有 $(q^k - 1)/(q^n - 1) \le q^{k - n}$。由 @prop:cbd-random-linear 和 @eq:cbd-ball-upper 可知，较小距离的概率至多为
$$ q^{k - n} \, V_q(n, d_0 - 1) \le q^{k - n + h_q(\delta) n} \le q^{-\varepsilon n} . $$
:::

当$n$很大时，速率$k/n$可以任意接近$1 - h_q(\delta) - \varepsilon$，因此这些码接近吉尔伯特-瓦尔沙莫夫曲线。当$q = 2$、$\delta = 0.11$、$\varepsilon = 0.05$时，速率约为$0.45$。当$n = 1000$时，随机码达不到距离110的概率至多为$2^{-50}$。

但随机码没有快速解码器，第二章已说明，解码一般线性码是困难的。检查我们画出的码具有承诺的距离也是困难的。

## 大字母表

当$q$很大时，各界限彼此接近。因为$x \log_q (q - 1) \le x$，且$h_q(x)$的其余部分为$h(x)/\log_2 q$，所以有
$$ 1 - \delta - \frac{1}{\log_2 q} \le 1 - h_q(\delta) \le \alpha_q(\delta) \le 1 - \delta . $$ {#eq:cbd-large-q}
所以对于每个固定的$\delta$，当$q \to \infty$（@fig:cbd-qary）时，$\alpha_q(\delta)$的极限是辛格尔顿线。与这条线的距离缓慢减小。当$q = 256$、$\delta = 1/2$时，下界为$0.375$，而该线位于$0.5$。

::: figure fig:cbd-qary {fig=d5-cbd-qary width=1}
四种字母表下的吉尔伯特-瓦尔沙莫夫曲线$1 - h_q(\delta)$，以及辛格尔顿线。当$q$增大时，这些曲线上升到该线。
:::

::: check chk:cbd-asymptotic
1. 长度为1000、符号来自$\mathbb{F}_2$、具有$d = 200$且速率$0.25$的码是否存在？对于任意长的码，当速率为$0.55$且具有$\delta = 0.2$时是否存在？
2. 长度为$1, 2, 3, \dots$的重复码是否构成一个渐近好的码族？
3. 为什么@thm:cbd-asymptotic中的下界需要$\delta < \theta$？
:::
