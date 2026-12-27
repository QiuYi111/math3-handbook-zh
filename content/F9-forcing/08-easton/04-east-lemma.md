---
title: 东顿引理
---

偏序集的两个性质一直保持着我们的基数。链条件保持大基数，闭性保持小基数。在乘积$\mathbb{P} \times \mathbb{Q}$中，一个因子可以具有第一个性质，另一个因子具有第二个性质。我们先用其中一个作力迫。另一个在新模型中还保持它的性质吗？@fig:east-lemma给出了答案。

对于闭性，我们看到答案可以是否定的。上一节的偏序集$\mathbb{P}_1$在$M$中是$\omega_1$-闭的，在$M[G]$中却不是。但我们需要闭性提供的只是它的推论，即不会出现短的新函数。这个推论仍然成立。伊斯顿为他的定理[@easton1970]证明了这个引理。固定$M$的一个无限基数$\lambda$，记$M$中的下一个基数为$\lambda^+$。回顾@def:pcar-closed中的闭性指标：在$\lambda^+$-闭偏序集中，任意长度不超过$\lambda$的递减序列都有下界。

::: lemma lem:east-easton (伊斯顿引理)
设$\lambda$为$M$的无限基数。设$\mathbb{P}, \mathbb{Q} \in M$为力迫偏序集，使得在$M$中，偏序集$\mathbb{P}$具有$\lambda^+$-链条件，且$\mathbb{Q}$是$\lambda^+$-闭的。设$G \times H$在$\mathbb{P} \times \mathbb{Q}$上关于$M$是通用的。

1. 在$M[H]$中，$\mathbb{P}$具有$\lambda^+$-链条件。
2. 每个从$\lambda$到序数的、属于$M[G][H]$的函数都属于$M[G]$。特别地，$\lambda$在$M[G][H]$中和在$M[G]$中的子集相同。
:::

::: figure fig:east-lemma {fig=f9-east-lemma width=0.9}
一个因子在另一个因子之后所保持的性质。从$M$到$M[H]$，偏序集$\mathbb{Q}$是$\lambda^+$-闭的，且$\mathbb{P}$保持它的链条件。从$M$到$M[G]$，偏序集$\mathbb{P}$具有$\lambda^+$-cc。经过它之后，$\mathbb{Q}$可能失去闭性，但不会在$\lambda$上添加新函数。
:::

第2部分的证明是本章中最难的一个。初次阅读时可以跳过它，因为之后我们只使用其结论。

::: proof
*第一部分.* $\lambda^+$是$M$在$M[H]$中的序数，由@thm:pcar-closed可知它仍是基数。假设在$M[H]$中存在一个大小为$\mathbb{P}$的反链。则在$M[H]$中存在一个单射函数$a : \lambda^+ \to \mathbb{P}$，其值两两不相容。设$\dot a$是$a$的名称。有某个$q_0 \in H$迫使$\dot a$是这样的函数。

我们在$M$中工作，构造一个递减序列$(q_\xi)_{\xi < \lambda^+}$，它从$q_0$以下开始，并取条件$a_\xi \in \mathbb{P}$，使得
$$ q_\xi \Vdash \dot a(\check \xi) = \check a_\xi . $$
在步骤$\xi$中，我们有一个长度小于$\lambda^+$的递减序列$(q_\eta)_{\eta < \xi}$。它有下界，因为$\mathbb{Q}$是$\lambda^+$-封闭的。（对于$\xi = 0$，我们以上面的条件$q_0$作为界限。新的条件取代了它，并从现在起称为$q_0$。）由@lem:fnam-decide可知，存在一个位于该下界之下的条件，它决定了$\dot a(\check \xi)$的值。我们取它为$q_\xi$，其值为$a_\xi$。递归出现在$M$中，因为forcing可以在$M$中定义，且$M$满足选择公理。

