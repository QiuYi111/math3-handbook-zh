---
title: 计算频率
---

一个程序可以统计长度为$l$的$\zeta^n(a)$中的单词数量，但这个单词的增长速度像$r^n$。更好的方法是统计替换规则$\zeta_l$中的字母，因为这样单词就永远不会被写出。

::: algorithm alg:uqe-word-frequencies (代换的字频)
一个原始代换$\zeta$，其语言中一个长度为$l$的词$w$，以及$n \ge 0$。

输出：一个表，列出在块$\zeta^n(w_0)$内从$\zeta^n(w)$开始的长度为$l$的词，以及每个词的出现位置数。

1. 从仅包含$w$的表格开始，计数为$1$。
2. 重复$n$次：先建一个空表。对旧表中每个词$v$（计数为$c$），以及行$\zeta_l(v)$中的每个词$u$，把$c$加到$u$的计数上。
:::

第2步把计数向量乘以$Q_l$。由于$\zeta_l$是原始的，当$n$足够大时，表中包含该语言中所有长度为$l$的词。由@thm:uqe-substitution的证明，计数除以它们的总和趋于各频率。若有$K$个词，且没有$\zeta(a)$比$b$长，则程序最多查看$nKb$个词。其中`Row`计算$\zeta_l(v)$。

```go file=examples/N16/invariant/invariant.go region=frequencies
// WordCounts returns the number of places at which each word as long as w
// starts in the first block of the image of w after n steps.
func (z Substitution) WordCounts(w string, n int) map[string]int {
    count := map[string]int{w: 1}
    for range n {
        next := map[string]int{}
        for v, c := range count {
            for _, u := range z.Row(v) {
                next[u] += c
            }
        }
        count = next
    }
    return count
}
```

对于小金-莫尔斯代换和$w = 001$，六个词在$n = 10$时的计数为$170$或$171$，总和为$1024$（@fig:uqe-words）。为了得到精确频率，我们用有理数向量$p$验证$Q_l p = rp$。

::: figure fig:uqe-words {fig=n16-uqe-words width=0.95}
以Thue-Morse序列前$2^n$个符号开头的长度为$3$的词。左图：$n = 4$时全部八个词的计数。右图：$n$从$3$到$12$时，出现的六个词的最小和最大占比，虚线表示极限$\frac16$。
:::

表的大小就是词的个数。Thue-Morse序列在长度$1$到$8$共有$2, 4, 6, 10, 12, 16, 20, 22$个词，完全移位有$2^l$个（@exr:uqe-word-count）。

## 斜积的轨道

在双精度下，$n^2\sqrt2$在$n = 10^6$时可能产生$0.0002$的误差。映射$F$避免了@ex:uqe-squares中的乘积。我们把$[0, 1)$中的点存为小于$2^{64}$的整数，每个整数单位是$2^{-64}$的倍数。丢弃最后进位的加法就是模$1$的加法。若$\alpha$的存储值有$\delta < 2^{-64}$的误差，则点编号$n$的误差为$n^2\delta$。当$n = 10^6$时，这小于$10^{-7}$。@sec:uqe-weyl中的偏差来自这些点和@alg:erg-discrepancy。当$N = 10^6$时，我们得到$0.0006$。

这样的数不能说明等分布：一个离$\alpha$足够近的有理数有几乎相同的偏差。而且@thm:erg-unique-uniform没有说明$N$必须多大。

::: check chk:uqe-computing
1. @alg:uqe-word-frequencies为斐波那契代换生成的表是什么，当$w = ab$和$n = 1, 2$时？
2. 对于小金-莫尔斯代换，当$l = 3$和$n = 10$时，算法最多查看多少个词？
3. 在64位整数中，轨道是周期的，因为状态只有有限个。为什么它仍然对$N = 10^6$有用？
:::
