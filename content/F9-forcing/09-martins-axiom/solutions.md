---
title: 答案与解法
---

## 自我检测

::: answer chk:itma-opening
1. 在这三个点周围各加上一个长度为$\frac{1}{16}$的区间，例如在$2$周围加上$(2 - \frac{1}{32}, 2 + \frac{1}{32})$。总长度是$\frac{3}{4} + \frac{3}{16} = \frac{15}{16} < 1$。
2. 设$p_n = (0, 1 - 2^{-n})$（$n \ge 1$），并设$p_0 = \emptyset$。任何下界都包含整个区间$(0, 1)$，所以它的总长度至少是$1$。
3. 对于给定的$g$，函数$g + 1$在每一点上都严格大于$g$。（存疑，原文似有误）
4. 没有三个。在连续统假设下，$\aleph_1$是连续统的基数。所以我们可以取所有实数、所有单点集和所有函数。
:::

::: answer chk:itma-axiom
1. 用在说明$g = \bigcup G$是一个函数的论证中。$G$中的两个条件有一个公共扩张，所以它们不会在同一点给出两个值。
2. 由@prop:itma-bounds的第3部分，它至少是$\aleph_6$。
3. $\mathbb{Q}$是$\mathbb{P}$的子集，所以无论有多少个稠密集，它都是可数的。对于可数的$\mathbb{P}$，这个引理没有新内容，因为我们可以取$\mathbb{Q} = \mathbb{P}$。
4. 是的。设$a$是其中一个不相容条件。它除了自身以外没有扩张，所以每个稠密集都包含$a$。滤子$\{a, \mathbb{1}\}$与所有这些稠密集相交。这个偏序集不具有ccc，所以这样的滤子并不一定需要ccc。
:::

::: answer chk:itma-category-measure
1. 端点为有理数的无穷区间列表有不可数多个。所以可能出现这样的情况：$\aleph_1$个条件中没有任何两个有相同的覆盖。
2. 各个$N_\xi$的并集可以是稠密的，例如当它们是满足$q \in \mathbb{Q}$的集合$\{q\}$时。这时没有任何非空开集能避开它们全部。在证明中，一个包含$U$且满足$B_m \subseteq U$的条件，无法保证避开一个与$B_m$相交的$N_\xi$。
3. 第一、第三和第四条为真。对第四条，每个开区间都有$2^{\aleph_0} > \kappa$个点。第二条可能为假：$X$可能包含$\mathbb{Q}$。
4. 这时我们只知道，这两段剩余部分合起来短于$2 (\varepsilon - \ell)$。而和$\ell + 2 (\varepsilon - \ell)$大于$\varepsilon$。
:::

::: answer chk:itma-consequences
1. 第一对不相容。一个公共扩张$(s, F)$会满足$4 \in s$，但$4 \in B_0$不在$\{1\}$中。第二对相容，$(\{1, 3\}, \{B_0\})$是它们的公共扩张。
2. 第一个差异出现在$k = 3$处。所以有$k + 1 = 4$个公共元素：$\emptyset$、$0$、$00$和$001$。
3. （证明$D_\alpha$是稠密的时。）在非正规树中，一个节点在更高的层上可能没有任何节点位于它上方。
4. 不。满足$\alpha < \omega_1$的条件$\{(0, \alpha)\}$两两不相容。这个偏序集不具有ccc。
:::

::: answer chk:itma-two-step
1. 只有$(p, \check{a}_0)$。条件$p$不能决定$a_1$是否在第二个偏序集中，并且它迫使$a_2$不在其中。
2. 不。一个公共扩张$(r, \dot{q})$会迫使$\dot{q}$同时低于$a_0$和$a_1$。这两个元素属于不同的分支，没有任何元素同时低于二者。
3. 在@lem:itma-often中，它给出$\beta$；以及在“$K$在$M[G]$中是不可数的”这一步中，因为ccc保持$\omega_1$。
4. 否则这些对会构成一个真类。在$M[G]$中，偏序集的一个元素有真类多个名字。
:::

::: answer chk:itma-iteration
1. $\operatorname{supp}(p) = \{0, 5\}$。限制$p \restriction 5$在$0$处的取值是$\check{s}$（其中$s = \{(3, 1)\}$），在$1, 2, 3, 4$处取值是最大元。
2. 在选取满足$R \subseteq \beta$的$\beta < \alpha$时。若$\alpha = \beta' + 1$，则$\beta'$可以在$R$中。
3. 当$\kappa = \omega$时，可数多个有限支撑的并$S$可能等于整个$\omega$，所以它不一定有界。在长度为$\omega$的@ex:itma-cohen-iteration中，取这样的实数：它的第$n$项是第$n$个Cohen实数的第一项。这个实数不在任何模型$M[G_n]$中。
4. 两个函数在$\beta$上一致。对$\beta \le \gamma < \alpha$，有$\gamma \notin \operatorname{supp}(p)$，所以$p(\gamma) = \dot{\mathbb{1}}_\gamma$。这正是$i_{\beta\alpha}(p \restriction \beta)$在$\gamma$处的值。
:::

