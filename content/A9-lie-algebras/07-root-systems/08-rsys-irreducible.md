---
title: 不可约根系
---

$A_1 \times A_1$的图由两条互不相干的直线组成。其他三幅图不是这样分裂的。

## 正交部分

::: definition def:rsys-irreducible (不可约根系)
若根系$\Phi$不能写成两个非空子集$\Phi_1$和$\Phi_2$的并，且对所有$\alpha \in \Phi_1$和$\beta \in \Phi_2$都有$(\alpha, \beta) = 0$，则称它为**不可约根系**。否则称为可约。
:::

::: lean def:rsys-irreducible
:::

两个这样的子集没有公共元素$\alpha$，因为$(\alpha, \alpha) \neq 0$。设$E_i$为$\Phi_i$的张成空间。则$E = E_1 \oplus E_2$，且这两个空间正交。我们有$\Phi \cap E_1 = \Phi_1$，因为$\Phi_2 \cap E_1$中的根会与自身正交。对$\alpha, \beta \in \Phi_1$，根$s_\alpha(\beta)$在$E_1$中，所以也在$\Phi_1$中。因此$\Phi_1$是$E_1$中的根系；同理，$\Phi_2$是$E_2$中的根系。我们称$\Phi$为$\Phi_1$和$\Phi_2$的正交并。这一说法也适用于多于两个部分的情形。

反过来，设$\Phi_1$和$\Phi_2$分别是$E_1$和$E_2$中的根系。则$\Phi_1 \cup \Phi_2$是正交和$E_1 \oplus E_2$中的根系。属于其中一部分的根的反射固定另一部分，新的配对关系为$0$。这就解释了名称$A_1 \times A_1$的由来。

::: proposition prop:rsys-decomposition (分解为不可约部分) {lean="none: Mathlib has no decomposition of a root system into irreducible parts"}
每一个根系$\Phi$都是不可约根系$\Phi_1, \dots, \Phi_m$的正交并集。这些$\Phi$的子集在顺序上是唯一的。
:::

::: proof
对$\alpha, \beta \in \Phi$，若存在根链$\alpha = \gamma_0, \gamma_1, \dots, \gamma_k = \beta$，满足$k \geq 0$且对$1 \leq i \leq k$有$(\gamma_{i-1}, \gamma_i) \neq 0$，则记作$\alpha \sim \beta$。这是一个等价关系。设$\Phi_1, \dots, \Phi_m$为其等价类。

*存在性。* 不同类中的根彼此正交，否则它们会形成一条链。所以$\Phi$是各$\Phi_i$的正交并，且每个$\Phi_i$都是其张成空间中的根系。假设$\Phi_i = A \cup B$，其中两个子集非空且正交。一条链从$A$中的一个根连到$B$中的一个根。链上所有根都属于同一个类$\Phi_i$，因此链上存在相邻的两个根，前一个在$A$中，后一个在$B$中。它们正交，矛盾。

*唯一性。* 设$\Phi$是不可约根系$\Psi_1, \dots, \Psi_p$的正交并。链中相邻的两个根不正交，因此它们属于同一个$\Psi_j$。所以整条链都在同一个$\Psi_j$中，每个类$\Phi_i$都包含在某个$\Psi_j$中。因此每个$\Psi_j$是若干类的并，而这些类彼此正交。由于$\Psi_j$不可约，它只能是一个类。所以$\{\Psi_1, \dots, \Psi_p\} = \{\Phi_1, \dots, \Phi_m\}$。
:::

## 基决定不可约性

要检验一个大的根系，只需考察$\ell$个向量。

::: proposition prop:rsys-irreducible-base (由基判定不可约性) {lean="none: Mathlib does not state irreducibility of a root system in terms of a base"}
设$\Delta$为$\Phi$的基。则$\Phi$可约，当且仅当$\Delta$是两个相互正交的非空子集的并。
:::

::: proof
先假设$\Phi$是$\Phi_1$和$\Phi_2$的正交并。令$\Delta_i = \Delta \cap \Phi_i$。这些集合两两正交，其并为$\Delta$。若$\Delta_1$为空，则$\Delta \subseteq \Phi_2$，于是$\Phi_1$中的根会与$E$的基$\Delta$正交。因此它就是$0$，这不可能。所以$\Delta_1$非空；同理$\Delta_2$也非空。

