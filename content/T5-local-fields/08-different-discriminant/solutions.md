---
title: 答案与解法
---

## 自我检测

::: answer chk:ldif-opening
1. 判别式$-108 = -2^2 \cdot 3^3$的素因子是$2$和$3$。对于$p = 2$，多项式$x^3 - 2$是艾森斯坦多项式，给出指数$2$。对于$p = 3$，我们用$(x + 2)^3 - 2 = x^3 + 6x^2 + 12x + 6$。它也是艾森斯坦多项式，判别式相同，所以指数是$3$。该域的判别式为$-108$。
2. $3$的一次幂整除该域的判别式，而$3^3$恰好整除$-27m^2$。
3. $x^2 + 5$的判别式是$-20$。在$5$处，该多项式是艾森斯坦多项式，指数为$1$。在$2$处，多项式$(x + 1)^2 + 5 = x^2 + 2x + 6$是艾森斯坦多项式，指数为$2$。因此局部部分是$2^2$和$5$。
:::

::: answer chk:ldif-different
1. 设 $\omega = \frac{1 + \sqrt5}2$。则 $\operatorname{Tr}(1) = 2$，$\operatorname{Tr}(\omega) = 1$ 和 $\operatorname{Tr}(\omega^2) = \operatorname{Tr}(\omega + 1) = 3$。行列式为 $2 \cdot 3 - 1 = 5$，是单位元。所以 $\mathfrak{d}_{L/K} = \mathbb{Z}_2$，且 $\mathfrak{D}_{L/K} = \mathcal{O}_L$。
2. 设$L = \mathbb{Q}_2(\sqrt5)$，它是不分歧的。$M$的素元$\sqrt3 - 1$在$L$上的多项式是$x^2 + 2x - 2$，所以$1, \sqrt3$是$\mathcal{O}_M$在$\mathcal{O}_L$上的一组基。如同@ex:ldif-two-fields，我们得到$d(M/L) = 2$。所以$d(M/\mathbb{Q}_2) = 2 + 1 \cdot 0 = 2$。
3. 不对。由规则3和$m = 0$，$\mathcal{O}_L$的迹是$\pi^r\mathcal{O}_K$，其中$r = \lfloor d/e \rfloor \geq 1$。
:::

::: answer chk:ldif-derivative
1. $x^3 - 5$是艾森斯坦的，导数$3\Pi^2$的赋值为$2$。因此$d = 2$。
2. $\mathcal{O}_L = \mathbb{Z}_p[\zeta]$，而$\zeta$的共轭是$\zeta^a$，其中$1 \leq a \leq p - 1$。对于$a \neq 1$，差$\zeta - \zeta^a = \zeta(1 - \zeta^{a - 1})$的赋值是$1$。这样的差有$p - 2$个。
3. 对于$x^2 + x + 1$，根为$\zeta_3$。导数是$2\zeta_3 + 1 = \sqrt{-3}$，为一个单位，扩张是无分歧的。对于$x^2 + 3$，导数是$2\sqrt{-3}$，赋值为$1$。
:::

::: answer chk:ldif-hilbert
1. 求和的第一个项$G_0$。所以$d = 1 + 1 = 2$。群$G_{-1}$不计入。该塔也给出$2$。
2. $G_0 = \dots = G_t$的阶为$p$，且$G_{t + 1} = 1$。所以$d = (p - 1)(t + 1)$。
3. 这里$L = \mathbb{Q}_3(\zeta_9)$，且$H = \{\pm1\}$。扩张$L/M$是 tame 的，$e = 2$，所以$d(L/M) = 1$，且$d(M/\mathbb{Q}_3) = \frac{9 - 1}2 = 4$。
:::

::: answer chk:ldif-exponent
1. 最小的项是$i = 1$时的$4$，接着是$i = 3$时的$4 + 2 = 6$，以及$i = 4$时的$8 + 3 = 11$。所以$d$依次是$4$、$6$、$11$。
2. $i = 1, 2, 4, 5$对应的项是$6v(a_i) + i - 1$，$i = 3$对应的项至少为$12 + 2$，$i = 6$对应的项是$6 + 5 = 11$。所以指数依次是$6$、$7$、$9$、$10$和$11$。
3. 由@thm:ldif-exponent知$d$为$2$或$3$，因为$v_L(2) = 2$。判别式的指数是$f \cdot d$。所以幂是$2^6$和$2^9$。两者都出现：分别把$\sqrt3$和$\sqrt2$添到次数为$3$的非分歧扩张上。
:::