设 $\eta < \xi < \lambda^+$。则 $q_\xi$ 迫使 $\dot a(\check \eta) = \check a_\eta$和 $\dot a(\check \xi) = \check a_\xi$，并迫使这两个值在 $\mathbb{P}$中不相容。$\mathbb{P}$的两个条件在脱殊扩张中相容，当且仅当它们在 $M$中相容。所以 $a_\eta$和 $a_\xi$在 $M$中不相容。条件 $a_\xi$在 $M$中构成大小为 $\lambda^+$的反链，矛盾。

*第二部分.* 设$f \in M[G][H]$是从$\lambda$到序数的函数。它的值域是一个集合，所以对某个序数$\theta$有$f : \lambda \to \theta$。设$\dot f$是$f$关于$\mathbb{P} \times \mathbb{Q}$的名称。有某个$(p_0, q_0) \in G \times H$迫使$\dot f$是从$\check \lambda$到$\check \theta$的函数。我们寻找条件$q \in H$，使得在$q$之后，滤子$G$决定$\dot f$的所有值。

*我们想要的东西。* 设$D$是所有满足下述条件的$q \in \mathbb{Q}$组成的集合：对每个$\xi < \lambda$，在$M$中都有序列$(A_\xi)_{\xi < \lambda}$和$(h_\xi)_{\xi < \lambda}$，具有这些性质。

- $A_\xi$ 是 $\mathbb{P}$ 中由条件 $p \le p_0$构成的反链，并且是极大的：每个 $r \le p_0$ 都与 $A_\xi$ 中某个元素相容。
- $h_\xi$是一个从$A_\xi$到$\theta$的函数。如果$p \in A_\xi$和$\alpha = h_\xi(p)$，那么$(p, q) \Vdash \dot f(\check \xi) = \check \alpha$。

由@thm:fnam-definability可知，集合$D$属于$M$。我们证明$D$在$q_0$之下稠密。

*一个值。* 设 $\xi < \lambda$ 和 $q_1 \le q_0$。我们找出一个 $q^* \le q_1$ 和一对 $(A_\xi, h_\xi)$，使它们对$q^*$具有这两条性质。在 $M$ 中，我们对 $\zeta$ 递归，选取条件 $p_\zeta \in \mathbb{P}$、条件 $r_\zeta \in \mathbb{Q}$ 和序数 $\alpha_\zeta < \theta$。假设对一切满足$\zeta < \lambda^+$的$\eta < \zeta$，都已选好这些条件。条件 $p_\eta \le p_0$ 两两不相容，序列 $(r_\eta)_{\eta < \zeta}$ 在 $q_1$ 之下递减。分两种情况。

- 有某个$p \le p_0$与所有$\eta < \zeta$的$p_\eta$都不相容。由闭性，条件$r_\eta$有下界$r \le q_1$。我们把$(p, r)$扩张为决定$\dot f(\check \xi)$的条件$(p_\zeta, r_\zeta)$，并令$\alpha_\zeta$为该值。于是$p_\zeta$与所有较早的$p_\eta$都不相容。
- 不存在这样的$p$。那么递推在$\zeta$处停止。

递归在某个$\zeta < \lambda^+$处停止。否则，$\{p_\zeta : \zeta < \lambda^+\}$会是$\mathbb{P}$中大小为$\lambda^+$的反链，与链条件矛盾。设$\zeta$为停止的步数，设$A_\xi = \{p_\eta : \eta < \zeta\}$，并设$h_\xi(p_\eta) = \alpha_\eta$。反链$A_\xi$在$p_0$之下极大，因为第二种情况成立。序列$(r_\eta)_{\eta < \zeta}$的长度小于$\lambda^+$，所以它有下界$q^* \le q_1$。对每个$\eta < \zeta$，都有$(p_\eta, q^*) \le (p_\eta, r_\eta)$。因此$(p_\eta, q^*)$迫使$\dot f(\check \xi) = \check \alpha_\eta$。

*所有值。* 设 $q_1 \le q_0$。在 $M$ 中，我们构造一个在 $q_1$ 之下递减的序列 $(s_\xi)_{\xi < \lambda}$。在第 $\xi$ 步，我们取那些对$\eta < \xi$的$s_\eta$的下界。在这一下界之下，上一段给出一个条件 $s_\xi$ 和一对 $(A_\xi, h_\xi)$。最后，序列长度为 $\lambda$，由闭性它有下界 $q$。更强的条件迫使更多，所以$q$，而各对$(A_\xi, h_\xi)$表明$q \in D$。因此$D$在$q_0$之下稠密。

