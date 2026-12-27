---
title: 约翰逊界
---

靠近同一个词$y$的码字彼此也靠近。如果它们之间必须保持距离$d$，那么它们的数量不会很多（@fig:ldec-ball）。

设$A$有$q \ge 2$个字母，并设$\theta = 1 - 1/q$如@eq:cbd-theta所定义。当$0 \le \delta \le \theta$时，令
$$ J_q(\delta) = \theta \Bigl( 1 - \sqrt{1 - \frac{\delta}{\theta}} \Bigr) . $$ {#eq:ldec-johnson-radius}
对于$\delta > \theta$，根不存在。在那里，Plotkin界（@thm:cbd-plotkin）已表明整个码中至多有$d/(d - \theta n)$个码字。

::: figure fig:ldec-ball {fig=d5-ldec-ball width=0.62}
以$y$为中心的球的半径大于最小距离的一半。它包含好几个码字，这些码字彼此相距较远。小圆的半径为$d/2$。
:::

::: theorem thm:ldec-johnson (约翰逊界) {lean="none: needs the embedding of the words in a real space and a bound for the sum of the inner products; the proof is long"}
设$C \subseteq A^n$，并假设$C$中任意两个不同的词的距离至少为$d$，其中$1 \le d \le \theta n$。设$e \ge 0$为整数，满足$e/n < J_q(d/n)$。那么对每个$y \in A^n$，
$$ |C \cap B(y, e)| \le \frac{d}{d - 2e + e^2/(\theta n)} \le qdn . $$ {#eq:ldec-johnson}
:::

这是**约翰逊界**。

::: proof
*把字母看作向量。* 给每个字母$a \in A$分配向量$u_a \in \mathbb{R}^q$：它在位置$a$处的分量为$1 - 1/q$，在其余位置的分量为$-1/q$。于是$u_a \cdot u_a = \theta$，且当$a \ne b$时$u_a \cdot u_b = -1/q = \theta - 1$。把$x \in A^n$的$n$个字母对应的向量依次写下，得到一个向量$\varphi(x) \in \mathbb{R}^{qn}$，满足
$$ \varphi(x) \cdot \varphi(z) = \theta n - d(x, z) . $$ {#eq:ldec-inner}

*两个估计。* 设$c_1, \dots, c_M$为球$B(y, e)$中的码字，其中$M \ge 1$，并设$S = \sum_i \varphi(c_i)$。当$i = j$时，这$M$个乘积为$\theta n$；其余的乘积至多为$\theta n - d$。因此
$$ S \cdot S \le M^2 (\theta n - d) + Md , \qquad S \cdot \varphi(y) = \sum_i \bigl( \theta n - d(c_i, y) \bigr) \ge M(\theta n - e) . $$
由于$e < n J_q(d/n) \le \theta n$，最后一个数是正数。

*柯西-施瓦茨不等式。* 由@thm:cauchy-schwarz，有$(S \cdot \varphi(y))^2 \le (S \cdot S)(\varphi(y) \cdot \varphi(y))$，且$\varphi(y) \cdot \varphi(y) = \theta n$。两边除以$M$，得到$M (\theta n - e)^2 \le \theta n \bigl( M(\theta n - d) + d \bigr)$。这等价于
$$ M (\theta n d - 2 \theta n e + e^2) \le \theta n d . $$ {#eq:ldec-johnson-count}

*符号。* 条件$e < n J_q(d/n)$表示$\theta n - e > \sqrt{\theta n (\theta n - d)}$。两边都非负，所以$(\theta n - e)^2 > \theta n(\theta n - d)$。因此@eq:ldec-johnson-count中的括号为正，相除后得到@eq:ldec-johnson的第一个不等式。

*第二个不等式。* 括号乘以 $q$ 是一个整数，因为 $q\theta = q - 1$。它为正数，所以至少为 1。则 $M \le q \theta n d = (q - 1)nd \le qdn$。
:::

当超过较大的根时，@eq:ldec-johnson-count中的括号也为正。此时$e > \theta n$，证明不成立。

::: example ex:ldec-johnson (两种编码)
对于$\operatorname{RS}_5[5, 2]$，我们有$d = 4 = \theta n$，所以$J_5(4/5) = 4/5$以及所有$e \le 3$都是允许的。$e = 2$的界是4，$e = 3$的界是16。遍历所有$5^5$个单词，最多能找到2个码字，也最多能找到10个码字。对于$\operatorname{RS}_{32}[32, 4]$和$e = 22$，界是47。
:::

## 半径有多大

::: proposition prop:ldec-johnson-range (在一半到全程之间的距离)
设$0 < \delta \le \theta$。则$\delta/2 < J_q(\delta) \le \delta$，并且仅当$\delta = \theta$时$J_q(\delta) = \delta$成立。
:::

::: proof
令$s = \delta/\theta$，于是$0 < s \le 1$。由$1 - s < (1 - s/2)^2$得到$\sqrt{1 - s} < 1 - s/2$。因为$0 \le 1 - s < 1$，我们有$\sqrt{1 - s} \ge 1 - s$，且等号仅在$s = 1$时成立。所以$s/2 < 1 - \sqrt{1 - s} \le s$。乘以$\theta$。
:::

::: lean prop:ldec-johnson-range
:::

所以，一个至多包含$qdn$个码字的列表，总能覆盖超过一半距离（@fig:ldec-johnson）的错误。

::: figure fig:ldec-johnson {fig=d5-ldec-johnson width=0.62}
二进制码约翰逊界中的相对半径$J_2(\delta)$。它介于$\delta/2$和$\delta$之间。
:::

::: proposition prop:ldec-rs-johnson (里德-所罗门码的半径) {lean="none: rests on thm:ldec-johnson"}
1. 如果 $0 \le \delta \le \theta$，那么 $1 - \sqrt{1 - \delta} \le J_q(\delta)$。
2. 设$k \ge 2$。对每一个$e < n - \sqrt{n(k - 1)}$，每个半径为$e$的球至多包含$qdn$个$\operatorname{RS}_q[n, k]$的码字，其中$d = n - k + 1$。
:::

::: proof
对于第1部分，令$g(\tau) = \tau - \sqrt{\tau^2 - \tau\delta}$，其中$\tau \ge \delta$，$\tau > 0$。则$g(\theta) = J_q(\delta)$且$g(1) = 1 - \sqrt{1 - \delta}$。当$\tau > \delta$时，导数为$g'(\tau) = 1 - (2\tau - \delta)/(2\sqrt{\tau^2 - \tau\delta})$。该导数不超过0，因为$(2\tau - \delta)^2 = 4(\tau^2 - \tau\delta) + \delta^2$。所以$g$不增加，且$g(1) \le g(\theta)$。

对于第2部分，令$\delta = d/n = 1 - (k - 1)/n$。因为$k \ge 2$且$n \le q$，我们有$\delta \le 1 - 1/n \le \theta$。又有$n(1 - \sqrt{1 - \delta}) = n - \sqrt{n(k - 1)}$。所以由第1部分得$e/n < 1 - \sqrt{1 - \delta} \le J_q(\delta)$，并且@thm:ldec-johnson适用。
:::

形式$1 - \sqrt{1 - \delta}$与$q$无关。对于速率为$R = k/n$的里德-所罗门码，它的值略大于$1 - \sqrt{R}$。当$k = 1$时，码字都是常数字。至多有$n/(n - e)$个码字与$y$的距离不超过$e < n$，因为每个这样的码字都需要$n - e$个位置上的字母与$y$相同。

## 埃利亚斯-巴萨利戈界

如果一个码很大，某个球就会包含很多码字，而由@thm:ldec-johnson可知这是不可能的。因此，我们可以用第4章的结果证明@prop:cbd-elias。

::: proposition prop:ldec-elias-bassalygo (埃利亚斯-巴萨利戈界，已证明) {lean="none: rests on thm:ldec-johnson"}
设$q \ge 2$和$0 < \delta < \theta$。则$\alpha_q(\delta) \le 1 - h_q(J_q(\delta))$，其中$\alpha_q(\delta)$来自@eq:cbd-alpha。
:::

::: proof
设$d = \lceil \delta n \rceil$，并取足够大的$n$，使得$d \le \theta n$。设$C \subseteq A^n$满足$|C| = A_q(n, d)$且最小距离至少为$d$。取$\rho$满足$0 < \rho < J_q(\delta)$，并令$e = \lfloor \rho n \rfloor$。由于$J_q$递增，$e/n \le \rho < J_q(\delta) \le J_q(d/n)$。

数一数所有配对：一个单词$y$和一个位于$B(y, e)$中的码字。每个码字位于$V_q(n, e)$个球中。由@thm:ldec-johnson，每个球至多包含$qdn \le qn^2$个码字。所以
$$ |C| \, V_q(n, e) \le q^n \cdot q n^2 . $$ {#eq:ldec-average}
我们有 $e/n \le \theta$，所以 @thm:chan-ball-entropy给出 $V_q(n, e) \ge q^{h_q(e/n) n}/(n + 1)$。然后
$$ \frac{1}{n} \log_q |C| \le 1 - h_q\Bigl( \frac{e}{n} \Bigr) + \frac{1}{n} \log_q \bigl( q n^2 (n + 1) \bigr) . $$
当$n \to \infty$时，我们有$e/n \to \rho$，且最后一项趋于0。因为$h_q$连续，所以$\alpha_q(\delta) \le 1 - h_q(\rho)$。这对每个$\rho < J_q(\delta)$都成立。令$\rho \to J_q(\delta)$。
:::

由@prop:ldec-johnson-range可知，数$J_q(\delta)$大于$\delta/2$，因此该界限比具有$0 < \delta < \theta$的长码的汉明界限更优。

::: check chk:ldec-johnson
1. 计算 $J_2(3/8)$。对于长度为 16 的二进制码，若具有 $d = 6$，其中允许 $e$，且 @thm:ldec-johnson 允许什么，最大值的界限是什么？该定理需要 $d \le \theta n$。
2. @thm:ldec-johnson的证明在哪里用到了$C$中的单词互不相同这一条件？
3. 对于$\operatorname{RS}_{64}[64, 4]$，哪些数$e$满足@prop:ldec-rs-johnson的条件？
:::