::: answer chk:itma-model
1. $M[G]$中的MA谈论的是$M[G]$中所有ccc偏序集，而它们大多不在$M$中。另外，$M$中的一个ccc偏序集在途中可能失去ccc，例如Suslin树对应的偏序集。
2. 在转折$\alpha$处，我们需要$M[G_\alpha]$中的ccc。只有这样，$\dot{\le}_\alpha$的取值才是$R$。这一点由$M[G]$中的ccc得到。
3. 假设$2^{<\omega_1} = \omega_1$说明CH在$M$中成立。那么定理给出一个扩张，其中CH与MA都成立。这并不新鲜，因为CH蕴含MA。
4. 不，$\omega_\omega$不是正则的。由@cor:itma-regular，在MA下没有别的方法能得到这个值。是的：$\kappa = \omega_{\omega + 1}^M$是正则的，并且由GCH，$2^{<\kappa} = 2^{\aleph_\omega} = \kappa$在$M$中成立。
:::

::: answer chk:itma-characteristics
1. 集合$\{2^j : j \in \omega\}$。对给定的$m$，只有满足$j < m$的元素$2^j$在$B_m$之外。
2. 我们对两个相邻元素$a < a'$有所了解：它们之间的差距很大。在$n$和$n$上方的第一个元素$a$之间，可能有一个长度为$1$的空隙。所以$a$并不能说明$f_\alpha(n)$的情况，但下一个元素大于$f_\alpha(a) \ge f_\alpha(n)$。
3. 不，因为$\mathfrak{b} \le 2^{\aleph_0}$。在Cohen模型中$\mathfrak{b} = \aleph_1$，所以由@eq:itma-inequalities得$\mathfrak{p} = \mathfrak{t} = \aleph_1$。
4. 只有$\mathrm{MA}$。PFA和MM蕴含$\mathrm{MA}(\aleph_1)$，因而蕴含$2^{\aleph_0} > \aleph_1$。
:::

::: answer chk:itma-computing
1. 对$t = 30$，我们有$m = 5$和$j = 5$，所以任务是$(5, 5)$。任务$(5, 2)$在第$25 + 10 - 2 = 33$步处理。
2. 是的。取$d = \beta + \gamma$时，$(\beta, \gamma)$的转折是$d (d + 1) / 2 + \beta \ge \beta$。
3. $11 = 2 \cdot 5 + 1$、$5 = 2 \cdot 2 + 1$和$2 = 2 \cdot 0 + 2$。所以$11$是节点$100$。它位于每一条从$1, 0, 0$开始的分支上。如果该分支接下来全是零，它的下一个节点就是$23$。
:::

## 练习题

::: solution exr:itma-smaller
1. 至多$\lambda$个稠密集组成的集合，元素个数至多为$\kappa$。所以由$\mathrm{MA}(\kappa)$给出的滤子适用于$\mathrm{MA}(\lambda)$。
2. 设$\mathbb{Q} = \{q : q \le p\}$，最大条件是$p$。在给定偏序集中相容的$\mathbb{Q}$中两个元素，在其中有公共扩张，而这个扩张属于$\mathbb{Q}$。所以$\mathbb{Q}$具有ccc。对$D \in \mathcal{D}$，集合$D \cap \mathbb{Q}$在$\mathbb{Q}$中稠密。设$H$是$\mathbb{Q}$上的滤子，它与所有这些集合都相交。$H$中某个元素上方的所有条件构成一个滤子。它包含$p$，并且与每个$D$相交。
:::

::: solution exr:itma-collapse
对于$n \in \omega$，设$E_n$为在$n$处有定义的条件之集。对于$\alpha < \omega_1$，设$D_\alpha$为在某处取值为$\alpha$的条件之集。这些集合都是稠密的，因为有限函数可以在一个自由位置上取任意值来扩充。这样的集合共有$\aleph_0 + \aleph_1 = \aleph_1$个。

如果有一个滤子$G$与这些集合全都相交，那么$\bigcup G$就是从$\omega$到$\omega_1$的满射。但$\omega_1$是不可数的。缺少的假设是ccc：条件$\{(0, \alpha)\}$（其中$\alpha < \omega_1$）构成一个不可数的反链。
:::

::: solution exr:itma-four
$\{1, 2, 3, 4\}$的元素共有六对。令数字$0, 1, \dots, 5$分别代表各数对$12, 13, 14, 23, 24, 34$。对于$i = 1, 2, 3, 4$，设$P_i$为所有$k \ge 6$中除以$4$余$i - 1$的数的集合。设$A_i$由$P_i$以及配对中含有$i$的三个数组成。所以
$$ A_1 \supseteq \{0, 1, 2\}, \quad A_2 \supseteq \{0, 3, 4\}, \quad A_3 \supseteq \{1, 3, 5\}, \quad A_4 \supseteq \{2, 4, 5\} . $$
集合$P_i$两两不相交，所以$A_i \cap A_j$由数对$ij$中的数构成。小于$6$的数只属于这些集合中的两个，所以没有三个集合有公共元素。

