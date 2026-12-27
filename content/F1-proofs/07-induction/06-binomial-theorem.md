---
title: 二项式定理
---

展开$a + b$的各次幂，看看每项前面的数：
$$ \begin{aligned} (a + b)^1 &= a + b, \\ (a + b)^2 &= a^2 + 2ab + b^2, \\ (a + b)^3 &= a^3 + 3a^2 b + 3ab^2 + b^3, \\ (a + b)^4 &= a^4 + 4a^3 b + 6a^2 b^2 + 4ab^3 + b^4 . \end{aligned} $$
这些数是$1, 1$，然后是$1, 2, 1$，然后是$1, 3, 3, 1$，然后是$1, 4, 6, 4, 1$。中间每个数都是它上面两个数的和：$3 = 1 + 2$，还有$6 = 3 + 3$。要知道为什么，就把$(a + b)^3$乘以$a + b$。结果中的项$a^2 b^2$来自$a \cdot 3ab^2$和$b \cdot 3a^2 b$，所以它的系数是$3 + 3$。这一节把这个规律写成一个递推定义，并用数学归纳法证明$(a + b)^n$的公式。

## 帕斯卡法则

::: definition def:binomial-coefficient
**二项式系数** $\binom{n}{k}$，对于 $n, k \in \mathbb{N}$，由 $n$上的递推关系定义：
$$ \binom{n}{0} = 1, \qquad \binom{0}{k + 1} = 0, \qquad \binom{n + 1}{k + 1} = \binom{n}{k} + \binom{n}{k + 1} . $$
$\binom{n}{k}$ 读作“$n$ 选 $k$”。第三个等式是帕斯卡法则。
:::

按行排列的二项式系数构成**帕斯卡三角形**，@fig:pascal-triangle：第$n$行列出$\binom{n}{0}, \binom{n}{1}, \dots, \binom{n}{n}$，每个内部的数值等于其上方两个数值的和。

::: figure fig:pascal-triangle {fig=f1-pascal-triangle width=0.64}
帕斯卡三角形，第0行到第7行。每一项等于它上方两项之和；标记的项显示$\binom{4}{1} + \binom{4}{2} = 4 + 6 = 10 = \binom{5}{2}$。
:::

三角形在边缘处停止，因为其外的值均为 0。这需要证明，因为定义给出了所有 $k$ 的值。

::: lemma lem:ind-choose-edge (三角形的边)
对每一个$n \in \mathbb{N}$：$\binom{n}{k} = 0$对每一个$k > n$，并$\binom{n}{n} = 1$。
:::

::: proof
由$n$进行数学归纳法。对于$n = 0$：$\binom{0}{0} = 1$，以及$\binom{0}{k} = 0$在$k \geq 1$中，由定义可知。假设对$n$成立。若$k > n + 1$，则将$k = j + 1$写成$j > n$。于是$\binom{n+1}{j+1} = \binom{n}{j} + \binom{n}{j+1} = 0 + 0 = 0$，因为$j > n$和$j + 1 > n$。且$\binom{n+1}{n+1} = \binom{n}{n} + \binom{n}{n+1} = 1 + 0 = 1$。
:::

::: lean lem:ind-choose-edge
:::

## 同样一些数的另外两种面貌

::: proposition prop:ind-choose-factorial (阶乘公式)
对于$0 \leq k \leq n$，
$$ \binom{n}{k} = \frac{n!}{k! \, (n - k)!} . $$
:::

例如，$\binom{5}{2} = 120 / (2 \cdot 6) = 10$，如三角形所示。

::: proof
对$n$进行归纳，命题是“对满足$0 \leq k \leq n$的每个$k$，公式都成立”。当 $n = 0$ 时，唯一的情况是 $k = 0$，此时两边都是 1。

假设$n$成立，令$0 \leq k \leq n + 1$。对于$k = 0$，两边均为1。对于$k = n + 1$，两边均为1，由@lem:ind-choose-edge得。对于$1 \leq k \leq n$，$k - 1$和$k$均在0与$n$之间，因此可应用帕斯卡法则及归纳假设。
$$ \binom{n+1}{k} = \frac{n!}{(k-1)! \, (n-k+1)!} + \frac{n!}{k! \, (n-k)!} = \frac{n! \, k + n! \, (n + 1 - k)}{k! \, (n + 1 - k)!} = \frac{(n + 1)!}{k! \, (n + 1 - k)!} . $$
这一步把两个分数都化成分母为$k! \, (n + 1 - k)!$的分数，用到了$k! = k \cdot (k - 1)!$和$(n + 1 - k)! = (n + 1 - k) \cdot (n - k)!$。
:::

这个公式适合算一个系数，还能一眼看出对称性$\binom{n}{k} = \binom{n}{n - k}$。递推适合算一整行，也适合用归纳法证明。

::: proposition prop:ind-choose-subsets (计数子集)
对于$n, k \in \mathbb{N}$，集合$\{1, 2, \dots, n\}$有$\binom{n}{k}$个包含$k$个元素的子集。
:::

例如，集合$\{1, 2, 3, 4\}$的2元素子集是$\{1, 2\}$、$\{1, 3\}$、$\{1, 4\}$、$\{2, 3\}$、$\{2, 4\}$和$\{3, 4\}$，以及$\binom{4}{2} = 6$。这就是“$n$选$k$”这一读法的原因：$\binom{n}{k}$表示从$n$个事物中选出$k$个的方法数。

::: proof
设$s(n, k)$为$\{1, \dots, n\}$中含$k$个元素的子集个数。我们证明$s$满足@def:binomial-coefficient的三个等式。然后由$s(n, k) = \binom{n}{k}$可知，对$n$归纳，如同@prop:recursion-unique所示。

