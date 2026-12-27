---
title: 真力迫
---

具有ccc性质的偏序集会保留$\omega_1$，具有$\sigma$-闭性质的偏序集也是如此。两个证明看起来不同：一个计数反链，另一个考虑下界。舍埃尔发现了一个包含两者性质的特征，它解释了为何$\omega_1$能够幸存。该特征通过可数初等子模型来观察偏序集。

本节在ZFC中工作；当我们取$M$上的泛型滤子时，我们按$M$中的定义来理解。回忆@sec:absm-axioms，$H(\theta)$是所有遗传大小小于$\theta$的集合组成的集合。对可数的$X \preccurlyeq H(\theta)$，我们使用@prop:absm-submodels：$\omega \subseteq X$，$X$中的可数元素是$X$的子集，且$\delta_X = X \cap \omega_1$是可数极限序数。凡能在$H(\theta)$中由$X$的元素定义的集合都属于$X$。

## 主条件

设$\mathbb{P} \in X$。一个$M$上关于$G$的泛型滤子会与每个稠密集$D \in X$相交。但它是否会在$X$内部与$D$相交？如果是，那么$X$中的问题在$X$中就有答案。

::: definition def:pcar-proper (真力迫)
设$\mathbb{P}$是力迫偏序集，设$\theta$是满足$\mathcal{P}(\mathbb{P}) \in H(\theta)$的正则不可数基数，并设$X \preccurlyeq H(\theta)$可数且满足$\mathbb{P} \in X$。

1. 条件$q \in \mathbb{P}$称为$X$的*主条件*：若对$\mathbb{P}$的每个稠密集$D \in X$以及每个$r \le q$，都存在一个与$r$相容的$d \in D \cap X$。我们说$D \cap X$在$q$以下是*预稠密的*。
2. 若对所有这样的$\theta$和$X$，每个$p \in \mathbb{P} \cap X$都有一个扩张$q \le p$是$X$的主条件，则称$\mathbb{P}$是*真的*。用这样的偏序集进行力迫称为**真力迫**。
:::

条件$q$不必在$X$中。设$q$是$X$的主条件，设$D \in X$是稠密的，并设$G$是$q \in G$的泛型滤子。位于$D \cap X$某个元素之下的条件集合在$q$以下是稠密的。所以$G$与它相交；又因为$G$是向上闭的，所以$G$与$D \cap X$相交。@fig:pcar-master说明了这一点。

::: figure fig:pcar-master {fig=f9-pcar-master width=0.9}
一个可数子模型$X$和一个偏序集$\mathbb{P} \in X$。这些带状区域是稠密集$D_0, D_1, D_2 \in X$，其中的点是$D_n \cap X$的元素。主条件$q$在$p \in X$之下，且在$X$之外。$q$的每个扩张$r$都与每条带状区域中的一个点相容。
:::

::: lemma lem:pcar-theta (θ 的选择)
设$\theta_0$是满足$\mathcal{P}(\mathbb{P}) \in H(\theta_0)$的最小正则不可数基数。如果@def:pcar-proper第2部分中的条件对$\theta_0$及所有$X \preccurlyeq H(\theta_0)$成立，那么$\mathbb{P}$是真的。
:::

::: proof
设$\theta > \theta_0$，并设$X \preccurlyeq H(\theta)$可数且满足$\mathbb{P} \in X$。基数$\theta_0$可在$H(\theta)$中由$\mathbb{P}$定义，因为$H(\theta)$包含$\theta$以下序数之间的所有函数。所以$H(\theta_0)$是$H(\theta)$的一个子集，它在那里以参数$\mathbb{P}$定义。令$X_0 = X \cap H(\theta_0)$。我们用@thm:lsk-tarski-vaught证明$X_0 \preccurlyeq H(\theta_0)$。如果$\exists x\, \varphi(x, \bar{a})$在$H(\theta_0)$中成立，其中$\bar{a}$在$X_0$中，那么$H(\theta)$满足“存在一个$x \in H(\theta_0)$，使得$\varphi(x, \bar{a})$在$H(\theta_0)$中成立”。由于$X \preccurlyeq H(\theta)$，这样的$x$在$X$中，从而在$X_0$中。

$\mathbb{P}$的每个子集都在$H(\theta_0)$中。所以$X$与$X_0$包含$\mathbb{P}$的相同稠密集和相同条件。因此它们具有相同的主条件。
:::

