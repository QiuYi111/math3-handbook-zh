---
title: 加法
---

对于自然数，$m + n$是经过$n$个步骤后从$m$开始的计数结果。同样的思想也适用于序数，如果一个极限步骤取其之前所有步骤的上确界，则成立。本节通过递归给出定义，说明和是将一个良序置于另一个良序之后所得的序型，并证明加法的法则。

## 定义

固定一个序数$\alpha$。第三章的后继$\beta + 1 = \beta \cup \{\beta\}$是计数的第一步。将$\beta$加到$\alpha$上，从$\alpha$开始取$\beta$步。

::: definition def:oar-addition (序数加法)
对于序数$\alpha$和$\beta$，和$\alpha + \beta$通过递归在$\beta$上定义：

1. $\alpha + 0 = \alpha$;
2. $\alpha + (\beta + 1) = (\alpha + \beta) + 1$;
3. $\alpha + \lambda = \sup \{\alpha + \beta : \beta < \lambda\}$对于一个极限序数 $\lambda$。

此运算称为**序数加法**。
:::

::: lean def:oar-addition
:::

三个情形分别是@prop:wo-three-kinds，第四章的递归定理@thm:tfr-recursion为每个$\alpha$给出一个唯一的类函数$\beta \mapsto \alpha + \beta$。在情形3中，集合$\{\alpha + \beta : \beta < \lambda\}$由替换公理存在，其上确界为其并集，由@prop:wo-sup可知。情形2结合$\beta = 0$得到$\alpha + 1 = \alpha \cup \{\alpha\}$，因此新记号与旧记号一致。

对于自然数，情形1和情形2是第11章F1的递推关系，因此$m + n$是通常的和。情形3是新的。它给出

$$
1 + \omega = \sup \{1 + n : n < \omega\} = \sup \{1, 2, 3, \dots\} = \omega.
$$

但$\omega + 1$是$\omega$的后继，且大于$\omega$。所以$1 + \omega \ne \omega + 1$，加法不具备交换性。

## 和作为序类型

递推关系对数学归纳法很有帮助，但它掩盖了求和式的形式。序型能提供直观的图像。

::: definition def:oar-ordered-sum (有序和)
设$(A, <_A)$和$(B, <_B)$为线性序。它们的*有序和*$A \oplus B$是集合$(\{0\} \times A) \cup (\{1\} \times B)$，其顺序规定：第一部分中的每个元素都在第二部分中的每个元素之前，且每部分保持自身的顺序。
:::

::: lean def:oar-ordered-sum
:::

你可以把$A \oplus B$看作是$A$的一个副本接在$B$的一个副本之后。标签 0 和 1 使得这两个副本互不相交，即使$A$和$B$有公共元素也是如此。如果$A$和$B$是良序集，那么$A \oplus B$也是良序集。一个非空子集要么与前一部分相交，要么不相交，它的最小元是它在$A$中的部分的最小元，否则是在$B$中的最小元。

先给出两个关于类型的引理。两者都使用了@sec:wo-segments的事实。

::: lemma lem:oar-embed (嵌入不会降低类型)
设$A$和$B$为良序，且$f : A \to B$为递增的。则$\operatorname{type}(A) \le \operatorname{type}(B)$。
:::

::: proof
如果不然，则$\operatorname{type}(B) < \operatorname{type}(A)$，由@thm:wo-comparison可知，$g$是$B$到$A_a$的同构映射。映射$g \circ f : A \to A$是递增的，因此$g(f(a)) \ge a$由@lem:wo-increasing得证。但$g(f(a)) \in A_a$，所以$g(f(a)) < a$。这产生矛盾。
:::

::: lean lem:oar-embed
:::

::: lemma lem:oar-union (线段的并集)
设$W$为一个良序，设$S$为$W$的非空初段集合，且其并集为$W$。则$\operatorname{type}(W) = \sup \{\operatorname{type}(I) : I \in S\}$。
:::

