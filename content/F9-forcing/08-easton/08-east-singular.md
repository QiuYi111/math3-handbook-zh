---
title: 奇异基数
---

伊士顿定理对奇异$\kappa$的$2^\kappa$没有说明。乘积中没有$\kappa$的坐标。还有多少自由度？

## 奇异基数的幂

设$\kappa$是奇异基数。如前，$2^{<\kappa}$是$2^\mu$（$\mu < \kappa$）的上确界。在 ZFC 中我们有
$$ 2^\kappa = (2^{<\kappa})^{\operatorname{cf}(\kappa)} . $$ {#eq:east-singular-power}
为看出这一点，设$\theta = \operatorname{cf}(\kappa)$，并设$\kappa$是基数$\kappa_\alpha < \kappa$（$\alpha < \theta$）的上确界。集合$X \subseteq \kappa$由序列$(X \cap \kappa_\alpha)_{\alpha < \theta}$决定。这样的序列至多有$(2^{<\kappa})^\theta$个。另一方面，$(2^{<\kappa})^\theta \le (2^\kappa)^\theta = 2^\kappa$。

所以要数从$\operatorname{cf}(\kappa)$到$2^{<\kappa}$的函数。在伊士顿模型中，这些函数来自一个小的下部。

::: proposition prop:east-singular (伊士顿模型中的奇异基数)
设$M[G]$如@thm:east-easton中所述，设$\kappa$是奇异基数，并设$\rho = 2^{<\kappa}$（在$M[G]$中计算）。则在$M[G]$中
$$ 2^\kappa = \begin{cases} \rho & \text{if } \operatorname{cf}(\rho) > \kappa, \\ \rho^+ & \text{if } \operatorname{cf}(\rho) \le \kappa . \end{cases} $$
第一种情形出现，当且仅当$2^\mu$在$\mu < \kappa$上的值从某个$\mu$起是常数。
:::

::: proof
设 $\theta = \operatorname{cf}(\kappa)$。这是一个位于 $\kappa$ 之下的正则基数，且在 $M$ 和 $M[G]$ 中相同。我们首先计算从 $\theta$ 到 $\rho$ 的函数个数，这些函数在 $M[G]$ 中。由 @cor:east-low 知，它们全部属于 $M[G^{\le \theta}]$。@thm:east-easton 的证明表明，$|\mathbb{P}^{\le \theta}|$ 属于 $M$，其基数至多为 $\nu$，即在 $M[G]$ 中为 $2^\theta$。因此，它至多为 $\rho$。

*名称。* 我们在$M$中工作。$M[G^{\le \theta}]$中从$\theta$到$\rho$的函数有形式简单的名称。对每个$\xi < \theta$，我们需要一个大小至多$\theta$的反链，并对其每个元素取一个$\rho$以下的值。这是从$\theta \times \theta$到$\mathbb{P}^{\le \theta} \times \rho$的函数（反链可以重复列出）。这样的函数至多有$\rho^\theta$个。所以$\rho^\theta$在$M[G]$中至多是$M$的基数$\rho^\theta$。由$M$中的 GCH 和@prop:cof-gch-powers，当$\theta < \operatorname{cf}(\rho)$时它是$\rho$，当$\operatorname{cf}(\rho) \le \theta$时它是$\rho^+$。注意$\theta < \kappa \le \rho$。

*两种情形。* 我们在$M[G]$中工作。由@eq:east-singular-power有$\rho \le 2^\kappa = \rho^\theta \le \rho^+$。共尾性定律说明$\operatorname{cf}(2^\kappa) > \kappa$。如果$\operatorname{cf}(\rho) \le \kappa$，则$2^\kappa \ne \rho$，所以$2^\kappa = \rho^+$。如果$\operatorname{cf}(\rho) > \kappa$，则$\theta < \operatorname{cf}(\rho)$，计数给出$2^\kappa \le \rho$。

*$\operatorname{cf}(\rho) > \kappa$何时成立？* 如果对所有满足$\mu_0 \le \mu < \kappa$的$\mu$都有$2^\mu = \rho$，那么对这些$\mu$都有$\operatorname{cf}(\rho) > \mu$。所以$\operatorname{cf}(\rho) \ge \kappa$。基数$\operatorname{cf}(\rho)$是正则的，$\kappa$不是，所以$\operatorname{cf}(\rho) > \kappa$。如果这些值不是从某处起为常数，那么$\rho$是$2^{\kappa_\alpha}$（$\alpha < \theta$）的上确界，且它不是其中任何一个。所以$\operatorname{cf}(\rho) = \theta \le \kappa$。
:::

所以，在给定$\kappa$以下的值时，$2^\kappa$仍然是这两条定律所允许的最小值。

::: example ex:east-aleph-omega (ℵ_ω 处的两个值)
*第一个模型。* 设对所有$n \in \omega$都有$E(\aleph_n) = \aleph_{n + 2}$。则$\rho = 2^{<\aleph_\omega} = \sup_n \aleph_{n + 2} = \aleph_\omega$。它的共尾性是$\aleph_0$。所以$2^{\aleph_\omega} = \aleph_{\omega + 1}$。GCH 在每个$\aleph_n$处不成立，在$\aleph_\omega$处成立。

*第二模型。* 设对所有$n \in \omega$有$E(\aleph_n) = \aleph_{\omega + 1}$。则$\rho = \aleph_{\omega + 1}$。它的共尾数大于$\aleph_\omega$，所以$2^{\aleph_\omega} = \aleph_{\omega + 1}$。用$E(\aleph_n) = \aleph_{\omega + 5}$代替$\aleph_{\omega + 1}$，得到$2^{\aleph_\omega} = \aleph_{\omega + 5}$（@fig:east-singular，右）。
:::

::: figure fig:east-singular {fig=f9-east-singular width=0.92}
在$\aleph_\omega$处的值。左图：值$2^{\aleph_n} = \aleph_{n + 2}$上升到$\aleph_\omega$，其共尾数太小。所以$2^{\aleph_\omega}$要高一阶。右图：值恒为$2^{\aleph_n} = \aleph_{\omega + 5}$，而$2^{\aleph_\omega}$仍是同一个基数。
:::

## 奇异基数假设

对奇异的$\kappa$，由@thm:cof-power-cof可得$\kappa^{\operatorname{cf}(\kappa)} > \kappa$，同时也有$\kappa^{\operatorname{cf}(\kappa)} \ge 2^{\operatorname{cf}(\kappa)}$。如果第二个界很小，那么$\kappa^+$就是可能的最小值。

::: definition def:east-sch (奇异基数假设)
**奇异基数假设**，简称SCH，指出：若$\kappa$是奇异基数且$2^{\operatorname{cf}(\kappa)} < \kappa$，则$\kappa^{\operatorname{cf}(\kappa)} = \kappa^+$。
:::

有些书采用另一种形式：若$\kappa$是奇异的强极限基数，则$2^\kappa = \kappa^+$。SCH 蕴含这种形式。若$\kappa$是强极限基数，则$2^{\operatorname{cf}(\kappa)} < \kappa$且$2^{<\kappa} = \kappa$。所以由@eq:east-singular-power可推出$2^\kappa = \kappa^{\operatorname{cf}(\kappa)} = \kappa^+$。第二种形式只谈强极限基数，我们并不声称它能推出第一种形式。

::: proposition prop:east-sch-models (东斯顿模型中的SCH)
GCH 蕴含 SCH。如果$M[G]$如@thm:east-easton所述，那么 SCH 在$M[G]$中成立。
:::

::: proof
第一个命题是@prop:cof-gch-powers的第2部分。对于第二个命题，设$\kappa$在$M[G]$中是奇异的，且$\theta = \operatorname{cf}(\kappa)$和$2^\theta < \kappa$在$M[G]$中。如同上一证明，所有从$\theta$到$\kappa$的函数在$M[G]$中都属于$M[G^{\le \theta}]$，且属于$|\mathbb{P}^{\le \theta}| \le 2^\theta < \kappa$。因此，这样的函数个数至多等于$M$的基数$\kappa^\theta$。由$M$中的GCH可知，该基数为$\kappa^+$。由@thm:cof-power-cof可知，它不小于该值。
:::

所以，在满足 GCH 的模型上做 Easton 乘积，没法让 SCH 不成立。那么，SCH 是 ZFC 的定理吗？

## Silver 定理

1974年，Jack Silver 给出了一个关于奇异基数的 ZFC 定理。

::: theorem thm:east-silver (银)
设$\kappa$是共尾数不可数的奇异基数。若对每个无限基数$\mu < \kappa$都有$2^\mu = \mu^+$，则$2^\kappa = \kappa^+$。
:::

所以，共尾数不可数的奇异基数绝不可能成为 GCH 第一次失效的地方。例如，如果对所有$\alpha < \omega_1$都有$2^{\aleph_\alpha} = \aleph_{\alpha + 1}$，那么$2^{\aleph_{\omega_1}} = \aleph_{\omega_1 + 1}$。

Silver 最早的证明用了泛型超幂@silver1975。我们给出 Baumgartner 和 Prikry 的证明，它只用平稳集@baumgartnerprikry1976。思路是这样的：一个集合$X \subseteq \kappa$由它的初始段$X \cap \kappa_\alpha$来描述。由$\kappa$以下的 GCH，在$\alpha$处可能的初始段只有$\kappa_\alpha^+$个。所以$X$可以看作定义在$\operatorname{cf}(\kappa)$上、取值很小的函数。两个不同的集合对应两个函数，它们从某处起不再相等。这样的函数最多有多少个？两个引理给出了答案；第一遍阅读时可以跳过它们的证明。

本节其余部分我们固定以下内容。

- $\kappa$是奇异基数，且$\theta = \operatorname{cf}(\kappa) > \omega$，并且对每个$\mu < \kappa$都有$2^\mu < \kappa$。
- $(\kappa_\alpha)_{\alpha < \theta}$是无限基数的递增序列，其上确界为$\kappa$。它是*连续的*：对每个极限$\alpha < \theta$，$\kappa_\alpha = \sup_{\beta < \alpha} \kappa_\beta$。这样的序列可以由共尾序列得到：在极限步取上确界即可。这些上确界小于$\kappa$，因为$\alpha < \theta = \operatorname{cf}(\kappa)$。

两个定义在$\theta$上的函数$f$和$g$称为*几乎不相交*的，如果集合$\{\alpha < \theta : f(\alpha) = g(\alpha)\}$在$\theta$中有界（@fig:east-silver）。如果一个族中任意两个不同的成员都几乎不相交，就称这个族是几乎不相交的。

::: figure fig:east-silver {fig=f9-east-silver width=0.9}
奇异基数下方的几乎不相交函数。横轴是$\theta = \operatorname{cf}(\kappa)$，灰色阶梯的高度是$\kappa_\alpha$。函数$f$（点）和$g$（圈）在左侧某处相等，从虚线起则处处不等。在平稳集$f$上，函数$\kappa_\beta$始终低于某个固定的高度。
:::

::: lemma lem:east-small-values (小集合中的值)
设$F$是定义在$\theta$上的函数族$f$，它们两两几乎不相交，且对每个$\alpha$都有$f(\alpha) \in A_\alpha$。如果集合$S = \{\alpha < \theta : |A_\alpha| \le \kappa_\alpha\}$在$\theta$中是平稳的，那么$|F| \le \kappa$。
:::

::: proof
对于$\alpha \in S$，我们用一个单射函数将$A_\alpha$映射到$\kappa_\alpha$。函数$f \in F$随之改变，但它们仍然几乎互不相交。因此我们可以假设$A_\alpha \subseteq \kappa_\alpha$对$\alpha \in S$成立。小于$\theta$的极限序数构成一个闭集。所以$S$中所有极限序数组成的集合$S'$也是站稳的。

*一个函数。* 设$f \in F$且$\alpha \in S'$。则$f(\alpha) < \kappa_\alpha = \sup_{\beta < \alpha} \kappa_\beta$。所以存在最小的$r(\alpha) < \alpha$，使$f(\alpha) < \kappa_{r(\alpha)}$。函数$r$在$S'$上是退缩的。由 Fodor 引理（@thm:club-fodor），存在平稳集$T_f \subseteq S'$和$\beta_f < \theta$，使得对所有$\alpha \in T_f$都有$r(\alpha) = \beta_f$。所以$f$在$T_f$上被同一个基数所界：对所有$\alpha \in T_f$都有$f(\alpha) < \kappa_{\beta_f}$。

*所有函数。* 我们将 $f$ 映射到有序对 $(T_f, f \restriction T_f)$。这个映射是单射的。如果 $f$ 和 $g$ 有相同的有序对，则它们在平稳集 $T_f$ 上一致，且该平稳集在 $\theta$ 中无界。因此 $f = g$，因为 $F$ 几乎不相交。我们现在来计算有序对的数量。至多有 $2^\theta$ 个集合 $T_f$。对于其中一个集合 $T$ 和一个 $\beta < \theta$，从 $T$ 到 $\kappa_\beta$ 的函数至多有 $\kappa_\beta^\theta$ 个。令 $\mu$ 为 $\kappa_\beta$ 和 $\theta$ 中的较大者。则 $\kappa_\beta^\theta \le 2^\mu < \kappa$。因此有序对的总数至多为 $2^\theta \cdot \theta \cdot \kappa = \kappa$。
:::

如果函数可以取$\kappa_\alpha^+$个值，就不能直接使用 Fodor 引理。办法是把各个函数互相比较。在函数$f$的下方，每个$\alpha$处空间都很小，因为小于$\kappa_\alpha^+$的序数至多有$\kappa_\alpha$个前驱。

::: lemma lem:east-next-values (下一大小集合中的值)
设$F$是定义在$\theta$上的函数族$f$，它们两两几乎不相交，且对每个$\alpha$都有$f(\alpha) \in A_\alpha$。如果集合$S = \{\alpha < \theta : |A_\alpha| \le \kappa_\alpha^+\}$在$\theta$中是平稳的，那么$|F| \le \kappa^+$。
:::

::: proof
和前面一样，可以假设对$\alpha \in S$有$A_\alpha \subseteq \kappa_\alpha^+$。对$f \in F$和平稳集$T \subseteq S$，设
$$ F_{f, T} = \{g \in F : g(\alpha) \le f(\alpha) \text{ for all } \alpha \in T\} , \qquad F_f = \bigcup_T F_{f, T} . $$

*$F_f$ 是小的。* 对于$\alpha \in T$，满足$g \in F_{f, T}$的值$g(\alpha)$在集合$\{\gamma : \gamma \le f(\alpha)\}$中。由于$f(\alpha) < \kappa_\alpha^+$，它的大小至多为$\kappa_\alpha$。所以我们可以对族$F_{f, T}$应用@lem:east-small-values，得到$|F_{f, T}| \le \kappa$。这样的集合$T$至多有$2^\theta < \kappa$个，因而有$|F_f| \le \kappa$。

*$F$不太大。* 假设$|F| > \kappa^+$。设$F' \subseteq F$是大小为$\kappa^+$的集合。并集$\bigcup_{f \in F'} F_f$的大小至多为$\kappa^+ \cdot \kappa = \kappa^+$。所以存在$g \in F$，它不属于任何$F_f$，其中$f \in F'$。

