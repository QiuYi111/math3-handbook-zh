---
title: 概形上的簇
---

## 一个域上的方案

本节中，$k$是代数闭域，与 G7 相同。一个$k$-概形$Y \to \operatorname{Spec} k$的结构，等同于同态$k \to \Gamma(Y, \mathcal{O}_Y)$（@thm:aff-adjunction）。于是所有环$\mathcal{O}_Y(U)$都是$k$-代数。一个态射是$k$-态射，当且仅当函数的拉回是$k$-线性的。我们说$Y$*在$k$上有限型*，是指它可表示为有限个仿射开集的并，且这些开集对应的环是有限生成的$k$-代数。根据@lem:schm-communication和@lem:schm-examples的第3部分，每个仿射开集都有这样的环。第四章讨论$k$以外的基域，第五章讨论一般基上的有限型概形。

G7 中的预簇是一个带有函数的空间，它是有限多个仿射开子集的并（@def:vspc-prevariety）。它可以是可约的，也不必是分离的：带两个原点的直线就是一例。G7 中的仿射簇是它在$k^n$中的点集，它也可以是可约的。其概形对每个不可约闭子集各有一个点（@fig:schm-variety）。

::: figure fig:schm-variety {fig=g13-schm-variety width=0.95}
G7 的曲线$y^2 = x^3 + x^2$及其方案。左图：坐标在$k$中的点。右图：方案中的点与闭点相同，并多出一个点$\eta$，其闭包是整个曲线。
:::

对于一个$k$-方案$Y$，设$Y_0 \subseteq Y$为闭点的集合，配备子集的拓扑。对一个开集$U \subseteq Y$，定义$U_0 = U \cap Y_0$。

::: lemma lem:schm-closed-points (闭点) {lean="none: the proof is long and is left to a later pass"}
设$Y$是定义在$k$上的$k$型有限型方案。

1. 对$y \in Y$以及满足$y \in U$的仿射开集$U$，以下等价：$y$在$Y$中闭；$y$在$U$中闭；同态$k \to \kappa(y)$是同构。因此，$Y_0$就是$k$-态射$\operatorname{Spec} k \to Y$的集合$Y(k)$。
2. 每一个非空的开集与闭集在$Y$中的交集都包含$Y_0$中的一个点。因此，$U \mapsto U_0$是将$Y$的开集映射到$Y_0$的开集的双射。它保持并、交以及包含关系。
:::