设$X = P_3 \cup P_4$。它与$A_3$和$A_4$相交于无穷集，与$A_1$和$A_2$相交于空集。
:::

::: solution exr:itma-aleph-one
集合$f[X]$至多有$\aleph_1$个元素。单点集的测度为零，而且是稀疏的，即不在任何区间中稠密。由于$\aleph_1 < \mathfrak{c}$，我们有$\mathrm{MA}(\aleph_1)$。因此由@thm:itma-null和@thm:itma-meager，至多$\aleph_1$个集合$\{y\}$（其中$y \in f[X]$）的并集的测度为零，而且是贫集。函数$f$可以任意不规则。
:::

::: solution exr:itma-closed
1. 设$\mathcal{D} = \{D_\alpha : \alpha < \omega_1\}$。对$\alpha < \omega_1$，我们递归地选取$p_\alpha$，其中$p_\beta \le p_\alpha$对应$\alpha < \beta$。设$p_0 = \mathbb{1}$。设$p_{\alpha + 1} \le p_\alpha$是$D_\alpha$的一个元素。若$\alpha$是极限序数，则它是可数的，所以存在$\alpha_0 < \alpha_1 < \dots$，其上确界为$\alpha$。设$p_\alpha$是序列$p_{\alpha_0} \ge p_{\alpha_1} \ge \dots$的一个下界。那么对每个满足$\beta < \alpha$的$p_\beta$，都有$p_\alpha$。集合$G = \{q : p_\alpha \le q \text{ for some } \alpha < \omega_1\}$是一个滤子，并且对每个$\alpha$，它都包含$p_{\alpha + 1} \in D_\alpha$。
2. 设$\mathbb{P}$为从$\omega_1$到$\omega_2$的所有可数部分函数之集，按$\supseteq$排序。序列$p_0 \subseteq p_1 \subseteq \dots$（它由条件组成）的并仍是条件，所以$\mathbb{P}$具有这一性质。对$\xi < \omega_1$，在$\xi$处有定义的条件是稠密的。对$\alpha < \omega_2$，取值为$\alpha$的条件是稠密的，因为可数函数在$\omega_1$中总有一个自由位置。与这全部$\aleph_2$个集合相交的滤子给出一个从$\omega_1$到$\omega_2$的满射。这样的函数不存在。

所以对这一性质，$\aleph_1$个稠密集的情形是ZFC的定理，而$\aleph_2$个稠密集的情形不成立。不存在这种形式的新公理的余地。
:::

::: solution exr:itma-boolean
由@lem:itma-small可知，可取一个ccc偏序集$\mathbb{P}$，满足$|\mathbb{P}| \le \kappa$，以及至多$\kappa$个稠密子集的集合$\mathcal{D}$。设$\mathbb{B}$为完备布尔代数，$e: \mathbb{P} \to \mathbb{B} \setminus \{0\}$为@thm:fpos-completion的稠密嵌入。

*ccc。* 设$(b_\xi)$是$\mathbb{B} \setminus \{0\}$中的一个反链。选取$p_\xi$满足$e(p_\xi) \le b_\xi$。若$p_\xi$和$p_\eta$有公共扩充$r$，则会有$e(r) \le b_\xi, b_\eta$。所以各$p_\xi$两两不相容，并且只有可数多个。

*稠密集。* 对$D \in \mathcal{D}$，设$D^*$为所有满足$b \le e(p)$（对某个$p \in D$）的$b \ne 0$之集。给定$b$，取$q$满足$e(q) \le b$，再取$D$中的$p \le q$。所以$e(p) \in D^*$在$b$之下。对$p, p' \in \mathbb{P}$，设$E_{p, p'}$为所有具有下述性质的$b \ne 0$之集：

