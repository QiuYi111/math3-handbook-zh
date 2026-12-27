---
title: Guruswami-Sudan 算法
---

我们现在在每一个接收点处放置一个重数为$r$的零点。

::: algorithm alg:ldec-parameters (多重性的次数与半径)
1. $n$ 和 $k$ 与 $2 \le k \le n$，以及重数 $r \ge 1$
2. $D \leftarrow 0$；当$N_k(D) \le n r(r + 1)/2$时：$D \leftarrow D + 1$
3. $t \leftarrow \lfloor D/r \rfloor + 1$，具有$rt > D$的最小整数
4. $D$、$t$以及半径$n - t$
:::

::: lean alg:ldec-parameters
:::

半径绝不为负数。对于$D' = rn - 1$，我们有$\ell \ge r$在@eq:ldec-count中，而项$j \le r$至少给出
$$ \sum_{j=0}^{r} \bigl( rn - (k - 1)j \bigr) = \frac{nr(r + 1)}{2} + \frac{r(r + 1)}{2}(n - k + 1) > \frac{n r (r + 1)}{2} . $$
所以 $D \le rn - 1$ 和 $t \le n$。

::: algorithm alg:ldec-interpolate (重根插值)
1. 点$\alpha_i$，一个词$y$，$k$，$r$，$D$，来自@alg:ldec-parameters
2. 为每个权重次数不超过$D$的单项式$x^i y^j$取一个未知数$q_{ij}$
3. 对每一个$l$，以及所有满足$u + v < r$的$u, v \ge 0$，写出方程$Q^{[u,v]}(\alpha_l, y_l) = 0$
4. 用高斯消元法解这个方程组；输出：一个解 $Q \ne 0$
:::

有$nr(r + 1)/2$个@prop:ldec-hasse-conditions列出的方程，且未知数更多。因此由@thm:rank-nullity-maps可知，解$Q \ne 0$存在。

::: definition def:ldec-gs (Guruswami-Sudan 算法) {lean="none: needs the Hasse derivatives of polynomials in two variables, which Mathlib does not have"}
设$2 \le k \le n$和$r \ge 1$。**Guruswami-Sudan算法**以乘数$r$对$\operatorname{RS}_q[n, k]$进行处理，结果为@alg:ldec-gs。
:::

::: algorithm alg:ldec-gs (兰兰与苏丹)
1. 不同的点 $\alpha_1, \dots, \alpha_n$，一个维度 $k \ge 2$，一个重数 $r \ge 1$ 和一个词 $y$
2. 找出 $D$ 和 $t$ 与 @alg:ldec-parameters。
3. 求 $Q \ne 0$ 用 @alg:ldec-interpolate
4. 找出所有满足$f$与$\deg f < k$，使得$y - f(x)$整除$Q$的解，其中@alg:ldec-roth-ruckenstein。
5. 那些 $f$ 与 $f(\alpha_i) = y_i$ 在至少 $t$ 个索引 $i$ 上成立
:::

对于$r = 1$这是苏丹算法。对于给定的错误数量，我们需要哪一种$r$？

