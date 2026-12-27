---
title: 答案与解法
---

## 自我检测

::: answer chk:sig-symbol
1. $8 + 7 + 6 + 5 + 4 = 30$.
2. $\sum_{k=1}^{10} k^3$，因为 $1000 = 10^3$。
3. $\sum_{k=1}^{6} \frac{1}{3^k}$，因为 $729 = 3^6$。
4. 是的。两者都表示$1 + 8 + 27 + 64 + 125$。下标只是一个占位字母。
:::

::: answer chk:sig-counting
1. $30 - 0 + 1 = 31$项，以及$40 - 15 + 1 = 26$项。
2. 共有20项，所以和是$20 \cdot 5 = 100$。
3. 填入$k = j + 1$：$\sum_{j=0}^{7} 2^j$。
4. 令$k = j + 4$：$\sum_{j=1}^{16} \frac1j$。
:::

::: answer chk:sig-rules
1. $2 \cdot \frac{30 \cdot 31}{2} - 30 = 900$.
2. $\sum_{k=1}^{40} k - \sum_{k=1}^{20} k = 820 - 210 = 610$.
3. $4 \cdot 12 - 5 + 10 \cdot 1 = 53$.
4. 不对。左边是$4 + 9 + 16 + 25 = 54$，右边是$30 + 4 = 34$。$k + 1$的平方不是$k^2 + 1$。
:::

::: answer chk:sig-known
1. $5 \cdot 820 - 80 = 4020$.
2. $\frac{3^8 - 1}{3 - 1} = 3280$.
3. $(2^6 - 1) - 21 = 42$.
4. 由$n^2 + 4n = 96$得$(n - 8)(n + 12) = 0$，所以$n = 8$。
:::

::: answer chk:sig-telescoping
1. 总和折合为 $\sqrt{21} - \sqrt{1} = \sqrt{21} - 1 \approx 3.58$。
2. $1 - \frac{1}{10} = \frac{9}{10}$.
3. $\frac{1}{(k + 1)(k + 2)} = \frac{1}{k + 1} - \frac{1}{k + 2}$，所以和是 $\frac12 - \frac{1}{n + 2} = \frac{n}{2(n + 2)}$。
4. 设$F(n) = n^2 + n$。那么$F(0) = 0$，并且$F(k) - F(k - 1) = k^2 + k - (k^2 - k) = 2k$。
:::

## 练习题

::: solution exr:sig-expand
(a) $1 + 8 + 27 + 64 + 125 = 225$. (b) $5 + 8 + 11 + 14 + 17 = 55$. (c) $1 + 2 + 4 + 8 + 16 = 31$. (d) $-1 + 2 - 3 + 4 = 2$.
:::

::: solution exr:sig-write
(a) $\sum_{k=1}^{30} 3k$. (b) $\sum_{k=1}^{50} \frac1k$. (c) $\sum_{k=1}^{19} k(k + 1)$. (d) $\sum_{k=1}^{100} \frac{(-1)^{k+1}}{k}$. 其他形式也正确，例如 (c) 是 $\sum_{k=2}^{20} (k - 1)k$.
:::

::: solution exr:sig-count
(a) 40. (b) 41. (c) $25 - 7 + 1 = 19$. (d) $2m - m + 1 = m + 1$.
:::

::: solution exr:sig-const
(a) 60。(b) 共有8项，所以是32。(c) 有$n$项，每项都等于$n$，所以和是$n^2$。(d) 各项是$n - 1, n - 2, \dots, 0$，所以和是$\frac{(n - 1)n}{2}$。按规则计算，它也是$n^2 - \frac{n(n + 1)}{2}$。
:::

::: solution exr:sig-linear
(a) $4 \cdot 210 - 3 \cdot 20 = 780$. (b) $7 \cdot 30 - 2 \cdot 465 = -720$. (c) $465 - 55 = 410$.
:::

::: solution exr:sig-shift
(a) 令$k = j + 1$：$\sum_{j=0}^{9} j^2 = 285$。(b) 令$k = j + 3$：$\sum_{j=0}^{9} 2^j = 2^{10} - 1 = 1023$。
:::

