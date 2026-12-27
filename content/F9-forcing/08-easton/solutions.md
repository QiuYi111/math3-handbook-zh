---
title: 答案与解法
---

## 自我检测

::: answer chk:east-opening
1. 是第一和第四组。在$(1, 3, 2, 5)$中数值递减。在$(1, 2, \omega, \omega + 1)$中，$\aleph_2$处的值具有共尾性$\aleph_0$。第四组中$\operatorname{cf}(\aleph_{\omega_2}) = \aleph_2 > \aleph_1$，接下来两个值是正则的且足够大。
2. $\aleph_{\omega_1 \cdot 2}$的共尾性是$\aleph_1$。所以这些定律不排除它等于$2^{\aleph_0}$的可能，而共尾性定律排除它等于$2^{\aleph_1}$的可能。
3. 由次序定律$2^{\aleph_0} \le \aleph_5$。所以它是$\aleph_1, \dots, \aleph_5$之一。这些定律没有排除其中任何一个。
4. 取$\kappa = \aleph_0$和$\lambda = \aleph_1$，使$2^{\aleph_0} = 2^{\aleph_1}$。在$\aleph_0$处的定律给出共尾性至少为$\aleph_1$，在$\aleph_1$处的定律给出至少为$\aleph_2$。例如，共同值不是$\aleph_{\omega_1}$。
:::

::: answer chk:east-one
1. $\operatorname{cf}(\lambda) = \aleph_1$。所以$2^{\aleph_0} = \aleph_{\omega_1}$、$2^{\aleph_1} = \aleph_{\omega_1 + 1}$和$2^{\aleph_{\omega_1}} = \aleph_{\omega_1 + 1}$。
2. 每个反链的大小至多为$\kappa$，并且$\kappa \le \mu$。
3. 由@thm:pcar-add-subsets基数保持不变，且$2^{\aleph_1} \ge \aleph_\omega$。共尾性定律排除了$\aleph_\omega$，所以$2^{\aleph_1} \ge \aleph_{\omega + 1}$。在$M$中，偏序集至多有$\aleph_\omega^{\aleph_1} = \aleph_{\omega + 1}$个元素，且由@prop:cof-gch-powers得$\aleph_{\omega + 1}^{\aleph_1} = \aleph_{\omega + 1}$。所以由@prop:pcar-power-bound得$2^{\aleph_1} \le \aleph_{\omega + 1}$。
:::

::: answer chk:east-two
1. 只有$\omega_3$。在$M[G_0]$中有$2^{<\omega_2} = 2^{\aleph_1} = \aleph_3$。这个偏序集是$\omega_2$-闭的，所以$\omega_1$和$\omega_2$都保留下来。它的第一行列出$2^{\omega_1}$中所有的$\aleph_3$个函数，用$\omega_2$步完成，所以$\omega_3$的大小为$\aleph_2$。$\omega_4$-链条件保留其余基数。
2. $2^{\aleph_2} = \aleph_3$。如同证明中那样，我们用$M[G_0]$中的界，现在取$\omega_4$。在那里有$\aleph_5^{\aleph_4} = 2^{\aleph_4} = \aleph_5$。所以在坏模型中$\mathcal{P}(\omega_4)$至多有$|\omega_5|$个元素，而$\omega_5$是它的第三个不可数基数。
3. 两步就够了：先$\operatorname{Fn}(\omega_4 \times \omega_1, 2, \omega_1)$，再$\operatorname{Fn}(\omega_2 \times \omega, 2)$。第一步之后$2^{\aleph_1} = 2^{\aleph_2} = \aleph_4$。第二步中计数为$\aleph_2^{\aleph_0} = \aleph_2$和$\aleph_2^{\aleph_1} = \aleph_2^{\aleph_2} = \aleph_4$。
4. $\aleph_7^{\aleph_1} = \aleph_7 \cdot \aleph_6 \cdot \aleph_5^{\aleph_1} = \aleph_7$，因为 $\aleph_5^{\aleph_1} = (2^{\aleph_1})^{\aleph_1} = \aleph_5$。
:::

