---
title: 用基 b 表示
---

当你写 2026 时，你指的是二千，没有百，二十和六一：
$$ 2026 = 2 \cdot 10^3 + 0 \cdot 10^2 + 2 \cdot 10 + 6 . $$
每一位数字是$0, 1, \dots, 9$之一，其位置表示它对应10的哪一幂。这个概念中并不需要使用数字10。计算机使用2的幂，仅用数字0和1；时钟则用60来表示分钟和秒。本节证明，任意进制$b \geq 2$都成立，且各位数字是唯一的，除法算法是实现这一结论的工具。

## 进制 b 中的数字

::: definition def:base-representation (用基 b 表示)
设$b \geq 2$为整数，且设$n \geq 1$。$n$在底数$b$下的**基数表示**是一个方程
$$ n = d_k b^k + d_{k-1} b^{k-1} + \dots + d_1 b + d_0 $$
对于整数$d_i$，其各位数字满足$0 \leq d_i < b$，对每个$i$和$d_k \neq 0$成立。我们记作$n = (d_k d_{k-1} \dots d_0)_b$。
:::

条件$d_k \neq 0$排除了前导零，否则数字将不唯一。在十进制中我们省略下标，写作2026。在二进制中，数字是0和1，称为位。@fig:base-two-blocks展示了13的二进制表示：按8、4、2和1分块，它使用了8、4和1，因此$13 = (1101)_2$。

::: figure fig:base-two-blocks {fig=f1-base-two-blocks width=0.6}
十三的二进制表示。方块有$2^3 = 8$、$2^2 = 4$、2个和1个方格；虚线方块未使用。从左到右的数字是1、1、0和1，所以$13 = 1 \cdot 8 + 1 \cdot 4 + 0 \cdot 2 + 1 \cdot 1 = (1101)_2$。
:::

如何找出各位数字？看最后一位。除了$d_0$之外，求和式中的所有项都是$b$的倍数：
$$ n = (d_k b^{k-1} + \dots + d_1) \, b + d_0 , \qquad 0 \leq d_0 < b . $$
这是$n$除以$b$，所以根据@thm:division-algorithm，最后一位数字$d_0$是余数$n \bmod b$，商是去掉最后一位数字的数$(d_k \dots d_1)_b$。将这个商再除以$b$得到$d_1$，依此类推，直到商为0。

::: example ex:div-to-base (换基)
1. 13 写成二进制是：$13 = 6 \cdot 2 + 1$, $6 = 3 \cdot 2 + 0$, $3 = 1 \cdot 2 + 1$, $1 = 0 \cdot 2 + 1$。余数从后往前排列得到 $13 = (1101)_2$。
2. 100 写成三进制是：$100 = 33 \cdot 3 + 1$, $33 = 11 \cdot 3 + 0$, $11 = 3 \cdot 3 + 2$, $3 = 1 \cdot 3 + 0$, $1 = 0 \cdot 3 + 1$。所以 $100 = (10201)_3$。验证：$81 + 0 + 18 + 0 + 1 = 100$。
3. 255 写成十六进制，各位数字为 $0, \dots, 9, A, \dots, F$，对应 0 到 15：$255 = 15 \cdot 16 + 15$，因此 $255 = (FF)_{16}$。
4. 1000 写成七进制是：$1000 = 142 \cdot 7 + 6$, $142 = 20 \cdot 7 + 2$, $20 = 2 \cdot 7 + 6$, $2 = 0 \cdot 7 + 2$。所以 $1000 = (2626)_7$。
:::

::: algorithm alg:to-base (进制 b 中的数字)
1. 给定$n \in \mathbb{N}$和一个底数$b \geq 2$
2. 设$d_0 = n \bmod b$，将$n$除以$b$所得的商代入$n$，并设$i = 0$
3. 当 $n \neq 0$
4. | 令$i = i + 1$，并令$d_i = n \bmod b$；再将$n$换成$n$除以$b$的商
5. 返回数字 $d_i, d_{i-1}, \dots, d_0$
:::

兰兰的 Go 函数`ToBase`遵循这一算法。它从右端逐位收集数字，最后把这些数字倒序排列。

```go file=examples/F1/base/base.go region=to-base
digits := []uint64{n % b}
for n >= b {
    n /= b
    digits = append(digits, n%b) // the next digit, from the right
}
// reverse, so that the most significant digit comes first
for i, j := 0, len(digits)-1; i < j; i, j = i+1, j-1 {
    digits[i], digits[j] = digits[j], digits[i]
}
return digits
```

