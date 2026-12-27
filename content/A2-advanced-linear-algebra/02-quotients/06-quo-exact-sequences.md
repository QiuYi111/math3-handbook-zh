---
title: 正合列
---

本章的定理比较沿映射链的核与像。精确序列是表示这类链的简洁方式，它将维度公式归纳为一条规则。

::: definition def:quo-exact-sequence (正合列)
一个线性映射序列
$$ V_0 \xrightarrow{f_1} V_1 \xrightarrow{f_2} V_2 \to \cdots \xrightarrow{f_n} V_n $$
一个线性映射序列是**精确序列**，如果对每个从1到$n - 1$的$i$，都有$\operatorname{im} f_i = \ker f_{i+1}$。**短精确序列**是满足$0 \to U \xrightarrow{f} V \xrightarrow{g} W \to 0$的精确序列。
:::

::: lean def:quo-exact-sequence
:::

在短正合序列中，未标注的映射是零映射。在$U$处的正合性表示$\ker f = 0$，因此$f$是单射。在$W$处的正合性表示$\operatorname{im} g = W$，所以$g$是满射。在$V$处的正合性表示$\operatorname{im} f = \ker g$。因此$V$包含$U$的一个副本$f(U)$，且由@thm:quo-first-isomorphism可知，商群$V/f(U)$是$W$的一个副本。

::: example ex:quo-ses-quotient (商序列)
对于$V$的每个子空间$W$，由$W$的包含映射$i$和商映射$q$构成短正合序列
$$ 0 \to W \xrightarrow{i} V \xrightarrow{q} V/W \to 0 . $$
每个短正合序列都与此同构，在相差同构$U \cong f(U)$和$W \cong V/f(U)$的意义下都形如这个序列。
:::

::: example ex:quo-ses-derivative (求导)
设$P_n$为次数不超过$n$的实多项式空间。序列$0 \to \mathbb{R} \to P_n \to P_{n-1} \to 0$，其中$c \mapsto c$（常数多项式）且$p \mapsto p'$，是正合的。求导的核是常数多项式，且每个次数不超过$n - 1$的多项式在$P_n$中都有原函数。
:::

## 短正合序列的分裂

::: proposition prop:quo-split (向量空间的短正合序列会分裂。)
设$0 \to U \xrightarrow{f} V \xrightarrow{g} W \to 0$为正合。则存在线性映射$s \colon W \to V$，满足$g \circ s = \mathrm{id}_W$，且$V = f(U) \oplus s(W)$。特别地，$V \cong U \times W$。
:::

::: proof
取$W$的一组基$(w_k)$（@thm:fld-basis-exists）。因为$g$是满射，取$v_k$使$g(v_k) = w_k$，并令$s$是满足$s(w_k) = v_k$的线性映射（@thm:fld-free-on-basis）。于是$g \circ s$和$\mathrm{id}_W$在一组基上相同，所以二者相等。每个$v$都可写成$(v - s(g(v))) + s(g(v))$，且第一项属于$\ker g = f(U)$，所以$V = f(U) + s(W)$。若$v$同时属于两者，则$v = s(w)$且$0 = g(v) = w$，所以$v = 0$，并且和是直和（@def:direct-sum-two）。
:::

::: lean prop:quo-split
:::

映射 $s$是一个[截面]{.idx}。它不唯一：每一种$v_k$的选择对应一个，而由此产生的$f(U)$的补集$s(W)$都是$f(U)$的全部补集。这是商结构所回避的选择。

::: corollary cor:quo-alternating-sum (正合序列中的维数)
若$0 \to U \to V \to W \to 0$正合且$V$是有限维的，则$\dim V = \dim U + \dim W$。
:::

::: proof
由@prop:quo-split、$V = f(U) \oplus s(W)$以及$f$和$s$都是单射，维数相加（@thm:dimension-of-sum）。
:::

::: lean cor:quo-alternating-sum
:::

@fig:quo-exact-bars将推论表示为长度为 2、5 和 3 的条。对于有限维空间的更长正合序列$0 \to V_1 \to \cdots \to V_n \to 0$，该规则变为$\sum_i (-1)^i \dim V_i = 0$（@exr:quo-alternating-proof）。秩-零度定理是$0 \to \ker T \to V \to \operatorname{im} T \to 0$的情形。

::: figure fig:quo-exact-bars {fig=a2-quo-exact-bars width=0.85}
一个短正合序列$0 \to U \to V \to W \to 0$，其中$U = \mathbb{Q}^2$、$V = \mathbb{Q}^5$和$W = \mathbb{Q}^3$。$V$的条分解为$\operatorname{im} f = \ker g$，即$U$的一个副本，以及$g$满射到$W$的那部分。因此$5 = 2 + 3$。
:::

::: pitfall pit:quo-groups-do-not-split (群的正合序列未必分裂)
@prop:quo-split用到基，而一般而言只有向量空间才有基。对于阿贝尔群，序列$0 \to \mathbb{Z}/2 \to \mathbb{Z}/4 \to \mathbb{Z}/2 \to 0$，其中$x \mapsto 2x$以及模2约化，是正合但不分裂的。群$\mathbb{Z}/4$有一个4阶元素，而$\mathbb{Z}/2 \times \mathbb{Z}/2$没有。代数卷还会再讲到这一点。
:::

::: check chk:quo-exact-sequences
1. $0 \to \mathbb{R} \to \mathbb{R}^2 \to \mathbb{R} \to 0$,其中$x \mapsto (x, x)$和$(x, y) \mapsto x - y$,是否正合？
2. 为问题1中的映射$g(x, y) = x - y$给出两个不同的截面$s$。
:::
