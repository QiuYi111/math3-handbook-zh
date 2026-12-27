---
title: 练习
---

::: exercise exr:inf-first-sums {level=1}
写出每个级数的部分和$S_1, S_2, S_3, S_4$。说出哪些看起来会稳定在某个数附近。(a) $\frac1{10} + \frac1{100} + \frac1{1000} + \dots$ (b) $1 + 2 + 3 + 4 + \dots$ (c) $1 - 2 + 3 - 4 + \dots$
:::

::: exercise exr:inf-tolerance {level=1}
对于级数$\frac12 + \frac14 + \frac18 + \dots$，分别对容差$\varepsilon = 0.1$、$\varepsilon = 0.01$和$\varepsilon = 0.0001$，找出在@def:inf-sum中成立的最小$N$。
:::

::: exercise exr:inf-decimals {level=1}
把$0.555\dots$和$0.1212\dots$表示成两个级数。用@thm:gsm-sum求部分和，并把每个小数写成分数。
:::

::: exercise exr:inf-use-rules {level=1}
用@prop:inf-rules求每个级数的和。(a) $\sum_{k=1}^{\infty} \frac7{2^k}$ (b) $\sum_{k=1}^{\infty} \frac4{k(k + 1)}$ (c) $\sum_{k=1}^{\infty} \left(\frac1{2^k} - \frac1{k(k + 1)}\right)$
:::

::: exercise exr:inf-which-test {level=1}
对每个级数，说出@thm:inf-term-test告诉了你什么。(a) $\sum_{k=1}^{\infty} \frac{k + 1}{k}$ (b) $\sum_{k=1}^{\infty} (-1)^k \cdot 3$ (c) $\sum_{k=1}^{\infty} \frac1{k + 5}$
:::

::: exercise exr:inf-down {level=1}
证明$10 + 7 + 4 + 1 - 2 - \dots$的部分和会低于任意一个数。该级数发散吗？
:::

::: exercise exr:inf-hare {level=2}
一只野兔跑$8$米/秒，一只乌龟爬$0.8$米/秒。乌龟先出发$72$米。写出芝诺追击问题前三阶段的用时，把总时间写成级数求和，再用方程验证。
:::

::: exercise exr:inf-odd-pairs {level=2}
第8章在@ex:dmn-guess中证明了$\sum_{k=1}^{n} \frac1{(2k - 1)(2k + 1)} = \frac{n}{2n + 1}$。求这个无穷级数的和，并找出满足容差$\varepsilon = 0.01$的最小$N$。
:::

::: exercise exr:inf-gap-two {level=2}
证明 $\frac2{k(k + 2)} = \frac1k - \frac1{k + 2}$。求 $\sum_{k=1}^{\infty} \frac2{k(k + 2)}$ 的部分和及其级数的和。
:::

::: exercise exr:inf-three-factors {level=2}
证明$\frac1{k(k + 1)(k + 2)} = \frac12\left(\frac1{k(k + 1)} - \frac1{(k + 1)(k + 2)}\right)$，并求$\sum_{k=1}^{\infty} \frac1{k(k + 1)(k + 2)}$的和。
:::

::: exercise exr:inf-upper {level=2}
分组 $\frac12 + \frac13$，然后分组 $\frac14 + \dots + \frac17$，依此类推。用数学归纳法证明对每一个 $m \ge 0$，都有 $H_{2^{m+1} - 1} \le m + 1$，并得出结论：$H_{2^m} \le 1 + m$。
:::

::: exercise exr:inf-doubling {level=2}
汤姆写道：“设$S = 1 + 2 + 4 + 8 + \dots$。则$S = 1 + 2(1 + 2 + 4 + \dots) = 1 + 2S$，所以$S = -1$。” 找出错误，并判断该级数是否有和。
:::

::: exercise exr:inf-odd-harmonic {level=2}
证明$1 + \frac13 + \frac15 + \frac17 + \dots$发散。将其项与$\frac1{2k}$比较，并使用@prop:inf-rules。
:::

::: exercise exr:inf-decide {level=2}
判断每个级数是否有和，并说明理由。(a) $\sum_{k=1}^{\infty} \frac1{k \cdot 2^k}$ (b) $\sum_{k=1}^{\infty} \frac1{2k + 1}$ (c) $\sum_{k=1}^{\infty} \frac{k}{k^2 + 1}$ (d) $\sum_{k=1}^{\infty} \frac{k}{k + 1000}$
:::

::: exercise exr:inf-root-sum {level=3}
证明对每一个$n \ge 1$，$\frac1{\sqrt1} + \frac1{\sqrt2} + \dots + \frac1{\sqrt n} \ge \sqrt n$都成立。用它再证明一次$\sum \frac1{\sqrt k}$发散，不用调和级数。
:::

::: exercise exr:inf-five-thirds {level=3}
证明对$k \ge 2$，$\frac1{k^2} < \frac1{k - \frac12} - \frac1{k + \frac12}$成立。再证明$\sum \frac1{k^2}$的每个部分和都小于$\frac53$，并与$\frac{\pi^2}{6}$比较。
:::

::: exercise exr:inf-squares-of-terms {level=3}
设对每一个$k$都有$a_k \ge 0$，并设$\sum a_k$有和。证明$\sum a_k^2$也有和。
:::

## 谈谈它

1. 芝诺说，跑者必须完成无穷多个任务。求和$\frac12 + \frac14 + \dots = 1$能回答他的问题吗？他的问题中，哪些部分涉及数字，哪些部分涉及时间和运动？
2. 有些学生认为$0.999\dots$一定小于1。请用部分和向他们解释，为什么两者相等。
