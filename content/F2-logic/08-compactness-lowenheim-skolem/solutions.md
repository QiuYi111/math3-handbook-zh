---
title: 答案与解法
---

## 自我检测

::: answer chk:lsk-compactness
1. 不对。有限子集$\{ \lambda_{100}, \neg \lambda_{100} \}$没有模型，所以$T$不是有限可满足的，也没有模型。@thm:lsk-compactness的证明会找出$\bot$的一个推导，该推导的开放假设就构成这样一个有限子集。
2. 一个有限子集只提到有限多个常量$c_i$；只要一个结构有同样多个元素，且这些常量的值互不相同，它就是该子集的模型。所以$T$有模型。一个这样的模型是$\mathbb{N}$，其中$c_i$被解释为$i$。
3. $T$的模型是它的子集$T_0$的模型，所以它满足$\sigma$。
:::

::: answer chk:lsk-uses
1. 它给出一个无限线性序，例如$(\mathbb{N}, <)$，这是我们早已知道的。
2. 是的。在特征为$0$的域中，$1 + 1 \neq 0$有逆元，于是$x + x = (1 + 1) \cdot x = 0$推出$x = 0$。在$\mathbb{F}_p$中，对$p > 2$同样如此。在$\mathbb{F}_2$中，元素$x = 1$满足$x + x = 0$和$x \neq 0$。所以对所有$p > 2$，$\sigma$都成立，正如@prop:lsk-char-p取$N = 2$时所预言的。
3. 句子$\forall x \, (x < x + x \vee x = x + x)$在$\mathfrak{N}$中为真，所以在$\mathfrak{M}$中$c \leq c + c$，并且$c + c$大于所有数词。句子$\forall x \, \exists y \, (y + y = x \vee S(y + y) = x)$在$\mathfrak{N}$中为真，所以在$\mathfrak{M}$中存在这样的$d$。
:::

::: answer chk:lsk-ultraproducts
1. 设$U$是$I$上的超滤子。则$I = \{0\} \cup \{1\} \cup \{2\}$属于$U$，所以由并集的性质，某个单元素集$\{i\}$属于$U$，并且$U$是$i$的主超滤子。
2. 偶数列的集合和奇数列的集合中，恰有一个属于$U$。若是前者，该元素等于$\bar{0}^{\mathfrak{M}}$；若是后者，等于$\bar{1}^{\mathfrak{M}}$。句子$\forall x \, (x < \bar{2} \to (x = \bar{0} \vee x = \bar{1}))$在$\mathfrak{N}$中为真，且该元素在每一列中都小于$\bar{2}$，所以由@thm:lsk-los，它只能是这两个之一。
3. 用$\Delta$的主超滤子作超积，得到的结构与$\mathfrak{A}_\Delta$同构，它是$\Delta$的模型，但不一定是$T$的模型。因为$\sigma \notin \Delta$，这个超滤子不包含$X_\sigma$。
:::

::: answer chk:lsk-elementary
1. 不对。句子$\exists x \, \forall y \, (x = y \vee x < y)$在$(\mathbb{N}, <)$中为真，在$(\mathbb{Z}, <)$中为假。
2. 设$A = \{ a_1, \dots, a_n \}$。公式$\exists y \, (\neg y = x_1 \wedge \dots \wedge \neg y = x_n)$在$\mathfrak{A}$中于$a_1, \dots, a_n$处为假，所以在$\mathfrak{B}$中那里也为假。于是每个$b \in B$都等于某个$a_i$，并且$B = A$。
3. 区间$(1, 2)$。令$h(x) = x$在$[1, 2]$外取，$h(x) = 1 + \frac{x - 1}{2 (\sqrt{2} - 1)}$在$[1, \sqrt{2}]$上取，$h(x) = \tfrac{3}{2} + \frac{x - \sqrt{2}}{2 (2 - \sqrt{2})}$在$[\sqrt{2}, 2]$上取。
:::

