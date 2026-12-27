---
title: 两个基数及其处理顺序
---

设 GCH 在 $M$ 中成立。我们希望得到一个基数不变的扩张，在其中 $2^{\aleph_0} = \aleph_3$ 且 $2^{\aleph_1} = \aleph_5$。每个值都各有一个偏序集，所以要强迫两次。先进行哪一个？先处理较小的基数 $\aleph_0$ 似乎很自然。我们来试试。

## 先处理实数

*第 1 步。* 设 $\mathbb{P}_0 = \operatorname{Fn}(\omega_3 \times \omega, 2)$，并设 $G_0$ 是 $\mathbb{P}_0$ 在 $M$ 上的脱殊滤子。由 @thm:east-one（取 $\kappa = \aleph_0$ 且 $\lambda = \aleph_3$），模型 $M[G_0]$ 具有与 $M$ 相同的基数，并且满足
$$ 2^{\aleph_0} = 2^{\aleph_1} = 2^{\aleph_2} = \aleph_3 , \qquad 2^{\aleph_3} = \aleph_4 , \qquad 2^{\aleph_4} = \aleph_5 . $$

*第二步。* 现在我们想要 $\aleph_5$ 个 $\omega_1$ 的子集。在 $M[G_0]$ 中，我们取偏序集 $\operatorname{Fn}(\omega_5 \times \omega_1, 2, \omega_1)$。它的条件是可数的，且有 $2^{\aleph_0} = \aleph_3$ 个由 0 和 1 构成的可数序列。这是 @ex:pcar-lost 的情形。泛函数的第一行遍历 $2^\omega \cap M[G_0]$ 中的所有序列。因此它列举了 $\aleph_3$ 个实数，耗时 $\omega_1$ 步，而基数 $\aleph_2$ 和 $\aleph_3$ 消失了。

另一种顺序下一切正常。下一个命题恰好说明了会发生什么。在它的陈述和证明中，$\omega_n$始终是序数$\omega_n^M$。

::: proposition prop:east-order (两步的顺序)
设在$M$中成立GCH，设$\mathbb{P}_0 = \operatorname{Fn}(\omega_3 \times \omega, 2)$，且设$\mathbb{P}_1 = \operatorname{Fn}(\omega_5 \times \omega_1, 2, \omega_1)^M$。

1. *实数优先。* 设$G_0$在$\mathbb{P}_0$上关于$M$为通用的，设$\mathbb{Q} = \operatorname{Fn}(\omega_5 \times \omega_1, 2, \omega_1)^{M[G_0]}$，且设$K$在$\mathbb{Q}$上关于$M[G_0]$为通用的。那么$M[G_0][K]$的基数是$M$的基数，除了$\omega_2$和$\omega_3$。在$M[G_0][K]$中，序数$\omega_4$是第二个不可数基数，$\omega_5$是第三个，而$2^{\aleph_0} = \aleph_1$和$2^{\aleph_1} = \aleph_3$成立。
2. $\omega_1$的子集。设$H$在$\mathbb{P}_1$上关于$M$是通用的，且设$G$在$\mathbb{P}_0$上关于$M[H]$是通用的。则$M$与$M[H][G]$具有相同的基数和紧致序数。在$M[H][G]$中，有$2^{\aleph_0} = \aleph_3$和$2^{\aleph_1} = 2^{\aleph_2} = 2^{\aleph_3} = 2^{\aleph_4} = \aleph_5$。
:::

::: proof
*第一部分，基数。* 我们在模型 $M[G_0]$上工作。存在 $\mathbb{Q}$，它由 $\omega_1$封闭，由 @lem:pcar-fn-closed保证。因此 $\omega_1$被保持，且没有新的实数出现。设 $g_0 : \omega_1 \to 2$为 $\bigcup K$的第一行。设 $x \in 2^\omega \cap M[G_0]$。一个条件是可数的，因此可以扩展为一个条件，该条件将 $x$写入第 $0$行的 $\gamma + n$处，其中 $\gamma < \omega_1$是一个极限序数。所以每个这样的 $x$都是 $(g_0(\gamma + n))_{n \in \omega}$，对应某个 $\gamma$。这在 $M[G_0][K]$中给出一个从 $\omega_1$的子集到 $2^\omega \cap M[G_0]$的映射。在 $M[G_0]$中，该集合的大小为 $\omega_3$。因此 $\omega_2$和 $\omega_3$在 $M[G_0][K]$中的大小为 $\aleph_1$，并被丢失。

