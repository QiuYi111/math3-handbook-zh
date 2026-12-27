---
title: 三个定义
---

@eq:flr-average告诉我们，需要哪些有限集。

::: definition def:flr-folner (Følner序列，驯顺群)
$\Gamma$的**Følner序列**是一列有限非空集$F_n \subseteq \Gamma$，满足
$$ \frac{\lvert gF_n \triangle F_n \rvert}{\lvert F_n \rvert} \to 0 \qquad \text{for each } g \in \Gamma . $$ {#eq:flr-folner}
**驯顺群**是拥有Følner序列的可数群。
:::

这些集合不必递增，也不必覆盖$\Gamma$。只需对生成元检验即可。

::: lemma lem:flr-generators (在生成元上检验)
设$S$生成$\Gamma$。如果@eq:flr-folner对每个$g \in S$都成立，那么$(F_n)$是Følner序列。
:::

::: proof
乘以$s$是$\Gamma$的双射。因此$\lvert s^{-1}F \triangle F \rvert = \lvert F \triangle sF \rvert$，且$\lvert stF \triangle F \rvert \le \lvert stF \triangle sF \rvert + \lvert sF \triangle F \rvert = \lvert tF \triangle F \rvert + \lvert sF \triangle F \rvert$。所以满足@eq:flr-folner的$g$构成一个子群。
:::

::: example ex:flr-cubes (立方体)
设$Q_n = [0, n)^d$是$\mathbb{Z}^d$中由$n^d$个点组成的立方体。沿单位向量移动时，会把$Q_n$中一层共$n^{d-1}$个点移出，同时移入一层。变化的比例为$\frac{2n^{d-1}}{n^d} = \frac2n$。因此这些立方体构成Følner序列，且$\mathbb{Z}^d$是驯顺的。当$d = 2$时，它们就是@sec:flr-opening中的正方形。
:::

第二个定义用到所有有界函数$\varphi : \Gamma \to \mathbb{R}$。对$s \in \Gamma$，令$(L_s\varphi)(g) = \varphi(sg)$。

::: definition def:flr-mean (不变平均)
群$\Gamma$上的**不变平均**是一个线性泛函$m$，定义在有界函数$\varphi : \Gamma \to \mathbb{R}$组成的空间上，满足$m(1) = 1$，对满足$\varphi \ge 0$的$m(\varphi) \ge 0$有……（非负性），且对所有$s \in \Gamma$有$m(L_s\varphi) = m(\varphi)$。
:::

对$A \subseteq \Gamma$，我们记$m(A) = m(1_A)$。于是$\Gamma$的每个子集都有一个“大小”。这种“大小”是有限可加的，满足$m(sA) = m(A)$和$m(\Gamma) = 1$，但一般说来$m$不是测度。在$\mathbb{Z}$上，每个点的大小是$0$。Banach极限就是$\{0, 1, 2, \dots\}$上的这样一个对象（@def:hahn-banach-limit）。

第三个定义用到满足$\sum_g p(g) = 1$的概率$p : \Gamma \to [0, \infty)$。我们用$s$移动$p$，得到$(s \cdot p)(g) = p(s^{-1}g)$。距离是$\lVert p - q \rVert_1 = \sum_g \lvert p(g) - q(g) \rvert$。

::: definition def:flr-reiter (Reiter条件)
如果对每个有限集$K \subseteq \Gamma$和每个$\varepsilon > 0$，都存在$\Gamma$上的概率$p$，使得对所有$s \in K$都有$\lVert s \cdot p - p \rVert_1 \le \varepsilon$，则称$\Gamma$满足 **Reiter条件**。
:::

对有限集$F$上的均匀概率$p$，有$\lVert s \cdot p - p \rVert_1 = \lvert sF \triangle F \rvert / \lvert F \rvert$。因此有Følner序列的群满足该条件。定理说明，这样做不会失去一般性。

::: theorem thm:flr-folner (一个性质的三种定义)
对于可数群 $\Gamma$ 这些陈述是等价的。

1. $\Gamma$是驯顺的，即它有Følner序列。
2. 对于每一个有限的$K \subseteq \Gamma$和每一个$\varepsilon > 0$，都存在一个有限的非空$F \subseteq \Gamma$，使得对所有$s \in K$都有$\lvert sF \triangle F \rvert \le \varepsilon \lvert F \rvert$。
3. 在$\Gamma$上存在一个不变平均。
4. $\Gamma$满足Reiter条件。
:::

@fig:flr-definitions给出了该证明。我们在@sec:flr-invariant中还会用到下一个引理。

::: figure fig:flr-definitions {fig=n16-flr-definitions width=0.95}
@thm:flr-folner中的四个命题，以及每一步所用的工具。
:::

::: lemma lem:flr-separation (如果没有任何概率是几乎不变的)
假设里特条件对有限集合$K$和某个$\varepsilon > 0$不成立。那么存在有界函数$\varphi_s : \Gamma \to \mathbb{R}$（每个$s \in K$各对应一个），以及一个$\delta > 0$，使得
$$ \sum_{s \in K} \big( \varphi_s(sg) - \varphi_s(g) \big) \ge \delta \qquad \text{for all } g \in \Gamma . $$ {#eq:flr-separation}
:::

::: proof
设$E$是由$\ell^1(\Gamma)$中全体族$u = (u_s)_{s \in K}$组成的赋范空间，范数为$\sum_s \lVert u_s \rVert_1$。设$C \subseteq E$是全体族$(s \cdot p - p)_{s \in K}$组成的集合，其中$p$是$\Gamma$上的概率。它是凸集。由假设，$C$中每个元素的范数都大于$\varepsilon$，所以$0$不在$\overline{C}$中。

由$\overline{C}$与$\{0\}$的严格分离（@thm:hahn-separation-strict），存在$E$上的连续线性泛函以及一个$\delta > 0$，使得该泛函在$C$上至少取到$\delta$。该泛函是各部分$u_s$上泛函之和。由@thm:bop-dual-ell1可知，这些泛函由有界函数$\varphi_s$给出，因此该泛函在$u$处的值为$\sum_s \sum_h \varphi_s(h) u_s(h)$。现在令$p$为集中在$g$处的点质量。那么$s \cdot p$就是集中在$sg$处的点质量，其值为@eq:flr-separation的左侧。
:::

::: proof
*@thm:flr-folner的证明。从 1 到 3。* 设$L$是一个 Banach 极限（@thm:hahn-banach-limit-exists）。设$m(\varphi)$为$L$在$\varphi$关于$F_1, F_2, \dots$的平均值序列处的取值。则$m$是线性的，$m(1) = 1$，并且对$\varphi \ge 0$，$m(\varphi) \ge 0$。$\varphi(sg)$在$g \in F_n$上的和等于$\varphi$在$sF_n$上的和。因此$L_s\varphi$和$\varphi$在$F_n$上的平均至多相差$\sup \lvert \varphi \rvert \cdot \lvert sF_n \triangle F_n \rvert / \lvert F_n \rvert \to 0$。Banach 极限对极限为$0$的序列取值为$0$，所以$m(L_s\varphi) = m(\varphi)$。

从3到4。设$m$为不变平均，并假设Reiter条件不成立。对@eq:flr-separation应用$m$。左边等于$\sum_s \big( m(L_s\varphi_s) - m(\varphi_s) \big) = 0$，右边等于$\delta > 0$。这产生矛盾。

从4到2。设$K$非空，并设$p$是满足$\sum_{s \in K} \lVert s \cdot p - p \rVert_1 < \varepsilon$的概率。对$t > 0$，令$F_t = \{ g : p(g) > t \}$。这个集合是有限的。数$p(g)$等于满足$g \in F_t$的$t > 0$所成集合的长度。所有项非负，因此可以交换求和与积分，得到$\int_0^\infty \lvert F_t \rvert \, dt = \sum_g p(g) = 1$。同样，$\lvert p(s^{-1}g) - p(g) \rvert$等于这样的$t$所成集合的长度：满足$g$恰好属于$sF_t$和$F_t$中的一个。所以
$$ \int_0^\infty \sum_{s \in K} \lvert sF_t \triangle F_t \rvert \, dt = \sum_{s \in K} \lVert s \cdot p - p \rVert_1 < \varepsilon = \int_0^\infty \varepsilon \lvert F_t \rvert \, dt . $$ {#eq:flr-layers}
因此 $\sum_s \lvert sF_t \triangle F_t \rvert < \varepsilon \lvert F_t \rvert$对某个 $t$成立，于是 $F_t$非空。

从2到1。把$\Gamma$写成有限集合的并集$K_1 \subseteq K_2 \subseteq \cdots$。令$F_n$为满足对$K_n$和$\varepsilon = \frac1n$成立的那个2的集合。每个$g$对一切充分大的$n$都属于$K_n$，因此@eq:flr-folner成立。
:::

如果$(F_n)$是一个Følner序列，那么集合$F_n^{-1}$在右侧步进时具有小边界。

::: check chk:flr-means
1. 设$m$是$\mathbb{Z}$上的不变平均。对于$3$的倍数构成的集合$A$，$m(\{0, 5\})$和$m(A)$是什么？
2. 找出两个在集合$\{0, 1, 2, \dots\}$上取不同值的$\mathbb{Z}$的不变平均。 （提示：使用两个Følner序列。）
:::
