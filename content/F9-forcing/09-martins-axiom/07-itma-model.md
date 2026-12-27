---
title: 马丁公理的一个模型
---

现在我们构造一个使该公理成立而CH不成立的扩张。我们进行$\kappa$步，每一步取一个小型ccc偏序，并为它添加一个脱殊滤子。最后，每个小型ccc偏序都轮到了一次。困难在于，开始时大多数这样的偏序还不存在。

## 让每个偏序都轮到一次

在步骤$\alpha$中，我们可以看到模型$M[G_\alpha]$中的所有偏序集，而且这样的偏序集可能有$\kappa$个。每次只处理一个，就必须回头处理其余的，而每一步都会出现新的偏序集。因此，一个任务有两个坐标：它出现的步骤$\beta$，以及在该步骤列出的序号$\gamma$。

::: lemma lem:itma-bookkeeping (记账)
设$\kappa$为一个无限基数。存在一个函数$\pi: \kappa \to \kappa \times \kappa$，使得

1. 如果 $\pi(\alpha) = (\beta, \gamma)$，那么 $\beta \le \alpha$；
2. 对每一个$(\beta, \gamma) \in \kappa \times \kappa$，都存在一个$\alpha$具有$\pi(\alpha) = (\beta, \gamma)$。
:::

::: proof
由@thm:crd-hessenberg可知，存在一个从$\kappa$到$\kappa \times \kappa \times \kappa$的双射$f$。令$f(\alpha) = (\beta, \gamma, \delta)$。若$\beta \le \alpha$，则令$\pi(\alpha) = (\beta, \gamma)$；否则令$\pi(\alpha) = (0, 0)$。这就给出了规则1。对于给定的$\beta$和$\gamma$，共有$\kappa$个序数$\alpha$，使得$f(\alpha)$具有形式$(\beta, \gamma, \delta)$。其中少于$\kappa$个小于$\beta$。因此存在一个满足$\alpha \ge \beta$的序数，于是$\pi(\alpha) = (\beta, \gamma)$。
:::

规则1表明，任何任务都在出现之后才被处理。规则2表明，每个任务都会轮到一次。对于$\kappa = \omega$，@fig:itma-bookkeeping展示了这样一个函数，它给出了一条程序可以使用的规则。第9.9节研究它。

::: figure fig:itma-bookkeeping {fig=f9-itma-bookkeeping width=0.8}
$\omega \times \omega$上一个记账函数的前25轮。格子$(\beta, \gamma)$中的数字是该任务被处理的那一轮。它从不小于$\beta$。
:::

## 构造

::: theorem thm:itma-solovay-tennenbaum (索洛维和滕纳布姆)
设$M$是ZFC的可数传递模型，$\kappa$是$M$中的不可数正则基数，且$2^{<\kappa} = \kappa$在$M$中成立。那么存在一个偏序集$\mathbb{P} \in M$，它在$M$中具有ccc性质，使得对于$\mathbb{P}$上关于$M$的每个泛型滤子$G$，模型$M[G]$与$M$有相同的基数，并且
$$ \mathrm{MA} \quad \text{and} \quad 2^{\aleph_0} = \kappa \quad \text{are true in } M[G] . $$
:::

证明分为三个部分：一个计数、名字的选择，以及验证最后一个模型符合我们的要求。初次阅读时，可暂且接受计数部分为真。

