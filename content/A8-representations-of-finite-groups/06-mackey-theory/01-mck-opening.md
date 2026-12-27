---
title: 双余集
---

一个左陪集$gK$是$K$从右作用于$G$的轨道。如果另一个子群$H$同时从左作用，轨道会变大，它们就是本节的双陪集。它们索引了本章每一个公式的各项。

全章中，$G$是一个有限群，$H$和$K$是子群，表示在$\mathbb{C}$上且维数有限。

## 定义与尺寸

::: definition def:mck-double-coset (双余集)
设$H$和$K$是$G$的子群，且设$g \in G$。$g$的**双余集**是集合
$$ HgK = \{hgk : h \in H, \ k \in K\}. $$
所有双左陪集的集合记作$H \backslash G / K$。
:::

::: lean def:mck-double-coset
:::

群$H \times K$通过$(h, k) \cdot g = hgk^{-1}$作用在$G$上，$g$的轨道是$HgK$。因此两个双陪集要么相等，要么不交，且$G$是它们的无交并。恰好与每个双陪集交于一点的集合$S \subseteq G$是一组代表元，且$G = \bigsqcup_{s \in S} HsK$。若$H = 1$，双陪集就是左陪集$gK$。若$K = 1$，它们就是右陪集$Hg$。

一个双陪集是$K$的若干个左陪集的并：$HgK = \bigcup_{h \in H} hgK$。这些左陪集构成了$gK$在$H$从左侧作用于$G/K$下的轨道。因此，双陪集$H \backslash G/K$对应于$H$在$G/K$上的轨道，同样地，也对应于$K$在$H \backslash G$上的右作用轨道。

::: proposition prop:mck-double-coset-size (一个双陪集的大小) {lean="none: Mathlib has no formula for the size of a double coset, and the proof is left to a later pass"}
对于$g \in G$，
$$ |HgK| = \frac{|H|\,|K|}{|H \cap gKg^{-1}|}. $$
:::

::: proof
让 $H$ 在 $h \cdot xK = hxK$ 上作用于 $K$ 的左陪集。双陪集 $HgK$ 是 $gK$ 轨道中所有陪集的并集。元素 $h \in H$ 固定 $gK$ 当且仅当 $g^{-1}hg \in K$，即当 $h \in gKg^{-1}$。因此，$gK$ 的稳定子是 $H \cap gKg^{-1}$，根据轨道-稳定子定理（A3, @thm:act-orbit-stabilizer），该轨道包含 $|H|/|H \cap gKg^{-1}|$ 个陪集。每个陪集有 $|K|$ 个元素，且不同的陪集互不相交。
:::

所以$H$和$K$的双陪集可以有不同的大小，不像单个子群的陪集。每个大小介于$\max(|H|, |K|)$和$|H|\,|K|$之间。大小$|H|\,|K|$出现在$H$与$gKg^{-1}$仅在$1$相交时。

## 两个例子

在 $S_3$ 与 $H = K = \{1, (1\ 2)\}$ 中，$1$ 的双余集是 $H$，大小为 $2$。对于 $g = (1\ 3)$，其共轭 $gHg^{-1} = \{1, (2\ 3)\}$ 仅与 $H$ 在 $1$ 处相交。因此，$|H(1\ 3)H| = 2 \cdot 2/1 = 4$ 和 $2 + 4 = 6$ 涵盖了全部的 $S_3$。这是 @fig:mck-opening 的分裂。

在$S_4$中，令$H = K = Y = \langle (1\ 2), (3\ 4) \rangle$，则存在阶为$4$的杨子群$S_2 \times S_2$。取$1$、$(2\ 3)$和$(1\ 3)(2\ 4)$。元素$(1\ 3)(2\ 4)$交换$\{1, 2\}$与$\{3, 4\}$，因此它正规化$Y$，且$Y(1\ 3)(2\ 4)Y$有$4 \cdot 4/4 = 4$个元素。共轭$(2\ 3)Y(2\ 3) = \langle (1\ 3), (2\ 4) \rangle$仅与$Y$在$1$处相交，所以$Y(2\ 3)Y$有$16$个元素。由于$4 + 16 + 4 = 24$，这些就是所有的双陪集（@fig:mck-double-cosets）。

::: figure fig:mck-double-cosets {fig=a8-mck-double-cosets width=0.95}
$24$元素在$S_4$中的$6 \times 6$格子单元格里，行是左陪集$gY$，列是右陪集$Yg$的$Y = \langle (1\ 2), (3\ 4) \rangle$。每个单元格包含两个陪集中的元素。双陪集$Y$是一个含有$4$个元素的单元格，$Y(1\ 3)(2\ 4)Y$也是如此。双陪集$Y(2\ 3)Y$是一个由$16$个单元格组成的块，每个单元格含一个元素。
:::

由$gY \mapsto \{g(1), g(2)\}$，$Y$的左陪集与$6$对$\{i, j\} \subseteq \{1, 2, 3, 4\}$一一对应。群$Y$在这些对上的三个轨道是$\{\{1, 2\}\}$、$\{\{3, 4\}\}$以及四个每一半各含一个点的对。因此计数$3$也可由这些轨道推出。

## 计算双陪集

`examples/A8/mackey`列出了双陪集及其乘法表`examples/A8/fingroup`，内容来自第一章。

::: algorithm alg:mck-double-cosets (双余集)
一个群$G$及其乘法表，以及子群$H$和$K$作为元素列表。输出：双陪集$HgK$。

1. 不要将$G$中的任何元素视为可见。
2. 对于每个未出现的$g \in G$，形成$hgk$与$h \in H$及$k \in K$的乘积。将其标记为已出现，并将新产生的项作为一组双陪集记录下来。
3. 列出已记录的双陪集列表。
:::

```go file=examples/A8/mackey/mackey.go region=double-cosets
seen := make([]bool, len(G.Elems))
var out [][]int
for g := range G.Elems {
    if seen[g] {
        continue
    }
    var dc []int
    for _, h := range H {
        for _, k := range K {
            x := G.Table[G.Table[h][g]][k]
            if !seen[x] {
                seen[x] = true
                dc = append(dc, x)
            }
        }
    }
    out = append(out, dc)
}
return out
```

成本为每个双陪集$|H|\,|K|$步，总计$|H|\,|K|\,|H \backslash G/K|$步。测试找出$2, 4$在$S_3$和$4, 16, 4$在$S_4$中的大小，并对每个双陪集检查@prop:mck-double-coset-size。

::: check chk:mck-opening
1. 求 $C_3 = \langle (1\ 2\ 3) \rangle$ 在 $S_3$ 中关于 $H = K = C_3$ 的双陪集，为何它们是陪集？
2. 设$H = S_3$固定点$4$于$S_4$，且$K = Y$。每个双陪集$HgY$有多少个元素？
3. 证明$|H \backslash G / K| = 1$当且仅当$G = HK$。
:::
