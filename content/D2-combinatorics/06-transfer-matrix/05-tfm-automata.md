---
title: 有限自动机与模式
---

读取单词一个字母一次的状态图称为有限自动机。本节定义自动机及其所接受的语言，证明每种此类语言都有一个有理生成函数，并计算避开给定模式的单词数量。对于模式，答案具有闭式解，由Guibas和Odlyzko得出，且解决了硬币抛掷游戏的问题。

## 自动机与正则语言

固定一个有限字母表$\Sigma$，包含$q$个字母。语言是定义在$\Sigma$上的词的集合，其生成函数为$\sum_n \ell_n x^n$，其中$\ell_n$表示该语言中长度为$n$的词的个数。

::: definition def:tfm-automaton (有限自动机)
$\Sigma$上的一个**有限自动机**由以下部分组成：有限的$S$状态集合、一个起始状态$s_0 \in S$、一个由接受状态组成的集合$F \subseteq S$，以及一个函数$\delta : S \times \Sigma \to S$，即转移函数。自动机从状态$s_0$出发，依次经过状态$s_i = \delta(s_{i-1}, a_i)$来读入词语$a_1 a_2 \cdots a_n$；当$s_n \in F$时，自动机接受这个词语。
:::

::: lean def:tfm-automaton
:::

我们画自动机时，把它画成一个有向图：对每个状态$s$和每个字母$a$，画一条带标号$a$的边$s \to \delta(s, a)$。每个状态从它出发都有$q$条边，每个字母一条，所以一个词就等同于从$s_0$出发、长度相同的路径。这类自动机称为确定性自动机，我们只用这类自动机。

::: definition def:tfm-regular-language (正则语言)
一种语言是**正则语言**，当且仅当它是某个有限自动机所接受的词的集合。
:::

::: lean def:tfm-regular-language
:::

不含两个相邻的 1 的词构成一个正则语言。它的自动机取@fig:tfm-state-graph中的状态 0 和 1（表示最后一个字母），这两个状态都是接受态；另外还有一个非接受态，自动机在第一次遇到 11 时进入它，并且再也不离开。起始状态是 0，就好像这个词前面有一个 0。

::: theorem thm:tfm-automaton-rational (正则语言具有有理生成函数。) {lean="none: needs Cramer's rule over power series for the DFA matrix"}
设$L$为某个有限自动机接受的语言，该自动机的状态为$1, \dots, m$；设$A$为一个$m \times m$矩阵，它的元素$a_{st}$是满足$\delta(s, a) = t$的字母$a$的个数。则
$$ \sum_{n \ge 0} \ell_n x^n = \mathbf{e}^{\mathsf T} (I - xA)^{-1} \mathbf{f} , $$
其中$\mathbf{e}$标记起始状态，$\mathbf{f}$标记接受状态。因此，$L$的生成函数是两个多项式之商，分母为$\det(I - xA)$。
:::

::: proof
每个长度为$n$的词，都对应一条从$s_0$出发、长度为$n$的游走；反过来，每条这样的游走也对应一个词，因为从一个状态出发的各条边标着不同的字母。当游走终止于$F$时，这个词属于$L$。因此$\ell_n = \sum_{t \in F} (A^n)_{s_0 t}$，其余部分由@thm:tfm-transfer给出。
:::

逆命题不成立：有理生成函数不一定来自正规语言。Kleene在1956年证明，正规语言恰好就是由正则表达式描述的语言，而正则表达式是用并、连接和重复运算由字母构造出来的。1959年，Rabin和Scott证明：允许在多个转移之间选择的自动机，所接受的语言并不比@def:tfm-automaton中的自动机多。D9讨论了这两方面内容。

## 模式的自动机

设$w = w_1 w_2 \cdots w_k$是一个词，称为模式。如果$w$是$u$中连续的一段字母，就说词$u$包含$w$；否则称$u$避开$w$。为了在读入$u$的过程中判断是否出现模式，自动机记录如下长度：$w$中既是到目前为止所读字母的后缀、又是其前缀的最长前缀的长度。这样就得到状态$0, 1, \dots, k$，其中$k$表示$w$已经出现。

从状态$j < k$出发，字母$w_{j+1}$导向状态$j + 1$。其他任何字母$a$都会导向一个更短的状态，且该状态可从较小的情况中找到。设$f(j)$为自动机读取$w_2 \cdots w_j$后的状态，即前缀去掉其首字母。$w$的最长前缀若终止于文本$w_1 \cdots w_j a$，则其长度小于$j + 1$，因此是$w_2 \cdots w_j a$的后缀，且为$\delta(j, a) = \delta(f(j), a)$。状态$f(j)$是Knuth、Morris和Pratt的失败链接，它们满足$f(j + 1) = \delta(f(j), w_{j+1})$。模式0110的自动机绘制于@fig:tfm-automaton。