现在假设$\Delta = \Delta_1 \cup \Delta_2$，其中两个子集非空且正交，并设$E_i$为$\Delta_i$的张成空间。我们断言，每个根都在$E_1$或$E_2$中。只需对正根$\beta$证明这一点，并对$\operatorname{ht}(\beta)$用归纳法。高度为$1$时，该根是单根。设高度大于此。由@prop:rsys-add-simple得$\beta = \beta' + \alpha$，其中$\beta' \in \Phi^+$且$\alpha \in \Delta$。由归纳法，$\beta'$在$E_1$或$E_2$中，不妨设$\beta' \in E_1$。若$\alpha \in \Delta_1$，则$\beta \in E_1$。若$\alpha \in \Delta_2$，则$(\beta', \alpha) = 0$，且
$$ s_\alpha(\beta) = s_\alpha(\beta') + s_\alpha(\alpha) = \beta' - \alpha $$
也是一个根。它在$\alpha$处的系数是$-1$，且在$\Delta_1$中某个元素处的系数为正。这与（B2）矛盾，所以这种情况不会出现。这就证明了断言。因此$\Phi$是$\Phi \cap E_1$与$\Phi \cap E_2$的并。这两个集合正交，且分别包含$\Delta_1$和$\Delta_2$，因此都非空。
:::

所以$A_2$、$B_2$和$G_2$都是不可约的，因为它们的两个单根不正交。

## 简单代数

$\Phi$的各部分对李代数意味着什么？

::: theorem thm:rsys-simple-irreducible (简单代数与不可约根系)
设$L$是$\mathbb{C}$上的半单李代数，具有极大环子代数$H$和根系$\Phi$。则$L$是单李代数，当且仅当$\Phi$不可约。
:::

::: proof
我们证明：$L$不是单李代数，当且仅当$\Phi$可约。由（R1），存在根，且$[L_\alpha, L_{-\alpha}] \neq 0$。所以$L$不是交换的，而“不是单的”意味着存在一个既不是$0$也不是$L$的理想。

*$\Phi$的分裂给出一个理想。* 设$\Phi$是$\Phi_1$和$\Phi_2$的正交并，两者均非空。设$H_1$为所有满足$\alpha \in \Phi_1$的元素$t_\alpha$的张成空间（@cor:rtsp-form-on-h），并令
$$ I = H_1 \oplus \bigoplus_{\alpha \in \Phi_1} L_\alpha . $$ {#eq:rsys-ideal}
我们证明$I$是一个理想。由于$L = H \oplus \bigoplus_{\beta \in \Phi} L_\beta$，只需将$I$与$H$相乘，并与每一个$L_\beta$相乘。我们有$[H, H_1] = 0$和$[H, L_\alpha] \subseteq L_\alpha$。对于$\beta \in \Phi$、$\alpha \in \Phi_1$和$x \in L_\beta$，我们有$[x, t_\alpha] = -\beta(t_\alpha)x = -(\beta, \alpha)x$。这在$I$中成立当且仅当$\beta \in \Phi_1$，并且在$0$中成立当且仅当$\beta \in \Phi_2$。尚需考虑括号$[L_\beta, L_\alpha] \subseteq L_{\alpha + \beta}$。

- 若$\beta \in \Phi_2$，则$(\alpha + \beta, \alpha) = (\alpha, \alpha) \neq 0$且$(\alpha + \beta, \beta) = (\beta, \beta) \neq 0$。所以$\alpha + \beta$不是$0$，且它既不与$\Phi_1$正交，也不与$\Phi_2$正交。所以它不是根，该括号为$0$。
- 如果$\beta \in \Phi_1$和$\alpha + \beta$是根，则它在$\Phi_1$的张成空间中。因此它在$\Phi_1$中，括号内的元素在$I$中。
- 若$\beta = -\alpha$，则由@lem:rtsp-root-facts，该括号属于$\mathbb{C}t_\alpha \subseteq H_1$。
- 若$\beta \in \Phi_1$，且$\alpha + \beta$既不是根也不是$0$，则该括号为$0$。

所以$I$是一个理想。它不等于$0$，因为$\Phi_1$非空。它不等于$L$，因为它不含满足$\beta \in \Phi_2$的$L_\beta$。所以$L$不是单李代数。

*理想给出$\Phi$的分裂。* 设$I$是$L$的一个理想，满足$I \neq 0$和$I \neq L$，并令$J = I^{\perp}$，即关于Killing形式的正交补。由@lem:kill-split，$J$是理想，且$L = I \oplus J$、$[I, J] = 0$。所以也有$J \neq 0$和$J \neq L$。当$h \in H$时，$\operatorname{ad} h$保持这两个理想不变。由@prop:rtsp-weight-decomposition的第2部分，$I$是$I \cap H$与各空间$I \cap L_\alpha$的直和，对$J$也有同样的结论。比较$L = I \oplus J$中权重为$\alpha$的部分，得到$L_\alpha = (I \cap L_\alpha) \oplus (J \cap L_\alpha)$。由于$\dim L_\alpha = 1$，直线$L_\alpha$在$I$或$J$中，但不会同时在两者中。设$\Phi_I$和$\Phi_J$为这两组根。则$\Phi$是它们的不交并。

*两个集合正交。* 设$\alpha \in \Phi_I$和$\beta \in \Phi_J$。余根$h_\alpha$属于$[L_\alpha, L_{-\alpha}] \subseteq I$，因为$L_\alpha \subseteq I$，且$I$是理想。所以$[h_\alpha, L_\beta] \subseteq [I, J] = 0$。但$h_\alpha$在$L_\beta$上的作用为$\beta(h_\alpha) = \langle\beta, \alpha\rangle$。所以$(\beta, \alpha) = 0$。

*两个集合非空。* 假设$\Phi_I$为空。则$I \subseteq H$，且每个$L_\beta$都在$J$中。对$x \in I$，我们得到：对所有$\beta \in \Phi$有$\beta(x)L_\beta = [x, L_\beta] \subseteq [I, J] = 0$。根张成$H^*$，所以$x = 0$且$I = 0$，矛盾。同理，$\Phi_J$非空。所以$\Phi$可约。
:::

::: lean thm:rsys-simple-irreducible
:::

理想@eq:rsys-ideal包含$L_\alpha$，也包含$L_{-\alpha}$和$h_\alpha$，因此它包含@thm:rtsp-sl2-of-root中整个代数$S_\alpha \cong \mathfrak{sl}_2$。一般而言，$L$的单理想对应于$\Phi$的不可约部分（@exr:rsys-simple-irreducible）。

::: example ex:rsys-so4-reducible ($\mathfrak{so}_4$和$\mathfrak{sl}_3$)
$\mathfrak{so}_4$的四个根构成$A_1 \times A_1$，它是可约的。这两部分给出了@ex:rtsp-so4的两个同构于$\mathfrak{sl}_2$的理想。我们按证明的过程进行。设$\Phi_1 = \{\pm(\varepsilon_1 - \varepsilon_2)\}$和$\Phi_2 = \{\pm(\varepsilon_1 + \varepsilon_2)\}$，并令$a_1 = E_{11} - E_{33}$和$a_2 = E_{22} - E_{44}$。由@eq:rtsp-classical-coroots可知，空间$H_1$由$a_1 - a_2$张成。利用@prop:rtsp-classical-roots的根向量，@eq:rsys-ideal对$\Phi_1$和对$\Phi_2$给出结果。
$$ \begin{aligned} I &= \mathbb{C}(a_1 - a_2) \oplus \mathbb{C}(E_{12} - E_{43}) \oplus \mathbb{C}(E_{21} - E_{34}), \\ J &= \mathbb{C}(a_1 + a_2) \oplus \mathbb{C}(E_{14} - E_{23}) \oplus \mathbb{C}(E_{41} - E_{32}) . \end{aligned} $$
向量$\pm2\varepsilon_1$和$\pm2\varepsilon_2$不是根，因此$I$和$J$的根向量可交换。$\varepsilon_1 + \varepsilon_2$在$a_1 - a_2$上的作用是$0$，$\varepsilon_1 - \varepsilon_2$在$a_1 + a_2$上的作用是$0$。所以$[I, J] = 0$。Killing 型是$\operatorname{tr}(xy)$的倍数，且它在$x \in I$和$y \in J$上取值$0$。由于$L = I \oplus J$，我们得到$J = I^{\perp}$。由此，证明的后半部分由$I$重新得到$\Phi_I = \Phi_1$和$\Phi_J = \Phi_2$。

根系$A_2$不可约，因此$\mathfrak{sl}_3$是单的。
:::

::: pitfall pit:rsys-orthogonal-roots
两个正交的根不会使根系可约。在$B_2$中，简单根$\alpha_1$与$\alpha_1 + 2\alpha_2$正交。链$\alpha_1$、$\alpha_2$、$\alpha_1 + 2\alpha_2$把它们连接起来。
:::

::: check chk:rsys-irreducible
1. 一个根系是$A_2$与$B_2$的正交并集。求其秩、根的个数以及室的个数。
2. 存在有$10$个根、秩为$2$的根系吗？存在有$10$个根、秩为$3$的根系吗？
3. 设$L$是半单的，且$\dim H = 1$。证明$L$是单的。
:::
