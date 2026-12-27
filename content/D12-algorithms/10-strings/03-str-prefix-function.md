---
title: 边界与前缀函数
---

## 边界

当朴素匹配器在某个平移处失败时，已匹配的字母是$p$的一个前缀。后面的平移能否成功，只取决于这个前缀。平移$d$能成功，仅当已匹配前缀的最后几个字母与$p$开头的字母相同。由此引出既是词的前缀又是词的后缀的词。

::: definition def:str-border (边界)
词$w$的**边界**是这样一个词：它是$w$的真前缀，也是$w$的后缀。
:::

::: lean def:str-border
:::

空词是每个非空词的边界，而空词本身没有边界。词 abacaba 的边界有 aba、a 和 $\varepsilon$。词 abcd 只有$\varepsilon$。长度为$n$的词若有长度为$k$的边界，则平移$n - k$个位置时会与自身重叠。@fig:str-borders展示了一个较长词的边界。

::: figure fig:str-borders {fig=d12-str-borders width=0.85}
$x = \text{abacabadabacaba}$的非空边界，长度分别为 7、3 和 1。每个边界都画在$x$的开头字母下方，也画在末尾字母下方。每个边界都是它上面那个边界的最长边界。
:::

$w$的边界都是$w$的前缀，所以任意两个边界都可比较：较短的是较长的前缀。较短者也是较长者的后缀，因为两者都是$w$的后缀。所以$w$的较短边界是每个较长边界的边界。这就得到图中的结构。

::: proposition prop:str-border-chain (边界链)
对非空词$w$，设$\beta(w)$为它的最长边界。$w$的边界恰好是这些词：$\beta(w)$、$\beta(\beta(w))$、$\dots$，一直到$\varepsilon$。
:::

::: proof
链中每个词都是前一个词的边界，而且该关系是传递的：前缀的前缀是前缀，后缀的后缀是后缀。所以链中每个词都是$w$的边界。反之，设$u$是$w$的边界。我们对$|w|$作归纳，证明$u$在链中。若$u = \beta(w)$，则成立。否则$|u| < |\beta(w)|$，且由上面的注记，$u$是$\beta(w)$的边界。$\beta(w)$的链就是$w$的链去掉第一项。由归纳，$u$在其中。
:::

::: lean prop:str-border-chain
:::

## 前缀函数

匹配器需要模式所有前缀的边界。由该命题，只需存最长边界的长度。

::: definition def:str-prefix-function (前缀函数)
模式$p$长度为$m$，它的**前缀函数**是$\{1, \dots, m\}$上的函数$\pi$，其中$\pi(q)$是前缀$p[0:q]$的最长边界长度。
:::

::: lean def:str-prefix-function
:::

所以$0 \le \pi(q) < q$，$\pi(1) = 0$。对$p = \text{ababaca}$，值$\pi(1), \dots, \pi(7)$为$0, 0, 1, 2, 3, 0, 1$。例如$\pi(5) = 3$，因为 ababa 的边界是 aba、a 和$\varepsilon$。由@prop:str-border-chain，$p[0:q]$的边界长度为$\pi(q)$、$\pi(\pi(q))$，依此类推直到 0。我们用$\pi^*(q)$表示这个长度集合。

该函数满足一个递推式。$p[0:q+1]$的非空边界形如$u\,p_q$，其中$u$是$p[0:q]$的边界，并且在$p$中后面接着字母$p_q$。所以对满足$p_k = p_q$的最大$k \in \pi^*(q)$，有$\pi(q + 1) = k + 1$；若不存在这样的$k$，则$\pi(q + 1) = 0$。算法从$\pi(q)$开始沿链往下走，直到找到这样的$k$或到达 0。

::: algorithm alg:str-prefix-function (前缀函数)
输入：长度为$m \ge 1$的模式$p$。

1. 设$\pi(1) = 0$和$k = 0$
2. 对$q = 2, \dots, m$：
3. $\quad$当$k > 0$且$p_k \ne p_{q-1}$时：设$k = \pi(k)$
4. $\quad$若$p_k = p_{q-1}$：设$k = k + 1$
5. $\quad$设$\pi(q) = k$
:::

```go file=examples/D12/strings/kmp.go region=prefix-function
k := 0 // k = pi[q-1]
for q := 2; q <= m; q++ {
    for k > 0 && p[k] != p[q-1] {
        k = pi[k] // the next border in the chain
    }
    if p[k] == p[q-1] {
        k++
    }
    pi[q] = k
}
```

在对$q$的循环开始时，变量$k$保存$\pi(q - 1)$，即$p[0:q-1]$的最长边界。第 3 行沿$\pi^*(q - 1)$往下走，从最长的开始；第 4 行扩展第一个后面跟着正确字母的边界。由递推式，结果为$\pi(q)$。Go 函数把$\pi$存入长度为$m + 1$的切片，并让`pi[0]`空着不用。

## 线性时间

内层循环对一个$q$可能运行很多次。对$p = a^{m-1}b$，它在$q = m$处运行$m - 2$次，即在连续一串 a 之后加上字母 b 时。所有$q$的总次数仍然很小。

::: proposition prop:str-prefix-function-linear (线性时间求前缀函数) {lean="none: this library has the prefix function, but not the program that computes it with a count of its steps"}
@alg:str-prefix-function总计至多运行第 3 行的循环$m - 1$次。所以它用$O(m)$步算出$\pi$。
:::

::: proof
使用势能法（@thm:amz-potential-method），取势能$\Phi = k$。它从 0 开始，从不为负。第 3 行每转一次花费一步，并使$k$至少减少 1，因为$\pi(k) < k$。所以它的摊还代价至多为 0。第 4 行使$k$至多增加 1，每个$q$一次，所以外层循环每次转动的摊还代价（不含第 3 行）是$O(1)$。$k$的总上升至多为$m - 1$，总下降也同样至多如此，这就界定了第 3 行的转动次数。
:::

同样的计数还给出关于该函数本身的一个事实。它的值从$q$到$q + 1$至多增加 1，总下降至多等于总上升。@exr:str-pi-changes询问其推论。

::: check chk:str-prefix-function
1. 求 aabaaab 和 abcabcab 的所有边界。
2. 用@alg:str-prefix-function计算$p = \text{aabaabaaa}$的$\pi(1), \dots, \pi(9)$。
3. 对$p = a^m$，$\pi(q)$是什么？第 3 行运行多少次？
:::
