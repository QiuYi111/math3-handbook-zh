---
title: 仿射片段上的性质
---

## 通信引理

我们要说：若一个概形的环都具有某性质，则该概形具有相应性质，例如诺特或约化。一个概形有许多仿射开集。若某个覆盖的环都具有该性质，是否所有仿射开集的环都具有该性质？由**仿射通信引理**，只需两个条件：一个把性质传到更小的集合，一个把它传回来。

::: lemma lem:schm-communication (仿射通信)
设$P$是环的一个性质，它只依赖于环的同构类，且满足两个条件。

1. *向下。* 若$A$具有$P$，则对每个$f \in A$，$A_f$都具有$P$。
2. *向上。* 若$f_1, \dots, f_n \in A$生成理想$A$，且所有$A_{f_i}$都具有$P$，则$A$具有$P$。$n = 0$的情形说明零环具有$P$。

设$X$是概形，有一个仿射开覆盖$X = \bigcup_i U_i$，使得所有环$\mathcal{O}_X(U_i)$都具有$P$。则对每个仿射开集$V \subseteq X$，$\mathcal{O}_X(V)$都具有$P$。
:::

::: proof
设$V$是仿射开集，其环为$A$。对每个$x \in V$，选取$i$，使$x \in U_i$。由@prop:schm-basis的第3部分，存在开集$W$，使$x \in W \subseteq U_i \cap V$，且它在$U_i$和$V$中都是基本开集。所以对某个$f \in A$，有$W = V_f$，且$\mathcal{O}_X(W) = A_f$。同一个环是$\mathcal{O}_X(U_i)$在一个元素处的局部化。由条件1，它具有$P$。

这些集合$V_f$覆盖$V$，且$V$是准紧的（@prop:prsp-quasi-compact）。因此，对其中有限多个成立$V = V_{f_1} \cup \dots \cup V_{f_n}$。没有$A$中的素理想包含所有$f_i$，所以它们生成理想$A$。根据条件2，环$A$具有$P$。
:::

::: lean lem:schm-communication
:::

证明首先将这些部分变得很小，然后把有限多个部分拼合在一起（@fig:schm-communication）。

::: figure fig:schm-communication {fig=g13-schm-communication width=0.95}
两步。左：性质从集合$U_i$传到这样的小集合：它在某个$U_i$中是基本开集，也在$V$中是基本开集。右：有限多个小集合覆盖$V$，性质传到$V$。
:::

::: lemma lem:schm-examples (三个性质) {lean="none: the proof is long and is left to a later pass"}
@lem:schm-communication的条件适用于环$A$的这些性质：

1. $A$是诺特环；
2. $A$是约化的；
3. $A$是某个固定环$B$上的有限生成代数（考虑带$B$的同态的环，以及$B$-线性同构）。
:::

::: proof
*向下。* 诺特环的局部化仍是诺特环（@prop:lclz-noetherian）。若$(a/f^m)^r = 0$在$A_f$中且$r \ge 1$，则对某个$s \ge 1$，$f^sa^r = 0$在$A$中，所以$(f^sa)^r = 0$。若$A$是约化的，则$f^sa = 0$，且$a/f^m = 0$。若$A$在$B$上由$a_1, \dots, a_r$生成，则$A_f$由这些元素和$1/f$生成。

*向上。* 设$f_1, \dots, f_n$生成理想$A$。我们用到这样一个事实：若所有$M_{f_i}$都是$0$，则$A$-模$M$是$0$。每个素理想都含于某个$D(f_i)$中，所以$M$在每个素理想处的局部化都是$0$，由@prop:lclz-exact-local的第1部分得$M = 0$。对元素$a$，把这一结论用于模$Aa$：若在每个$A_{f_i}$中$a = 0$，则$a = 0$。