::: answer chk:east-lemma
1. 在“一个值”情形中，递归无需在可数阶段$\zeta$停止。第一坐标的反链可以有大小$\aleph_1$，于是$\mathbb{Q}$对第二坐标不一定有下界。
2. 是的。从$\omega$到$\omega_1^M$的在$M[G \times H]$中的满射，由引理第2部分会属于$M[G]$。$\mathbb{P}$的 ccc 性质排除了这一点。
3. 是的。设$\lambda = \aleph_0$，取$\mathbb{P}_1$的通用函数的一行。它是$M[H]$中从$\omega_1$到2的函数，且不在$M$中。如果它在$M[G]$中，由@thm:pcar-product可知它也在$M[G] \cap M[H] = M$中。
4. 我们从不使用整个序列的下界。在每一步$\xi < \lambda^+$中，我们只使用先前条件的界。对于两个索引$\eta < \xi$，条件$q_\xi$就足够了。
:::

::: answer chk:east-product
1. 忽略未定义的$p(\kappa)$与$p(\kappa) = \emptyset$之间的区别，条件就是$\mathbb{P}_0 \times \mathbb{P}_1$中的一对。支撑都是有限的，所以都允许。
2. 两个都不是。$\aleph_\omega$的共尾性是$\aleph_0$。$\aleph_{\omega_n}$的共尾性是$\aleph_n$，且必须大于$\aleph_n$。
3. 它的坐标是$\aleph_0$和$\aleph_1$，具有偏序集$\operatorname{Fn}(\omega_2 \times \omega, 2)$和$\operatorname{Fn}(\omega_3 \times \omega_1, 2, \omega_1)$。它满足$\aleph_2$-链条件。
4. 偏序集$\operatorname{Fn}(E(\lambda) \times \lambda, 2, \lambda)$不是$\lambda^+$-闭的。对$\xi < \lambda$，令$p_\xi$在所有满足$\eta < \xi$的$(0, \eta)$上取值为0。这个长度为$\lambda$的序列没有下界，因为任何下界都会包含$\lambda$个元素。
:::

::: answer chk:east-theorem
1. $2^{\aleph_1} = \aleph_2$，因为$\aleph_2$大于$\aleph_1$，是正则的且至少为$E(\aleph_0)$。对于$\aleph_3$，我们需要一个至少为$\aleph_{\omega_3}$且共尾性大于$\aleph_3$的基数。这就是$\aleph_{\omega_3 + 1}$。同一个基数是$2^{\aleph_4}$。
2. 等式$\nu = E(\kappa)$对$\kappa \in \operatorname{dom}(E)$成立。它对$\mu \le \kappa$使用$E(\kappa) \ge E(\mu)$。
3. 是的，例如取$\theta = |\mathbb{P}_E|^+$，若$\mathbb{P}_E$是无穷的。这么大的$\theta$无助于保留较小的基数。
4. 这个偏序集是$\aleph_{\omega + 1}$-闭的。所以由@thm:pcar-closed，没有$\aleph_n$获得新的子集，直到$\aleph_{\omega + 1}$的基数都没有丢失。
:::

::: answer chk:east-class
1. 名字$\tau$的值具有一个等级，该等级至多为$\tau$的等级，而这是$M$中的一个序数。集合$g$包含对$M$中所有序数$\beta$的配对$(n, \beta)$。所以它的等级大于$M$中的每个序数。
2. 第一步就失败了。集合$G \cap \operatorname{Fn}(\omega, \alpha)$不是$\operatorname{Fn}(\omega, \alpha)$上的通用滤子，因为存在$n$使$g(n) \ge \alpha$，而$G \cap \operatorname{Fn}(\omega, \alpha)$中没有元素决定$n$处的值。这不是把一个集合和一个闭类分开的情形。
3. 每个条件都是$M$的元素，所以是$M$中的集合。定义域为$M$的真类的函数不是$M$的元素。
:::

