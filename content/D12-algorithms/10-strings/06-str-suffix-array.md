---
title: 后缀数组
---

## 排序后缀

目前的匹配器会为每个模式读一遍整个文本。当同一文本要被多次搜索时，比如基因组或书库，先预处理文本是值得的。$p$在$s$中的每次出现，都是$s$的某个后缀的前缀。若将后缀排序，以$p$开头的后缀会排在一起，用二分查找就能找到它们。

顺序是字典的顺序。对于单词 $u \ne v$，若 $u < v$ 成立，当且仅当 $u$ 是 $v$ 的真前缀，或者在它们第一个不同的位置上，$u_j < v_j$ 大于 $j$。这就是字典序。它是在单词上的全序，也是 Go 中字符串比较 `u < v` 的顺序。

::: definition def:str-suffix-array (后缀数组)
设$s$为长度为$n$的词。$s$的**后缀数组**是$\{0, \dots, n - 1\}$的一个排列$\mathrm{sa}$，使得
$$ s[\mathrm{sa}[0]:] < s[\mathrm{sa}[1]:] < \dots < s[\mathrm{sa}[n-1]:] . $$
其逆是排名：$\mathrm{rank}[i] = r$当且仅当$\mathrm{sa}[r] = i$。
:::

::: lean def:str-suffix-array
:::

这些后缀各不相同，因为长度不同，所以顺序是严格的，数组是唯一的。对$s = \text{banana}$，排好序的后缀是 a、ana、anana、banana、na、nana 和$\mathrm{sa} = (5, 3, 1, 0, 4, 2)$。@fig:str-suffix-array列出了它们，并附上下节的 lcp 数组。该数组占$n$个字的内存。它不存储字母，因为每个后缀由其起点给出。

::: figure fig:str-suffix-array {fig=d12-str-suffix-array width=0.8}
banana 的后缀排序结果，附$\mathrm{sa}[i]$和$\mathrm{lcp}[i]$。每个后缀的阴影字母是它与上一个后缀的公共前缀。lcp 值之和为 6，banana 有$21 - 6 = 15$个不同的非空子串。
:::

比较排序用$O(n \log n)$次比较来排好后缀。但比较两个后缀可能要多读$n$个字母，例如$s = a^n$。所以这种直接方法在最坏情况下需要$O(n^2 \log n)$步。

## 前缀倍增

前缀倍增法按后缀的前$k$个字母排序，$k = 1, 2, 4, \dots$，直到所有后缀都能区分开。设$r_k(i)$为词$s[i:i+k]$在词$s[j:j+k]$中的排名，最小的排名为 1，相同的词排名相同。这里$s[i:i+k]$表示：当$i + k > n$时，它等于$s[i:]$，即长度短于$k$的词。规定$r_k(i) = 0$当$i \ge n$，这使空词排在所有其他词之前。

::: theorem thm:str-prefix-doubling (长度加倍) {lean="none: this library has suffix arrays, but not the ranks of the factors whose length is a power of two"}
对于$s$的位置$i$和$j$，以及$k \ge 1$，$s[i:i+2k] < s[j:j+2k]$当且仅当数对$(r_k(i), r_k(i+k))$在字典序下小于$(r_k(j), r_k(j+k))$。两个词相等当且仅当数对相等。
:::

::: proof
记$s[i:i+2k] = xy$，其中$x = s[i:i+k]$和$y = s[i+k:i+2k]$，并同样记$s[j:j+2k] = x'y'$。若$x$和$x'$在某处不同，则$xy$和$x'y'$的第一处差异也在那里，且$r_k(i)$和$r_k(j)$的大小关系与$x$和$x'$相同。若$x$是$x'$的真前缀，则$|x| < k$，所以$x$到达$s$的末尾。于是$y$为空，且$xy = x$是$x'y'$的真前缀；同样有$r_k(i) < r_k(j)$。$x'$是$x$的真前缀时情形相同。若$x = x'$，则$xy$和$x'y'$的顺序就是$y$和$y'$的顺序，也就是$r_k(i+k)$和$r_k(j+k)$的顺序。最后一条结论：因为当$|x| < k$时$y$为空，所以$xy = x'y'$当且仅当$x = x'$且$y = y'$。
:::

这样，一轮通过排列数对把$r_k$变为$r_{2k}$。数对的元素都在$\{0, \dots, n\}$中，所以两趟计数排序的基数排序可在$O(n)$步内排好它们（@alg:srt-radix-sort，@prop:srt-radix-correct）。它先按第二个元素排序，再按第一个元素稳定排序。扫描排好的数对即可得到新排名。

::: algorithm alg:str-suffix-array (用前缀倍增构造后缀数组)
输入：一个长度为$n \ge 1$的词$s$。

1. 对于每一个$i$，设$r(i)$为字母$s_i$在字母$s$中的序数，并定义$k = 1$
2. 重复：
3. $\quad$ 用基数排序按数对$(r(i), r(i+k))$排列各位置，其中$i + k \ge n$时取$r(i+k) = 0$；记所得顺序为$\mathrm{sa}$
4. $\quad$ 按$\mathrm{sa}$的顺序，从 1 起给相等的数对分配相同的新排名，并用新排名替换$r$
5. $\quad$ 若排名为$1, \dots, n$：返回$\mathrm{sa}$；否则设$k = 2k$
:::

