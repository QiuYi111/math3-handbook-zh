---
title: 双重中心化定理
---

A3 定义了群中元素的中心化子，用于类方程（@thm:act-class-equation）。同样的想法用于子代数，用来衡量子代数在中心单代数中的位置。

## 中心化子

::: definition def:csa-centralizer (一个子代数的中心化子)
设$B$是代数$A$的一个子代数。子代数$B$在$A$中的**中心化子**是
$$ C_A(B) = \{ x \in A : xb = bx \text{ for all } b \in B \} . $$
:::

::: lean def:csa-centralizer
:::

集合$C_A(B)$是$A$的子代数。又$C_A(A)$是$A$的中心，$C_A(k) = A$且$B \subseteq B'$，因此$C_A(B') \subseteq C_A(B)$。每个子代数都包含在它自身中心化子的中心化子中：$B \subseteq C_A(C_A(B))$。若$B$可交换，则$B \subseteq C_A(B)$。

**四元数中的复数。** 设$\mathbb{C} = \mathbb{R} + \mathbb{R}i$包含在$\mathbb{H}$中。@prop:csa-quaternion-simple的证明给出：对$a = -1$有$ix - xi = 2x_2\, ij - 2x_3\, j$。所以$x$与$i$可交换当且仅当$x_2 = x_3 = 0$，且$C_{\mathbb{H}}(\mathbb{C}) = \mathbb{C}$。这里$\dim \mathbb{C} \cdot \dim C_{\mathbb{H}}(\mathbb{C}) = 2 \cdot 2 = \dim \mathbb{H}$。

**复数$M_2(\mathbb{R})$。** 矩阵$\begin{bmatrix} a & -b \\ b & a \end{bmatrix}$构成$K \cong \mathbb{C}$的子域$M_2(\mathbb{R})$。矩阵$\begin{bmatrix} p & q \\ r & s \end{bmatrix}$与$\begin{bmatrix} 0 & -1 \\ 1 & 0 \end{bmatrix}$可交换当且仅当$s = p$且$q = -r$。因此$C(K) = K$，且再次$2 \cdot 2 = 4$。

## 定理

::: lemma lem:csa-centralizer-tensor (张量积中的中心化子) {lean="none: the proof needs a basis of the field factor and a coordinate argument in the tensor product, a long argument that is not in Lean yet"}
设$B$是$A$的子代数，且$E$是代数。在$A \otimes E$中，
$$ C_{A \otimes E}(B \otimes 1) = C_A(B) \otimes E . $$
:::

::: proof
右边包含在左边中。设$z = \sum_t a_t \otimes e_t$与$B \otimes 1$可交换，且$e_t$线性无关。对任意$b \in B$，有$0 = \sum_t (ba_t - a_tb) \otimes e_t$，所以由@thm:tnsm-free得每个$ba_t = a_tb$。因此每个$a_t \in C_A(B)$。
:::

::: theorem thm:csa-double-centralizer (双重中心化定理) {lean="none: the double centralizer theorem is not in Mathlib"}
设$A$是$k$上的中心单代数，设$B$是$A$的一个简单子代数，且$C = C_A(B)$。

1. $C$是单的，且$\dim_k B \cdot \dim_k C = \dim_k A$。
2. $C_A(C) = B$，且$C$的中心是$B$的中心。
3. 若$B$是中心单代数，则$C$是中心单代数，且$b \otimes c \mapsto bc$是同构$B \otimes C \cong A$。
:::

我们称之为**双重中心化定理**。@fig:csa-centralizer展示了子域的情形。

::: proof
设$m = \dim B$，令$E = \operatorname{End}_k(B) \cong M_m(k)$。由@thm:csa-tensor，代数$A \otimes E$是中心单的。对$b \in B$，令$\lambda_b \in E$为映射$x \mapsto bx$。映射$f(b) = b \otimes 1$和$g(b) = 1 \otimes \lambda_b$是同态$B \to A \otimes E$。由@thm:csa-skolem-noether，存在单位$u$使$g(b) = uf(b)u^{-1}$。于是用$u$作共轭，就把$f(B)$的中心化子映到$g(B)$的中心化子上。

由@lem:csa-centralizer-tensor，$f(B)$的中心化子是$C \otimes E$。映射$\varphi \in E$与每个$\lambda_b$可交换当且仅当$\varphi(bx) = b\varphi(x)$，即当且仅当$\varphi(x) = x\varphi(1)$。所以$C_E(\lambda_B)$是满足$c \in B$的映射$x \mapsto xc$的集合，它是同构于$B^{\mathrm{op}}$的代数。由@lem:csa-centralizer-tensor并交换两个因子，$g(B)$的中心化子是$A \otimes C_E(\lambda_B)$。所以
$$ C \otimes E \cong A \otimes B^{\mathrm{op}} . $$
比较维数得$\dim C \cdot m^2 = \dim A \cdot m$，这就是第 1 部分的维数关系。由@thm:csa-tensor，右边是单的。$C$的理想$I$给出$C \otimes E$的理想$I \otimes E$，所以$C$是单的。

