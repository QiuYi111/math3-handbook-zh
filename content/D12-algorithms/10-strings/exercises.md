---
title: 练习
---

::: exercise exr:str-pi-hand {level=1}
由@alg:str-prefix-function算出模式$p = \text{abcabdabcabc}$的前缀函数。再对文本 abcabdabcabdabcabc 运行@alg:str-kmp。给出所有出现位置和比较次数。
:::

::: exercise exr:str-sa-hand {level=1}
列出 abracadabra 的所有后缀，并按字典序排序。给出后缀数组、LCP 数组和最长重复因子。这个词有多少个不同的非空因子？
:::

::: exercise exr:str-rk-hand {level=1}
在模 7 的十进制下，对数字 14142135623730 中的各位数字，用模式 35 运行@alg:str-rabin-karp。列出每个窗口的指纹，标出出现位置和误匹配。
:::

::: exercise exr:str-shortest-border {level=2}
设$w$是长度为$n$且具有非空边界的词，设$u$是它最短的非空边界。证明$u$没有非空边界，且$2|u| \le n$。给出一个满足$2|u| = n$的词。
:::

::: exercise exr:str-pi-changes {level=2}
设$\pi$是长度为$m$的模式的前缀函数。证明$\pi(q + 1) \le \pi(q) + 1$，并证明下降量$\pi(q) - \pi(q + 1) > 0$之和小于$m$。由此推出$\sum_{q=1}^{m-1} |\pi(q + 1) - \pi(q)| < 2m$。
:::

::: exercise exr:str-all-periods {level=2}
(a) 求 abaabaab 的所有周期。(b) 设$r$是长度为$n$的词$w$的最小周期。证明：对某个词$u$和某个$k \ge 2$，$w = u^k$当且仅当$r < n$且$r$整除$n$。(c) $p$在文本中的两次出现分别起始于位移$s < s'$，其中$s' - s < |p|$。证明$p$具有周期$s' - s$。(d) 设$p$的最小周期为$r$。用@thm:str-fine-wilf证明：若$p$的两次出现满足$s' - s \le |p| - r$，则它们之间的距离是$r$的倍数。
:::

::: exercise exr:str-wildcard {level=2}
一个模式可以包含符号 ?，它匹配任意一个字母。(a) 对包含一个 ? 的模式$p = p' \, ? \, p''$，用@alg:str-kmp找出它在长度为$n$的文本中的所有出现，耗时$O(n + m)$步。(b) 无论有多少个 ?，都调整@def:str-fingerprint的指纹：求和时不包括 ? 所在的位置。证明：如果模式中 ? 的个数固定，那么每个窗口仍可在$O(1)$步内更新。
:::

::: exercise exr:str-distinct-abab {level=2}
计算 abab 的后缀数组和 lcp 数组。用@prop:str-distinct-substrings统计它的不同非空因子个数，并列出这些因子进行核对。
:::

::: exercise exr:str-fine-wilf-sharp {level=3}
(a) 证明@thm:str-fine-wilf的较弱形式：把$n \ge p + q - \gcd(p, q)$换成$n \ge p + q$，即证明当$q < p$时，$w$本身具有周期$p - q$。(b) 设$q \ge 2$且$p = q + 1$。证明$a^{q-1} b \, a^{q-1}$具有周期$p$和$q$，长度为$p + q - \gcd(p, q) - 1$，但没有周期 1。因此，定理的界对这些数对是紧的。
:::

::: exercise exr:str-lcp-range {level=3}
设$\mathrm{lcp}$为$s$的lcp数组，且设$i < j$。证明
$$ \operatorname{lcp}\bigl(s[\mathrm{sa}[i]:], s[\mathrm{sa}[j]:]\bigr) = \min\{\mathrm{lcp}[i + 1], \dots, \mathrm{lcp}[j]\} . $$
用此方法在$O(nk)$步内找出在$s$中至少出现$k$次的最长因子；已知$\mathrm{sa}$和$\mathrm{lcp}$。
:::

::: exercise exr:str-rk-false {level=3}
(a) 取字母$a = 0$和$b = 1$，质数$q = 11$和$m = 3$。找出所有使 baa 和 aab 具有相同指纹的基数$b$。由此得出@thm:str-rabin-karp中的界$(m - 1)/q$可以达到。(b) 证明当$q > n m^2$时，@alg:str-rabin-karp的比较次数的期望值小于$mk + 1$，其中$k$是出现次数。(c) 蒙特卡罗形式报告每个指纹匹配的窗口。估计其输出出错的概率。
:::

::: exercise exr:str-min-rotation {level=3}
单词$w$的长度为$n$的旋转是单词$w[i:] \, w[0:i]$。证明它们是$ww$的长度为$n$的因子。在$O(n \log n)$步内，利用$ww$的后缀数组找出字典序最小的旋转。Booth提出了一种基于前缀函数@booth1980的、在$O(n)$步内完成的方法。
:::

::: exercise exr:str-common-substring {level=3}
设$x$和$y$是词，$\#$是不在二者中出现的字母。证明$x$和$y$的最长公共因子长度等于$\max \mathrm{lcp}[i]$，其中最大值在$x\#y$的后缀数组的某些相邻后缀上取得：一个后缀起始于$x$，另一个起始于$y$。由此得到一个$O((|x| + |y|) \log(|x| + |y|))$步的算法。
:::

::: exercise exr:str-kmp-paper {level=4 source=knuthmorrispratt1977}
克努特、莫里斯和普拉特[@knuthmorrispratt1977]研究了匹配器在文本的单个字母处最多跟随多少个链接。阅读他们的分析，并用$f_1 = \text{b}$、$f_2 = \text{a}$和$f_k = f_{k-1} f_{k-2}$给出的斐波那契词进行验证。将该界与@thm:str-kmp中的$2n$次比较相比较。
:::

::: exercise exr:str-fine-wilf-paper {level=4 source=fine1965}
Fine 和 Wilf[@fine1965]针对两个在一段连续位置上取值相同的周期序列给出了他们的定理。证明他们的形式与@thm:str-fine-wilf等价。然后阅读他们关于实变量函数的版本，并与序列版本进行比较。
:::

::: exercise exr:str-manber-paper {level=4 source=manber1993}
Manber 和 Myers[@manber1993]用$O(m + \log n)$步在后缀数组中搜索。阅读他们如何利用模式与搜索区间两端的 lcp。解释为什么在区间中点进行比较时，可以跳过两端已经与模式相同的字母。
:::

::: exercise exr:str-kasai-paper {level=4 source=kasai2001}
Kasai 等人[@kasai2001]利用 lcp 数组模拟后缀树从叶子向上的遍历。阅读他们的方法，并用它求出：对每个长度$\ell$，出现至少两次的长度为$\ell$的不同因子有多少个。
:::

::: exercise exr:str-karp-rabin-paper {level=4 source=karp1987}
Karp 和 Rabin [@karp1987] 固定底数并随机选择质数。阅读他们关于错误匹配概率的界限，该界限计算的是某个数的质因数。将其与 @thm:str-rabin-karp 中质数固定而底数随机的情况进行比较。
:::

::: exercise exr:str-doubling-compute {level=2 compute=true}
对由$\{a, b, c, d\}$中的字母构成、长度为$10^6$的随机文本，用三种方法构建后缀数组：使用`SuffixArray`；对后缀使用`sort.Slice`；使用 Go 标准库中的`suffixarray.New`。分别计时，并统计倍增的轮数。用文本$a^{10^6}$重复上述过程，并解释变化。
:::
