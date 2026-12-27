---
title: 可解群
---

群$S_4$不是阿贝尔群，但可以分解为阿贝尔层。它的换位子群是$A_4$（@sec:hom-abelianization），商群$S_4/A_4$的阶为2。$A_4$的换位子群是克莱因群$V = \{e, (1\ 2)(3\ 4), (1\ 3)(2\ 4), (1\ 4)(2\ 3)\}$，$A_4/V$的阶为3。群$V$是阿贝尔群，所以它的换位子群是$\{e\}$。由此得到链
$$ S_4 \supseteq A_4 \supseteq V \supseteq \{e\} $$
各层的阶为$24, 12, 4, 1$，且每个商群$\mathbb{Z}/2$、$\mathbb{Z}/3$、$V$都是阿贝尔群。群$S_5$的表现不同。它的换位子群是$A_5$，而$A_5$的换位子群仍是$A_5$，所以链停在阶为60的群上。本节为这些链命名，并找出哪些群有这种链。

## 具有阿贝尔因子的级数

::: definition def:solv-solvable (可解群)
如果群$G$有一个次正规链，则称它是**可解的**。
$$ G = G_0 \supseteq G_1 \supseteq \dots \supseteq G_n = \{e\} $$
它们的因子$G_i/G_{i+1}$全为阿贝尔群。
:::

每个阿贝尔群都是可解群，对应列$G \supseteq \{e\}$。群$S_3$可解，对应列$S_3 \supseteq A_3 \supseteq \{e\}$，因子是$\mathbb{Z}/2$和$\mathbb{Z}/3$。二面体群$D_n$对每个$n$都可解：旋转群$\langle r \rangle$是指数为2的子群，因此正规（@prop:hom-index-two），且
$$ D_n \supseteq \langle r \rangle \supseteq \{e\} $$
它的因子是$\mathbb{Z}/2$和$\langle r \rangle \cong \mathbb{Z}/n$。阶为$p^n$、其中$p$为素数的群可解，因为@prop:jh-p-group-series的列以$\mathbb{Z}/p$为因子。

要检验一个群是否可解，不必查找它的所有列。看一个列就够了。

::: definition def:solv-derived-series (导出列)
设$G$是群。令$G^{(0)} = G$，并令$G^{(i+1)} = (G^{(i)})'$为$G^{(i)}$的换位子群（@def:hom-commutator-subgroup）。链
$$ G = G^{(0)} \supseteq G^{(1)} \supseteq G^{(2)} \supseteq \dots $$
是$G$的**导出列**。
:::

所以$G^{(1)} = G'$，且$G^{(2)} = G''$。对$S_4$，导出列是$S_4 \supseteq A_4 \supseteq V \supseteq \{e\}$，如@fig:solv-derived-s4所示。导出列的每一项都在$G$中正规，而不只是在它的前一项中正规。

::: figure fig:solv-derived-s4 {fig=a3-solv-derived-s4 width=0.85}
$S_4$的导出列。各竖条的高度依次是$24, 12, 4, 1$，对应$S_4$、$A_4$、$V$和$\{e\}$，每个箭头标出后一项对前一项的阿贝尔商群。
:::

::: lemma lem:solv-derived-normal (导出列是正规列)
设$G$是群，$\varphi$是$G$的自同构。则对每个$i$都有$\varphi(G^{(i)}) = G^{(i)}$。特别地，每个$G^{(i)}$都是$G$的正规子群。
:::

::: proof
同态把换位子映为换位子：$\varphi([a, b]) = \varphi(a)\varphi(b)\varphi(a)^{-1}\varphi(b)^{-1} = [\varphi(a), \varphi(b)]$。我们对$i$归纳证明$\varphi(G^{(i)}) \subseteq G^{(i)}$。当$i = 0$时，无须证明。若$\varphi(G^{(i)}) \subseteq G^{(i)}$，则$\varphi$把每个换位子$[a, b]$（其中$a, b \in G^{(i)}$）映为$G^{(i)}$中两个元素的换位子。这些换位子生成$G^{(i+1)}$，所以$\varphi(G^{(i+1)}) \subseteq G^{(i+1)}$。对$\varphi^{-1}$同理，得到$G^{(i)} \subseteq \varphi(G^{(i)})$。对$g \in G$，共轭映射$x \mapsto gxg^{-1}$是自同构，所以$gG^{(i)}g^{-1} = G^{(i)}$。
:::