对第 2 部分，$B \subseteq C_A(C)$。对单子代数$C$用第 1 部分，得$\dim C \cdot \dim C_A(C) = \dim A$。所以$\dim C_A(C) = \dim B$，且$C_A(C) = B$。$C$的中心是$C \cap C_A(C) = C \cap B$，$B$的中心是$B \cap C_A(B) = B \cap C$。

对第 3 部分，现在$C$的中心是$k$。由@lem:csa-commuting，$b \otimes c \mapsto bc$是同态$B \otimes C \to A$。由@thm:csa-tensor，其定义域是单的，所以它是单射。由第 1 部分，两边维数都是$\dim A$。
:::

## 最大子域

$A$的一个子域是其作为域的子代数。它包含$k$，因为它是一个子代数。

::: proposition prop:csa-maximal-subfield (最大子域) {lean="none: the proof rests on the double centralizer theorem, which is not in Lean yet"}
设$A$是$k$上的中心单代数，次数为$n$，$K$是$A$的子域。则$[K : k] \leq n$，等号成立当且仅当$C_A(K) = K$。若$A = D$是除代数，则$K$是$D$的极大子域（即不包含在任何更大子域中的子域），当且仅当$[K : k] = n$。
:::

::: proof
域$K$是简单的且可交换的，所以$K \subseteq C_A(K)$。由@thm:csa-double-centralizer得$[K : k] \cdot \dim C_A(K) = n^2$。由于$[K : k] \leq \dim C_A(K)$，我们得到$[K : k]^2 \leq n^2$，等号成立当且仅当$K = C_A(K)$。

设$A = D$，设$K$为一个极大子域。对于$x \in C_D(K)$，环$K[x]$是交换的，没有零因子，且在$k$上具有有限维数。如同@cor:artw-closed的证明一样，它是一个域。因此$K[x] = K$且$x \in K$。于是$C_D(K) = K$，且$[K : k] = n$。反之，若$[K : k] = n$，则存在一个子域$L \supseteq K$满足$n \leq [L : k] \leq n$，所以$L = K$。
:::

所以$k \subset K \subset D$的前三个部分在$k$上的维数分别是$1$、$n$和$n^2$，如@fig:csa-centralizer所示。

::: figure fig:csa-centralizer {fig=a6-csa-centralizer width=0.9}
左：次数为$n$的中心除代数$D$的极大子域$K$，其中$C_D(K) = K$，$1$、$n$、$n^2$是在$k$上的维数。右：$\mathbb{R} \subset \mathbb{C} \subset \mathbb{H}$的情形，维数为$1$、$2$、$4$和$C_{\mathbb{H}}(\mathbb{C}) = \mathbb{C}$。
:::

**四元数的子域。** 设$w \in P$满足$N(w) = 1$。则$w^2 = -1$，所以$\mathbb{R} + \mathbb{R}w \cong \mathbb{C}$是子域。子域$K \neq \mathbb{R}$由@prop:csa-maximal-subfield知其度为$2$，且它包含某个$x_0 + v$，满足$0 \neq v \in P$。所以$K = \mathbb{R} + \mathbb{R}w$，且$w = \pm v/\sqrt{N(v)}$。于是$\mathbb{H}$中同构于$\mathbb{C}$的子域，对应$P = \mathbb{R}^3$中过$0$的直线（@fig:csa-maximal-subfields）。由@prop:csa-rotations，把一条直线映到另一条直线的旋转是共轭变换，所以这些子域在$\mathbb{H}$中全都共轭。

::: figure fig:csa-maximal-subfields {fig=a6-csa-maximal-subfields width=0.7}
$\mathbb{H}$ 的最大真子域。单位球面上一对相反点 $\pm w$ 构成纯四元数的子域 $\mathbb{R} + \mathbb{R}w \cong \mathbb{C}$。图中三条线分别是通过 $i$、通过 $j$ 和通过 $\frac{1}{\sqrt 3}(i + j + ij)$ 的子域。
:::

::: check chk:csa-centralizer
1. 求代数$M_3(\mathbb{Q})$中对角矩阵代数的中心化子。这个代数是单代数吗？
2. 一个中心除环对$k$的维度是$9$。最大子域的次数是多少？
3. 求$j$在$\mathbb{H}$中的中心化子。
:::