::: figure fig:tfm-automaton {fig=d2-tfm-automaton width=0.95}
模式0110在字母0和1上的自动机。状态$j$是0110的、以已读文本结尾的最长前缀的长度。正向边读取模式的下一个字母；彩色边是回退步骤，由失败链接得到。状态4不再接受任何输入，所有边都留在状态4上。
:::

::: algorithm alg:tfm-pattern-automaton (模式的自动机)
1. 输入：字母表$\Sigma$上的模式$w_1 \cdots w_k$；输出：对$0 \le j \le k$的转移$\delta(j, a)$
2. $f \leftarrow 0$
3. 对于$j = 0, 1, \dots, k$：
4. | 对于每个字母 $a$：如果 $j = k$，则 $\delta(j, a) \leftarrow k$；否则如果 $a = w_{j+1}$，则 $\delta(j, a) \leftarrow j + 1$；否则如果 $j = 0$，则 $\delta(0, a) \leftarrow 0$；否则 $\delta(j, a) \leftarrow \delta(f, a)$
5. | 若 $1 \le j < k$: $f \leftarrow \delta(f, w_{j+1})$
6. 返回 $\delta$
:::

`Automaton`的`examples/D2/transfer`函数是字母从0开始索引的算法：

```go file=examples/D2/transfer/transfer.go region=kmp
fail := 0 // the state of the automaton on w[1:q]
for q := 0; q <= k; q++ {
    delta[q] = make([]int, len(alphabet))
    for a := range alphabet {
        switch {
        case q == k:
            delta[q][a] = k
        case w[q] == alphabet[a]:
            delta[q][a] = q + 1
        case q == 0:
            delta[q][a] = 0
        default:
            delta[q][a] = delta[fail][a]
        }
    }
    if q > 0 && q < k {
        fail = delta[fail][indexOf(alphabet, w[q])]
    }
}
```

避开$w$的词，就是从0出发、始终停留在状态$0, \dots, k - 1$中的游走，所以由@thm:tfm-automaton-rational，它们的生成函数是有理函数。它有闭式，这取决于$w$如何与自身重叠。

## 相关多项式

::: definition def:tfm-correlation-polynomial (相关多项式)
设$w$为长度为$k$的词。$w$的**相关多项式**是
$$ c_w(x) = \sum_{i=0}^{k-1} c_i x^i , $$
当$c_i = 1$的末尾$k - i$个字母是其开头$w$个字母时，为$k - i$；否则为$c_i = 0$。
:::

::: lean def:tfm-correlation-polynomial
:::

所以$c_i = 1$当$w$与其自身向右移动$i$位后，在重叠部分处相等。始终$c_0 = 1$。对于0110，其复制向右移动3位，在字母0处重叠，因此$c_{0110}(x) = 1 + x^3$。对于0101，其复制向右移动2位，在01处重叠，因此$c_{0101}(x) = 1 + x^2$。对于0000，所有位移都成立且$c(x) = 1 + x + x^2 + x^3$。

