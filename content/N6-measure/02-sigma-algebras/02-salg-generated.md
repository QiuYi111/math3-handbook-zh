---
title: 生成的σ-代数和博雷尔集
---

我们很少逐个列出σ-代数的成员。我们列举一些希望测量的集合，例如区间，并取包含这些集合的最小σ-代数。本节说明这样的最小σ-代数存在，计算其在有限集上的形式，并用它来定义博雷尔集合。

## 包含一个集族的最小σ-代数

从有限情形开始。设$X = \{1, \dots, 6\}$，假设我们想要测量$A = \{1, 2, 3, 4\}$和$B = \{3, 4, 5\}$。按照点对两个问题的回答进行排序：“该点是否在$A$中？”和“该点是否在$B$中？”：

| 在 $A$ | 在 $B$ | 点 |
| --- | --- | --- |
| 是 | 否 | $\{1, 2\} = A \setminus B$ |
| 是 | 是 | $\{3, 4\} = A \cap B$ |
| 序号 | 是 | $\{5\} = B \setminus A$ |
| 编号 | 编号 | $\{6\} = (A \cup B)^c$ |

这四类中的每一类都由$A$和$B$通过取补集和交集得到，因此任何包含$A$和$B$的σ-代数都包含这四类以及它们的各种并。由@ex:salg-examples的第3部分，这$2^4 = 16$类的各种并构成一个σ-代数，它包含$A = \{1, 2\} \cup \{3, 4\}$和$B = \{3, 4\} \cup \{5\}$。因此这$16$个集合构成包含$A$和$B$的最小σ-代数。集合$\{1\}$不在其中：对$A$和$B$的任何测量都无法区分点$1$和点$2$。

对于无限族，我们无法通过有限个答案对点进行排序。我们改用交点来处理。

::: lemma lem:salg-intersection (σ-代数的交集)
设$\mathcal{A}_i$，对$i$∈索引集$I \ne \emptyset$，是定义在$X$上的σ-代数。则$\bigcap_{i \in I} \mathcal{A}_i$，位于每一个$\mathcal{A}_i$中的集合构成的族，是定义在$X$上的σ-代数。
:::

::: proof
集合$X$包含于每一个$\mathcal{A}_i$中。若$E$包含于每一个$\mathcal{A}_i$中，则$E^c$也包含于其中。若$E_1, E_2, \dots$都包含于每一个$\mathcal{A}_i$中，则它们的并集也包含于其中。
:::

::: definition def:salg-generated (生成的σ-代数)
设$\mathcal{C}$是$X$的子集族。**由族生成的σ-代数**$\mathcal{C}$是$X$上包含$\mathcal{C}$的所有σ-代数的交集$\sigma(\mathcal{C})$。集族$\mathcal{C}$是$\sigma(\mathcal{C})$的一个生成族。
:::

幂集包含$\mathcal{C}$，因此交集是在非空的一族σ-代数上取的，由@lem:salg-intersection，$\sigma(\mathcal{C})$是σ-代数。它包含$\mathcal{C}$，并且包含在每一个包含$\mathcal{C}$的σ-代数中。所以它是包含$\mathcal{C}$的最小σ-代数。由此有两条规则，我们经常用到：

1. 若$\mathcal{C} \subseteq \mathcal{A}$且$\mathcal{A}$是σ-代数，则$\sigma(\mathcal{C}) \subseteq \mathcal{A}$；
2. 如果$\mathcal{C} \subseteq \sigma(\mathcal{D})$和$\mathcal{D} \subseteq \sigma(\mathcal{C})$，那么$\sigma(\mathcal{C}) = \sigma(\mathcal{D})$。

定义中并未列出成员。在有限家族的情况下，按答案排序可列出它们。

::: proposition prop:salg-atoms (有限族的原子)
设$\mathcal{C} = \{C_1, \dots, C_n\}$是$X$的有限子集族。称$X$中两点等价，如果对每个$C_j$，它要么同时包含两点，要么都不包含。这个等价关系的等价类就是$\mathcal{C}$的原子。共有$k \le 2^n$个原子，$\sigma(\mathcal{C})$是所有原子的并构成的集族。因此$\sigma(\mathcal{C})$恰有$2^k$个成员。
:::

::: proof
对点$x$，若$x \in C_j$则令$D_j = C_j$，否则令$D_j = C_j^c$。$x$的原子是$D_1 \cap \dots \cap D_n$，所以它属于$\sigma(\mathcal{C})$。原子由其$n$个回答唯一确定，因此至多有$2^n$个原子。原子两两不交且覆盖$X$，所以由@ex:salg-examples的第3部分，原子的各种并构成一个σ-代数。每个$C_j$是对$C_j$回答为“是”的那些原子的并，因此这个σ-代数包含$\mathcal{C}$，也包含$\sigma(\mathcal{C})$。原子的每个并都是$\sigma(\mathcal{C})$中成员的有限并，所以两个集族相等。不同的原子组有不同的并，因为原子两两不交且非空，因此共有$2^k$个并。
:::

