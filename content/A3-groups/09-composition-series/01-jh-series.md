---
title: 把群拆成若干块
---

正整数可以分解成素数，而素数不能继续分解。有限群也可以用类似的方式拆成若干块。取$G = \mathbb{Z}/12$。子群$\langle 2 \rangle = \{0, 2, 4, 6, 8, 10\}$的指数为 2，而在它里面，$\langle 4 \rangle = \{0, 4, 8\}$的指数又是 2。由此得到一列
$$ \mathbb{Z}/12 \supseteq \langle 2 \rangle \supseteq \langle 4 \rangle \supseteq \{0\} $$
其商群依次为$(\mathbb{Z}/12)/\langle 2 \rangle \cong \mathbb{Z}/2$，然后$\langle 2 \rangle / \langle 4 \rangle \cong \mathbb{Z}/2$，然后$\langle 4 \rangle / \{0\} \cong \mathbb{Z}/3$。阿贝尔群的每个子群都是正规的，所以每个商群都是群。链$\mathbb{Z}/12 \supseteq \langle 2 \rangle \supseteq \langle 6 \rangle \supseteq \{0\}$给出的商群是$\mathbb{Z}/2$、$\mathbb{Z}/3$、$\mathbb{Z}/2$，链$\mathbb{Z}/12 \supseteq \langle 3 \rangle \supseteq \langle 6 \rangle \supseteq \{0\}$给出的是$\mathbb{Z}/3$、$\mathbb{Z}/2$、$\mathbb{Z}/2$。各块出现的顺序变了，但块本身不变。本章证明这是总能成立的。

## 次正规列

::: definition def:jh-subnormal-series (次正规列)
群$G$的**次正规列**是一列子群
$$ G = G_0 \supseteq G_1 \supseteq \dots \supseteq G_n = \{e\} $$
其中每个$G_{i+1}$都是$G_i$的正规子群。数$n$是这一列的长度。
:::

::: definition def:jh-factors (列的因子)
@def:jh-subnormal-series的次正规列的因子是商群$G_0/G_1, G_1/G_2, \dots, G_{n-1}/G_n$。
:::

最后一项是$G_{n-1}/\{e\} \cong G_{n-1}$。定义允许$G_i = G_{i+1}$，此时因子$G_i/G_{i+1}$是平凡群。对有限群，由拉格朗日定理（@thm:cos-lagrange），对每个$i$有$|G_i| = |G_i/G_{i+1}| \cdot |G_{i+1}|$，因此
$$ |G| = |G_0/G_1| \cdot |G_1/G_2| \cdots |G_{n-1}/G_n| . $$
群的阶是其因子阶的乘积，如同一个整数是其质因数的乘积。

每个$G_{i+1}$只需在它前一项中正规，不必在整个$G$中正规。在$D_4$中，链
$$ D_4 \supseteq \{e, r^2, s, r^2 s\} \supseteq \{e, s\} \supseteq \{e\} $$
是一个次正规列：每一步的指数都是 2，而指数为 2 的子群是正规子群（@prop:hom-index-two）。但$\{e, s\}$不是$D_4$的正规子群，因为$r s r^{-1} = r^2 s$。这就是“次正规”这个词的由来。

## 合成列

有些合成列可以加长。在$\mathbb{Z}/12 \supseteq \langle 4 \rangle \supseteq \{0\}$中，第一个因子是$\mathbb{Z}/4$，子群$\langle 2 \rangle$介于$\mathbb{Z}/12$与$\langle 4 \rangle$之间。因子为单群（@def:alt-simple-group）的一步，不能再插入任何子群：

::: lemma lem:jh-maximal-simple (单因子)
设$N$是$G$的正规子群，且$N \neq G$。商群$G/N$是单群，当且仅当不存在$G$的正规子群$M$满足$N \subsetneq M \subsetneq G$。
:::

::: proof
由对应定理（@thm:hom-correspondence），$M \mapsto M/N$是从$G$中包含$N$的正规子群$M$到$G/N$的正规子群的双射。子群$N$和$G$分别对应于$\{N\}$和$G/N$，且$G/N \neq \{N\}$因为$N \neq G$。所以$G/N$除了这两个子群外没有正规子群，当且仅当$G$在$N$与$G$之间没有严格介于其中的正规子群。
:::

满足这一性质的正规子群$N \neq G$称为$G$的极大正规子群。在$\mathbb{Z}/12$中，极大正规子群是$\langle 2 \rangle$和$\langle 3 \rangle$，它们的指数都是素数。

