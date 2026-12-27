---
title: 强迫与层次结构
---

一个可测基数会决定$\mathbf{V} = \mathbf{L}$是否成立。它也会决定CH吗？1947年，库尔特·哥德尔希望这类新公理能做到这一点 [@godel1947]。对可测基数而言，答案在科恩的工作之后不久由阿兹列尔·莱维和罗伯特·索洛维给出 [@levysolovay1967]，答案是否定的。原因是CH是关于小集合的陈述，而我们可以用一个小偏序集改变它。

## 小强迫保持大基数

::: theorem thm:msbl-levy-solovay (莱维与索洛维)
设$M$是ZFC的可数传递模型。设$\kappa$是$M$中的可测基数，设$\mathbb{P} \in M$是满足$M$中的$|\mathbb{P}| < \kappa$的偏序集。设$G$是$\mathbb{P}$在$M$上的泛型。则$\kappa$是$M[G]$中的可测基数。
:::

::: proof
这是本节最难的证明。初读时可以跳过。

设$U \in M$是$M$中$\kappa$上的非主$\kappa$-完备超滤子。在$M[G]$中，集合$\kappa$可能有新的子集，所以$U$在那里可能不再是超滤子。我们取由$U$生成的滤子。在$M[G]$中，令
$$ W = \{X \subseteq \kappa : A \subseteq X \text{ for some } A \in U\} . $$ {#eq:msbl-generated}
则$\kappa \in W$且$\emptyset \notin W$，并且$W$对超集和有限交都封闭。$U$中每个集合都是无限的，所以$W$不包含单元素集。

*$W$是一个超滤子。* 设$X \in M[G]$且$X \subseteq \kappa$，并设$\tau$是$X$的名字。对$p \in \mathbb{P}$，令
$$ A^1_p = \{\xi < \kappa : p \Vdash \check{\xi} \in \tau\}, \qquad A^0_p = \{\xi < \kappa : p \Vdash \check{\xi} \notin \tau\} . $$ {#eq:msbl-decided}
由@thm:fnam-definability可知，映射$p \mapsto (A^0_p, A^1_p)$属于$M$。我们在$M$中证明，集合
$$ D = \{p \in \mathbb{P} : A^0_p \in U \text{ or } A^1_p \in U\} $$
是稠密的。设$q \in \mathbb{P}$。由@cor:fnam-rules，对每个$\xi < \kappa$，存在一个$r \le q$决定命题$\check{\xi} \in \tau$。所以
$$ \kappa = \bigcup_{r \le q} (A^0_r \cup A^1_r) . $$
这是至多$2 \cdot |\mathbb{P}|$个集合的并。这少于$\kappa$，因为$\kappa$是无穷基数。所以其中一个集合属于$U$，且它的$r \le q$属于$D$。由于$G$是泛型，存在一个$p \in G \cap D$。如果$A^1_p \in U$，那么由真值定理（@thm:fnam-truth）得$A^1_p \subseteq X$，并得$X \in W$。如果$A^0_p \in U$，那么得$A^0_p \subseteq \kappa \setminus X$，并得$\kappa \setminus X \in W$。

*$W$对少于$\kappa$个集合的交封闭。* 在$M[G]$中，设$\gamma < \kappa$且对$\alpha < \gamma$有$X_\alpha \in W$。由$M[G]$中的选择公理，存在函数$g : \gamma \to U$满足$g(\alpha) \subseteq X_\alpha$。设$\dot{g}$是$g$的名字，并设$p_0 \in G$强迫$\dot{g}$是从$\check{\gamma}$到$\check{U}$的函数。我们无法在$M$中找到$g$，但可以找到它取值的少量候选。在$M$中，令
$$ \mathcal{A} = \{A \in U : p \Vdash \dot{g}(\check{\alpha}) = \check{A} \text{ for some } p \le p_0 \text{ and } \alpha < \gamma\} . $$
对给定的$p$和$\alpha$，这样的$A$至多有一个（@lem:fnam-decide）。所以$\mathcal{A}$至多有$|\mathbb{P}| \cdot |\gamma| < \kappa$个元素。由于$U$在$M$中是$\kappa$-完备的，集合$A^* = \bigcap \mathcal{A}$属于$U$。由真值定理，对每个$\alpha < \gamma$有$g(\alpha) \in \mathcal{A}$。所以对每个$\alpha < \gamma$有$A^* \subseteq g(\alpha) \subseteq X_\alpha$，并且有$\bigcap_{\alpha < \gamma} X_\alpha \in W$。

*$\kappa$在$M[G]$中是不可数基数。* 如果在$M[G]$中存在$\kappa$与某个$\gamma < \kappa$之间的双射，那么$\kappa$就是$\gamma$个单元素集合的并。这些集合的补集属于$W$，且它们的交为空，这与上一步矛盾。所以$\kappa$是基数，并且它大于$\omega$。
:::

所以小偏序集看不到$\kappa$。证明把$\kappa$分成每个条件对应的一部分，超滤子选择其中一部分。

::: corollary cor:msbl-ch (可测基数不决定CH)
如果ZFC加上公理“存在一个可测基数”是相容的，那么下面这两个理论也是相容的：

1. ZFC加上“存在一个可测基数”以及CH；
2. ZFC加上“存在一个可测基数”以及CH的否定。
:::

::: proof
设$\kappa$在$M$中可测。由@thm:msbl-inaccessible知，它在$M$中不可达。对理论1，取$\operatorname{Fn}(\omega_1, 2, \omega_1)^M$。它在$M$中有$2^{\aleph_0} < \kappa$个元素，并且由@thm:cnch-force-ch知CH在$M[G]$中成立。对理论2，取$\operatorname{Fn}(\omega_2 \times \omega, 2)^M$。它有$\aleph_2 < \kappa$个元素，并且由@thm:cnch-not-ch知CH在$M[G]$中不成立。由@thm:msbl-levy-solovay知，在两种情况下$\kappa$在$M[G]$中都是可测基数。

从模型到相容性的这一步是@thm:fnam-consistency，基础理论是ZFC加上“存在一个可测基数”，正如第5.8节在该定理之后所说明的。
:::

同样地，只要可测基数本身相容，它就与$2^{\aleph_0} = \aleph_5$相容。

## 更大的基数

初等嵌入给出一个通用做法。要求一个临界点为$\kappa$的嵌入$j : \mathbf{V} \to M$，并要求$M$接近$\mathbf{V}$。可测基数有$V_{\kappa + 1} \subseteq M$，一般而言没有更好的。

::: definition def:msbl-large (强基数、伍丁基数和超紧基数)
所有嵌入都是宇宙到传递类的初等嵌入。

1. 如果对每个序数$\lambda$，都存在一个$j : \mathbf{V} \to M$，使得$\operatorname{crit}(j) = \kappa$、$j(\kappa) > \lambda$和$V_\lambda \subseteq M$成立，那么$\kappa$是一个*强基数*。
2. $\delta$是一个**Woodin基数**，如果它是一个基数，并且对于每一个$f : \delta \to \delta$，都存在一个$\kappa < \delta$，使得对所有$\alpha < \kappa$都有$f(\alpha) < \kappa$，以及一个$j : \mathbf{V} \to M$，满足$\operatorname{crit}(j) = \kappa$和$V_{j(f)(\kappa)} \subseteq M$。
3. 如果对每个$\lambda \ge \kappa$，都存在一个$j : \mathbf{V} \to M$使得$\operatorname{crit}(j) = \kappa$和$j(\kappa) > \lambda$成立，并且$M$的每个元素序列$(a_\alpha)_{\alpha < \lambda}$都在$M$中，那么$\kappa$是一个**超紧基数**。
:::

“存在一个$j$”说的是类。像可测基数一样，也有用超滤子和超滤子系来表述的等价形式，它们是集合 [@kanamori2003]。每个超紧基数都是强基数。每个超紧基数也是伍丁基数，并且它下面有许多伍丁基数。伍丁基数本身不必可测，但它下面有许多可测基数。

大基数也与奇异基数假设的每一次失败有关（第8.8节）。梅纳赫姆·马吉多尔从一个含有超紧基数的模型出发，得到一个模型，其中$\aleph_\omega$是强极限基数且$2^{\aleph_\omega} > \aleph_{\omega + 1}$[@magidor1977]。在第二篇论文中，他用了更大的基数，GCH首次在$\aleph_\omega$处失败 [@magidor1977a]。这里某些大基数是必需的。如果$\mu$是奇异强极限基数且$2^\mu > \mu^+$，那么存在一个含有可测基数的内模型 [@mitchell1992]。

这条路线能走多远？最好的情况是$M = \mathbf{V}$。肯尼斯·库宁证明了这是不可能的。

::: theorem thm:msbl-kunen (库宁)
不存在非平凡的初等嵌入$j : \mathbf{V} \to \mathbf{V}$。
:::

对于由公式定义的$j$（如@def:msbl-embedding），这是ZFC的一个公理模式。[@kunen1971]中的定理更强。它允许任意的类$j$，即使没有定义，只要替换公理可以用于提及$j$的公式。@exr:msbl-kunen就是这样证明的。所有已知的这种证明都使用了选择公理。对于由公式定义的$j$，ZF就够了[@suzuki1999]。目前还不知道，在没有选择公理的ZF模型中，是否存在没有定义的嵌入。

## 这些步骤确定什么

@fig:msbl-hierarchy展示了大基数的阶梯，表格列出了前几条推论。*射影*集是由空间$\mathbb{R}^n$中的博雷尔集经过有限次投影和取补得到的集合。第11章定义了它们，并说明了博弈是确定的意味着什么。类$\mathbf{L}(\mathbb{R})$就是@def:cstr-relative所在的类。

::: figure fig:msbl-hierarchy {fig=f9-msbl-hierarchy width=0.9}
本章大基数的阶梯。每一步左边是它的名字，右边是它给出的一个结论。假设逐级变强。最上面是库宁的墙。
:::

::: example ex:msbl-ladder (关于实数的前几条推论)

| 假设 | 推论 | 出处 |
| --- | --- | --- |
| 某个模型中有一个不可达基数 | 另一个ZFC模型，其中每个射影集都是勒贝格可测的 | [@solovay1970] |
| 有一个可测基数 | $\mathbf{L}$中只有可数多个实数 | @thm:msbl-reals-of-l |
| 有一个可测基数 | 每个以解析集为对象的博弈都是确定的 | [@martin1970] |
| 有无穷多个伍丁基数 | 每个射影博弈都是确定的 | @martinsteel1989 |
| 有一个超紧基数 | $\mathbf{L}(\mathbb{R})$中每个实数集都是勒贝格可测的 | @shelahwoodin1990 |

第一行是关于一致性的陈述：力迫法从给定的模型构造新模型。其他各行是$\mathbf{V}$中的定理。表中的假设都不能决定连续统假设（CH），因为小力迫保持所有这些假设成立[@kanamori2003]。
:::

所以，如果关于实数的自然命题有简单的定义，大基数确实能决定它们。连续统假设（CH）谈论的是*所有*实数集，而在这个问题上，表中的大基数保持沉默。

## HOD、终极L与精确基数

最后一部分介绍尚未解决的问题。我们于2026年12月25日核对了资料来源。

$\mathbf{L}$太小，容纳不下可测基数，而$\mathbf{L}[U]$中只有一个。是否存在一个内模型，它像$\mathbf{L}$，接近$\mathbf{V}$，并具有$\mathbf{V}$的所有大基数？W. Hugh Woodin的研究计划就是在寻找这样的模型，称为*终极L*[@woodin2017]。它与@thm:cstr-hod中的类$\mathbf{HOD}$有关。Woodin证明了一个二分法：在某个足够大的基数（称为可扩张基数）之上，$\mathbf{HOD}$要么接近$\mathbf{V}$，要么远离它。他的*HOD猜想*大致是说：在ZFC中加上这样一个基数，就能证明第一种情形。这一猜想尚未解决。

2024年，Juan P. Aguilera、Joan Bagaria和Philipp Lücke定义了*精确基数*[@aguilerabagarialucke2024]。他们指出，精确基数蕴含$\mathbf{V} \ne \mathbf{HOD}$。他们还指出，若精确基数高于可扩张基数，就得到二分法的第二种情形。所以，如果ZFC加上这样一对基数是一致的，那么HOD猜想就是错的。他们从ZF中某些与选择公理矛盾的大基数的一致性出发，证明了这一理论的一致性。目前没人知道那些大基数是否一致。这篇论文是预印本，我们核查当天，它的arXiv页面没有注明期刊。

::: check chk:msbl-hierarchy
1. 在@thm:msbl-levy-solovay的证明中，哪一步对坍缩$\operatorname{Fn}(\omega, \kappa)$不成立？
2. 设$\kappa$在$M$中是可测的。设$n \ge 1$。证明：依次做两次力迫扩张，可以从$M$得到一个模型，其中$\kappa$可测，并且$2^{\aleph_0} = \aleph_n$。
3. 设$\kappa$是强基数。用$\lambda = \kappa + 2$证明$\kappa$以下存在一个可测基数。
4. 设$j : \mathbf{V} \to M$是$\kappa$上超滤子对应的嵌入。$j$在$\lambda = \kappa$时满足超紧基数定义中的哪个条件？在$\lambda = \kappa^+$时也满足吗？
:::
