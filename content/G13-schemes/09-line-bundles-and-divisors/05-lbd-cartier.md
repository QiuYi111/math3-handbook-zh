---
title: Cartier除子
---

## 局部方程

一个韦伊除子是若干闭子集的和。一个嘉当除子是一组局部方程。它在每个整概形上都有意义，无论其是否正规。设$X$为一个整概形，其函数域为$K = K(X)$。

::: definition def:lbd-cartier (Cartier除子) {lean="none: Mathlib has no Cartier divisors"}
$X$上的一个**嘉当除子**由开覆盖$X = \bigcup_i U_i$给出，其中$U_i$非空，且有元素$f_i \in K^\times$，使得对所有$i, j$都有$f_i/f_j \in \mathcal{O}_X(U_i \cap U_j)^\times$。这些$f_i$称为其*局部方程*。若对所有$i, j$都有$f_i/g_j \in \mathcal{O}_X(U_i \cap V_j)^\times$，两组$(U_i, f_i)$和$(V_j, g_j)$确定同一个嘉当除子。
:::

所以嘉当除子是商层$\mathcal{K}^\times/\mathcal{O}_X^\times$的整体截面，其中$\mathcal{K}$是取值为$K$的常值层。由于$X$不可约，对每个非空开集$U$都有$\mathcal{K}(U) = K$。我们用加法记这个群：$D + E$的局部方程$f_ig_i$定义在同一个覆盖上。对于$f \in K^\times$，*主*嘉当除子$\operatorname{div} f$在$X$上只有一个局部方程$f$。若$D - E$是主除子，则记$D \sim E$。

在非整概形上，需要一个替代$\mathcal{K}$的层。用各项$\mathcal{O}_X(U)$的全分式环来描述的通常做法，一般不能给出预层。Kleiman 阐述了由此产生的错误[@kleiman1979]。我们不需要这个层。

::: definition def:lbd-sheaf-of-divisor (除子的层) {lean="none: the definition uses Cartier divisors, which Mathlib does not have"}
设$D$是$X$上的嘉当除子，在$U_i$上的局部方程为$f_i$。**嘉当除子的层**$D$是$\mathcal{K}$的子模$\mathcal{O}_X(D)$，它在$U_i$上由$f_i^{-1}$生成。
:::

它定义明确，因为$f_i^{-1}$和$f_j^{-1}$在$U_i \cap U_j$上相差一个单位。它可逆，在$U_i$上以$f_i^{-1}$为基。非零的$g \in K$是$\mathcal{O}_X(D)$在$U_i$上的截面，当且仅当$gf_i \in \mathcal{O}_X(U_i)$。因此，截面就是极点不超过$D$所允许范围的函数。

::: example ex:lbd-hyperplane (一个超平面的倍数)
设$A$为整环，$H = V_+(x_0)$在$\mathbb{P}^n_A$中，在$U_i$上的局部方程为$x_0/x_i$。层$\mathcal{O}(dH)$在$U_i$上以$(x_i/x_0)^d$为基。所以$s \mapsto s/x_0^d$是同构$\mathcal{O}(d) \to \mathcal{O}(dH)$。对$d \geq 0$和$n \geq 1$，截面是形如$F/x_0^d$的分式，其中$F$为次数$d$的形式。
:::

::: theorem thm:lbd-cartier-pic (Cartier除子与线丛) {lean="none: the statement uses Cartier divisors, which Mathlib does not have"}
设$X$为整概形。

1. 映射$D \mapsto \mathcal{O}_X(D)$是从 Cartier 除子到$\mathcal{K}$的可逆子模的双射。它满足$\mathcal{O}_X(D) \otimes \mathcal{O}_X(E) \cong \mathcal{O}_X(D + E)$和$\mathcal{O}_X(D)^\vee \cong \mathcal{O}_X(-D)$。
2. 我们有$\mathcal{O}_X(D) \cong \mathcal{O}_X(E)$当且仅当$D \sim E$。
3. $X$上的每个可逆层都同构于某个$\mathcal{O}_X(D)$。

