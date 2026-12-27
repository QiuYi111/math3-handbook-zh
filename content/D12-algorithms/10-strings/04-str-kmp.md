---
title: Knuth-Morris-Pratt 算法
---

## 失配后的平移

让模式在移位$s$处对齐，使其前$q$个字母匹配，因此$t[s:s+q] = p[0:q]$。让下一个字母不同：$t_{s+q} \ne p_q$。朴素匹配器移动到移位$s + 1$，并从$p_0$处重新开始。移位$s + d$且满足$0 < d < q$时，只有当$p[0:q-d] = t[s+d:s+q] = p[d:q]$才可能是一个出现位置，也就是说，只有当$p[0:q]$具有长度为$q - d$的边界时才行。这样的最小$d$是$q - \pi(q)$。因此，模式可以一次性移动$q - \pi(q)$。在新的移位处，它的前$\pi(q)$个字母已知匹配，比较继续进行，用$p_{\pi(q)}$与同一个文本字母$t_{s+q}$比较。@fig:str-kmp-shift展示了这样一个步骤。

::: figure fig:str-kmp-shift {fig=d12-str-kmp-shift width=0.85}
模式 ababaca 在文本 ababababacaba 的移位 0 处。有五个字母匹配，而位置 5 处的文本字母 b 与 c 不同。由于$\pi(5) = 3$，模式移动$5 - 3 = 2$，其边界 aba 位于最后三个已匹配字母之下。下一次比较再次在位置 5 进行。
:::

文本指针从不后退。匹配器只保存一个数$q$，即$p$中与目前读过的文本相匹配的那部分的长度，并且它从左到右依次读取$t$的每个字母。

## 匹配器

**Knuth-Morris-Pratt算法**将此规则与@alg:str-prefix-function的前缀函数结合。它依次读取$t_0, t_1, \dots$。下一个字母匹配时，将$q$加1；出现不匹配时，将$q$替换为$\pi(q)$并重新尝试。当$q$达到$m$时，报告一个匹配，并从$\pi(m)$继续，从而发现重叠的匹配。

::: algorithm alg:str-kmp (Knuth-Morris-Pratt 匹配算法)
输入：一个长度为 $n$ 的文本 $t$ 和一个长度为 $m \ge 1$ 的模式 $p$。

1. 由@alg:str-prefix-function计算$\pi$，并设$q = 0$
2. 对于$i = 0, 1, \dots, n - 1$：
3. $\quad$当$q > 0$且$p_q \ne t_i$时：设$q = \pi(q)$
4. $\quad$ 若 $p_q = t_i$：设 $q = q + 1$
5. $\quad$若$q = m$：报告出现位置$i - m + 1$，并设$q = \pi(m)$
:::

```go file=examples/D12/strings/kmp.go region=kmp
q := 0 // the number of letters of p matched so far
for i := 0; i < len(t); i++ {
    for {
        cmp++
        if p[q] == t[i] {
            q++
            break
        }
        if q == 0 {
            break
        }
        q = pi[q] // shift p by q - pi[q]
    }
    if q == m {
        occ = append(occ, i-m+1)
        q = pi[q]
    }
}
```

Go 循环统计模式字母与文本字母的每一次比较，测试检查下一则定理对随机文本给出的界限。本节和上一节的两个算法形式相同。@alg:str-prefix-function是把匹配器用模式对其自身运行，从第二个字母开始。

对于词$x$，设$\sigma(x)$为$p$的最长前缀，它也是$x$的后缀，且比$p$短。匹配器保存$q = \sigma(t[0:i])$。

::: theorem thm:str-kmp (匹配器的正确性与代价) {lean="none: this library has not stated the matcher of Knuth, Morris and Pratt as a program yet"}
在@alg:str-kmp的循环的每一轮$i$开始时，$q = \sigma(t[0:i])$。该算法恰好报告$p$在$t$中出现的所有位置，并且最多进行$2n$次字母比较。使用前缀函数时，它运行$O(n + m)$步。
:::

