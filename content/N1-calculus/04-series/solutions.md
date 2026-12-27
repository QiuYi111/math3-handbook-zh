---
title: 答案与解法
---

## 自测

::: answer chk:ser-partial-sums
1. $s_1 = -\tfrac13$，$s_2 = -\tfrac29$，$s_3 = -\tfrac{7}{27}$，$s_4 = -\tfrac{20}{81}$。该级数是公比$r = -\tfrac13$的等比级数的$-\tfrac13$倍，因此其和为$-\tfrac13 \cdot \frac{1}{1 + 1/3} = -\tfrac14$。
2. $0.\overline{7} = \tfrac{7}{10} \cdot \frac{1}{1 - 1/10} = \tfrac79$. $0.1\overline{2} = \tfrac{1}{10} + \tfrac{2}{100} \cdot \frac{1}{1 - 1/10} = \tfrac{1}{10} + \tfrac{2}{90} = \tfrac{11}{90}$.
3. $a_1 = s_1 = 1$。当$n \ge 2$时，$a_n = s_n - s_{n-1} = \frac{2}{n - 1} - \frac{2}{n} = \frac{2}{n(n - 1)}$。和为$\lim s_n = 3$。
:::

::: answer chk:ser-terms-to-zero
1. 第一个：各项趋于$\tfrac12$。第三个：各项依次接近$1$和$-1$，因此不趋于0。对于$\sum 1/\sqrt n$，各项趋于0，命题不予说明（该级数由@ex:ser-comparison可知发散）。
2. 当$k = 10$时，$s_{2^k} \ge 1 + k/2 \ge 6$，所以$n = 1024$可行。
3. 这一块有$n$项，每项至多为$\frac{1}{n + 1} < \frac1n$，所以它小于1。
:::

::: answer chk:ser-nonnegative
1. $\frac{1}{n^2 + 5} \le \frac{1}{n^2}$：收敛。$\frac{n}{n^2 + 1} \ge \frac{n}{2n^2} = \frac{1}{2n}$：发散。当$n \ge 1$时，$3^n - 2 \ge 3^{n-1}$，所以$\frac{1}{3^n - 2} \le \frac{1}{3^{n-1}}$：收敛。
2. $\sum_{j \ge 0} 2^j \cdot 2^{-3j/2} = \sum_{j \ge 0} (2^{-1/2})^j = \frac{1}{1 - 1/\sqrt2} = 2 + \sqrt 2$.
3. 对于$p > 0$，$\frac{n}{n^p + 1}$与$\frac{1}{n^{p-1}}$的比值为$\frac{n^p}{n^p + 1} \to 1$，因此该级数与指数为$p - 1$的$p$级数行为相同，当且仅当$p > 2$时收敛。对于$p \le 0$，各项不趋于0。
:::

::: answer chk:ser-ratio-root
1. $\frac{(n + 1)^2/2^{n+1}}{n^2/2^n} = \frac12 (1 + \frac1n)^2 \to \tfrac12$: 收敛。$\frac{3}{n + 1} \to 0$: 收敛。$\frac{n + 1}{2} \to \infty$: 发散。
2. $\frac{2n}{3n + 1} \to \tfrac23 < 1$: 收敛。
3. 误差界是$\frac{1/2^{n+1}}{1/2} = \frac{1}{2^n}$，对$n = 10$首先至多为$10^{-3}$。
:::

::: answer chk:ser-alternating
1. 是。各项递减：$\frac{n + 1}{(n + 1)^2 + 1} \le \frac{n}{n^2 + 1}$等价于$(n + 1)(n^2 + 1) \le n(n^2 + 2n + 2)$，也就是$1 \le n^2 + n$。它们趋于0，因此判别法适用。
2. 我们需要$\frac{1}{n + 1} \le 5 \times 10^{-3}$，所以$n = 199$。由于$n$是奇数，$s_{199}$高于$\ln 2$：奇数项部分和递减，趋于该和。
3. 是的，符号交替。但各项的大小$\frac{n + 1}{n}$趋于1，因此由@prop:ser-terms-to-zero可知该级数发散。
:::