设$f \in F'$。那么$g \notin F_f$说明$\{\alpha \in S : g(\alpha) \le f(\alpha)\}$不是平稳的。集合$S$是平稳的，而它等于集合$T = \{\alpha \in S : f(\alpha) < g(\alpha)\}$和某个非平稳集合的并。两个非平稳集合的并也不是平稳的。所以$T$是平稳的，这就说明$f \in F_{g, T} \subseteq F_g$。这对每个$f \in F'$都成立。所以$F' \subseteq F_g$，并且$\kappa^+ \le \kappa$。这是一个矛盾。
:::

::: proof
我们证明@thm:east-silver。如果对所有无限$\mu < \kappa$都有$2^\mu = \mu^+$，那么对这些$\mu$也有$2^\mu < \kappa$，因为$\kappa$是极限基数。于是我们就处在上面讨论的情形中。对$X \subseteq \kappa$，设$f_X$是定义在$\theta$上的函数，满足
$$ f_X(\alpha) = X \cap \kappa_\alpha \in \mathcal{P}(\kappa_\alpha) . $$
设$X \ne Y$。存在$\xi < \kappa$，它恰好属于两个集合中的一个。设$\xi < \kappa_\beta$。那么对所有$\alpha \ge \beta$有$f_X(\alpha) \ne f_Y(\alpha)$。所以函数$f_X$构成一个几乎不相交族，共有$2^\kappa$个成员。由假设，对每个$\alpha < \theta$有$|\mathcal{P}(\kappa_\alpha)| = \kappa_\alpha^+$。@lem:east-next-values推出$2^\kappa \le \kappa^+$。
:::