::: answer chk:east-singular
1. 所有$2^{\aleph_n}$都是$\aleph_{\omega + 3}$。这是一个高于$\aleph_\omega$的正则基数。所以$2^{\aleph_\omega} = \aleph_{\omega + 3}$。
2. 这里$\rho = \aleph_{\omega_1}$，其共尾性为$\aleph_1$。所以$2^{\aleph_{\omega_1}} = \aleph_{\omega_1 + 1}$。
3. 要找满足$f(\alpha) < \kappa_{r(\alpha)}$的$r(\alpha) < \alpha$。为此$\kappa_\alpha$必须是先前$\kappa_\beta$的上确界。
4. 不是。在上确界为$\aleph_{\omega_1}$的连续递增序列中，指标$\alpha$为极限序数的基数$\kappa_\alpha$都是极限基数。所以紧接在$\kappa_\alpha$之后的位置不构成平稳集。
:::

::: answer chk:east-computing
1. $\aleph_\omega$是奇异的。$2^{\aleph_n}$的上确界是$\aleph_{\omega + 1}$，所以$\sigma = \omega + 1$。它的共尾性大于$\aleph_\omega$，所以$\pi = \omega + 1$。由于$3 \le \omega + 1$，答案是$\aleph_{\omega + 1}$。
2. $\aleph_0$ 和 $\aleph_3$。
3. 次序定律。第一条规则给出$2^{\aleph_3} = \aleph_6$，且$\aleph_5 < \aleph_6$。
4. 仅对$\alpha = 0$和$\alpha = \omega$成立。值为$\aleph_1$和$\aleph_{\omega + 1}$。对$1 \le n < \omega$，若$n \ge 2$，第4步给出$\aleph_n^{\aleph_0} = \aleph_n$，第3步给出$\aleph_1^{\aleph_0} = 2^{\aleph_0} = \aleph_1$。
:::

## 练习题

::: solution exr:east-second-value
这些定律要求该值至少为 $\aleph_4$，并且共尾数至少为 $\aleph_2$。基数$\aleph_4$、$\aleph_5$和$\aleph_{\omega + 1}$都是正则的，并且足够大，且$\operatorname{cf}(\aleph_{\omega_2}) = \aleph_2$。因此这四个基数符合要求。基数$\aleph_3$太小，而$\aleph_\omega$和$\aleph_{\omega_1}$的共尾数分别为$\aleph_0$和$\aleph_1$。一般地，符合要求的值是满足$\operatorname{cf}(\nu) \ge \aleph_2$的基数$\nu \ge \aleph_4$。
:::

::: solution exr:east-omega-one
$\operatorname{cf}(\aleph_{\omega_1}) = \aleph_1 > \aleph_0$，所以共尾数定律在$\aleph_0$处成立，而序律不涉及单个值。设$\aleph_\alpha$是奇异基数，且$\alpha < \omega_1$。则$\alpha$是可数的极限序数，所以$\operatorname{cf}(\aleph_\alpha) = \operatorname{cf}(\alpha) = \omega$。因此不存在更小的奇异基数。对于$2^{\aleph_1}$，这些定律要求该值至少为$\aleph_{\omega_1}$，且共尾数至少为$\aleph_2$。满足这些条件的最小基数是$\aleph_{\omega_1 + 1}$。
:::

::: solution exr:east-cube
$\aleph_2^{\aleph_0} = (2^{\aleph_0})^{\aleph_0} = 2^{\aleph_0} = \aleph_2$。豪斯多夫公式给出 $\aleph_3^{\aleph_0} = \aleph_3 \cdot \aleph_2^{\aleph_0} = \aleph_3$。同样地，有 $\aleph_{n + 1}^{\aleph_0} = \aleph_{n + 1} \cdot \aleph_n^{\aleph_0}$。由归纳法，对所有$n \ge 2$有 $\aleph_n^{\aleph_0} = \aleph_n$。
:::

::: solution exr:east-bad-tables
方案 1、2 和 4 都不是伊斯顿函数。

