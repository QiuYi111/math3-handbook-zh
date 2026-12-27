---
title: 其他大小和更强的公理
---

许多关于实数的问题都要求具有某种性质的实数集合的最小大小。答案是一个不可数基数，且不超过$2^{\aleph_0}$。我们考察四个这样的数，然后看两个比$\mathrm{MA}(\aleph_1)$更强的公理。

## 四个基数

对于$f, g \in \omega^\omega$，我们写$f \le^* g$，如果$f(n) \le g(n)$对所有但有限多个$n$成立。对于$A, B \subseteq \omega$，我们写$A \subseteq^* B$，如果$A \setminus B$是有限的。这两种关系都是传递的。

::: definition def:itma-characteristics (四个特征数)
1. 集合$F \subseteq \omega^\omega$称为*有界的*，如果存在$g \in \omega^\omega$，使得对每个$f \in F$都有$f \le^* g$。**有界数**a是$F \subseteq \omega^\omega$中无界集合的最小大小。$\mathfrak{b}$
2. 一个集合$F \subseteq \omega^\omega$称为*支配*的，如果对每个$g \in \omega^\omega$，都存在一个$f \in F$，使得$g \le^* f$。**支配数**$\mathfrak{d}$是支配集的最小大小。
3. 如果子集族$\mathcal{F}$（其中每个集合是$\omega$的子集）中任意有限多个成员的交集都是无限的，就称它具有*强有限交性质*。$\mathcal{F}$的*伪交集*是一个无限集$A \subseteq \omega$，且对每个$B \in \mathcal{F}$都有$A \subseteq^* B$。*伪交集数*$\mathfrak{p}$是具有强有限交性质但没有伪交集的集合族的最小大小。
4. *塔*是$\omega$的无限子集组成的序列$(A_\alpha)_{\alpha < \lambda}$，满足对$\alpha < \beta < \lambda$有$A_\beta \subseteq^* A_\alpha$，并且没有伪交集。*塔数*$\mathfrak{t}$是塔的最小长度$\lambda$。它是一个基数，因为塔的共尾部分仍是塔。

这类基数被称为**连续统的基数特征**：它是具有某种性质的实数家族或实数集合家族的最小规模，而可数家族不具备这种性质。
:::

