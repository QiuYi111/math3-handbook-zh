---
title: 群 SL(2, Z)
---

$SL(2, \mathbb{Z})$中的矩阵把$\mathbb{Z}^2$的基变成基。我们用这些基构造一棵树，它表明这个群是两个有限群的融合。

## 基之树

我们考虑$\mathbb{Z}^2$中的向量，忽略正负号，记作$\pm v$。*基对*是一个集合$\{ \pm v, \pm w \}$，使得$v, w$是$\mathbb{Z}^2$的一组基。*基三元组*是一个集合$\{ \pm u, \pm v, \pm w \}$，其中任意两个向量都构成一组基。设$T$为图，其顶点是基对和基三元组。每条边连接一个基对和包含它的每个基三元组。

设$v, w$是一组基。向量$xv + yw$与$v$构成一组基，当且仅当$y = \pm 1$；它与$w$构成一组基，当且仅当$x = \pm 1$。所以基对$\{ \pm v, \pm w \}$恰好属于两个三元组，第三个向量是$\pm(v + w)$或$\pm(v - w)$。一个三元组包含三个基对。所以$T$的度数为$2$和$3$（@fig:bsth-modular）。

::: figure fig:bsth-modular {fig=g17-bsth-modular width=0.95}
$\mathbb{Z}^2$的基之树。圆点表示基三元组，边上的方块表示基对。每个区域对应一个向量，$p, q$表示$\pm(p, q)$。围绕一个圆点的三个区域是该三元组，一个方块两侧的两个区域是该基对。
:::

::: theorem thm:bsth-sl2 (SL(2, Z) 作为一个合并群) {lean="none: Mathlib has the generators S and T and no amalgam; the statement is new"}
$T$是一棵树。群$SL(2, \mathbb{Z})$在树上无反转作用，商图是一条边。取
$$ S = \begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix} , \qquad U = \begin{pmatrix} 0 & -1 \\ 1 & 1 \end{pmatrix} , $$
对于阶数$4$和$6$，并结合$S^2 = U^3 = -I$，我们得到$SL(2, \mathbb{Z}) = \langle S \rangle *_{\langle -I \rangle} \langle U \rangle \cong \mathbb{Z}/4 *_{\mathbb{Z}/2} \mathbb{Z}/6$。
:::

::: proof
*连通性。* 我们证明每个基对$\{ \pm v, \pm w \}$都与单位向量对$e_1, e_2$相连。对$|v|^2 + |w|^2$用归纳法。设$|v| \geq |w|$，选取符号使$k = v \cdot w \geq 0$。因为$v, w$是一组基，所以$|v|^2|w|^2 = \det(v, w)^2 + (v \cdot w)^2 = 1 + k^2$。若$k = 0$，则两个向量的长度都是$1$，这对向量就是$\{ \pm e_1, \pm e_2 \}$。若$k \geq 1$，则$|w|^4 \leq 1 + k^2 < (k + 1)^2$，所以$|w|^2 \leq k$。因此$|v - w|^2 = |v|^2 - 2k + |w|^2 < |v|^2$。基对$\{ \pm v, \pm w \}$和$\{ \pm(v - w), \pm w \}$在同一个三元组中，而第二个基对的和更小。

*无回路。* 假设有一条正长度闭路，各边互不相同。它经过某个基对，我们可以从那里出发。设$\{ \pm v, \pm w \}$是这个基对，选取符号使第一个三元组包含$v + w$。我们断言，后面所有基对都有形式$\{ \pm x, \pm y \}$，其中$x$和$y$是$v$与$w$的组合，系数$\geq 0$，且系数之和增大。如果路径从基对$\{ \pm x, \pm y \}$离开，进入含$x + y$的三元组，那么下一个基对是$\{ \pm x, \pm(x + y) \}$或$\{ \pm y, \pm(x + y) \}$，此时和已经增大。基对$\{ \pm x, \pm(x + y) \}$处的另一个三元组含$2x + y$，即两个向量之和。于是情形重复。路径永远不会回到最初的基对。

*作用。* 矩阵把数对映成数对，把三元组映成三元组，所以不存在反转。设$v, w$是一组基。必要时把$w$变号后，以$v, w$为列的矩阵的行列式为$1$，它把数对$e_1, e_2$映成数对$v, w$。这对数对的稳定子由$\pm I$和$\pm S$组成，即$S$的幂。因为$Se_1 = e_2$且$Se_2 = -e_1$，矩阵$S$交换该数对上的两个三元组。因此边只有一个轨道，商图就是一条边。