::: theorem thm:tfm-pattern-avoid (桂巴斯和奥德利茨科) {lean="none: the Guibas-Odlyzko equations, long"}
设$w$是字母表大小为$q$上的长度为$k$的词。避开$w$的词所对应的生成函数为
$$ f(x) = \frac{c_w(x)}{x^k + (1 - qx) \, c_w(x)} . $$ {#eq:tfm-pattern-avoid}
:::

::: proof
设$g(x)$是这样一类词的生成函数，$w$只在词尾出现一次。给一个不含$w$的词添上一个字母，得到的词要么仍不含$w$，要么只在末尾出现$w$。这两类中的每个非空词都能用这种办法得到，而且只能得到一次。因此
$$ f(x) + g(x) = 1 + q x f(x) . $$
现在取一个避开$w$的词$u$，在后面接上$w$。在词$uw$中，$w$第一次出现的位置终止于位置$\lvert u \rvert + k - i$，其中某个$i$满足$0 \le i < k$，因为它不可能终止于$u$之内。那么这次出现的最后$k - i$个字母，就是$w$的前$k - i$个字母；所以$c_i = 1$，而$uw$是一个由$g$计数的词后接$w$的最后$i$个字母得到的词。由$g$计数的每个词，以及满足$c_i = 1$的每个$i$，都按这种方式各得到一个$u$。因此
$$ x^k f(x) = g(x) \, c_w(x) . $$
将$g = x^k f / c_w$代入第一个方程，求解$f$。
:::

对于$w = 11$，相关多项式是$1 + x$，而@eq:tfm-pattern-avoid给出$(1 + x)/(1 - x - x^2)$，即斐波那契数列$1, 2, 3, 5, \dots$再次出现。对于0110和0101，分母分别是$1 - 2x + x^3 - x^4$和$1 - 2x + x^2 - 2x^3 + x^4$，因此这两个模式被不同数量的字避免，尽管它们长度相同。测试将@eq:tfm-pattern-avoid与自动机及所有字的计数进行比较，针对长度不超过5的模式。

## 等待模式出现

抛一枚公平硬币，正面记0，反面记1。设$T$是直到模式$w$首次出现时的抛掷次数。长度为$n$的词等可能，所以$P(T > n) = a_n / 2^n$，其中$a_n$是长度为$n$且避开$w$的词数。$T$的平均值为$\sum_{n \ge 1} n P(T = n)$，它等于$\sum_{n \ge 0} P(T > n)$；这通过把第$j = 0, \dots, n - 1$行中的项$P(T = n)$逐项相加得到。

::: proposition prop:tfm-waiting-time (一个模式的等待时间) {lean="none: needs probability on words; rests on thm:tfm-pattern-avoid"}
对于长度为$k$、字母表大小为$q$的随机模式$w$，直到$w$首次出现时，平均需要读入的字母数为
$$ q^k c_w(1/q) = \sum_{i \,:\, c_i = 1} q^{k - i} . $$ {#eq:tfm-waiting-time}
:::

::: proof
平均值为$\sum_n a_n q^{-n} = f(1/q)$。该级数收敛，因为在每块$k$个字母中，模式出现的概率为$q^{-k}$，所以$P(T > jk) \le (1 - q^{-k})^j$。在$x = 1/q$处，因子$1 - qx$为0，因此由@eq:tfm-pattern-avoid得到$f(1/q) = c_w(1/q) / q^{-k}$。
:::

对于一枚公平硬币，模式0110平均需要$16 + 2 = 18$次抛掷，而0101需要$16 + 4 = 20$次，而0011只需要16次。能与自身重叠的模式出现得更慢。它的出现会成簇，例如在01010中；而在一长串抛掷中，每个长度为4的模式平均每16个位置出现一次，因此各簇必须相隔更远。

## 彭尼游戏

两名玩家各选一个长度为3的模式，然后抛硬币，直到其中一个模式出现。先出现自己模式的玩家获胜。Penney于1969年提出这个游戏。令人意外的是，后手玩家总能选出一个胜率更高的模式。对于两个长度为$k$的词$u$和$v$，Conway的数值是
$$ uv = \sum_{m=1}^{k} 2^{m-1} \, [\text{the last } m \text{ letters of } u \text{ are the first } m \text{ letters of } v] . $$

::: corollary cor:tfm-penney (康威规则) {lean="none: rests on the waiting time"}
设$A$和$B$为两个长度为$k$的不同模式。在公平硬币抛掷中，$B$出现在$A$之前的机会是$(AA - AB) : (BB - BA)$。
:::

::: proof
设$f$计数同时避开这两个模式的词，设$g_A$和$g_B$分别计数以$A$或以$B$结尾、且在此之前两个模式都没出现过的词。把一个$A$接在由$f$计数的词$u$后面。如同@thm:tfm-pattern-avoid的证明，$uA$中任一模式的首次出现，是一个$A$或一个$B$，它的最后$k - i$个字母是$A$的前$k - i$个字母。因此
$$ x^k f = g_A \, c_{AA} + g_B \, c_{BA} , \qquad x^k f = g_A \, c_{AB} + g_B \, c_{BB} , $$
第二式则是接上$B$得到的。这里，找出所有满足以下条件的$i$，把对应的$x^i$相加，所得的和就是$c_{UV}(x)$。条件是$U$的最后$k - i$个字母正好是$V$的前$k - i$个字母。当$x = 1/2$时，$2^k c_{UV}(1/2) = 2 \, UV$。此时$g_A(1/2)$和$g_B(1/2)$分别是$A$和$B$先出现的概率$p_A$和$p_B$。因此$p_A \, AA + p_B \, BA = p_A \, AB + p_B \, BB$，整理得$p_B (BB - BA) = p_A (AA - AB)$。
:::

对于$A = 111$，回应$B = 011$有$AA = 7$，$AB = 0$，$BB = 4$和$BA = 3$，因此$B$以赔率$7 : 1$先出现。事实上，只有当最初三次抛掷是111时，111才先出现，因为如果之前出现过0、后面又接上11，就会先出现011。@fig:tfm-penney列出了每个模式的最佳回应。这些回应构成一个循环：001被100击败，100被110击败，110被011击败，011被001击败，所以没有哪个模式是最好的。

::: figure fig:tfm-penney {fig=d2-tfm-penney width=0.9}
长度为3的八个模式及其在彭尼游戏中的最佳回应，以及回应获胜的赔率。对$a b c$的回应是$\bar b a b$，其中$\bar b$是另一个字母。彩色箭头构成循环$001 \to 100 \to 110 \to 011 \to 001$，其中每个模式都被下一个模式击败。
:::

::: check chk:tfm-automata
1. 求0010的相关多项式，以及避开它的二进制词的生成函数。
2. 抛公平硬币，直到111出现，平均需要抛多少次？直到101出现呢？
3. 用康威规则求100比000先出现的赔率。
:::
