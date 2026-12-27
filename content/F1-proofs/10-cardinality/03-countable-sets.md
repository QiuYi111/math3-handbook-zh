---
title: 可数集合
---

开头那家旅馆给每个自然数准备了一个房间。哪些集合的客人可以住进去，每间房住一位客人？有限集可以，$\mathbb{N}$也可以。@ex:card-integers把$\mathbb{Z}$安排进了这家旅馆。本节说明$\mathbb{N} \times \mathbb{N}$和$\mathbb{Q}$也能住进去。能住进去的就是最小的无限集，也就是元素可以排成一个序列的集合。

## 可数与可数无穷

::: definition def:countable (可数集合)
如果$A \approx \mathbb{N}$，就称集合$A$是**可数无限的**。如果一个集合是有限的或可数无限的，就称它是**可数的**。
:::

双射$f \colon \mathbb{N} \to A$是$A$的元素的一个列表$f(0), f(1), f(2), \dots$，其中每个元素恰好出现一次。所以，可数无限集就是元素可以排成序列的集合。由@ex:card-even-numbers和@ex:card-integers可知，偶数和整数都是可数无限的。有些书只用“可数”表示可数无限集，有些书用“可列举”；本书的可数集包括有限集。

第一个事实是，$\mathbb{N}$没有更小规模的无限子集。

::: lemma lem:card-subset-nat (自然数的无限子集)
$\mathbb{N}$的每个无限子集$S$都是可数无限的。因此，$\mathbb{N}$的每个子集都是可数的。
:::

::: proof
我们把$S$的元素按从小到大的顺序列出来。根据良序原理（@thm:well-ordering），$\mathbb{N}$的每个非空子集都有最小元素。用递归定义$s \colon \mathbb{N} \to S$：
$$ s(0) = \min S, \qquad s(k + 1) = \min \{x \in S \mid x > s(k)\} . $$
第二个公式中的集合非空：否则$S \subseteq \{0, 1, \dots, s(k)\}$，由@prop:card-subset-finite可知$S$是有限的。因此$s$有定义，并且对每个$k$都有$s(k) < s(k + 1)$。所以$s$严格递增，因而是单射。由归纳法，对每个$k$都有$s(k) \geq k$。

要证明$s$是满射，设$x \in S$。由于$s(x) \geq x$，存在最小的$k$使$s(k) \geq x$成立。若$k = 0$，则$s(0) = \min S \leq x$，所以$s(0) = x$。若$k > 0$，则由$k$的选取可知$s(k - 1) < x$，因此$x$属于集合$\{y \in S \mid y > s(k - 1)\}$，而该集合的最小元素是$s(k)$。所以$s(k) \leq x$，从而$s(k) = x$。因此$s$是双射，且$S \approx \mathbb{N}$。
:::

::: lean lem:card-subset-nat
:::

## 判断可数集的三个判据

要证明一个集合是可数的，不必构造双射。只要有一个映入$\mathbb{N}$的单射就够了，有一个元素可以重复的列表也够了。

::: proposition prop:countable-iff-injection (可数的三种形式)
对于一个集合$A$，下列条件等价。

1. $A$是可数的。
2. 存在单射函数$f \colon A \to \mathbb{N}$。
3. $A$是空集，或者存在一个满射函数$g \colon \mathbb{N} \to A$。
:::

::: proof
(1) 推出 (2)。如果$A$是可数无限的，那么双射$A \to \mathbb{N}$是单射。如果$A$是有限的，取一个双射$u \colon A \to \{1, \dots, n\}$；把它看成到$\mathbb{N}$的函数，它是单射。

由（2）推出（1）。函数$f$给出从$A$到其像$f(A)$的双射，而这个像是$\mathbb{N}$的子集。由@lem:card-subset-nat，$f(A)$是有限集，或者$f(A) \approx \mathbb{N}$成立。第一种情况下$A$是有限集。第二种情况下，由@prop:card-equinumerous-equivalence得到$A \approx \mathbb{N}$。

(1) 推出 (3)。如果$A$是可数无限的，那么双射$\mathbb{N} \to A$是满射。设$A$是有限的非空集，且有一个双射$h \colon \{1, \dots, n\} \to A$，其中$n \geq 1$。对$1 \leq k \leq n$，定义$g(k) = h(k)$；对$k = 0$和$k > n$，定义$g(k) = h(1)$。那么$g$取到$h$的每个值，因此它是满射。