在$M[G_0]$中我们有$2^{<\omega_1} = \aleph_3$。由@cor:pcar-fn可知，偏序集$\mathbb{Q}$具有$\omega_4$-链条件，且由@thm:pcar-cc知，从$\omega_4$开始的所有基数均被保留。因此，恰好丢失了$\omega_2$和$\omega_3$。

*第一部分，幂。* $M[G_0][K]$的实数就是$M[G_0]$的实数，现在它们的基数为$\aleph_1$。所以$2^{\aleph_0} = \aleph_1$。$\bigcup K$的各行是$\omega_1$的不同子集，共有$|\omega_5|$个。现在$\omega_5$是第三个不可数基数，所以$2^{\aleph_1} \ge \aleph_3$。

对于上界，我们在$M[G_0]$中计算。豪斯多夫公式（@thm:cof-hausdorff）给出
$$ \aleph_5^{\aleph_0} = \aleph_5 \cdot \aleph_4 \cdot \aleph_3^{\aleph_0} = \aleph_5, \qquad \aleph_5^{\aleph_3} = \aleph_5 \cdot \aleph_4 \cdot \aleph_3^{\aleph_3} = \aleph_5 \cdot 2^{\aleph_3} = \aleph_5 , $$
因为$\aleph_3^{\aleph_0} = (2^{\aleph_0})^{\aleph_0} = \aleph_3$。所以$|\mathbb{Q}| \le \aleph_5$。我们使用@prop:pcar-power-bound，结合$M[G_0]$的基数$\omega_3$。在扩展中，$\mathcal{P}(\omega_3)$至多有$|\omega_5|$个元素。那里$\omega_3$的大小是$\aleph_1$，且$|\omega_5| = \aleph_3$。所以$2^{\aleph_1} \le \aleph_3$。

*第二部分.* 由@thm:east-one结合$\kappa = \aleph_1$和$\lambda = \aleph_5$，模型$M[H]$具有$M$的基数与紧致序数。其中 CH 成立，且$2^{\aleph_n} = \aleph_5$对$1 \le n \le 4$成立。集合$\operatorname{Fn}(\omega_3 \times \omega, 2)$在$M$和$M[H]$中相同，因为其元素是有限的。它在$M[H]$中具有ccc性质，如同在每个ZFC模型中一样。因此第二步也保持了基数与紧致序数。它产生了$\aleph_3$个不同的实数，故得$2^{\aleph_0} \ge \aleph_3$。

我们再次数好名字，这次在$M[H]$中数。由豪斯多夫公式
$$ \aleph_3^{\aleph_0} = \aleph_3 \cdot \aleph_2 \cdot \aleph_1^{\aleph_0} = \aleph_3 \cdot 2^{\aleph_0} = \aleph_3, \qquad \aleph_3^{\aleph_n} \le (2^{\aleph_n})^{\aleph_n} = \aleph_5 \text{ for } 1 \le n \le 4 . $$
由@prop:pcar-power-bound知，模型$M[H][G]$满足$2^{\aleph_0} \le \aleph_3$，且对$1 \le n \le 4$满足$2^{\aleph_n} \le \aleph_5$。反过来，$\omega_1$在$M[H]$中的$\aleph_5$个子集仍然存在，所以$2^{\aleph_1} \ge \aleph_5$。幂集的有序性给出$n = 2, 3, 4$的值。@fig:east-order比较这两种顺序。
:::