::: proof
设 $\gamma$ 为上确界。每个 $I \in S$ 都是 $W$ 的子集，因此 $\operatorname{type}(I) \le \operatorname{type}(W)$ 由 @lem:oar-embed 得出，且 $\gamma \le \operatorname{type}(W)$ 成立。对于反方向，设 $f_I$ 为 $I$ 到其类型的一个同构。若 $I \subseteq J$，则 $f_J$ 在 $I$ 上的限制是 $I$ 到 $\operatorname{type}(J)$ 的一个初始段的同构，而该初始段是序数（由 @prop:wo-ordinal-elements 得出）。所以它等于 $f_I$，由 @prop:wo-iso-unique 得出。映射 $f_I$ 在两个定义域重叠处一致，它们的并构成一个递增映射 $f$，从 $W$ 映入 $\gamma$。由 @lem:oar-embed，得 $\operatorname{type}(W) \le \gamma$。
:::

::: lean lem:oar-union
:::

::: proposition prop:oar-add-type (求和作为序类型)
对于良序$A$和$B$，

$$
\operatorname{type}(A \oplus B) = \operatorname{type}(A) + \operatorname{type}(B).
$$ {#eq:oar-add-type}
:::

::: proof
良序的类型在同构下不变，且$A \oplus B$在$A$和$B$变化时仅在同构意义下变化。因此，只需证明对序数$\alpha$和$\beta$成立的$\operatorname{type}(\alpha \oplus \beta) = \alpha + \beta$。我们对$\beta$、@thm:tfr-induction进行归纳。

1. 对于$\beta = 0$，顺序$\alpha \oplus 0$是$\alpha$的复制品，类型为$\alpha = \alpha + 0$。
2. 顺序$\alpha \oplus (\beta + 1)$是$\alpha \oplus \beta$，在其之后多了一个点$(1, \beta)$。如果$\alpha \oplus \beta$的类型是$\alpha + \beta$，那么新顺序的类型是$(\alpha + \beta) + 1$，即$\alpha + (\beta + 1)$。
3. 设$\lambda$为一个极限。对每个$\beta < \lambda$，集合$\alpha \oplus \beta$是$\alpha \oplus \lambda$的一个初始段，这些段的并集是$\alpha \oplus \lambda$，因为$\lambda$中的每一个元素都属于某个$\beta < \lambda$。由@lem:oar-union及假设可知$\operatorname{type}(\alpha \oplus \lambda) = \sup \{\alpha + \beta : \beta < \lambda\} = \alpha + \lambda$。
:::

::: lean prop:oar-add-type
:::

现在$1 + \omega = \omega$有一个图示。顺序$1 \oplus \omega$是一个点后面跟着一个$\omega$的复制。这又是一行点，第一个点后面没有最后一个点，每个点都有下一个点，且它是一个$\omega$的复制。顺序$\omega \oplus 1$是$\omega$的一个复制后接一个点。这个点下面有无穷多个点，因此该顺序不是$\omega$的复制。@fig:oar-one-plus-omega展示了两者。

::: figure fig:oar-one-plus-omega {fig=f3-oar-one-plus-omega width=0.9}
$1 + \omega$与$\omega + 1$的和。第一行中，新点（实心）位于$\omega$的前面，整行再次是$\omega$的复制。第二行中，新点位于$\omega$的全部之后，在自然数都无法到达的位置上。
:::

::: example ex:oar-sums (小数相加)
1. 对于自然数$n$，和$n + \omega$等于$\omega$，由同一幅图可知：$n$个点在$\omega$的一个副本之前，得到$\omega$的一个副本。
2. 序数$\omega + \omega$是两个$\omega$的副本依次排列的类型。这是第@ex:wo-order-types章第3部分的顺序$\{0, 1\} \times \mathbb{N}$，该部分在第3章中被命名为$\omega \cdot 2$。@sec:oar-multiplication表明$\omega \cdot 2 = \omega + \omega$是一个真正的等式。
3. 和 $(\omega + 1) + \omega$ 是 $\omega$ 的一个副本、一个点，以及 $\omega$ 的第二个副本。这个点与第二个副本共同构成 $1 + \omega = \omega$，因此和为 $\omega + \omega$。这也可以从接下来证明的结合律得出：$(\omega + 1) + \omega = \omega + (1 + \omega) = \omega + \omega$。
:::

## 加法的法则

::: proposition prop:oar-add-laws (加法法则)
对所有序数 $\alpha$、$\beta$ 和 $\gamma$：

1. $0 + \alpha = \alpha$;
2. $(\alpha + \beta) + \gamma = \alpha + (\beta + \gamma)$;
3. 如果 $\beta < \gamma$，那么 $\alpha + \beta < \alpha + \gamma$；
4. 如果 $\alpha + \beta = \alpha + \gamma$，则 $\beta = \gamma$（左消去）；
5. 如果 $\beta \le \gamma$，那么 $\beta + \alpha \le \gamma + \alpha$；
6. $\alpha \le \alpha + \beta$与$\beta \le \alpha + \beta$；
7. 对于一个非空的序数集合$S$，有$\alpha + \sup S = \sup \{\alpha + \beta : \beta \in S\}$。
:::

::: proof
全文使用@prop:oar-add-type。

1. 顺序$0 \oplus \alpha$是顺序$\alpha$的复制品。
2. 两边都是一个$\alpha$的复本，然后是一个$\beta$的复本，再然后是一个$\gamma$的复本。将这三个复本各自与自身对应的地图，是$(\alpha \oplus \beta) \oplus \gamma$到$\alpha \oplus (\beta \oplus \gamma)$的一个同构。
3. 若$\beta < \gamma$，则$\beta = \gamma_\beta$是$\gamma$的一个真段，因此$\alpha \oplus \beta$是$\alpha \oplus \gamma$中位于$(1, \beta)$下方的一个真段。由@prop:wo-no-segment-iso知，良序不与其真段同构，故二者类型不同，且较小的序型由@lem:oar-embed得更小。
4. 若$\beta \ne \gamma$，则其更小，且第3部分给出$\alpha + \beta \ne \alpha + \gamma$。
5. 将第一个副本上的包含映射$\beta \subseteq \gamma$和第二个副本上的恒等映射组合而成的映射，是$\beta \oplus \alpha$到$\gamma \oplus \alpha$的一个递增映射。应用@lem:oar-embed。
6. 第一个复本是$\alpha \oplus \beta$的一个线段，第二个复本是一个子集。对每个应用@lem:oar-embed。
7. 若$S$有最大元素$\delta$，则两边均为$\alpha + \delta$，由第3部分可知。若没有，则$\lambda = \sup S$是极限序数且不在$S$中，且每个$\beta < \lambda$都小于$S$中的某个元素。由第3部分可知，集合$\{\alpha + \beta : \beta < \lambda\}$和$\{\alpha + \beta : \beta \in S\}$具有相同的上界，因此具有相同的上确界，该上确界为$\alpha + \lambda$，由定义可知。
:::

::: lean prop:oar-add-laws
:::

第3部分说明$\beta \mapsto \alpha + \beta$是严格递增的，第7部分说明它是连续的。按照第4章的说法，它是一个正常函数（@def:tfr-normal）。第5部分比第3部分弱。它不能是严格的：$0 < 1$，但$0 + \omega = 1 + \omega$。因此也没有右消去。

::: check chk:oar-addition
1. 计算 $2 + \omega$、$\omega + 2$ 和 $(\omega + 2) + \omega$。
2. 找出与自然数不同的序数 $\alpha \ne \beta$ 和 $\alpha + \omega = \beta + \omega$。
3. 画出顺序$\omega \oplus \omega$在$[0, 1]$中对应的点，如@fig:oar-one-plus-omega所示。除了第一个点，哪个点下面没有紧挨着的点？
:::