(3) 推出 (2)。如果$A$是空集，那么空函数是单射。否则，设$g \colon \mathbb{N} \to A$是满射。对$a \in A$，集合$g^{-1}(\{a\})$是$\mathbb{N}$的非空子集，因此由@thm:well-ordering可知它有最小元素。设$f(a)$是这个最小元素。那么对每个$a \in A$都有$g(f(a)) = a$。所以$g$是$f$的左逆，由@prop:left-inverse-injective可知$f$是单射。
:::

形式 (3) 就是列表形式：$g(0), g(1), g(2), \dots$是$A$的元素的一个列表，其中每个元素至少出现一次。证明的最后一步去掉重复：只保留每个元素第一次出现的位置。怎样选“第一次出现的位置”是有规则的，所以证明不需要选择公理。

::: corollary cor:card-subset-countable (可数集的子集)
每个可数集的子集都是可数的。
:::

::: proof
设$S \subseteq A$，并设$f \colon A \to \mathbb{N}$是单射。那么$f$限制在$S$上仍是单射，所以由@prop:countable-iff-injection可知$S$是可数的。
:::

::: corollary cor:card-image-countable (可数集的像)
设$A$是可数的，且$f \colon A \to B$是满射的，则$B$是可数的。
:::

::: proof
如果$A$为空，那么$B$也为空。否则存在满射$g \colon \mathbb{N} \to A$。由@prop:comp-surjective可知$f \circ g \colon \mathbb{N} \to B$是满射，因此由@prop:countable-iff-injection可知$B$是可数的。
:::

## 自然数的数对

集合$\mathbb{N} \times \mathbb{N}$看起来比$\mathbb{N}$大：它是一整个网格，每一行都是一份$\mathbb{N}$。如果先列出$m = 0$这一行，就永远到不了第二行。办法是沿着对角线来列出网格，如@fig:pairing-zigzag所示。对角线$m + n = d$上有$d + 1$对$(d, 0), (d - 1, 1), \dots, (0, d)$。它前面的对角线上一共有$1 + 2 + \dots + d$对。设
$$ T(d) = 0 + 1 + 2 + \dots + d = \frac{d(d + 1)}{2} , $$
三角形数是$0, 1, 3, 6, 10, 15, \dots$，由@prop:gauss-sum可知。那么对角线$d$从列表的第$T(d)$个位置开始，而$(m, n)$位于第$T(m + n) + n$个位置。

::: figure fig:pairing-zigzag {fig=f1-pairing-zigzag width=0.62}
康托配对。数对$(m, n)$位于横坐标为$m$、纵坐标为$n$的点上，它的编号就是它在列表中的位置。列表沿着对角线$m + n = 0, 1, 2, \dots$排列，每条对角线都从$m$轴伸向$n$轴。数对$(3, 4)$的编号是$T(7) + 4 = 32$。
:::

::: proposition prop:card-pairing (康托配对)
函数$\pi \colon \mathbb{N} \times \mathbb{N} \to \mathbb{N}$（$\pi(m, n) = T(m + n) + n$）是双射。因此$\mathbb{N} \times \mathbb{N}$是可数无限的。
:::

::: proof
对于$d \in \mathbb{N}$，设$B_d$为自然数块$p$，包含$T(d) \leq p < T(d + 1)$。由于$T(d + 1) = T(d) + d + 1$，块$B_d$包含$d + 1$个数$T(d), T(d) + 1, \dots, T(d) + d$。由于$T(0) = 0$且$T$严格递增，这些块互不相交，每个自然数$p$恰好属于一个块：即最大的$d$满足$T(d) \leq p$所对应的块$B_d$。

若$m + n = d$，则$0 \leq n \leq d$，所以$\pi(m, n) = T(d) + n$在$B_d$中。

单射：设 $\pi(m, n) = \pi(m', n') = p$。则 $p$在 $B_{m + n}$ 和 $B_{m' + n'}$ 中，所以 $m + n = m' + n' = d$。于是 $n = p - T(d) = n'$，且 $m = d - n = m'$。

满射：设$p \in \mathbb{N}$，设$B_d$为它所在的块。令$n = p - T(d)$，它在$\{0, \dots, d\}$中，且$m = d - n \geq 0$。于是$\pi(m, n) = T(d) + n = p$。
:::