::: definition def:jh-composition-series (合成列)
群$G$的**合成列**是一串正规子群。它的因子全都是单群。这些因子称为该列的**合成因子**。
:::

单群不是平凡群，所以合成列的各项严格递减。由@lem:jh-maximal-simple可知，每个$G_{i+1}$都是$G_i$的极大正规子群，两项之间不能插入任何子群。本节开头$\mathbb{Z}/12$的三条链都是合成列，它们的因子都是素数阶群。链$\mathbb{Z}/12 \supseteq \langle 4 \rangle \supseteq \{0\}$不是合成列。单群$G$的合成列是$G \supseteq \{e\}$，长度为1；平凡群的合成列是$\{e\}$，长度为0。

在循环群中，子群是$\langle g^{n/d} \rangle$，阶数$n$的每个因数$d$对应一个（@thm:cos-cyclic-subgroups），而且这些子群都是正规的。所以$\mathbb{Z}/n$的一个合成列，就是沿子群格一直往下走，每一步的指数都是素数，如@fig:jh-z12-paths所示。

::: figure fig:jh-z12-paths {fig=a3-jh-z12-paths width=0.95}
$\mathbb{Z}/12$的子群格，按@fig:cos-lattice-z12的方式画了三次。每个面板用颜色标出一条从$\mathbb{Z}/12$降到$\{0\}$的路径，每步的指数都是素数，并标出它的因子。这三条路径是$\mathbb{Z}/12$的三个合成列。
:::

::: proposition prop:jh-existence (合成列的存在性)
每个有限群都有一个合成列。
:::

::: proof
我们对$|G|$进行归纳。若$|G| = 1$，则$G = \{e\}$是长度为0的合成列。设$|G| > 1$。$G$中满足$N \neq G$的正规子群$N$构成一个有限集，而且它非空，因为包含$\{e\}$。从中选取阶数最大的$N$。如果一个正规子群$M$满足$N \subsetneq M \subsetneq G$，它的阶数就会大于$N$，所以这样的子群不存在，由@lem:jh-maximal-simple可知$G/N$是单群。由于$|N| < |G|$，归纳假设给出一个合成列$N = N_0 \supseteq \dots \supseteq N_k = \{e\}$。于是$G \supseteq N_0 \supseteq \dots \supseteq N_k$是$G$的合成列。
:::

群$\mathbb{Z}$是无限群，它没有合成列（@prop:jh-z-no-series）。

## 用计算机找合成列

@prop:jh-existence的证明是一个算法。对一个用乘法表给出的群，程序找出满足@alg:cos-all-subgroups的子群，保留正规的，然后一步一步向下走。

::: algorithm alg:jh-maximal-normal (最大正规子群)
输入：有限群$G$的表、它的子群列表，以及一个子群$K$。输出：$K$的极大正规子群。

1. 保留$G$中同时满足以下条件的子群$N$：对所有$x \in K$和$y \in N$，都有$N \subseteq K$、$N \neq K$和$x y x^{-1} \in N$。
2. 返回那些不包含在任何更大的保留子群中的保留子群$N$。
:::

对于$G$的复合系，放入$K = G$，并用其中一个极大正规子群替换$K$，直到$K = \{e\}$。在包`series`中，子群是元素的有序列表，辅助函数`contains`用于测试包含关系。

```go file=examples/A3/series/series.go region=maximal
var normal [][]int
for _, n := range subs {
    if len(n) < len(k) && NormalIn(t, k, n) {
        normal = append(normal, n)
    }
}
var maximal [][]int
for _, n := range normal {
    top := true
    for _, m := range normal {
        if len(m) > len(n) && contains(m, n) {
            top = false
            break
        }
    }
    if top {
        maximal = append(maximal, n)
    }
}
```

`examples/A3/series/`中的测试在$\mathbb{Z}/12$、$\mathbb{Z}/60$、$\mathbb{Z}/24$、$S_4$、$D_6$、$Q_8$和$A_5$上运行程序。测试还列出了所有合成列：$\mathbb{Z}/12$有3个，$\mathbb{Z}/60$有12个，$S_4$有3个，$D_6$有4个，$A_5$有1个。在每个群中，所有合成列的因子阶数都相同。下一节证明，这对每个有限群都成立。

::: check chk:jh-series
1. 写出$\mathbb{Z}/30$的一个合成列及其因子。
2. $D_4 \supseteq \langle r \rangle \supseteq \{e\}$是合成列吗？如果不是，请在它里面再加一个子群。
3. 求出 $S_3$ 的所有复合级数。
:::