1. 设$I \subseteq A$是理想。每个$I_{f_i}$都由有限多个元素生成，且可取这些元素在$I$中。设$J \subseteq I$是由所有$i$对应的这些元素生成的理想。则对所有$i$有$J_{f_i} = I_{f_i}$，所以对所有$i$有$(I/J)_{f_i} = 0$，且$I = J$。
2. 若$a^r = 0$在$A$中，则$a = 0$在每一个$A_{f_i}$中。所以$a = 0$。
3. 设$A_{f_i}$在$B$上由有限多个分式生成，分式的分子为$a_{ij} \in A$，分母是$f_i$的幂。记$1 = \sum_i c_if_i$。设$A' \subseteq A$是由所有$a_{ij}$、所有$f_i$和所有$c_i$生成的$B$-子代数。则$A'_{f_i} = A_{f_i}$。$f_i$生成$A'$中的理想$A'$，且$A'$-模$A/A'$在每个局部化中都是$0$。所以$A = A'$。
:::

## 约化概形与诺特概形

::: definition def:schm-reduced (约化概形与诺特概形)
设$X$是一个概形。

- 若对每个仿射开集$U$，环$\mathcal{O}_X(U)$都是约化环，则$X$是**约化概形**。
- 若对每个仿射开集$U$，环$\mathcal{O}_X(U)$都是诺特环，则$X$是*局部诺特的*。如果它还是拟紧的，它就是**诺特概形**。
:::

::: lean def:schm-reduced
:::

由这两个引理可知，只需检查一个仿射开覆盖中的环。若$X$是约化的，则对所有开集$U$，环$\mathcal{O}_X(U)$都是约化的，因为在每个仿射片段上为$0$的函数必为$0$。对诺特环，类似的命题不成立：存在诺特概形$X$，但环$\Gamma(X, \mathcal{O}_X)$不是诺特环。取$\operatorname{Spec} k[x, y, \varepsilon]/(\varepsilon^2, y\varepsilon)$去掉点$(x, y, \varepsilon)$，即得$D(x) \cup D(y)$。在$D(y)$上，有$\varepsilon = 0$。所以整体函数环是$k[x, y] \oplus \varepsilon k[x, 1/x]$。它的理想$\varepsilon k[x, 1/x]$不是有限生成的，因为$y$和$\varepsilon$在它上面分别等于$0$，且$k[x, 1/x]$不是有限生成的$k[x]$-模。

诺特概形是有限多个诺特环的谱的并，所以其空间是诺特空间（@prop:prsp-noetherian-space）。特别地，它的每个开集都是拟紧的，且它有有限多个不可约分支（@thm:prsp-components）。

::: example ex:schm-nonreduced (一些概形的性质)
1. $\mathbb{P}^n_A$是诺特环当且仅当$A$是诺特环，且是约化环当且仅当$A$是约化环。其$n + 1$个部分具有定义在$A$上的多项式环。
2. $\operatorname{Spec} k[x, y]/(y^2)$是诺特概形，但不是约化概形。其空间是一条直线，它上面的函数$y$在每个点处的值都是$0$。
3. 无限多个$\operatorname{Spec} k$的不相交并是局部诺特的，但不是诺特的。
:::

## 整概形

::: definition def:schm-integral (整概形)
一个方案$X$是**整数方案**，当且仅当它非空，且对每一个非空开集$U \subseteq X$，$\mathcal{O}_X(U)$都是整环。
:::

::: lean def:schm-integral
:::

这个条件不属于@lem:schm-communication那一类。概形$\operatorname{Spec}(k \times k)$是两个$\operatorname{Spec} k$的并，而$k \times k$不是整环。下一个结果显示还缺什么（@fig:schm-integral）。

::: proposition prop:schm-integral (整概形就是约化且不可约的概形)
概形$X$是整概形，当且仅当它是约化的，且其空间不可约。特别地，$\operatorname{Spec} A$是整概形，当且仅当$A$是整环。
:::

::: proof
设$X$是整概形。整环是约化环，所以$X$是约化的。若$X$不可约，则存在两个不相交的非空开集$U$和$V$，因为$X \ne \varnothing$。由层的条件，得$\mathcal{O}_X(U \cup V) = \mathcal{O}_X(U) \times \mathcal{O}_X(V)$。这是两个非零环的乘积，所以不是整环，矛盾。