::: answer chk:lsk-downward
1. 每个$a_i$都位于某个阶段$A_{k_i}$中。设$k$为最大的$k_i$。由于阶段递增，所有$a_i$都位于$A_k$中。
2. 集合$\mathbb{Q} \cup \{ \sqrt{2} \}$配备顺序关系。对于有限集合$F$中的元素及一个实数$b$，存在如@ex:lsk-q-in-r所示的映射，其在$F$处有间断点，保持$F$不变，并将$b$映射为有理数。因此，Tarski-Vaught检验成立，如@exr:lsk-automorphisms所示。
3. 只有 $(\mathbb{N}, <)$。让 $\mathfrak{A} \preccurlyeq (\mathbb{N}, <)$。公式 $\forall z \, \neg (z < y)$ 有一个见证 $0$，因此测试将 $0$ 放入 $A$。对于 $a \in A$，公式 $a < y \wedge \forall z \, \neg (a < z \wedge z < y)$ 有一个见证 $a + 1$，所以 $a + 1 \in A$。由归纳法得 $A = \mathbb{N}$。
:::

::: answer chk:lsk-upward
1. 一个有限子集可能包含许多句子$\neg d_k = d_l$，它们的常量需要在$A$中取不同的值。如果$A$有$m$个元素，$\operatorname{Th}(\mathfrak{A}_A)$中包含一个句子，说“恰好有$m$个元素”，且使用了$m + 1$个不同的常量$d_k$，那么集合$\Sigma$没有模型。
2. 如果$A$有$m$个元素，$\mathfrak{A}$满足句子$\lambda_m \wedge \neg \lambda_{m + 1}$。所以$\mathfrak{B}$也满足它，$B$有$m$个元素，且$A \subseteq B$给出$A = B$。
3. 是的，两者都成立。@thm:lsk-upward给出一个不可数模型。对于可数模型，加入常量$c$和$d$，并加入句子$c < d$以及“在$c$和$d$之间至少有$n$个元素”这一句，对每一个$n$都如此。每个有限部分都有一个模型$(\mathbb{Z}, <)$，因此由@thm:lsk-compactness和@cor:henk-countable-model可知存在一个可数模型。它不与$(\mathbb{Z}, <)$同构，其中任意两个元素之间至多有有限多个元素。
:::

::: answer chk:lsk-limits
1. $c_0 = 3$，$c_1 = 2$，$c_2 = 1$和$c_3 = 0$。
2. 是的。在线性序的公理中添加句子$\exists x \, \forall y \, (x = y \vee x < y)$。
3. 从“无模型”到“不一致”的步骤，使用了完备性定理，@sec:lsk-limits表明二阶逻辑没有具有有限推导的完备证明系统。
:::

## 练习题

::: solution exr:lsk-small-claims
1. 假设不成立。那么对每个$n$，集合$T \cup \{ \neg \sigma, \lambda_n \}$都有一个模型。因此，$T \cup \{ \neg \sigma \} \cup \{ \lambda_n : n \geq 1 \}$的每一个有限子集都有一个模型，由@thm:lsk-compactness可知，整个集合也有一个模型。这是一个无限模型，其中$T$成立，而$\sigma$为假。
2. 加上常数$c, c_0, c_1, \dots$，并添加句子$c_i < c$和$\neg c_i = c_j$用于$i \neq j$。在$(\mathbb{N}, <)$中，对于$c_i$的互异小值和$c$的一个大值，有限部分成立。不包含常数的该模型是$\operatorname{Th}(\mathbb{N}, <)$的一个模型，且$c$的值有无穷多个在其下方的元素。
3. 加上常数$c_i$，以及句子$P(c_i)$和$\neg c_i = c_j$用于$i \neq j$。一个有限部分提及$m$个常数，并在$T$的一个模型中满足，其中$P$有$m$个元素。由紧致性可知整个集合有一个模型，在该模型中$P$是无限的。
:::