1. 共尾数定律在$\aleph_1$处不成立，因为$\operatorname{cf}(\aleph_{\omega_1}) = \aleph_1$。
2. $\operatorname{cf}(\aleph_{\omega_n}) = \aleph_n$，所以该定律在每个$\aleph_n$处都不成立。对于$n = 0$，其值是$\aleph_\omega$。
3. $\operatorname{cf}(\aleph_{\omega_{n + 1}}) = \aleph_{n + 1} > \aleph_n$，且这些值递增。因此这是一个伊斯顿函数。
4. $\operatorname{cf}(\aleph_{\omega_5 + \omega}) = \aleph_0$，因此该定律在$\aleph_{\omega + 1}$处失效。
:::

::: solution exr:east-upper-values
1. $\operatorname{cf}(\lambda) = \aleph_4$。我们有 $2^{\aleph_0} = \aleph_1$ 和 $2^{\aleph_1} = \aleph_2$。对于$\mu = \aleph_2$和$\mu = \aleph_3$，$\lambda$ 的共尾数大于$\mu$，所以有 $2^\mu = \aleph_{\omega_4}$。对于$\aleph_4 \le \mu < \aleph_{\omega_4}$，我们有 $2^\mu = \aleph_{\omega_4 + 1}$。对于$\mu \ge \aleph_{\omega_4}$，我们有 $2^\mu = \mu^+$；对于$\mu = \aleph_{\omega_4}$，这也是 $\aleph_{\omega_4 + 1}$。
2. 对于$\mu < \kappa$和对于$\mu \ge \lambda$，该定理给出$2^\mu = \mu^+$。设$\kappa \le \mu < \lambda$。若$\mu^+ = \lambda$，则$\lambda$是正则的且$\operatorname{cf}(\lambda) > \mu$。因此$2^\mu = \lambda = \mu^+$。若$\mu^+ \ne \lambda$，则$\mu^+ < \lambda \le 2^\mu$。
:::

::: solution exr:east-equal-powers
取$\operatorname{Fn}(\omega_2 \times \omega, 2)$，其中@thm:east-one是一个定理，且$\kappa = \aleph_0$、$\lambda = \aleph_2$。 $\aleph_2$的共尾数大于$\aleph_0$和$\aleph_1$。所以有 $2^{\aleph_0} = 2^{\aleph_1} = \aleph_2$。是的，存在双射，因为在这个模型中这两个集合的大小都是$\aleph_2$。
:::

::: solution exr:east-strict
1. 设$E(\aleph_0) = \aleph_2$，且$E(\aleph_1) = \aleph_3$。这是一个伊斯顿函数。由@thm:east-easton可知，存在一个模型，其中 $2^{\aleph_0} = \aleph_2 < \aleph_3 = 2^{\aleph_1}$。
2. 由@thm:east-one以及$\kappa = \aleph_0$可知，我们需要$\operatorname{cf}(\lambda) > \aleph_0$，并且此时 $2^{\aleph_0} = \lambda$。对于$\lambda = \aleph_1$，CH 成立。对于$\lambda > \aleph_1$，若$\operatorname{cf}(\lambda) > \aleph_1$，则 $2^{\aleph_1} = \lambda$；若$\operatorname{cf}(\lambda) = \aleph_1$，则 $2^{\aleph_1} = \lambda^+$。所以应使用共尾数为$\aleph_1$的基数$\lambda > \aleph_1$。其中最小的是$\aleph_{\omega_1}$。它给出 $2^{\aleph_0} = \aleph_{\omega_1}$ 和 $2^{\aleph_1} = \aleph_{\omega_1 + 1}$。
:::