::: algorithm alg:salg-generate (由有限集上的一个集族生成的σ-代数)
1. 给定$\{0, \dots, N - 1\}$的子集$C_1, \dots, C_n$
2. 对每个点$p$，写出$n$位回答“$p$是否在$C_j$中？”的回答串
3. 把回答串相同的点归入同一个原子；令这些原子为$P_1, \dots, P_k$
4. 对$\{1, \dots, k\}$的每个子集$S$
5. | 输出原子 $P_i$ 与 $i \in S$ 的并集
:::

程序包`sigma`把至多$64$个点的集合的子集存储为一个64位字的各个比特。第2步和第3步就是函数`Atoms`：

```go file=examples/N6/sigma/sigma.go region=atoms
byKey := map[string]Set{}
var keys []string
for p := 0; p < n; p++ {
    key := make([]byte, len(family)) // the answers for the point p
    for j, a := range family {
        if a>>uint(p)&1 == 1 {
            key[j] = '1'
        } else {
            key[j] = '0'
        }
    }
    k := string(key)
    if _, seen := byKey[k]; !seen {
        keys = append(keys, k)
    }
    byKey[k] |= 1 << uint(p)
}
atoms := make([]Set, 0, len(keys))
for _, k := range keys {
    atoms = append(atoms, byKey[k])
}
```

第4和第5步遍历原子的$2^k$种选择，作为数字的二进制位：

```go file=examples/N6/sigma/sigma.go region=generate
out := make([]Set, 0, 1<<uint(k))
for choice := 0; choice < 1<<uint(k); choice++ {
    var s Set
    for i := 0; i < k; i++ {
        if choice>>uint(i)&1 == 1 {
            s |= atoms[i]
        }
    }
    out = append(out, s)
}
```

代价是$N n$步用于计算原子，$2^k N$步用于输出，其中$N$是点的个数。输出包含$2^k$个集合，所以没有方法能快多少。测试检验上面的例子，以及$8$个集合：包括@fig:salg-opening，以及$200$个在$10$个点上的随机集族。对每个测试，它检验输出包含该集族、有$2^k$个成员，且对补集和并封闭。

## 博雷尔集

在实数轴上，我们至少要测量区间。在度量空间中，以及在任何具有拓扑结构的空间中，我们要测量开集。

::: definition def:salg-borel (博雷尔 σ-代数)
设$X$是拓扑空间（@def:tsp-topology）。**博雷尔σ-代数**$\mathcal{B}(X)$是由$X$的开集生成的σ-代数。它的成员称为$X$的**博雷尔集**。
:::

因此闭集是博雷尔集，因为它们是开集的补集。可数个开集的交，即$G_\delta$集（@def:baire-g-delta），是博雷尔集；可数个闭集的并，即$F_\sigma$集（@def:baire-f-sigma），也是博雷尔集。有理数构成$F_\sigma$集，因为它是单点集$\{q\}$（其中$q \in \mathbb{Q}$）的并；无理数构成$G_\delta$集。由@prop:baire-rationals，有理数不是$G_\delta$集，所以这两类不同。可数个$G_\delta$集的并得到$G_{\delta\sigma}$集，可数个$F_\sigma$集的交得到$F_{\sigma\delta}$集，依此类推。@fig:salg-generated画出了最初几步。这些步骤不会在有限步后结束：要得到所有博雷尔集，需要为每个可数序数设一步。

::: figure fig:salg-generated {fig=n6-salg-generated width=0.85}
第一个博雷尔集合类是$\mathbb{R}$。开集和闭集同时属于$G_\delta$和$F_\sigma$。无理数属于$G_\delta$而不属于$F_\sigma$，有理数属于$F_\sigma$而不属于$G_\delta$。可数多个并集和交集构建出更大的集合类$G_{\delta\sigma}$、$F_{\sigma\delta}$等，它们都属于博雷尔集合。
:::

在$\mathbb{R}$上，许多族生成相同的σ-代数。我们对最常用的族证明这一点。

::: proposition prop:salg-borel-generators (实数轴上的博雷尔集的生成元)
下列每个族都生成$\mathcal{B}(\mathbb{R})$：

1. 开区间 $(a, b)$；
2. 半开区间 $(a, b]$；
3. 射线 $(-\infty, x]$；
4. 闭集。

每个族都可以限制为有理数$a$、$b$和$x$。
:::

::: proof
把这四个生成的σ-代数记为$\mathcal{A}_1, \dots, \mathcal{A}_4$。我们由上述规则2证明每个都等于$\mathcal{B} = \mathcal{B}(\mathbb{R})$。

每个开区间都是开集，所以 $\mathcal{A}_1 \subseteq \mathcal{B}$。每个开集 $U$（$\mathbb{R}$的子集）是包含于 $U$ 的有理端点开区间的并集：对于 $x \in U$，存在 $r > 0$ 满足 $(x - r, x + r) \subseteq U$，且存在有理数 $a, b$ 满足 $x - r < a < x < b < x + r$。这样的区间只有可数多个，因为有理数对（@thm:rationals-countable）只有可数多个。所以 $U \in \mathcal{A}_1$，且 $\mathcal{B} \subseteq \mathcal{A}_1$。这也是 @exr:mtop-open-sets-of-r 的第2部分。

