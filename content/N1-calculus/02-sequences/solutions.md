---
title: 答案与解法
---

## 自我检测

::: answer chk:seq-sequences
1. $-\tfrac12, \tfrac23, -\tfrac34, \tfrac45, -\tfrac56$.
2. $c_2 = 4 - 4 + 2 = 2$。这个规则把 2 映到 2，所以数列是常数列：$c_3 = c_{10} = 2$。
3. 例如 $0, 1, 0, 1, \dots$ 和 $0, 1, 1, 1, \dots$。
:::

::: answer chk:seq-limit-definition
1. $\lvert a_n - 2 \rvert = 1/(n + 1)$，且$1/(n + 1) < 0.02$表示$n + 1 > 50$。因此$N = 50$。
2. $\lvert (n - 1)/(2n) - \tfrac12 \rvert = 1/(2n)$。给定$\varepsilon > 0$，取$N > 1/(2\varepsilon)$；那么当$n \ge N$时，$1/(2n) < \varepsilon$。
3. 存在一个$\varepsilon > 0$，使得对每一个$N$，都存在一个$n \ge N$满足$\lvert a_n \rvert \ge \varepsilon$。对$a_n = 1 + 1/n$取$\varepsilon = 1$：每一项都有$\lvert a_n \rvert > 1$。
:::

::: answer chk:seq-unique-bounded
1. 极限的定义仅涉及$\varepsilon > 0$。允许选择$\varepsilon = \lvert L - M \rvert / 2$，因为$L \ne M$使其为正数。
2. $\lvert a_n - \tfrac12 \rvert = 21/(2(2n - 1))$小于1，对于$n \ge 6$而言。对于$n \ge 6$，我们得到$\lvert a_n \rvert < \tfrac32$。前五项为$11, 4, 2.6, 2, 1.67$，因此$M = 11$成立。
3. 例如 $0, 1, 2, 0, 1, 2, \dots$。
:::

::: answer chk:seq-limit-algebra
1. $\tfrac25$和$0$。
2. $(4 + 1)/(2 + 1) = \tfrac53$。第3部分给出$a_n^2 \to 4$，第1部分给出分子和分母的极限，第4部分给出商的极限，因为分母趋于$3 \ne 0$。
3. $a_n = b_n = (-1)^n$。两者都发散，但$a_n b_n = 1$。
:::

::: answer chk:seq-limits-order
1. $0 \le a \le \tfrac12$，由@prop:limit-preserves-le应用两次得到。
2. $(n - 1)/(n + 1) \le a_n \le (n + 1)/(n + 1) = 1$，两个界限都趋于 1。所以极限是 1。
3. 例如 $a_n = 0$ 和 $b_n = 1/n$。
:::

::: answer chk:seq-standard-limits
1. $(2^n + 3^n)/4^n = (1/2)^n + (3/4)^n \to 0$。除以$5^n$：$(1 + n/5^n)/(1 - n/5^n) \to 1$，由@prop:seq-power-over-exp。
2. $0.9 = 1/(1 + h)$，其中$h = 1/9$，所以$0.9^n < 1/(nh) = 9/n$。当$n > 900$时，它小于$0.01$，所以$N = 901$成立。最小的$N$是 44。
3. 当$n = 10$时：$n^3 = 1000$，而$1.5^{10} \approx 57.7$。当$n = 30$时：$n^3 = 27000$，而$1.5^{30} \approx 191751$。幂$1.5^n$从$n = 24$起领先，并一直领先。
:::

::: answer chk:seq-infinity
1. 当$n \ge 11$时，有$n - 10 \ge 1$，所以$n^2 - 10n = n(n - 10) \ge n$。给定$M$，取$N > \max(11, M)$。
2. $a_n = n + (-1)^n$，$b_n = n$。于是$a_n - b_n = (-1)^n$。
3. 各项是$1, 0, -3, 0, 5, 0, -7, \dots$。这个数列无界，但并不趋于无穷：它有无穷多项等于 0。
:::

## 练习题

::: solution exr:seq-rational-limits
1. $(3 - 1/n)/(2 + 5/n^2) \to \tfrac32$.
2. $(1/n + 1/n^2)/(1 + 1/n^2) \to 0$.
3. $(2 - 1/\sqrt{n})/(1 + 3/n) \to 2$.
4. $(1/n - 2)^3/(1 + 1/n^2) \to (-2)^3 = -8$.
:::

::: solution exr:seq-epsilon-proofs
1. $\lvert a_n - 2 \rvert = 3/n$。给定$\varepsilon$，取$N > 3/\varepsilon$。对于$\varepsilon = 0.01$，我们需要$n > 300$，所以最小的$N$是301。
2. $\lvert a_n - 1 \rvert = 2/(n^2 + 1) < 2/n$。给定$\varepsilon$，取$N > 2/\varepsilon$。当$\varepsilon = 0.01$时，需要$n^2 + 1 > 200$。因为$14^2 + 1 = 197$，而$15^2 + 1 = 226$，最小的$N$是 15。
3. $0 < 1/(n + \sqrt{n}) < 1/n$，所以取$N > 1/\varepsilon$即可。当$\varepsilon = 0.01$时，需要$n + \sqrt{n} > 100$。因为$90 + \sqrt{90} \approx 99.5$，而$91 + \sqrt{91} \approx 100.5$，最小的$N$是 91。
:::

