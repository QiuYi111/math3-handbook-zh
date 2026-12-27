---
title: 许多步骤
---

两步是一步。因此三步也是一步，每个有限步数都是如此。为了得到马丁公理的模型，我们需要$\kappa$步，且$\kappa \ge \aleph_2$，问题在于极限情形该怎么办。我们在ZFC的一个可数传递模型$M$中工作。

## 有限支撑的迭代

长迭代的条件是函数。值$p(\beta)$是$p$对第$\beta$步的说明。它是一个名称，而$p$中在$\beta$之前的部分已经知道这个名称是该步偏序集中的元素。

::: definition def:itma-iteration (有限支撑的迭代迫近)
设$\delta$是$M$的序数。长度为$\delta$、具有*有限支撑*的**迭代迫近**由$M$中的两个序列$(\mathbb{P}_\alpha)_{\alpha \le \delta}$和$(\dot{\mathbb{Q}}_\beta)_{\beta < \delta}$组成。对$\alpha \le \delta$，$\mathbb{P}_\alpha$是一个迫近偏序集，其元素是定义域为$\alpha$的函数。对$\beta < \delta$，$\dot{\mathbb{Q}}_\beta$是一个$\mathbb{P}_\beta$-名称，表示一个偏序集，其中$\dot{\le}_\beta$是它的序关系的名称，$\dot{\mathbb{1}}_\beta \in \operatorname{dom}(\dot{\mathbb{Q}}_\beta)$是它的最大元素的名称。以下规则成立。