::: example ex:card-pairing-compute (手动配对)
对于$(3, 4)$：$d = 7$$T(7) = 28$，所以$\pi(3, 4) = 28 + 4 = 32$。反过来，取$p = 100$。接近100的三角数是$T(13) = 91$和$T(14) = 105$，所以$p$位于块$B_{13}$中。于是$n = 100 - 91 = 9$$m = 13 - 9 = 4$，所以$\pi(4, 9) = 100$。
:::

满射性的证明给出了计算$\pi$的逆的方法。它依次尝试$d = 0, 1, 2, \dots$，来找出$p$所在的块。

::: algorithm alg:pairing (康托配对及其逆)
1. 计算$\pi(m, n)$：令$d = m + n$，并返回$d(d + 1)/2 + n$
2. 计算$p$处的逆：令$d = 0$
3. 当$(d + 1)(d + 2)/2 \leq p$时
4. | $d = d + 1$
5. 令$n = p - d(d + 1)/2$，$m = d - n$，并返回$(m, n)$
:::

本卷的 Go 程序逐行实现了这个算法：

```go file=examples/F1/pairing/pairing.go region=pair
d := m + n           // the diagonal of (m, n)
return d*(d+1)/2 + n // the places of the earlier diagonals, then n
```

```go file=examples/F1/pairing/pairing.go region=unpair
d := uint64(0)
for (d+1)*(d+2)/2 <= p { // the diagonal d+1 starts at or before p
    d++
}
n = p - d*(d+1)/2 // the place of p on its diagonal
m = d - n
return m, n
```

循环大约运行$\sqrt{2p}$次，因为$T(d)$接近于$d^2/2$。处理大数的程序通过平方根计算$d$（@exr:card-pairing-compute）。

## 有理数

::: theorem thm:rationals-countable (有理数是可数的)
集合$\mathbb{Q}$是可数无穷的。
:::

::: proof
设$P = \{1, 2, 3, \dots\}$。函数$q \colon \mathbb{Z} \times P \to \mathbb{Q}$，$q(a, b) = a / b$，是满射，因为每个有理数都能写成整数与正整数之比。集合$\mathbb{Z} \times P$是可数无穷的：由$z \colon \mathbb{N} \to \mathbb{Z}$是@ex:card-integers的双射，函数$(m, n) \mapsto (z(m), n + 1)$是从$\mathbb{N} \times \mathbb{N}$到$\mathbb{Z} \times P$的双射，且由@prop:card-pairing得$\mathbb{N} \times \mathbb{N} \approx \mathbb{N}$。所以由@cor:card-image-countable，$\mathbb{Q}$是可数的。由@prop:card-nat-infinite，它是无穷集，因为$\mathbb{N} \subseteq \mathbb{Q}$。可数无穷集就是可数且无穷的集合。
:::

证明中每个有理数都被列出多次，因为$\frac12 = \frac24 = \frac36$，而@prop:countable-iff-injection去掉了重复项。@fig:rationals-grid对正有理数手动做了同样的事。它把$a/b$写在第$a$列、第$b$行，沿对角线走，跳过不是最简形式的分数。列表从下开始
$$ 1, \ \tfrac12, \ 2, \ 3, \ \tfrac13, \ \tfrac14, \ \tfrac23, \ \tfrac32, \ 4, \ 5, \ \tfrac15, \ \dots $$
如果$r_1, r_2, r_3, \dots$是这个列表，那么$0, r_1, -r_1, r_2, -r_2, \dots$列出了$\mathbb{Q}$中的所有数，每个数恰好一次。

::: figure fig:rationals-grid {fig=f1-rationals-grid width=0.62}
正分数$a/b$：$a$在上方，$b$在侧边。路径沿对角线$a + b = 2, 3, 4, \dots$走，只取最简分数。灰色分数，例如$\frac22$和$\frac42$，是前面出现过的重复项，路径会跳过它们。
:::

这就是康托尔在 1874 年发现的意外结果[@cantor1874]。任意两个有理数之间还有无穷多个有理数，因此$\mathbb{Q}$看起来要比元素彼此隔开的$\mathbb{N}$大得多。可是，集合的大小与元素在数轴上的顺序无关。列举有理数时，我们可以在数轴上来回跳。

## 无重复的列表：Calkin-Wilf树

网格在每一步都要检验是否最简。2000年，尼尔·卡尔金和赫伯特·威尔夫找到了一个完全没有重复项的正有理数列表 [@calkin2000]。构建一棵树：根是$\frac11$，每个分数$\frac ab$有两个子节点，左边是$\frac{a}{a + b}$，右边是$\frac{a + b}{b}$。@fig:calkin-wilf-tree展示了前四层。

