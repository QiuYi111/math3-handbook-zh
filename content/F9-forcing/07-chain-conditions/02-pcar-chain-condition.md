---
title: θ-链条件
---

第 6 章使用了反链可数的偏序集。现在我们把“可数”换成“大小小于 $\theta$”。

::: definition def:pcar-cc (θ-链条件)
设$\theta$为无穷基数。若$\mathbb{P}$中的每个反链大小都小于$\theta$，则称力迫偏序集$\mathbb{P}$满足**θ链条件**，或称它具有$\theta$-cc。
:::

@def:cnch-ccc的 ccc 就是$\omega_1$-cc。若$\theta \le \theta'$，则$\theta$-cc 蕴含$\theta'$-cc。我们说偏序集$\mathbb{P} \in M$*在$M$中*具有$\theta$-cc，是指$\theta$是$M$中的无穷基数，且该定义在$M$中成立：$\mathbb{P}$的每个反链$A \in M$都满足$|A| < \theta$在$M$中。这个名称源自布尔代数：在那里，反链可以变成一条良序链。

情形$\theta = \omega$是允许的。它表示所有反链都是有限的。@exr:pcar-finite表明这样的偏序集对力迫没有用。

::: proposition prop:pcar-small (小偏序集)
若$|\mathbb{P}| < \theta$，则$\mathbb{P}$具有$\theta$-cc。所以无穷偏序集$\mathbb{P}$具有$|\mathbb{P}|^+$-cc。
:::

::: proof
反链是$\mathbb{P}$的一个子集。
:::

## 近似值

下一个引理包含@lem:cnch-approximation，即情形$\theta = \omega_1$。

::: lemma lem:pcar-approximation (小集合的逼近)
设$\theta$是$M$中的无穷基数，$\mathbb{P} \in M$在$M$中具有$\theta$-cc，$G$是在$\mathbb{P}$上关于$M$的泛型。设$A, B \in M$，$f \in M[G]$是从$A$到$B$的函数。那么存在函数$F \in M$，定义域为$A$，使得对每个$a \in A$，都有$f(a) \in F(a) \subseteq B$，且$|F(a)| < \theta$在$M$中。
:::

::: proof
设$\dot{f}$是$f$的名称。由@thm:fnam-truth可知，某个$p \in G$迫使$\dot{f}$是从$\check{A}$到$\check{B}$的函数。对$a \in A$，设
$$ F(a) = \{b \in B : \text{there is a } q \le p \text{ with } q \Vdash \dot{f}(\check{a}) = \check{b}\} . $$
由@thm:fnam-definability可知，函数$F$在$M$中。设$b = f(a)$。某个$r \in G$迫使$\dot{f}(\check{a}) = \check{b}$，而$p$和$r$有共同的扩张$q \in G$。所以$b \in F(a)$。

我们在$M$中计数$F(a)$。对每个$b \in F(a)$，选一个条件$q_b \le p$，使$q_b \Vdash \dot{f}(\check{a}) = \check{b}$。若$b \ne b'$，则由@lem:fnam-decide得$q_b \perp q_{b'}$。所以$\{q_b : b \in F(a)\}$是反链，$b \mapsto q_b$是一一对应的。因此$|F(a)| < \theta$在$M$中。
:::

## 共尾性与基数

$M$中的正则基数$\mu$若在$M[G]$中没有从更小序数到$\mu$的共尾函数，则它保持正则。我们对所有$\mu \ge \theta$证明这一点，其余情形由此推出。

::: theorem thm:pcar-cc (θ链条件从 θ 起保留基数)
设$\theta$是$M$中的无穷正则基数，$\mathbb{P} \in M$在$M$中具有$\theta$-cc，$G$是在$\mathbb{P}$上关于$M$的泛型。

1. 若$\lambda \in M$是极限序数且$\operatorname{cf}^M(\lambda) \ge \theta$，则$\operatorname{cf}^{M[G]}(\lambda) = \operatorname{cf}^M(\lambda)$。
2. $M$的每个正则基数$\kappa \ge \theta$都是$M[G]$的正则基数。
3. 一个序数$\kappa \ge \theta$是$M[G]$的基数，当且仅当它是$M$的基数。
:::

::: proof
*正则基数。* 设$\mu \ge \theta$是$M$中的正则基数，设$\alpha < \mu$，$f \in M[G]$是从$\alpha$到$\mu$的函数。我们断言$f$在$\mu$中有界。取@lem:pcar-approximation中的$F$，并设
$$ U = \bigcup_{\xi < \alpha} F(\xi) \in M . $$
在$M$中，每个集合$F(\xi)$的大小都小于$\theta \le \mu$，因此$\sup F(\xi) < \mu$，因为$\mu$是正则的（@lem:cof-bounded）。映射$\xi \mapsto \sup F(\xi)$在$M$中，它从$\alpha$到$\mu$。由$\mu$的正则性，它也有界。所以$U$在$\mu$中有界。$f$的所有值都在$U$中。

*第一部分。* 设$\mu = \operatorname{cf}^M(\lambda)$。它是$M$的正则基数，且$\mu \ge \theta$。设$c: \mu \to \lambda$在$M$中递增且共尾，则$\operatorname{cf}^{M[G]}(\lambda) \le \mu$。假设某个$h \in M[G]$是从序数$\beta < \mu$到$\lambda$的共尾函数。对每个$\xi < \beta$，令$f(\xi)$为满足$c(\zeta) \ge h(\xi)$的最小$\zeta < \mu$。那么$f: \beta \to \mu$在$M[G]$中，由上述断言，它有界$\zeta^* < \mu$。所以对所有$\xi$，都有$h(\xi) \le c(\zeta^*) < \lambda$。这与$h$的选取矛盾。

