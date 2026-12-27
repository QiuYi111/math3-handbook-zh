---
title: 由弱初始集构造初始对象
---

初始对象是整个范畴的极限。本节用一个对象集合代替整个范畴，并证明：带有这样一个集合的完备范畴有初始对象。同时说明为什么需要一个集合：小的完备范畴是前序。

## 弱初始集合

::: definition def:aft-weakly-initial (弱初始集)
设 $\mathcal{C}$ 为一个范畴。$\mathcal{C}$ 中的一个对象集合 $W$ 称为**弱初始集合**，当且仅当 $\mathcal{C}$ 中的每个对象 $X$ 都至少有一个来自某个 $w \in W$ 的态射 $w \to X$。
:::

::: lean def:aft-weakly-initial
:::

初始对象 $I$ 给出弱初始集合 $\{I\}$。区别在于，从 $W$ 出发的态射不必是唯一的。以下是三个实例。

1. 在非空集合范畴中，$\{\{0\}\}$是弱初始集，因为每个非空集合都有一个从$\{0\}$出发的映射。这个范畴没有初始对象。若有初始对象$I$，则它必须非空，于是它有两个不同的映射到$\{0, 1\}$。该范畴有所有积，其空积为$\{0\}$。但没有任何非空集合能映射到$\{0\}$并使两个常值映射$\{0\} \to \{0, 1\}$相等，所以这个等化子不存在。
2. 在偏序中，集合$W$是弱初始集，当且仅当每个对象都位于$W$的某个元素之上。在@fig:aft-question中$\mathsf{Ord}^{\mathrm{op}}$的有限截断$\{0, 1, \dots, n\}$里，一个集合是弱初始集，当且仅当它包含$n$。
3. 设$\mathcal{E}$是由所有满足如下条件的对$(G, g)$构成的范畴：有限群$G$的元素都满足$x^6 = 1$，且$g \in G$。态射$(G, g) \to (H, h)$是满足$g$被映到$h$的同态。每个$g$的阶都整除$6$，所以循环群$\langle g \rangle$同构于$\mathbb{Z}/d$，其中$d \in \{1, 2, 3, 6\}$。满足$1 \mapsto g$的同态$\mathbb{Z}/d \to G$是态射$(\mathbb{Z}/d, 1) \to (G, g)$。所以这四个对$(\mathbb{Z}/d, 1)$构成弱始集。

## 初始对象定理

证明先取弱初始集的积，再用等化子把它缩小。@fig:aft-weakly-initial显示了这两步：一般情况下，以及上面第三种情形中。

::: figure fig:aft-weakly-initial {fig=f6-aft-weakly-initial width=0.95}
通过积和等化子从弱初始集构造初始对象。左：定理的证明。弱初始集$w_1, \dots, w_k$，其积$P$及投影，$P$的自同态$s$，以及所有这些自同态的共同等化子$e \colon E \to P$。每个对象$X$都从某个$w_i$得到态射，因而也从$P$和$E$得到态射。右：在由指数整除$6$的有限群$G$与元素$g$∈$G$组成的对$(G, g)$所构成的范畴中，同样的步骤。态射$(G, g) \to (H, h)$是把$g$映到$h$的同态。四个循环群$\mathbb{Z}/1$、$\mathbb{Z}/2$、$\mathbb{Z}/3$和$\mathbb{Z}/6$，各自配上生成元$1$，构成弱初始集，因为每个$(G, g)$都从由其生成元$g$生成的循环群得到态射。它们的积是$P = \mathbb{Z}/2 \times \mathbb{Z}/3 \times \mathbb{Z}/6$，其中$p = (1, 1, 1)$；$(P, p)$的自同态的共同等化子是由$p$生成的子群，同构于$\mathbb{Z}/6$。程序列出群$P$的$1296$个自同态，保留固定$p$的$36$个，并验证被所有这些自同态固定的元素恰好是$p$的$6$倍。接着验证$(\mathbb{Z}/6, 1)$到每个对$(G, g)$恰有一个态射，其中$G$是群$\mathbb{Z}/2$、$\mathbb{Z}/3$和$\mathbb{Z}/6$中至多两个的积。
:::

该定理要求一个对象的自同态构成一个集合。这是成立的，因为本书中每个范畴都是局部小的（@def:cat-small）。

::: theorem thm:aft-initial (由弱初始集构造初始对象)
设$\mathcal{C}$是完备范畴，且有一个弱初始集$W$。则$\mathcal{C}$有初始对象。
:::

::: proof
设$P = \prod_{w \in W} w$，带投影$\pi_w$。对每个对象$X$，存在态射$f \colon w \to X$，其中$w \in W$，于是有$f \circ \pi_w \colon P \to X$。所以$\{P\}$是弱初始集。

$P$的自同态构成集合$\mathcal{C}(P, P)$。设$e \colon E \to P$是它们的共同等化子：即以两个对象$P$、$P$和$P$的所有自同态为箭头构成的图的极限。所以对每个$s \colon P \to P$都有$s \circ e = e$，而$e$关于这个性质是万有的。态射$f \colon P \to X$给出态射$f \circ e \colon E \to X$，所以$\{E\}$是弱初始集。此外$e$是单态射，因为满足$e \circ a = e \circ b$的两个态射$a, b$是同一个锥经过极限的两种分解。

设$h, k \colon E \to X$。设$m \colon M \to E$是$h$与$k$的等化子，并设$r \colon P \to M$是态射；由于$\{P\}$是弱初始集，这样的态射存在。则$e \circ m \circ r$是$P$的自同态，所以
$$ e \circ (m \circ r \circ e) = (e \circ m \circ r) \circ e = e = e \circ 1_E . $$
由于$e$是单态射，$m \circ r \circ e = 1_E$。于是
$$ h = h \circ m \circ r \circ e = k \circ m \circ r \circ e = k , $$
因为$h \circ m = k \circ m$。所以每个对象都恰好从$E$得到一个态射，且$E$是初始对象。
:::

