---
title: 答案与解法
---

## 自我检测

::: answer chk:inf-zeno
1. $\frac12, \frac34, \frac78, \frac{15}{16}, \frac{31}{32}$.
2. 我们需要$2^n > 10\,000$。因为$2^{13} = 8192$且$2^{14} = 16\,384$，所以从$n = 14$起，差距小于$0.0001$。
3. 各阶段耗时分别为$2$秒、$0.2$秒和$0.02$秒。由@thm:gsm-sum可知，前$n$个阶段共耗时$\frac{20}{9}\left(1 - \frac1{10^n}\right)$秒，它趋近于$\frac{20}{9}$秒。验证：$10t = 20 + t$可得$t = \frac{20}{9} \approx 2.22$秒。
4. $2, 0, 2, 0, 2, 0$。它们在2和0之间来回跳，不会稳定下来。
:::

::: answer chk:inf-partial-sums
1. $\frac12, \frac23, \frac34, \frac45$.
2. 我们需要$\frac1{n + 1} < 0.001$，所以$n + 1 > 1000$。最小的选择是$N = 1000$。
3. 它是$5$倍的芝诺级数，因此和为$5 \cdot 1 = 5$。
4. $0.7 + 0.07 + 0.007 + \dots$。取$a = 0.7$和$r = 0.1$，得$S_n = \frac79\left(1 - \frac1{10^n}\right)$。差距$\frac{7}{9 \cdot 10^n}$小于$\frac1{10^n}$，所以和为$\frac79$。
:::

::: answer chk:inf-without-bound
1. $S_n = 2n$。对每个数$M$，当$n > \frac M2$时有$S_n > M$，所以部分和会超过每一个数。
2. 由@thm:gau-sum，得$S_n = \frac{n(3n + 7)}{2}$。由于$S_{24} = 948$和$S_{25} = 1025$，它们在$n = 25$处的距离超过1000。
3. 取$m = 11$，得$H_{2048} \ge 1 + \frac{11}{2} = 6.5 > 6$。（事实上，由$n = 227$已经可以得到$H_n > 6$。）
4. 不能。项趋近于0并不保证级数有和：由@thm:inf-harmonic可知，调和级数是发散的。
:::

::: answer chk:inf-no-sum
1. $2, -1, 1, -2, 0, -3$。因为$S_{2m} = -m$，所以部分和会低于每一个数，因此该级数没有和。各项也不满足@thm:inf-term-test。
2. $\frac{2k}{k + 3} = 2 - \frac6{k + 3}$，这些项趋近于 2，而非趋近于 0。所以该级数发散。
3. 不能。项趋近于0不能证明级数有和（@pit:inf-converse）。这个级数确实有和，但原因在于@ex:inf-squares。
4. $1 + (-1 + 1) + (-1 + 1) + \dots$保持部分和$S_1, S_3, S_5, \dots$，它们全部等于1。
:::

::: answer chk:inf-compare
1. $\frac1{k^3} \le \frac1{k^2}$，因此每个部分和都不超过$\sum \frac1{k^2}$的部分和，而该部分和小于2。由@thm:inf-bounded可知，该级数有和。
2. 是的。$\frac1{10^k + k} < \frac1{10^k}$，以及$\sum \frac1{10^k} = 0.111\dots = \frac19$。@thm:inf-compare的第一部分给出了一个和。
3. 不能。因为$\frac2k \ge \frac1k$，而调和级数发散，所以适用@thm:inf-compare的第2部分。
4. $s_4 = \frac{65}{24} \approx 2.7083$，和 $\frac{65}{24} < e \le \frac{65}{24} + \frac1{96} = \frac{87}{32} = 2.71875$。
:::

## 练习题

::: solution exr:inf-first-sums
(a) $0.1, 0.11, 0.111, 0.1111$：它们似乎趋近于$0.111\dots = \frac19$。(b) $1, 3, 6, 10$：它们在增长。(c) $1, -1, 2, -2$：它们在跳动，而且相距越来越远。只有(a)似乎是稳定的。
:::

::: solution exr:inf-tolerance
我们需要 $2^N > \frac1\varepsilon$。对于 $\varepsilon = 0.1$：$2^N > 10$，所以 $N = 4$。对于 $\varepsilon = 0.01$：$2^N > 100$，所以 $N = 7$。对于 $\varepsilon = 0.0001$：$2^N > 10\,000$，所以 $N = 14$。
:::

::: solution exr:inf-decimals
$0.5 + 0.05 + \dots$有$S_n = \frac59\left(1 - \frac1{10^n}\right)$，所以$0.555\dots = \frac59$。$0.12 + 0.0012 + \dots$有$a = 0.12$和$r = 0.01$，所以$S_n = \frac{0.12}{0.99}\left(1 - \frac1{100^n}\right)$和$0.1212\dots = \frac{12}{99} = \frac4{33}$。
:::

::: solution exr:inf-use-rules
(a) $7 \cdot 1 = 7$。(b) $4 \cdot 1 = 4$。(c) $1 - 1 = 0$，第二个级数乘以因子$c = -1$。
:::

::: solution exr:inf-which-test
(a) 各项$1 + \frac1k$趋近于1，所以级数发散。(b) 对每个$k$，都有$|a_k| = 3$，所以级数发散。(c) 各项趋近于0，所以判别法无法判断。这个级数其实是发散的，因为它的部分和是$H_{n+5} - H_5$。
:::