::: answer chk:ser-absolute
1. $\sum \frac{(-1)^n}{n^{3/2}}$绝对收敛（$p = \tfrac32$）。$\sum \frac{(-1)^n}{2n + 1}$条件收敛：交错级数判别法适用，而$\sum \frac{1}{2n + 1}$通过与$\sum \frac1n$作极限比较可知发散。$\sum \frac{(-1)^n n}{n + 1}$发散，因为其各项不趋于0。
2. 每三个一组，分别是$(1, -\tfrac12, -\tfrac14)$、$(\tfrac13, -\tfrac16, -\tfrac18)$、$(\tfrac15, -\tfrac1{10}, -\tfrac1{12})$。第10项是第四组的首项$\tfrac17$。
3. 不能。级数绝对收敛，因此由@prop:ser-rearrange-absolute可知，每种重排都有其和。由@thm:alternating-series-test可知，这个和在$s_1 = -1$与$s_2 = -\tfrac34$之间，所以它不是5。
:::

::: answer chk:ser-cauchy-product
1. $c_0 = a_0 b_0$, $c_1 = a_0 b_1 + a_1 b_0$, $c_2 = a_0 b_2 + a_1 b_1 + a_2 b_0$, $c_3 = a_0 b_3 + a_1 b_2 + a_2 b_1 + a_3 b_0$.
2. $c_n = \sum_{k=0}^n x^k (-x)^{n-k} = x^n \sum_{k=0}^n (-1)^{n-k}$，当$n$为偶数时它是$x^n$，当$n$为奇数时它是0。因此乘积为$1 + x^2 + x^4 + \cdots = \frac{1}{1 - x^2}$，它等于$\frac{1}{1 - x} \cdot \frac{1}{1 + x}$。
3. 与$i, j \le 4$和$i + j \ge 5$组合：正方形有25个点，三角形有15个，所以是10个。
:::

## 练习题

::: solution exr:ser-first-partial-sums
$s_1 = 0.75$，$s_2 = 0.9375$，$s_3 = 0.984375$，$s_4 = 0.99609375$。由@prop:ser-geometric可知，$s_n = \frac34 \cdot \frac{1 - (1/4)^n}{1 - 1/4} = 1 - \frac{1}{4^n}$，和为1。$s_n > 0.999$即$4^n > 1000$，因此$n \ge 5$。
:::

::: solution exr:ser-decide-basic
1. 发散：各项趋于$\tfrac13$（@prop:ser-terms-to-zero）。
2. 收敛：$\frac{1}{n^2 + n + 1} \le \frac{1}{n^2}$（@thm:comparison-test）。
3. 收敛：公比为$r = \tfrac12$的等比级数；和为5。
4. 发散：公比为$p = \tfrac13 \le 1$的$p$级数（@prop:p-series）。
5. 收敛：$\frac{n + 1}{n^3} \big/ \frac{1}{n^2} = \frac{n + 1}{n} \to 1$，因此与$\sum \frac1{n^2}$作极限比较。
:::

::: solution exr:ser-ratio-basic
$\frac{(n + 1)^3 / 3^{n+1}}{n^3 / 3^n} = \frac13 \bigl(1 + \frac1n\bigr)^3 \to \tfrac13$：收敛。$\frac{4^{n+1}/(n + 1)!}{4^n/n!} = \frac{4}{n + 1} \to 0$：收敛。$\frac{(n + 1)!/10^{n+1}}{n!/10^n} = \frac{n + 1}{10} \to \infty$：发散。该判别法对这三种情况都能判定。
:::

::: solution exr:ser-alternating-basic
各项$a_n = \frac{1}{2n - 1}$递减且趋于0，所以由@thm:alternating-series-test可知级数收敛。前$n$项的误差至多为$\frac{1}{2n + 1}$；当$2n + 1 \ge 100$时，即$n \ge 50$时，它至多为$10^{-2}$。因此50项就够了。
:::

::: solution exr:ser-abs-cond
1. 条件收敛：交错级数判别法适用，而$\sum \frac{1}{\sqrt n}$发散。
2. 绝对收敛：$\sum \frac{1}{n^3}$收敛。
3. 条件收敛。各项的大小$\frac{n}{n^2 + 1}$递减（@chk:ser-alternating）且趋于0，而$\sum \frac{n}{n^2 + 1}$通过与$\sum \frac1n$作极限比较可知发散。
4. 发散：$\frac{2^n}{n^2} \to \infty$（比值为$2\bigl(\frac{n}{n + 1}\bigr)^2 \to 2$），所以各项不趋于0。
:::