反过来，设$X$是约化的且不可约的，且$U \ne \varnothing$是开集。则$U$含有某点，且$\mathcal{O}_X(U) \ne 0$。设$f, g \in \mathcal{O}_X(U)$满足$fg = 0$。则$U_f \cap U_g = U_{fg} = \varnothing$（@prop:lrs-invertible）。不可约空间$X$中的开集$U_f$和$U_g$不交，所以其中一个是空集；不妨设$U_f$为空。在每个仿射开集$W \subseteq U$上，函数$f$属于$\mathcal{O}_X(W)$的每个素理想。因此它在该处幂零（@thm:prsp-nilradical）；又因为$X$是约化的，故它为$0$。因此$f = 0$。

空间$\operatorname{Spec} A$不可约当且仅当$A$恰好有一个极小素理想（@cor:prsp-minimal-components）。若$A$也是约化的，则所有素理想的交集为$0$，因此该素理想是$0$，且$A$是一个整环。反之，一个整环是约化且具有唯一的极小素理想$0$。
:::

::: lean prop:schm-integral
:::

::: figure fig:schm-integral {fig=g13-schm-integral width=0.95}
域$k$上的四个概形。抛物线是整概形。由$xy = 0$给出的两条坐标轴组成的概形是约化的但可约。由$y^2 = 0$给出的直线不可约，且有一个幂零函数。概形$xy^2 = 0$两者都不是：它有两个分支，其中一个有厚度。
:::

## 函数域

若$X$是整概形，则它有唯一的泛点$\eta$，其闭包为$X$（@prop:schm-generic），且$\eta$属于每个非空开集。

::: proposition prop:schm-function-field (函数域) {lean="none: this library has not stated that the stalk is a field and the field of fractions of each affine open set"}
设$X$是整概形，泛点为$\eta$。茎$K(X) = \mathcal{O}_{X,\eta}$是一个域。对每个非空仿射开集$U$，它都是$\mathcal{O}_X(U)$的分式域。对每个非空开集$U$，同态$\mathcal{O}_X(U) \to K(X)$都是单射。对非空开集$V \subseteq U$，限制映射$\mathcal{O}_X(U) \to \mathcal{O}_X(V)$都是单射。
:::

::: proof
若$U$是仿射的，且环为整环$A = \mathcal{O}_X(U)$，则$\eta$是$U$的泛点$(0)$，而茎是$A_{(0)}$，即分式域。所以$A \to K(X)$是单射。设$U$是开集，且$f \in \mathcal{O}_X(U)$在$K(X)$中映到$0$。则$f$在$U$的每个非空仿射开集上都为$0$，所以$f = 0$。到$K(X)$的同态通过$\mathcal{O}_X(V)$分解，所以限制映射是单射。
:::

域 $K(X)$是**积分方案的函数域**。该命题说明，$X$的所有开集上的函数都属于同一个域，且限制只是改变了定义域的名称。对于定义在$k$上不可约变种的方案，其函数域即为G7的函数域，因为两者都是仿射片环的分式域。

::: example ex:schm-function-field (算术平面)
该方案$\operatorname{Spec}\mathbb{Z}[t]$是整的，其函数域是域$\mathbb{Q}(t)$。开子方案$U_0$是$\mathbb{P}^1_{\mathbb{Z}}$的一部分，因此$K(\mathbb{P}^1_{\mathbb{Z}}) = \mathbb{Q}(t)$也是如此。方案$\operatorname{Spec}\mathbb{Z}$的函数域是$\mathbb{Q}$。有理数是定义在$\operatorname{Spec}\mathbb{Z}$某个开部分上的函数：数$3/5$是在$D(5)$上的一个函数。
:::

::: check chk:schm-local-properties
1. 哪些条件不符合@lem:schm-communication中的“$A$是整环”这一性质？
2. 「$A$最多有$10$个素理想」这一性质，是否同时满足两个条件？
3. 有两个原点的直线是整概形吗？它的函数域是什么？
4. 判断$\operatorname{Spec}\mathbb{Z}/12$和$\operatorname{Spec}\mathbb{Z}/8$是否为既约的、不可约的或整的。
:::
