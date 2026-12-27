---
title: 练习
---

::: exercise exr:rsb-list25 {level=1}
列出$\operatorname{RS}_5[4, 2]$的25个码字及其对应的点$1, 2, 3, 4$。其中有多少个码字的权值为3，有多少个码字的权值为4？
:::

::: exercise exr:rsb-defining-157 {level=1}
求@ex:rsb-fifteen中$[15, 7, 5]$码的定义集和校验多项式。用BCH界对其中偶权码字构成的子码，能给出多大的距离？
:::

::: exercise exr:rsb-bytes {level=1}
将$\operatorname{RS}_{256}[255, 223]$的每一字节表示为8位。这是与平凡$[8, 8, 1]$码的拼接。求该二进制码的参数及距离界。若每个字节被解码为一个字母，在最佳情况下最多能纠正多少个错误位？
:::

::: exercise exr:rsb-depth {level=1}
一个信道最多会突发100个错误字节。对于$\operatorname{RS}_{256}[255, 223]$，若交织后的每个码块中最多只有一个突发，我们需要多少深度的交织？深度8能允许的最大突发长度是多少？
:::

::: exercise exr:rsb-shorten {level=2}
设$2 \le k \le n$，设$C$为长度$n$、维数$k$的GRS码。在最后一个位置上缩短$C$（@def:hgol-shortened）。证明所得结果是长度$n - 1$、维数$k - 1$的GRS码，并求出它的点和乘子。由此推出：缩短$\operatorname{RS}_{256}[255, 251]$得到的码$[28, 24]$和$[32, 28]$的最小距离为5。
:::

::: exercise exr:rsb-other-run {level=2}
设$q \ge 3$，$n = q - 1$，$1 \le k < n$，$b \in \mathbb{Z}$，且设$\alpha$生成$\mathbb{F}_q^\times$。证明：长度为$n$、零点为$\alpha^b, \alpha^{b+1}, \dots, \alpha^{b+n-k-1}$的循环码是维数为$k$的GRS码，其点为$\alpha^i$，乘子为$\alpha^{-i(b-1)}$，其中$0 \le i < n$。
:::

::: exercise exr:rsb-ternary {level=2}
设$m$为$q$模$n$的阶。证明：$\mathbb{F}_q$上满足$b = 1$、设计距离为$\delta \le n$的BCH码，其维数至少为
$$ n - m \Bigl( \delta - 1 - \Bigl\lfloor \frac{\delta - 1}{q} \Bigr\rfloor \Bigr) . $$
对$q = 3$、$n = 26$和$\delta = 5$分别计算两边的值。
:::

::: exercise exr:rsb-simplex-concat {level=2}
1. 假设内码的所有非零码字都有相同的重量$d$。证明拼接码的最小距离恰好为$dD$。求外码取$\operatorname{RS}_8[7, k]$、内码取二进制$[7, 3, 4]$单纯码时的参数。
2. 设$\mathbb{F}_4 = \{0, 1, \omega, \omega^2\}$，外码为$\{(a, \omega a, \omega^2 a) : a \in \mathbb{F}_4\}$，内码为$\mathbb{F}_2$上的平凡$[2, 2, 1]$码。证明最小距离大于$dD$。
:::

::: exercise exr:rsb-interleaved-cyclic {level=2}
设$C$为长度为$n$的循环码，其生成多项式为$g(x)$。证明$C$的深度为$I$的交织码是长度为$In$的循环码，其生成多项式为$g(x^I)$。
:::

::: exercise exr:rsb-lean {level=2 lean=true}
在 Lean 4 和 Mathlib 中，设$F$为一个域，$a$为从`Fin n`到$F$的单射。证明：$F$上的多项式$p$若对所有$i$和`p.natDegree < n`都满足$p(a_i) = 0$，则该多项式为零。使用`Polynomial.eq_zero_of_natDegree_lt_card_of_eval_eq_zero`。如何由此推出@thm:rsb-rs-mds？
:::

::: exercise exr:rsb-self-dual {level=3}
设$q$为2的幂，设$n = 2k \le q$，且$k \ge 1$。证明：对任意互不相同的点$\alpha_1, \dots, \alpha_n \in \mathbb{F}_q$，恰好有一种取法选取非零乘子$v_i$，使$v_i = u_i$在@thm:rsb-grs-dual中成立。于是维数为$k$的GRS码是自对偶的。当$n = q$时，这是哪个码？
:::

::: exercise exr:rsb-bch-step {level=3}
设$\gcd(n, q) = 1$，设$C \ne \{0\}$为长度为$n$、在$\mathbb{F}_q$上的循环码，其定义集为$T$，且$a$与$n$互素。

1. 假设$T$模$n$包含$b, b + a, \dots, b + (\delta - 2)a$，其中$2 \le \delta \le n$。证明$C$的最小距离至少为$\delta$。
2. 设$C$为长度为17的二元循环码，$T = \{1, 2, 4, 8, 9, 13, 15, 16\}$。步骤1和步骤3分别给出哪些界？
3. 利用偶重量的码字证明该码满足$d \ge 5$。
:::

::: exercise exr:rsb-delsarte-bch {level=3}
设$n = 2^m - 1$，设$\alpha$生成$\mathbb{F}_{2^m}^\times$，且设$2t + 1 \le n$与$t \ge 1$。设$C$为长度为$n$、设计距离为$2t + 1$的二元BCH码。

1. 证明$C^{\perp}$由形如$(\operatorname{Tr} f(\alpha^i))_{0 \le i < n}$的码字组成，其中$f = a_1 x + a_3 x^3 + \dots + a_{2t-1} x^{2t-1}$，且$a_j \in \mathbb{F}_{2^m}$。
2. 证明：当$t = 1$时，$C^{\perp}$的所有非零码字重量均为$2^{m-1}$。
3. 当$m = 4$、$t = 3$时，有$2^{12}$个多项式$f$，但$C^{\perp}$只有$2^{10}$个码字。求出使码字为0的多项式$f$。
:::

::: exercise exr:rsb-wozencraft {level=3}
取$N = 2^m - 1$和$0 < \omega < 1/2$，并取@eq:rsb-wozencraft的内码。

1. 在$N$个内码中，至多有$2^{2m h(\omega)}$个含有重量至多为$2m\omega$的非零码字。
2. 设 $0 < R < 1/2$ 和 $K = \lceil 2RN \rceil < N$。证明对于外码为 $\operatorname{RS}_{2^m}[N, K]$ 的码，成立 @prop:rsb-justesen。
:::

::: exercise exr:rsb-compute-bch {level=3 compute=true}
用@alg:rsb-bch计算所有长度为15和31、且$b = 1$的二元BCH码的维数$k$和最小距离$d$。设计距离取哪些值时$d = \delta$？再找一个长度为15的循环码，它不等于$\{0\}$，且其最长指数链给出的界小于$d$。
:::

::: exercise exr:rsb-paper {level=4 source=reedsolomon1960}
里德和所罗门提出了一种投票式解码器。接收方从接收字$y$中任取$k$个位置，找出经过这$k$个值、次数小于$k$的多项式，并给该多项式投一票。得票最多的多项式胜出。

1. 设$f$为消息，$y$中有$e$个错误。证明$f$至少得到$\binom{n - e}{k}$票，而其他任何多项式至多得到$\binom{e + k - 1}{k}$票。
2. 由此推出：当$e \le (n - k)/2$时，投票结果正确。
3. 数出$n = 15$和$k = 5$的集合，以及$n = 255$和$k = 223$的集合。这说明这种方法是怎样的？
4. 在论文中，找出作者使用的点，以及他们得到的长度和字母。
:::
