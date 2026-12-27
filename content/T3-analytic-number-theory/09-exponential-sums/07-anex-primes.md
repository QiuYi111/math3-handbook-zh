---
title: 素数上的指数和
---

维诺格拉多夫于1937年首次证明了此类界，使用了复杂的筛法。借助沃恩恒等式，证明变得简短。

## 界

::: theorem thm:anex-vinogradov (沃恩形式的维诺格拉多夫界)
设$N \ge 2$为整数，设$|\alpha - \frac aq| \le \frac{1}{q^2}$，其中$a$、$q \ge 1$为整数，且$\gcd(a, q) = 1$。则
$$ \sum_{n \le N} \Lambda(n) \, e(n\alpha) = O\Big( \Big( \frac{N}{\sqrt q} + N^{4/5} + \sqrt{Nq} \Big) \log^4 N \Big) . $$ {#eq:anex-vinogradov}
同样的界对$\sum_{p \le N} \log p \; e(p\alpha)$成立。该常数是绝对常数。
:::

::: proof
由@thm:cheb-bounds，两个和至多相差$\sum_{p^j \le N, \, j \ge 2} \log p \le \pi(\sqrt N) \log N = O(\sqrt N)$。我们还用$\sum_{n \le x} \Lambda(n) \le \pi(x) \log x \le 4x$表示由那里得到的$x \ge 2$。若$q > N$，则$\sqrt{Nq} > N$，这个平凡界已经足够。设$q \le N$。写出$\ell = \log 8N$，于是$\ell = O(\log N)$。

取$U = V = \lfloor N^{2/5} \rfloor$代入@thm:anex-vaughan，令$S_1, S_2, S_3, S_4$为四个和。

*第一步：短和。* $|S_1| \le \sum_{n \le U} \Lambda(n) = O(N^{2/5})$

*第二步：I 型。* 在$S_2$中，有$a_d = \mu(d)$、$D = V$，权重为$\log m$。在$S_3$中写出$r = md$。然后对满足$md = r$、$m \le U$和$d \le V$的数对求和$a_r = - \sum \Lambda(m) \mu(d)$。因此$|a_r| \le \sum_{m \mid r} \Lambda(m) = \log r$，且$D = UV \le N^{4/5}$。由@lem:anex-type-one，$S_2$和$S_3$是$O((\frac Nq + N^{4/5} + q) \ell^2)$。由于$1 \le q \le N$，有$\frac Nq \le \frac{N}{\sqrt q}$和$q \le \sqrt{Nq}$。

*第三步：II 型的系数。* 在$S_4$中，当$m > U$且$b_k = \sum_{d \mid k, \, d > V} \mu(d)$时，有$a_m = \Lambda(m)$；当$k \le V$时，它为 0。于是$\sum_{M < m \le 2M} \Lambda(m)^2 \le \log(2M) \sum_{m \le 2M} \Lambda(m) = O(M \log 2M)$。此外$|b_k| \le \tau(k)$。令$\tau_4(k)$表示将$k$写成四个有序因子乘积的方法数。对$k = p^j$，其值为$\frac{(j + 1)(j + 2)(j + 3)}{6} \ge (j + 1)^2$对$j \ge 1$成立，因为$(j + 2)(j + 3) - 6(j + 1) = j(j - 1)$。这两个函数都是乘性函数，所以$\tau(k)^2 \le \tau_4(k)$。因此，对$x \ge 1$，有$\sum_{k \le x} \tau(k)^2 \le \sum_{k_1, k_2, k_3 \le x} \frac{x}{k_1 k_2 k_3} \le x (1 + \log x)^3$。

*第 4 步：II 型。* 在$S_4$中有$U < m \le \frac NV$。把它分成$O(\log N)$个块$M < m \le 2M$，由$M = 2^i U$和$M < \frac NV$给出。在最后一块中，对$m > \frac NV$令$a_m = 0$。由@lem:anex-type-two和第 3 步，一个块的平方是$O( M \ell \cdot \frac NM \, \ell^3 \cdot (\frac Nq + M + \frac NM + q) \ell)$。这里$M$和$\frac NM$是$O(N^{3/5})$，因为$M \ge U$和$M < \frac NV$。所以该块是$O((\frac{N}{\sqrt q} + N^{4/5} + \sqrt{Nq}) \ell^{5/2})$。各块之和是它的$O(\log N)$倍。因此$S_4$有因子$\ell^{7/2}$，而它至多为$\ell^4$。
:::

指数$\frac45$来自两项的平衡。当$U = V = N^c$时，I 型的代价是$N^{2c}$，II 型的代价是$N^{1 - c/2}$。它们在$c = \frac25$时相等。

::: pitfall pit:anex-log-powers
当$N = 10^6$时，有$\log^4 N = 36431$和$N^{1/5} = 15.8$。所以这个界比平凡界更差，只有对大得多的$N$才更好。
:::

## 小分母

如果$q$很小，和就可能很大。当$\alpha = \frac13$时，所有素数$p \neq 3$都满足$e(\frac p3) = e(\pm\frac13)$。两类中的素数个数大致相同，所以带权重$\log p$的和接近$N \cos \frac{2\pi}{3} = - \frac N2$。

| $\alpha$ | $\frac{1}{N} \lvert \sum_{p \le N} \log p \; e(p\alpha) \rvert$，其中$N = 10^6$ | $\frac{\lvert \mu(q) \rvert}{\varphi(q)}$ |
| --- | --- | --- |
| $\frac13$ | 0.4992 | 0.5000 |
| $\frac14$ | 0.0018 | 0 |
| $\frac15$ | 0.2501 | 0.2500 |
| $\sqrt2$ | 0.0008 | |
| $\frac{\sqrt5 - 1}{2}$ | 0.0028 | |

当$\alpha$是有理数时，和取决于模$q$的各剩余类中的素数；对小的$q$，我们由@thm:ansg-siegel-walfisz知道它们。

::: lemma lem:anex-small-q (小分母)
设$B \ge 1$。存在仅依赖于$B$的常数$c > 0$和$C$，具有以下性质。设$N \ge 3$、$1 \le q \le \log^B N$、$\gcd(a, q) = 1$和$\delta = \beta - \frac aq$。则
$$ \Big|\sum_{n \le N} \Lambda(n) \, e(n\beta) \Big| \le \frac{N}{\varphi(q)} + C (1 + |\delta| N) N \exp({-c \sqrt{\log N}}) . $$ {#eq:anex-small-q}
:::

::: proof
*第一步：分数。* 对$2 \le u \le N$，令$W(u) = \sum_{n \le u} \Lambda(n) e(\frac{an}{q})$。满足$\gcd(n, q) > 1$和$\Lambda(n) \neq 0$的$n$是整除$q$的素数幂。它们至多贡献$\sum_{p \mid q} \log u \le q \log N$。其余的$n$属于模$q$的既约剩余类$r$，所以
$$ W(u) = \sum_{\substack{r \bmod q \\ \gcd(r, q) = 1}} e\Big( \frac{ar}{q} \Big) \psi(u; q, r) + O(q \log N) . $$
在既约剩余类上对$e(\frac{ar}{q})$求和得到的$\rho$，就是$q$次本原单位根之和。对$q > 1$，所有$q$次单位根之和为 0，所以由 Möbius 反演（@prop:arf-mobius-sum），$\rho = \mu(q)$。对$\sqrt N \le u \le N$和大的$N$，有$q \le \log^{B + 1} u$。由@thm:ansg-siegel-walfisz取$A = B + 1$，得到
$$ W(u) = \frac{\mu(q)}{\varphi(q)} u + E(u) , \qquad E(u) = O_B(N \exp( -c \sqrt{\log N})) , $$
其中来自$r$求和的因子$q$被更小的$c$吸收。对$u < \sqrt N$，这显然成立。

*第二步：从$\frac aq$到$\beta$。* 用因子$e(n\delta)$作部分求和得
$$ \sum_{n \le N} \Lambda(n) e(n\beta) = W(N) e(N\delta) - 2\pi i \delta \int_0^N W(u) e(u\delta) \, du . $$
代入 $W(u) = \frac{\mu(q)}{\varphi(q)} u + E(u)$。通过分部积分，第一部分得到 $\frac{\mu(q)}{\varphi(q)} \int_0^N e(u\delta) \, du$。这至多为 $\frac{N}{\varphi(q)}$。包含 $E$的部分至多为 $(1 + 2\pi |\delta| N) \max |E(u)|$。
:::

@thm:ansg-siegel-walfisz中的常数是无效的，所以我们不能由证明算出$C$。因此下一个定理的证明不给出速度。

## 素数的倍数模1

设$x_1, x_2, \dots$是实数。如果对所有$0 \le c < d \le 1$，当$N \to \infty$时，满足$c \le \{x_n\} < d$的$n \le N$所占的比例趋于$d - c$，则称它们*模 1 均匀分布*。

::: lemma lem:anex-weyl-criterion (Weyl 准则)
数列$x_1, x_2, \dots$模 1 均匀分布，当且仅当对每个整数$h \neq 0$，
$$ \lim_{N \to \infty} \frac1N \sum_{n = 1}^N e(h x_n) = 0 . $$ {#eq:anex-weyl-criterion}
:::

::: proof
对于周期为 1 的函数$g$，记$m_N(g) = \frac1N \sum_{n \le N} g(x_n)$。均匀分布意味着，对每个区间$[c, d)$的周期指示函数$g$，有$m_N(g) \to \int_0^1 g$。于是它对阶梯函数也成立。函数$e(hx)$是阶梯函数的一致极限，且$\int_0^1 e(hx) \, dx = 0$。这证明了其中一个方向。

现在设@eq:anex-weyl-criterion成立。则对所有三角多项式$g$，有$m_N(g) \to \int_0^1 g$。设$g$是周期为 1 的连续函数，且$\varepsilon > 0$。由@cor:sw-trigonometric，存在三角多项式$P$满足$|g - P| \le \varepsilon$。所以$|m_N(g) - \int_0^1 g| \le 2\varepsilon + |m_N(P) - \int_0^1 P|$，而当$N$大时，它至多为$3\varepsilon$。对$[c, d)$的指示函数$g$，存在连续周期函数$g^- \le g \le g^+$满足$\int_0^1 (g^+ - g^-) \le \varepsilon$。于是$m_N(g^-) \le m_N(g) \le m_N(g^+)$，而当$N$大时，$m_N(g)$与$\int_0^1 g$相差不超过$2\varepsilon$。
:::

::: theorem thm:anex-alpha-p (维诺格拉多夫)
设$\alpha$为无理数，设$p_1 < p_2 < \dots$为素数。则$p_1 \alpha, p_2 \alpha, \dots$模 1 均匀分布。
:::

::: proof
设$h \neq 0$为整数，$\beta = h\alpha$。这是无理数。我们证明$S(N) = \sum_{n \le N} \Lambda(n) e(n\beta)$是$o(N)$。

*第一步：分数。* 对大的$N$，设$L = \log N$和$Q = \lfloor N L^{-10} \rfloor$。由@prop:cfr-dirichlet，存在整数$a$和$q$，满足$1 \le q \le Q$和$|\beta - \frac aq| < \frac{1}{qQ} \le \frac{1}{q^2}$。可以约去公因数，因为这只会使$q$更小。令$\delta = \beta - \frac aq$。

*第二步：大的$q$。* 如果$q > L^{10}$，则由@thm:anex-vinogradov得$S(N) = O(N L^{-5} L^4 + N^{4/5} L^4) = O(\frac NL)$。

*第三步：小的$q$。* 如果$q \le L^{10}$，则$|\delta| N \le \frac NQ \le 2 L^{10}$。@lem:anex-small-q对$B = 10$给出$|S(N)| \le \frac{N}{\varphi(q)} + o(N)$。现在$q = q(N)$依赖于$N$。当$N \to \infty$时，有$|\beta - \frac aq| \to 0$。由于$\beta$是无理数，它与分母不超过任意给定界的分数都有正距离。所以在这种情况下$q(N) \to \infty$。另外，对$q \to \infty$有$\varphi(q) \to \infty$：如果$\varphi(q) \le T$，则$q$中的素因子至多为$T + 1$，且它们的指数有界。因此$\frac{N}{\varphi(q)} = o(N)$。

*第 4 步：从权重到素数。* 设$\vartheta(u) = \sum_{p \le u} \log p \; e(p\beta)$。它等于$S(u) + O(\sqrt u)$，所以它是$o(u)$。由部分求和
$$ \sum_{p \le N} e(p\beta) = \frac{\vartheta(N)}{\log N} + \int_2^N \frac{\vartheta(u)}{u \log^2 u} \, du = o\Big( \frac{N}{\log N} \Big) . $$
不超过$N$的素数约有$\frac{N}{\log N}$个。所以$e(h p_n \alpha)$的平均值趋于 0，而@lem:anex-weyl-criterion完成了证明。
:::

::: example ex:anex-prime-points (一百万以内的质数)
不超过$p \le 10^6$的素数有 78498 个。对$\alpha = \sqrt 2$，对所有$c$和$d$，其中满足$c \le \{p\alpha\} < d$的素数比例与$d - c$相差至多 0.0025。
:::

维诺格拉多夫的三素数定理也从@thm:anex-vinogradov开始。圆法卷（T19）证明了它。

::: check chk:anex-primes
1. 当$q = 1$时，@thm:anex-vinogradov说的是什么？
2. @thm:anex-alpha-p的证明中哪一步是无效的？
:::