- $b \wedge e(p) = 0$，或$b \wedge e(p') = 0$，或存在$p$和$p'$的公共扩充$r$使得$b \le e(r)$。

这个集合是稠密的。给定$b$，假设没有$b' \le b$属于前两类。取$q$使$e(q) \le b$成立。那么$e(q) \wedge e(p) \ne 0$，所以$q$和$p$有公共扩充$q_1$。同样，$q_1$和$p'$有公共扩充$r$。于是$e(r) \le e(q) \le b$属于第三类。

*滤子。* 这样的集合至多有$\kappa$个。设$H$是与它们全都相交的$\mathbb{B} \setminus \{0\}$上的滤子，并设$G = \{p : e(p) \in H\}$。它是向上封闭的。若$b \in H \cap D^*$，则对某个$p \in D$有$b \le e(p)$，所以$p \in G \cap D$。设$p, p' \in G$，并且设$b \in H \cap E_{p, p'}$。由于$H$是滤子，$b$与$e(p)$和$e(p')$都相容。所以对$p$和$p'$的公共扩充$r$，有$b \le e(r)$，并且有$r \in G$。因此$G$是与每个$D \in \mathcal{D}$都相交的滤子。
:::

::: solution exr:itma-centered
1. 对$\alpha < \omega_1$，选取两两不同的$p_\alpha \in Y$。由@lem:itma-knaster，存在滤子$G$和不可数的$K \subseteq \omega_1$，使得对所有$\alpha \in K$都有$p_\alpha \in G$。设$Z = \{p_\alpha : \alpha \in K\}$。滤子的有限多个元素有公共扩充。
2. 由@thm:itma-product和归纳法，有限多个ccc偏序集的乘积是ccc的。设$(p_\xi)_{\xi < \omega_1}$是有限支持乘积中的一族条件。由@lem:cnch-delta-system，存在不可数的$J \subseteq \omega_1$和有限的$R$，使得对所有$\xi \ne \eta$∈$J$都有$\operatorname{dom}(p_\xi) \cap \operatorname{dom}(p_\eta) = R$。函数$p_\xi \restriction R$是$\mathbb{P}_i$（其中$i \in R$）的有限乘积中的元素。所以存在$\xi \ne \eta$∈$J$，使$p_\xi \restriction R$和$p_\eta \restriction R$有公共扩充$r$。设$q$为这样的函数：在$R$上等于$r$，在$\operatorname{dom}(p_\xi) \setminus R$上等于$p_\xi$，在$\operatorname{dom}(p_\eta) \setminus R$上等于$p_\eta$。它是$p_\xi$和$p_\eta$的公共扩充。
:::

::: solution exr:itma-dominate
设$(s', E') \le (s, E)$，当且仅当$s \subseteq s'$，$E \subseteq E'$，且对所有$f \in E$和所有$n \in \operatorname{dom}(s') \setminus \operatorname{dom}(s)$都有$s'(n) \ge f(n)$。集合$E$是一个约定：从此以后，序列的值都保持在$E$中各个函数之上。

*ccc。* $(s, E \cup E')$扩充了$(s, E)$和$(s, E')$，而形如$s$的有限序列只有可数多个。

*稠密集。* 对$f \in F$，满足$f \in E$的条件之集是稠密的。对$n \in \omega$，满足$n \in \operatorname{dom}(s)$的条件之集是稠密的：一个接一个地添加位置，在新的位置$k$处，若$f \in E$则写上满足它的最大的$f(k)$，若$E = \emptyset$则写$0$。

设$G$是与这至多$\kappa$个集合都相交的滤子。$G$中的条件之序列$s$彼此相容，它们的并是函数$g: \omega \to \omega$。设$f \in F$，并设$(s, E) \in G$满足$f \in E$。设$n \notin \operatorname{dom}(s)$。取$(s', E') \in G$使$n \in \operatorname{dom}(s')$成立，并取两者公共的扩充$(s'', E'')$。那么$g(n) = s''(n) \ge f(n)$。所以$f \le^* g$。
:::

::: solution exr:itma-check-product
1. 检验名是$\check{\mathbb{Q}} = \{(\check{q}, \mathbb{1}) : q \in \mathbb{Q}\}$，所以它的定义域是$\{\check{q} : q \in \mathbb{Q}\}$，并且每个$p$都迫使$\check{q} \in \check{\mathbb{Q}}$。所以这个映射是满射。它是单射，因为$\check{q}$的值是$q$。序关系的名是$\mathbb{Q}$的序关系的检验名。所以$p' \Vdash \check{q}' \le \check{q}$当且仅当$q' \le q$。因此$(p', \check{q}') \le (p, \check{q})$当且仅当$p' \le p$且$q' \le q$。
2. 如同第一部分，这个映射两个方向都保持序。设$(r, \dot{q})$是$\mathbb{P} * \dot{\mathbb{Q}}$的任一条件。那么$r \Vdash \dot{q} \in \check{\mathbb{Q}}$。由@lem:fnam-decide，存在$r' \le r$和$q \in \mathbb{Q}$使$r' \Vdash \dot{q} = \check{q}$。所以$(r', \check{q}) \le (r, \dot{q})$。这说明像是稠密的。它还说明这个映射保持不相容性：若$(r, \dot{q})$扩充$(p_1, q_1)$和$(p_2, q_2)$的像，则$(r', q)$扩充$(p_1, q_1)$和$(p_2, q_2)$。

   若$\dot{\mathbb{Q}}$的定义域中含有一个值未被确定的名称，则这个映射不是满射。例如，设$\mathbb{P} = \operatorname{Fn}(\omega, 2)$，设$\dot{q}$是一个名称：若通用实数以$0$开头，则它的值是$q_0$，若以$1$开头，则它的值是$q_1$。那么$(\mathbb{1}, \dot{q})$不在像中。
:::

::: solution exr:itma-limit-cohen
两个函数$p, p' \subseteq c$有公共扩充$p \cup p'$，所以这个集合是滤子。设$D \in M$在$\operatorname{Fn}(\omega, 2)$中稠密。我们证明$c$扩充$D$的一个元素。

设$p \in \mathbb{P}_\omega$。我们寻找一个$q \le p$来迫使它成立。设$n$大到使$\operatorname{supp}(p) \subseteq n$成立。有限序列$c \restriction n$属于$M[G_n]$，因为$c(j)$依赖于$G_{j + 1}$。所以存在$\mathbb{P}_n$中的$r \le p \restriction n$和$s \in 2^n$，使得$r$迫使$s$是$c$的开头。取$t_0 \in D$使$t_0 \supseteq s$成立，并把它扩充为满足$m \ge n$的有限序列$t \in 2^m$。

我们现在从$r_n = r$继续推导。设$n \le j < m$，并假设$r_j \in \mathbb{P}_j$已知。由@lem:itma-names可知，存在一个$r_j' \le r_j$和一个$\dot{q}_j \in \operatorname{dom}(\dot{\mathbb{Q}}_j)$，使得$r_j'$在$t(j) = 1$成立时推出$\dot{q}_j = \dot{a}_j$，在$t(j) = 0$成立时推出$\dot{q}_j = \dot{b}_j$。设$r_{j + 1}$为$r_j'$，并在$j$处附加值$\dot{q}_j$。在最后一步之后，令$q = i_{m\omega}(r_m)$。由于$\operatorname{supp}(p) \subseteq n$和$q \restriction n \le p \restriction n$，我们有$q \le p$。

设 $q \in G$。则 $c \restriction n = s$。设 $n \le j < m$。若 $t(j) = 1$，则 $\dot{a}_j$的值在 $H_j$中，因此 $c(j) = 1$。若 $t(j) = 0$，则 $\dot{b}_j$的值在 $H_j$中。$\dot{a}_j$的值与其矛盾，故不在 $H_j$中，且 $c(j) = 0$。所以 $c \supseteq t \supseteq t_0 \in D$。

因此，迫使“$c$ 延伸 $D$ 的一个元素”的条件 $q$ 是稠密的，且 $G$ 包含其中的一个。
:::

::: solution exr:itma-not-maximal
1. 设$A_0, A_1, \dots$为不重复的元素。集合$A_n \setminus (A_0 \cup \dots \cup A_{n - 1})$是无限的，因为$A_n \cap A_i$对$i < n$是有限的。所以可以从这个集合中选择$k_0 < k_1 < \dots$，其中包含$k_n$。设$X = \{k_n : n \in \omega\}$。若$n > i$，则$k_n \notin A_i$。因此，对每个$i$，$X \cap A_i$都是有限的。故$X$是一个新的元素。
2. 设$\mathcal{A}$是无穷的几乎不相交族，且满足$|\mathcal{A}| < \mathfrak{c}$。设$\mathcal{F}$是包含所有满足$A \in \mathcal{A}$的集合$\omega \setminus A$的族。它具有强有限交性质。对于任意$A_1, \dots, A_n \in \mathcal{A}$，存在一个进一步的成员$A$，且$A \setminus (A_1 \cup \dots \cup A_n)$是无限的。由@prop:itma-ma-characteristics得$|\mathcal{F}| < \mathfrak{p}$，因此$\mathcal{F}$有一个伪交集$X$。该伪交集是无限的，且对每个$A \in \mathcal{A}$，$X \cap A$是有限的。所以$\mathcal{A}$不是极大的。在$\omega$上的几乎不相交族至多有$\mathfrak{c}$个成员，因此极大族恰好有$\mathfrak{c}$个。
:::

::: solution exr:itma-weak-power
1. $2^{<\mathfrak{c}}$是所有满足$\lambda < \mathfrak{c}$的$2^\lambda$的上确界。对无限$\lambda$，由@cor:itma-regular可知该幂为$\mathfrak{c}$；对有限$\lambda$，其为有限。
2. 设$M[G]$为扩张。它与$M$有相同的基数。由@cor:itma-regular可知，$\kappa = 2^{\aleph_0}$在$M[G]$中是正则的。若存在从$M$到$\kappa$的函数，其值域无界，则该函数会在$M[G]$中。因此$\kappa$在$M$中是正则的。

   设$\lambda < \kappa$为无限基数。假设在$M$中$2^\lambda > \kappa$，并令$\nu$为$\kappa$之后的下一个基数。则$M$有一个从$\nu$到$\mathcal{P}(\lambda)$的单射函数，且属于$M[G]$。由第1部分可知，$\mathcal{P}(\lambda)$在$M[G]$中大小为$\kappa$。因此$\nu$在$M[G]$中不是基数，矛盾。故对每个$\lambda < \kappa$，$M$中都有$2^\lambda \le \kappa$，且$2^{<\kappa} \le \kappa$成立。另一方向由康托尔定理成立，因为对每个$\lambda < \kappa$，有$2^\lambda > \lambda$。
:::

::: hint exr:itma-luzin
把所有这种特殊形式的稀疏集列为$N_\xi$，其中$\xi < \mathfrak{c}$。选取$x_\xi$，使其不属于所有$N_\eta$，其中$\eta \le \xi$。为什么仍有一个点剩下？
:::

::: solution exr:itma-luzin
无处稠密集的闭包也无处稠密。因此每个稀疏集都包含在一个稀疏集中，而该稀疏集是可数多个闭集的并。设$(N_\xi)_{\xi < \mathfrak{c}}$为所有这种形式的稀疏集的列表。用递归选取
$$ x_\xi \notin \bigcup_{\eta \le \xi} N_\eta \cup \{x_\eta : \eta < \xi\} . $$
这是可能的。右边的集合是少于$\mathfrak{c}$个微集的并集，因此根据@thm:itma-meager它是微集。根据@thm:baire-category，它不是$\mathbb{R}$的全部。

设 $X = \{x_\xi : \xi < \mathfrak{c}\}$。$x_\xi$两两不同，因此 $|X| = \mathfrak{c}$。设 $N$是微集。则 $N \subseteq N_\eta$对某个 $\eta$成立，且 $x_\xi \notin N_\eta$对 $\xi \ge \eta$成立。所以 $X \cap N \subseteq \{x_\xi : \xi < \eta\}$，且该集合元素少于 $\mathfrak{c}$个。
:::

::: hint exr:itma-special
第2部分：对定义域用Δ-系统引理，并不断删减，直到各条件在根上一致，且根外看起来相同。第3部分：注意同一节点下的两个节点是可比较的。
:::

::: solution exr:itma-special
1. 对$t \in T$，设$D_t$为所有满足$t \in \operatorname{dom}(p)$的$p \in \mathbb{S}$所成的集合。它是稠密的，因为我们可以给$t$赋一个$p$未用的值。共有$\aleph_1$个节点。所以若$\mathbb{S}$具有ccc性质，则$\mathrm{MA}(\aleph_1)$给出一个滤子$G$，它与每个$D_t$相交。于是$f = \bigcup G$是从$T$到$\omega$的函数。若$s <_T t$成立，则$G$中两个条件的公共扩张在$s$和$t$处都有定义，因此$f(s) \ne f(t)$。故每个集合$\{t : f(t) = n\}$都是反链，且$T$是这些集合的并。
2. 设$(p_\alpha)_{\alpha < \omega_1}$为两两不相容的条件。由@lem:cnch-delta-system可知，可以删减这个族，使定义域构成以$R$为根的Δ系统。从$R$到$\omega$的函数只有可数多个，因此还可以假设所有$p_\alpha$在$R$上一致。我们还可以假设所有集合$\operatorname{dom}(p_\alpha) \setminus R$大小相同，都是$n$。将它们写成$\{x^\alpha_1, \dots, x^\alpha_n\}$。它们两两不交。因为$p_\alpha$互不相同，所以有$n \ge 1$。

   每一层$T$都是可数的。因此对于每一个$\gamma < \omega_1$，仅有可数多个这样的集合具有高度至多为$\gamma$的节点。于是我们可以再次筛选，使得对于$\alpha < \beta$，所有节点$x^\beta_j$的高度都高于所有节点$x^\alpha_i$。将剩余的条件重新编号为$\omega_1$。

   设$\alpha < \beta$。函数$p_\alpha \cup p_\beta$不是条件。因此它在两个节点$s <_T t$处取相同的值。这两个节点不同时在$\operatorname{dom}(p_\alpha)$中，也不同时在$\operatorname{dom}(p_\beta)$中。所以一个属于$x^\alpha_i$，另一个属于$x^\beta_j$。由高度关系可知，$x^\alpha_i <_T x^\beta_j$。
3. 设 $\alpha < \omega_1$。集合 $\{\beta : \beta > \alpha\}$属于 $U$。由第2部分可知，它是 $n^2$个集合 $\{\beta > \alpha : x^\alpha_i <_T x^\beta_j\}$的并集。因此，其中某个集合属于 $U$，对应某对 $(i, j)$，而该对依赖于 $\alpha$。这样的对只有有限多个。所以存在固定的 $i, j$ 和一个不可数的 $K \subseteq \omega_1$，使得 $\{\beta : x^\alpha_i <_T x^\beta_j\} \in U$对所有 $\alpha \in K$成立。

   设 $\alpha, \alpha' \in K$。$\alpha$和$\alpha'$的两个集合在 $U$中，因此有公共元素 $\beta$。则 $x^\alpha_i$和$x^{\alpha'}_i$均位于 $x^\beta_j$之下，所以它们是可比较的。因此 $\{x^\alpha_i : \alpha \in K\}$是一个链。它是不可数的，因为这些节点两两不同。但 $T$是阿隆佐恩树且没有不可数链。所以 $\mathbb{S}$具有ccc性质，且 $T$由第1部分可知是特殊的。
:::

::: hint exr:itma-random
两个条件如果不相容，当且仅当它们的交集测度为零。对于第2部分，取位于$p$下方决定$\dot{f}(n)$的最大反链。它是可数的，其中有限多个成员几乎包含了$p$的全部测度。
:::

::: solution exr:itma-random
1. 两个条件不相容，当且仅当它们的交集测度为零。若存在不可数反链，则对某个$n$，其中有超过$n$个成员的测度大于$\frac{1}{n}$。这些成员两两交集测度为零，因此它们的并测度大于$1$。这是错误的。

   由$\aleph_2$个生成元生成的 σ-代数最多有$\aleph_2^{\aleph_0}$个元素，由GCH可知这等于$\aleph_2$。对$i \in I$，集合$\{x : x(i) = 1\}$是$\aleph_2$个不同的条件。因此$|\mathbb{B}| = \aleph_2$。
2. 我们在$M$中工作。设$n \in \omega$。在$p$之下，决定$\dot{f}(n)$的条件$q \le p$是稠密的。设$A_n$为这些条件构成的极大反链。它是可数的。除一个测度为零的集合外，它与$p$相同。否则，剩下的部分将是一个条件，而它下面的一个决定条件可以加到$A_n$中。因此存在有限集$A_n' \subseteq A_n$，其并$u_n \subseteq p$满足$\mu(p \setminus u_n) \le 2^{-n - 2} \mu(p)$。设$g(n)$为$A_n'$中各成员迫使$\dot{f}(n)$取到的最大值。设$q = \bigcap_n u_n$。于是
   $$ \mu(p \setminus q) \le \sum_n 2^{-n - 2} \mu(p) = \tfrac{1}{2} \mu(p) , $$
   所以$q$是一个条件。设$r \le q$，$n \in \omega$。因为$r \subseteq u_n$，对某个$a \in A_n'$，集合$r \cap a$具有正测度。它是$r$之下的一个条件，并迫使$\dot{f}(n) \le g(n)$。所以迫使$\dot{f}(n) \le \check{g}(n)$的条件在$q$之下稠密，且$q$迫使它。
3. 根据第1部分，扩张$M[G]$与$M$具有相同的基数。第2部分对每个条件$p$成立，因此这类条件$q$是稠密的。对于每个$f \in \omega^\omega$属于$M[G]$，存在一个$g \in M$，使得对所有$n$都有$f(n) \le g(n)$。在$M$中由连续统假设CH可知，$M$中有$\aleph_1$个函数，因此它们构成一个大小为$\aleph_1$的支配集。结合@thm:itma-inequalities，得$\mathfrak{d} = \aleph_1$。

   对于$\alpha < \omega_2$，令$x_\alpha(n) = 1$当且仅当条件$\{x : x(\alpha, n) = 1\}$属于$G$时成立。令$\alpha \ne \beta$。所有对每个$n$都满足$x(\alpha, n) = x(\beta, n)$的$x \in 2^I$构成的集测度为零。因此，对每个条件$p$，存在一个$n$，使得$p$中满足$x(\alpha, n) \ne x(\beta, n)$的部分具有正测度。这部分迫使$x_\alpha \ne x_\beta$成立。所以$\mathfrak{c} \ge \aleph_2$在$M[G]$中成立。由ccc可知，对$\omega$的子集至多有$\aleph_2^{\aleph_0} = \aleph_2$个漂亮名称。所以$\mathfrak{c} = \aleph_2$。
:::

::: hint exr:itma-tower
第二部分中，令$f_B(n)$为$C_n \cap B$中不小于$n$的最小元素，并取一个$g$作为所有$f_B$的上界。第三部分保持归纳假设：对每个$B \in \mathcal{F}$，$A_\alpha \cap B$都是无穷的。
:::

::: solution exr:itma-tower
1. 将所有有限多个成员的交集都加入。新族的大小仍为$\aleph_1$，并且具有强有限交性质。它的伪交集会是$\mathcal{F}$中的一个。
2. 对$B \in \mathcal{F}$和$n \in \omega$，令$f_B(n)$为$C_n \cap B$中最小的$k \ge n$。由@thm:itma-inequalities我们有$|\mathcal{F}| = \aleph_1 < \mathfrak{t} \le \mathfrak{b}$。所以存在$g$，对所有$B \in \mathcal{F}$都有$f_B \le^* g$。令
   $$ C = \bigcup_{n \in \omega} \{k \in C_n : n \le k \le g(n)\} . $$
   设$m \in \omega$。若$k \in C \setminus C_m$，则$k$来自一个具有$n < m$的集合，因为对$n \ge m$有$C_n \subseteq C_m$。这些是有限多个有限集，所以$C \subseteq^* C_m$。设$B \in \mathcal{F}$。对几乎所有$n$，有$n \le f_B(n) \le g(n)$，因此$f_B(n) \in C \cap B$。由于$f_B(n) \ge n$，集$C \cap B$是无穷的。
3. 我们递推构造这个序列，并保持假设：对每个$B \in \mathcal{F}$，$A_\alpha \cap B$是无穷的。设$A_0 = \omega$，并设$A_{\alpha + 1} = A_\alpha \cap B_\alpha$。则$A_{\alpha + 1} \cap B = A_\alpha \cap (B_\alpha \cap B)$是无穷的，因为$B_\alpha \cap B \in \mathcal{F}$。设$\alpha < \omega_1$为极限，并设$\alpha_0 < \alpha_1 < \dots$的上确界为$\alpha$。设$C_n = A_{\alpha_0} \cap \dots \cap A_{\alpha_n}$。这个集与$A_{\alpha_n}$只差一个有限集，所以对每个$B \in \mathcal{F}$，$C_n \cap B$都是无穷的。设$A_\alpha$为第2部分中的集合$C$。对$\beta < \alpha$，存在$n$满足$\beta < \alpha_n$，所以$A_\alpha \subseteq^* C_n \subseteq A_{\alpha_n} \subseteq^* A_\beta$。

   由于$\omega_1 < \mathfrak{t}$，序列$(A_\alpha)_{\alpha < \omega_1}$不是塔。所以它有一个伪交集$A$。对每个$\alpha$，有$A \subseteq^* A_{\alpha + 1} \subseteq B_\alpha$。所以$A$是$\mathcal{F}$的伪交集，矛盾。故$\mathfrak{t} \le \aleph_1$，且由@thm:itma-inequalities得$\mathfrak{t} = \aleph_1$。
4. 对$\mathfrak{p} = \aleph_2$，该序列必须具有长度$\omega_2$。于是存在余数（共尾度）为$\omega_1$的极限$\alpha$。对这些极限，我们需要第2部分中关于长度为$\omega_1$的递减序列的结论。第2部分的证明把$C$由可数多个有限片段拼成，每个$C_n$对应一个片段；而对不可数多个集，这行不通。Malliaris 与 Shelah 的定理需要其他方法。
:::

::: solution exr:itma-wait
1. 由@eq:itma-turn可知，任务$(\beta, \gamma)$在$\beta \le \gamma$时等待$\gamma^2$步，在$\beta > \gamma$时等待$\beta^2 + \beta - \gamma$步。对边$n$，第一个数至多为$(n - 1)^2$。第二个数在$\beta = n - 1$和$\gamma = 0$时最大。所以最长等待是$(n - 1)^2 + (n - 1) = n (n - 1)$，出现在任务$(n - 1, 0)$。

   前$n^2$回合恰好处理满足$\beta, \gamma < n$的任务。平均回合编号为$\frac{1}{2} (n^2 - 1)$，$\beta$的平均值为$\frac{1}{2} (n - 1)$。所以平均等待时间为
   $$ \tfrac{1}{2} (n^2 - 1) - \tfrac{1}{2} (n - 1) = \tfrac{1}{2} n (n - 1) , $$
   最长等待时间的一半。对$n = 100$，这两个数是$9900$和$4950$。在`examples/F9/martin`中的函数`LongestWait`对任务$(99, 0)$给出$9900$。
2. 设$d = \beta + \gamma$。在$d$的对角线之前有$1 + 2 + \dots + d$个任务。所以轮次为$\frac{1}{2} d (d + 1) + \beta$，等待为$\frac{1}{2} d (d + 1)$。它在$(99, 99)$时最大，此时$d = 198$。这给出$99 \cdot 199 = 19701$步。
:::

::: solution exr:itma-lean
```lean
import Mathlib.Data.Set.Finite.Range
import Mathlib.Data.Set.Finite.Lattice
import Mathlib.Data.List.Basic
import Mathlib.Order.Interval.Finset.Nat

/-- The branch of `x` in the binary tree: the set of its finite beginnings. -/
def branch (x : ℕ → Bool) : Set (List Bool) :=
  Set.range fun n => (List.range n).map x

theorem branch_infinite (x : ℕ → Bool) : (branch x).Infinite := by
  refine Set.infinite_range_of_injective fun m n h => ?_
  simpa using congrArg List.length h

theorem branch_inter_finite {x y : ℕ → Bool} (h : x ≠ y) :
    (branch x ∩ branch y).Finite := by
  obtain ⟨k, hk⟩ := Function.ne_iff.mp h
  refine ((Set.finite_Iic k).image fun n => (List.range n).map x).subset ?_
  rintro _ ⟨⟨n, rfl⟩, ⟨m, hm⟩⟩
  have hmn : m = n := by simpa using congrArg List.length hm
  subst hmn
  refine ⟨m, ?_, rfl⟩
  by_contra hn
  have hkm : k < m := not_le.mp hn
  exact hk ((List.map_inj_left.mp hm k (List.mem_range.mpr hkm)).symm)
```

集合`branch x`是@lem:itma-branches中的集合$A_x$。第一个定理说它是无穷的：不同长度的列表是不同的。对第二个定理，设$k$为$x$与$y$不同的位置。位于两个分支中的列表都有某个长度$m$。若$k < m$，则这两个列表在位置$k$处不同。所以$m \le k$，而这样的列表只有有限多个。
:::