::: proof
1. 如果$y$在$Y$中闭合，则它在$U$中也闭合。如果$y$在$U = \operatorname{Spec} A$中闭合，则它是$A$的一个极大理想，并且由@prop:nlst-residue-fields可知$\kappa(y) = k$。现在设$k \to \kappa(y)$是一个同构，且设$V = \operatorname{Spec} C$是包含$y$的任意一个仿射开集。对于$y$中的素理想$\mathfrak{p}$，有$k \subseteq C/\mathfrak{p} \subseteq \kappa(y) = k$。因此$C/\mathfrak{p}$是一个域，且$y$在$V$中闭合。仿射开集覆盖了$Y$，所以$y$在$Y$中闭合。由@prop:schm-points可知，一个$k$-态射$\operatorname{Spec} k \to Y$是一个点$y$及其一个$k$-线性同态$\kappa(y) \to k$。这样的同态是双射，因此它是$k \to \kappa(y)$的逆。
2. 设$U$是开集，$Z$是闭集且满足$U \cap Z \ne \varnothing$。选取一个仿射开集$V \subseteq U$，使其与$Z$相交。非空闭集$Z \cap V$属于$V$，包含$V$的一个闭点，且由第1部分可知，它在$Y$中是闭集。若$U$和$U'$是开集且满足$U \not\subseteq U'$，则$U \cap (Y \setminus U')$在$Y_0$中有某点，因此$U_0 \not\subseteq U'_0$成立。所以该映射是单射的。它也是满射的，这是由$Y_0$的拓扑定义决定的。
:::

## 等价关系

一个函数$f \in \mathcal{O}_Y(U)$在每一个$y \in U_0$处都有值$f(y) \in \kappa(y) = k$。因此它定义了一个函数$f_0 : U_0 \to k$。设$\mathcal{O}_{Y_0}(U_0)$为所有这些函数的集合。

::: theorem thm:schm-varieties (预概型是约化方案) {lean="none: the statement compares with the prevarieties of G7, a link that is left to a later pass"}
设$k$是一个代数闭域。

1. 对$k$上有限型的每个约化$k$-概形$Y$，具有函数$f_0$的空间$Y_0$是预簇，且对每个开集$U$，$\mathcal{O}_Y(U) \to \mathcal{O}_{Y_0}(U_0)$是同构。若$Y = \operatorname{Spec} A$，则$Y_0$是以$A$为环的仿射簇。
2. 函子$Y \mapsto Y_0$将有限型$k$-概形范畴（在$k$上，带$k$-态射）等价于$k$上的预流形范畴。
3. 对于$Y$如第1部分所述，$Y$是整除当且仅当$Y_0$是不可约的。
:::

::: proof
函数由其取值决定。设 $f \in \mathcal{O}_Y(U)$ 且 $f_0 = 0$。开集 $U_f$ 中不含 $Y_0$ 的任何点，因此为空集，由 @lem:schm-closed-points 得出。如同证明 @prop:schm-integral 一样，$f$ 在每个仿射开集上是幂零的，所以 $f = 0$，因为 $Y$ 是约化环。

*第一部分.* 我们检验@def:vspc-space的条件。限制是明确的，常数来自$k$。设$U = \bigcup_i U_i$，并设$h : U_0 \to k$是在$(U_i)_0$上给定的函数，由$f_i \in \mathcal{O}_Y(U_i)$给出。则$f_i$与$f_j$在$U_i \cap U_j$上取值相同，因此在该处相等，并可拼接成$f \in \mathcal{O}_Y(U)$，通过$f_0 = h$。对于$f \in \mathcal{O}_Y(U)$，集合中$f_0 \ne 0$为$(U_f)_0$。它是开集，且$1/f \in \mathcal{O}_Y(U_f)$。

设$U = \operatorname{Spec} A$是$Y$中的仿射开集。那么$A$是约化仿射代数。由@thm:vspc-affine的第3部分，它的仿射簇以$A$的极大理想为点，其拓扑来自$\operatorname{Spec} A$，并取相同的值$f(y)$。一个函数是正则的，当且仅当它在每一点附近都形如商$a/h$，其中$h$在该点非零；$f_0$也满足这一点（@thm:aff-structure-sheaf）。所以，$U_0$就是这个仿射簇。有限多个这样的集合覆盖$Y_0$，因此它是预簇。

*函子。* 设 $g : Y \to Z$ 为 $k$-型态且 $y \in Y_0$。$k$-线性同态 $\kappa(g(y)) \to \kappa(y) = k$ 是单射，因此 $\kappa(g(y)) = k$ 且 $g(y) \in Z_0$。对于在 $g(y)$ 附近的一个函数 $f$，$g^\flat(f)$ 在 $y$ 处的值为 $f(g(y))$（@prop:lrs-vanish）。所以限制 $g_0 : Y_0 \to Z_0$ 是空间上的函数态射。

*完全忠实、仿射目标。* 设 $Z = \operatorname{Spec} C$。由 @thm:aff-adjunction可知，$k$-态射 $Y \to Z$是 $k$-代数的同态 $C \to \Gamma(Y, \mathcal{O}_Y)$。由 @prop:vspc-to-affine可知，态射 $Y_0 \to Z_0$是 $k$-代数的同态 $C \to \mathcal{O}_{Y_0}(Y_0)$。两个右边的环相等，且两个双射均由函数的拉回给出。因此 $g \mapsto g_0$是双射。

*满忠实，一般目标。* 设$Z$被仿射开集$W_j$覆盖，设$\gamma : Y_0 \to Z_0$是一个态射。设$V_j \subseteq Y$是满足$(V_j)_0 = \gamma^{-1}((W_j)_0)$的开集。由@lem:schm-closed-points，这些集合$V_j$覆盖$Y$。概形$Y$是诺特的，所以它的开子概形也约化且是有限型的。若$g_0 = \gamma$，则$g^{-1}(W_j) = V_j$，因为两者有相同的闭点。由仿射情形，恰有一个$k$-态射$g_j : V_j \to W_j$满足在$(V_j)_0$上$(g_j)_0 = \gamma$。所以$g$唯一；如果这些$g_j$在重叠处一致，它就存在。设$W \subseteq W_i \cap W_j$是仿射开集。在$g_i$与$g_j$下$W$的原像在$V_i \cap V_j$中有相同的闭点，所以在那里相等，并且由仿射情形，在它们上$g_i = g_j$。这样的集合覆盖$V_i \cap V_j$。由@prop:lrs-glue-morphisms，这些$g_j$粘成$g$，满足$g_0 = \gamma$。

每一个预概形都存在。设$P = P_1 \cup \dots \cup P_r$是一个预概形，其仿射开集为$P_i$，且设$Y_i = \operatorname{Spec} k[P_i]$。由第1部分可知，$(Y_i)_0 = P_i$。设$U_{ij} \subseteq Y_i$是具有$(U_{ij})_0 = P_i \cap P_j$的开集。$P_i \cap P_j$的恒等映射恰好来自一个同构$\varphi_{ij} : U_{ij} \to U_{ji}$。上合条件在闭点上成立，因此在@lem:schm-closed-points下由映射的唯一性成立。由@thm:schm-glue可得一个$k$-概形$Y$。它既是约化又是有限型的。包含关系$P_i \to P$粘合为一个同构$Y_0 \to P$。因此该函子由@thm:eqv-criterion构成等价。

*第三部分.* 一个空间是不可约的，当且仅当它非空，且任意两个非空开子集总有交集。由@lem:schm-closed-points可知，这等价于对$Y$成立当且仅当对$Y_0$成立。现在使用@prop:schm-integral。
:::

所以我们用它的方案代替预流形时，并不会损失任何内容。方案具有预流形（G7）所排除的两种特性：幂零函数和非代数闭域的域。交集体现了第一种情况。在G7中，抛物线$y = x^2$与直线$y = 0$仅在一个点相交。作为方案，它们在$\operatorname{Spec} k[x]/(x^2)$处相交，这一点记住了它们是相切的。第四章通过纤维积构造了这样的交点。

::: pitfall pit:schm-k-structure (该场必须起作用)
该定理涉及$k$-态射。复共轭给出一个方案$\operatorname{Spec}\mathbb{C} \to \operatorname{Spec}\mathbb{C}$的同构，但它不是$\mathbb{C}$-态射，也不是变种（@rem:lrs-linear）上的态射。两个变种可能有同构的方案，但仍不互为$k$上的同构；我们不证明这一点。
:::

::: check chk:schm-varieties
1. $\operatorname{Spec} k[x, y]$中的哪些点在$\mathbb{A}^2$中缺失？
2. 设$Y$是$\mathbb{P}^1$在$k$上的方案。它的点是什么？
3. 为何需要$Y$被化简，以保证$\mathcal{O}_Y(U) \to \mathcal{O}_{Y_0}(U_0)$的单射性？请给出一个例子。
4. 哪一个预概形属于$\operatorname{Spec} k[x, y]/(xy)$？它的概形是整的吗？
:::