::: solution exr:lsk-q-substructures
$(\mathbb{Z}, <)$ 不是：$\exists y \, (x_1 < y \wedge y < x_2)$在$\mathbb{Q}$中于$0, 1$为真，在$\mathbb{Z}$中为假。集合$\{0\}$不是：$\exists y \, (y < x)$在$\mathbb{Q}$中于$0$为真。正有理数和$(0, 1)$中的有理数是。设$F$为子结构中的有限元素集，且$b \in \mathbb{Q}$。一个在有限多个区间上线性的映射，其断点为有理数，且在这些断点处取值为有理数，是从$(\mathbb{Q}, <)$到自身的同构。选取这样的映射，使其固定$F$，并将$b$映射入子结构，如@ex:lsk-q-in-r所示。若$F$为空，则平移$x \mapsto x - b + \tfrac{1}{2}$成立。然后应用@exr:lsk-automorphisms。
:::

::: solution exr:lsk-finite-filters
设$G$是$I$上的一个真滤子。它有有限多个成员，因此所有成员的交集$X$属于$G$，且$X \neq \emptyset$因为$G$是真滤子。每个包含$X$的超集都属于$G$，每个$G$的成员都包含$X$。所以$G$是$X$的主滤子。反过来，每一个非空集合$X$都能给出一个真滤子。因此共有$2^n - 1$个真滤子，而$G$是超滤子当且仅当$X$只有一个元素，这给出了$n$个超滤子。对于$I = \{0, 1, 2\}$，七个滤子分别是$\{0\}$、$\{1\}$、$\{2\}$、$\{0, 1\}$、$\{0, 2\}$、$\{1, 2\}$和$I$，其中前三个是超滤子。
:::

::: solution exr:lsk-finite-ultrapower
设 $a \colon I \to A$，其值为 $v_1, \dots, v_m$。则 $I$是集合 $a^{-1}(v_j)$的并集，因此其中一个包含于 $U$，且 $a \sim_U$为常值函数 $v_j$。所以对角映射是满射。它也是单射，因为它是初等嵌入（@prop:lsk-diagonal）。一个既是满射又是初等嵌入的映射是同构。
:::

::: solution exr:lsk-finite-variants
1. 这样的集合对每个$m$都会有包含$2m$个元素的模型，因此由@prop:lsk-large-finite-models可知它有一个无限模型。
2. 一个结构满足所有$\lambda_n$当且仅当它对每个$n$至少有$n$个元素。如果有限多条句子都有无限结构作为模型，那么它们的合取将构成一条这样的句子，该句子@prop:lsk-finite-not-axiomatizable排除了这种情况。
:::

::: solution exr:lsk-char-zero
假设一个有限集成立，令$\sigma$为其成员的合取。则$\sigma$在特征为$0$的每个域中成立。由@prop:lsk-char-p可知，它在每个大的素数$p$对应的$\mathbb{F}_p$中成立。但$\mathbb{F}_p$的特征不是$0$，因此它不是该集合的一个模型。
:::

::: solution exr:lsk-shifted-n
映射 $n \mapsto n - 1$是从 $\mathbb{N} \setminus \{0\}$ 到 $\mathbb{N}$ 的双射，并保持顺序，因此是同构，且 $\mathfrak{A} \equiv \mathfrak{B}$ 由 @thm:fol-isomorphism-invariance 得出。设 $\varphi(x) = \neg \exists y \, (y < x)$ 和 $a = 1$。则 $\mathfrak{A} \models \varphi[1]$，因为 $1$ 是 $A$ 的最小元素，且 $\mathfrak{B} \models \varphi[1]$ 不成立，因为 $0 < 1$。该检验在 $1$ 处遗漏了 $\exists y \, (y < x)$ 的见证 $0$。
:::

