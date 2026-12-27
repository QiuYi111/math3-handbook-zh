---
title: 同态
---

## 同态与核

::: definition def:lalg-homomorphism (李代数同态)
设$L$和$L'$是$k$上的李代数。**李代数同态**是线性映射$\varphi : L \to L'$，对所有$x, y \in L$满足$\varphi([x, y]) = [\varphi(x), \varphi(y)]$。李代数的同构是双射的同态。
:::

::: lean def:lalg-homomorphism
:::

若存在同构，记作$L \cong L'$。子代数的包含映射和商映射都是同态。迹映射$\mathfrak{gl}_n \to k$也是同态，$k$是阿贝尔的，因为$\operatorname{tr}[x, y] = 0$。由@prop:lalg-so3-cross可知，$\mathbf{v} \mapsto \hat{\mathbf{v}}$是从带有叉积的$\mathbb{R}^3$到$\mathfrak{so}_3$的同构。

同态的核是理想，因为$\varphi(y) = 0$给出$\varphi([x, y]) = [\varphi(x), 0] = 0$。像是李子代数。

对于两个李代数$L$和$M$，乘积$L \times M$是由数对组成的空间，括号为$[(x, y), (x', y')] = ([x, x'], [y, y'])$。子空间$L \times 0$和$0 \times M$是理想，且彼此交换。反过来，若$L = I \oplus J$，其中$I$和$J$是理想，则$[I, J] \subseteq I \cap J = 0$，所以$L \cong I \times J$。

## 同构定理

::: theorem thm:lalg-isomorphism (同构定理) {lean="none: this library has only the first of the four parts, not the other three"}
设$L$是一个李代数。

1. 如果$\varphi : L \to L'$是同态，那么$x + \ker \varphi \mapsto \varphi(x)$是同构$L / \ker \varphi \cong \operatorname{im} \varphi$。
2. 如果$I \subseteq J$是$L$的理想，则$J/I$是$L/I$的理想，且$(L/I)/(J/I) \cong L/J$。
3. 如果$I$是理想，$K$是$L$的李子代数，则$I + K$是李子代数，$I \cap K$是$K$的理想，且$(I + K)/I \cong K/(I \cap K)$。
4. 如果$I$是$L$的理想，则$J \mapsto J/I$是从包含$I$的$L$的理想到$L/I$的理想的一个双射，并保持包含关系。
:::

::: proof
第一部分中，@thm:quo-first-isomorphism指出$\bar{\varphi}(x + \ker \varphi) = \varphi(x)$是映射到$\operatorname{im} \varphi$的线性双射。它保持括号，因为$\bar{\varphi}([x, y] + \ker \varphi) = \varphi([x, y]) = [\varphi(x), \varphi(y)]$。

第二部分中，$x + I \mapsto x + J$是一个定义良好的同态$L/I \to L/J$到$L/J$，其核为$J/I$。第一部分给出了同构。

对于第3部分，取$a, b \in I$和$x, y \in K$。则$[a + x, b + y] = ([a, b] + [a, y] + [x, b]) + [x, y]$，其中前三项在$I$中，最后一项在$K$中。所以$I + K$是李子代数。同态$K \to (I + K)/I$，$x \mapsto x + I$，是满射，核为$I \cap K$，再由第1部分完成证明。

对于第4部分，设$q : L \to L/I$为商映射。由@thm:quo-correspondence，$J \mapsto q(J) = J/I$和$S \mapsto q^{-1}(S)$是$L$中包含$I$的子空间与$L/I$的子空间之间的互逆双射，并保持包含关系。因为$q([x, y]) = [q(x), q(y)]$，且$q$是满射，它们把理想映到理想。
:::

::: example ex:lalg-gl-mod-sl
迹是到$k$上的满射，其核为$\mathfrak{sl}_n$，所以第1部分给出$\mathfrak{gl}_n / \mathfrak{sl}_n \cong k$。由第4部分可知，$\mathfrak{gl}_n$中包含$\mathfrak{sl}_n$的理想只有$\mathfrak{sl}_n$和$\mathfrak{gl}_n$，因为$k$只有理想$0$和$k$。
:::

## 复数域上的小正交李代数

在$\mathbb{C}$上，$\mathfrak{so}_3$仍有基$L_1$、$L_2$、$L_3$，满足$[L_1, L_2] = L_3$、$[L_2, L_3] = L_1$和$[L_3, L_1] = L_2$。