定义涉及所有$\theta$。所以关于真偏序集的证明可以取一个$\theta$，使$H(\theta)$包含它所需的全部集合。这个引理则在另一方向上有所帮助：要证明一个偏序集是真的，只需考察$\theta_0$。

## 定理

::: theorem thm:pcar-proper (真偏序集)
1. 每个具有ccc的偏序集都是真的，每个$\sigma$-闭的偏序集也是真的。
2. 设$\mathbb{P} \in M$在$M$中是真的，设$G$是$\mathbb{P}$上关于$M$的泛型滤子，设$A \in M$，并设$f \in M[G]$是从$\omega$到$A$的函数。则存在一个在$M$中可数的集合$Y \in M$，它包含$f$的所有值。特别地，$\omega_1^{M[G]} = \omega_1^M$。
3. 设$\mathbb{P} \in M$在$M$中是真的，设$G$是$\mathbb{P}$上关于$M$的泛型滤子，并设$S \in M$是$M$中$\omega_1$的一个驻集。则$S$在$M[G]$中是$\omega_1$的驻集。
:::

::: proof
在第2和第3部分中，可数$X$的主条件迫使$G$与$X$内部所需的稠密集都相交。

*第一部分，ccc。* 设$X \preccurlyeq H(\theta)$如定义所示，且$D \in X$是稠密的。由@lem:fpos-maximal-antichain可知，存在$\mathbb{P}$的一个极大反链$A \subseteq D$。集合$A$属于$H(\theta)$，且“$A \subseteq D$是$\mathbb{P}$的一个极大反链”在$H(\theta)$中含义相同。由于$X \preccurlyeq H(\theta)$，存在这样的$A$属于$X$。它是可数的，因此$A \subseteq X$。每个条件都与$A \subseteq D \cap X$中的某个元素相容。所以，每个条件都是$X$的一个主条件。

*第一部分，闭合偏序集。* 让 $\mathbb{P}$ 是 $\sigma$-闭合的，且让 $p \in \mathbb{P} \cap X$。集合 $X$ 是可数的。让 $D_0, D_1, \dots$ 是 $\mathbb{P}$ 在 $X$ 中所有稠密集的列表。让 $p_0 = p$。若给定 $p_n \in X$，则存在一个 $d \in D_n$ 满足 $d \le p_n$。由于 $X \preccurlyeq H(\theta)$，存在一个属于 $X$ 的元素，我们称其为 $p_{n + 1}$。让 $q$ 是序列 $(p_n)$ 的下界。那么 $q \le p$。若 $r \le q$，则对每个 $n$ 都有 $r \le p_{n + 1} \in D_n \cap X$。因此 $q$ 是一个主条件。

*第二部分.* 设$\dot{f}$是$f$的名称，且设$p_0 \in G$迫使$\dot{f}$是从$\check{\omega}$到$\check{A}$的函数。我们证明以下条件的集合在$p_0$之下稠密：该条件$q$满足：存在一个在$M$中可数的集合$Y \in M$，使得对所有$n$都有$q \Vdash \dot{f}(\check{n}) \in \check{Y}$。则$G$包含这样的$q$，问题得证。

设 $p \le p_0$。我们在 $M$中工作。设
$$ E = \{(r, n, a) : r \le p, \ n \in \omega, \ a \in A, \ r \Vdash \dot{f}(\check{n}) = \check{a}\} . $$
由@thm:fnam-definability可知，这是$M$中的一个集合。取$\theta$足够大，使得$\mathcal{P}(\mathbb{P})$和$E$均在$H(\theta)$中，并取一个可数的$X \preccurlyeq H(\theta)$，满足$\mathbb{P}, p, E \in X$（@thm:lsk-downward）。令$q \le p$为$X$的一个主条件，且令$Y = X \cap A$。