::: solution exr:lsk-char-p-converse
假设在每个特征为$0$的域中，$\sigma$不成立。则在每个这样的域中，$\neg \sigma$成立，且由@prop:lsk-char-p可知存在$N$，使得在每个特征为$p > N$的域中，$\neg \sigma$成立。这与对无限集合中的素数$p > N$的假设矛盾。以$\sigma = \exists x \, (x \cdot x = 1 + 1)$为例，它在$\mathbb{Q}$中不成立，在$\mathbb{R}$中成立。若$2$是$\mathbb{F}_p$中的平方，则它在每个包含$\mathbb{F}_p$的特征为$p$的域中也是平方。存在无穷多个这样的$p$：给定素数$p_1, \dots, p_k$，令$P$为其乘积，$q$为$2 P^2 - 1$的一个素因子，则$q$为奇数，不同于每个$p_i$，且$2 \equiv (P^{-1})^2$模$q$。
:::

::: solution exr:lsk-compute
对于质数$p < 200$，有$46$个质数。数据：

- $\neg (1 + 1 = 0)$仅在$p = 2$处失效。
- $\exists x \, (x \cdot x = 1 + 1)$在$25$类质数上失效，其中包含$3, 5, 11, 13$和$197$。
- $\exists x \, (x \cdot x + 1 = 0)$在$24$类质数上失效，其中包含$3, 7, 11, 19$和$199$。
- $\exists x \, (x \cdot x + 1 + 1 = 0)$在$25$类质数上失效，其中包含$5, 7, 13, 23$和$199$。
- 最后三个的析取在所有$46$素数上成立。
- $\exists x \, \exists y \, (x \cdot x + y \cdot y + 1 = 0)$对所有$46$个质数成立。
- $\forall x \, (x \cdot x \cdot x = x)$仅在$2$和$3$处成立。
- $\forall x \, \exists y \, (y \cdot y \cdot y = x)$在$21$素数处失效，恰好在$p$素数上，其中$p \equiv 1 \pmod 3$处于$7$到$199$的范围内。
- 逆元的句子在所有$46$个素数上成立。

对数据中所有足够大的$p$成立的语句是$\neg (1 + 1 = 0)$，即析取式、包含$x \cdot x + y \cdot y + 1$的语句，以及关于逆元的语句。其中，$\neg (1 + 1 = 0)$和关于逆元的语句在$\mathbb{Q}$中成立。析取式和包含$x \cdot x + y \cdot y + 1$的语句在$\mathbb{Q}$中不成立，因此再次表明@prop:lsk-char-p的逆命题不成立。析取式在$\mathbb{F}_p$中成立，因为该处两个非平方元的乘积是平方元，且$(-1) \cdot 2 = -2$。立方映射$x \mapsto x^3$是$\mathbb{F}_p$上的双射，当且仅当$3$不能整除$p - 1$，这是代数中的一个事实，这也解释了这一规律。
:::

::: solution exr:lsk-ultrapower-order
在第$i$列、第$d(i) + d(i) = 2i = e(i)$列，因此$d + d = e$在所有列中成立。$d(i) < e(i)$在$i \geq 1$中成立，且该集合的补集是有限的，因此它属于$U$。由@thm:lsk-los可知，$d$满足$\exists y \, (y + y = x)$在$\mathfrak{M}$中当且仅当列的集合$i$中满足$i$为偶数的列属于$U$。否则，奇数列$i$的集合属于$U$，且$d$满足$\exists y \, (S(y + y) = x)$。
:::