因此，Cartier 除子群模去主除子后，同构于$\operatorname{Pic}(X)$。
:::

::: proof
1. 设$\mathcal{L} \subseteq \mathcal{K}$可逆，它在每个覆盖开集上有基$e_i \in K^\times$。由于两个基相差一个单位，$f_i = e_i^{-1}$是一个 Cartier 除子的局部方程。它是满足$\mathcal{O}_X(D) = \mathcal{L}$的唯一$D$。$K$的乘法给出一个态射$\mathcal{O}_X(D) \otimes \mathcal{O}_X(E) \to \mathcal{O}_X(D + E)$。它将基$f_i^{-1} \otimes g_i^{-1}$映到基$(f_ig_i)^{-1}$，因此是同构。对$E = -D$，我们得到对偶。
2. 由第1部分可知，只需考虑 $E = 0$。若 $D = \operatorname{div} f$，则 $\mathcal{O}_X(D) = \mathcal{O}_Xf^{-1} \cong \mathcal{O}_X$。反之，设 $\mathcal{O}_X \to \mathcal{O}_X(D)$是同构映射，且 $h \in K^\times$是 $1$的像。则 $\mathcal{O}_X(D) = \mathcal{O}_Xh = \mathcal{O}_X(\operatorname{div} h^{-1})$。所以 $D = \operatorname{div} h^{-1}$由第1部分得出。
3. 设$\mathcal{L}$可逆，$\eta$是$X$的泛点。茎$\mathcal{L}_\eta$是$\mathcal{O}_{X, \eta} = K$上的$1$维向量空间。选取一个同构$\mathcal{L}_\eta \cong K$。对非空开集$U$，映射$\mathcal{L}(U) \to \mathcal{L}_\eta$给出一个态射$\mathcal{L} \to \mathcal{K}$。它是单射：在$\mathcal{L}$有基的开集上，它先取函数在$\eta$处的芽（@prop:schm-function-field），再乘以$K^\times$中的一个元素。因此$\mathcal{L}$同构于$\mathcal{K}$的一个可逆子模，可由第 1 部分推出结论。
:::

对于$X = \operatorname{Spec} A$（定义域为$A$），$\mathcal{K}$的可逆子模就是可逆分式理想的层。因此，该定理包含了@prop:lbd-dedekind的第一部分。

## 有效除子

如果所有局部方程都是正则函数，它们就定义了一个闭子概形。这在每个概形上都有意义。

::: definition def:lbd-effective (有效 Cartier 除子) {lean="none: the definition uses Cartier divisors, which Mathlib does not have"}
概形$X$上的**有效 Cartier 除子**是一个闭子概形$D$，其理想层$\mathcal{I}_D$可逆。等价地，$X$可以被仿射开集$\operatorname{Spec} A$覆盖，且在每个开集上$D$由方程$f = 0$给出，其中$f \in A$不是零因子。
:::