区间$(a, b] = \bigcap_n \left(a, b + \frac1n\right)$在$\mathcal{A}_1$内，且$(a, b) = \bigcup_n \left(a, b - \frac1n\right]$在$\mathcal{A}_2$内，其中$n$足够大，使得$b - \frac1n > a$成立。因此$\mathcal{A}_1 = \mathcal{A}_2$成立。接着，$(a, b] = (-\infty, b] \setminus (-\infty, a]$在$\mathcal{A}_3$内，且$(-\infty, x] = \bigcup_n (x - n, x]$在$\mathcal{A}_2$内，所以$\mathcal{A}_2 = \mathcal{A}_3$成立。最后，闭集是开集的补集，所以$\mathcal{A}_4 = \mathcal{B}$成立。

对于有理数端点，同样的步骤也适用：将$b + \frac1n$换成递减到$b$的有理数$b_n$，依此类推。
:::

平面和$\mathbb{R}^n$的情形相同，只是用盒子代替区间。在$\mathbb{R}^n$中，第$k$层的二进盒子是一个盒子
$$ \left[\frac{j_1}{2^k}, \frac{j_1 + 1}{2^k}\right) \times \dots \times \left[\frac{j_n}{2^k}, \frac{j_n + 1}{2^k}\right) $$
其中各$j_1, \dots, j_n$为整数。两个二进盒子要么互不相交，要么一个包含在另一个内。这样的盒子有可数多个。

::: proposition prop:salg-dyadic (把空间的开集表示为二进盒子的并集)
$\mathbb{R}^n$的每个开集$U$是其闭包含在$U$中的二进盒子的并集，也是可数个互不相交的二进盒子的并集。所以$\mathcal{B}(\mathbb{R}^n)$由二进盒子生成，也由盒子$(a_1, b_1] \times \dots \times (a_n, b_n]$生成。
:::

::: proof
我们使用第$k \ge 0$层、边长至多为$1$的二进盒子。设$x \in U$，并设$r > 0$使球$B(x, r)$包含在$U$中。第$k$层的二进盒子直径为$\sqrt{n} \, 2^{-k}$。取$k$使$\sqrt{n} \, 2^{-k} < r$成立。包含$x$的第$k$层盒子，其闭包含在$B(x, r) \subseteq U$中。因此$U$是所有第$0$层及以上且闭包含在$U$中的盒子的并集。如果某个这样的盒子不含在任何更大的此类盒子中，就称它为极大的。第$k$层的盒子在每个第$0, \dots, k$层（与之一致的）盒子中恰好包含于一个，其中闭包含在$U$中的最大者就是极大的。所以$U$是极大盒子的并集。两个极大盒子互不相交，否则一个包含在另一个中。所以$U$是可数个互不相交的二进盒子的并集，且$U \in \sigma(\text{dyadic boxes})$。反过来，每个二进盒子$\prod_i [a_i, b_i)$是开盒子$\prod_i (a_i - \frac1m, b_i)$与$m \ge 1$的交集，所以它是博雷尔集。

用左边开的盒子$\prod_i (j_i 2^{-k}, (j_i + 1) 2^{-k}]$做同样的证明，可把$U$写成可数个盒子$(a_1, b_1] \times \dots \times (a_n, b_n]$的并集。每个这样的盒子是开盒子$\prod_i (a_i, b_i + \frac1m)$的交集，所以是博雷尔集。
:::

@fig:salg-boxes展示了平面开单位圆盘内极大的二进正方形，对应层级$1$到$6$。

::: figure fig:salg-boxes {fig=n6-salg-boxes width=0.6}
开单位圆盘是若干互不相交的二进正方形的并集。中间的四个正方形边长先为$\frac12$，然后是边长为$\frac14$、$\frac18$及更小的正方形，靠近圆周。正方形在圆周附近变小，但从不碰到圆周；它们的可数并就是开圆盘。
:::

$\mathcal{B}(\mathbb{R})$有多大？由上文提到的可数序数归纳（此处不给出）可知，可数生成族的σ-代数的成员数最多与$\mathbb{R}$一样多。所以博雷尔集只有连续统多个，而$\mathbb{R}$有更多子集（@thm:cantor-power-set）。第3章会给出一个具体的非博雷尔集。

::: check chk:salg-generated
1. 设 $X = \{1, 2, 3, 4, 5\}$、$A = \{1, 2\}$ 和 $B = \{2, 3\}$。列出 $\{A, B\}$ 的原子，并给出 $\sigma(\{A, B\})$ 的成员数量。
2. 证明单点集$\{x\}$（$x \in \mathbb{R}$）生成@ex:salg-examples的可数集与余可数集构成的σ-代数，而不是$\mathcal{B}(\mathbb{R})$。
3. 证明$\mathcal{B}(\mathbb{R})$由$x \in \mathbb{Q}$中的半直线$(x, \infty)$生成。
:::