证明中用了什么？它只需对$\alpha < \theta$的某个平稳集使用$2^{\kappa_\alpha} = \kappa_\alpha^+$。这也意味着对所有$\mu < \kappa$有$2^\mu < \kappa$。所以该定理有更强的形式：如果 GCH 对$\alpha$的某个平稳集中的$\kappa_\alpha$成立，那么它对$\kappa$也成立。在@exr:east-silver-two中，把小于$\kappa$的值改为$\kappa_\alpha^{++}$。

福多引理需要$\theta > \omega$。因此该证明并不涉及$\aleph_\omega$。

## 可数共尾数

广义连续统假设是否在$\aleph_\omega$处失效而在其以下成立？这里ZFC无法决定答案，如果某些大基数是一致的。我们陈述三个结果。它们的证明超出了本书的范围。

- 兰兰从一个具有超可积基数的模型出发。他构造了一个模型，在该模型中$\aleph_\omega$是一个强极限基数且$2^{\aleph_\omega} > \aleph_{\omega + 1}$[@magidor1977]。因此SCH在该模型中不成立。
- 在另一篇论文中，他使用了更大的基数。在新模型中，GCH 在 $\aleph_\omega$以下成立，且 $2^{\aleph_\omega} = \aleph_{\omega + 2}$[@magidor1977a]。因此，Silver 的定理在这个模型中对 $\aleph_\omega$不成立。
- 沙哈尔·舍拉赫发现，ZFC 给出一个界限。如果$\aleph_\omega$是强极限基数，则$2^{\aleph_\omega} < \aleph_{\omega_4}$[@shelah1994]。

第10.8节列出了马吉多开始研究的大基数。谢尔赫定理中的索引$\omega_4$并非笔误。它源自他对诸如$\prod_n \aleph_n$这类乘积的可能紧致序数的理论，而@exr:east-increasing是该理论的一个初步步骤。

::: check chk:east-singular
1. 让$E(\aleph_0) = \aleph_{\omega + 3}$为唯一值。求$2^{\aleph_\omega}$在$M[G]$中的值。
2. 设$E(\aleph_\alpha) = \aleph_{\alpha + 2}$对每个正则$\aleph_\alpha$满足$\alpha < \omega_1$。求$2^{\aleph_{\omega_1}}$在$M[G]$中的值。
3. @lem:east-small-values 的证明中何时使用了序列 $(\kappa_\alpha)$ 的连续性？
4. 设$\kappa = \aleph_{\omega_1}$，且在$\aleph_{\alpha + 1}$处对所有$\alpha < \omega_1$满足GCH，而在其他地方我们不知道有GCH成立。更强形式的Silver定理适用吗？
:::