*第二部分。* 设$\kappa \ge \theta$在$M$中正则。由第一部分可知，$\operatorname{cf}^{M[G]}(\kappa) = \kappa$。等于自身共尾性的无穷序数是正则基数。

*第三部分。* 如第 7.1 节所述，$M$的基数也是$M[G]$的基数。设$\kappa \ge \theta$是$M$的基数。若它在$M$中正则，就用第二部分。若它在$M$中奇异，则它是极限基数，且$\kappa > \theta$。所以$\kappa$是$M$中满足$\theta \le \nu < \kappa$的基数$\nu^+$的上确界。由@thm:cof-successor-regular可知，它们在$M$中正则，所以它们是$M[G]$的基数。基数的上确界也是基数。
:::

当$\theta = \omega_1$时，这就是@thm:cnch-ccc-cardinals。此时$\operatorname{cf}^M(\lambda) = \omega$是仅剩的另一种情形，不会带来麻烦。一般地，该定理对低于$\theta$的共尾性没有说明。

::: pitfall
$\theta$-cc 不保护低于$\theta$的基数。$\operatorname{Fn}(\omega, \omega_1)$的大小为$\aleph_1$，所以它具有$\omega_2$-cc，并使$\omega_1$可数。该定理也没有说明在$\theta$以下会*发生*什么：每个 ccc 偏序集也具有$\omega_2$-cc。
:::

::: example ex:pcar-collapse-omega-one (ω₁ 的坍缩)
设$\mathbb{P} = \operatorname{Fn}(\omega, \omega_1)^M$。在$M$中，条件都是$\omega \times \omega_1$的有限子集，所以$|\mathbb{P}| = \aleph_1$，且$\mathbb{P}$具有$\omega_2$-cc。由@thm:pcar-cc可知，$M$中从$\omega_2^M$起的所有基数都是$M[G]$的基数。由第 7.1 节可知，序数$\omega_1^M$在$M[G]$中可数。严格介于$\omega_1^M$和$\omega_2^M$之间的序数都不是$M$的基数。所以$\omega_2^M$是$M[G]$的第一个不可数基数，一切整体移动了一位：

| $M[G]$的基数 | $\omega$ | $\omega_1$ | $\omega_2$ | $\omega_3$ | $\omega_\omega$ | $\omega_{\omega + 1}$ |
| --- | --- | --- | --- | --- | --- | --- |
| $M$中的同一序数 | $\omega$ | $\omega_2^M$ | $\omega_3^M$ | $\omega_4^M$ | $\omega_\omega^M$ | $\omega_{\omega + 1}^M$ |

$M[G]$的前四个无穷基数是$\omega$、$\omega_2^M$、$\omega_3^M$和$\omega_4^M$。到$\omega_\omega$时，这种位移已看不出来，因为$1 + \omega = \omega$。
:::

## 计数子集

在第六章中，我们通过计算好名字（@def:fnam-nice-name）来求出$2^{\aleph_0}$的值。同样的计数方法适用于每一个无限基数。

::: proposition prop:pcar-power-bound (幂的上界)
设$\kappa$是$M$中的无穷基数，$\mathbb{P} \in M$是无穷的，$\mathbb{P}$在$M$中具有$\kappa^+$-cc。设$\nu = |\mathbb{P}|^\kappa$，在$M$中计算。那么$2^\kappa \le |\nu|$在$M[G]$中成立。
:::

::: proof
我们在$M$中工作。反链至多有$\kappa$个元素。所以每个非空反链都是$\kappa$到$\mathbb{P}$的某个函数的值域，反链总数至多为$\nu$。由@eq:fnam-nice-name可知，$\kappa$的子集的好名称由一个从$\kappa$到反链集合的函数给出。这样的名称至多有$\nu^\kappa = |\mathbb{P}|^{\kappa \cdot \kappa} = \nu$个。设$(\sigma_\xi)_{\xi < \nu}$是所有这些名称在$M$中的列表。

在$M[G]$中，映射$\xi \mapsto (\sigma_\xi)_G$定义在$\nu$上。由@prop:fnam-nice-names，$\kappa$的每个子集都是$M[G]$中的一个值。因此，在$M[G]$中有$|\mathcal{P}(\kappa)| \le |\nu|$。
:::

事实上，$\nu$仍然是$M[G]$中的一个基数。我们有$\nu \ge 2^\kappa > \kappa$，并且@thm:pcar-cc使基数从$\kappa^+$起受到保护。但$\kappa$本身没有受到保护。如果它在$M[G]$中不再是基数，那么$2^\kappa$表示$\mathcal{P}(\kappa)$的大小。

::: check chk:pcar-chain-condition
1. 设$|\mathbb{P}| = \aleph_5$在$M$中成立。$M$中的哪些基数一定是$M[G]$中的基数？
2. @thm:pcar-cc的证明在哪里用到了$\theta$在$M$中是正则的这一条件？
3. 如果$G$是$\operatorname{Fn}(\omega, \omega_2)^M$上的脱殊滤子，那么$M[G]$的前三个无穷基数是什么？
4. 设$\mathbb{P} \in M$在$M$中可数且无穷，并设$M$满足GCH。求$2^{\aleph_3}$在$M[G]$中的值。
:::