两种形式一致，因为$A \to fA$（$a \mapsto af$）是单射当且仅当$f$不是零因子。在整概形上，有效 Cartier 除子就是满足$f_i \in \mathcal{O}_X(U_i)$的 Cartier 除子。于是
$$ \mathcal{I}_D = \mathcal{O}_X(-D) , $$ {#eq:lbd-ideal-sheaf}
因为二者在$U_i$上都有基$f_i$。我们把该等式作为任意概形上有效$D$的$\mathcal{O}_X(-D)$的定义，并令$\mathcal{O}_X(D) = \mathcal{I}_D^\vee$。包含映射$\mathcal{I}_D \to \mathcal{O}_X$是$\mathcal{I}_D^\vee$的一个截面。我们称之为$\mathcal{O}_X(D)$的*典范截面*$1_D$。在整概形上，它就是函数$1 \in K$。

::: example ex:lbd-effective (允许哪些方程)
1. 在$\operatorname{Spec}\mathbb{Z}[x]$中，方程$6 = 0$给出一个有效 Cartier 除子，即$2$和$3$上方的纤维的并。方程$x^2 = 0$给出一个非约化除子。
2. 设 $X = \operatorname{Spec} k[x, \varepsilon]/(\varepsilon^2)$。方程 $x = 0$定义了一个有效 Cartier 除子，即方案 $\operatorname{Spec} k[\varepsilon]/(\varepsilon^2)$。方程 $\varepsilon = 0$则不然，因为 $\varepsilon \cdot \varepsilon = 0$。它的闭子方案是直线 $\operatorname{Spec} k[x]$，其点与 $X$相同。
3. $\mathbb{A}^2_k$的原点不是有效 Cartier 除子。它的理想$(x, y)$在原点处需要两个生成元。
:::

设$\mathcal{L}$在$X$上可逆，$s \in \Gamma(X, \mathcal{L})$是它的一个截面。*零点概形*$Z(s)$是这样一个闭子概形：在$\mathcal{L}$有基$e$的每个开集上，其理想层由$s/e$生成。换一组基会使$s/e$乘以一个单位。若每个这样的$s/e$在局部环中都不是零因子，则称截面$s$是*正则*的。在整概形上，每个非零截面$s \neq 0$都是正则的。

::: proposition prop:lbd-zeros (除数是截面的零点) {lean="none: the statement uses Cartier divisors, which Mathlib does not have"}
设$X$是一个概形。

1. 若$s$是$\mathcal{L}$的正则截面，则$Z(s)$是有效 Cartier 除子，且存在同构$\mathcal{O}_X(Z(s)) \cong \mathcal{L}$，把典范截面映到$s$。
2. 对于每个有效Cartier除子$D$，典范截面$1_D$是正则的，并且$Z(1_D) = D$。
:::

::: proof
1. 态射$\mathcal{L}^\vee \to \mathcal{O}_X$（$\lambda \mapsto \lambda(s)$）把对偶基$e^\vee$映到$s/e$。因此它的像是$Z(s)$的理想层；又因$s$正则，它是单射。所以$\mathcal{I}_{Z(s)} \cong \mathcal{L}^\vee$。对偶同构为$\mathcal{L} \cong \mathcal{O}_X(Z(s))$。在此同构下，$s$对应于$\lambda \mapsto \lambda(s)$在$\mathcal{L}^\vee$上的映射，即$\mathcal{I}_{Z(s)}$的包含映射。
2. 设$f$是$D$的局部方程。则$f$是$\mathcal{I}_D$的一个基，且$1_D = f \cdot f^\vee$。因此$1_D/f^\vee = f$。
:::

对于@sec:lbd-opening的理想$P$，$\widetilde{P}$的截面$2$的零点概形是$\operatorname{Spec} A/P$，即一个约化点。因此$\widetilde{P} \cong \mathcal{O}_X(P)$，其中$P$作为除子。作为理想层，$\widetilde{P} = \mathcal{O}_X(-P)$。两者都成立，因为$2P \sim 0$。

::: check chk:lbd-cartier
1. 求点$(1 : 1)$的 Cartier 除子在$\mathbb{P}^1_k$上的局部方程。它的层是哪个$\mathcal{O}(d)$？
2. 设$D$是点$0$在$\mathbb{A}^1_k$上的除子。求$\Gamma(\mathbb{A}^1_k, \mathcal{O}(nD))$，其中$n \in \mathbb{Z}$。
3. 元素$x$、$y$、$x + y$中，哪一个在$\operatorname{Spec} k[x, y]/(xy)$上定义了有效 Cartier 除子？
4. $\mathbb{P}^2_k$上的层$\mathcal{O}(1)$有截面$x_0$，$\mathcal{O}(3)$有截面$x_0x_1^2$。求零点概形，并指出在哪些点$Z(x_0x_1^2)$不是约化的。
:::
