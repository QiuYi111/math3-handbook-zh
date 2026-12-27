---
title: 长度应当满足什么
---

@sec:riem-slicing以一个要求结束：当$f$是极限时，要为诸如$\{f > t\}$这样的集合给出长度。本节将这个要求写成三条规则。

## 一个实例

取开区间$I_n = \left(\frac{1}{n+1}, \frac{1}{n}\right)$，其中$n = 1, 2, 3, \dots$，于是$I_1 = (\frac12, 1)$、$I_2 = (\frac13, \frac12)$、$I_3 = (\frac14, \frac13)$，并令$U$为它们的并集。$U$是$(0, 1)$去掉点$\frac12, \frac13, \dots$后得到的集合，因此它应当有长度$1$。这些互不相交的部分的长度之和等于同一个数：
$$ \sum_{n=1}^{N} \left( \frac{1}{n} - \frac{1}{n+1} \right) = 1 - \frac{1}{N+1} \longrightarrow 1 . $$
部分和是有限并集$I_1 \cup \dots \cup I_N$的长度。要得到$U$的长度，我们需要一条规则，一次处理无穷多个部分。

## 三条规则

我们寻找一个函数$m$，它对每个子集$A \subseteq \mathbb{R}$赋予一个数$m(A) \in [0, \infty]$，并具有三个性质。

1. (L1) 它延拓长度：对每个区间$I$，只要端点满足$a \le b$，就有$m(I) = b - a$。
2. （L2）它与位置无关：$m(A + x) = m(A)$对每一个$A$和每一个$x \in \mathbb{R}$，其中$A + x = \{a + x : a \in A\}$。
3. (L3) 它对序列可加：对每一列互不相交的集合$A_1, A_2, \dots$，有$m\left(\bigcup_n A_n\right) = \sum_n m(A_n)$。

规则L2和L3有专门的名称，本书对所有测度都使用这些名称。

::: definition def:riem-translation-invariant (平移不变性与可数可加性)
设$\mathcal{A}$是$\mathbb{R}$的一族子集，并设$m \colon \mathcal{A} \to [0, \infty]$。

1. 函数$m$是**平移不变的**，如果$A + x \in \mathcal{A}$和$m(A + x) = m(A)$对每个$A \in \mathcal{A}$和$x \in \mathbb{R}$都成立。
2. 函数$m$是**可数可加的**，如果只要$A_1, A_2, \dots$是$\mathcal{A}$中的互不相交集合，且它们的并集属于$\mathcal{A}$，就有$m\left(\bigcup_{n=1}^\infty A_n\right) = \sum_{n=1}^\infty m(A_n)$。
:::

有限个互不相交集合的可加性称为有限可加性。只要$m(\emptyset) = 0$成立，它就可由L3推出：在最后一个集合之后，对所有$n$取$A_n = \emptyset$。而$m(\emptyset) = 0$可由L1推出，因为$\emptyset = (0, 0)$是端点相等的区间。

## 规则给出了什么

在我们知道这些规则究竟能否成立之前，它们就已经确定了许多长度。

::: proposition prop:riem-wish-consequences (三条规则的推论)
设$m$在$\mathbb{R}$的所有子集上有定义，且满足L1和L3。则：

1. 如果 $A \subseteq B$ 那么 $m(A) \le m(B)$；
2. 每一个可数集 $A$ 都有 $m(A) = 0$；
3. 如果 $A_1 \subseteq A_2 \subseteq \dots$，那么 $m\left(\bigcup_n A_n\right) = \lim_{n \to \infty} m(A_n)$。
:::

::: proof
对于第1条，$B$是不相交的$A$与$B \setminus A$的并集，所以由有限可加性得$m(B) = m(A) + m(B \setminus A) \ge m(A)$。对于第2条，单点集$\{x\} = [x, x]$是长度为$0$的区间，而可数集是可数个点的互不相交的并，所以由L3得$m(A) = 0$。对于第3条，令$B_1 = A_1$，并对$n \ge 2$令$B_n = A_n \setminus A_{n-1}$。集合$B_n$互不相交，$B_1 \cup \dots \cup B_n = A_n$，且它们的并是$\bigcup_n A_n$。由L3和有限可加性，
$$ m\left(\bigcup_n A_n\right) = \sum_{n=1}^\infty m(B_n) = \lim_{N \to \infty} \sum_{n=1}^{N} m(B_n) = \lim_{N \to \infty} m(A_N) . $$
:::

第2条给出$m(\mathbb{Q} \cap [0, 1]) = 0$，如@prop:riem-rationals-null所示。第3条是一般情形下对这个实例的推广。有了它，极限的切片就有了好的性质：若$f_n$递增到$f$，则由@eq:riem-union-of-slices，集合$\{f_n > t\}$递增到$\{f > t\}$，所以
$$ m(\{ f > t \}) = \lim_{n \to \infty} m(\{ f_n > t \}) \qquad \text{for every } t . $$
于是@eq:riem-layer-cake的每一层，在$f_n$时，都趋于$f$对应的那一层。这就是单调收敛定理的机制，第六章将证明该定理。

单靠有限可加性，对$\mathbb{Q} \cap [0, 1]$只能得到界$0$和$1$，对极限的切片只能得到$m(\{f > t\}) \ge \lim_n m(\{f_n > t\})$。

::: check chk:riem-length
1. 使用三条规则求出$m([0, 1] \setminus \mathbb{Q})$和$m(\mathbb{Q})$。
2. 设$A_n = [0, 1 - \frac{1}{n}]$。对这些集合检验@prop:riem-wish-consequences的第3部分。
3. 由 L1 和 L3 证明：开集$\bigcup_{n \ge 1} (n, n + 2^{-n})$的$m$为$1$。
:::