::: answer chk:ldif-local-global
1. 在$2$上方有一个位，其$e = 2$、$f = 2$、$d = 2$，由@chk:ldif-hilbert和$\sqrt{-1}$对$\sqrt3$给出。它给出$2^4$。在$5$上方，数$-1$是平方数，所以有两个位，其完备化为$\mathbb{Q}_5(\sqrt5)$，每个位都有$f = 1$和$d = 1$。它们给出$5^2$。该域有两对复嵌入，所以判别式是$2^4 \cdot 5^2 = 400$。
2. 我们有 $-104 = -2^3 \cdot 13$。由 @thm:nrmd-index 可知，$d_E$ 中的指数也是奇数。因此 $13$ 出现一次。$2$ 的指数是 $1$ 或 $3$。于是 $2$ 是分歧的，并且不与 $e = 3$ 同时出现，因为同它一起出现就会得到指数 $2$。所以存在一处，在那里 $e = 2$。这是野分歧，且 $d \geq 2$。因此指数是 $3$，且 $d_E = -104$。
3. 由 Hensel 引理，有 $h = (x - c)q(x)$ 在 $\mathbb{Z}_p$ 上成立，其中 $q(x) \equiv (x - 1)^2$，且 $\operatorname{Res}(x - c, q)$ 是单位。所以 $v_p(\operatorname{disc}q) = 1$。因此 $q(x)$ 属于一个分歧的二次扩张。有一处具有 $e = 2$，另一处具有 $e = f = 1$。
:::

::: answer chk:ldif-pure
1. $2^6 = 64 \equiv 15 \pmod{49}$，所以 $s = 7$。符号是 $(-1)^3$，且 $d_E = -7^7 \cdot 2^6$。对于 $\sqrt[5]{10}$，我们有 $5 \mid m$，所以 $s = 9$和 $d_E = 5^9 \cdot 2^4$。
2. $m^4 \equiv 1 \pmod{25}$ 的解是 $\pm1$ 和 $\pm7$。所以 $m = 7, 18, 24$。
3. 我们比较 $\pm p^pm^{p - 1}$ 与 @eq:ldif-pure。对于整除 $m$ 的素数 $q \neq p$，指数完全相等当且仅当 $v_q(m) = 1$。对于 $p \mid m$，它们分别是 $p + (p - 1)v_p(m)$ 和 $2p - 1$，所以条件仍是 $v_p(m) = 1$。对于 $p \nmid m$，我们需要 $m^{p - 1} \not\equiv 1 \pmod{p^2}$。所以 $m$ 必须无平方因子，并且当 $p \nmid m$ 时，最后这个条件必须成立。
:::

::: answer chk:ldif-finite
1. 这个界是 $2^{2 \cdot 2 - 1} = 8$。这些域是 $\mathbb{Q}(i)$、$\mathbb{Q}(\sqrt2)$ 和 $\mathbb{Q}(\sqrt{-2})$，它们的判别式分别是 $-4$、$8$ 和 $-8$。
2. $D = 4 \cdot 729 - 27 \cdot 36 = 1944 = 2^3 \cdot 3^5$。对于 $p = 2$，我们有 $h(x) \equiv x(x + 1)^2$，且 $D = 4 \cdot 486$，其中 $D' = 486$ 为偶数，所以 $s_2 = 3$。对于 $p = 3$，该多项式已经是 Eisenstein 的。含 $i = 1$ 的项是 $3 \cdot 2 = 6$，含 $i = 3$ 的项是 $3 + 2 = 5$。所以 $s_3 = 5$ 且 $d_E = 1944$。
3. 素数 $5$ 是温和的，因为 $e \leq 3$。所以对 $e = 3$ 该指数为 $2$，对 $e = 2$ 该指数为 $1$。由 @eq:geon-lower，$\lvert d_E \rvert \geq (\frac\pi4)^2 \cdot \frac{81}4 > 12$，这排除了 $\pm5$。由 @thm:nrmd-stickelberger，$d_E$ 模 $4$ 是 $0$ 或 $1$，且 $-25 \equiv 3$。$25$ 是平方数，所以它会属于一个循环三次域，在这个域中 $5$ 完全分歧。由 @cor:lrmg-structure，$3$ 会整除 $5 - 1$。所以不存在这样的域。
:::