::: proof
*计数。*在$M$中进行。设$\mu < \kappa$为无限基数。由于$\kappa$是正则的，从$\mu$到$\kappa$的每个函数都是有界的。又$|\alpha|^\mu \le 2^{|\alpha| \cdot \mu} \le 2^{<\kappa}$（@eq:pcar-weak-power）。所以
$$ \kappa^\mu \le \sum_{\alpha < \kappa} |\alpha|^\mu \le \kappa \cdot 2^{<\kappa} = \kappa . $$ {#eq:itma-count}

我们构造长度为$\kappa$的有限支撑迭代，每个$\dot{\mathbb{Q}}_\alpha$都取为满足$0 < \mu_\alpha < \kappa$的基数$\mu_\alpha$的check名字，其最大元为$\check{0}$。只有序关系是新的名字。于是$p(\alpha)$总是某个$\xi < \mu_\alpha$的$\check{\xi}$。所以$\mathbb{P}_\alpha$中的条件由一个$\alpha$的有限子集和有限多个小于$\kappa$的序数给出。因此对每个$\alpha \le \kappa$都有$|\mathbb{P}_\alpha| \le \kappa$。

*列表。* 假设$\mathbb{P}_\beta$已定义且具有ccc性质。考虑所有对$(\mu, \rho)$，其中$\mu$是基数，满足$0 < \mu < \kappa$，且$\rho$是关于$\mu \times \mu$的nice$\mathbb{P}_\beta$名。$\mathbb{P}_\beta$的可数子集至多有$\kappa^{\aleph_0} = \kappa$个。因此由@eq:itma-count可知，对于每个$\mu$，至多有$\kappa$个$\rho$名，且至多有$\kappa$个对。我们固定一个包含这些对的列表，允许对重复出现：
$$ (\mu_{\beta\gamma}, \rho_{\beta\gamma}) \quad \text{for } \gamma < \kappa . $$ {#eq:itma-list}

*这一步。*假设$\mathbb{P}_\alpha$已定义且具有ccc性质，$\pi(\alpha) = (\beta, \gamma)$，其中$\pi$是@lem:itma-bookkeeping中的函数。则$\beta \le \alpha$成立，所以步骤$\beta$的列表存在。令$\mu_\alpha = \mu_{\beta\gamma}$。令$\rho'$为把$\rho_{\beta\gamma}$中的每个条件$p \in \mathbb{P}_\beta$替换成$i_{\beta\alpha}(p)$后得到的$\mathbb{P}_\alpha$名。由@lem:itma-restriction的第4部分，$\rho'$在$G_\alpha$处的值等于$\rho_{\beta\gamma}$在$G_\beta$处的值。在每个扩张$M[G_\alpha]$中，下面的事情成立。

在$\mu_\alpha$上有一个关系$R$，使得$(\mu_\alpha, R, 0)$是ccc偏序集；并且如果$(\mu_\alpha, \rho', 0)$是ccc偏序集，那么$R = \rho'$。

因为如果$\rho'$不给出ccc偏序集，我们就可以取$R = \mu_\alpha \times \mu_\alpha$。在这个偏序集中所有元素都相容。由@lem:fnam-maximum可知，存在一个名字$\dot{\le}_\alpha$，使得$\mathbb{1}$迫使$R = \dot{\le}_\alpha$具有这个性质。这就完成了这一步。由@thm:itma-ccc-iteration知，所有满足$\alpha \le \kappa$的$\mathbb{P}_\alpha$都具有ccc性质。令$\mathbb{P} = \mathbb{P}_\kappa$。

*最后一个模型：基数。*设$G$是$\mathbb{P}$上关于$M$的泛型滤子。由@thm:cnch-ccc-cardinals可知，$M[G]$与$M$有相同的基数。$M[G]$中的每个实数都是$\omega$的某个nice名字的值。在$M$中这样的名字至多有$(\kappa^{\aleph_0})^{\aleph_0} = \kappa$个。因此$2^{\aleph_0} \le \kappa$在$M[G]$中成立。

*最后一个模型：公理。*设$\lambda < \kappa$是无限基数。我们证明$\mathrm{MA}(\lambda)$在$M[G]$中成立。由@lem:itma-small可知，只需考察大小为$\mu \le \lambda$的ccc偏序集。我们把它搬到集合$\mu$上，以$0$为最大元。于是设$(\mu, R, 0)$是$M[G]$中的ccc偏序集，设$(D_\xi)_{\xi < \lambda}$是$M[G]$中的稠密集族。令
$$ E = \{(\xi, x) \in \lambda \times \mu : x \in D_\xi\} . $$
用$M$中的配对函数，可以把$R$和$E$编码为小于$\kappa$的序数的子集。所以由@lem:itma-reals-last-stage可知，存在$\beta < \kappa$，使得$R, E \in M[G_\beta]$。

由@prop:fnam-nice-names可知，$R$是某个nice$\mathbb{P}_\beta$名的值。因此存在$\gamma < \kappa$，使得$\mu = \mu_{\beta\gamma}$且$R$是$\rho_{\beta\gamma}$的值。由@lem:itma-bookkeeping可知，存在$\alpha$，满足$\pi(\alpha) = (\beta, \gamma)$且$\alpha \ge \beta$。偏序集$(\mu, R, 0)$在$M[G_\alpha]$中具有ccc性质。因为在$M[G_\alpha]$中的不可数反链就是$M[G]$中的反链，并且在那里也是不可数的，因为两个模型有相同的$\omega_1$。所以在步骤$\alpha$，$\dot{\le}_\alpha$的值是$R$。模型$M[G_{\alpha + 1}]$中有一个滤子$H_\alpha$，它在$(\mu, R, 0)$上关于$M[G_\alpha]$是泛型的。所有集合$D_\xi$都在$M[G_\beta] \subseteq M[G_\alpha]$中。因此$H_\alpha$与它们每一个都相交。

因此，对每个无限的$\lambda < \kappa$，$\mathrm{MA}(\lambda)$在$M[G]$中都成立。由@prop:itma-bounds可知，对所有这些$\lambda$都有$\lambda < 2^{\aleph_0}$，于是$2^{\aleph_0} \ge \kappa$。结合$2^{\aleph_0} = \kappa$，可得$\mathrm{MA}$成立。
:::

每个任务轮到一次就够了。在轮次之后出现的稠密集不会造成妨碍。如果我们想为它们得到滤子，就取一个更晚的$\beta$；在那里同一个偏序集有新的名字和新的编号。

## Suslin假设

::: corollary cor:itma-suslin-independent (Suslin假设的独立性)
如果ZFC一致，那么ZFC加上$\mathrm{MA}$和$2^{\aleph_0} = \aleph_2$也一致。所以如果ZFC一致，ZFC就不能证明Suslin假设，也不能反驳它。
:::

::: proof
由@thm:gchl-consistency可知，ZFC+GCH一致。如第6.5节所述，我们用@thm:fnam-consistency作为基础理论ZFC+GCH。设$M$是该理论足够多公理的可数传递模型，令$\kappa = \omega_2^M$。它是正则的，并且$2^{<\kappa} = 2^{\aleph_1} = \aleph_2 = \kappa$在$M$中成立。于是@thm:itma-solovay-tennenbaum给出一个扩张，其中有$\mathrm{MA}$和$2^{\aleph_0} = \aleph_2$。在那里$\mathrm{MA}(\aleph_1)$成立，所以不存在Suslin线（@thm:itma-suslin）。因此ZFC不能反驳Suslin假设。由@cor:gchl-suslin-in-l可知，它也不能证明该假设。
:::

在同一个模型中，由第9.3节可知，每个$\aleph_1$个实数的集合都是零测集，而且是贫集，尽管那里有$\aleph_2$个实数。这从一个方向回答了第9.1节的问题。

::: pitfall
滤子$H_\alpha$在模型$M[G_\alpha]$上是泛型的。对于无原子偏序集，$M[G]$中不存在关于$M[G]$本身的泛型滤子。MA对少于$2^{\aleph_0}$个稠密集给出一个滤子，但从不针对全部稠密集。
:::

::: check chk:itma-model
1. 在证明中，为什么不能一开始就把$M$中所有小的ccc偏序集列成一张表，只处理它们？
2. 我们在最后一个模型中何时使用偏序集具有ccc性质？
3. 该定理对$\kappa = \omega_1^M$说了什么？
4. 设 GCH 在 $M$中成立。能否取到 $\kappa = \omega_\omega^M$？在某个扩张中，$\mathrm{MA}$能否与 $2^{\aleph_0} = \aleph_{\omega + 1}$同时成立？
:::