::: solution exr:east-size
1. @thm:east-easton的证明表明，在$\nu = E(\lambda)$下 $|\mathbb{P}_E^{\le \lambda}| \le \nu$ 成立。对于$\alpha < E(\lambda)$，设$p_\alpha$的定义域为$\{\lambda\}$，取值为$p_\alpha(\lambda) = \{((\alpha, 0), 0)\}$。这些是$E(\lambda)$个不同的条件。
2. *上界。* 一个条件由它的支集和它的各个支集值决定。它的支集是$2^{\aleph_0} = \aleph_1$个集合之一。在$\aleph_n$处的值是某个大小为$\aleph_{n + 2}$的集合的元素。所以条件至多有$\aleph_1 \cdot \aleph_\omega^{\aleph_0}$个，由 GCH 可知这个数是$\aleph_{\omega + 1}$。*下界。* 这里没有不可数的正则极限基数，所以每个支集都被允许。对每个满足$h(n) < \omega_{n + 2}$的函数$h$，令 $p_h(\aleph_n) = \{((h(n), 0), 0)\}$。这样的函数$h$的个数是$\prod_n \aleph_{n + 2}$。由@thm:cof-konig可知，它大于$\sum_n \aleph_{n + 1} = \aleph_\omega$。
:::

::: solution exr:east-constant
1. 令对所有$n \in \omega$都有 $E(\aleph_n) = \aleph_{\omega + 1}$。该函数是常函数，且$\aleph_{\omega + 1}$是正则的，并且大于每个$\aleph_n$。因此这是一个伊斯顿函数，由@thm:east-easton给出模型。$\aleph_{\omega + 1}$是正则基数，但不在定义域中。它的幂是满足大$\aleph_{\omega + 1}$的$\nu > \aleph_{\omega + 1}$中的最小值。这个值是$\aleph_{\omega + 2}$。
2. $2^{<\aleph_\omega} = \aleph_{\omega + 1} = 2^{\aleph_0}$。由@eq:east-singular-power可得 $2^{\aleph_\omega} = (2^{\aleph_0})^{\aleph_0} = 2^{\aleph_0} = \aleph_{\omega + 1}$。这不需要关于模型的任何信息。
:::

::: solution exr:east-strong-limit
$\kappa$是一个极限基数，其共尾数为$\omega_1$。如果它是奇异基数，那么由@thm:east-silver可得 $2^\kappa = \kappa^+$。它是奇异的：因为正则的$\kappa$会是$\omega_1$，而这不是一个强极限基数。由@thm:cof-power-cof可得 $\kappa^+ \le \kappa^{\aleph_1} \le \kappa^\kappa = 2^\kappa = \kappa^+$。

从$\omega$到$\kappa$的函数是有界的，因为$\operatorname{cf}(\kappa) > \omega$。所以 $\kappa^{\aleph_0} \le \sum_{\alpha < \kappa} |\alpha|^{\aleph_0}$。对无穷的$\mu < \kappa$，每一项至多为$2^{\mu}$，因此小于$\kappa$。所以总和至多为$\kappa$。
:::

::: solution exr:east-konig-check
首先，$\operatorname{cf}(\aleph_\pi) > \aleph_\beta$。在步骤 2.1 中，该值是表中通过步骤 1 的一个值，或是按这一性质选出的基数。在步骤 2.2 中，它是具有这一性质的$\aleph_\sigma$，或是在$\sigma \ge \beta$成立时选出的正则基数$\aleph_{\sigma + 1}$。

- *步骤 3 的答案。* 此时$\alpha \le \pi$，答案是$\pi$。我们有 $\operatorname{cf}(\aleph_\pi) > \aleph_\beta = \operatorname{cf}(\aleph_\alpha)$，所以 $\pi \ne \alpha$。因此 $\pi > \alpha$。
- *步骤 4 的答案。* 这里$\aleph_\beta = \operatorname{cf}(\aleph_\alpha)$不小于$\operatorname{cf}(\aleph_\alpha)$。所以答案是$\alpha + 1$。
:::

::: solution exr:east-gimel
1. 对于正则的$\kappa$，有 $\kappa^{\operatorname{cf}(\kappa)} = \kappa^\kappa = 2^\kappa$。
2. 由@eq:east-singular-power可得 $2^\kappa = \rho^{\operatorname{cf}(\kappa)}$。在第一种情形下，取$\mu < \kappa$，满足$\mu \ge \operatorname{cf}(\kappa)$和$2^\mu = \rho$。则 $\rho^{\operatorname{cf}(\kappa)} = 2^\mu = \rho$。在第二种情形下，$\rho$是长度为$\operatorname{cf}(\kappa)$的共尾序列中各项值$2^{\kappa_\alpha}$的上确界，并且不等于其中任何一项。所以有 $\operatorname{cf}(\rho) = \operatorname{cf}(\kappa)$，且 $2^\kappa = \rho^{\operatorname{cf}(\rho)}$。