设$G'$在$M$上以$q \in G'$为泛化，且设$n \in \omega$。该集合
$$ D_n = \{r \in \mathbb{P} : r \perp p, \text{ or } (r, n, a) \in E \text{ for some } a\} $$
由@lem:fnam-decide知它是稠密的。它由$\mathbb{P}$、$p$、$E$和$n$定义，因此属于$X$。由于$q$是主条件，存在一个$r \in G' \cap D_n \cap X$。又有$p \in G'$，所以$r$与$p$相容，且对某个$a$有$(r, n, a) \in E$。这个$a$是唯一的，因此它在$H(\theta)$中由$E$、$r$和$n$定义，且属于$X$。所以$\dot{f}_{G'}(n) = a \in Y$。这证明了该命题。

对于最后一句话，取$A = \omega_1^M$。$f$的值属于一个在$M$中可数的集合。所以$f$不是$\omega_1^M$的满射，且$\omega_1^M$在$M[G]$中是不可数的。

*第三部分.* 设$\dot{C}$是一个名称，且设$p_0 \in G$迫使$\dot{C}$是$\check{\omega}_1$中的闭无界集。我们证明迫使$\dot{C} \cap \check{S} \ne \emptyset$的条件在$p_0$之下构成稠密集。设$p \le p_0$。在$M$中设
$$ E = \{(r, \beta, \gamma) : r \le p, \ \beta < \gamma < \omega_1, \ r \Vdash \check{\gamma} \in \dot{C}\} . $$
取$\theta$充分大。由@prop:absm-submodels的第3部分，对可数$X \preccurlyeq H(\theta)$，满足$\mathbb{P}, p, E \in X$的$\delta_X$的集合包含一个闭无界集。$S$在$M$中是平稳的，因此存在这样的$X$满足$\delta = \delta_X \in S$。令$q \le p$为$X$的主条件。我们断言$q \Vdash \check{\delta} \in \dot{C}$。

设$G'$为一般情形，且$q \in G'$成立，设$\beta < \delta$，因此$\beta \in X$成立。满足$r$且$r \perp p$或$(r, \beta, \gamma) \in E$对某个$\gamma$成立的集合是稠密的，因为$p$蕴含$\dot{C}$在极限序数中无界。它属于$X$。因此如前所述，存在$r \in G' \cap X$和$\gamma$使得$(r, \beta, \gamma) \in E$成立。由于$X \preccurlyeq H(\theta)$和$r, \beta, E \in X$，可取$\gamma \in X$。于是$\beta < \gamma < \delta$成立，且$\gamma \in \dot{C}_{G'}$成立。因此$\dot{C}_{G'} \cap \delta$在极限序数$\delta$中无界。由于$\dot{C}_{G'}$是闭集，故$\delta \in \dot{C}_{G'}$成立。
:::

第3部分的证明很好地展示了$X$的用法。$X$的莫斯托夫斯基坍缩以$\delta$为其$\omega_1$。主条件使$X$能看到$\dot{C}$的足够多，因此$\delta$是它的极限。

::: remark rem:pcar-beyond-omega-one (超越 ω₁)
恰当的偏序集可能坍缩$\omega_2$，正如@ex:pcar-lost对$\sigma$-闭偏序集所显示的。因此恰当性只关乎$\omega_1$。它的主要用途在长构造中，需要接连强迫多次。Shelah 证明了具有可数支撑的这类迭代保持恰当性[@shelah1998]。第九章将结合恰当强迫公理再次讨论这一点。
:::

## 平稳集内的闭无界集

关于平稳集的部分是有代价的：恰当的偏序集不能使$M$的平稳集变得不平稳。有些有用的偏序集能做到这一点。它们不是恰当的，但仍能保持$\omega_1$。

设$S \subseteq \omega_1$为平稳集。能否添加一个闭无界集$C \subseteq S$？若$S$包含$M$中的闭无界集，则无须再做什么。根据@thm:club-ulam之后的文本，存在$\aleph_1$个两两不相交的$\omega_1$的平稳子集。每个子集的补集都包含另一个这样的子集，因此也是平稳的。故存在不包含任何闭无界集的平稳集$S$。我们用$C$的小块进行力迫。令$\mathbb{C}_S$为所有具有最大元素的可数闭集$c \subseteq S$的集合，再加上$\emptyset$。这里"闭"是指$c$的每个极限点都在$c$中。序关系为*端延伸*：$d \le c$当且仅当$c$是$d$的初始段，即$c \subseteq d$且$d \setminus c$的所有元素都大于$c$的所有元素。

::: theorem thm:pcar-club-shooting (鲍姆加特纳、哈林顿和克莱因伯格)
设$S \in M$是$\omega_1$在$M$中的平稳子集，且$G$是$\mathbb{C}_S^M$在$M$上的脱殊滤子。令$C = \bigcup G$。

1. 从$\omega$到$M[G]$中$M$集合的每一个函数都属于$M$。因此$\omega_1^{M[G]} = \omega_1^M$，没有新的实数出现。
2. $C$是$\omega_1$中的一个俱乐部，且$C \subseteq S$。
3. 若$\omega_1 \setminus S$在$M$中是平稳的，则它在$M[G]$中不是平稳的，且$\mathbb{C}_S$在$M$中不是真类。
:::

::: proof
第一部分中，我们在一个可数的$X$内构造一个序列，其$\delta_X$位于$S$中，并以$\delta_X$封闭之。

对$\beta < \omega_1$令$E_\beta = \{c \in \mathbb{C}_S : \max c > \beta\}$。它是开集。条件$\emptyset$没有最大元素，且不在$E_\beta$中。它是稠密的，因为$S$是无界的：给定$c$，取$s \in S$使$s > \beta$且$s > \max c$。则$c \cup \{s\}$是$E_\beta$中的一个条件，且是$c$的端延伸。

*第一部分.* 我们在$M$中证明$\mathbb{C}_S$是$\omega_1$-分配的，并使用@prop:pcar-distributive。设$D_0, D_1, \dots$为开稠密集，$p$为一个条件。由@prop:absm-submodels且因$S$是平稳的，存在可数的$X \preccurlyeq H(\theta)$和充分大的$\theta$，使$S, \mathbb{C}_S, p, (D_n)_{n \in \omega} \in X$和$\delta = \delta_X \in S$成立。选取序数$\beta_0 < \beta_1 < \dots$，以上确界$\delta$。它们都在$X$中。

设 $p_0 = p$。已知 $p_n \in X$，存在一个 $p_{n + 1} \le p_n$ 在 $D_n \cap E_{\beta_n}$ 中，因为两个集合都是开集且稠密。由 $X \preccurlyeq H(\theta)$ 可取它在 $X$ 中。则 $\max p_{n + 1} \in X \cap \omega_1 = \delta$，所以 $\beta_n < \max p_{n + 1} < \delta$。设
$$ q = \bigcup_{n \in \omega} p_n \cup \{\delta\} . $$
这是$S$的可数子集，因为$\delta \in S$。它的最大元素是$\delta$。它是闭的：设$\gamma < \delta$是$q$的极限点。存在$n$使$\max p_n > \gamma$。$q$中小于$\gamma$的元素都在$p_n$中，因为后面的集合是$p_n$的端延伸。所以$\gamma \in p_n$。因此$q$是一个条件，且对每个$n$都有$q \le p_n$。所以对每个$n$都有$q \in D_n$，且$q \le p$。

*第二部分.* 每个$c \in G$都是$S$的子集，因此$C \subseteq S$。由$E_\beta$的稠密性，集合$C$在$\omega_1$中无界。$G$中任意两个元素都有公共的端延伸，所以一个是另一个的初始段。因此，对每个非空集合$c \in G$，都有$C \cap (\max c + 1) = c$。设$\gamma < \omega_1$是$C$的极限点。取$c \in G$使$\max c > \gamma$。则$\gamma$是$c$的极限点，所以$\gamma \in c \subseteq C$。

*第三部分.* 在$M[G]$中，集合$\omega_1 \setminus S$不与闭无界集$C$相交。所以它不是平稳集。若$\mathbb{C}_S$在$M$中是真类，就与@thm:pcar-proper的第三部分矛盾。
:::

@fig:pcar-club展示了第一部分的序列。

::: figure fig:pcar-club {fig=f9-pcar-club width=0.92}
直线$\omega_1$上$\mathbb{C}_S$中的条件。顶行的标记表示$S$。每个条件都是$S$的可数闭点集，后一个只在其末端加点。该序列的并集的上确界是$\delta$。可通过加入$\delta$使它闭，因为$\delta$属于$S$。
:::

若$\omega_1 \setminus S$是平稳的，则偏序集$\mathbb{C}_S$不是$\sigma$-闭的。最大值收敛到点$\delta \notin S$的序列没有下界。证明中精心选取该序列，使这种情况不发生。因此，$\mathbb{C}_S$是一个分配但不闭的偏序集的例子。

::: check chk:pcar-proper
1. 设$\mathbb{P}$是可数的，$X$如@def:pcar-proper所述。为什么$\mathbb{P} \subseteq X$？哪些条件是主条件？
2. 设$p$是$X$中的一个元素，并设$\mathbb{P}$是无原子的且$\sigma$-闭的。$p$是$X$的主条件吗？
3. @thm:pcar-club-shooting的证明在哪里用到了$S$是平稳集，而不只是无界集？
4. 设$S$是小于$\omega_1$的极限序数组成的集合。$\mathbb{C}_S$是完备的吗？
:::