```go file=examples/D12/strings/suffix.go region=suffix-array
for k := 1; ; k *= 2 {
    maxr := max(n, 256) + 1
    second := func(i int) int { // the rank of the second half, 0 if it is empty
        if i+k < n {
            return rank[i+k]
        }
        return 0
    }
    // radix sort as in Chapter 2: by the second key, then stably by the first
    sa = countingSort(sa, second, maxr)
    sa = countingSort(sa, func(i int) int { return rank[i] }, maxr)
    tmp[sa[0]] = 1
    for j := 1; j < n; j++ { // new ranks: equal pairs get equal ranks
        a, b := sa[j-1], sa[j]
        tmp[b] = tmp[a]
        if rank[a] != rank[b] || second(a) != second(b) {
            tmp[b]++
        }
    }
    copy(rank, tmp)
    if rank[sa[n-1]] == n { // all ranks distinct: done
        break
    }
}
```

Go 函数按字节值加 1 给字母排名，得到的顺序与密集排名相同。因此它的计数排序有$\max(n, 256) + 1$个键。@fig:str-doubling展示了 banana 的各轮结果。

::: figure fig:str-doubling {fig=d12-str-doubling width=0.85}
banana 的前缀倍增各轮结果。每行是一个后缀，由其起点$i$标出。每组列显示后缀的前 1、2 或 4 个字母，以及该词的排名。处理 4 个字母这一轮之后，六个排名各不相同，由此得到$\mathrm{sa} = (5, 3, 1, 0, 4, 2)$。
:::

经过处理$2k$个字母的一轮后，根据@thm:str-prefix-doubling并对轮数归纳，排名就按后缀的前$2k$个字母排序。一旦$2k \ge n$，后缀的前$2k$个字母就是整个后缀，所以所有排名都不相同。因此最多进行$\lceil \log_2 n \rceil$轮，每轮$O(n)$步，该方法共需$O(n \log n)$步。循环常常提前结束：当最长重复因子的长度小于$2k$时，循环就停止。

## 在后缀数组中查找

设$p$长度为$m$。以$p$为开头的后缀构成$\mathrm{sa}$中一段连续的条目。事实上，若$u < v < w$，且$u$与$w$都以$p$开头，则$v$也如此。两次二分查找即可找到该块的两端。第一次找出最小的$i$，使得把后缀截取为$m$个字母时$s[\mathrm{sa}[i]:] \ge p$。第二次找出最小的$i$，其后缀不以$p$开头。

::: algorithm alg:str-sa-search (在后缀数组中查找)
输入：词$s$，其后缀数组$\mathrm{sa}$，以及长度为$m$的模式$p$。

1. 用二分查找找出最小的$\ell$，使得$s[\mathrm{sa}[\ell]:]$的前$m$个字母不小于$p$
2. 从$\ell$开始用二分查找，找出最小的$h \ge \ell$，使得$s[\mathrm{sa}[h]:]$不以$p$开头，或$h = n$
3. 返回区间$[\ell, h)$：$p$在$\mathrm{sa}[\ell], \dots, \mathrm{sa}[h - 1]$中的各次出现
:::

```go file=examples/D12/strings/suffix.go region=sa-search
less := func(i int) bool { // is the suffix at sa[i], cut to len(p), smaller than p?
    suf := s[sa[i]:]
    if len(suf) > len(p) {
        suf = suf[:len(p)]
    }
    return suf < p
}
lo, hi := 0, len(sa)
for lo < hi { // the first suffix that is not smaller than p
    mid := (lo + hi) / 2
    if less(mid) {
        lo = mid + 1
    } else {
        hi = mid
    }
}
first := lo
hi = len(sa)
for lo < hi { // the first suffix that does not start with p
    mid := (lo + hi) / 2
    suf := s[sa[mid]:]
    if len(suf) >= len(p) && suf[:len(p)] == p {
        lo = mid + 1
    } else {
        hi = mid
    }
}
```

::: proposition prop:str-sa-search (一次查找的代价) {lean="none: the statement counts the comparisons of a binary search in a suffix array, and this library has not stated this search yet"}
@alg:str-sa-search在$s$中找出$p$的全部$k$次出现，共做$O(m \log n)$次字母比较，并用$O(m \log n + k)$步将它们列出。
:::

::: proof
以$p$开头的后缀构成一段，该段之前被截断的后缀都小于$p$。所以第 1 行的检验沿数组由假变真，二分查找能找到这个变化点。第 2 行的检验“以$p$开头”从$\ell$起由真变假。每次二分查找探查$O(\log n)$次，每次探查至多比较$m$个字母。
:::

Manber 和 Myers 记录每个查找区间两端与$p$的公共前缀长度，把一次查找的时间降到$O(m + \log n)$[@manber1993]。前缀倍增不是最快的构造方法。对于元素取遍整数$\{1, \dots, n\}$的词，可以在$O(n)$步内建好后缀数组[@karkkainen2006]。该方法对长度为原长三分之二的词递归排序，从而排好位置$i \not\equiv 0 \pmod 3$处的后缀，再合并其余后缀。Go 标准库在包`index/suffixarray`中提供了同类的索引。

::: check chk:str-suffix-array
1. 给出 abaab 的后缀数组。
2. 在 aaaa 上运行@alg:str-suffix-array的各轮。需要多少轮？
3. 在 banana 中用@alg:str-sa-search查找 an。两次查找返回的区间是什么？
:::