## 练习题

::: solution exr:ldif-quartic-five
多项式 $x^4 - 5$ 是 Eisenstein 多项式，其导数 $4\Pi^3$ 的赋值为 $3$。该扩张是温和的，所以 @thm:ldif-exponent 也给出 $e - 1 = 3$。因此 $\mathfrak{D} = \Pi^3\mathcal{O}_L$ 且 $\mathfrak{d} = 5^3\mathbb{Z}_5$。一般地，$n\Pi^{n - 1}$ 的赋值为 $n - 1$，因为 $n$ 是单位。所以 $\mathfrak{d} = p^{n - 1}\mathbb{Z}_p$。
:::

::: solution exr:ldif-quadratic
*奇数 $p$。* 若 $p \mid m$，则 $x^2 - m$ 在 $\mathbb{Z}_p$ 上是 Eisenstein 的。该扩张是温和的，且 $e = 2$，指数为 $1$。若 $p \nmid m$，则该多项式的判别式 $4m$ 是单位，指数为 $0$。

*$p = 2$。* 对于 $m \equiv 1 \pmod 4$，多项式 $x^2 - x - \frac{m - 1}4$ 的判别式 $m$ 是奇数，所以指数为 $0$。对于 $m \equiv 3 \pmod 4$，多项式 $(x + 1)^2 - m = x^2 + 2x + 1 - m$ 是 Eisenstein 的。@eq:ldif-eisenstein 中的项是 $2$ 和 $3$，所以指数为 $2$。对于偶数 $m$，多项式 $x^2 - m$ 是 Eisenstein 的，只有项 $3$ 存在，指数为 $3$。

所以 $\lvert d_E \rvert$ 在 $m \equiv 1 \pmod 4$ 时为 $\lvert m \rvert$，在 $m \equiv 3$ 时为 $4\lvert m \rvert$。对于偶数 $m$，它是 $8 \cdot \frac{\lvert m \rvert}2 = 4\lvert m \rvert$。符号是 $m$ 的符号，因为该域恰好有一对复嵌入当且仅当 $m < 0$。这是T2的结果。
:::

::: solution exr:ldif-zeta-sixteen
由 @thm:lunr-cyclotomic，$\mathcal{O}_L = \mathbb{Z}_2[\zeta]$。导数 $8\zeta^7$ 的赋值为 $v_L(8) = 3 \cdot 8 = 24$。

由 @prop:lrmg-cyclotomic，$\lvert G_i \rvert$ 在 $i = 0, 1$ 时为 $8$，在 $i = 2, 3$ 时为 $4$，在 $4 \leq i \leq 7$ 时为 $2$，在此之后为 $1$。所以 $d = 2 \cdot 7 + 2 \cdot 3 + 4 \cdot 1 = 24$。
:::

::: solution exr:ldif-cbrt-twelve
设 $h(x) = x^3 - 12$。在 $\mathbb{Q}_2$ 上，该多边形有一条斜率为 $-\frac23$ 的边。所以 $e = 3$，该扩张是温和的，指数为 $2$。在 $\mathbb{Q}_3$ 上，该多项式是 Eisenstein 的，只有项 $3 + 2 = 5$ 存在。没有其他素数整除 $\operatorname{disc}h = -27 \cdot 144 = -2^4 \cdot 3^5$。所以 $d_E = -2^2 \cdot 3^5 = -972$。商为 $4$，指数为 $2$。缺失的整数是 $\frac12\sqrt[3]{12}^{\,2} = \sqrt[3]{18}$。
:::

::: solution exr:ldif-quadratic-eisenstein
含$i = 1$的项是$2v_2(a)$，含$i = 2$的项是$v_L(2) + 1 = 3$。所以$d = \min(2v_2(a), 3)$。这是$2$对于$v_2(a) = 1$，以及$3$对于$v_2(a) \geq 2$，也适用于$a = 0$。

四个具有偶数 $c$ 的域 $\mathbb{Q}_2(\sqrt c)$ 的多项式是 $x^2 - c$，所以它们属于第二种情形。$\mathbb{Q}_2(\sqrt3)$ 和 $\mathbb{Q}_2(\sqrt7)$ 的多项式分别是 $x^2 + 2x - 2$ 和 $x^2 + 2x - 6$，它们属于第一种情形。同一域的所有 Eisenstein 多项式都属于同一种情形，因为 $d$ 只依赖于该域。
:::