::: solution exr:seq-negation
1. 存在一个$\varepsilon > 0$，对于每一个$N$，都存在一个$n \ge N$，使得$\lvert a_n - L \rvert \ge \varepsilon$成立。
2. 取$\varepsilon = 0.05$。当$n \ge 20$时，有$1/n \le 0.05$，所以$\lvert 1/n - 0.1 \rvert = 0.1 - 1/n \ge 0.05$。任给$N$，下标$n = \max(N, 20)$不小于$N$，并且满足$\lvert a_n - 0.1 \rvert \ge \varepsilon$。
3. 取$\varepsilon = 0.01$。每一项都有$\lvert 5 - 5.01 \rvert = 0.01 \ge \varepsilon$。
:::

::: solution exr:seq-standard-limits
1. $0.99^n n^5 = n^5/(100/99)^n \to 0$可由@prop:seq-power-over-exp取$r = 100/99$得到。
2. 由@prop:seq-root-of-constant得$\sqrt[n]{5} \to 1$，由@prop:seq-nth-root-n和@thm:limit-algebra得$\sqrt[n]{n^2} = (\sqrt[n]{n})^2 \to 1$。
3. $n^3/3^n + (2/3)^n \to 0 + 0 = 0$.
4. $(1 + n/2^n)/(1 - n/2^n) \to 1$，因为 $n/2^n \to 0$。
:::

::: solution exr:seq-cesaro
1. 设$\varepsilon > 0$，取$K$，使得当$k > K$时$\lvert a_k - L \rvert < \varepsilon/2$成立。设$C = \lvert a_1 - L \rvert + \dots + \lvert a_K - L \rvert$。当$n > K$时，
$$ \lvert s_n - L \rvert \le \frac{1}{n} \sum_{k=1}^{K} \lvert a_k - L \rvert + \frac{1}{n} \sum_{k=K+1}^{n} \lvert a_k - L \rvert < \frac{C}{n} + \frac{n - K}{n} \cdot \frac{\varepsilon}{2} . $$
第二项小于$\varepsilon/2$。当$n > 2C/\varepsilon$时，第一项小于$\varepsilon/2$。所以取$N > \max(K, 2C/\varepsilon)$即可。
2. $(-1)^n$的部分和是$-1, 0, -1, 0, \dots$，所以 $s_n$ 是$0$或$-1/n$。因此$s_n \to 0$，而$(-1)^n$发散。
:::

::: solution exr:seq-abs-limit
1. 给定$\varepsilon$，取$N$用于$a_n \to L$。那么当$n \ge N$时，$\big\lvert \lvert a_n \rvert - \lvert L \rvert \big\rvert \le \lvert a_n - L \rvert < \varepsilon$。
2. $\lvert (-1)^n \rvert = 1 \to 1$，但 $(-1)^n$发散。
3. $\lvert a_n - 0 \rvert = \big\lvert \lvert a_n \rvert - 0 \big\rvert$，所以这两句话说的是同一件事。
:::

::: solution exr:seq-root-limit
设 $a > 0$。则
$$ \lvert \sqrt{a_n} - \sqrt{a} \rvert = \frac{\lvert a_n - a \rvert}{\sqrt{a_n} + \sqrt{a}} \le \frac{\lvert a_n - a \rvert}{\sqrt{a}} . $$
已知$\varepsilon$，取$N$，使当$n \ge N$时$\lvert a_n - a \rvert < \varepsilon \sqrt{a}$成立。设$a = 0$。已知$\varepsilon$，取$N$，使当$n \ge N$时$a_n < \varepsilon^2$成立。则$0 \le \sqrt{a_n} < \varepsilon$。
:::

::: solution exr:seq-sqrt-difference
1. $\sqrt{n + 1} - \sqrt{n} = 1/(\sqrt{n + 1} + \sqrt{n}) < 1/(2\sqrt{n})$，其趋近于 0。
2. 当$n = 100$时，该项为$\sqrt{10100} - 100 \approx 0.49876$。一般地，
$$ \sqrt{n^2 + n} - n = \frac{n}{\sqrt{n^2 + n} + n} = \frac{1}{\sqrt{1 + 1/n} + 1} \to \frac{1}{2} , $$
由@exr:seq-root-limit和@thm:limit-algebra可知。
3. 在两部分中，每一项都趋于无穷大，而它们的差可以有任何极限。$\infty - \infty$是不定式（@sec:seq-infinity）。
:::