::: proposition prop:solv-derived-criterion (导出列判别法)
群$G$可解，当且仅当对某个$n$有$G^{(n)} = \{e\}$。更准确地说，若$G = G_0 \supseteq \dots \supseteq G_n = \{e\}$是因子全为阿贝尔群的次正规列，则对每个$i$都有$G^{(i)} \subseteq G_i$。
:::

::: proof
假设$G^{(n)} = \{e\}$。由@prop:hom-abelianization，$G^{(i+1)}$在$G^{(i)}$中正规，且商群$G^{(i)}/G^{(i+1)}$是阿贝尔群。所以导出列是因子全为阿贝尔群的次正规列，从而$G$可解。

反之，设$G_0 \supseteq \dots \supseteq G_n$是因子全为阿贝尔群的次正规列。我们对$i$归纳证明$G^{(i)} \subseteq G_i$。当$i = 0$时，两边都是$G$。假设$G^{(i)} \subseteq G_i$。则$G^{(i)}$中任意两个元素的换位子也是$G_i$中两个元素的换位子，所以$G^{(i+1)} \subseteq G_i'$。商群$G_i/G_{i+1}$是阿贝尔群，所以由@prop:hom-abelianization得$G_i' \subseteq G_{i+1}$。因此$G^{(i+1)} \subseteq G_{i+1}$。当$i = n$时，得$G^{(n)} \subseteq \{e\}$。
:::

导出列下降最快：任何以阿贝尔群为因子的列，都不能用更少的步数到达$\{e\}$。所需步数是$G$的导出长。$S_4$的导出长为3；除$\{e\}$外的阿贝尔群导出长为1；当$S_3$和$D_n$不是阿贝尔群时，它们的导出长为2。

对有限群，可解性也可以从第9章的合成因子看出。

::: proposition prop:solv-composition (可解群与合成因子)
有限群$G$可解，当且仅当它的所有合成因子都是素数阶循环群。
:::

::: proof
若所有合成因子都是素数阶的，则合成列就是因子全为阿贝尔群的次正规列。反之，设$G$可解，取一个因子全为阿贝尔群的次正规列。每个因子$G_i/G_{i+1}$都是有限阿贝尔群，有合成列。由对应定理（@thm:hom-correspondence），它的各项是$H/G_{i+1}$，其中$H$是满足$G_{i+1} \subseteq H \subseteq G_i$的子群。由第三同构定理（@thm:hom-third-isomorphism），这些子群$H$填满$G_i$到$G_{i+1}$之间的步骤，且所得因子既单又阿贝尔。阿贝尔单群是素数阶循环群（@sec:alt-simplicity）。对每个$i$这样做，得到$G$的合成列，其因子全是素数阶。由Jordan–Hölder定理（@thm:jh-jordan-holder），$G$的每个合成列都有相同的因子。
:::

## 对称群

群$S_1$和$S_2$是阿贝尔群，群$S_3$和$S_4$由上面的列可解。从$n = 5$起，$S_n$的导出列停在$A_n$，如@fig:solv-s5-stuck对$n = 5$所示。

::: theorem thm:solv-sn (可解的对称群)
对称群 $S_n$恰好在 $n \leq 4$时是可解群。对于 $n \geq 5$、$S_n' = A_n$和 $A_n' = A_n$。
:::

::: proof
对于$n \leq 4$，我们之前找到了一个具有阿贝尔因子的级数。令$n \geq 5$。商群$S_n/A_n$的阶为2，因此是阿贝尔群，且由@prop:hom-abelianization得$S_n' \subseteq A_n$。子群$S_n'$在$S_n$中是正规的，且它不是$\{e\}$，因为$S_n$不是阿贝尔群。由@cor:alt-normal-sn得$S_n' = A_n$。接下来，$A_n'$是$A_n$的正规子群，且$A_n$是单群（@thm:alt-an-simple）。所以$A_n' = \{e\}$或$A_n' = A_n$。若为前者，则$A_n$将是阿贝尔群，但$(1\ 2\ 3)$与$(1\ 2\ 4)$不交换。因此$A_n' = A_n$。于是对所有$i \geq 1$有$S_n^{(i)} = A_n \neq \{e\}$，且由@prop:solv-derived-criterion可知$S_n$不可解。
:::

::: figure fig:solv-s5-stuck {fig=a3-solv-s5-stuck width=0.85}
$S_5$的导出列。第一步从120到60，商群为$\mathbb{Z}/2$。之后$A_5$的交换子子群又是$A_5$，导出列永远到不了$\{e\}$。
:::

## 计算导出级数