*$M[G]$中的函数。* 因为$H$是脱殊的且$q_0 \in H$，存在$q \in H \cap D$。固定$q$中的序列$(A_\xi)$和$(h_\xi)$，它们属于$M$。由$p_0 \in G$，结合@lem:fpos-maximal-antichain和@prop:fpos-dense-below，滤子$G$与每个$A_\xi$恰好交于一个元素$p$。于是$(p, q) \in G \times H$，因此$f(\xi) = h_\xi(p)$。这样，$f$就由$G$和两个$M$序列描述出来了。所以$f \in M[G]$。集合$\lambda$的子集由其特征函数给出，最后一句由此得出。
:::

我们在哪里用到了两个假设？在“一个值”中，闭性沿着一个序列使用，而序列的长度起初并不知道。链条件保证它小于 $\lambda^+$。在“所有值”中，闭性沿着长度为 $\lambda$的序列使用。我们从未需要 $\lambda$是正则的。因此，只要$\lambda = \aleph_\omega$，并且偏序具有$\aleph_{\omega + 1}$，这个引理也成立。

## 回到两个基数

取 $\lambda = \aleph_0$，以及 @prop:east-order中的偏序集 $\mathbb{P}_0$和$\mathbb{P}_1$。第一个满足 ccc，即$\aleph_1$-链条件。第二个在$M$中是$\omega_1$-闭的。引理第2部分说，$M[G \times H]$中的所有实数都在 $M[G]$中。所以 $\mathbb{P}_1$不向$M[G]$添加新实数。我们还由@thm:east-one得到 $2^{\aleph_0} = \aleph_3$在$M[G]$中成立，不用再数一次。我们希望对于更大的基数也有这样的分工。

::: example ex:east-lemma-needs (需要链条件)
设$\lambda = \aleph_0$，设$\mathbb{P} = \operatorname{Fn}(\omega, \omega_1)^M$，并设$\mathbb{Q} = \operatorname{Fn}(\omega_1, 2, \omega_1)^M$。则$\mathbb{Q}$在$M$中是$\omega_1$-闭的。但$\mathbb{P}$有一个大小为$\aleph_1$的反链：条件$\{(0, \alpha)\}$，其中$\alpha < \omega_1$。我们证明第2部分不成立。

在$M[G]$中，序数$\omega_1^M$是可数的。所以在$M[G]$中有序数$\gamma_0 < \gamma_1 < \dots$，其上确界为$\omega_1^M$。令$g : \omega_1^M \to 2$为$H$的并，并令$y(n) = g(\gamma_n)$。我们断言$y \notin M[G]$。令$x \in 2^\omega \cap M[G]$。条件$q \in \mathbb{Q}$在$M$中是可数的，所以它的定义域在$\omega_1^M$中有界，并且有某个$\gamma_n$高于这个界。我们在$\gamma_n$处把$q$扩张为值$1 - x(n)$。所以那些迫使$y \ne x$的条件是稠密的。这个稠密集属于$M[G]$，且$H$在$M[G]$上是脱殊的。因此$y \ne x$。所以在$\mathbb{Q}$向$M[G]$添加一个新实数的同时，它不向$M$添加新实数。
:::

::: check chk:east-lemma
1. 在@ex:east-lemma-needs中，证明第2部分的哪一步失败了？
2. 设$\mathbb{P}$满足 ccc，且$\mathbb{Q}$在$M$中是$\sigma$-闭的。$\omega_1^M$是$M[G \times H]$中的基数吗？
3. $M[G][H]$是否可以有不在$M[G]$中的、从$\lambda^+$到$2$的新函数？请用@prop:east-order中的偏序集举例。
4. 第1部分中的递归有$\lambda^+$步，而$\mathbb{Q}$不必有长度这么长的序列的下界。为什么这不成问题？
:::