::: figure fig:east-order {fig=f9-east-order width=0.95}
两种顺序。左：实数先出现，然后新模型的偏序集移除$\aleph_2$和$\aleph_3$。$M$的基数$\aleph_4$和$\aleph_5$获得新的数值。右：$\omega_1$的子集先出现，所有基数得以保留。
:::

::: example ex:east-powers (良好模型中的其他幂)
在$N = M[H][G]$中，我们有$2^{\aleph_0} = \aleph_3$和$2^{\aleph_1} = \aleph_5$。这两个值已经确定了许多其他幂。我们在$N$中进行计算。

- $\aleph_2^{\aleph_0} = \aleph_3$。两端的界是$2^{\aleph_0} \le \aleph_2^{\aleph_0} \le \aleph_3^{\aleph_0} = (2^{\aleph_0})^{\aleph_0} = 2^{\aleph_0}$。
- $\aleph_4^{\aleph_1} = \aleph_5$。同样地，$2^{\aleph_1} \le \aleph_4^{\aleph_1} \le (2^{\aleph_1})^{\aleph_1} = 2^{\aleph_1}$。
- $\aleph_4^{\aleph_0} = \aleph_4$。这里$\aleph_4 > 2^{\aleph_0}$，所以第一项所用的界不适用。豪斯多夫公式给出$\aleph_4^{\aleph_0} = \aleph_4 \cdot \aleph_3^{\aleph_0} = \aleph_4 \cdot \aleph_3$。
:::

## 旧模型的偏序集

在好的顺序下，两个偏序集都来自$M$，因为$\mathbb{P}_0$在两个模型中是同一个集合。所以@thm:pcar-product适用。滤子$G \times H$在$\mathbb{P}_0 \times \mathbb{P}_1$上关于$M$是通用的，且
$$ M[H][G] = M[G \times H] = M[G][H] . $$
因此，我们也可以先用$\mathbb{P}_0$作力迫，再用$\mathbb{P}_1$作力迫。这样就得到好的模型。所以步骤的顺序本身并无害处。第一部分的害处来自第二个偏序集的选择。偏序集$\mathbb{Q}$的条件用到$M[G_0]$中的新实数，而$\mathbb{P}_1$的条件只用到$M$中的实数。

但现在 $\mathbb{P}_1$ 是模型 $M[G]$ 中一个奇怪的偏序集。在 $M$ 中它是 $\omega_1$-闭的，在 $M[G]$ 中则不是。设 $c \in 2^\omega$ 是 $M[G]$ 中一个不在 $M$ 中的实数，设 $p_n$ 是 $p_n(0, k) = c(k)$ 对 $k < n$ 的条件。每个 $p_n$ 都是有限函数，因此它在 $\mathbb{P}_1$ 中。序列 $(p_n)_{n \in \omega}$ 是递减的。一个下界 $q \in \mathbb{P}_1$ 将是 $M$ 中的一个函数，并会给出 $c \in M$。因此不存在下界。

@thm:pcar-closed说，$\mathbb{P}_1$不向$M$添加新实数。它向$M[G]$添加新实数吗？我们不能对$M[G]$使用@thm:pcar-closed。该命题的第二部分说，$M[G \times H]$中至多有$\aleph_3$个实数，这也不能回答：新实数仍可能是其中之一。答案是否定的，而且理由与这两个偏序集无关。

::: check chk:east-two
1. 在坏的顺序下，设第二个偏序集为$M[G_0]$的$\operatorname{Fn}(\omega_5 \times \omega_2, 2, \omega_2)$。哪些基数会被消灭？
2. 在第1部分的坏模型中，找出$2^{\aleph_2}$，其中$\aleph_2$是基数$\omega_4^M$。
3. 我们想要$2^{\aleph_0} = \aleph_2$、$2^{\aleph_1} = \aleph_4$和$2^{\aleph_2} = \aleph_4$。你需要哪些步骤，以及它们的顺序是什么？
4. 计算 $\aleph_7^{\aleph_1}$ 在 $N$ 中的值。
:::