::: solution exr:seq-squeeze-roots
1. $3^n \le 2^n + 3^n \le 2 \cdot 3^n$，所以 $3 \le \sqrt[n]{2^n + 3^n} \le 3 \sqrt[n]{2} \to 3$。
2. 对于$n \ge 1$，$n^2 \le n^2 + 5 \le 6 n^2$。所以$1 \le \sqrt[n]{n^2 + 5} \le \sqrt[n]{6} \, (\sqrt[n]{n})^2 \to 1$。
3. $5$，$3.0752$和$3.0000$。
:::

::: solution exr:seq-index-compute
1. $\lvert d_n - 1 \rvert = 10/n^2 < \varepsilon$表示$n^2 > 10/\varepsilon$。当$\varepsilon = 1/10$时：$n^2 > 100$，因此$N = 11$。当$1/100$时：$n^2 > 1000$，且$31^2 = 961$，$32^2 = 1024$，因此$N = 32$。当$1/1000$时：$n^2 > 10000$，因此$N = 101$。
2. 测验`TestIndexExercise`在`examples/N1/limits/index_test.go`中将$d_n$定义为`wobble`，得到11、32和101。
3. 它返回 21，即 `max`加上 1，因为 $d_{20} = 1.025$在带域之外。程序仅检查了前 20 项。从 $n = 101$开始的所有项都位于带域内，因此结果不能否定收敛性。
:::

::: solution exr:seq-even-odd
设$\varepsilon > 0$。取$K_1$，使当$k \ge K_1$时$\lvert a_{2k} - L \rvert < \varepsilon$成立；并取$K_2$，使当$k \ge K_2$时$\lvert a_{2k+1} - L \rvert < \varepsilon$成立。设$N = \max(2K_1, 2K_2 + 1)$。若$n \ge N$，则$n = 2k$且$k \ge K_1$；若$n \ge N$为奇数，则$n = 2k + 1$且$k \ge K_2$。在这两种情形下都有$\lvert a_n - L \rvert < \varepsilon$。例如取$(-1)^n$：偶数项趋于 1，奇数项趋于$-1$。
:::

::: solution exr:seq-infinity-rules
1. 对于$n \ge 6$我们有$3n \le n^2/2$，所以$n^2 - 3n \ge n^2/2$，且$n + 1 \le 2n$。然后$(n^2 - 3n)/(n + 1) \ge (n^2/2)/(2n) = n/4$。已知$M$，取$N > \max(6, 4M)$。
2. $n^2/2^n \to 0$和$n^2/2^n > 0$，所以$2^n/n^2 \to \infty$由@prop:seq-reciprocal-infinity的第2部分得出。
3. 由$b_n = n$：$a_n = \sqrt{n}$得$a_n/b_n \to 0$，$a_n = 5n$得5，$a_n = n^2$得$\infty$。
:::

::: hint exr:seq-nth-root-amgm
$n$个数的乘积是$n$，它们的和是$2\sqrt{n} + n - 2$。所以$\sqrt[n]{n} \le 1 + (2\sqrt{n} - 2)/n < 1 + 2/\sqrt{n}$。在$n = 100$处，这个界限是$1.2$，而$1 + \sqrt{2/99} \approx 1.142$：二项式界限更优，因为$\sqrt{2} < 2$。
:::

::: hint exr:seq-golden-ratio
各项是$1, 2, \tfrac32, \tfrac53, \tfrac85, \tfrac{13}{8}$，即斐波那契数的商。第3部分先计算$a_{n+1} - \varphi = 1/a_n - 1/\varphi = (\varphi - a_n)/(a_n \varphi)$，再用$a_n \varphi \ge \varphi$。然后用归纳法并使用$\lvert a_1 - \varphi \rvert < 1$，最后用@prop:geometric-sequence-limit完成证明。
:::

::: hint exr:seq-ratio-limit
选取$r$，使$q < r < 1$。从某个$N$起，$a_{n+1} < r a_n$，因此当$n \ge N$时$a_n \le a_N r^{n-N}$成立。$n^5/2^n$的比值趋于$\tfrac12$，而$10^n/n!$的比值为$10/(n + 1) \to 0$，所以两者的极限都是 0。对于$1/n$和$n$，比值都趋于 1，二者的极限分别为 0 和$\infty$。
:::

::: hint exr:seq-root-ratio
当$0 < \varepsilon < q$时，从某个$N$起，$(q - \varepsilon) a_n < a_{n+1} < (q + \varepsilon) a_n$成立。因此$C_1 (q - \varepsilon)^n \le a_n \le C_2 (q + \varepsilon)^n$，其中$C_1, C_2 > 0$为常数。取$n$次方根并使用$\sqrt[n]{C} \to 1$。$\binom{2n}{n}$的比值是$(2n + 2)(2n + 1)/(n + 1)^2 \to 4$，所以极限是 4。
:::

::: hint exr:seq-sine-iteration
从$a_2 = \sin a_1$起，各项位于$(0, 1]$内且递减。第三章证明了这样的数列收敛，其极限$a$满足$\sin a = a$，因此$a = 0$。接着证明$1/a_{n+1}^2 - 1/a_n^2 \to \tfrac13$，并对这些差应用@exr:seq-cesaro：$1/(n a_n^2) \to \tfrac13$。
:::
