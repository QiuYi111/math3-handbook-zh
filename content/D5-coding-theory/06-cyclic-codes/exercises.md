---
title: 练习
---

::: exercise exr:cycc-length-nine {level=1}
利用模 9 的 2-分圆陪集，列出所有长度为 9 的二元循环码的生成多项式和维数。
:::

::: exercise exr:cycc-sum-zero {level=1}
证明由$\mathbb{F}_q^n$中满足$c_0 + \dots + c_{n-1} = 0$的所有码字组成的码是循环码，其生成多项式为$x - 1$。求出它的校验多项式和它的对偶码。对于哪些$q$和$n$，它包含码字$11 \dots 1$？
:::

::: exercise exr:cycc-other-seven {level=1}
设$C$是长度为 7 的二元循环码，生成多项式为$g = 1 + x^2 + x^3$。求它的校验多项式，以及由@thm:cycc-dual得到的校验矩阵，还要求出末四个字母为$1100$的码字。
:::

::: exercise exr:cycc-smallest {level=2}
设$c$是$\mathbb{F}_q$上长度为$n$的码字。证明包含$c$的最小循环码的生成多项式是$\gcd(c(x), x^n - 1)$。求包含$1111000$的长度为 7 的最小二元循环码。
:::

::: exercise exr:cycc-lattice {level=2}
设$C_1$和$C_2$是长度为$n$、在$\mathbb{F}_q$上的循环码，其生成多项式分别为$g_1$和$g_2$。证明$C_1 \cap C_2$和$C_1 + C_2$是循环码，并求出它们的生成多项式。对于$\gcd(n, q) = 1$，求$C_1 \cap C_2$的生成幂等元。
:::

::: exercise exr:cycc-dual-zeros {level=2}
设$\gcd(n, q) = 1$，并设$C$是$\mathbb{F}_q$上长度为$n$的循环码，定义集为$T$。证明$C^{\perp}$的定义集是$\{ -j : j \notin T \}$。由此推出，$C \subseteq C^{\perp}$当且仅当每个$j$或其相反数$-j$属于$T$；并推出这种长度没有自对偶循环码。
:::

::: exercise exr:cycc-four-codes {level=2}
设$n \ge 2$且$\gcd(n, q) = 1$。证明：$\mathbb{F}_q$上长度为$n$的循环码恰有四个，当且仅当$n$是质数且$q$生成群$(\mathbb{Z}/n\mathbb{Z})^\times$。当$q = 2$时，哪些质数$n < 20$会发生这种情况？
:::

::: exercise exr:cycc-crc16 {level=2}
用16位进行的校验，是在$\mathbb{F}_2$上使用$g = x^{16} + x^{12} + x^5 + 1$。`TestCRC`发现$x$模$g$的阶是$32767$。

1. 证明$x + 1$整除$g$。由此得出：对任意长度的块，奇数个错误都能被检测到。
2. 证明在至多$32767$位的块中能检测出两个错误，并举出一个$32768$位的、含两个错误却检测不出的例子。
3. 对于长度为17、起点给定的突发错误，有多大比例检测不到？
:::

::: exercise exr:cycc-hamming-q {level=2}
设$r \ge 2$，$n = (q^r - 1)/(q - 1)$，且$\gcd(r, q - 1) = 1$。设$\beta$生成$\mathbb{F}_{q^r}^\times$，设$\alpha = \beta^{q-1}$。证明$\gcd(n, q - 1) = 1$。再证明$1, \alpha, \dots, \alpha^{n-1}$中任意两个元素在$\mathbb{F}_q$上不成比例。由此推出：$\operatorname{Ham}(r, q)$等价于定义集为$K_1$的循环码。
:::

::: exercise exr:cycc-repeated {level=2}
设$n = 2^a$，其中$a \ge 1$、$q = 2$。

1. 列出长度为$n$的二进制循环码，并证明任意两个这样的码中，一个包含另一个。
2. 证明具有$g = (1 + x)^{n/2}$的码包含形式为$(u, u)$且满足$u \in \mathbb{F}_2^{n/2}$的字。
3. 证明对任意的 $f \in R_n$ 都有 $f^n = f(1)$。推导出 0 和 1 是 $R_n$ 中唯一的幂等元。哪些循环码包含类似于 @thm:cycc-idempotent 的 $e$ 元素？
:::

::: exercise exr:cycc-idempotent-power {level=3}
证明@thm:cycc-idempotent无需使用欧几里得算法。设$\gcd(n, q) = 1$，设$m$为$q$对模$n$的阶，设$g$为$C$的生成多项式。利用@prop:cycc-crt说明在$R_n$中计算出的$e = g^{q^m - 1}$具有定理所述的所有性质。验证其在$n = 7$和$g = 1 + x + x^3$中的情形。
:::

::: exercise exr:cycc-perfect-differences {level=3}
在@thm:cycc-square-root中令$p \equiv 3 \pmod 4$，并假设$p = d^2 - d + 1$。令$c$为一个重量为$d$的码字，令$B$为其 1 所在位置的集合。证明模$p$的每个非零剩余恰好是$B \times B$中唯一一对$(i, i')$的$i - i'$。
:::

::: exercise exr:cycc-burst-correct {level=3}
设$C$为一个循环$[n, k]_q$码，满足$k \ge 1$。假设长度不超过$b$的突发错误的syndrome均不为0且互不相同，因此$C$能纠正这些错误。证明$n - k \ge 2b$。然后通过程序验证长度为15的二元循环码满足$g = 1 + x^3 + x^4 + x^5 + x^6$，可纠正所有长度不超过3的突发错误。
:::

::: exercise exr:cycc-qr-self-dual {level=4 source=huffmanpless2003}
设$C$是长度为$p$的素数的二元二次剩余码，其定义集为$Q$。

1. 设 $p \equiv 7 \pmod 8$。证明 $C^{\perp}$是 $C$中偶权码字的子码，且扩展码 $\widehat{C}$是自对偶的。
2. 设$p$不变。证明$\widehat{C}$的所有重量都能被4整除。由此得出：$C$的最小距离模4余3；当$p = 47$时，这个最小距离至少是11。
3. 设 $p \equiv 1 \pmod 8$。证明 $C^{\perp}$是另一个二次剩余码中偶重量码的子码。
:::

::: exercise exr:cycc-qr-weights {level=3 compute=true}
用@alg:cycc-qr计算长度为$p = 7$、参数为$17$、$23$和$31$的二元二次剩余码中每种重量为$w$的码字个数$A_w$。验证$1 \le i \le (p-1)/2$是否满足$(p + 1 - 2i) A_{2i-1} = 2i A_{2i}$。然后从@prop:cycc-gleason-prange推导出该等式。
:::

::: exercise exr:cycc-lean-factor {level=2 lean=true}
在 Lean 4 中使用 Mathlib，证明 $x^7 - 1 = (x + 1)(x^3 + x + 1)(x^3 + x^2 + 1)$在`Polynomial (ZMod 2)`中成立。首先证明 $2 = 0$在此环中成立。
:::