按$\kappa$做归纳，可由 gimel 函数得到 $2^\kappa$：当处理到$\kappa$时，我们已知对所有$\mu < \kappa$都有 $2^\mu$，因此也知道$\rho$，从而这一情形得证。
:::

::: solution exr:east-count-lists
1. 程序`Allowed`在`examples/F9/easton`中测试一个列表，而`Lists(4, 6)`遍历所有$6^4 = 1296$个列表。它找到 90 个。
2. 从末项为$u \le v$的合法列表，可以得到末项为$v$的合法列表$\aleph_0, \dots, \aleph_{n + 1}$；第二条规律要求 $v > n + 1$。所以若$v > n + 1$，则 $a_{n + 1}(v) = \sum_{u \le v} a_n(u)$；否则 $a_{n + 1}(v) = 0$。第一行是 $a_0(v) = 1$。

| $v$ | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|
| $a_0(v)$ | 1 | 1 | 1 | 1 | 1 | 1 |
| $a_1(v)$ | 0 | 2 | 3 | 4 | 5 | 6 |
| $a_2(v)$ | 0 | 0 | 5 | 9 | 14 | 20 |
| $a_3(v)$ | 0 | 0 | 0 | 14 | 28 | 48 |

最后一行的和是 $14 + 28 + 48 = 90$。
:::

::: solution exr:east-inaccessible
1. 设$E$的定义域为$\{\theta\}$，取值为$E(\theta) = \theta^{++}$。该值是正则的，且大于$\theta$。因此这是一个伊斯顿函数。由@thm:east-easton可知，基数和共尾数都被保持，而且$2^\theta = \theta^{++}$在$M[G]$中成立。该偏序在$M$中是$\theta$-闭的。所以基数$\mu < \theta$没有新的子集，并且$2^\mu = \mu^+$像在$M$中一样成立。因此 GCH 在$\theta$处不成立，而在其以下处处成立。$\theta$仍是正则的、不可数的强极限基数，所以它是不可达基数。设$\mu < \theta$在$M[G]$中不可达。则$\mu$在$M$中是正则的，并且对$\eta < \mu$而言，$2^\eta < \mu$在$M$中也成立。所以$\mu$在$M$中就不可达。这不可能，因此$\theta$是第一个不可达基数。
2. 是的，基数和共尾数都被保持，因此$\theta$在$M[G]$中是正则且不可数的。设$\mu < \theta$。那么存在一个正则的$\kappa$，满足$\mu \le \kappa < \theta$，并且$2^\mu \le 2^\kappa = \kappa^{++} < \theta$。因此$\theta$是强极限基数。它不在$E$的定义域中。由定理的第 3 部分可知，$2^\theta$是最小的$\nu > \theta$，满足$\operatorname{cf}(\nu) > \theta$，且对所有正则的$\kappa < \theta$都有$\nu \ge \kappa^{++}$。这个数是$\theta^+$。
:::

