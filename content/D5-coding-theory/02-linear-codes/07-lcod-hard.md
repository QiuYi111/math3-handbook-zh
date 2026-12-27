---
title: 解码通常很困难
---

比遍历所有码字并查阅@sec:lcod-syndrome表的方法更好。它适用于每一个线性码，但仍然较慢。

## 猜猜哪里出错了

设$c$被发送，$y = c + e$被接收，且仅有少量错误。若我们猜测$k$个位置无误，且这些位置构成一个信息集，则$y$和$c$在这些位置上达成一致，从而确定码字。这称为信息集解码。

::: algorithm alg:lcod-isd (信息集解码)
输入：一个$[n, k]_q$码的生成矩阵$G$，一个字$y$，错误个数的上界$t$，以及猜测次数的上限。

1. 重复以下步骤，直至达到上限
2. | 随机选择一个包含$k$个位置的集合$I$
3. | 若$G_I$是奇异的，则转至下一个猜测
4. | 计算$c' = y_I G_I^{-1} G$，即与$y$在$I$上一致的码字
5. | 若 $d(y, c') \le t$，则返回 $c'$
6. 返回“未找到”
:::

```go file=examples/D5/linear/linear.go region=isd
k := len(g)
for guess := 1; guess <= limit; guess++ {
    set := rng.Perm(n)[:k]
    c, ok := Agree(g, y, set) // the codeword that equals y on set
    if ok && bits.OnesCount64(c^y) <= t {
        return c, guess, true
    }
}
return 0, limit, false
```

函数`Agree`对$I$中的列做高斯消元，所以一次猜测大约需要$k^2 n$次$\mathbb{F}_q$中的运算。

::: proposition prop:lcod-information-set-decoding (信息集解码) {lean="none: the expected number of tries over random information sets; there is no probability model of the algorithm in the module"}
设$C$是一个$[n, k, d]_q$码，满足$d \ge 2t + 1$；设$c \in C$，且设$y = c + e$，其中$w = \operatorname{wt}(e) \le t$。

1. 如果@alg:lcod-isd返回一个字，那么它就是$c$。一次猜测$I$恰好返回$c$，当且仅当$I$是信息集，且$e$在$I$上为零。
2. 设$P$为这种猜测的概率。则$P > 0$。最多经过$m$次猜测，该算法失败的概率为$(1 - P)^m$，平均猜测次数为$(1 - (1 - P)^m)/P \le 1/P$。
3. 我们有
$$ P \le \binom{n - w}{k} \Big/ \binom{n}{k} , $$ {#eq:lcod-isd-bound}
当每组$k$个位置构成信息集时，等号成立。
:::

::: proof
第一部分中，返回的字$c'$是一个满足$d(y, c') \le t$的码字。由@thm:chan-correct-detect，$c$是与$y$距离不超过$t$的唯一码字，因此$c' = c$。设$I$是一个信息集。如果$e$在$I$上为零，则$c$与$y$在$I$上一致，并且是唯一这样一致的码字，所以$c' = c$，且$c$通过检验。如果$c' = c$，则$c$与$y$在$I$上一致，所以$e$在$I$上为零。

第二部分中，必须找到一个好的集合。设$S$是$e$为零的那$n - w$个位置组成的集合。在$S$上为零的码字，其权重至多为$w \le t < d$，所以它是零。因此映射$u \mapsto u G_S$是一一的，矩阵$G_S$的秩为$k$，且其中有$k$列线性无关。这些列的位置构成$S$内的一个信息集。所以$P > 0$。各次猜测相互独立。前$j$次猜测都失败的概率为$(1 - P)^j$，并且恰好在这种情况下才会进行第$j + 1$次猜测。猜测次数的平均值就是这些概率对$j = 0, \dots, m - 1$求和（@thm:linearity-expectation-finite），这是一个几何级数，其值为$(1 - (1 - P)^m)/P$。

第3部分中，在$\binom{n}{k}$个集合里，有$\binom{n - w}{k}$个避开$w$个错误位置，好的猜测就是其中之一。
:::

对于一个随机的二元生成矩阵，每个$G_I$都是均匀随机的$k \times k$矩阵。由@eq:lcod-full-rank可知，当$k$较大时，它以约$0.29$的概率可逆。因此，对于一个典型的二元码，$P$大约是$0.29$倍的界限@eq:lcod-isd-bound。

::: example ex:lcod-isd (猜测的次数)
取 $n = 100$ 和 $k = 50$。对于 $w = 5$ 个错误，界为 $\binom{95}{50}/\binom{100}{50} = 0.0281$。在因子 $0.2888$ 下，平均约需 123 次猜测，而码字有 $2^{50}$ 个。对于 10 个错误，约需 5800 次猜测。对于 20 个错误，平均约需 3900 万次猜测才能找到发送的码字，但算法在此之前就已返回一个错误的词。不存在满足 $d \ge 41$ 的 $[100, 50]$ 码，因为以码字为中心、半径为 20 的球无法放入 $\mathbb{F}_2^{100}$ 中。对于随机码，许多其他码字位于距离 $y$ 不超过 20 的范围内，而在 $t = 20$ 时，其中之一很快就会通过检验。@fig:lcod-isd 给出了最多 25 个错误时的界。

我们还用程序对一个随机$[60, 20]$码运行了 1000 次，该码满足$d = 12$，并加入了 5 个随机错误。程序总能找出发送的码字，平均需要$28.9$次猜测。公式$1/P$给出$28.7$。
:::

::: figure fig:lcod-isd {fig=d5-lcod-isd width=1}
随机选取100个位置中的50个位置，避免$e$错误的概率，对于$n = 100$和$k = 50$（点）。坐标轴为对数刻度。每项错误至少造成2倍代价，因此没有任何点位于直线$2^{-e}$之上。
:::

界限@eq:lcod-isd-bound是因子$(n - k - i)/(n - i)$的乘积，对应于$i = 0, \dots, w - 1$。每个因子都不超过第一个因子，因此该界限不超过$(1 - k/n)^w$。对于固定的速率$R = k/n$，直到找到$c$所需的平均猜测次数至少为$(1 - R)^{-w}$。如果$w$与$n$成正比，则该值关于$n$呈指数增长。目前尚无已知方法能对一般编码去除这种指数性。

## NP难

一个决策问题属于 NP 类，如果每个“是”的答案都有一个能在多项式时间内验证的证明。一个问题称为 NP 难的，如果它有某个多项式时间算法，就能为 NP 中的每个问题给出多项式时间算法。目前不知道任何 NP 难问题有这样的算法@garey1979。

::: proposition prop:lcod-hard (解码是NP难的) {lean="none: Mathlib has no NP-hardness"}
以下决策问题是 NP 难的。给定 $\mathbb{F}_2$ 上的一个 $r \times n$ 矩阵 $H$、一列 $s \in \mathbb{F}_2^r$ 和一个整数 $w \ge 0$，是否存在一个词 $e \in \mathbb{F}_2^n$，满足 $H e^{\mathsf T} = s$ 且 $\operatorname{wt}(e) \le w$？
:::

这是 Berlekamp、McEliece 和 van Tilborg 的一个定理@berlekamp1978，@exr:lcod-hardness 给出了证明的主要步骤。该问题要求求陪集首的权重。一个能为每个线性码找到最近码字的解码器就能解决它：用消元法求 $H y^{\mathsf T} = s$ 的解 $y$。若无解，则答案为否。否则把 $y$ 解码为 $D(y)$，并比较 $y - D(y)$ 的权重与 $w$。

::: remark rem:lcod-hard-limits (该命题没有说明的内容)
当矩阵是输入的一部分时，问题很难。对某一类固定的码，可能有快速解码器，例如汉明码。该命题还针对最坏情况，对随机码没有说明。
:::

## 难题保守秘密 {#sec:lcod-link-d12 link=D12}

1978 年，McEliece 提出了一个基于这一难题的密码系统。接收方选择一个有快速解码器的码，并对其保密。公开的只有一个用可逆矩阵和置换混合后的生成矩阵。发送方用它编码消息，并故意加入错误。自然的攻击方法是信息集解码。D12 定义了这种系统“安全”的含义。

::: check chk:lcod-hard
1. 对于 $n = 7$、$k = 4$ 和一个错误，计算界 @eq:lcod-isd-bound。对于汉明码且错误在位置 1，计算 $P$ 本身。
2. 为什么 @alg:lcod-isd 需要生成矩阵，却不需要错误综合征表？
3. 汉明码有快速解码器。为什么这与 @prop:lcod-hard 不矛盾？
:::