::: solution exr:ldif-trace
由 @prop:ldif-rules 的规则 3，在 $m = 0$ 时，$\mathcal{O}_L$ 的迹是 $\pi^r\mathcal{O}_K$，其中 $r = \lfloor \frac{d(L/K)}e \rfloor$。对于温和扩张，$d(L/K) = e - 1$，所以 $r = 0$。对于野扩张，$d(L/K) \geq e$，所以 $r \geq 1$。
:::

::: solution exr:ldif-composite
1. 设 $\mathfrak{P}$ 是 $E$ 中位于 $p$ 之上的素理想，设 $F_1$ 和 $F_2$ 分别是 $E_1$ 和 $E_2$ 在 $\mathfrak{P}$ 下方的素理想处的完备化。域 $F_1F_2$ 是完备的，包含 $E$，并且包含于 $E_\mathfrak{P}$。所以 $E_\mathfrak{P} = F_1F_2$。我们可以假设 $p \nmid d_2$。那么 $F_2/\mathbb{Q}_p$ 是非分歧的，并且由 @prop:lunr-composite 的第2部分，$E_\mathfrak{P}/F_1$ 也是非分歧的。所以 $d(E_\mathfrak{P}/F_1) = 0$ 和 $e(E_\mathfrak{P}/F_1) = 1$，并且塔法则给出 $d(E_\mathfrak{P}/\mathbb{Q}_p) = d(F_1/\mathbb{Q}_p)$。右边 $\mathfrak{P}$ 的指数是 $1 \cdot d(F_1/\mathbb{Q}_p) + e(E_\mathfrak{P}/F_2) \cdot 0$。这是同一个数。
2. 取范数。由 @thm:ramk-different-norm，$\mathfrak{D}_{E/\mathbb{Q}}$ 的范数是 $\lvert d_E \rvert$。对于 $\mathcal{O}_{E_1}$ 的理想 $\mathfrak{a}$，$\mathfrak{a}\mathcal{O}_E$ 的范数是 $\mathfrak{a}$ 的范数的 $[E : E_1]$ 次幂。对于素理想，这就是公式 $\sum ef = [E : E_1]$。
3. $\mathbb{Q}(\zeta_3)$ 的判别式是 $-3$，$\mathbb{Q}(\zeta_5)$ 的判别式是 $5^3$。复合物的次数是 $8$。所以 $\lvert d_E \rvert = 3^4 \cdot (5^3)^2 = 3^4 \cdot 5^6 = 1265625$。共有四对复嵌入，符号为 $+$。
:::

::: solution exr:ldif-fifth-roots
我们对 $p = 5$ 使用 @thm:ldif-pure。符号是 $+$。模 $25$，$2, 3, 4, 6, 7, 8, 9$ 的四次方是 $16, 6, 6, 21, 1, 21, 11$。所以只有当 $m = 7$ 时 $s = 3$ 成立，而当 $m = 5$ 和 $m = 10$ 时 $s = 9$ 成立。

| $m$ | 判别式 | $m$ | 判别式 |
| --- | --- | --- | --- |
| $2, 4, 8$ | $5^5 \cdot 2^4 = 50000$ | $6$ | $5^5 \cdot 6^4 = 4050000$ |
| $3, 9$ | $5^5 \cdot 3^4 = 253125$ | $7$ | $5^3 \cdot 7^4 = 300125$ |
| $5$ | $5^9 = 1953125$ | $10$ | $5^9 \cdot 2^4 = 31250000$ |

由于 $\sqrt[5]4 = \sqrt[5]2^{\,2}$ 和 $\sqrt[5]8 = \sqrt[5]2^{\,3}$，前三个域相同，$3$ 和 $9$ 对应的域也相同。其余的域不同，因为它们的判别式不同。
:::

::: solution exr:ldif-outside-two
1. 由 @thm:geon-ramified-prime，对 $n \geq 2$ 有 $\lvert d_E \rvert > 1$。所以有一个素数整除 $d_E$，并且它是分歧的。
2. 由 @exr:ldif-quadratic，没有奇素数整除 $m$。所以 $m = -1, 2, -2$，其判别式是 $-4$、$8$ 和 $-8$。
3. 若对 $2$ 上的素理想有 $e = 3$，则 $2$ 在 $d_E$ 中的指数是 $2$。若存在一处具有 $e = 2$，则 $f = 1$，且 $d \leq 2 - 1 + 2 = 3$。另一处是 $\mathbb{Q}_2$。所以在所有情形下 $\lvert d_E \rvert \leq 8$。但当 $n = 3$ 时，我们有 $r_2 \leq 1$，而 @eq:geon-lower 给出 $\lvert d_E \rvert \geq (\frac\pi4)^2(\frac{27}6)^2 > 12$。
:::

