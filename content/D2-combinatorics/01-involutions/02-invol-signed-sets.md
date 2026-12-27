---
title: 带符号集合与对合
---

很多计数公式都带符号：二项式系数的交错和、容斥原理，以及行列式的公式。带符号的和就是正项之和减去负项之和。本节给出计算这类和的一种统一方法：把正项与负项配对，再数剩下多少。

## 带符号的集合

::: definition def:invol-signed-set (带符号集合)
一个**带符号集合**是一个有限集合$A$，配有一个函数$\operatorname{sgn}: A \to \{1, -1\}$。它的[带符号和]{.idx}是
$$ \sum_{a \in A} \operatorname{sgn} a = \lvert A^+ \rvert - \lvert A^- \rvert , $$
其中$A^+$和$A^-$分别是符号为$1$和符号为$-1$的元素。
:::

::: lean def:invol-signed-set
:::

对于$[n]$的子集构成的带符号集合，通常的符号是$(-1)^{\lvert S \rvert}$。取这个符号时，$[n]$的所有子集的带符号和为$\sum_k (-1)^k \binom{n}{k}$；由@eq:bin-alternating可知，对$n \ge 1$它等于$(1 - 1)^n = 0$。带符号集合也可以带权重，这时它的生成函数是$\sum_{a} \operatorname{sgn}(a)\, x^{w(a)}$，这是一个系数为带正负号的整数的级数。

## 反转符号的对合

::: definition def:invol-sign-reversing (改变符号的对合)
集合$A$上的**对合**是指满足$\iota(\iota(a)) = a$对每个$a \in A$都成立的映射$\iota: A \to A$。满足$\iota(a) = a$的元素称为$\iota$的[不动点]{.idx}，$\operatorname{Fix} \iota$是不动点的集合。如果$A$是有符号集合，那么当……时，$\iota$称为**改变符号的对合**。
$$ \operatorname{sgn} \iota(a) = -\operatorname{sgn} a \qquad \text{for every } a \notin \operatorname{Fix} \iota . $$
:::

::: lean def:invol-sign-reversing
:::

一个对合是一个双射，因为它等于它的逆映射。它将$A$分为不动点和成对的元素$\{a, \iota(a)\}$，其中$a \neq \iota(a)$。当$\iota$改变符号时，每一对包含一个正数和一个负数。

