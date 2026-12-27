---
title: 塔斯基二择一
---

如果一个群没有不变测度，就一定有某种东西在阻碍它。塔斯基证明了唯一的障碍是悖论分解。我们通过第 7.1 节的硬币来引出它。

## 婚配引理

设$X$和$Y$是集合，每个$x \in X$有一个邻居集$N(x) \subseteq Y$。对$K \subseteq X$，设$N(K)$是$x \in K$的所有$N(x)$的并集。若每个$x$想要两个自己的邻居，则对每个有限$K$，$|N(K)| \geq 2|K|$是必要的。该引理说这也是充分的，如@fig:amen-marriage所示。

::: lemma lem:amen-marriage (每点两名伙伴)
设所有集合$N(x)$有限，且对每个有限$K \subseteq X$有$|N(K)| \geq 2|K|$。则存在单射$\alpha, \beta \colon X \to Y$，其像两两不交，且对所有$x$有$\alpha(x), \beta(x) \in N(x)$。
:::

::: figure fig:amen-marriage {fig=g17-amen-marriage width=0.8}
有限情形的引理。上面四个点各有有限的邻居集，如下所示。点$x_1, x_2, x_3$共同有七个邻居，至少为$6$。粗线为每个点给出两名伙伴，且下面没有点被使用两次。
:::

::: proof
*一名伙伴。* 我们先证明：若对每个有限$K \subseteq X$有$|N(K)| \geq |K|$，则存在单射$\alpha$，使$\alpha(x) \in N(x)$。对有限$X$，这是 Hall 定理。我们对$|X|$作归纳证明。情形$|X| \leq 1$显然。

先设对每个非空$K \neq X$有$|N(K)| > |K|$。任取$x \in X$和$\alpha(x) \in N(x)$，并从其他所有邻居集中删去$\alpha(x)$。条件对$X \setminus \{ x \}$仍成立，再用归纳假设。

否则存在非空$K \neq X$，使$|N(K)| = |K|$。由归纳假设，$K$有到$N(K)$的映射$\alpha$。对$L \subseteq X \setminus K$，有
$$ |N(L) \setminus N(K)| = |N(L \cup K)| - |N(K)| \geq |L| + |K| - |K| = |L| . $$
所以$X \setminus K$连同邻居集$N(x) \setminus N(K)$满足条件，由归纳假设它有到$Y \setminus N(K)$的映射。两个映射合起来是单射。

*无限集。* 有限离散空间$N(x)$的乘积$\Pi$是紧的（@thm:tych-tychonoff）。它的点是满足$\alpha(x) \in N(x)$的映射$\alpha$。对有限$K \subseteq X$，在$K$上单射的点构成闭集$\Pi_K$，由有限情形知它非空。由于$\Pi_{K \cup L} \subseteq \Pi_K \cap \Pi_L$，这些集合中有限多个有公共点。所以全部都有，且该点在$X$上单射。