::: solution exr:ldif-upper-cyclotomic
$G^v$ 的阶在 $-1 < v \leq 0$ 时为 $p^{n - 1}(p - 1)$，在 $m - 1 < v \leq m$ 且 $1 \leq m \leq n$ 时为 $p^{n - m}$。此后它是 $1$。所以积分是
$$ 1 - \frac1{p^{n - 1}(p - 1)} + \sum_{m = 1}^n \Bigl( 1 - \frac1{p^{n - m}} \Bigr) = n + 1 - \frac1{p^{n - 1}(p - 1)} - \frac{p^n - 1}{p^{n - 1}(p - 1)} = n + 1 - \frac p{p - 1} . $$
这是 $n - \frac1{p - 1}$。乘以 $e = p^{n - 1}(p - 1)$。当 $p^n = 9$ 时我们得到 $3 \cdot (4 - 1) = 9$，当 $p^n = 16$ 时我们得到 $8 \cdot 3 = 24$。
:::

::: solution exr:ldif-bound-reached
1. 设 $\Pi$ 是 $x^e - \pi$ 的根，且 $L = K(\Pi)$。在 @eq:ldif-eisenstein 中，只有含 $i = e$ 的项是有限的，它是 $v_L(e) + e - 1$。
2. 设 $n = p^c$，且 $E = \mathbb{Q}(\sqrt[n]p)$。$x^n - p$ 的判别式是 $\pm n^np^{n - 1}$，除符号外它是 $p$ 的幂。所以 $E$ 在 $p$ 之外是非分歧的。该多项式是 Eisenstein 的，所以在 $p$ 上有一个位，由第1部分，其 $d = n - 1 + n \cdot c$。这是 $n(1 + c) - 1$，且 $c = \log_pn$。
3. 由 @thm:ldif-exponent，次数 $n$ 的最大指数是 $n(1 + v_p(n)) - 1$。它等于该界当且仅当 $v_p(n) = \lfloor \log_pn \rfloor$。设 $c$ 是这个数。那么 $p^c \mid n$ 且 $n < p^{c + 1}$。所以这些就是满足 $1 \leq a < p$ 和 $c \geq 0$ 的数 $n = ap^c$。
:::

::: solution exr:ldif-degree-p
1. 对于 $1 \leq i < p$，数 $i$ 是单位，所以含 $i$ 的项是 $p\,v_p(a_i) + i - 1$，且 $v_p(a_i) \geq 1$。含 $i = p$ 的项是 $2p - 1$。低于 $2p - 1$ 的项是 $v_p(a_i) = 1$ 的项。所以 $d \in \{p, p + 1, \dots, 2p - 1\}$。它们全部出现：$x^p + px^i + p$ 对 $1 \leq i \leq p - 1$ 给出 $p + i - 1$，$x^p - p$ 给出 $2p - 1$。
2. 次数为$p$的伽罗瓦扩张是循环扩张。如果它完全分歧，则只有一个断点$t \geq 1$，且$d = (p - 1)(t + 1)$。设$p$为奇数。当$t \geq 2$时，有$d \geq 3(p - 1) \geq 2p$，这太大了。因此$t = 1$且$d = 2p - 2$。这种情况出现在$\mathbb{Q}_p(\zeta_{p^2})$中次数为$p$的域。当$p = 2$时，每个二次扩张都是伽罗瓦扩张，且$d$是$2$或$3$。
:::

::: solution exr:ldif-s3
$E = \mathbb{Q}(\zeta_3, \sqrt[3]m)$的次数为$6$，且有三对复嵌入，因此$d_E < 0$。不整除$3m$的素数也不整除$x^3 - m$和$x^2 + x + 1$的判别式。因此它不分歧。