::: solution exr:east-class-countable
1. 设$\alpha > 0$是$M$中的一个序数，且设$g_\alpha(n) = \bigcup G(\alpha, n)$。在$(\alpha, n)$处有定义的条件是稠密的。所以$g_\alpha$是从$\omega$到$\alpha$的函数。对于$\gamma < \alpha$，满足对某个$n$有$p(\alpha, n) = \gamma$的条件$p$是稠密的。所以$g_\alpha$映满$\alpha$。它在$M[G]$中，因为由$(n, \gamma)$的名称中各有序对与条件$\{((\alpha, n), \gamma)\}$组成的集合就是它的一个名称。$M[G]$中的序数就是$M$中的序数，因为一个名称所取值的秩至多等于该名称的秩。
2. 设$\mathbb{P}_\beta$是所有$p \in \mathbb{P}$满足$\operatorname{dom}(p) \subseteq \beta \times \omega$的集合。这是一个位于$M$中的集合。设$D \in M$在$\mathbb{P}_\beta$中稠密。所有限制在$\beta \times \omega$上属于$D$的$p \in \mathbb{P}$的类在$\mathbb{P}$中稠密，且可定义。因此$G$与之相交，且$G_\beta$与$D$相交。于是$G_\beta$在$\mathbb{P}_\beta$上关于$M$是泛集，且$M[G_\beta]$是ZFC的一个模型，依据@thm:fnam-zfc。一个名称$\tau \in M$是一个集合。因此它内部的所有条件，以及其中嵌套的名称，都位于一个$\mathbb{P}_\beta$中，而$\tau$的值在$M[G_\beta]$中。所以$M[G] = \bigcup_\beta M[G_\beta]$。
3. 假设$X \in M[G]$是$\omega$的所有属于$M[G]$的子集构成的集合。则$X \in M[G_\beta]$对某个$\beta$成立。该模型是传递的，因此$X$的所有元素都在$M[G_\beta]$中。令$\delta$为$M[G_\beta]$中第一个不可数序数。由第1部分，在$M[G]$中存在从$\omega$到$\delta$的满射函数$g_\delta$。令$R$为所有满足$g_\delta(m) < g_\delta(n)$的有序对$(m, n)$构成的集合。在$M$中，通过$\omega \times \omega$与$\omega$之间的双射，把$R$编码为$\omega$的一个子集。该编码在$M[G]$中，故也在$X$中，且$R \in M[G_\beta]$成立。在$M[G_\beta]$中，关系$R$给出从$\omega$到某个序数的映射。若$(m, n)$与$(n, m)$都不在$R$中，则将$m$与$n$等同；否则把$n$映到其前驱的序型。这就是映射$g_\delta$。所以$\delta$在$M[G_\beta]$中是可数的，矛盾。
:::

::: solution exr:east-silver-two
设$\kappa = \aleph_{\omega_1}$、$\theta = \omega_1$和$\kappa_\alpha = \aleph_\alpha$。该序列是连续的，且$2^\mu < \kappa$对所有$\mu < \kappa$成立。

*引理.* 设$F$是函数$f$的几乎不交族，其中$f(\alpha) \in A_\alpha$；并设$S = \{\alpha < \theta : |A_\alpha| \le \kappa_\alpha^{++}\}$是平稳的。则$|F| \le \kappa^{++}$。

*证明.* 我们可以假设对所有$\alpha \in S$都有$A_\alpha \subseteq \kappa_\alpha^{++}$。像在@lem:east-next-values的证明中那样定义$F_{f, T}$和$F_f$。对$\alpha \in T$，满足$g \in F_{f, T}$的取值$g(\alpha) \le f(\alpha)$都落在一个至多有$\kappa_\alpha^+$个元素的集合中。于是该引理给出$|F_{f, T}| \le \kappa^+$和$|F_f| \le 2^\theta \cdot \kappa^+ = \kappa^+$。假设$|F| > \kappa^{++}$，并设$F' \subseteq F$的大小为$\kappa^{++}$。那么$\bigcup_{f \in F'} F_f$的大小至多为$\kappa^{++}$，所以存在$g \in F$不在其中。对每个$f \in F'$，集合$\{\alpha \in S : g(\alpha) \le f(\alpha)\}$不是平稳的。因此在某个平稳集上$f(\alpha) < g(\alpha)$，且$f \in F_g$。于是$\kappa^{++} = |F'| \le |F_g| \le \kappa^+$，矛盾。

*结果。* 函数 $f_X(\alpha) = X \cap \kappa_\alpha$ 对于 $X \subseteq \kappa$ 几乎不相交。它们在 $\alpha$ 处的取值属于 $\mathcal{P}(\kappa_\alpha)$，其大小为 $\aleph_{\alpha + 2} = \kappa_\alpha^{++}$。因此 $2^\kappa \le \kappa^{++} = \aleph_{\omega_1 + 2}$。
:::