每个集合都有一个含0个元素的子集，即空集，所以$s(n, 0) = 1$。空集没有含$k + 1$个元素的子集，所以$s(0, k + 1) = 0$。对于第三个等式，把$\{1, \dots, n + 1\}$中含$k + 1$个元素的子集分成两类。不含$n + 1$的，就是$\{1, \dots, n\}$中含$k + 1$个元素的子集，共有$s(n, k + 1)$个。含$n + 1$的，是形如$A \cup \{n + 1\}$的集合，其中$A$是$\{1, \dots, n\}$中含$k$个元素的子集，共有$s(n, k)$个。所以$s(n + 1, k + 1) = s(n, k) + s(n, k + 1)$。
:::

这个证明用到了你在计数中已经熟悉的有限集合的大小。第10章会精确说明“元素个数”的含义，D1《离散数学》则在此基础上建立计数这门艺术。

## 二项式定理

::: theorem thm:binomial-theorem (二项式定理)
设$a$和$b$为实数。对每个$n \in \mathbb{N}$，
$$ (a + b)^n = \sum_{k=0}^{n} \binom{n}{k} a^k b^{n-k} . $$
:::

对于$n = 4$，和为$b^4 + 4ab^3 + 6a^2b^2 + 4a^3b + a^4$，这是本节开头的展开式。

::: proof
由$n$进行归纳。对于$n = 0$，两边均为1。

假设$n$式的公式成立。将其乘以$a + b$：
$$ (a + b)^{n+1} = \sum_{k=0}^{n} \binom{n}{k} a^{k+1} b^{n-k} + \sum_{k=0}^{n} \binom{n}{k} a^k b^{n+1-k} . $$
在第一个和式中，写上$j = k + 1$；它变为$\sum_{j=1}^{n+1} \binom{n}{j-1} a^j b^{n+1-j}$。在第二个和式中，写上$j$代替$k$；它等于$\sum_{j=0}^{n} \binom{n}{j} a^j b^{n+1-j}$。现在合并相同幂次的项$a^j b^{n+1-j}$。

- 当$j = 0$时，只有第二个和式中有一项，即$\binom{n}{0} b^{n+1} = \binom{n+1}{0} b^{n+1}$。
- 当$j = n + 1$时，只有第一个和式中有一项，即$\binom{n}{n} a^{n+1} = \binom{n+1}{n+1} a^{n+1}$，依据@lem:ind-choose-edge。
- 对于$1 \leq j \leq n$，两个和式都有一个项，且前面的数是$\binom{n}{j-1} + \binom{n}{j} = \binom{n+1}{j}$，根据帕斯卡法则。

所以$(a + b)^{n+1} = \sum_{j=0}^{n+1} \binom{n+1}{j} a^j b^{n+1-j}$，这是$n + 1$的公式。
:::

::: corollary cor:ind-row-sums (行和)
对每个$n \in \mathbb{N}$，$\sum_{k=0}^{n} \binom{n}{k} = 2^n$；对每个$n \geq 1$，$\sum_{k=0}^{n} (-1)^k \binom{n}{k} = 0$。
:::

::: proof
在@thm:binomial-theorem中令$a = b = 1$得到第一个和式，令$a = -1$、$b = 1$得到第二个和式；当$n \geq 1$时，左边是$0^n = 0$。
:::

第一个和式也成立：由@prop:ind-choose-subsets可知，它是集合$\{1, \dots, n\}$的所有子集的个数，因此一个有$n$个元素的集合有$2^n$个子集。这是第@prop:sets-power-set-size节的内容，现在有了归纳法的证明。第二个和式说明：一个至少有一个元素的集合，其偶数大小的子集个数等于奇数大小的子集个数。在第四行验证一下：$1 + 6 + 1 = 4 + 4$。

## 计算三角形

一个程序根据定义计算三角形的每一行，每一行由前一行得出。两端的数值是1，每个内部数值来自帕斯卡法则：

```go file=examples/F1/recursion/recursion.go region=pascal
row := []uint64{1} // row 0
for m := 1; m <= n; m++ {
    next := make([]uint64, m+1)
    next[0], next[m] = 1, 1 // C(m, 0) = C(m, m) = 1
    for k := 1; k < m; k++ {
        next[k] = row[k-1] + row[k] // Pascal's rule
    }
    row = next
}
return row
```

该程序仅进行加法运算，且不会产生@prop:ind-choose-factorial这样的大阶乘。使用64位字时，前67行的数据可以容纳。

::: pitfall pit:ind-freshman-power
二项式定理表明，除非$2ab = 0$，否则$(a + b)^2 = a^2 + b^2$不成立；当$n \geq 2$时，$(a + b)^n = a^n + b^n$一般不成立：中间那些$0 < k < n$的项$\binom{n}{k} a^k b^{n-k}$都漏掉了。例如，$(1 + 1)^3 = 8$，但$1^3 + 1^3 = 2$。同样的错误也表现为$\sqrt{a + b} = \sqrt{a} + \sqrt{b}$，它在$a = b = 1$时不成立。看到和的幂，就用二项式定理展开。
:::

::: check chk:ind-binomial
1. 从第7行的@fig:pascal-triangle中写出帕斯卡三角形的第8行。
2. 用阶乘公式计算$\binom{10}{3}$，用@lem:ind-choose-edge计算$\binom{7}{9}$。
3. 展开 $(x + 2)^4$。
4. 一个有6个元素的集合，有多少个含3个元素的子集？一共有多少个子集？
:::