::: proposition prop:ldec-parameters (足够大的重数)
设 $2 \le k \le n$，设 $t \le n$为正整数，且满足 $t^2 > n(k - 1)$。定义
$$ r = \Bigl\lceil \frac{n(k - 1)}{t^2 - n(k - 1)} \Bigr\rceil , \qquad D = rt - 1 . $$ {#eq:ldec-choice}
然后 $1 \le r \le n(k - 1)$ 和 $N_k(D) > nr(r + 1)/2$。
:::

::: proof
$a = k - 1$。整数$t^2 - na$至少为1，所以$1 \le r \le na$。由$r(t^2 - na) \ge na$得$rt^2 \ge na(r + 1)$。由@eq:ldec-count
$$ N_k(D) > \frac{(rt)^2}{2a} \ge \frac{r \cdot na(r + 1)}{2a} = \frac{nr(r + 1)}{2} . $$
:::

::: lean prop:ldec-parameters
:::

::: theorem thm:ldec-guruswami-sudan (兰兰与苏丹) {lean="none: rests on prop:ldec-hasse-conditions"}
设 $2 \le k \le n \le q$。

1. 对于每一个$r \ge 1$和$y \in \mathbb{F}_q^n$，Guruswami-Sudan算法恰好返回次数小于$k$且在至多$n - t$个索引$i$上满足$f(\alpha_i) \ne y_i$的多项式$f$。这样的多项式最多有$\deg_y Q \le D/(k - 1)$个。
2. 对于每一个整数$e$与$0 \le e < n - \sqrt{n(k - 1)}$，存在一个重数$r \le n(k - 1)$，使得半径$n - t$至少为$e$。
3. 利用这个$r$，$\mathbb{F}_q$中的运算次数最多是$n$和$q$的多项式。
:::

::: proof
*第一部分.* 设 $f(\alpha_i) \ne y_i$ 对至多 $n - t$ 个索引成立。则 $f$ 与 $y$ 至少在 $t$ 处一致，且 $rt > D$。由 @thm:ldec-multiplicity，$y - f$ 整除 $Q$，因此第 4 步找到 $f$（@thm:ldec-roth-ruckenstein），第 5 步保留它。第 5 步删除其余项。满足 $y - f \mid Q$ 的 $f$ 的个数至多为 $\deg_y Q$，如 @thm:ldec-sudan 所示，且 $(k - 1)\deg_y Q \le D$。

*第二部分.* 设 $t_0 = n - e$。则 $t_0 > \sqrt{n(k - 1)}$。由 @prop:ldec-parameters得 $r \le n(k - 1)$，其中 $N_k(rt_0 - 1) > nr(r + 1)/2$。因此，@alg:ldec-parameters中的最小 $D$满足 $D \le rt_0 - 1$。于是 $rt_0 > D$，且由于 $t$是满足此条件的最小整数，故 $t \le t_0$。所以 $n - t \ge e$。

*第三部分.* 这是@prop:ldec-cost，因为$D \le rn$和$r \le n(k - 1)$。
:::

这个定理是本书的里程碑。半径是@prop:ldec-rs-johnson，其中我们仅统计了码字。该算法能够找到它们。若仅需要最多$e$个错误的词，可在第5步中将$t$替换为$n - e$。除以$n$后，半径略大于$1 - \sqrt{R}$，对应编码率$R = k/n$。这比所有$R < 1$情况下的$(1 - R)/2$都要大，因为差值为$(1 - \sqrt{R})^2/2$。@fig:ldec-gs-radius展示了半径如何随$r$增长。

::: figure fig:ldec-gs-radius {fig=d5-ldec-gs-radius width=0.8}
$\operatorname{RS}_{256}[255, 32]$的纠错半径对多重性$r$，以对数尺度表示。唯一解码可纠正111个错误。$r = 1$的半径为144，$r = 27$为165，$r = 322$为166。上边界为$255 - \sqrt{7905} \approx 166.09$。
:::

::: example ex:ldec-gs-eleven (十六个字母中有 eleven 个错误)
代码$\operatorname{RS}_{16}[16, 2]$具有$16 - \sqrt{16} = 12$，所以$e = 11$被允许。重数1给出$D = 5$、$t = 6$和半径10。重数2给出48个方程。由于$N_2(8) = 45$和$N_2(9) = 55$，我们得到$D = 9$、$t = 5$和半径11。

该程序发送一条随机消息，并将16个字母中的11个进行更改。在100次运行中，发送的多项式始终出现在列表中。列表中包含一个元素的有61次，两个元素的有35次，三个元素的有4次。
:::

## 回到开头的问题

对于$\operatorname{RS}_{32}[32, 4]$和20个错误，多重性为2已足够。共有96个方程，$N_4(22) = 100$个未知数，最多有$\lfloor 22/3 \rfloor = 7$个答案。在一次测试中，程序将一个随机码字的20个字母进行了更改。伯利坎普-韦尔奇算法报告失败。新算法返回了一个多项式，即发送的多项式。当错误数为19时，使用$r = 1$也出现了同样的情况；当错误数为21时，使用$r = 3$同样如此。

## 该取哪种重数

@prop:ldec-parameters可能会给出超过所需的结果。对于$\operatorname{RS}_{256}[255, 32]$和$e = 166$，它给出$r = 495$，而$r = 322$则足够。最后的错误是最昂贵的一种：从165到166个错误，方程数量由96,390增加到13,260,765。本章的程序计算了$r = 322$的半径，但无法使用这种重数进行解码。

::: check chk:ldec-gs
1. 手算@alg:ldec-parameters，代入$n = 5$、$k = 2$和$r = 2$。半径是多少？
2. 对于$\operatorname{RS}_{64}[64, 4]$，第2部分中最大的$e$是@thm:ldec-guruswami-sudan中的什么？唯一解码能纠正多少个错误？
3. 对于$k = 1$，$y$的加权次数为0。如何列出所有与$y$在至少$t$个位置上相等的常数多项式？
:::
