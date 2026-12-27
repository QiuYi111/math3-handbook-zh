---
title: 正合序列
---

## 模的正合序列

A2第2章定义了向量空间的正合序列（@def:quo-exact-sequence）。这个定义只用到核和像，所以也适用于模。同态序列
$$ \cdots \to M_{i-1} \xrightarrow{\ f_{i-1}\ } M_i \xrightarrow{\ f_i\ } M_{i+1} \to \cdots $$
在$M_i$处正合，是指$\operatorname{im} f_{i-1} = \ker f_i$；如果在每个内部模处都正合，就称这个序列正合。短正合序列是一个正合序列
$$ 0 \to N \xrightarrow{\ f\ } M \xrightarrow{\ g\ } P \to 0 . $$
在$N$处正合意味着$f$是单射，在$P$处正合意味着$g$是满射，在$M$处正合意味着$\operatorname{im} f = \ker g$。所以，$N$同构于$M$的某个子模，并且由第一同构定理得$P \cong M/f(N)$。

::: example ex:modh-exact (短正合序列)
1. 对于$M$的子模$N$，包含映射和商映射给出$0 \to N \to M \to M/N \to 0$。
2. 对于同态$\varphi: M \to N$，序列$0 \to \ker\varphi \to M \to N \to \operatorname{coker}\varphi \to 0$是正合的。
3. 对于$n \geq 1$，序列$0 \to \mathbb{Z} \xrightarrow{\ n\ } \mathbb{Z} \to \mathbb{Z}/n \to 0$是正合的，其中第一个映射是乘以$n$，第二个映射是模$n$约化。@fig:modh-exact画出了$n = 3$的情形。
4. 序列$0 \to \mathbb{Z}/2 \xrightarrow{\ f\ } \mathbb{Z}/4 \xrightarrow{\ g\ } \mathbb{Z}/2 \to 0$是正合的，其中$f(x) = 2x$，且$g(x) = x$定义为对$2$取模。
5. 对于两个模，$0 \to N \xrightarrow{\ \iota_1\ } N \oplus P \xrightarrow{\ p_2\ } P \to 0$是正合的。
:::

::: figure fig:modh-exact {fig=a4-modh-exact width=0.85}
短正合序列$0 \to \mathbb{Z} \to \mathbb{Z} \to \mathbb{Z}/3 \to 0$。顶部：整数。中部：整数在乘以$3$后的像，即$3$的倍数。底部：模$3$的三个等价类。第一个映射的像是$0$所在的类，也是第二个映射的核。
:::

## 分裂序列

例3和例5看起来很相像：在每一例中，中间的模都由两端的模构成。在例5中，它是两端的直和。在例3中则不是：对于$n \geq 2$，$\mathbb{Z}$不同构于$\mathbb{Z} \oplus \mathbb{Z}/n$，因为$\mathbb{Z}$中没有满足$na = 0$的非零元素$a$。

::: definition def:modh-split (分裂正合序列)
如果存在同态$s: P \to M$满足$g s = \mathrm{id}_P$，那么短正合序列$0 \to N \xrightarrow{f} M \xrightarrow{g} P \to 0$称为**分裂正合序列**，或说它*分裂*。
:::

::: lean def:modh-split
:::

::: theorem thm:modh-split (分裂引理)
对于一个$R$-模的短正合序列$0 \to N \xrightarrow{f} M \xrightarrow{g} P \to 0$，下列条件等价。

1. 存在同态$s: P \to M$满足$gs = \mathrm{id}_P$。
2. 存在同态$r: M \to N$满足$rf = \mathrm{id}_N$。
3. 存在同构$h: N \oplus P \to M$，使得对所有$n \in N$和$p \in P$都有$h(n, 0) = f(n)$和$g(h(n, p)) = p$。
:::

::: proof
3 蕴含 1 和 2。令$s(p) = h(0, p)$，于是$gs(p) = p$。令$r = p_1 h^{-1}$，其中$p_1(n, p) = n$。则$rf(n) = p_1 h^{-1} h(n, 0) = n$。