::: solution exr:lsk-los-forall
写出$X = \| \psi[\vec{a}] \|$和$Y = \| \chi[\vec{a}] \|$。然后写出$\| (\psi \to \chi)[\vec{a}] \| = (I \setminus X) \cup Y$。由并集的性质和第4部分，它属于$U$当且仅当$X \notin U$或$Y \in U$，而由归纳假设，这表示在超积中$\psi$不成立或$\chi$成立。对$\leftrightarrow$，该集合是$(X \cap Y) \cup ((I \setminus X) \cap (I \setminus Y))$，它属于$U$当且仅当$X$与$Y$都属于$U$，或者都不属于。对$\forall y \, \psi$，设$Z$为满足下列条件的$i$所构成的集合：在$\vec{a}(i)$处$\psi$成立，并且对每个$b \in A_i$。若$Z \in U$，则对每个$b$，乘积$\| \psi[\vec{a}, b] \| \supseteq Z$属于$U$，所以对每个$[b]$，在$[b]$处$\psi$成立。若$Z \notin U$，则$I \setminus Z \in U$。选取$b(i) \in A_i$，使$\psi$在$\vec{a}(i), b(i)$处对$i \notin Z$不成立，并为$i \in Z$任取$b(i)$。于是$\| \psi[\vec{a}, b] \|$不与$I \setminus Z$相交，因此它不在$U$中，且$\psi$在$[b]$处不成立。$\neg$、$\to$、$\leftrightarrow$和$\forall$的情形用到第4部分，而对于不是超滤子的滤子，它们都不成立。
:::

::: solution exr:lsk-automorphisms
设$\mathfrak{B} \models \varphi[a_1, \dots, a_n, b]$，其中$a_i \in A$且$b \in B$。设$h$固定$F = \{ a_1, \dots, a_n \}$，使$h(b) \in A$成立。由@thm:fol-isomorphism-invariance得$\mathfrak{B} \models \varphi[a_1, \dots, a_n, h(b)]$，因此满足塔斯基-沃特测试。@ex:lsk-q-in-r为$(\mathbb{Q}, <) \subseteq (\mathbb{R}, <)$构造了这样的映射$h$，而@exr:lsk-q-substructures的解法对$\mathbb{Q}$的子集也给出了这样的映射。
:::

::: solution exr:lsk-elementary-union
$A$的每个组都落在某个$A_k$中，所以$\mathfrak{A}$是良定义的，且$\mathfrak{A}_k \subseteq \mathfrak{A}$。由@prop:lsk-elementary-chain，$\mathfrak{A}_k \preccurlyeq \mathfrak{A}_m$对$k \leq m$成立。对$\varphi$归纳，同时证明对所有$k$的命题。原子公式由@prop:fol-substructure-qf得，连接词由归纳假设得。设$\varphi = \exists y \, \psi$，且$\vec{a}$在$A_k$中。由归纳假设，$A_k$中$\mathfrak{A}_k$的见证也是$\mathfrak{A}$的见证。若$\mathfrak{A} \models \psi[\vec{a}, b]$且$b \in A_m$，$m \geq k$，则由归纳假设$\mathfrak{A}_m \models \psi[\vec{a}, b]$，故$\mathfrak{A}_m \models \varphi[\vec{a}]$；又因$\mathfrak{A}_k \preccurlyeq \mathfrak{A}_m$，$\mathfrak{A}_k \models \varphi[\vec{a}]$。情形$\forall$同法处理，换用$\neg \exists y \, \neg \psi$。
:::

::: solution exr:lsk-finite-below
假设$T$是一个这样的集合。那么$(\mathbb{N}, <)$是$T$的一个模型。对$i \neq j$添加常量$c, c_0, c_1, \dots$以及句子$c_i < c$和$\neg c_i = c_j$。有限部分有模型$(\mathbb{N}, <)$，其中$c$的值很大。整个集合的模型有一个元素，其下方有无穷多个元素，矛盾。每个元素下方都只有有限多个元素的线性序是良序。在非空子集中取一个元素$x$。子集中不大于$x$的元素只有有限多个，其中最小者就是子集的最小元。逆命题不成立：在所有数之上加一个元素的$\mathbb{N}$是良序，而新元素下方有无穷多个元素。
:::