::: theorem thm:invol-signed-sum (带符号的和是固定点的带符号计数。)
设$\iota$是 Signed set $A$的一个符号反转自反变换。则
$$ \sum_{a \in A} \operatorname{sgn} a = \sum_{a \in \operatorname{Fix} \iota} \operatorname{sgn} a . $$ {#eq:invol-signed-sum}
如果$A$也有权重且$w(\iota(a)) = w(a)$对所有$a$成立，则以$\operatorname{sgn}(a)\, x^{w(a)}$代替$\operatorname{sgn} a$时同样成立。特别地，若所有固定点均为正，则带符号的和为$\lvert \operatorname{Fix} \iota \rvert$。
:::

::: proof
集合$A \setminus \operatorname{Fix} \iota$是成对的不相交并集$\{a, \iota(a)\}$。每一对中的两个符号相反，因此每对对和的贡献为$\operatorname{sgn} a + \operatorname{sgn} \iota(a) = 0$。带权重时，每对的贡献为$(\operatorname{sgn} a + \operatorname{sgn} \iota(a))\,x^{w(a)} = 0$，因为两个元素具有相同的权重。仅固定点留存。
:::

::: lean thm:invol-signed-sum
:::

该定理将一个代数问题转化为一种搜索：要计算交错和，需找到一个带符号的计数集合，以及一个对合，使其尽可能多地抵消。一个好的对合仅有少数不动点，且这些不动点都具有相同的符号。第一个例子完全没有不动点。

::: example
在$[n]$的子集中考虑$n \ge 1$，定义$\iota(S) = S \triangle \{n\}$：当$n$缺失时将其加入$S$，当它存在时则移除。于是$\iota(\iota(S)) = S$，且$\lvert \iota(S) \rvert = \lvert S \rvert \pm 1$，因此$\iota$将$(-1)^{\lvert S \rvert}$的符号取反。它没有不动点，所以$\sum_k (-1)^k \binom{n}{k} = 0$。这是通过映射证明的@eq:bin-alternating。我们称这个映射为$n$的[切换]{.idx}。
:::

中途终止的和对二项式定理来说较难，但对一个对合却并不困难。

::: proposition prop:invol-alternating-binomial (一个部分交错和)
对于$n \ge 1$和$0 \le m \le n - 1$，
$$ \sum_{k=0}^{m} (-1)^k \binom{n}{k} = (-1)^m \binom{n-1}{m} . $$ {#eq:invol-alternating-binomial}
:::

::: proof
设$A$为满足$\lvert S \rvert \le m$的集合$S \subseteq [n]$的集合，带有符号$(-1)^{\lvert S \rvert}$。其带符号和为左边。当结果仍属于$A$时，翻转$n$：
$$ \iota(S) = \begin{cases} S \triangle \{n\} & \text{if } \lvert S \triangle \{n\} \rvert \le m , \\ S & \text{otherwise.} \end{cases} $$
若$\iota(S) = S \triangle \{n\} = T$，则$T \triangle \{n\} = S$属于$A$，因此$\iota(T) = S$。所以$\iota$是一个对合，它在不动点上改变大小一单位。集合$S$被固定当且仅当加入$n$会得到$m + 1$个元素，即当$n \notin S$且$\lvert S \rvert = m$。这些是$m$-子集的$[n - 1]$，每个带有符号$(-1)^m$。现在应用@thm:invol-signed-sum。
:::

::: lean prop:invol-alternating-binomial
:::

@fig:invol-pairing绘制了$n = 4$和$m = 2$的证明。和$1 - 4 + 6 = 3$是圈出集合的个数。

::: figure fig:invol-pairing {fig=d2-invol-pairing width=1.0}
$\{1, 2, 3, 4\}$的11个至多包含两个元素的子集，按符号着色$(-1)^{\lvert S \rvert}$。顶部行中的4对集合分别与底部行中加上4后的集合进行切换。三个被圈出的集合会增加第三个元素，因此保持不变，即$1 - 4 + 6 = 3 = \binom{3}{2}$。
:::

## 当一个映射是对合时

本章的所有证明都遵循一个模式。找出一个元素、一个位置或一个由该元素$a$决定的性质，然后在该位置改变$a$。此模式需要谨慎：变更不得移动下一个应用所选择的位置。

::: pitfall
移除$S$中的最小元素，若$S \neq \varnothing$成立，否则加入1。这个操作不是集合$[n]$的子集上的自反变换。它将$\{1, 2\}$映射到$\{2\}$，然后将$\{2\}$映射到$\varnothing$，并未回到$\{1, 2\}$。第一次操作后，最小元素是不同的数，因此第二次操作改变了不同的位置。对$n$的切换有效，因为$S$和$\iota(S)$在位置上、数值$n$上是相同的。
:::

一个程序可以对小规模符号集合中的每一个元素测试一个所提出的对合。函数`Check`在`examples/D2/involution`中接受集合、符号和映射，检验$\iota(a) \in A$、$\iota(\iota(a)) = a$以及符号的变化，并返回带符号的和与不动点。其测试对@prop:invol-alternating-binomial的对合在所有$n \le 10$和所有$m < n$上进行运行。

```go file=examples/D2/involution/involution.go region=check
for _, x := range set {
    sum += sign(x)
    y := f(x)
    switch {
    case !in[y]:
        return 0, nil, fmt.Errorf("f(%v) = %v is not in the set", x, y)
    case f(y) != x:
        return 0, nil, fmt.Errorf("f(f(%v)) = %v, not %v", x, f(y), x)
    case y == x:
        fixed = append(fixed, x)
    case sign(y) != -sign(x):
        return 0, nil, fmt.Errorf("f keeps the sign of %v", x)
    }
}
```

::: check chk:invol-signed-sets
1. 对于$n = 5$和$m = 3$，求@eq:invol-alternating-binomial两边的表达式，并列出对合的不动点。
2. 在$[3]$的子集中，“若$2 \notin S$则翻转1，否则翻转3”是否是自逆运算？它是否会改变符号？
:::
