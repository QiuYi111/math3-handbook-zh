---
title: 扎里斯基拓扑
---

在直线$\mathbb{C}$上，多项式的零点集是有限集或整条直线。在$\operatorname{Spec} A$中，元素的零点集起着同样的作用。它们构成某个拓扑的闭集，我们只需简单讲讲拓扑。

集合 $X$ 上的拓扑是 $X$ 的一族子集，称为闭集，满足三条规则。集合 $\emptyset$ 和 $X$ 是闭集。任意多个闭集的交集是闭集。两个闭集的并是闭集。闭集的补集是开集。子集 $Y$ 的闭包是包含 $Y$ 的所有闭集的交，即包含 $Y$ 的最小闭集。子集 $Y$ 是稠密的，如果它的闭包是 $X$。两个这样的空间之间的映射 $g : X \to X'$ 是连续的，如果每个闭集的原像都是闭集。子集 $Y$ 是 $X$ 的子集，它有自己的拓扑，其闭集是满足$F$在 $X$ 中为闭集的那些集合 $Y \cap F$。第 1.8 节把这些词与 G1 联系起来。

对于环$A$的子集$S$，定义
$$ V(S) = \{ \mathfrak{p} \in \operatorname{Spec} A : S \subseteq \mathfrak{p} \} , $$ {#eq:prsp-zero-set}
由所有使 $S$ 中每个元素都在该点消失的点组成的集合。如果 $I$ 是由 $S$ 生成的理想，那么 $V(S) = V(I)$，因为素理想包含 $S$ 当且仅当它包含 $I$。并且 $V(I) = V(\operatorname{rad}(I))$，因为包含 $I$ 的素理想包含每个满足 $f^n \in I$ 的 $f$。

::: proposition prop:prsp-closed-sets (集合 V(I) 的规则)
设$A$是一个环。

1. $V(0) = \operatorname{Spec} A$ 和 $V(1) = \emptyset$。
2. 对于每一个理想族 $(I_j)_{j \in J}$，$V\bigl(\sum_j I_j\bigr) = \bigcap_j V(I_j)$。
3. 对于两个理想 $I$ 和 $I'$，$V(II') = V(I \cap I') = V(I) \cup V(I')$。
4. 如果 $I \subseteq I'$，那么 $V(I') \subseteq V(I)$。
:::

::: lean prop:prsp-closed-sets
:::

证明是@exr:prsp-closed-sets。规则3需要一个素数：如果$\mathfrak{p}$包含$II'$但不包含$I$，则取$a \in I$与$a \notin \mathfrak{p}$。于是对每个$b \in I'$都有$ab \in \mathfrak{p}$，所以$I' \subseteq \mathfrak{p}$。

::: definition def:prsp-zariski (扎里斯基拓扑)
$\operatorname{Spec} A$上的**Zariski 拓扑**，就是以$V(I)$为闭集的拓扑，其中$I$是$A$的理想。
:::

::: lean def:prsp-zariski
:::

@prop:prsp-closed-sets的规则1至3说明这些集合满足拓扑的三条规则。从现在开始，$\operatorname{Spec} A$表示在此拓扑下的素数集合。

::: example ex:prsp-spec-z-closed ($\operatorname{Spec}\mathbb{Z}$的闭集)
每一个理想都是$\mathbb{Z}$的$(n)$，对应某个$n \ge 0$。对于$n \ge 1$，$V(n)$是有限个素数$(p)$的集合，满足$p$整除$n$，且$V(1) = \emptyset$。而$V(0)$是整个空间。因此，$\operatorname{Spec}\mathbb{Z}$的闭集是整个空间以及所有非零素数的有限集合。点$(0)$不在任何闭集（除了整个空间）中，所以每个非空开集都包含它。在@fig:prsp-spec-z中，这正是$(0)$被画成沿直线展开的原因。同样的情形也适用于$\operatorname{Spec}\mathbb{C}[x]$，其闭集是点集$(x - a)$的有限集合。
:::