::: solution exr:ser-telescoping-two
$\frac{1}{n(n + 2)} = \frac12\bigl(\frac1n - \frac1{n + 2}\bigr)$，所以$A = \tfrac12$，$B = -\tfrac12$。在部分和中，每个满足$k \ge 3$的$-\frac{1}{k}$都抵消了往前两处的项$+\frac1k$，并且
$$ s_n = \frac12\Bigl(1 + \frac12 - \frac{1}{n + 1} - \frac{1}{n + 2}\Bigr) \to \frac34 . $$
:::

::: solution exr:ser-nth-root-n
因为$n \ge 1$，$\sqrt[n]{n} \ge 1$，所以$h_n \ge 0$。二项式展开的各项都非负，因此当$n \ge 2$时
$$ n = (1 + h_n)^n \ge \binom{n}{2} h_n^2 = \frac{n(n - 1)}{2} h_n^2 . $$
所以$h_n^2 \le \frac{2}{n - 1}$。给定$\varepsilon > 0$，取$N > 1 + 2/\varepsilon^2$；当$n \ge N$时得到$h_n^2 < \varepsilon^2$，所以$0 \le h_n < \varepsilon$。因此$h_n \to 0$，且$\sqrt[n]{n} \to 1$。
:::

::: solution exr:ser-limit-comparison
1. 发散。该级数逐项相消：$s_n = \sqrt{n + 1} - 1 \to \infty$。
2. 收敛。$\sqrt{n + 1} - \sqrt n = \frac{1}{\sqrt{n + 1} + \sqrt n} \le \frac{1}{2\sqrt n}$，因此各项至多为$\frac{1}{2n^{3/2}}$，且$p = \tfrac32 > 1$。
3. 发散。由@exr:ser-nth-root-n可得$\frac{1}{n^{1 + 1/n}} \big/ \frac1n = \frac{1}{\sqrt[n]{n}} \to 1$，因此可与调和级数作极限比较。指数$1 + 1/n$虽然大于1，但太接近1了。
:::

::: solution exr:ser-condensation-log
当$n \ge 2$时，各项$a_n = \frac{1}{n \ln n}$为正且递减，因为$n \ln n$递增。压缩判别法需要一个从$n = 1$开始的级数；令$a_1 = a_2$，这既不改变收敛性（@prop:ser-tail），也不改变递减性。压缩后的各项当$k \ge 1$时为$2^k a_{2^k} = \frac{2^k}{2^k \cdot k \ln 2} = \frac{1}{\ln 2} \cdot \frac1k$，是调和级数的倍数，它发散。对于$a_n = \frac{1}{n (\ln n)^2}$，压缩后的各项为$\frac{1}{(\ln 2)^2} \cdot \frac{1}{k^2}$，而$\sum \frac{1}{k^2}$收敛。因此第一个级数发散，第二个级数收敛。
:::

::: solution exr:ser-brackets
$\sum b_k$的部分和是$B_k = b_1 + \dots + b_k = s_{n_k}$。所以$(B_k)$是$(s_n)$的子列（@def:subsequence），而收敛数列的子列有相同的极限。因此$B_k \to L$。逆命题不成立：$(1 - 1) + (1 - 1) + \cdots$的各项都是0，和为0，但$1 - 1 + 1 - \cdots$发散（@ex:ser-grandi）。
:::

::: solution exr:ser-error-compute
1. 各项为$a(k) = \frac{1}{2k - 1}$，程序在第一个满足$\frac{1}{2n + 1} \le$容差的$n$处停止。

| 容差 | $n$ | $s_n$ | 误差界 | 真实误差 |
|---|---|---|---|---|
| $10^{-2}$ | 50 | 0.78039866 | $9.9 \times 10^{-3}$ | $5.0 \times 10^{-3}$ |
| $10^{-4}$ | 5000 | 0.78534816 | $1.0 \times 10^{-4}$ | $5.0 \times 10^{-5}$ |
| $10^{-6}$ | 500000 | 0.78539766 | $1.0 \times 10^{-6}$ | $5.0 \times 10^{-7}$ |

与$\ln 2$类似，真实误差约为误差界的一半，每多求一位小数，所需项数就变成原来的十倍。