从数字还原成数的反向过程用的是霍纳法则。从左到右读出各位数字。从 0 开始，对每一位数字，先乘以$b$，再加上该数字。对$(1101)_2$这样做，得到$0 \to 1 \to 3 \to 6 \to 13$。处理$k + 1$位数字时，这条法则只用$k$次乘法，不用计算$b$的幂。

```go file=examples/F1/base/base.go region=from-base
var n uint64
for _, d := range digits {
    n = n*b + d // shift one place left, then add the digit
}
return n
```

## 存在性与唯一性

第七章证明了每个$n \geq 1$都是若干个不同的 2 的幂之和（@ex:ind-powers-of-two）。这就是二进制表示的存在性。这里是适用于任意底数的完整定理。

::: proposition prop:base-representation-unique (进制表示)
设 $b \geq 2$。每个整数 $n \geq 1$ 在底数为 $b$ 时都有且仅有一种表示。
:::

::: proof
我们对 $n$（@thm:strong-induction）作强归纳，从 $n = 1$ 开始。设 $P(n)$表示：在底数为 $b$ 时，$n$ 的表示恰好有一种。

假设 $n \geq 1$，并假设对每个满足 $1 \leq m < n$ 的 $m$，$P(m)$ 都成立。作除法：$n = qb + r$，其中 $0 \leq r < b$。因为 $b \geq 2$，所以 $0 \leq q \leq n/2 < n$。

存在性。若$q = 0$，则$n = r$成立且$1 \leq r < b$，$n = (r)_b$是一个一位数的表示。若$q \geq 1$，则由归纳假设得$q = (e_j \dots e_0)_b$，且
$$ n = qb + r = e_j b^{j+1} + \dots + e_0 b + r , $$
这就是一个表示$n = (e_j \dots e_0 r)_b$，因为 $0 \leq r < b$ 且 $e_j \neq 0$。

唯一性。设$n = (d_k \dots d_0)_b$是任意一种表示。按定理前文所述，$n = (d_k b^{k-1} + \dots + d_1) b + d_0$，其中$0 \leq d_0 < b$。所以由@thm:division-algorithm中的唯一性，得$d_0 = r$且$d_k b^{k-1} + \dots + d_1 = q$。若$k = 0$，则$q = 0$。若$k \geq 1$，则$q = (d_k \dots d_1)_b$是$q$的一种表示，所以$q \geq 1$。由归纳假设，$q$只有一种表示，所以数字$d_k, \dots, d_1$都由$q$确定。两种情况中，所有数字都由$n$确定，因此$n$只有一种表示。
:::

::: lean prop:base-representation-unique
:::

这个证明不需要单独的起始情形。对$n = 1$，或对任意$n < b$，都不用归纳假设：商为 0，论证直接成立。

由此可以得出位数的计算方法。数$n$在 $b$ 进制中恰好有$k + 1$位，当且仅当$b^k \leq n < b^{k+1}$成立。由等比数列求和公式（@prop:finite-geometric-sum），$k + 1$位最大的数是$(b - 1)(b^k + \dots + b + 1) = b^{k+1} - 1$，最小的数是$(10 \dots 0)_b = b^k$。所以，一个 30 位的十进制数大约有$30 / \log_{10} 2 \approx 100$位二进制数字。对$k$位的数使用欧几里得算法，最多约进行$2 \log_2 10 \cdot k < 7k$次除法，依据是@prop:div-euclid-halving：它的运算量与位数有关，与数值的大小无关。

::: example ex:div-parity-last-digit (用数字判断整除性)
在十进制中，$n = 10 m + d_0$，其中$m$是去掉最后一位后的数。因为$2 \mid 10$且$5 \mid 10$，由@prop:divides-rules第 3 部分可知，$n$能被 2 整除，当且仅当$d_0$能被 2 整除；对 5 和 10 也有同样的结论。在二进制中，最后一位是$n \bmod 2$，所以$n$是偶数，当且仅当它的最后一位是 0。第九章用同余来判断 3、9 和 11 的整除性。
:::

::: pitfall pit:div-digit-order
反复除以@alg:to-base，得到的余数是从右往左的各位数字：第一个余数就是最后一位。按出现顺序写出这些余数，得到的是倒序的数字，所以$13$会写成$(1011)_2 = 11$。还要检查每一位都小于$b$：“$(132)_3$”不是三进制表示，因为 3 不能作为三进制的数字。
:::

::: check chk:div-bases
1. 把 45 写成二进制和五进制。
2. 用霍纳法则将$(2101)_3$和$(777)_8$转换为十进制。
3. $2^{20}$在二进制中有多少位？在四进制中呢？
:::