## 基本开集

$V(f)$的补集是$f$不为零的点的集合。
$$ D(f) = \{ \mathfrak{p} \in \operatorname{Spec} A : f \notin \mathfrak{p} \} . $$ {#eq:prsp-basic-open}
这些集合是开集，且每一个开集都是它们的并集：$V(I)$的补集是$D(f)$在$f \in I$上的并集，根据规则2。由于一个素理想包含$fg$当且仅当它包含$f$或$g$，
$$ D(f) \cap D(g) = D(fg) . $$ {#eq:prsp-basic-meet}
所以集合$D(f)$构成拓扑的一个基，且在有限交下封闭。我们称它们为基本开集。其中两个很容易识别。由@thm:prsp-nilradical知，$D(f) = \emptyset$当且仅当$f$是幂零元。而$D(f) = \operatorname{Spec} A$当且仅当$f$不在任何极大理想中，即当且仅当$f$是单位（A4，@cor:rquo-nonunit-maximal）。

实平面上展示的是$\operatorname{Spec}\mathbb{R}[x, y]$的一部分，其中包含$(x - a, y - b)$作为$(a, b) \in \mathbb{R}^2$的最大理想。@fig:prsp-closed-sets和@fig:prsp-basic-open在此部分画出了闭集和基本开集。第1.5节提醒读者不要从这样的图中过度解读。

::: figure fig:prsp-closed-sets {fig=a7-prsp-closed-sets width=0.95}
三个闭合的$\operatorname{Spec}\mathbb{R}[x, y]$，由它们的实点绘制，带有$f = x^2 + y^2 - 1$和$g = x - y$。左图：$V(fg) = V(f) \cup V(g)$，圆与直线。中图：$V(f, g) = V(f) \cap V(g)$，两个点$\pm(1/\sqrt{2}, 1/\sqrt{2})$。右图：$V(f^2) = V(f)$，圆再次出现。
:::

::: figure fig:prsp-basic-open {fig=a7-prsp-basic-open width=0.9}
$\operatorname{Spec}\mathbb{R}[x, y]$的基本开集，以实点绘制，见$f = x^2 + y^2 - 1$。左图：$D(f)$，平面去掉圆。右图：$D(xf) = D(x) \cap D(f)$，也去掉了直线$x = 0$。
:::

整个空间具有一个有限性性质，$\mathbb{R}^n$中的紧集也具有这一性质。

::: proposition prop:prsp-quasi-compact (谱是准紧致的)
每一个由开集构成的$\operatorname{Spec} A$的覆盖，都具有有限子覆盖。
:::

::: proof
首先设覆盖由基本开集构成，$\operatorname{Spec} A = \bigcup_{j \in J} D(f_j)$。然后$\bigcap_j V(f_j) = \emptyset$，由规则2可知，这等于$V(I)$，对于由$I$生成的理想$f_j$。一个真理想包含于一个极大理想（A4，@prop:rquo-maximal-exists），它是$V(I)$的一个点。因此$I = A$，且
$$ 1 = a_1 f_{j_1} + \dots + a_n f_{j_n} $$
对于某些 $a_i \in A$ 和 $j_1, \dots, j_n \in J$。则 $f_{j_i}$ 生成 $A$，所以 $V(f_{j_1}) \cap \dots \cap V(f_{j_n}) = \emptyset$，且集合 $D(f_{j_1}), \dots, D(f_{j_n})$ 覆盖 $\operatorname{Spec} A$。

现在设$(U_j)$为任意一个开覆盖。每个$U_j$都是基本开集的并，所有这些基本开集共同覆盖$\operatorname{Spec} A$。由第一部分可知，其中有限多个足以覆盖它。每个基本开集都包含于某个$U_j$中，而这有限多个$U_j$覆盖了$\operatorname{Spec} A$。
:::

::: lean prop:prsp-quasi-compact
:::

我们说$\operatorname{Spec} A$是准紧的，因为许多书籍仍将“紧”字保留给豪斯多夫空间（第1.8节）。每个基本开集$D(f)$也是准紧的（@exr:prsp-basic-open）。

## 谱的映射

一个环映射给出另一个方向的谱映射。

::: proposition prop:prsp-functorial (环同态给出一个连续映射)
设$\varphi : A \to B$为环同态，对$\mathfrak{q} \in \operatorname{Spec} B$定义$\varphi^*(\mathfrak{q}) = \varphi^{-1}(\mathfrak{q})$。

1. 映射$\varphi^* : \operatorname{Spec} B \to \operatorname{Spec} A$是连续的。对每一个理想$I$和每一个$f \in A$，
$$ (\varphi^*)^{-1}(V(I)) = V(\varphi(I)B) , \qquad (\varphi^*)^{-1}(D(f)) = D(\varphi(f)) . $$
2. 对于理想$I$的$A$及商映射$\pi : A \to A/I$，映射$\pi^*$是从$\operatorname{Spec}(A/I)$到$\operatorname{Spec} A$中闭集$V(I)$的同胚，该闭集带有子集拓扑。
:::

::: proof
素理想的预像仍是素理想（A4，@exr:rquo-preimage-prime），所以$\varphi^*$是谱之间的映射。对$B$的素理想$\mathfrak{q}$，$I \subseteq \varphi^{-1}(\mathfrak{q})$当且仅当$\varphi(I) \subseteq \mathfrak{q}$。由于$\mathfrak{q}$是理想，这等价于理想$\varphi(I)B$包含于$\mathfrak{q}$。这是第一个等式。第二个等式成立，因为$f \notin \varphi^{-1}(\mathfrak{q})$当且仅当$\varphi(f) \notin \mathfrak{q}$。每个闭集的预像都是闭集，所以$\varphi^*$是连续的。

第二部分中，@cor:prsp-radical-primes的证明表明$\mathfrak{q} \mapsto \pi^{-1}(\mathfrak{q})$是从$\operatorname{Spec}(A/I)$到$V(I)$的双射。它由第一部分可知是连续的。$\operatorname{Spec}(A/I)$中的闭集对应于理想$J \supseteq I$的$V(J/I)$，根据对应定理。其像集是包含$J$的素理想集合，即$V(J) = V(I) \cap V(J)$。因此，该双射将闭集映为$V(I)$中的闭集，是一个同胚。
:::

::: lean prop:prsp-functorial
:::

除了第1.1节中的$\mathbb{Z} \to \mathbb{Q}$之外，这里还有两个谱的映射。

- 商映射$\mathbb{Z} \to \mathbb{Z}/12$把$\operatorname{Spec}\mathbb{Z}/12$与$\operatorname{Spec}\mathbb{Z}$的闭集$V(12) = \{(2), (3)\}$等同起来。
- 包含映射$\mathbb{Z} \to \mathbb{Z}[x]$把素理想$P$映到$P \cap \mathbb{Z}$。由于$(p)$是极大的，$P \cap \mathbb{Z} = (p)$当且仅当$P \in V(p)$。所以$(p)$上的纤维是$V(p)$，第二部分把它等同于$\operatorname{Spec}\mathbb{F}_p[x]$。这是@fig:prsp-opening的竖直直线。

::: check chk:prsp-zariski
1. 在$\operatorname{Spec}\mathbb{C}[x]$中找出$V(x^2 - 1)$，并将$D(x^2 - 1)$写成一个有限集的补集。
2. 在$\operatorname{Spec}\mathbb{Z}$中，$\{(0)\}$是开集吗？非零素数的集合是开集吗？
3. 证明对每一个$f \in A$都成立$D(f) = D(f^2)$。
4. 求$\operatorname{Spec}\mathbb{Z}[x] \to \operatorname{Spec}\mathbb{Z}$在点$(5, x - 2)$和$(x^2 + 1)$上的像。
:::