::: solution exr:sig-tele-basic
由@thm:sig-telescope：(a) $51^2 - 1^2 = 2600$。(b) $2^{31} - 2 = 2\,147\,483\,646$。(c) $1 - \frac{1}{10} = \frac{9}{10}$。
:::

::: solution exr:sig-true-false
(a) 对，由@prop:sig-factor可知。(b) 错：1被加了$n$次，所以右边应以$+n$结尾。当$n = 2$且$a_1 = a_2 = 0$时，左边是2，右边是1。(c) 错：当$a_1 = a_2 = 1$时，左边是2，右边是4。(d) 对，由平移可得。(e) 错：左边是$a_2 + \dots + a_{n+1}$，没有$a_1$。正确的规则是$\sum_{k=1}^{n} a_{k+1} = \sum_{k=1}^{n} a_k + a_{n+1} - a_1$。
:::

::: solution exr:sig-from-data
(a) $2 \cdot 50 - 3 \cdot 30 + 20 = 30$. (b) $(a_k + 2)^2 = a_k^2 + 4a_k + 4$，所以和是 $400 + 4 \cdot 50 + 20 \cdot 4 = 680$。
:::

::: solution exr:sig-up-to-2n
$\sum_{k=1}^{n} 2k = 2 \cdot \frac{n(n + 1)}{2} = n(n + 1)$。由拆分规则，$\sum_{k=n+1}^{2n} k = \frac{2n(2n + 1)}{2} - \frac{n(n + 1)}{2} = \frac{n(3n + 1)}{2}$。当$n = 3$时：$4 + 5 + 6 = 15 = \frac{3 \cdot 10}{2}$。
:::

::: solution exr:sig-alternating
(a) 从$j = 1$到$n$的各项按$(-(2j - 1) + 2j)$两两配对，每对都是1，所以和是$n$。(b) 从$j = 1$到50的各项按$(2j - 1)^2 - (2j)^2 = 1 - 4j$两两配对，得到$50 - 4 \cdot 1275 = -5050$。
:::

::: solution exr:sig-tele-odd
差是 $\frac12 \cdot \frac{(2k + 1) - (2k - 1)}{(2k - 1)(2k + 1)} = \frac{1}{(2k - 1)(2k + 1)}$。有 $b_k = \frac{1}{2k - 1}$ 时，和是 $\frac12\left(b_1 - b_{n+1}\right) = \frac12\left(1 - \frac{1}{2n + 1}\right) = \frac{n}{2n + 1}$。
:::

::: solution exr:sig-roots
将分子和分母同时乘以$\sqrt{k + 1} - \sqrt{k}$。分母变为$(k + 1) - k = 1$。所以和为$\sqrt{100} - \sqrt{1} = 9$。
:::

::: solution exr:sig-factorial
$(k + 1)! - k! = (k + 1)k! - k! = k \cdot k!$. 用$b_k = k!$，和为$(n + 1)! - 1! = (n + 1)! - 1$。对于$n = 3$：$1 + 4 + 18 = 23 = 24 - 1$。
:::

::: solution exr:sig-terms-from-sums
$a_1 = 2$和$a_2 = 12 - 2 = 10$。当$k \ge 1$时，$a_k = k^2(k + 1) - (k - 1)^2 k = 3k^2 - k$。用@prop:sig-guess来验证：$F(n) = n^2(n + 1)$满足$F(0) = 0$，由同样的计算得$F(k) - F(k - 1) = 3k^2 - k$。
:::

::: hint exr:sig-tele-three
填入$b_k = \frac{1}{k(k + 1)}$。答案是$\frac14 - \frac{1}{2(n + 1)(n + 2)}$。
:::

::: hint exr:sig-factorial-fraction
这些和分别是 $\frac12$、$\frac56$、$\frac{23}{24}$。证明 $\frac{k}{(k + 1)!} = \frac{1}{k!} - \frac{1}{(k + 1)!}$。
:::

::: hint exr:sig-k-two-k
$2S = \sum_{k=2}^{n+1} (k - 1)2^k$。在$2S - S$中，对从$k = 2$到$n$的项，得到$-\sum_{k=2}^{n} 2^k$。
:::
