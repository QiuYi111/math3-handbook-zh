---
title: 练习
---

::: exercise exr:sig-expand {level=1}
写出各项并计算：(a) $\sum_{k=1}^{5} k^3$，(b) $\sum_{k=2}^{6} (3k - 1)$，(c) $\sum_{j=0}^{4} 2^j$，(d) $\sum_{k=1}^{4} (-1)^k k$。
:::

::: exercise exr:sig-write {level=1}
用符号$\sum$写出每个和：(a) $3 + 6 + 9 + \dots + 90$，(b) $1 + \frac12 + \frac13 + \dots + \frac{1}{50}$，(c) $1 \cdot 2 + 2 \cdot 3 + 3 \cdot 4 + \dots + 19 \cdot 20$，(d) $1 - \frac12 + \frac13 - \frac14 + \dots - \frac{1}{100}$。
:::

::: exercise exr:sig-count {level=1}
每个和共有多少项？(a) $\sum_{k=1}^{40} a_k$，(b) $\sum_{k=0}^{40} a_k$，(c) $\sum_{k=7}^{25} a_k$，(d) 对于任意整数$m \ge 1$，$\sum_{k=m}^{2m} a_k$共有多少项？
:::

::: exercise exr:sig-const {level=1}
计算 (a) $\sum_{k=1}^{12} 5$，(b) $\sum_{k=3}^{10} 4$，(c) $\sum_{k=1}^{n} n$，(d) $\sum_{k=1}^{n} (n - k)$。
:::

::: exercise exr:sig-linear {level=1}
使用@sec:sig-rules的规则和@sec:sig-known的表格，计算（a）$\sum_{k=1}^{20} (4k - 3)$，（b）$\sum_{k=1}^{30} (7 - 2k)$，（c）$\sum_{k=11}^{30} k$。
:::

::: exercise exr:sig-shift {level=1}
把每个和的下标改为从0开始，再计算：(a) $\sum_{k=1}^{10} (k - 1)^2$，(b) $\sum_{k=3}^{12} 2^{k-3}$。
:::

::: exercise exr:sig-tele-basic {level=1}
计算 (a) $\sum_{k=1}^{50} \left((k + 1)^2 - k^2\right)$，(b) $\sum_{k=1}^{30} \left(2^{k+1} - 2^k\right)$，(c) $\sum_{k=1}^{9} \left(\frac1k - \frac{1}{k + 1}\right)$。
:::

::: exercise exr:sig-true-false {level=2}
判断对错？说明理由，或者用$n = 2$举出一个反例。

(a) $\sum_{k=1}^{n} 3a_k = 3\sum_{k=1}^{n} a_k$. (b) $\sum_{k=1}^{n} (a_k + 1) = \sum_{k=1}^{n} a_k + 1$. (c) $\sum_{k=1}^{n} a_k^2 = \left(\sum_{k=1}^{n} a_k\right)^2$. (d) $\sum_{k=1}^{n} a_k = \sum_{k=0}^{n-1} a_{k+1}$. (e) $\sum_{k=1}^{n} a_{k+1} = \sum_{k=1}^{n} a_k + a_{n+1}$.
:::

::: exercise exr:sig-from-data {level=2}
你知道 $\sum_{k=1}^{20} a_k = 50$、$\sum_{k=1}^{20} b_k = 30$ 和 $\sum_{k=1}^{20} a_k^2 = 400$。求 (a) $\sum_{k=1}^{20} (2a_k - 3b_k + 1)$，(b) $\sum_{k=1}^{20} (a_k + 2)^2$。
:::

::: exercise exr:sig-up-to-2n {level=2}
用规则证明$\sum_{k=1}^{n} 2k = n(n + 1)$。然后计算$\sum_{k=n+1}^{2n} k$，即从1到$2n$的数中后半部分数字的和。用$n = 3$检验你的公式。
:::

::: exercise exr:sig-alternating {level=2}
(a) 证明$\sum_{k=1}^{2n} (-1)^k k = n$。把各项两两配对。(b) 计算$\sum_{k=1}^{100} (-1)^{k+1} k^2 = 1 - 4 + 9 - 16 + \dots - 10\,000$。利用$(2j - 1)^2 - (2j)^2 = 1 - 4j$。
:::

::: exercise exr:sig-tele-odd {level=2}
证明 $\frac{1}{(2k - 1)(2k + 1)} = \frac12\left(\frac{1}{2k - 1} - \frac{1}{2k + 1}\right)$。利用它来证明 $\sum_{k=1}^{n} \frac{1}{(2k - 1)(2k + 1)} = \frac{n}{2n + 1}$。
:::

::: exercise exr:sig-roots {level=2}
证明 $\frac{1}{\sqrt{k} + \sqrt{k + 1}} = \sqrt{k + 1} - \sqrt{k}$。然后计算 $\sum_{k=1}^{99} \frac{1}{\sqrt{k} + \sqrt{k + 1}}$。
:::

::: exercise exr:sig-factorial {level=2}
回想一下 $k! = 1 \cdot 2 \cdot \ldots \cdot k$。证明 $(k + 1)! - k! = k \cdot k!$，并证明 $\sum_{k=1}^{n} k \cdot k! = (n + 1)! - 1$。用 $n = 3$ 验证之。
:::

::: exercise exr:sig-terms-from-sums {level=2}
对每个$n \ge 1$，数列各项的和为$\sum_{k=1}^{n} a_k = n^2(n + 1)$。求$a_1$、$a_2$，以及$a_k$的公式。用@prop:sig-guess检验你的公式。
:::

::: exercise exr:sig-tele-three {level=3}
证明 $\frac{1}{k(k + 1)(k + 2)} = \frac12\left(\frac{1}{k(k + 1)} - \frac{1}{(k + 1)(k + 2)}\right)$，并求 $\sum_{k=1}^{n} \frac{1}{k(k + 1)(k + 2)}$。
:::

::: exercise exr:sig-factorial-fraction {level=3}
求 $\sum_{k=1}^{n} \frac{k}{(k + 1)!}$。先计算 $n = 1, 2, 3$的和，猜出一个公式，并证明它。
:::

::: exercise exr:sig-k-two-k {level=3}
设 $S = \sum_{k=1}^{n} k \cdot 2^k$。将 $2S$写成和的形式，改变其下标，并计算 $2S - S$。证明 $S = (n - 1)2^{n+1} + 2$。
:::

## 谈谈它

1. $\sum_{k=1}^{10} k^2$比$1 + 4 + 9 + \dots + 100$更容易阅读吗？什么时候用三个点，什么时候用求和符号？
2. 欧拉用$\Delta$表示差，用$\Sigma$表示和（见注释）。为何希腊字母 S 和 D 作为和与差的符号是良好的选择？找出数学中其他源自单词首字母的符号。
3. 一个望远镜求和就像望远镜一样收拢。你能否从梯子、楼梯或小径中找到另一个比喻？