对于$a \ne b$，令$M_{ab} = E_{ba} - E_{ab} = -M_{ba}$。对于互异的$a$、$b$、$c$，@eq:lalg-matrix-units在$[M_{ab}, M_{bc}]$中只留下$[E_{ba}, E_{cb}] = -E_{ca}$和$[E_{ab}, E_{bc}] = E_{ac}$两项。所以
$$ [M_{ab}, M_{bc}] = M_{ca} \quad (a, b, c \text{ distinct}), \qquad [M_{ab}, M_{cd}] = 0 \quad (\{a, b\} \cap \{c, d\} = \emptyset) . $$ {#eq:lalg-so-rule}
在特征不为$2$时，满足$a < b$的$M_{ab}$构成$\mathfrak{so}_n$的一组基。

::: proposition prop:lalg-so4 (复数域上的$\mathfrak{so}_3$和$\mathfrak{so}_4$) {lean="none: isomorphisms of matrix Lie algebras over ℂ that Mathlib does not have; the proof is a long computation"}
在$\mathbb{C}$上，$\mathfrak{so}_3 \cong \mathfrak{sl}_2$和$\mathfrak{so}_4 \cong \mathfrak{sl}_2 \times \mathfrak{sl}_2$。
:::

::: proof
在$\mathfrak{so}_3$中令$h' = 2iL_3$，$e' = L_1 + iL_2$和$f' = -L_1 + iL_2$。它们线性无关，因为$L_1 = (e' - f')/2$、$L_2 = -i(e' + f')/2$和$L_3 = -ih'/2$。利用$[L_3, L_1] = L_2$和$[L_3, L_2] = -L_1$，
$$ \begin{aligned} [h', e'] &= 2i(L_2 - iL_1) = 2(L_1 + iL_2) = 2e', \\ [h', f'] &= 2i(-L_2 - iL_1) = 2L_1 - 2iL_2 = -2f', \\ [e', f'] &= i[L_1, L_2] - i[L_2, L_1] = 2iL_3 = h'. \end{aligned} $$
所以$e \mapsto e'$，$h \mapsto h'$，$f \mapsto f'$保持@eq:lalg-sl2-table的乘法表，并且是同构$\mathfrak{sl}_2 \to \mathfrak{so}_3$。

在$\mathfrak{so}_4$中令$P_1 = M_{23}$，$P_2 = M_{31}$，$P_3 = M_{12}$，即左上角的矩阵$L_i$，再令$Q_i = M_{i4}$。当$(i, j, k)$是$(1, 2, 3)$的循环排列时，规则@eq:lalg-so-rule给出
$$ [P_i, P_j] = P_k, \qquad [P_i, Q_j] = [Q_i, P_j] = Q_k, \qquad [Q_i, Q_j] = P_k, \qquad [P_i, Q_i] = 0 . $$
例如$[P_1, Q_2] = [M_{23}, M_{24}] = -[M_{32}, M_{24}] = -M_{43} = Q_3$，以及$[Q_1, Q_2] = -[M_{14}, M_{42}] = -M_{21} = P_3$。还有$[P_1, Q_1] = [M_{23}, M_{14}] = 0$。

现在令$X_i = \tfrac12 (P_i + Q_i)$和$Y_i = \tfrac12 (P_i - Q_i)$。当$(i, j, k)$为循环排列时，
$$ [X_i, X_j] = \tfrac14 (P_k + Q_k + Q_k + P_k) = X_k, \qquad [Y_i, Y_j] = \tfrac14 (P_k - Q_k - Q_k + P_k) = Y_k . $$
对所有$i$和$j$，$[X_i, Y_j] = \tfrac14 ([P_i, P_j] - [P_i, Q_j] + [Q_i, P_j] - [Q_i, Q_j]) = 0$，因为首项与末项抵消，中间两项也抵消。所以$X_i$和$Y_i$张成的空间都是理想，乘法表与$L_i$相同，且$\mathfrak{so}_4$是它们的直和。因此$\mathfrak{so}_4 \cong \mathfrak{so}_3 \times \mathfrak{so}_3 \cong \mathfrak{sl}_2 \times \mathfrak{sl}_2$。
:::

后半部分的证明在$\mathbb{R}$上成立，因此$\mathfrak{so}_4 \cong \mathfrak{so}_3 \times \mathfrak{so}_3$在那里也成立（@fig:lalg-so4）。@exr:lalg-so4通过让$\mathfrak{sl}_2 \times \mathfrak{sl}_2$作用于$2 \times 2$矩阵，给出了另一种证明。

::: figure fig:lalg-so4 {fig=a9-lalg-so4 width=0.95}
$\mathfrak{so}_4$的六个基矩阵：上排为$P_1$、$P_2$、$P_3$，下排为$Q_1$、$Q_2$、$Q_3$。三元组$X_i = \frac12(P_i + Q_i)$和$Y_i = \frac12(P_i - Q_i)$各自都有$\mathfrak{so}_3$的乘法表，且彼此交换。
:::

复化@def:tp-complexification把实李代数$L$变为$L_{\mathbb{C}} = \mathbb{C} \otimes_{\mathbb{R}} L$，结构常数相同。所以由@prop:lalg-so4，实代数$\mathfrak{so}_3$和$\mathfrak{sl}_2(\mathbb{R})$的复化同构。但这两个实代数本身不同构。在$\mathfrak{sl}_2(\mathbb{R})$中，映射$y \mapsto [h, y]$有实特征值$2$、$0$和$-2$，而在$\mathfrak{so}_3$中，没有这样的映射具有除$0$以外的实特征值。@exr:lalg-so3-sl2r证明了这一点，第4章用Killing型解释了它。

::: check chk:lalg-homomorphisms
1. 行列式$\mathfrak{gl}_2 \to k$是李代数同态吗？
2. 求将矩阵映射到其两个对角元素的映射$\mathfrak{b}_2 \to k \times k$的核。
3. 在@prop:lalg-so4的证明中，用循环规则验证$[L_3, L_2] = -L_1$。
:::