1 蕴含 3。令$h(n, p) = f(n) + s(p)$。它是同态，满足$h(n, 0) = f(n)$和$g h(n, p) = gf(n) + gs(p) = 0 + p = p$，因为$gf = 0$。它是单射：如果$f(n) + s(p) = 0$，对两边作用$g$得$p = 0$，再由$f(n) = 0$得$n = 0$。它是满射：对任意$m \in M$，令$p = g(m)$。则$g(m - s(p)) = p - p = 0$，所以由在$M$处的正合性，存在$n$使$m - s(p) = f(n)$，从而$m = h(n, p)$。

由 2 推出 3 是@exr:modh-splitting-lemma。它构造出$h^{-1}(m) = (r(m), g(m))$。
:::

::: lean thm:modh-split
:::

所以，当且仅当中间的模是两端的直和，并且这种分解与映射相容时，短正合序列才分裂。这时$f(N)$是$M$的直和项，它的补项是$s(P)$。

::: example ex:modh-split (分裂的序列与不分裂的序列)
1. 在域上，每个短正合序列都分裂（A2，@prop:quo-split）：$P$的基可以提升到$M$，而这个提升定义了$s$。
2. 当$n \geq 2$时，序列$0 \to \mathbb{Z} \xrightarrow{n} \mathbb{Z} \to \mathbb{Z}/n \to 0$不分裂。映射$s: \mathbb{Z}/n \to \mathbb{Z}$只能是零映射，因为$\mathbb{Z}$中没有被$n$消去的非零元素。所以$gs = 0 \neq \mathrm{id}$。
3. @ex:modh-exact中的序列$0 \to \mathbb{Z}/2 \to \mathbb{Z}/4 \to \mathbb{Z}/2 \to 0$不分裂。满足$gs = \mathrm{id}$的映射$s$会把$1$送到一个阶为$2$的元素$y$，且$g(y) = 1$。但$2$是$\mathbb{Z}/4$中唯一阶为$2$的元素，而$g(2) = 0$。与它相邻的序列$0 \to \mathbb{Z}/2 \to \mathbb{Z}/2 \oplus \mathbb{Z}/2 \to \mathbb{Z}/2 \to 0$则分裂。@fig:modh-split把这两个序列并排画出。
:::

::: figure fig:modh-split {fig=a4-modh-split width=0.85}
两个两端相同的短正合序列，两端都是$\mathbb{Z}/2$。左图：中间的模$\mathbb{Z}/2 \oplus \mathbb{Z}/2$在右端的每个元素上方都有一个阶为$2$的元素，虚线箭头选出其中一个，构成分割。右图：在$\mathbb{Z}/4$中，$1$上方的元素是$1$和$3$，它们的阶都是$4$，所以没有同态能选出其中之一。
:::

自由模的泛性质给出一大类分裂的序列。

::: proposition prop:modh-free-splits (以自由模为终点的序列分裂)
如果$P$是自由模，那么每个短正合序列$0 \to N \to M \xrightarrow{g} P \to 0$都分裂，并且$M \cong N \oplus P$。
:::

::: proof
设$(e_i)$是$P$的一个基。由于$g$是满射，选取$m_i \in M$使得$g(m_i) = e_i$成立。由@thm:modh-free-universal可知存在一个同态$s: P \to M$，满足$s(e_i) = m_i$。则$gs$与$\mathrm{id}_P$在基上一致，因此由该定理中的唯一性得$gs = \mathrm{id}_P$。
:::

::: lean prop:modh-free-splits
:::

例如，设$\varphi: M \to \mathbb{Z}^k$是阿贝尔群的满同态。则$M \cong \ker\varphi \oplus \mathbb{Z}^k$。第九章利用这一点将主理想整环上模的自由部分分离出来。

::: check chk:modh-exact
1. $0 \to \mathbb{Z}/3 \xrightarrow{f} \mathbb{Z}/9 \xrightarrow{g} \mathbb{Z}/3 \to 0$（其中$f(x) = 3x$，$g(x) = x$在模$3$下），是否正合？它是否分裂？
2. $0 \to \mathbb{Z}/2 \xrightarrow{f} \mathbb{Z}/6 \xrightarrow{g} \mathbb{Z}/3 \to 0$（其中$f(x) = 3x$，$g(x) = x$在模$3$下），是否正合？它是否分裂？
3. 设 $\varphi: \mathbb{Z}^3 \to \mathbb{Z}$, $\varphi(a, b, c) = a + b + c$。求一个分裂 $s$，以及 $\ker\varphi$ 的一组基。
:::
