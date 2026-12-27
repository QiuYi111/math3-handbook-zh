---
title: 两步
---

我们现在想要构造马丁公理的一个模型。计划是逐步添加滤子。在每一步中，偏序集位于我们已达到的扩展之中，而最初的模型可能不包含它。我们证明，这样的两步可以合并为一个属于最初模型的偏序集的步骤。

始终，$M$是ZFC的一个可数传递模型，且$\mathbb{P} \in M$是一个forcing偏序集。

## 另一个不属于M的偏序集

一个产品$\mathbb{P} \times \mathbb{Q}$需要$M$中的两个偏序集（@thm:pcar-product）。这里是一个在$M$中不存在的第二个偏序集。

::: example ex:itma-second-poset (第一步选择第二个偏序集)
对于每一个$n \in \omega$，令$C_n$是一个具有$n + 3$个元素的小偏序集：一个元素$a_n$，其下方有$n + 2$个两两不相容的元素。将所有$C_n$并排放置，并在它们上方添加一个最大的元素$\mathbb{1}$。

设$\mathbb{P} = \operatorname{Fn}(\omega, 2)$，设$G$在$\mathbb{P}$上关于$M$是通用的，且设$c = \bigcup G$为新的实数。在$M[G]$中，$\mathbb{Q}$由$\mathbb{1}$以及具有$c(n) = 1$的成分$C_n$组成。

$M$中的任何一个偏序集都不与$\mathbb{Q}$同构。假设$S \in M$与$\mathbb{Q}$同构，则$c(n) = 1$当且仅当$S$中的某个元素恰好有$n + 2$个严格在它之下的元素。（$\mathbb{1}$有无穷多个。）因此$M$可以由$S$计算出$c$。但$c \notin M$（@lem:cnch-rows）。