::: solution exr:inf-down
各项为$a_k = 13 - 3k$，所以当$k \ge 5$时，有$a_k \le -2$。当$n \ge 5$时，有$S_n \le S_4 - 2(n - 4) = 22 - 2(n - 4)$，而它会低于每一个数。所以由@prop:inf-beyond后面的说明可知，该级数发散。各项也不满足@thm:inf-term-test。
:::

::: solution exr:inf-hare
各阶段耗时分别为$\frac{72}{8} = 9$秒，然后$\frac{7.2}{8} = 0.9$秒，再然后$0.09$秒。经过@thm:gsm-sum，前$n$个阶段共耗时$10\left(1 - \frac1{10^n}\right)$秒，因此总时间是$10$秒。验算：$8t = 72 + 0.8t$得到$7.2t = 72$，所以$t = 10$。
:::

::: solution exr:inf-odd-pairs
$\left|\frac{n}{2n + 1} - \frac12\right| = \frac1{2(2n + 1)}$，当$2n + 1 > \frac1{2\varepsilon}$时它小于$\varepsilon$。所以和为$\frac12$。对于$\varepsilon = 0.01$，我们需要$2n + 1 > 50$，所以取$N = 25$。
:::

::: solution exr:inf-gap-two
$\frac1k - \frac1{k + 2} = \frac{(k + 2) - k}{k(k + 2)} = \frac2{k(k + 2)}$。大多数项都抵消了，且有$S_n = 1 + \frac12 - \frac1{n + 1} - \frac1{n + 2}$。与$\frac32$的差小于$\frac2{n + 1}$，所以和是$\frac32$。
:::

::: solution exr:inf-three-factors
$\frac1{k(k + 1)} - \frac1{(k + 1)(k + 2)} = \frac{(k + 2) - k}{k(k + 1)(k + 2)} = \frac2{k(k + 1)(k + 2)}$。取$b_k = \frac1{k(k + 1)}$，由@thm:sig-telescope得$S_n = \frac12\left(\frac12 - \frac1{(n + 1)(n + 2)}\right)$。和为$\frac14$。
:::

::: solution exr:inf-upper
基础情形：$H_1 = 1 \le 1$。递推步骤：$H_{2^{m+2} - 1}$比$H_{2^{m+1} - 1}$多出从$\frac1{2^{m+1}}$到$\frac1{2^{m+2} - 1}$的$2^{m+1}$项。每一项至多为$\frac1{2^{m+1}}$，所以它们之和至多为1，从而$H_{2^{m+2} - 1} \le m + 2$。因为$2^m \le 2^{m+1} - 1$，且部分和递增，所以$H_{2^m} \le H_{2^{m+1} - 1} \le m + 1$。
:::

::: solution exr:inf-doubling
汤姆假设这个级数有和$S$。由@thm:gsm-sum可知，它的部分和是$2^n - 1$，并且会超过每一个数。由@prop:inf-beyond可知，这个级数发散，所以没有数$S$可以用来计算。
:::

::: solution exr:inf-odd-harmonic
如果$\sum \frac1{2k}$有和$A$，那么由@prop:inf-rules可知$\sum \frac1k = \sum 2 \cdot \frac1{2k}$的和为$2A$。这与@thm:inf-harmonic矛盾，因此$\sum \frac1{2k}$是发散的。由于$\frac1{2k - 1} \ge \frac1{2k}$，根据@thm:inf-compare的第2部分可知$1 + \frac13 + \frac15 + \dots$是发散的。
:::

::: solution exr:inf-decide
(a) 有和：由$\frac1{k \cdot 2^k} \le \frac1{2^k}$，和至多为 1。(b) 无和：由$2k + 1 \le 3k$得$\frac1{2k + 1} \ge \frac13 \cdot \frac1k$，而$\sum \frac13 \cdot \frac1k$是发散的，与@exr:inf-odd-harmonic相同。(c) 无和：由$k^2 + 1 \le 2k^2$得$\frac{k}{k^2 + 1} \ge \frac1{2k}$。(d) 无和：各项稳定在 1 附近，而不是 0。
:::

::: hint exr:inf-root-sum
这$n$项中的每一项都至少是$\frac1{\sqrt n}$，所以总和至少是$n \cdot \frac1{\sqrt n} = \sqrt n$。对任意数$M > 0$，当$n > M^2$时有$\sqrt n > M$。然后使用@prop:inf-beyond。
:::

::: hint exr:inf-five-thirds
右边是$\frac1{k^2 - \frac14}$，它大于$\frac1{k^2}$。右边从$k = 2$到$n$的和相消后等于$\frac23 - \frac1{n + \frac12} < \frac23$。所以$S_n < 1 + \frac23 = \frac53 \approx 1.667$，而实际上$\frac{\pi^2}{6} \approx 1.645 < \frac53$。
:::

::: hint exr:inf-squares-of-terms
由@thm:inf-term-test可知，存在一个$K$，使得当$k \ge K$时有$a_k < 1$，从而有$a_k^2 \le a_k$。所以$\sum a_k^2$的每一个部分和都不超过$a_1^2 + \dots + a_{K-1}^2 + S$，其中$S$是$\sum a_k$的和。先用@thm:inf-compare证明的第一步，再用@thm:inf-bounded。
:::