对于由生成元给出的置换群，我们无需列出元素即可计算导出系。两个事实使得这一点成为可能。设 $G = \langle S \rangle$。

1. 交换子子群$G'$是包含所有$[s, t]$与$s, t \in S$的交换子的最小正规子群$G$。称其为$N$。则$N \subseteq G'$，因为$G'$是正规子群且包含这些交换子。在$G/N$中，生成元的像两两可交换，所以$G/N$是阿贝尔群，且$G' \subseteq N$由@prop:hom-abelianization得出。
2. 一个子群$H = \langle T \rangle$在$G$中是正规的，当且仅当$s t s^{-1} \in H$对所有$s \in S$和$t \in T$成立。那么$sHs^{-1} \subseteq H$对每个生成元$s$也成立。在有限群中，$s^{-1}$是$s$的幂，因此对$s^{-1}$也成立，进而对$G$中的每一个元素都成立。

::: algorithm alg:solv-derived-series (导出系)
一个排列集合$S$生成一个群$G$。输出群$G$的导出级数中各项的阶。

1. 将$T$等于$[s, t]$与$s, t \in S$的交换子，不包含单位元。令$H = \langle T \rangle$。
2. 对每一个$t \in T$和$s \in S$，检验是否满足$s t s^{-1} \in H$。如果不满足，将$s t s^{-1}$添加到$T$中，并扩大$H$。重复此过程，直到所有检验通过。然后$H = G'$。
3. 记录 $|H|$。若 $|H| = 1$，停止：$G$有解。若 $|H| = |G|$，停止：$G' = G$，且 $G$无解。否则将 $S$替换为 $T$，并将 $G$替换为 $H$，然后回到步骤 1。
:::

检验和各项阶都来自由 Schreier-Sims 算法（@alg:alt-schreier-sims）构建的稳定链。包`solvable`按如下方式计算第2步的正规闭包。

```go file=examples/A3/solvable/solvable.go region=closure
var gens []perm.Perm
for _, x := range s {
    if !isIdentity(x) {
        gens = append(gens, x)
    }
}
h := New(g.N, gens)
for i := 0; i < len(h.Gens); i++ {
    for _, y := range g.Gens {
        c := perm.Mul(perm.Mul(y, h.Gens[i]), y.Inv())
        if !h.Chain.Contains(c) {
            h = New(g.N, append(h.Gens, c))
        }
    }
}
return h
```

循环遍历$H$的生成元；新生成元不断加入列表末尾，直到$H$对$G$的每个生成元的共轭都封闭时循环才停止。导出级数重复这一步骤。

```go file=examples/A3/solvable/solvable.go region=derived
orders := []*big.Int{g.Order()}
for {
    h := Derived(g)
    if h.Order().Cmp(g.Order()) == 0 {
        return orders // G' = G: the series is stuck
    }
    orders = append(orders, h.Order())
    if h.Order().Cmp(big.NewInt(1)) == 0 {
        return orders // G is solvable
    }
    g = h
}
```

`examples/A3/solvable/`中的测试给出以下阶。魔方群是@sec:alt-puzzles中魔方的群，由六个面的转动生成。

| 群 | 导出级数的阶 |
|---|---|
| $S_4$ | $24, 12, 4, 1$ |
| $S_5$ | $120, 60$，然后是$A_5' = A_5$ |
| $S_6$ | $720, 360$，然后是$A_6' = A_6$ |
| $D_4$, $Q_8$ | $8, 2, 1$ |
| $D_6$ | $12, 3, 1$ |
| $D_8$ | $16, 4, 1$ |
| 模 3 的海森堡群 | $27, 3, 1$ |
| 魔方群 | $43\,252\,003\,274\,489\,856\,000$，$21\,626\,001\,637\,244\,928\,000$，然后是$G'' = G'$ |

魔方群的交换子子群指数为2，且它自身就是其交换子子群。因此魔方群不可解。指数为2的原因可以在魔方上看到。一次四分之一转动使四个角块构成一个4轮换，因此八个角块的置换符号是从魔方群到$\{\pm 1\}$的满同态。其核的指数为2，由@prop:hom-abelianization可知它包含$G'$，因此核是$G'$。

::: check chk:solv-solvable
1. 写出$D_4$和$\mathbb{Z}/2 \times S_3$的导出级数。
2. $A_4 \times \mathbb{Z}/5$可解吗？$A_5 \times \mathbb{Z}/2$可解吗？
3. 为何每个具有阿贝尔因子的级数项，都包含对应的导出级数项？
:::