::: solution exr:east-increasing
1. 写成$B = \bigcup_n B_n$，其中$B_0 \subseteq B_1 \subseteq \dots$，且$|B_n| \le \aleph_n$。设$g(0) = 0$，对$n \ge 1$，令$g(n)$为$f(n) + 1$在一切$f \in B_{n - 1}$上的上确界。这些至多是$\aleph_{n - 1}$个小于正则基数$\omega_n$的序数，故$g(n) < \omega_n$。若$f \in B_m$，则对所有$n > m$都有$f \in B_{n - 1}$。所以对所有$n > m$都有$f(n) < g(n)$。
2. 对$\xi$作递归。对所有$\eta < \xi$（其中$\xi < \omega_{\omega + 1}$），已给定$f_\eta$。集合$B = \{f_\eta : \eta < \xi\}$至多有$\aleph_\omega$个元素。第1部分给出函数$f_\xi$，使得对所有$\eta < \xi$都有$f_\eta <^* f_\xi$。
3. $|\Pi| \le \aleph_\omega^{\aleph_0} \le 2^{\aleph_\omega} = \aleph_{\omega + 1}$设$(h_\xi)_{\xi < \omega_{\omega + 1}}$为包含$\Pi$中所有元素的列表，必要时需重复元素。在第二部分中取$B = \{f_\eta : \eta < \xi\} \cup \{h_\xi\}$。则对每个$\xi$，有$h_\xi <^* f_\xi$。
4. 设$(f_\xi)$为Shelah序列，并假设$|C| \le \aleph_\omega$。对每个$h \in C$，选取$\xi(h)$，使$h <^* f_{\xi(h)}$。基数$\aleph_{\omega + 1}$是正则的，因此存在$\xi < \omega_{\omega + 1}$，使对所有$h \in C$都有$\xi(h) \le \xi$。由$C$的选取，存在$h \in C$使$f_\xi <^* h$。于是$f_\xi <^* h <^* f_{\xi(h)}$，而$f_{\xi(h)}$是$f_\xi$或$<^* f_\xi$。所以$f_\xi <^* f_\xi$，这是不可能的。Shelah的著作[@shelah1994]证明了该序列的存在，并给出了此类乘积的更多结果。
:::

::: solution exr:east-lean
```lean
import Mathlib.SetTheory.Cardinal.Cofinality.Ordinal

open Cardinal Ordinal

theorem law_of_order {κ μ : Cardinal} (h : κ ≤ μ) :
    (2 : Cardinal) ^ κ ≤ 2 ^ μ :=
  power_le_power_left two_ne_zero h

theorem law_of_cofinality {κ : Cardinal} (h : ℵ₀ ≤ κ) :
    κ < ((2 : Cardinal) ^ κ).ord.cof :=
  lt_cof_ord_power h one_lt_two

example : (2 : Cardinal) ^ ℵ₀ ≠ ℵ_ ω := by
  intro h
  have h1 := law_of_cofinality le_rfl
  rw [h, ord_aleph, cof_omega isSuccLimit_omega0, cof_omega0] at h1
  exact lt_irrefl _ h1
```

在 Mathlib 中，所有基数的类型是`Cardinal`。其上域函数`cof`接受一个序数，因此我们把它写作`.ord.cof`：其中`ord`给出大小为$2^\kappa$的第一个序数。序律是 Mathlib 中的一个引理，上域律也是。后者的条件是$\kappa$是无限的。对最后一条结论，假设$2^{\aleph_0} = \aleph_\omega$。那么`h1`给出$\aleph_0 < \operatorname{cf}(2^{\aleph_0})$，再把右边改写：`ord_aleph`把它变成$\omega_\omega$的上域，`cof_omega`把它变成$\omega$的上域，`cof_omega0`把它变成$\aleph_0$。于是`h1`变成$\aleph_0 < \aleph_0$。
:::
