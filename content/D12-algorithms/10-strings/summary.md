---
title: 本章小结
---

- 朴素匹配器尝试每种位移，最多进行$m(n - m + 1)$次比较。在随机文本上，平均最多进行$\frac{\sigma}{\sigma - 1}(n - m + 1)$次比较（@alg:str-naive，@prop:str-naive-expected）。
- 拉宾-卡普算法比较模素数$q$的指纹，并在每个窗口内用$O(1)$步更新指纹。底数随机时，两个长为$m$的不同词发生碰撞的概率至多为$(m - 1)/q$（@def:str-fingerprint，@alg:str-rabin-karp，@thm:str-rabin-karp）。
- 边框是既是前缀又是后缀的真前缀。一个词的所有边框构成其最长边框的链，前缀函数用$O(m)$步求出模式所有前缀的边框（@def:str-border，@prop:str-border-chain，@def:str-prefix-function，@alg:str-prefix-function，@prop:str-prefix-function-linear）。
- Knuth-Morris-Pratt 算法对文本的每个字母只读一次，不匹配时沿前缀函数回退，最多进行$2n$次比较（@alg:str-kmp，@thm:str-kmp）。前缀函数用$O(m)$空间存储模式的自动机，而不存储其$(m + 1)\sigma$项的转移表。
- 一个词的周期是它的长度减去其边界的长度。根据Fine和Wilf定理，两个周期$p$和$q$在$n \ge p + q - \gcd(p, q)$时给出周期$\gcd(p, q)$，且该界限是紧的（@def:str-period，@prop:str-period-border，@thm:str-fine-wilf）。
- 后缀数组按字典序列出所有后缀。前缀倍增配合基数排序可用$O(n \log n)$步构建它，两次二分查找用$O(m \log n)$次比较找到模式的所有出现位置（@def:str-suffix-array，@thm:str-prefix-doubling，@alg:str-suffix-array，@alg:str-sa-search，@prop:str-sa-search）。
- lcp 数组给出最长重复因子和不同因子的个数$n(n + 1)/2 - \sum_i \mathrm{lcp}[i]$。Kasai 方法用$O(n)$步计算它，因为从一个位置到下一个位置，lcp 至多减少 1（@def:str-lcp，@thm:str-kasai，@alg:str-kasai，@prop:str-distinct-substrings）。后缀树包含同样的信息。
- 在 Lean 中，`List.IsPrefix`、`List.IsSuffix`和`List.IsInfix`描述因子，`List.HasPeriod.gcd`是 Fine-Wilf 定理，小情形用`decide`检验。