*两名伙伴。* 对$X \times \{ 1, 2 \}$用第一部分，取$N(x, i) = N(x)$。这样的配对组成的有限集$K'$位于集合$K \subseteq X$之上，且$|K'| \leq 2|K| \leq |N(K)| = |N(K')|$。对这些配对应用单射映射，得到$\alpha$和$\beta$。
:::

## 每枚硬币发给两人

::: theorem thm:amen-two-to-one (移动的硬币)
设$G$是有限生成群，配有$S$的词度量。则$G$不可均，当且仅当存在数$k$和映射$\varphi \colon G \to G$，对所有$y$有$d(y, \varphi(y)) \leq k$，且该映射每个值至少取两次。
:::

::: proof
*不可均给出映射。* 设$h = h(G, S) > 0$。由@lem:amen-thick，每个有限非空$F$满足$|N_1(F)| \geq (1 + h/|S|) |F|$。对$F$、$N_1(F)$、$N_2(F)$等依次使用，得到$|N_k(F)| \geq (1 + h/|S|)^k |F|$。取$k$，使$(1 + h/|S|)^k \geq 2$。与$x$距离至多为$k$的点集有限，我们把它作为$N(x)$。于是对每个有限非空$F$，$N(F) = N_k(F)$至少有$2|F|$个点。设$\alpha$和$\beta$是@lem:amen-marriage中取$X = Y = G$得到的映射。设$\varphi(\alpha(x)) = \varphi(\beta(x)) = x$，对所有不在两个像中的点$y$，设$\varphi(y) = y$。

一张地图给出一个边界。设$\varphi$如定理所述，且$F$有限且非空。集合$\varphi^{-1}(F)$至少有$2|F|$个点，且位于$N_k(F)$中。因此$|N_k(F) \setminus F| \geq |F|$，而@lem:amen-thick给出$|\partial F| \geq |F| / b(k)$。故得$h(G, S) \geq 1/b(k) > 0$。
:::

::: example ex:amen-two-to-one (自由群)
在$F_2$中，设$\varphi(1) = 1$，设$\varphi(y)$为去掉最后一个字母后的约化词$y$。每个点最多移动$1$。词$x \neq 1$是三个较长词$xs$的值，$1$是五个词的值。@fig:amen-two-to-one在每个顶点处标出两个箭头。因此$F_2$不可服从均值，证明得到$h \geq 1/b(1) = \frac15$。真正的值是$2$。
:::

::: figure fig:amen-two-to-one {fig=g17-amen-two-to-one width=0.8}
删去最后一个字母的映射。一条箭头从$y$指向$\varphi(y)$。每个顶点有两条粗箭头，这些足以证明定理。
:::

## 悖论群

::: definition def:amen-paradoxical (悖论群)
一个**悖论群**是群 $G$，其包含两两不相交的子集 $A_1, \dots, A_m, B_1, \dots, B_n$ 和元素 $g_1, \dots, g_m, h_1, \dots, h_n$，使得
$$ G = g_1A_1 \cup \dots \cup g_mA_m = h_1B_1 \cup \dots \cup h_nB_n . $$ {#eq:amen-paradox}
集合$A_i$和$B_j$是*部件*，共有$m + n$个。
:::

这是@def:riem-paradoxical所指的情形，作用于$G$在自身上的左作用。各部分不必覆盖$G$，移动后的部分可能重叠。

::: example ex:amen-pieces (四块)
对一个字母$s$，设$W(s)$是在$F_2$中以$s$开始的约化词组成的集合。集合$W(a)$、$W(a^{-1})$、$W(b)$和$W(b^{-1})$是两两不相交的四个集合。不以$a$开始的约化词$w$是$a \cdot a^{-1}w$，且$a^{-1}w$是约化词。所以
$$ F_2 = W(a) \cup a \, W(a^{-1}) = W(b) \cup b \, W(b^{-1}) , $$
且$F_2$是悖论的，有四个部分（@fig:amen-pieces）。词$1$不属于任何一部分。
:::

::: figure fig:amen-pieces {fig=g17-amen-pieces width=1.0}
$F_2$的四块。左边四个集合$W(s)$是树的四条分支。右边两条水平分支在$a$步$W(a^{-1})$之后覆盖整个群：被移动的分支就是所有不以$a$开头的元素。
:::

::: theorem thm:amen-tarski (塔斯基)
一个群不可约当且仅当它是悖论的。
:::

::: proof
一个悖论群不是可服从均值的。假设@eq:amen-paradox成立，且$\mu$是不变测度。则$1 = \mu(G) \leq \sum \mu(g_iA_i) = \sum \mu(A_i)$，同理$1 \leq \sum \mu(B_j)$。这些部分互不相交，因此$2 \leq \sum \mu(A_i) + \sum \mu(B_j) \leq \mu(G) = 1$，矛盾。

有限生成群。设$G$有限生成且不可服从均值，并设$\varphi$和$k$如@thm:amen-two-to-one所述。对每个$x$，选取两个不同的点$\alpha(x)$和$\beta(x)$，使得$\varphi(\alpha(x)) = \varphi(\beta(x)) = x$。则$\alpha(x) = xw$，其中$w \in B(k)$。因子$w$在右侧，而这些部分必须从左侧移动。所以我们取逆元。对$w \in B(k)$令
$$ A_w = \{ \alpha(x)^{-1} : x \in G, \ \alpha(x) = xw \} , \qquad B_w = \{ \beta(x)^{-1} : x \in G, \ \beta(x) = xw \} . $$
映射$\varphi$从$\alpha(x)$或$\beta(x)$恢复$x$。因此$\alpha$和$\beta$是单射的，而$\alpha(x) = \beta(x')$会给出$x = x'$，这是被排除的。所以这些集合两两不相交。由$\alpha(x)^{-1} = w^{-1}x^{-1}$可得$wA_w = \{ x^{-1} : \alpha(x) = xw \}$。每个$x$属于一个$w$，所以集合$wA_w$（$w \in B(k)$）覆盖$G$。集合$wB_w$也一样。

所有群。设$G$不是可服从均值的。由@prop:amen-local，它有一个不可服从均值的有限生成子群$H$。所以$H$是悖论的，其部分为$A_i, B_j \subseteq H$。选取集合$R$，使它在每个陪集$Hx$中恰有一个元素。则$G$的每个元素都可写成$yr$，其中$y \in H$和$r \in R$唯一。所以集合$A_iR$和$B_jR$互不相交。集合$g_iA_iR$覆盖$HR = G$，集合$h_jB_jR$也一样。
:::

所以对每个群，恰好存在下面两种情况之一：所有元素都保持的测度，或者一组有限的部分，能用一个群做出两个来。@prop:riem-paradox-no-measure证明了这两者互斥。新的内容是：两者之间没有别的可能。

::: check chk:amen-tarski
1. 设$\varphi$是$\mathbb{Z}$上的映射，满足$|\varphi(y) - y| \leq k$。直接证明有些值的原像至多有一个元素。
2. 在引理中，设$X = \{ 1, 2, 3, \dots \}$，设$N(1) = Y$为无限集，而对$x \geq 2$的集合$N(x)$是两两不相交的对，覆盖$Y$。哪一个假设不成立？结论是否成立？
3. 对一个界为$k$的映射，@thm:amen-tarski的证明最多给出多少个部分？
:::