*$q \mid m$, $q \neq 3$.* $E$的完备化是$\mathbb{Q}_q(\sqrt[3]m)$的复合，其为次数为$3$的完全分岐域，与无分岐域$\mathbb{Q}_q(\zeta_3)$相乘。因此$e = 3$，该处是关于$d = 2$的 tame 处。所有在$q$之上的地方具有相同的数值，且$ef$之和为$6$。因此$f \cdot d$之和为$\frac63 \cdot 2 = 4$。

*$q = 3$。* 设$M = \mathbb{Q}_3(\sqrt[3]m)$。若$m \not\equiv \pm1 \pmod 9$，则$M$的次数为$3$；并且由@thm:ldif-pure的证明可知，$d(M/\mathbb{Q}_3)$在$3 \mid m$时为$5$，否则为$3$。完备化$L = M(\zeta_3)$包含$\mathbb{Q}_3(\zeta_3)$，且$e = 2$，因此$e(L/\mathbb{Q}_3) = 6$，并且只有一个位。$L/M$是驯分歧的，有$e = 2$。由塔的规则知$d(L/\mathbb{Q}_3) = 1 + 2d(M/\mathbb{Q}_3)$，它等于$11$或$7$。若$m \equiv \pm1 \pmod 9$，则$m$在$\mathbb{Q}_3$中是立方。所有完备化都是$\mathbb{Q}_3(\zeta_3)$，有$d = 1$和$f = 1$。共有三个，因此$a = 3$。

对于$m = 2$，得到$-3^7 \cdot 2^4$，如@ex:ldif-sextic。
:::

::: solution exr:ldif-noether
1. 由@thm:lunr-tame，$L = K(\Pi)$有素元$\Pi$，且$\Pi^e = \pi' \in K$。存在$G$的生成元$\sigma$，满足$\sigma(\Pi) = \zeta\Pi$，其中$\zeta \in K$的阶为$e$。设$y = 1 + \Pi + \dots + \Pi^{e - 1}$。则
$$ \sigma^i(y) = \sum_{j = 0}^{e - 1} \zeta^{ij}\Pi^j \quad \text{for } 0 \leq i < e . $$
$\Pi^j$是$\mathcal{O}_L$的一组基。因此必须证明$A = (\zeta^{ij})$的行列式是一个单位。设$B = (\zeta^{-jk})$。$AB$的元素$(i, k)$为$\sum_j \zeta^{(i - k)j}$。当$i = k$时，它为$e$，否则为$0$。因此$\det A \cdot \det B = e^e$。这是一个单位，因为$L/K$是驯分歧的，且两个因子都在$\mathcal{O}_K$中。
2. 写出$1 = \sum_\sigma a_\sigma\sigma(y)$，其中$a_\sigma \in \mathcal{O}_K$。若应用$\tau \in G$，左边不变。由于系数唯一，所有$a_\sigma$都等于同一个$a$。因此$1 = a\operatorname{Tr}_{L/K}(y)$，且$y$的迹是一个单位。故$\operatorname{Tr}_{L/K}(\mathcal{O}_L) = \mathcal{O}_K$，由@exr:ldif-trace知$L/K$是驯分歧的。
:::

::: solution exr:ldif-index
1. $g(X)$的判别式是$\det(\operatorname{Tr}(x^{i + j}))$，其中$0 \leq i, j < n$。在$\mathcal{O}_L$的基$w_1, \dots, w_n$下，这个矩阵是$MTM^{\mathsf T}$，其中$T = (\operatorname{Tr}(w_iw_j))$。因此$\operatorname{disc}g = (\det M)^2\det T$，且$\det T$生成$\mathfrak{d}_{L/K}$。
2. $x^2 - 5$的判别式是$20$，其赋值为$2$，且$\mathbb{Q}_2(\sqrt5)$无分歧。因此$j = 1$。缺少元素$\frac{1 + \sqrt5}2$。$x^3 - 12$的判别式的赋值为$4$，该域的指数为$2$。因此再次得到$j = 1$。缺少元素$\frac12\sqrt[3]{12}^{\,2}$，其赋值为$\frac43 - 1 = \frac13$。
:::