::: proof
对于$i = 0$，已读文本为空，且$q = 0$。假设在第$i$轮开始时$q = \sigma(t[0:i])$，并设$a = t_i$。$p$的非空前缀如果是$t[0:i+1]$的后缀，就形如$p[0:k+1]$，其中$p[0:k]$是$t[0:i]$的后缀，且$k < m$和$p_k = a$。$p$的前缀中，那些是$t[0:i]$的后缀且比$p$短的前缀为$p[0:q]$及其边界。这两者都是$t[0:i]$的后缀，任何更短的这类前缀都是$p[0:q]$的后缀，也是它的前缀，因此是边界。由@prop:str-border-chain，它们的长度是$q$，集合是$\pi^*(q)$。

第 3 行按从长到短的顺序依次检查这些长度，在第一个满足$k$的$p_k = a$处停下，或在 0 处停下。然后第 4 行把$q$设为$p$的最长前缀的长度，该前缀长度不超过$m$，且是$t[0:i+1]$的后缀。当且仅当$p$在位置$i$结束时，这个长度等于$m$，此时第 5 行报告它。在这种情况下，最长的更短且为后缀的前缀是$p$的最长边界，其长度为$\pi(m)$。在所有情况下，第 5 行之后都有$q = \sigma(t[0:i+1])$。

关于代价，按 Go 函数的做法统计比较次数，其中结束第 3 行的测试也用于第 4 行。每一轮中都有一次比较结束对$t_i$的处理：一次匹配，或在$q = 0$处不匹配。因此共有$n$次这样的比较。其余的比较都是在$q > 0$处不匹配，并且使$q$至少减少 1。$q$的值从 0 开始，从不为负，且每个$i$至多使它增加 1。所以它至多下降$n$次，第二类比较至多有$n$次。由@prop:str-prefix-function-linear，前缀函数增加$O(m)$步。
:::

这个界限又是@prop:str-prefix-function-linear所用的势能论证，势能为$q$。文本中的一个字母仍可能耗费许多次比较。对于$p = a^{m-1}b$和$t = a^{m-1}c$，字母 c 从$q = m - 1$一路降到 0，耗费了$m$次比较。它前面的$m - 1$个字母 a 提高了$q$，为这次下降付了账。

## 匹配器作为自动机

$q$ 的值是读取文本的机器所处的状态。从状态 $q < m$ 出发，字母 $p_q$ 会转移到 $q + 1$。其他任何字母则会沿着从 $q$ 到 $\pi(q)$ 的路径继续，重复尝试，直到匹配一个字母或状态变为 0。@fig:str-automaton 绘制了 ababaca 的状态和转移路径。

::: figure fig:str-automaton {fig=d12-str-automaton width=0.9}
这是匹配$p = \text{ababaca}$的自动机的状态$0, \dots, 7$。从$q$到$q + 1$的实线箭头标着字母$p_q$。一条虚线弧从$q$连回$\pi(q)$，其数值为$\pi(1), \dots, \pi(7) = 0, 0, 1, 2, 3, 0, 1$。用强调色标出的状态 7 表示整个模式已经匹配。
:::

链接可以预先处理。对于每个状态$q$和每个字母$a$，设$\delta(q, a)$为在状态$q$中读取$a$后得到的新状态。然后对其他字母给出$\delta(q, p_q) = q + 1$和$\delta(q, a) = \delta(\pi(q), a)$，其中$\delta(0, a) = 0$对应于$a \ne p_0$。表格共有$(m + 1)\sigma$个条目，填充需要$O(m\sigma)$步。匹配器每读一个文本中的字母就执行恰好一步。这是一个用于识别以$p$结尾的词的确定性有限自动机，这类自动机在组合数学和可计算性理论中被研究。前缀函数以$O(m)$的空间存储相同的自动机，无论字母表的大小如何，但平均每个字母需额外若干步。

::: check chk:str-kmp
1. 运行 @alg:str-kmp 对 $p = \text{aba}$ 在 $t = \text{ababa}$ 上。每个字母后给出 $q$，以及其出现次数。
2. 在@fig:str-kmp-shift中，匹配器跳过了 0 到 2 之间的哪些移位？为什么这些移位不可能是出现位置？
3. 给出模式 ababaca 的$\delta(5, a)$、$\delta(5, b)$和$\delta(5, c)$。
:::
