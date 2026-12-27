---
title: lcp 数组
---

## 最长公共前缀

后缀数组中相邻的后缀有很长的公共前缀。对两个词$u$和$v$，设$\operatorname{lcp}(u, v)$为它们最长公共前缀的长度。

::: definition def:str-lcp (LCP 数组)
设$\mathrm{sa}$为词$s$的长度为$n$的后缀数组。$s$的**lcp数组**由$\mathrm{lcp}[0] = 0$给出，并
$$ \mathrm{lcp}[i] = \operatorname{lcp}\bigl(s[\mathrm{sa}[i-1]:], \, s[\mathrm{sa}[i]:]\bigr) \quad \text{for } 1 \le i < n . $$
:::

::: lean def:str-lcp
:::

对于 banana，数组是$(0, 1, 3, 0, 0, 2)$，如@fig:str-suffix-array所示。最大项 3 属于 ana 和 anana，而 ana 是 banana 中出现两次的最长因子。这在一般情况下都成立。一个在两个位置$i$和$j$出现的因子，是$s[i:]$和$s[j:]$的公共前缀。排序顺序中位于这两个位置之间的每个后缀都以它为前缀，因此相邻两项也以它为前缀。所以，$s$的最长重复因子长度为$\max_i \mathrm{lcp}[i]$，它从位置$\mathrm{sa}[i]$开始，其中$i$取到最大值。

逐一比较相邻的后缀的字母，在最坏情况下需要$O(n^2)$步，如$s = a^n$所示。接下来的方法需要$O(n)$步。它按文本的顺序，即$s[0:], s[1:], \dots$，而不是按数组的顺序访问后缀。

## Kasai 等人的方法

对于每个满足$\mathrm{rank}[i] > 0$的位置$i$，设$h(i) = \mathrm{lcp}[\mathrm{rank}[i]]$。这是后缀$s[i:]$与排序顺序中紧挨在它前面的后缀的最长公共前缀（lcp）。当$\mathrm{rank}[i] = 0$时，置$h(i) = 0$。

::: theorem thm:str-kasai (LCP 至多减少 1) {lean="none: this library has the lcp array, but not the bound that the lcp drops by at most one along the text"}
对于$0 \le i < n - 1$，$h(i + 1) \ge h(i) - 1$。因此下面的@alg:str-kasai以不超过$3n$次字符比较、用$O(n)$步计算 LCP 数组。
:::

::: proof
若$h(i) \le 1$，则无需证明。设$h(i) = h \ge 2$，并令$s[j:]$为排序顺序中紧挨在$s[i:]$前面的后缀。这两个后缀的前$h$个字母相同，且$s[j:] < s[i:]$。去掉每个后缀的第一个字母。于是$s[j+1:] < s[i+1:]$，且这两个后缀的前$h - 1$个字母相同。每个满足$s[j+1:] \le v < s[i+1:]$的后缀$v$也以这$h - 1$个字母开头。紧挨在$s[i+1:]$前面的后缀尤其如此，所以$h(i + 1) \ge h - 1$。

关于运行代价，请看@alg:str-kasai。当第 4 行对$i$开始时，由第一部分可知，$h$的值至多为$h(i)$。因此这两个后缀的前$h$个字母相同，第 4 行结束时$h = h(i)$。第 5 行对每个$i$至多把$h$减 1。第 3 行的重置不降低任何值：那里$h(i) = 0$，所以$h(i - 1) \le 1$，而$h$已经为 0。因此$h$总共至多下降$n$次，并且从不超过$n$。每次成功的比较使$h$增加 1，所以这样的比较至多有$2n$次；而对每个$i$，失败的比较至多有一次。
:::

::: algorithm alg:str-kasai (线性时间计算 LCP 数组)
输入：长度为$n$的词$s$及其后缀数组$\mathrm{sa}$。