::: lean thm:aft-initial
:::

在第三种情形中，弱始集的积是$(P, p)$，其中$P = \mathbb{Z}/1 \times \mathbb{Z}/2 \times \mathbb{Z}/3 \times \mathbb{Z}/6$，$p = (0, 1, 1, 1)$，它在同构意义下是该图中的对$(\mathbb{Z}/2 \times \mathbb{Z}/3 \times \mathbb{Z}/6, (1, 1, 1))$。$(P, p)$的自同态固定$p$，因而固定$p$的每个倍数。由@fig:aft-weakly-initial背后的程序可知，这些倍数（共$6$个）是仅有的公共不动点。所以$E = \langle p \rangle$，并且$(E, p) \cong (\mathbb{Z}/6, 1)$，它是始对象：满足$1 \mapsto g$的同态$\mathbb{Z}/6 \to G$存在且唯一，因为$g^6 = 1$。范畴$\mathcal{E}$不完备。若可数多个$(\mathbb{Z}/2, 0)$的副本有积$(Q, q)$，就会给出从有限集$\mathcal{E}((\mathbb{Z}/2, 0), (Q, q))$到$\prod_n \mathcal{E}((\mathbb{Z}/2, 0), (\mathbb{Z}/2, 0))$的双射。这个集合的积有$2^{\aleph_0}$个元素，因为每个因子有$2$个元素：$0$和单位元。所以$\mathcal{E}$中不存在这样的积。证明只用到了这四个对的积，以及有限个态射的等化子，而它们在$\mathcal{E}$中都存在。

## 小的完备范畴是前序

为什么不把$W$取为所有对象的集合？对象构成集合的完备范畴只有很少的态射。下面弗雷德[@freyd1964]的定理表明，只有前序符合条件。

::: theorem thm:aft-freyd-preorder (弗雷德)
设$\mathcal{C}$是小完备范畴。则$\mathcal{C}$中任意两个对象之间至多有一个态射，所以$\mathcal{C}$是前序。
:::

::: proof
假设$f \ne g$是两个态射$X \to Y$。设$I$是$\mathcal{C}$的所有态射构成的集合，并设$Y^I = \prod_{i \in I} Y$。对每个子集$T \subseteq I$，令$u_T \colon X \to Y^I$是这样一个态射：它在$i$处的分量为$f$（当$i \in T$时），为$g$（当$i \notin T$时）。不同的子集给出不同的分量，所以由@def:lim-product中的唯一性，$T \mapsto u_T$是一一的。每个$u_T$都是$\mathcal{C}$中的态射，于是得到一个单射$j \colon \mathcal{P}(I) \to I$。把$j(T)$映到$T$、把其他每个元素映到$\varnothing$的映射$I \to \mathcal{P}(I)$是满射，这与@thm:cantor-power-set矛盾。
:::

::: lean thm:aft-freyd-preorder
:::

所以除非是前序，@thm:aft-initial中的弱初始集不可能是所有对象。不是前序的完备范畴有真类多个对象，而这一定理需要在其中找出一个集合，使每个对象都从它得到态射。在$\mathsf{Ord}^{\mathrm{op}}$中不存在这样的集合：序数集合$W$有上界$\gamma = \bigcup W$，而序数$\gamma + 1$在$\mathsf{Ord}^{\mathrm{op}}$中没有从$W$出发的态射。

## 有限前序关系的情况

在预序中，每个自同态都是恒等映射，因此@thm:aft-initial中的等化步骤不会产生变化。初始对象是$W$的最大下界（如果存在）。程序包`aft`能在有限偏序集中找到它。

::: algorithm alg:aft-initial (从一个弱初始集求有限偏序集的初始对象)
1. 对每一个 $x \in P$
2. | 若无$w \in W$具有$w \le x$，停止：$W$不是弱初始
3. 设$m$为$W$的下确界；若不存在，则终止
4. 如果某些$x \in P$有$m \not\le x$，停止
5. 返回 $m$
:::

::: lean alg:aft-initial
:::

当$W$是弱初始的且$m$存在时，每个$x$都位于某个$w \in W$之上，因而也位于$m$之上。因此步骤4永远不会停止，但程序会检查这一点。步骤2需要$O(|P| \, |W|)$次比较，函数`Meet`再需$O(|P| \, |W|)$次。以下是该循环。

```go file=examples/F6/aft/aft.go region=initial
for x := 0; x < P.N; x++ { // W must be weakly initial
    hit := false
    for _, w := range W {
        if P.Leq[w][x] {
            hit = true
            break
        }
    }
    if !hit {
        return -1, false
    }
}
m, ok := Meet(P, W) // the product of W in the preorder
if !ok {
    return -1, false
}
for x := 0; x < P.N; x++ {
    if !P.Leq[m][x] {
        return -1, false
    }
}
```

::: check chk:aft-initial
1. 在$12$的所有因数按整除关系排成的偏序集中，$\{2, 3\}$是弱初始的吗？$\{1\}$呢？
2. 在范畴$\mathcal{E}$中，$\{(\mathbb{Z}/6, 1)\}$是否是弱初始对象？$\{(\mathbb{Z}/2, 1), (\mathbb{Z}/3, 1)\}$呢？
3. 在@thm:aft-initial的证明中，为什么$P$的所有自同态的联合等化子是某个小图的极限？
:::