::: theorem thm:itma-inequalities (四个基数的顺序)
$$ \aleph_1 \le \mathfrak{p} \le \mathfrak{t} \le \mathfrak{b} \le \mathfrak{d} \le 2^{\aleph_0} . $$ {#eq:itma-inequalities}
:::

::: proof
*$\aleph_1 \le \mathfrak{p}$.* 设$B_0, B_1, \dots$为具有强有限交性质的集合序列。选取$k_0 < k_1 < \dots$满足$k_n \in B_0 \cap \dots \cap B_n$。则$\{k_n : n \in \omega\}$是伪交集，因为对所有$n \ge m$都有$k_n \in B_m$。

*$\mathfrak{p} \le \mathfrak{t}$.* 设$(A_\alpha)_{\alpha < \mathfrak{t}}$为一个塔。设$\alpha_1 < \dots < \alpha_m$。则$A_{\alpha_m}$是无限的，并且它包含在每个$A_{\alpha_i}$中，至多相差一个有限集。因此，这些$A_{\alpha_i}$的交集是无限的。族$\{A_\alpha : \alpha < \mathfrak{t}\}$具有强有限交性质且无伪交集。所以它至少有$\mathfrak{p}$个成员。

*$\mathfrak{t} \le \mathfrak{b}$.* 这一部分也说明存在一个塔。设$\{f_\alpha : \alpha < \mathfrak{b}\}$是一个无界集合。我们可以把每个$f_\alpha$换成一个更大的函数，所以可以假设每个$f_\alpha$是严格递增的。我们尝试用递归选取无限集$A_\alpha \subseteq \omega$，其中$\alpha \le \mathfrak{b}$，满足对$\alpha < \beta$有$A_\beta \subseteq^* A_\alpha$。设$A_0 = \omega$。给定$A_\alpha$，选取无限集$A_{\alpha + 1} \subseteq A_\alpha$，使得
$$ f_\alpha(a) < a' \quad \text{for all consecutive elements } a < a' \text{ of } A_{\alpha + 1} . $$ {#eq:itma-gaps}
这是可以做到的：在$a$之后，取$A_\alpha$中一个大于$a$和$f_\alpha(a)$的元素。对极限$\alpha$，如果$\{A_\beta : \beta < \alpha\}$有伪交集，就令$A_\alpha$为它的伪交集。如果没有，则$(A_\beta)_{\beta < \alpha}$是长度为$\alpha \le \mathfrak{b}$的塔，我们就完成了。

假设这个递推过程永远不会停止。设$A = A_{\mathfrak{b}}$，设$g(n)$是$A$中大于$n$的第二个元素。设$\alpha < \mathfrak{b}$。由于$A \subseteq^* A_{\alpha + 1}$，对所有足够大的$n$，$A$中位于$n$之上的元素都在$A_{\alpha + 1}$中。设$a < g(n)$为其中前两个元素，设$a'$为$A_{\alpha + 1}$中位于$a$之后的下一个元素。则
$$ f_\alpha(n) \le f_\alpha(a) < a' \le g(n) . $$
所以 $f_\alpha \le^* g$ 对所有 $\alpha < \mathfrak{b}$ 成立。但 $f_\alpha$ 的集合无界。这是矛盾。

*$\mathfrak{b} \le \mathfrak{d}$.* 支配集$F$是无界的。因为假设$f \le^* g$对所有$f \in F$成立。那么存在某个$f \in F$满足$g + 1 \le^* f$。因此$g(n) + 1 \le f(n) \le g(n)$对某个$n$成立，这与事实不符。

*$\mathfrak{d} \le 2^{\aleph_0}$.* 集合 $\omega^\omega$ 是支配集。
:::

@fig:itma-inequalities展示了此顺序。在连续统假设（CH）下，五个$\le$都是等号。在马丁公理（MA）下，后四个是等号。

::: proposition prop:itma-ma-characteristics (MA下的四个基数)
$\mathrm{MA}(\kappa)$蕴含$\kappa < \mathfrak{p}$。所以在$\mathrm{MA}$下有$\mathfrak{p} = \mathfrak{t} = \mathfrak{b} = \mathfrak{d} = 2^{\aleph_0}$。
:::

::: proof
设$\mathcal{F}$为至多包含$\kappa$个集合的集合族，且具有强有限交性质。一个条件是形如$(s, E)$的对，其中$s \subseteq \omega$为有限集，$E \subseteq \mathcal{F}$为有限集。当$(s', E') \le (s, E)$$s \subseteq s'$$E \subseteq E'$且对每个$B \in E$满足$s' \setminus s \subseteq B$时，称该条件成立。具有相同$s$的条件是相容的，因此偏序集具有ccc性质。对于$B \in \mathcal{F}$，所有满足$B \in E$的条件构成一个稠密集。对于$n \in \omega$，所有满足$s$中至少包含$n$个元素的条件构成一个稠密集，因为$E$中各成员的交集是无限的。一个与这些集合相交的滤子会给出一个无限集$A$，即所有$s$的并集。若$(s, E)$在滤子中且$B \in E$，则$A \setminus s \subseteq B$成立。因此$A$是$\mathcal{F}$的一个伪交集。
:::

::: figure fig:itma-inequalities {fig=f9-itma-inequalities width=0.95}
基数的顺序。一条箭头表示$\le$。位于$\mathfrak{p}$与$\mathfrak{t}$之间的标记表示马利拉里斯与谢拉的一项定理：二者相等。
:::

## 三个模型

对于科恩模型，我们还需要一个事实。

::: proposition prop:itma-suslin-stays (存活的苏斯林树)
设$T \in M$是$M$中的正规苏斯林树，$\mathbb{P} \in M$在$M$中具有Knaster性质。若$G$是$\mathbb{P}$在$M$上的脱殊滤子，则$T$是$M[G]$中的苏斯林树。
:::

::: proof
该偏序集具有ccc，所以$\omega_1$在两个模型中相同，$T$仍具有高度$\omega_1$。由@lem:gchl-chain-antichain，只需证明$T$在$M[G]$中没有不可数反链。假设它有这样的反链。那么存在一个名称$\tau$和条件$p \in G$，迫使$\tau$是从$\omega_1$到$T$的某个反链上的双射。在$M$中，对每个$\alpha < \omega_1$选择一个条件$p_\alpha \le p$和一个节点$t_\alpha$，满足$p_\alpha \Vdash \tau(\check{\alpha}) = \check{t}_\alpha$。由Knaster性质，存在不可数集$K \subseteq \omega_1$$M$，使得当$\alpha \in K$时，对应的$p_\alpha$两两相容。对于$K$中的不同$\alpha \ne \beta$，$p_\alpha$和$p_\beta$的公共扩展迫使$t_\alpha$和$t_\beta$是反链中两个不同的节点。所以它们不可比。于是$\{t_\alpha : \alpha \in K\}$是$M$中的不可数反链。这与$T$的选择矛盾。
:::

::: example ex:itma-models (模型对照表)
设$M$是ZFC的可数传递模型，且$\mathbf{V} = \mathbf{L}$。表格第一行讲的是$M$。第二行讲的是$M[G]$，其中$G$是$\operatorname{Fn}(\omega_2 \times \omega, 2)^M$上的脱殊滤子。第三行讲的是@thm:itma-solovay-tennenbaum在$\kappa = \omega_2^M$下的模型。

| 模型 | $2^{\aleph_0}$ | CH | ◊ | SH | $2^{\aleph_1}$ | $\mathfrak{b}$ |
|---|---|---|---|---|---|---|
| $\mathbf{V} = \mathbf{L}$ | $\aleph_1$ | 真 | 真 | 假 | $\aleph_2$ | $\aleph_1$ |
| Cohen模型 | $\aleph_2$ | 假 | 假 | 假 | $\aleph_2$ | $\aleph_1$ |
| $\mathrm{MA}$ 和 $2^{\aleph_0} = \aleph_2$ | $\aleph_2$ | 假 | 假 | 真 | $\aleph_2$ | $\aleph_2$ |

*第一行。* GCH和◊成立（@thm:gchl-gch、@thm:gchl-diamond），且存在苏斯林直线（@cor:gchl-suslin-in-l）。在CH下，有$\mathfrak{b} = \aleph_1$。

*第二行。* 由@thm:cnch-continuum，$2^{\aleph_0} = \aleph_2$。因为◊蕴含CH（@prop:gchl-diamond-ch），所以◊不成立。该偏序集具有Knaster性质（@prop:pcar-knaster），且$M$有正规苏斯林树。因此由@prop:itma-suslin-stays，SH不成立。由@prop:pcar-power-bound，$2^{\aleph_1}$至多为$M$的$\aleph_2^{\aleph_1}$，即$\aleph_2$。对于$\mathfrak{b}$，看函数在行$g_\alpha$上的前$\omega_1$个值（@lem:cnch-rows），并令$f_\alpha(n)$为第$n$个1在行$g_\alpha$中的位置。我们断言，这些$f_\alpha$组成的集合无界。

设$h \in \omega^\omega$属于$M[G]$。$h$作为$\omega \times \omega$的子集的漂亮名称只用到可数多个条件。所以它只涉及可数多行，存在某个$\alpha < \omega_1$不在这些行中。设$G'$是$G$在其他行上的部分。由@thm:pcar-product，$h$属于$M[G']$；在这个模型上，$g_\alpha$由$\operatorname{Fn}(\omega, 2)$上的脱殊滤子给出。对每个$m$，具有某个$n \ge m$使$f_\alpha(n) > h(n)$成立的条件是稠密的。把一个条件扩展为至少含$m$个1的有限序列。令下一个1的编号为$n$，并在它前面写超过$h(n)$个0。因此$f_\alpha \le^* h$不成立。

第三行：SH 由@thm:itma-suslin成立，$2^{\aleph_1} = 2^{\aleph_0}$由@thm:itma-almost-disjoint成立，$\mathfrak{b} = 2^{\aleph_0}$由@prop:itma-ma-characteristics成立。
:::

## 我们要叙述的定理

$\mathfrak{p}$与马丁公理有多接近？一个偏序集称为$\sigma$-中心化的，如果它是可数多个集合$S_n$的并集，且任意相同$S_n$的有限多个条件都有一个公共延拓。@thm:itma-almost-disjoint和@prop:itma-ma-characteristics的偏序集属于此类。贝尔证明：对每个无限基数$\kappa$，$\kappa < \mathfrak{p}$等价于$\mathrm{MA}(\kappa)$，适用于$\sigma$-中心化的偏序集[@bell1981]。

六十多年来，人们一直不知道$\mathfrak{p} < \mathfrak{t}$是否可能。马利亚里斯和谢拉在ZFC中证明了$\mathfrak{p} = \mathfrak{t}$[@malliarisshelah2016]。综述[@blass2010]讨论了其他许多基数特征。

## 决定连续统的两个公理

$\mathrm{MA}$并不决定$2^{\aleph_0}$。如果我们要求更多偏序集的滤子，那么仅对$\aleph_1$稠密集成立。适当的偏序集在@def:pcar-proper中定义。一个偏序集 *保持$\omega_1$的平稳子集*，是指每个$\omega_1$的平稳子集都被迫保持平稳。每个具有ccc性质的偏序集都是适当的，且适当的偏序集保持$\omega_1$的平稳子集（@thm:pcar-proper）。

::: definition def:itma-pfa (两个力迫公理)
**真力迫公理**（PFA）说：设$\mathbb{P}$是一个真偏序集，$\mathcal{D}$是$\mathbb{P}$的至多$\aleph_1$个稠密子集组成的集合。那么$\mathbb{P}$上存在一个滤子，它与每个$D \in \mathcal{D}$相交。

**马丁极大**（MM）指出，对所有保持$\omega_1$的平稳子集的偏序集，结论同样成立。
:::

所以 MM 蕴含 PFA，而 PFA 蕴含$\mathrm{MA}(\aleph_1)$。我们不加证明地陈述：

- 若“ZFC 加上‘存在超紧基数’”是一致的，那么“ZFC 加上 PFA”（Baumgartner 利用 Shelah 关于真力迫的理论 [@moore2010]）和“ZFC 加上 MM”[@foremanmagidorshelah1988]也都是一致的。超紧基数远大于第10章中的可测基数。
- MM 蕴含$2^{\aleph_0} = \aleph_2$[@foremanmagidorshelah1988]。Todorčević 和 Veličković 证明了 PFA 对此已经足够；参见综述 [@moore2010]。

所以这两个公理都否定连续统假设（CH）。Asperó 和 Schindler 证明了，一种更强的 MM 形式，称为$\mathrm{MM}^{++}$，蕴含 Woodin 的公理$(*)$[@asperoschindler2021]。这回答了20世纪90年代提出的问题：两个都推出$2^{\aleph_0} = \aleph_2$的公理是否蕴含这条公理。

::: check chk:itma-characteristics
1. 求集合族$B_m = \{k : 2^m \text{ divides } k\}$的伪交集，其中$m \in \omega$。
2. 在步骤$\mathfrak{t} \le \mathfrak{b}$中，为什么取$A$中位于$n$上方的第二个元素，而不取第一个？
3. 连续统假设 CH 能在满足$\mathfrak{b} = \aleph_2$的模型中成立吗？表中 Cohen 模型里的$\mathfrak{p}$和$\mathfrak{t}$是多少？
4. 如果 ZFC 一致，那么公理$\mathrm{MA}$、PFA 和 MM 中哪些与 CH 一致？
:::