::: figure fig:calkin-wilf-tree {fig=f1-calkin-wilf-tree width=1.0}
Calkin-Wilf树的前四层。$\frac ab$的左子节点是$\frac{a}{a + b}$，小于1；右子节点是$\frac{a + b}{b}$，大于1。按层从左到右读，这棵树把每个正有理数恰好列出一次。
:::

::: proposition prop:card-calkin-wilf (Calkin-Wilf树)
Calkin-Wilf树中的每个分数都是最简形式，每个正有理数在树中恰好出现一次。
:::

::: proof
最简形式。根$\frac11$是最简形式。设$\frac ab$是最简形式。$a$与$a + b$的公因数整除$(a + b) - a = b$，所以它同时整除$a$和$b$，因而等于1。所以$\frac{a}{a + b}$是最简形式，用同样的方法可知$\frac{a + b}{b}$也是最简形式。对树的层数作归纳，树中每个分数都是最简形式。

每个有理数都会出现。设$\frac ab$是最简形式，其中$a, b \geq 1$。对$a + b$作强归纳（@thm:strong-induction）。若$a = b$，则$a = b = 1$，$\frac11$是根。若$a < b$，则$\frac{a}{b - a}$是最简形式（$a$与$b - a$的公因数整除$b$），且和更小，为$b$。由归纳假设，它出现在树中，它的左子节点是$\frac{a}{a + (b - a)} = \frac ab$。若$a > b$，则$\frac{a - b}{b}$同样出现，它的右子节点是$\frac ab$。

每个有理数恰好出现一次。左孩子$\frac{a}{a + b}$小于1，右孩子$\frac{a + b}{b}$大于1，根等于1。所以$\frac11$只出现在根上，小于1的分数只作为左孩子出现，大于1的分数只作为右孩子出现。假设某个分数在树中出现两处，取其中一处，它是最简形式的$\frac ab$，且$a + b$尽可能小。它不是$\frac11$。设$a < b$。那么两处都是左孩子，两个父节点都是$\frac{a}{b - a}$。两个父节点是不同的位置，因为每个位置只有一个左孩子。所以$\frac{a}{b - a}$出现两次，且和更小，为$b$。这与$\frac ab$的取法矛盾。$a > b$的情形相同，只是改为右孩子。
:::

按层读这棵树：$\frac11, \frac12, \frac21, \frac13, \frac32, \frac23, \frac31, \frac14, \frac43, \frac35, \dots$这是从$\mathbb{N}$到正有理数的双射。要计算它，用一个列表。从根开始，依次处理列表中每个分数，把它的两个子节点放到列表末尾。

::: algorithm alg:calkin-wilf (Calkin-Wilf列表的前n个正有理数)
1. 设列表为$\frac11$，且$i = 0$
2. 当列表的条目少于$n$个时
3. | 取$\frac ab$为列表的第$i$项
4. | 依次把$\frac{a}{a + b}$和$\frac{a + b}{b}$放到列表末尾
5. | $i = i + 1$
6. 返回列表的前$n$项
:::

```go file=examples/F1/calkinwilf/calkinwilf.go region=levels
list := []Frac{{1, 1}} // the root
for i := 0; len(list) < n; i++ {
    a, b := list[i].A, list[i].B
    list = append(list, Frac{a, a + b}, Frac{a + b, b}) // the children of list[i]
}
return list[:n]
```

程序的测试检查了上面列出的前十项分数，并验证了前4095项中没有分数重复，且每个最简形式为$\frac ab$、满足$a + b \leq 13$的分数都出现。

::: pitfall pit:card-list-order
可数集的列表不必按照集合的任何顺序排列。有理数没有最小的正元素，所以有理数的任何列表都不能按递增顺序排列。证明一个集合可数时，不能假设列表是递增的。
:::

::: pitfall pit:card-row-by-row
把$\mathbb{N} \times \mathbb{N}$逐行列出，即$(0, 0), (0, 1), (0, 2), \dots$，得到的序列永远到不了$(1, 0)$。所以它不是$\mathbb{N} \times \mathbb{N}$的列表。每个元素都必须出现在某个有限的位置上。
:::

::: check chk:card-countable
1. 计算$\pi(2, 5)$，并找出第20个数对。
2. 求$\frac57$在Calkin-Wilf树中的父节点，再依次求其父节点，直至根节点。
3. 为什么正奇数组成的集合是可数的？
:::
