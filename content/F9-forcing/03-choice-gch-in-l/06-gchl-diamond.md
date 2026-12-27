---
title: 对每个子集的一个猜测
---

有人想出一个集合$A$，它是$\omega_1$的子集，并从下方展示给我们。在时刻$\alpha$，我们已经看到了$A \cap \alpha$。对每个可数序数$\alpha$，我们都必须预先写下对$A \cap \alpha$的猜测，即在知道会出现哪个$A$之前。集合$A$共有$2^{\aleph_1}$个，而猜测只有$\aleph_1$个。能否有一列猜测，使得对每个$A$都在许多地方猜对？

这看起来太多了。对$\omega$的子集，在有限时刻这是不可能的，正如@sec:gchl-computing所示。但在$\omega_1$上，这些地方可以是极限序数，而在那里$\mathbf{L}$有一列从不出错的猜测。R. B. 詹森在研究苏斯林问题时发现了它[@jensen1972]。

## 詹森原理

回忆一下，$\omega_1$中的闭无界集是一个闭且无界的子集。平稳集是$\omega_1$的一个子集，它与每个闭无界集都相交（@def:club-stationary）。

::: definition def:gchl-diamond (菱形原理)
一个**菱形序列**是序列$(A_\alpha : \alpha < \omega_1)$，对每个$\alpha$满足$A_\alpha \subseteq \alpha$，使得对每个$A \subseteq \omega_1$，集合
$$ \{\alpha < \omega_1 : A \cap \alpha = A_\alpha\} $$ {#eq:gchl-guess}
是平稳的。**菱形原理**$\Diamond$说：存在一个菱形序列。
:::

集合$A_\alpha$是在$\alpha$处的*猜测*。如果$A \cap \alpha = A_\alpha$，我们说序列在$\alpha$处*抓住*了$A$。@fig:gchl-diamond展示了一个集合$A$和三个猜测。

::: figure fig:gchl-diamond {fig=f9-gchl-diamond width=0.95}
一个集合$A \subseteq \omega_1$（上行）和三个位置上的猜测$A_\alpha$。在$\alpha_1$和$\alpha_3$处，猜测等于$A \cap \alpha$，因此$A$在那里被抓住。在$\alpha_2$处则没有。原理$\Diamond$说，对每个$A$，$A$被抓住的位置与每个闭无界集都相交。
:::

为什么我们要求这些位置构成平稳集，而不是闭无界集？一列猜测无法在两个闭无界集上同时抓住两个集合。如果$A \ne B$，且$\gamma$属于其中一个集合而不属于另一个，那么对所有$\alpha > \gamma$都有$A \cap \alpha \ne B \cap \alpha$。所以，$A$被抓住的位置与$B$被抓住的位置，共同的部分只有序数$\alpha \le \gamma$。两个闭无界集总会在$\gamma$之上相交。而对平稳集来说，可以容纳所有集合。

::: example ex:gchl-even-guess (偶数序数与奇数序数)
每个序数都具有形式$\lambda + n$，其中$\lambda = 0$或$\lambda$是极限，且$n \in \omega$。设$E \subseteq \omega_1$为$n$是偶数的那些序数组成的集合，$O$为$n$是奇数的那些序数组成的集合。在$\omega_1$上的闭无界滤子不是超滤子（@thm:club-ulam）。因此存在一个平稳集$S$，它的补集也是平稳的。设
$$ A_\alpha = \begin{cases} E \cap \alpha & \text{if } \alpha \in S, \\ O \cap \alpha & \text{if } \alpha \notin S . \end{cases} $$
这个序列在每个$\alpha \in S$处抓住$E$，在每个$\alpha \notin S$处抓住$O$。这两组位置都是平稳的。它在任何$\alpha \ge 2$的位置都不抓住集合$\{0\} \cup O$。因此它不是菱形序列。

有了$\aleph_1$个两两不相交的平稳集，我们就能抓住预先给定的$\aleph_1$个集合。ZFC 给出了这样的平稳集（F3 第 9.7 节）。原理$\Diamond$承诺得更多：它能抓住所有$2^{\aleph_1}$个子集，而且其中没有一个事先给定。
:::

## 在 L 中的证明

我们怎样为不知道的集合找到猜测？思路是猜出*第一个反例*。在每个极限序数$\alpha$处，我们问：是否有某个集合逃过了我们至今所做的所有猜测？如果有，就取顺序$<_{\mathbf{L}}$中第一个这样的集合作为下一个猜测。如果最后某个集合$A \subseteq \omega_1$逃过了，就取第一个这样的$A$，并把它放到可数子模型中考察。在那里它被截断在某个$\alpha$处。小世界说，$A \cap \alpha$是在$\alpha$以下第一个逃过的集合。所以它就是我们$\alpha$处的猜测，这样$A$就不会逃过。

证明有许多细节。初读时可以跳过。上面的思路和结论足以支撑本章其余部分。

::: theorem thm:gchl-diamond (詹森)
若$\mathbf{V} = \mathbf{L}$，则$\Diamond$成立。
:::

::: proof
对极限序数$\alpha \le \omega_1$，集合$C \subseteq \alpha$称为$\alpha$中的闭无界集，如果它在$\alpha$中无界，并且包含每个满足$\gamma < \alpha$的极限序数$\sup(C \cap \gamma) = \gamma$。对$\alpha$上的函数$s$，其取值为数对，我们考虑数对$(A, C)$的这个性质：
$$ P(\alpha, s, A, C) : \quad A \subseteq \alpha, \ C \text{ is a club in } \alpha, \text{ and } A \cap \gamma \ne A_\gamma \text{ for each } \gamma \in C , $$ {#eq:gchl-escape}
其中$A_\gamma$是$s(\gamma)$的第一个分量。它表示：$A$在闭无界集$C$上逃过了$s$的猜测。其中所有量词都是有界的，所以它对传递集是绝对的。

*序列的定义。* 我们用递归定义$s(\alpha) = (A_\alpha, C_\alpha)$，其中$\alpha < \omega_1$。

- 设$\alpha$为极限序数。若存在数对$(A, C)$满足$P(\alpha, s \restriction \alpha, A, C)$，就取顺序$<_{\mathbf{L}}$中第一个这样的数对作为$(A_\alpha, C_\alpha)$。若不存在，就令$A_\alpha = C_\alpha = \emptyset$。
- 若$\alpha$是$0$或是后继序数，就令$A_\alpha = C_\alpha = \emptyset$。这些位置不起作用。

我们断言$(A_\alpha : \alpha < \omega_1)$是菱形序列。假设它不是。那么对某个$A \subseteq \omega_1$，$A$被抓住的位置组成的集合不是平稳的，因此与某个闭无界集$C$不相交。这就是说$P(\omega_1, s, A, C)$成立。取顺序$<_{\mathbf{L}}$中具有这个性质的第一个数对$(A, C)$。

*一切都在$L_{\omega_2}$中。* 由@lem:gchl-subsets知，$A, C \in L_{\omega_2}$。对可数的$\alpha$，$\alpha$的子集组成的每个数对$(A', C')$都在$H(\omega_1) = L_{\omega_1}$中（@exr:cstr-h-omega-one）。集合$L_{\omega_2}$满足 ZF 去掉幂集公理，并且$\sigma$（@prop:cstr-l-kappa）。所以我们可以在$L_{\omega_2}$内对$s$做递归。每一步中，$L_{\omega_2}$看到的数对和$\mathbf{V}$相同，它正确判断性质$P$，并按@prop:gchl-order-absolute正确比较这些数对。所以递归给出相同的函数，从而$s \in L_{\omega_2}$。

*可定义性。* 序数$\omega_1$可以在$L_{\omega_2}$中不用参数定义（@ex:gchl-collapse-omega-two）。所以函数$s$可以在那里由它的递归定义。数对$(A, C)$是满足$P(\omega_1, s, A, C)$的第一个数对，而$L_{\omega_2}$是$<_{\mathbf{L}}$的初始段。所以这个数对也可以在$L_{\omega_2}$中定义。

*一个可数子模型。* 设$X \preccurlyeq L_{\omega_2}$可数（@thm:lsk-downward）。则$\omega_1$、$s$、$A$和$C$都在$X$中，因为它们可以用定义给出。由@ex:gchl-collapse-omega-two知，$\alpha = X \cap \omega_1$是可数极限序数，坍缩映射是$\pi : X \to L_\beta$，且
$$ \pi(\omega_1) = \alpha, \qquad \pi(A) = A \cap \alpha, \qquad \pi(C) = C \cap \alpha . $$

*$s$的像。* $s$的元素是数对$(\gamma, s(\gamma))$，其中$\gamma < \omega_1$。这样的数对属于$X$当且仅当$\gamma \in X$，也就是$\gamma < \alpha$。对$\gamma < \alpha$，集合$s(\gamma) = (A_\gamma, C_\gamma)$属于$X$，而$A_\gamma$和$C_\gamma$是$\gamma \subseteq X$的子集。所以$\pi$不移动$A_\gamma$和$C_\gamma$，也不移动$s(\gamma)$和$(\gamma, s(\gamma))$。因此$\pi(s) = \{(\gamma, s(\gamma)) : \gamma < \alpha\} = s \restriction \alpha$。

*$L_\beta$说明了什么。* $L_{\omega_2}$满足句子“$(A, C)$是满足$P(\omega_1, s, A, C)$的第一个数对”。映射$\pi$是从一个初等子模型出发的同构。所以$L_\beta$满足
$$ (A \cap \alpha, C \cap \alpha) \text{ is the first pair with } P(\alpha, s \restriction \alpha, A \cap \alpha, C \cap \alpha) . $$
这在$\mathbf{V}$中也成立吗？性质$P$是绝对的。由@thm:gchl-condensation知，句子$\sigma$在$L_\beta$中为真，所以$L_\beta$有正确的序$<_{\mathbf{L}}$，并且是初始段。若存在更小的、满足性质$P$的数对，它会在$L_\beta$中，而$L_\beta$会看到它。所以该命题在$\mathbf{V}$中为真。

*结尾。* 序数$\alpha$是极限序数。所以按序列的定义，$(A_\alpha, C_\alpha) = (A \cap \alpha, C \cap \alpha)$。特别地，$A \cap \alpha = A_\alpha$。但$C \cap \alpha$是$\alpha$中的闭无界集，所以$C$在$\alpha$中无界，又因为$C$是闭的，所以$\alpha \in C$。由$C$的选取有$A \cap \alpha \ne A_\alpha$。这矛盾。
:::

这种序的两种用法规模不同。在递归中，我们为可数序数$\alpha$选取第一个数对。在反证中，我们为$\omega_1$选取第一个数对。凝聚引理比较这两种选择。用任意的选择函数做不到这一点。

## 从猜测到连续统假设

::: proposition prop:gchl-diamond-ch (菱形原理蕴含 CH)
若$\Diamond$成立，则$2^{\aleph_0} = \aleph_1$。
:::

::: proof
设$(A_\alpha : \alpha < \omega_1)$是菱形序列，$x \subseteq \omega$。则$x$也是$\omega_1$的子集。集合$\{\alpha < \omega_1 : \alpha \ge \omega\}$是闭无界集，所以存在$\alpha \ge \omega$满足$x \cap \alpha = A_\alpha$。由于$x \subseteq \omega \subseteq \alpha$，这就是$x = A_\alpha$。所以每个实数都在列表$(A_\alpha : \alpha < \omega_1)$中，实数至多有$\aleph_1$个。由康托尔定理，实数至少有$\aleph_1$个。
:::

该证明仅对有界集合 $A$ 使用该原理。对于无界集合 $A$，猜测给出了更多信息：它们谈的是 $\omega_1$ 在可数多个位置上的所有子集。这就是 $\Diamond$ 在对 $\omega_1$ 的构造中如此有用的原因。这样的构造要应对 $2^{\aleph_1}$ 种可能的障碍，却只有 $\aleph_1$ 步。借助 $\Diamond$，它在第 $\alpha$ 步处理一个猜出的障碍。下一节将用此法处理苏斯林问题。

::: example ex:gchl-implications (一个蕴含链)
我们在ZFC中已证明：
$$ \mathbf{V} = \mathbf{L} \ \Longrightarrow \ \Diamond \ \Longrightarrow \ 2^{\aleph_0} = \aleph_1 \ \Longrightarrow \ 2^{\aleph_0} < 2^{\aleph_1} . $$
第一个箭头是@thm:gchl-diamond，第二个是@prop:gchl-diamond-ch。第三个根据康托尔定理$2^{\aleph_0} = \aleph_1 < 2^{\aleph_1}$。

在 ZFC 中，若 ZFC 一致，则没有任何箭头可以反向。对第一个和第三个箭头，力迫法（forcing）给出了模型：一个含 $\Diamond$ 和一个新实数的模型，以及一个含 $2^{\aleph_0} = \aleph_2$ 和 $2^{\aleph_1} = \aleph_3$ 的模型（第 6 至第 8 章）。对第二个箭头，Jensen 找到了一个满足 CH 的模型，在其中 $\Diamond$ 为假 [@devlinjohnsbraten1974]。我们不证明这一点。
:::

@fig:gchl-implications画出链条，并得出两个推论。

::: figure fig:gchl-implications {fig=f9-gchl-implications width=0.95}
本章中由 $\mathbf{V} = \mathbf{L}$ 推出的结论。每个箭头都是 ZFC 证明的蕴含，并标出其证明出处。最弱的命题在右边。GCH 和 $\Diamond$ 都能推出 CH，而 $\Diamond$ 还能推出一个苏斯林树。
:::

::: check chk:gchl-diamond
1. 设 $(A_\alpha)$ 是一个菱形序列。改动有限多个猜测后，它还是菱形序列吗？如果在所有后继序数处都改动猜测呢？
2. 为什么 @thm:gchl-diamond 证明中的递归要带上第二分量 $C_\alpha$？
3. 一个序列在某个位置 $\alpha \ge \omega$ 至少抓住每个 $A \subseteq \omega_1$ 一次。能推出 CH 吗？
4. @thm:gchl-diamond 的证明在哪一步用到 $\alpha$ 是极限序数？
:::