*三元组。* 设$\Delta = \{ \pm e_1, \pm e_2, \pm(e_1 - e_2) \}$。我们有$Ue_1 = e_2$、$Ue_2 = e_2 - e_1$和$U(e_2 - e_1) = -e_1$。所以$U$把$\Delta$的三个元素循环置换，且$U^3 = -I$。假设$\Delta$的稳定子中有一个矩阵保持$\pm(e_1 - e_2)$不变，并交换$\pm e_1$和$\pm e_2$。它把$e_1$映到$\varepsilon e_2$，把$e_2$映到$\delta e_1$，由行列式$-\varepsilon\delta = 1$得到$\delta = -\varepsilon$。所以$e_1 - e_2$映到$\varepsilon(e_1 + e_2)$，矛盾。乘以$U$的幂后，这就排除了所有交换两个元素的情形。每个元素都保持不变的矩阵是$\pm I$。所以稳定子的阶为$6$，它是$\langle U \rangle$。数对与$\Delta$之间的边的稳定子是$\langle S \rangle \cap \langle U \rangle = \{ \pm I \}$。现在应用@thm:bsth-structure。
:::

我们除以$\pm I$得到$PSL(2, \mathbb{Z}) \cong \mathbb{Z}/2 * \mathbb{Z}/3$。这证明了@ex:svk-modular的结论。

::: example ex:bsth-matrix (把一个矩阵写成词)
设$R = \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$和$L = \begin{pmatrix} 1 & 0 \\ 1 & 1 \end{pmatrix}$。则$R = S^{-1}U = -SU$和$L = SU^{-1} = -SU^2$。欧几里得算法把元素$\geq 0$的矩阵写成$R$与$L$的乘积：用较大的行减去较小的行。例如，
$$ \begin{pmatrix} 7 & 5 \\ 4 & 3 \end{pmatrix} = RLR^2L = - \, SU \cdot SU^2 \cdot SU \cdot SU \cdot SU^2 . $$
这是@thm:bsth-amalgam-normal的正规形式，其中$C = \{ \pm I \}$，代表元为$1, S$和$1, U, U^2$。
:::

## 有限指数的自由子群

::: definition def:bsth-virtually-free (几乎自由群)
**几乎自由群**是指含有有限指数自由子群的群。
:::

::: corollary cor:bsth-sl2-free (无挠子群) {lean="none: no Mathlib theorem on these subgroups"}
$SL(2, \mathbb{Z})$的每个无挠子群$H$都是自由的。如果它的指数$n$有限，那么$n$能被$12$整除，$H$的秩为$1 + \frac{n}{12}$。换位子群的指数是$12$。它是自由的，基为
$$ [S, U] = \begin{pmatrix} 2 & 1 \\ 1 & 1 \end{pmatrix} , \qquad [S, U^2] = \begin{pmatrix} 1 & 1 \\ 1 & 2 \end{pmatrix} . $$
:::

::: proof
$T$中的稳定子都是有限的，所以$H$作用自由，从而@thm:bsth-free适用。设$n$有限。群$\langle S \rangle$、$\langle U \rangle$和$\langle -I \rangle$从右作用于$n$的陪集$Hg$上。它们的作用是自由的，因为$H$无挠。所以商图$H \backslash T$有$\frac{n}{4}$个数对、$\frac{n}{6}$个三元组和$\frac{n}{2}$条边。所以$12$整除$n$，由@eq:bsth-rank得秩为$\frac{n}{2} - \frac{n}{4} - \frac{n}{6} + 1$。

由@thm:bsth-sl2，存在到$\mathbb{Z}/12$的同态，把$S \mapsto 3$、$U \mapsto 2$分别映到对应元素，因为$4 \cdot 3 = 6 \cdot 2 = 0$且$2 \cdot 3 = 3 \cdot 2$。它是满射，并且在$\langle S \rangle$和$\langle U \rangle$上都是单射。所以它的核$K$与这些群的任何共轭都不交于非单位元$\neq 1$。由@prop:bsth-finite，$K$无挠。它的指数是$12$，所以秩为$2$。

设$x = [S, U]$和$y = [S, U^2]$。由于$S^2$和$U^3$是中心元，我们算出$SxS^{-1} = x^{-1}$、$SyS^{-1} = y^{-1}$、$UxU^{-1} = x^{-1}y$和$UyU^{-1} = x^{-1}$。所以$\langle x, y \rangle$是正规子群。在商群中，$S$和$U$可交换，且$S^2 = U^3$，所以它的阶至多为$12$。由于$\langle x, y \rangle \leq K$，两个群都等于换位子群。生成$F_2$的两个元素构成一组基（@thm:wmet-malcev）。
:::

所以$SL(2, \mathbb{Z})$几乎自由，且与$F_2$准等距。

::: check chk:bsth-modular
1. 哪两个三元组包含数对$\{ \pm(1, 0), \pm(2, 1) \}$？
2. 为什么$SL(2, \mathbb{Z})$没有指数为$6$的自由子群？
3. 把$\begin{pmatrix} 1 & 2 \\ 0 & 1 \end{pmatrix}$写成$S$和$U$的词。
:::