2. 对于$a_n = \frac{1}{n^2 2^n}$，对每个$n \ge 1$都有$\frac{a_{n+1}}{a_n} = \frac12 \bigl(\frac{n}{n + 1}\bigr)^2 \le \frac12$，所以$q = \tfrac12$和$m = 1$适用。程序在$n = 24$处停止，此时$s = 0.582240526376$，误差界为$9.5 \times 10^{-11}$。（和是$0.5822405264650\ldots$，所以真实误差为$8.9 \times 10^{-11}$；这里误差界是紧的，因为比值接近$\tfrac12$。）
:::

::: solution exr:ser-mertens-check
$c_n = \sum_{k=0}^n \frac{(-1)^k}{k + 1} \cdot \frac{1}{2^{n-k}}$。前几项是$c_0 = 1$，$c_1 = 0$，$c_2 = \tfrac13$，$c_3 = -\tfrac1{12}$。程序给出$C_{10} = 1.413832$，$C_{100} = 1.389568$和$C_{1000} = 1.386627$，它们接近$2 \ln 2 = 1.386294$。项$c_n$只按常数乘以$\frac1n$的速度减小（例如$c_{1000} \approx 0.00067$），所以收敛很慢。@thm:cauchy-product不适用，因为$\sum a_n$只是条件收敛。梅滕斯定理（@rem:ser-mertens）适用，因为$\sum b_n$绝对收敛。
:::

::: hint exr:ser-root-stronger
1. $\frac{a_{n+1}}{a_n} = 2^{-1 - 2(-1)^n}$，对于偶数$n$为$\tfrac18$，对于奇数$n$为$2$。根为$2^{-1 + (-1)^n/n}$。该级数收敛，例如通过与$\sum 2 \cdot 2^{-n}$比较可得。2. 对于$0 < \varepsilon < q$，存在一个$N$，使得当$k \ge N$时有$q - \varepsilon < a_{k+1}/a_k < q + \varepsilon$，因此当$n > N$时有$a_N (q - \varepsilon)^{n-N} < a_n < a_N (q + \varepsilon)^{n-N}$。取$n$次根，并利用$\sqrt[n]{c} \to 1$对一切$c > 0$成立。
:::

::: hint exr:ser-rearrange-infinity
取正项$1, \tfrac13, \tfrac15, \dots$直到和超过1，然后取一项负值，再取正项直到和超过2，接着取下一项负值，依此类推。每一阶段都会结束，因为$\sum \frac{1}{2k - 1} = \infty$。当和超过$k$后，它永远不会低于$k - \tfrac12$。
:::

::: hint exr:ser-pos-neg-parts
$0 \le a_n^{\pm} \le |a_n|$通过比较给出一个方向，$|a_n| = a_n^+ + a_n^-$给出另一个方向。最后一部分，$a_n^+ = a_n + a_n^-$和$a_n^- = a_n^+ - a_n$；若两个级数中的一个收敛，则另一个也收敛，于是$\sum |a_n|$会收敛。
:::

::: hint exr:ser-sqrt-terms
对于实数 $x, y$, $xy \le \frac12 (x^2 + y^2)$, 因为 $(x - y)^2 \ge 0$。将其应用于 $x = \sqrt{a_n}$ 和 $y = \frac1n$。以例子来看，取 $a_n = \frac{1}{n^2}$。
:::

::: hint exr:ser-n-an
对于从$\lfloor n/2 \rfloor + 1$到$n$的项块，利用每一项至少为$a_n$，因此该项块至少为$\frac{n}{2} a_n$。由@prop:ser-cauchy可知，该项块趋于0。在例子中，令$a_n = \frac1n$当$n$是平方数时，否则令$a_n = \frac{1}{n^2}$。
:::

::: hint exr:ser-primes
1. 至多$N/p$个数$1, \dots, N$是$p$的倍数，因此至多$\sum_{i > k} N/p_i < N/2$个含大的质因数。2. $m \le \sqrt N$至多有$\sqrt N$种取值；而$r$由它含有哪些小质因数（共$k$个）决定，因此共有$2^k$种。3. 取$N = 2^{2k + 2}$，则$2^k \sqrt N = N/2$。第1、2部分合计计数不到$N$个数，但1到$N$的每个数都被计数了。
:::