yet $M$ 为 $\mathbb{Q}$ 指定了一个名称，即
$$ \dot{\mathbb{Q}} = \{(\check{\mathbb{1}}, \emptyset)\} \cup \{(\check{x}, p) : p \in \mathbb{P} \text{ and there is an } n \in \operatorname{dom}(p) \text{ with } p(n) = 1 \text{ and } x \in C_n\} . $$ {#eq:itma-second-name}
设 $p = \{(0, 1), (2, 0)\}$。则 $p$知道 $a_0$在第二个偏序集中，而 $a_2$不在其中。它无法决定 $a_1$的问题。更强的条件 $p \cup \{(1, 1)\}$知道 $a_1$在其中。
:::

两个步骤的条件是一对$(p, \dot{q})$，其中$p$知道$\dot{q}$命名的是第二个偏序集中的一个元素。

## 二步偏序集

设$\dot{\mathbb{Q}}$、$\dot{\le}$和$\dot{\mathbb{1}}$是$M^{\mathbb{P}}$中的名称，使得$\mathbb{1}$蕴含$(\dot{\mathbb{Q}}, \dot{\le}, \dot{\mathbb{1}})$是一个forcing poset。我们简称为$\dot{\mathbb{Q}}$是“一个poset的名称”。我们假设$\dot{\mathbb{1}} \in \operatorname{dom}(\dot{\mathbb{Q}})$。这无损：我们可以将对$(\dot{\mathbb{1}}, \mathbb{1})$的配对添加到名称$\dot{\mathbb{Q}}$中，而其值不变。

::: definition def:itma-two-step (两步迭代)
**两步迭代** $\mathbb{P} * \dot{\mathbb{Q}}$ 是由所有满足以下条件的对 $(p, \dot{q})$ 组成的集合：
$$ p \in \mathbb{P}, \qquad \dot{q} \in \operatorname{dom}(\dot{\mathbb{Q}}), \qquad p \Vdash \dot{q} \in \dot{\mathbb{Q}} . $$ {#eq:itma-pairs}
顺序是：$(p', \dot{q}') \le (p, \dot{q})$如果$p' \le p$且$p' \Vdash \dot{q}' \mathrel{\dot{\le}} \dot{q}$。最大元素是$(\mathbb{1}, \dot{\mathbb{1}})$。
:::

名字$\dot{q}$来自集合$\operatorname{dom}(\dot{\mathbb{Q}})$。所有$\dot{\mathbb{Q}}$中元素的名称合起来将构成一个正则类。关系$\Vdash$在$M$（@thm:fnam-definability）中是可定义的，因此新的偏序集是$M$的一个元素。关系$\le$是传递的：如果$p'' \le p' \le p$，那么$p''$会迫使$p'$所迫使的一切成立。

在@fig:itma-two-step中，条件是位于$p$列上方的一个点。

::: figure fig:itma-two-step {fig=f9-itma-two-step width=0.95}
第一个偏序集的三个条件，以及在每个条件之上的第二个偏序集的元素$a_0, a_1, a_2$。填满的点表示条件$(p, \check{a}_n)$。开放圆圈表示未解决的问题，十字表示永远不会存在的元素。
:::

名字集合大到如下程度。

::: lemma lem:itma-names (够了，名字。)
若$p \Vdash \rho \in \dot{\mathbb{Q}}$对名字$\rho \in M^{\mathbb{P}}$成立，则存在一个$p' \le p$和一个$\dot{q} \in \operatorname{dom}(\dot{\mathbb{Q}})$满足$p' \Vdash \rho = \dot{q}$。
:::

::: proof
设 $G$ 一般地与 $p \in G$ 相关。则有 $\rho_G \in \dot{\mathbb{Q}}_G$，因此对于某个属于名称 $\dot{\mathbb{Q}}$ 的定义域中的 $\dot{q}$，有 $\rho_G = \dot{q}_G$。由 @thm:fnam-truth 可知，$G$ 中的某个条件迫使 $\rho = \dot{q}$。它与 $p$ 的一个公共扩展 $p' \in G$ 满足要求。
:::

## 两个滤波器就是一个滤波器

设$G$在$\mathbb{P}$上关于$M$是泛型的，且设$H$在$\dot{\mathbb{Q}}_G$上关于$M[G]$是泛型的。我们记
$$ G * H = \{(p, \dot{q}) \in \mathbb{P} * \dot{\mathbb{Q}} : p \in G \text{ and } \dot{q}_G \in H\} . $$ {#eq:itma-star}

::: theorem thm:itma-two-step (两步合一)
1. 如果$G$在$\mathbb{P}$上关于$M$是泛型的，且$H$在$\dot{\mathbb{Q}}_G$上关于$M[G]$是泛型的，那么$G * H$在$\mathbb{P} * \dot{\mathbb{Q}}$上关于$M$是泛型的。
2. 每个关于$\mathbb{P} * \dot{\mathbb{Q}}$在$M$上的泛型滤子$K$都具有这种形式。这里$G = \{p : (p, \dot{\mathbb{1}}) \in K\}$，而$H$是所有满足$(p, \dot{q}) \in K$的$\dot{q}_G$的集合，其中$p$取遍所有可能的元素。
3. 两种情况下都有$M[K] = M[G][H]$对于$K = G * H$。
:::

::: proof
*第一部分.* 集合$K = G * H$包含最大的条件。它包含$K$中每个元素$(p, \dot{q})$上方的所有条件$(p_0, \dot{q}_0)$：我们有$p_0 \in G$，且$p \in G$迫使$\dot{q} \mathrel{\dot{\le}} \dot{q}_0$，因此$\dot{q}_0$的值在$\dot{q}$的值之上，且属于$H$。现在设$(p, \dot{q})$和$(p', \dot{q}')$属于$K$。存在一个位于这两个值下方的$h \in H$，且对某个$\rho \in \operatorname{dom}(\dot{\mathbb{Q}})$有$h = \rho_G$。由@thm:fnam-truth知，存在一个位于$p$和$p'$下方的$r \in G$，它迫使$\rho \in \dot{\mathbb{Q}}$、$\rho \mathrel{\dot{\le}} \dot{q}$和$\rho \mathrel{\dot{\le}} \dot{q}'$成立。因此$(r, \rho) \in K$是一个公共扩张。所以$K$是一个滤子。

设$D \in M$在$\mathbb{P} * \dot{\mathbb{Q}}$中是稠密的。在$M[G]$中令
$$ D' = \{\dot{q}_G : (p, \dot{q}) \in D \text{ for some } p \in G\} . $$
我们断言$D'$在$\dot{\mathbb{Q}}_G$中是稠密的。设$h$是$\dot{\mathbb{Q}}_G$中的一个元素。把$h = \rho_G$写成$\rho \in \operatorname{dom}(\dot{\mathbb{Q}})$的形式，并取$p_0 \in G$满足$p_0 \Vdash \rho \in \dot{\mathbb{Q}}$。令$E$为所有满足如下条件的$p$的集合：存在某个$(p, \dot{q}) \in D$扩张$(p_0, \rho)$。对每个$p_1 \le p_0$，配对$(p_1, \rho)$是一个条件，且它在$D$中有扩张。因此$E$在$p_0$下方稠密，且$E \in M$。由@prop:fpos-dense-below知存在一个$p \in G \cap E$。这给出一个$\dot{q}$，满足$(p, \dot{q}) \in D$和$\dot{q}_G \le h$。所以$D'$是稠密的，且$H$与之相交。也就是说，对某个$(p, \dot{q}) \in D$有$\dot{q}_G \in H$，且满足$p \in G$。因此$K$与$D$相交。

*第二部分，滤子$G$.* 映射$i(p) = (p, \dot{\mathbb{1}})$是一个完备嵌入（@def:fpos-embedding）。它保持序。如果$(r, \dot{q})$是$i(p)$和$i(p')$的公共扩张，那么$r$是$p$和$p'$的公共扩张。并且$p$是$(p, \dot{q})$的一个约化：对$r \le p$，条件$(r, \dot{q})$扩张了$i(r)$和$(p, \dot{q})$。因此由@lem:fpos-dense-embedding的第一部分知，$G = i^{-1}[K]$在$\mathbb{P}$上关于$M$是泛型的。若$(p, \dot{q}) \in K$，则$p \in G$，因为$(p, \dot{\mathbb{1}})$在$(p, \dot{q})$之上。所以$\dot{q}_G \in \dot{\mathbb{Q}}_G$。

*滤子$H$.* 我们首先证明：

>（∗）如果$(p, \dot{q}) \in K$，$(p', \dot{q}') \in \mathbb{P} * \dot{\mathbb{Q}}$，$p' \in G$且$\dot{q}_G \le \dot{q}'_G$，那么$(p', \dot{q}') \in K$。

某个$r \in G$满足$r \le p'$，迫使$\dot{q} \mathrel{\dot{\le}} \dot{q}'$。滤子$K$包含$(r, \dot{\mathbb{1}})$，因此它包含$(p, \dot{q})$和$(r, \dot{\mathbb{1}})$的一个公共扩张$(s, \sigma)$。于是$s$迫使$\sigma \mathrel{\dot{\le}} \dot{q} \mathrel{\dot{\le}} \dot{q}'$。所以$(s, \sigma) \le (p', \dot{q}')$，且$(p', \dot{q}') \in K$。

由（∗）知，集合$H$若包含某个元素，就包含$\dot{\mathbb{Q}}_G$中所有更大的元素。$K$中两个元素有公共扩张$(s, \sigma) \in K$，且$s \in G$。因此$\sigma_G \in H$位于这两个值之下。所以$H$是一个滤子。现在设$D \in M[G]$在$\dot{\mathbb{Q}}_G$中是稠密的。令$\delta$是$D$的名称，并令$p_0 \in G$迫使$\delta$是$\dot{\mathbb{Q}}$的稠密子集。令$E \in M$为所有满足$p \Vdash \dot{q} \in \delta$的条件$(p, \dot{q})$的集合。它在$(p_0, \dot{\mathbb{1}})$下方稠密。因为设$(p, \dot{q}) \le (p_0, \dot{\mathbb{1}})$。那么$p$迫使$\delta$有一个位于$\dot{q}$下方的元素。由@lem:fnam-maximum知存在它的一个名称，由@lem:itma-names知存在一个$p' \le p$，它迫使它等于某个$\dot{q}' \in \operatorname{dom}(\dot{\mathbb{Q}})$。所以$(p', \dot{q}') \in E$扩张$(p, \dot{q})$。由于$(p_0, \dot{\mathbb{1}}) \in K$，存在一个$(p, \dot{q}) \in K \cap E$。由于$p \in G$，我们有$\dot{q}_G \in D \cap H$。

$K$的形式。由$G$和$H$的定义可知$K \subseteq G * H$。反之，设$(p', \dot{q}') \in G * H$，则$\dot{q}'_G = \dot{q}_G$对某个$(p, \dot{q}) \in K$成立，且（∗）给出$(p', \dot{q}') \in K$。

*第三部分.* 集合$K = G * H$可由$G$、$H$和$M$的集合计算出来。因此$K \in M[G][H]$，且由@thm:fnam-extension的第4部分得$M[K] \subseteq M[G][H]$。滤子$G$和$H$可按第2部分的方法由$K$计算出来。因此$M[G] \subseteq M[K]$和$H \in M[K]$。把$M[G]$换成$M$的同一个定理给出$M[G][H] \subseteq M[K]$。
:::

若$\mathbb{Q} \in M$，则$\mathbb{P} * \check{\mathbb{Q}}$与乘积$\mathbb{P} \times \mathbb{Q}$给出相同的扩张（@exr:itma-check-product）。

## 链条件

两个ccc偏序集的乘积不一定具有ccc。在两步迭代中，我们要求第二个偏序集在$M[G]$中具有ccc，而不是在$M$中，这很有帮助。

::: theorem thm:itma-ccc-two-step (两步的ccc)
设$\mathbb{P}$在$M$中具有ccc，且设$\mathbb{1}$迫使$\dot{\mathbb{Q}}$具有ccc。那么$\mathbb{P} * \dot{\mathbb{Q}}$在$M$中具有ccc。
:::

::: proof
假设$(p_\alpha, \dot{q}_\alpha)$，其中$\alpha < \omega_1^M$，是$M$中两两不相容的条件组成的一族。我们在$M$中应用@lem:itma-often，得到一个$\beta$，使得每个$q \le p_\beta$都与不可数多个$\alpha$下的$p_\alpha$相容。所以对每个$\gamma < \omega_1^M$，扩张某个满足$\alpha \ge \gamma$的$p_\alpha$的那些条件在$p_\beta$下方稠密。

设$G$在$\mathbb{P}$上关于$M$是泛型的，且$p_\beta \in G$，并设$K = \{\alpha < \omega_1^M : p_\alpha \in G\}$。那么$K \in M[G]$在$\omega_1^M$中无界。由于$\mathbb{P}$具有ccc，这个序数在$M[G]$中仍是第一个不可数基数（@thm:cnch-ccc-cardinals）。所以$K$在$M[G]$中是不可数的。偏序集$\dot{\mathbb{Q}}_G$在$M[G]$中具有ccc。因此存在$K$中的$\alpha \ne \alpha'$，使得$\dot{q}_\alpha$和$\dot{q}_{\alpha'}$的值相等或相容。两种情况下，都有某个值$\sigma_G$，满足$\sigma \in \operatorname{dom}(\dot{\mathbb{Q}})$，且位于这两者之下。某个满足$r \in G$、位于$p_\alpha$和$p_{\alpha'}$下方的条件迫使这一点成立。于是$(r, \sigma)$是$(p_\alpha, \dot{q}_\alpha)$和$(p_{\alpha'}, \dot{q}_{\alpha'})$的公共扩张。矛盾。
:::

::: pitfall
在该定理中，仅要求$\mathbb{Q} \in M$在$M$中具有ccc是不够的。如果$T$是$M$的正规Suslin树，那么$\mathbb{P}_T$在$M$中具有ccc，而$\mathbb{P}_T * \check{\mathbb{P}}_T$不具有（@prop:pcar-suslin-square）。第一步添加了一个不可数分支，然后在扩张中$\mathbb{P}_T$有一个不可数反链。
:::

::: check chk:itma-two-step
1. 在@ex:itma-second-poset中令$p = \{(0, 1), (2, 0)\}$。下列哪一组$(p, \check{a}_0)$、$(p, \check{a}_1)$和$(p, \check{a}_2)$是条件？
2. 那个例子中的条件$(\{(0, 1)\}, \check{a}_0)$和$(\{(1, 1)\}, \check{a}_1)$是否相容？
3. 证明@thm:itma-ccc-two-step时，哪些地方用到了$\mathbb{P}$具有ccc？有两处。
4. 为何$\dot{q}$必须在$\dot{\mathbb{Q}}$的定义域内？
:::