::: solution exr:lsk-connected
假设$T$的模型是连通图。令$\delta_0$为$\neg c = d$，$\delta_1$为$\neg E(c, d)$，对于$n \geq 2$，令$\delta_n$为
$$ \neg \exists x_1 \cdots \exists x_{n - 1} \, (E(c, x_1) \wedge E(x_1, x_2) \wedge \dots \wedge E(x_{n - 1}, d)) . $$
一个有限子集$T \cup \{ \delta_n : n \geq 0 \}$仅在$\delta_n$处成立，且针对$n \leq m$。取顶点为$0, 1, \dots, m + 1$、边连接$i$与$i + 1$，并包含$c = 0$和$d = m + 1$的路径。该路径是连通的，从$0$出发长度为$n$的行走最多移动$n$步，因此无法到达$m + 1$，对$n \leq m$成立。由紧致性可知整个集合存在模型。该模型是一个连通图，但不存在连接$c$与$d$的行走，矛盾。
:::

::: solution exr:lsk-los
公式$(\psi \vee \chi)$、$(\psi \to \chi)$、$(\psi \leftrightarrow \chi)$和$\forall y \, \psi$分别等价于$\neg (\neg \psi \wedge \neg \chi)$、$\neg (\psi \wedge \neg \chi)$、两个蕴含式的合取以及$\neg \exists y \, \neg \psi$。等价公式有相同的集合$\| \cdot \|$，在超幂中也有相同的真值。所以只需对由$\neg$、$\wedge$和$\exists$构成的公式证明该命题；@thm:lsk-los的证明处理了这三种情况。在超幂中，每一列都是$\mathfrak{B}$，所以这些集合都是$\{ i : \mathfrak{B} \models \varphi[a_1(i), \dots, a_n(i)] \}$。
:::

::: solution exr:lsk-skolem
令$J_0 = \mathbb{N}$。若$J_k \cap S_k$是无限的，令$J_{k + 1} = J_k \cap S_k$；否则令$J_{k + 1} = J_k \setminus S_k$，它是无限的。取$j_k \in J_{k + 1}$使$j_k > j_{k - 1}$，并令$J = \{ j_0, j_1, \dots \}$。对每个$k$，所有满足$m \geq k$的元素$j_m$都在$J_{k + 1}$中，所以在$S_k$中要么有$J$中除有限多个元素外的全部元素，要么只有有限多个元素。称列表中的一个集合是大的，如果它包含$J$中除有限多个元素外的全部元素。对列表中的集合，一个集合与其补集恰有一个是大的，两个大集合的交集是大的。@thm:lsk-los的证明用到这些性质。它需要：列表包含归纳所遇到的每个集合$\| \varphi[f_1, \dots, f_n] \|$，且情形$\exists$的见证可以从这些函数中选取。最小见证给出这样的函数，而公式和函数都只有可数多个。
:::

::: solution exr:lsk-lowenheim
设$C = \{ b_0, g(b_0), g(g(b_0)), \dots \}$。它可数，因为它是$\mathbb{N}$的像。该语言只有关系符号，所以$C$是子结构$\mathfrak{C}$的论域。对$c \in C$，也有$g(c) \in C$，且$\mathfrak{B} \models \varphi[c, g(c)]$。由于$\varphi$无量词，由@prop:fol-substructure-qf得$\mathfrak{C} \models \varphi[c, g(c)]$。所以$\mathfrak{C} \models \sigma$。对于$\forall x \, \forall y \, \exists z \, \varphi$，取$g \colon B^2 \to B$以及阶段$C_0 = \{ b_0 \}$和$C_{k + 1} = C_k \cup \{ g(c, c') : c, c' \in C_k \}$。并集可数，同样的论证适用。同理，每个形如$\forall x_1 \cdots \forall x_n \, \exists y \, \varphi$且其中$\varphi$无量词的句子，以及这类句子的任意有限合取，有模型时都有可数模型。
:::
