---
title: 对称
---

在$\operatorname{Fn}(\omega, 2)$中，数值 0 和 1 起着相同的作用。本节利用这种对称性来比较相互矛盾的条件。

## 一个交换

设$p = \{(0, 1), (2, 0)\}$和$q = \{(0, 0), (2, 0), (3, 1)\}$。它们因位置0而矛盾。现在在所有条件下交换位置0上的值0和1。条件$p$变为$i(p) = \{(0, 0), (2, 0)\}$，这与$q$相容。@fig:fpos-swap表示一个更小的情形。

::: figure fig:fpos-swap {fig=f9-fpos-swap width=0.95}
在位置0处交换0和1，形成从$\operatorname{Fn}(2, 2)$到自身的映射。条件$p = 1{\cdot}$和$q = 01$相互矛盾。图像$i(p) = 0{\cdot}$与$q$相容。箭头显示了这些条件的移动方式。那些不在箭头起点或终点的元素保持原位。
:::

::: definition def:fpos-homogeneous (弱同质偏序集)
强迫偏序 $\mathbb{P}$ 的一个*自同构*是一个双射 $i: \mathbb{P} \to \mathbb{P}$，满足 $i(\mathbb{1}) = \mathbb{1}$ 并且对所有 $p, q \in \mathbb{P}$ 都有 $p \le q \iff i(p) \le i(q)$。一个强迫偏序 $\mathbb{P}$ 是**弱齐次的**，如果对所有的 $p, q \in \mathbb{P}$ 都存在 $\mathbb{P}$ 的自同构 $i$，使得 $i(p)$ 和 $q$ 相容。
:::

“弱”这个词存在，是因为我们不要求$i(p) = q$成立。这会太过分了：没有任何自同构能将$\mathbb{1}$映射到另一个条件。

::: proposition prop:fpos-cohen-homogeneous (偏函数是齐次的)
设$I$和$J \ne \emptyset$为集合，设$\kappa$为一个无限基数。则$\operatorname{Fn}(I, J, \kappa)$是弱同质的。若$I$、$J$和$\kappa$在$M$中，且$\kappa$是$M$中的一个无限基数，则$\operatorname{Fn}(I, J, \kappa)^M$的自同构存在于$M$中。
:::

::: proof
设$p$和$q$为条件。对于$x \in \operatorname{dom}(p) \cap \operatorname{dom}(q)$，令$\pi_x: J \to J$为交换$p(x)$与$q(x)$、其余值保持不变的映射。对于其他$x \in I$，令$\pi_x$为恒等映射。对于一个条件$r$，令$i(r)$为定义域相同且满足$i(r)(x) = \pi_x(r(x))$的函数。则$i(r)$是一个条件，因为它与$r$有相同数量的元素。映射$i$保持$\supseteq$和$\emptyset$以及$i(i(r)) = r$不变，因为$\pi_x \circ \pi_x$是恒等映射。所以$i$是自同构。在$p$与$q$的每一个公共点$x$处，都有$i(p)(x) = \pi_x(p(x)) = q(x)$。因此$i(p)$和$q$是相容的。

第一个命题是ZFC公理系统的定理，因此在$M$中成立。这是第二个命题。公式$i$仅使用了$p$、$q$、$I$和$J$。
:::

## 什么对称性给出

::: proposition prop:fpos-invariant (条件的不变集)
设$\mathbb{P}$是弱同质的，且设$U \subseteq \mathbb{P}$是非空开集，满足对每个$\mathbb{P}$的自同构$i$，都有$i[U] = U$。则$U$是稠密的。
:::

::: proof
取$p \in U$，并令$q \in \mathbb{P}$。存在一个自同构$i$，使得$i(p)$和$q$有一个公共扩张$r$。此时$i(p) \in U$，而$U$是开集，所以$r \in U$且$r \le q$。
:::

设$\sigma$是一个关于一般对象的陈述，它不提及任何特殊条件；设$U$是保证$\sigma$成立的条件集合。自同构不改变$U$。所以如果一个条件保证$\sigma$，那么$U$是稠密的，每个一般滤子都与$U$相交，并且$\sigma$对所有一般滤子成立。第5章明确了“保证”一词的含义，第6章使用了这一论证。

自同构$i \in M$是$\mathbb{P}$到$\mathbb{P}$的稠密嵌入。因此，如果$G$在$M$上是一般的，那么$i[G]$在$M$上也是一般的（@lem:fpos-dense-embedding）。例如，设$s: \omega \to 2$属于$M$，并在每个满足$s(k) = 1$的位置$k$交换0和1。如果$g$是某个一般滤子的函数，那么$g'$在$g'(k) = g(k) + s(k) \bmod 2$下也是该一般滤子的函数。特别地，你可以改变一个一般实数的有限多个值，它仍然是一般的。

::: example ex:fpos-not-homogeneous (两侧不同的偏序集)
设$\mathbb{P} = \{\mathbb{1}, a, b, a_1, a_2\}$，其中$a_1, a_2 < a$，且$a \perp b$与$a_1 \perp a_2$。自同构必须把$a$映到$a$，因为只有$a$和$\mathbb{1}$有两个不相容的扩张。所以对每个自同构$i$，$i(a) = a$与$b$都不相容，且$\mathbb{P}$不是弱同质的。集合$\{a, a_1, a_2\}$是开集且不变，但不是稠密的。某些一般滤子包含$a$，其中一个包含$b$。
:::

::: pitfall
弱同质性并不是说所有一般滤子都相等，也不是说$g(0)$对它们都取相同的值。陈述“$g(0) = 1$”提到了特殊位置0和值1。自同构可以改变它。
:::

::: check chk:fpos-homogeneous
1. 设$p = \{(0, 1), (1, 1), (4, 0)\}$和$q = \{(1, 0), (4, 0), (5, 1)\}$。描述该证明中的自同构，并给出$i(p)$和$i(q)$。
2. 偏序集$\{\mathbb{1}, a, b\}$且$a \perp b$是否弱同质？
3. 下列哪些集合在$\operatorname{Fn}(\omega, 2)$的所有自同构下保持不变：$\{p : |p| \ge 3\}$、$\{p : 0 \in \operatorname{dom}(p)\}$？
:::
