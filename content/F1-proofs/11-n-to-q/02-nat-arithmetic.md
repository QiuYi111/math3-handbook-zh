---
title: 自然数上的加法、乘法与顺序
---

本节中$(\mathbb{N}, 0, s)$是一个皮亚诺系统，我们定义其算术。每个运算来自递归定理，每条规则来自数学归纳法的证明。这些证明很简短，但需仔细阅读。在每一个证明中，归纳法针对一个变量进行，其他变量保持不变。

## 加法

固定$m \in \mathbb{N}$。递归定理（@thm:recursion-theorem）中取$X = \mathbb{N}$、$a = m$和$g = s$，恰好给出一个函数$n \mapsto m + n$，使得
$$ m + 0 = m, \qquad m + s(n) = s(m + n) \quad \text{for each } n \in \mathbb{N} . $$ {#eq:nq-add}
对每一个$m$进行此操作，就定义了任意两个自然数的和$m + n$。第二条规则说明：要增加一步，就把已有的步骤相加，再增加一步。这里展示的是$3 + 2$，包含$2 = s(1)$和$1 = s(0)$：
$$ 3 + 2 = s(3 + 1) = s(s(3 + 0)) = s(s(3)) = s(4) = 5 . $$
@fig:addition-recursion展示了以这种方式逐列填入的求和表。

::: figure fig:addition-recursion {fig=f1-addition-recursion width=0.55}
图中给出了$m, n$从 0 到 4 时的和$m + n$。阴影列是$m + 0 = m$。每个箭头表示用一次规则$m + s(n) = s(m + n)$：下一个格是前一格的后继。彩色格子是$3 + 2$的计算。
:::

当$n = 0$时，第二条规则给出$m + 1 = m + s(0) = s(m + 0) = s(m)$。所以$m$的后继是$m + 1$，和第7章一样。@eq:nq-add中的规则涉及$m + 0$和$m + s(n)$，每一步加在右边。下一个引理把零和每一步都移到左边。

::: lemma lem:nq-add-left (左边的零与后继)
对所有 $m, n \in \mathbb{N}$：

1. $0 + n = n$;
2. $s(m) + n = s(m + n)$.
:::

::: proof
1. 由$n$归纳。对于$n = 0$：$0 + 0 = 0$由@eq:nq-add得出。若$0 + k = k$，则$0 + s(k) = s(0 + k) = s(k)$。

2. 固定$m$，对$n$归纳。当$n = 0$时：$s(m) + 0 = s(m) = s(m + 0)$。若$s(m) + k = s(m + k)$，那么
$$ s(m) + s(k) = s(s(m) + k) = s(s(m + k)) = s(m + s(k)) , $$
其中第一步和最后一步使用了@eq:nq-add，中间步骤使用了归纳假设。
:::

::: lean lem:nq-add-left
:::

::: proposition prop:nat-add-comm (加法具有交换性)
对所有$m, n \in \mathbb{N}$，$m + n = n + m$。
:::

::: proof
固定$m$，对$n$归纳。当$n = 0$时：$m + 0 = m = 0 + m$，由@eq:nq-add和@lem:nq-add-left第1部分得到。假设$m + k = k + m$。那么
$$ m + s(k) = s(m + k) = s(k + m) = s(k) + m , $$
这里用到@eq:nq-add、归纳假设和@lem:nq-add-left第2部分。
:::

加法也满足结合律：$(k + m) + n = k + (m + n)$。证明是对$n$的简短归纳，见@exr:nq-add-assoc。以后我们随意使用结合律和交换律，并省略和式中的括号。

::: proposition prop:nq-add-cancel (消去律)
对所有 $k, m, n \in \mathbb{N}$：

1. 如果 $k + m = k + n$，那么 $m = n$；
2. 如果$m + n = 0$，则$m = 0$和$n = 0$。
:::

::: proof
1. 对$k$归纳。当$k = 0$时，由@lem:nq-add-left第1部分，命题就是$m = n$。假设命题对$k$成立，设$s(k) + m = s(k) + n$。由@lem:nq-add-left得$s(k + m) = s(k + n)$。因为$s$是单射，所以$k + m = k + n$，由归纳假设得$m = n$。

2. 假设$n \neq 0$。由@lem:nq-zero-or-successor，对某个$j$有$n = s(j)$，于是由 0 不是后继得$m + n = s(m + j) \neq 0$。所以$n = 0$，进而$m = m + 0 = 0$。
:::

消去律就是第6章用来证明@def:int-pair的关系具有传递性的那个事实。现在它由公理推出。

## 乘法

固定$m$。在递归定理中取$X = \mathbb{N}$、$a = 0$和$g(x) = x + m$，得到一个函数$n \mapsto m \cdot n$，满足
$$ m \cdot 0 = 0, \qquad m \cdot s(n) = m \cdot n + m . $$ {#eq:nq-mul}
乘法是重复相加：$2 \cdot 3 = 2 \cdot 2 + 2 = (2 \cdot 1 + 2) + 2 = ((2 \cdot 0 + 2) + 2) + 2 = 6$。我们写$mn$表示$m \cdot n$，通常乘法的优先级高于加法。

::: proposition prop:nq-mul-rules (乘法的规则)
对所有 $k, m, n \in \mathbb{N}$：

1. $0 \cdot n = 0$，$\; s(m) \cdot n = mn + n$，和$1 \cdot n = n$；
2. $k(m + n) = km + kn$;
3. $mn = nm$;
4. $(km)n = k(mn)$;
5. 如果$mn = 0$，则$m = 0$或$n = 0$。
:::

::: proof
我们证明第2和第5部分。第1部分是关于$n$的归纳法，类似于@lem:nq-add-left的证明。第3部分是@exr:nq-mul-comm。第4部分是关于$n$的归纳法，使用了第2部分。

2. 固定$k$和$m$，对$n$归纳。当$n = 0$时：$k(m + 0) = km = km + 0 = km + k \cdot 0$。假设$k(m + j) = km + kj$。那么
$$ k(m + s(j)) = k \cdot s(m + j) = k(m + j) + k = km + kj + k = km + k \cdot s(j) . $$
这些步骤用到@eq:nq-add、@eq:nq-mul、归纳假设，再用到@eq:nq-mul。

5. 假设$m \neq 0$和$n \neq 0$。由@lem:nq-zero-or-successor，$m = s(a)$和$n = s(b)$对某个$a, b$成立。则
$$ mn = m \cdot s(b) = mb + m = mb + s(a) = s(mb + a) \neq 0 . $$
:::

## 顺序

::: definition def:nq-nat-order (自然数上的序关系)
对$m, n \in \mathbb{N}$，$m \leq n$表示对某个$k \in \mathbb{N}$有$n = m + k$。当$m \leq n$且$m \neq n$时，我们写$m < n$。
:::

这就是第7章用文字给出的定义。现在我们证明它具有你预期的性质。

::: proposition prop:nq-nat-order (ℕ 是全序集)
关系$\leq$是$\mathbb{N}$上的全序（@def:total-order）。对所有$k, m, n \in \mathbb{N}$：

1. $m < n$当且仅当$s(m) \leq n$；
2. 如果$m \leq n$，则$m + k \leq n + k$和$mk \leq nk$。
:::

::: proof
自反性：$m = m + 0$。传递性：若$n = m + k$且$p = n + l$，则$p = m + (k + l)$。反对称性：若$n = m + k$且$m = n + l$，则$m + 0 = m + (k + l)$。由@prop:nq-add-cancel的消去律，$k + l = 0$，所以由$k = l = 0$得$m = n$。

全序性：固定$m$，对$n$归纳证明$m \leq n$或$n \leq m$。当$n = 0$时：$m = 0 + m$，所以$0 \leq m$。假设$m \leq n$或$n \leq m$。有三种情况。

- 若$m \leq n$，设$n = m + k$，则$s(n) = m + s(k)$，因此$m \leq s(n)$。
- 如果 $n = m$，那么 $s(n) = m + 1$，因此 $m \leq s(n)$。
- 若$n < m$，则$m = n + k$，且$k \neq 0$。因此，对某个$j$，有$k = s(j)$；由@lem:nq-add-left得$m = n + s(j) = s(n) + j$。所以$s(n) \leq m$。

1. 若$m < n$，则$n = m + k$，且$k \neq 0$，因此得$k = s(j)$和$n = s(m) + j$，如同第三种情形。反之，若$n = s(m) + j$，则$n = m + s(j)$，因此$m \leq n$。并且$n \neq m$，因为若$m + s(j) = m + 0$，由消去律可得$s(j) = 0$。

2. 若$n = m + j$，则由@prop:nq-mul-rules的第2部分，得$n + k = (m + k) + j$和$nk = mk + jk$。
:::

第1部分说明：自然数中没有严格介于$m$与$s(m)$之间的数。在@sec:rationals中，我们遇到另一种顺序：任意两个数之间都有第三个数。

::: check chk:nq-arith
1. 由@eq:nq-mul和@eq:nq-add逐步计算$2 \cdot 2$，只用$1 = s(0)$、$2 = s(1)$、$3 = s(2)$和$4 = s(3)$。
2. 在证明@prop:nat-add-comm时，哪里用到了@lem:nq-add-left的第2部分？
3. 证明：对所有$m, n$，$m \leq m + n$成立；对每个$n$，$0 \leq n$成立。
:::