1. $\mathbb{P}_0 = \{\emptyset\}$.
2. $\beta + 1$上的函数$p$属于$\mathbb{P}_{\beta + 1}$，当且仅当$p \restriction \beta \in \mathbb{P}_\beta$、$p(\beta) \in \operatorname{dom}(\dot{\mathbb{Q}}_\beta)$和$p \restriction \beta \Vdash p(\beta) \in \dot{\mathbb{Q}}_\beta$。
3. 若$\alpha$为极限，则函数$p$在$\alpha$上属于$\mathbb{P}_\alpha$当且仅当对每个$\beta < \alpha$有$p \restriction \beta \in \mathbb{P}_\beta$，且对所有但有限多个$\beta < \alpha$有$p(\beta) = \dot{\mathbb{1}}_\beta$。
4. 对于$p, p' \in \mathbb{P}_\alpha$，我们有$p' \le p$当且仅当
$$ p' \restriction \beta \Vdash p'(\beta) \mathrel{\dot{\le}_\beta} p(\beta) \quad \text{for each } \beta < \alpha . $$ {#eq:itma-iteration-order}

$p$的支撑集是$\operatorname{supp}(p) = \{\beta : p(\beta) \ne \dot{\mathbb{1}}_\beta\}$。我们也将$\mathbb{P}_\delta$称为$\dot{\mathbb{Q}}_\beta$的**有限支撑迭代**。
:::

由归纳法可知所有支撑都是有限的。一个名字列表$\dot{\mathbb{Q}}_\beta$通过递归确定迭代过程，且$\dot{\mathbb{Q}}_\beta$可能依赖于$\mathbb{P}_\beta$。根据规则2，映射$p \mapsto (p \restriction \beta, p(\beta))$是从$\mathbb{P}_{\beta + 1}$到$\mathbb{P}_\beta * \dot{\mathbb{Q}}_\beta$的同构。

::: example ex:itma-cohen-iteration (旧偏序的新形式)
设每个$\dot{\mathbb{Q}}_\beta$为$\operatorname{Fn}(\omega, 2)$的检查名，设$\delta = \kappa$为一个基数。条件$p$是$\mathbb{P}_\kappa$的一个函数，其定义域为$p(\beta) = \check{s}_\beta$，值域为$s_\beta \in \operatorname{Fn}(\omega, 2)$，其中仅有有限多个$s_\beta$非空。若我们设定$s(\beta, n) = s_\beta(n)$，则$s$是从$\kappa \times \omega$到$2$的有限部分函数。因此，$\mathbb{P}_\kappa$与$\operatorname{Fn}(\kappa \times \omega, 2)$同构，即第六章中的偏序集。
:::

## 限制

我们关于迭代所需的一切都包含在一个引理中。对于$\beta \le \alpha$和$p \in \mathbb{P}_\beta$，设$i_{\beta\alpha}(p)$是定义在$\alpha$上的函数，它通过赋予$\beta \le \gamma < \alpha$上的值$\dot{\mathbb{1}}_\gamma$来扩展$p$。

::: lemma lem:itma-restriction (限制与扩张)
设 $\beta \le \alpha \le \delta$。

1. 设$p \in \mathbb{P}_\alpha$和$r \in \mathbb{P}_\beta$满足$r \le p \restriction \beta$。则在$\beta$上为$r$、在$\alpha$其余部分为$p$的函数是$\mathbb{P}_\alpha$中的一个条件，该条件扩展了$p$。
2. 设 $p, p' \in \mathbb{P}_\alpha$。若 $p \restriction \beta$ 和 $p' \restriction \beta$ 在 $\mathbb{P}_\beta$ 中相容，且 $\operatorname{supp}(p) \cap \operatorname{supp}(p') \subseteq \beta$，则 $p$ 和 $p'$ 相容。
3. 映射$i_{\beta\alpha}: \mathbb{P}_\beta \to \mathbb{P}_\alpha$是完全嵌入。
4. 设$G$在$\mathbb{P}_\alpha$上对$M$是脱殊的。则$G_\beta = \{p \restriction \beta : p \in G\}$在$\mathbb{P}_\beta$上对$M$是脱殊的。对$p \in \mathbb{P}_\beta$，$p \in G_\beta$当且仅当$i_{\beta\alpha}(p) \in G$。并且$M[G_\beta] \subseteq M[G]$。
:::

::: proof
*第二部分.* 设$r$是$p \restriction \beta$和$p' \restriction \beta$的公共扩张。设$q$是$\beta$上的$r$。对$\beta \le \gamma < \alpha$，若$\gamma \in \operatorname{supp}(p)$则令$q(\gamma) = p(\gamma)$，否则令$q(\gamma) = p'(\gamma)$。我们对$\gamma$归纳证明：对$\beta \le \gamma \le \alpha$，$q \restriction \gamma$是$p \restriction \gamma$和$p' \restriction \gamma$之下的条件。当$\gamma = \beta$时，这就是$r$的选取。在极限情形，由前面的步骤即可得到，因为$q$的支撑是有限的。假设对$\gamma$成立。则$q \restriction \gamma$迫使$p(\gamma)$和$p'(\gamma)$属于$\dot{\mathbb{Q}}_\gamma$。二者中必有一个是$\dot{\mathbb{1}}_\gamma$，而$q(\gamma)$是另一个。所以$q \restriction \gamma$迫使$q(\gamma)$位于两者之下，该命题对$\gamma + 1$也成立。

*第一部分.* 这就是第二部分中取$p' = i_{\beta\alpha}(r)$时的构造。

*第三部分.* 由@eq:itma-iteration-order可知，该映射保持顺序。若$q$是$i_{\beta\alpha}(p)$与$i_{\beta\alpha}(p')$的公共扩张，则$q \restriction \beta$扩张了$p$和$p'$。令$q \in \mathbb{P}_\alpha$。则$q \restriction \beta$是$q$的一个约化：若$r \le q \restriction \beta$，则第一部分的条件扩张了$q$和$i_{\beta\alpha}(r)$。

*第四部分.* 由@lem:fpos-dense-embedding的第一部分，集合$G' = \{p \in \mathbb{P}_\beta : i_{\beta\alpha}(p) \in G\}$在$\mathbb{P}_\beta$上对$M$是脱殊的。若$p \in G'$，则$p$是$i_{\beta\alpha}(p) \in G$的限制。若$q \in G$，则$q \le i_{\beta\alpha}(q \restriction \beta)$，故$q \restriction \beta \in G'$。因此$G' = G_\beta$。该集合属于$M[G]$，而@thm:fnam-extension给出$M[G_\beta] \subseteq M[G]$。
:::

所以，$\mathbb{P}_\delta$上的脱殊滤子$G$给出一列模型。
$$ M = M[G_0] \subseteq M[G_1] \subseteq \dots \subseteq M[G_\beta] \subseteq M[G_{\beta + 1}] \subseteq \dots \subseteq M[G_\delta] . $$ {#eq:itma-tower}
由@thm:itma-two-step可知$M[G_{\beta + 1}] = M[G_\beta][H_\beta]$，其中$H_\beta$在$\dot{\mathbb{Q}}_\beta$关于$M[G_\beta]$的取值上是通用的。它包含$p \in G$的取值$p(\beta)_{G_\beta}$。@fig:itma-iteration展示了塔结构。

::: figure fig:itma-iteration {fig=f9-itma-iteration width=0.95}
长度为正则基数$\kappa$的迭代的模型序列。从$M[G_\beta]$到$M[G_{\beta + 1}]$的一步添加滤子$H_\beta$。最后模型中的实数早已出现在某个较早的模型中。
:::

## 链条件

::: theorem thm:itma-ccc-iteration (有限支撑迭代的ccc)
设$\mathbb{P}_\delta$是$M$中由名字$\dot{\mathbb{Q}}_\beta$给出的有限支撑迭代。假设对每个$\beta < \delta$，$\mathbb{P}_\beta$的最大元迫使$\dot{\mathbb{Q}}_\beta$具有ccc。则对每个$\alpha \le \delta$，$\mathbb{P}_\alpha$在$M$中具有ccc。
:::

::: proof
我们对$\alpha$进行归纳，应用于$M$。偏序集$\mathbb{P}_0$只有一个元素。由于$\mathbb{P}_{\beta + 1}$与$\mathbb{P}_\beta * \dot{\mathbb{Q}}_\beta$同构，后继步骤是@thm:itma-ccc-two-step。

设$\alpha$为极限序数，设$(p_\xi)_{\xi < \omega_1}$是$\mathbb{P}_\alpha$中的一列条件。我们证明其中两个相容。各条件的支撑都是有限集。由@lem:cnch-delta-system，存在不可数集$J \subseteq \omega_1$和有限集$R$，使得
$$ \operatorname{supp}(p_\xi) \cap \operatorname{supp}(p_\eta) = R \quad \text{for all } \xi \ne \eta \text{ in } J . $$
因为$R$有限而$\alpha$是极限，存在$\beta < \alpha$使$R \subseteq \beta$。由归纳假设，$\mathbb{P}_\beta$具有ccc。于是$J$中有$\xi \ne \eta$，使得$p_\xi \restriction \beta$和$p_\eta \restriction \beta$相等或相容。由@lem:itma-restriction的第二部分，条件$p_\xi$和$p_\eta$相容。
:::

@fig:itma-support展示极限步。对每个极限，不论其共尾性如何，证明都相同。

::: figure fig:itma-support {fig=f9-itma-support width=0.95}
迭代的四个条件，每行一个，以及它们的有限支撑。这些支撑构成Δ系统。根在$\beta$之下；超过$\beta$之后，任意两个支撑不再相交。因此，只要两个条件在$\beta$之下的部分相容，这两个条件就相容。
:::

## 一个实数出现得较早

在极限步，新的集合可能出现。模型$M[G_\omega]$一般比模型$M[G_n]$的并集大。事实上，$\omega$个非平凡步的有限支撑迭代总会添加一个新的科恩实数（@exr:itma-limit-cohen）。如果迭代的长度具有较大的共尾性，这并不影响最后一步。

::: lemma lem:itma-reals-last-stage (小集合出现在早期。)
设$\kappa$是$M$中的不可数正则基数。设$\mathbb{P}_\kappa$是长度为$\kappa$的有限支撑迭代，它在$M$中具有ccc，设$G$在$\mathbb{P}_\kappa$上对$M$是脱殊的。设$\mu < \kappa$是序数，设$X \in M[G]$是$\mu$的子集。则对某个$\alpha < \kappa$，$X \in M[G_\alpha]$。
:::

::: proof
由@prop:fnam-nice-names，$X$是某个美好（nice）名字的值。它由$M$中的一列反链$(C_\xi)_{\xi < \mu}$给出，且
$$ X = \{\xi < \mu : G \cap C_\xi \ne \emptyset\} . $$ {#eq:itma-nice-value}
在$M$中进行。每个$C_\xi$都是可数的，其中的每个条件都有有限支撑。所以，所有这些支撑的并集$S$至多有$\max(|\mu|, \aleph_0) < \kappa$个元素（@thm:crd-union-bound）。因为$\kappa$是正则的，集合$S \subseteq \kappa$有上界$\alpha < \kappa$（@lem:cof-bounded）。

设$p \in C_\xi$。$p$的支撑在$\alpha$中，所以$p = i_{\alpha\kappa}(p \restriction \alpha)$。由@lem:itma-restriction的第四部分，$p \in G$当且仅当$p \restriction \alpha \in G_\alpha$。所以$X$由所有这样的$\xi < \mu$组成：对某个$p \in C_\xi$，有$p \restriction \alpha \in G_\alpha$。这个集合属于$M[G_\alpha]$。
:::

当$\mu = \omega$时，这说明最后模型中的每个实数都在某个较早的模型中。下一节对小基数$\kappa$的偏序的编码使用这个引理。对大集合，这一结论一般不成立，例如对$G$本身就不成立。

::: check chk:itma-iteration
1. 在@ex:itma-cohen-iteration中，$p$是部分函数$\{((0, 3), 1), ((5, 0), 0), ((5, 2), 1)\}$的条件。$\operatorname{supp}(p)$和$p \restriction 5$是什么？
2. 兰兰证明@thm:itma-ccc-iteration时，为何要用到$\alpha$是极限这一事实？
3. 为什么关于小集合的引理在长度$\omega$时不成立？看证明中用到$\kappa$是正则且不可数的不可数正则性的地方。
4. 设$p \in \mathbb{P}_\alpha$且$\operatorname{supp}(p) \subseteq \beta$。为什么$p = i_{\beta\alpha}(p \restriction \beta)$成立？
:::