::: solution exr:ldif-conductors
1. 群 $G^v$仅在上断点处发生变化，且在断点本身仍为较大的群。因此，$v(\chi)$是一个断点或 $-1$。阿贝尔扩张的断点是整数，依据 @thm:lrmg-hasse-arf。
2. 当$-1 < v \leq v_1$时，$G^v$的阶为$p^2$；当$v_1 < v \leq v_2$时，阶为$p$。所以
$$ d(L/K) = p^2v_K(\mathfrak{D}_{L/K}) = (p^2 - 1)(v_1 + 1) + (p^2 - p)(v_2 - v_1) . $$
在$p^2$个同态中，有一个是平凡的；另有$p - 1$个在阶为$p$的子群上是平凡的，且有$c(\chi) = v_1 + 1$；还有$p^2 - p$个有$c(\chi) = v_2 + 1$。总和是$(p - 1)(v_1 + 1) + (p^2 - p)(v_2 + 1)$。若写成$v_2 + 1 = (v_1 + 1) + (v_2 - v_1)$，也是同一个数。
3. 由@prop:ldif-rules的第1部分，$v_K(\mathfrak{d}_{L/K}) = f \cdot d(L/K) = \lvert G \rvert \cdot v_K(\mathfrak{D}_{L/K})$。所以由@eq:ldif-upper
$$ v_K(\mathfrak{d}_{L/K}) = \int_{-1}^\infty \Bigl( \lvert G \rvert - \frac{\lvert G \rvert}{\lvert G^v \rvert} \Bigr) dv . $$
$\lvert G/G^v \rvert$计数的是在$G^v$上平凡的$\chi \in \hat G$的个数。因此被积函数是在$G^v$上非平凡的$\chi$的个数。对于$v > -1$，这些是具有$v \leq v(\chi)$的$\chi \neq 1$。每个对积分的贡献是$v(\chi) + 1 = c(\chi)$。
4. 这个群的阶为$6$，具有$\lvert G^0 \rvert = 6$和$\lvert G^1 \rvert = 3$。平凡$\chi$有$c = 0$。另一个$\chi$在$G^1$上是平凡的，具有$v(\chi) = 0$和$c(\chi) = 1$。其余四个具有$v(\chi) = 1$和$c(\chi) = 2$。总和为$1 + 8 = 9$。
:::

::: solution exr:ldif-compute-cubic
$\mathbb{Z}$上首一三次多项式在$\mathbb{Q}$上不可约，当且仅当$d$的因数都不是它的根。在$198$个多项式中，有$159$个不可约。其中$132$个满足$\operatorname{disc}h = d_E$，且$\mathbb{Z}[x]/(h)$是整数环。其余$27$个的商$\operatorname{disc}h/d_E$是平方$j^2$，指数为$j$：$21$个多项式为$2$，$4$个为$3$，$4$和$5$各出现一次。

有$114$个不同的判别式。那些具有$\lvert d_E \rvert \leq 100$的是
$$ -23, \quad -31, \quad -44, \quad 49, \quad -59, \quad -76, \quad 81, \quad -83, \quad -87 . $$
它们都是模 $4$的 $0$ 或 $1$，正如斯蒂克尔伯格定理所述。平方数 $49$ 和 $81$ 属于循环域，在 $\mathbb{Q}(\zeta_7)$ 和 $\mathbb{Q}(\zeta_9)$ 中。
:::

::: solution exr:ldif-lean-gaussian
```lean
import Mathlib.RingTheory.DedekindDomain.Different
import Mathlib.NumberTheory.NumberField.Basic
import Mathlib.Tactic.LinearCombination

open Polynomial NumberField

theorem two_mem_different (L : Type*) [Field L] [NumberField L] (x : 𝓞 L)
    (hx : Algebra.adjoin ℚ {(x : L)} = ⊤) (hm : minpoly ℤ x = X ^ 2 + 1) :
    (2 : 𝓞 L) ∈ differentIdeal ℤ (𝓞 L) := by
  have h := aeval_derivative_mem_differentIdeal ℤ ℚ L x hx
  have hr : x ^ 2 + 1 = 0 := by
    have := minpoly.aeval ℤ x
    rw [hm] at this
    simpa using this
  have hd : derivative (X ^ 2 + 1 : ℤ[X]) = X + X := by simp [two_mul]
  rw [hm, hd, map_add, aeval_X, ← two_mul] at h
  have h3 := Ideal.mul_mem_left _ (-x) h
  have h4 : -x * (2 * x) = 2 := by linear_combination (-2) * hr
  rwa [h4] at h3
```

$X^2 + 1$的导数是$2X$，因此Mathlib中的定理说明$2x$属于差。$-x \cdot 2x = 2$，因为$x^2 = -1$。理想包含其元素的全部倍数。
:::