1. 由$\mathrm{sa}$计算$\mathrm{rank}$，并置$h = 0$。
2. 对$i = 0, 1, \dots, n - 1$：
3. $\quad$若$\mathrm{rank}[i] = 0$：置$h = 0$，并转到下一个$i$
4. $\quad$令$j = \mathrm{sa}[\mathrm{rank}[i] - 1]$；当$s_{i+h} = s_{j+h}$时（两个位置都在$s$内）：置$h = h + 1$
5. $\quad$置$\mathrm{lcp}[\mathrm{rank}[i]] = h$，若$h > 0$则置$h = h - 1$
:::

```go file=examples/D12/strings/suffix.go region=kasai
h := 0
for i := 0; i < n; i++ { // the suffixes in the order of the text
    if rank[i] == 0 {
        h = 0
        continue
    }
    j := sa[rank[i]-1] // the suffix directly before s[i:] in the array
    for i+h < n && j+h < n && s[i+h] == s[j+h] {
        h++
    }
    lcp[rank[i]] = h
    if h > 0 {
        h-- // the lcp drops by at most one
    }
}
```

Go 测试将结果与对随机词的直接计算作比较。

## 不同的子串

LCP 数组可以用来数出一个词的不同因子。暴力方法把所有$n(n + 1)/2$个因子放进一个集合。

::: proposition prop:str-distinct-substrings (不同的子串) {lean="none: the proof needs a bijection between the distinct substrings and the prefixes of the suffixes longer than the lcp, and it is long"}
长度为$n$的词$s$恰好有$n(n + 1)/2 - \sum_{i} \mathrm{lcp}[i]$个不同的非空因子。
:::

::: proof
每个非空因子都是某个后缀的非空前缀。按排序顺序依次处理后缀，数出每个后缀中以前没有作为更早后缀的前缀出现过的前缀。长度至多为$\mathrm{lcp}[i]$的$s[\mathrm{sa}[i]:]$的前缀，已作为$s[\mathrm{sa}[i - 1]:]$的前缀出现过。更长的新前缀$x$没有出现过。若$x$是更早某个后缀$v$的前缀，则位于$v$和$s[\mathrm{sa}[i]:]$之间的每个后缀都以$x$开头，位于$i - 1$的那个也是。所以位于$i$的后缀新增了$(n - \mathrm{sa}[i]) - \mathrm{lcp}[i]$个新因子。长度$n - \mathrm{sa}[i]$加起来是$n(n + 1)/2$。
:::

对 banana，这给出$21 - 6 = 15$个不同的因子。Go 函数`DistinctSubstrings`在$O(n \log n)$步内算出这个数，测试把它与包含所有因子的集合作比较。

## 后缀树

把排序后的后缀画成从根出发的路径。有公共前缀的后缀共用这段前缀的路径，在它们不同的地方分开。然后把每个只有一个子节点的节点链换成一条带词的边。如果没有后缀是另一个后缀的前缀，得到的结果就是$s$的**后缀树**。为确保这一点，在末尾添加一个新字母$\#$，它不在$s$中出现。这棵树有$n + 1$个叶节点，每个对应$s\#$的一个后缀；每个内部节点至少有两个子节点，所以内部节点至多有$n$个。每条边用在$s$中的两个位置来存储它的词，所以这棵树占$O(n)$的空间。

两种结构携带相同的信息。按从左到右的顺序读后缀树的叶节点，每个节点的子节点按首字母顺序排列，就得到后缀数组。两个相邻叶节点的 LCP 是其最低公共祖先路径上词的长度。反过来，用栈扫描后缀数组，就能由$\mathrm{sa}$和$\mathrm{lcp}$在$O(n)$步内构建后缀树。Weiner 在 1973 年给出了线性时间构建这棵树的方法 [@weiner1973]。后缀数组占用的内存更少，配上它的 LCP 数组，就能完成这棵树的大部分工作。

::: check chk:str-lcp
1. 由 abaab 的后缀数组计算它的 LCP 数组，并求它的最长重复因子。
2. $a^n$有多少个不同的非空因子？用@prop:str-distinct-substrings的公式验证。
3. 在@thm:str-kasai的证明中，为什么论证需要$h(i)$至少为 2？当$h(i) = 1$时会发生什么？
:::
