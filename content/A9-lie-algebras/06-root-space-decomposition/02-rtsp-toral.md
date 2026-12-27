---
title: 托尔子代数
---

$\mathfrak{sl}_3$中的对角矩阵互相可交换，且每个都通过一个可对角化的算子作用于$\mathfrak{sl}_3$。在一般的$L$中，并没有矩阵可以观察。我们只关心第二个性质，第一个性质随之成立。

## 半单元素的子代数

::: definition def:rtsp-toral (托尔子代数)
设$L$是$\mathbb{C}$上的半单李代数。$L$的**环面子代数**是指这样一个子代数$T$：它的每个元素都是$L$中的半单元素。$T$就是这样的子代数。极大的环面子代数是指不包含在任何更大的环面子代数中的环面子代数。
:::

::: lean def:rtsp-toral
:::

所以，对每个$x \in T$，$\operatorname{ad} x : L \to L$ 都是可对角化的。这个名称来自矩阵群：在矩阵群中，可逆的对角矩阵被称为一个环面。

::: proposition prop:rtsp-toral-abelian (环面子代数是阿贝尔的) {lean="none: Mathlib has no toral subalgebras; it works with Cartan subalgebras instead"}
设$T$是定义在$\mathbb{C}$上的半单李代数$L$的一个托尔子代数。则$[x, y] = 0$对所有$x, y \in T$成立。
:::

::: proof
设 $x \in T$。算子 $\operatorname{ad} x$ 在 $L$ 上可对角化，并把 $T$ 映射到 $T$ 中。所以它在 $T$ 上的限制也是可对角化的（@lem:inv-restriction-diagonalizable）。我们证明这个限制的每个特征值都是 $0$。于是 $\operatorname{ad} x$ 在 $T$ 上为 $0$，这就是要证的结论。

设$y \in T$非零，且对某个$a \in \mathbb{C}$有$[x, y] = ay$。则$(\operatorname{ad} y)(x) = -ay$，并且$(\operatorname{ad} y)^2(x) = [y, -ay] = 0$。算子$\operatorname{ad} y$也可对角化，因为$y \in T$。可对角化算子$S$满足$\ker S^2 = \ker S$。所以$(\operatorname{ad} y)(x) = 0$，即$ay = 0$。由于$y \neq 0$，得$a = 0$。
:::

::: example ex:rtsp-toral-sl2 ($\mathfrak{sl}_2$中的直线)
由@ex:ssla-sl2-types可知，$\mathfrak{sl}_2(\mathbb{C})$中的元素$x$在$\det x \neq 0$时是半单的，在$x = 0$时也是半单的。所以，当$\det x \neq 0$时，直线$\mathbb{C}x$是环面的。例如，$\mathbb{C}h$和$\mathbb{C}(e + f)$是环面的。直线$\mathbb{C}e$不是环面的，因为$\operatorname{ad} e$是幂零的，不是$0$。

不存在更大的环面子代数 $T$。它会包含两个线性无关的元素 $x$ 和 $y$，并且它们可交换。但在 $\mathfrak{sl}_2$ 中，与 $x \neq 0$ 可交换的元素都是 $x$ 的倍数。对于 $x = ae + bh + cf$，其中 $a \neq 0$、$y = pe + qh + rf$，方程 $[x, y] = 0$ 给出 $2(bp - aq) = 0$、$ar - cp = 0$ 和 $2(cq - br) = 0$。所以 $q = bp/a$ 和 $r = cp/a$，即 $y = (p/a)x$。$b \neq 0$ 和 $c \neq 0$ 的情形类似。
:::

::: pitfall pit:rtsp-toral-span (半单元素不构成一个子空间)
半单元素的线性张成可能包含非半单元素。在$\mathfrak{sl}_2$中，元素$h$和$h + 2e$的行列式为$-1$，所以两者都是半单的。它们的差是$-2e$，它是ad-幂零的。@def:rtsp-toral的条件要求$T$的每个元素都满足，只检验一组基不够。当基中的元素两两可交换时，只检验基就够了（@prop:rtsp-commuting-toral）。
:::

对可交换元素进行检验时，需要多于两个算子的公共特征基。两个算子的情形见 @thm:inv-simultaneous-diagonal。

::: lemma lem:rtsp-common-basis (许多可交换算子) {lean="none: simultaneous diagonalization of a family of commuting operators in the book form; Mathlib states it differently"}
设$S_1, \dots, S_r$是有限维空间$V$上定义于$\mathbb{C}$的可对角化算子，且对所有$i, j$都有$S_iS_j = S_jS_i$。则$V$有一组基，其中每个向量都是每个$S_i$的特征向量。
:::

::: proof
我们对 $r$ 进行归纳。当 $r = 1$ 时，这就是可对角化的定义。当 $r > 1$ 时，设 $V = E_1 \oplus \dots \oplus E_s$ 是 $S_r$ 的特征空间分解。每个 $E_j$ 在 $S_1, \dots, S_{r-1}$ 下不变（@prop:inv-commuting-eigenspaces），它们限制到 $E_j$ 上时可对角化（@lem:inv-restriction-diagonalizable）。由归纳法，每个 $E_j$ 都有一组 $S_1, \dots, S_{r-1}$ 的公共特征向量作为基。这些向量也是 $S_r$ 的特征向量，因为它们属于 $E_j$。$E_1, \dots, E_s$ 的这些基合起来构成 $V$ 的一组基。
:::

::: proposition prop:rtsp-commuting-toral (可交换的半单元素) {lean="none: needs toral subalgebras, which Mathlib does not have"}
设$x_1, \dots, x_r$是$L$中两两可交换的半单元素。那么它们的线性张成是环面子代数。如果$T$是环面子代数，且$x \in L$是半单元素，满足$[x, T] = 0$，则$T + \mathbb{C}x$是环面子代数。
:::

::: proof
这个线性张成是子代数，因为其中所有括号都等于 $0$。算子 $\operatorname{ad} x_i$ 可对角化，且它们可交换，因为 $[\operatorname{ad} x_i, \operatorname{ad} x_j] = \operatorname{ad}[x_i, x_j] = 0$。在公共特征向量基（@lem:rtsp-common-basis）下，每个 $\operatorname{ad}(c_1x_1 + \dots + c_rx_r)$ 都是对角矩阵。所以该张成中的每个元素都是半单的。对于第二个结论，取 $T$ 的一组基再加上 $x$。由 @prop:rtsp-toral-abelian 和假设，这些元素可交换。
:::

## 存在非零的环面子代数

子代数$0$是环面的，所以环面子代数是存在的。我们还需要更多。

::: lemma lem:rtsp-toral-exists (存在性) {lean="none: needs toral subalgebras and the abstract Jordan decomposition; Mathlib has neither"}
$\mathbb{C}$ 上的每个半单李代数 $L$ 都有非零的环面子代数。所以它的极大环面子代数不是 $0$。
:::

::: proof
假设某个$x \in L$的半单部分$x_s \neq 0$。那么$\mathbb{C}x_s$是环面子代数，且不是$0$。

现在假设对每个$x \in L$，都有$x_s = 0$。那么$x = x_n$，所以对每个$x$，$\operatorname{ad} x$ 都是幂零的。由@thm:nsol-engel可知，$L$是幂零李代数。因此$L$可解（@prop:nsol-nilpotent-solvable），于是$\operatorname{Rad} L = L \neq 0$。这与$L$的半单性矛盾。

对于最后一个结论，设$T \neq 0$是环面的。在包含$T$的环面子代数中，取维数最大的一个，它是极大的，且不是$0$。如果极大环面子代数等于$0$，它就会包含在$T$中，从而不是极大的。
:::

::: example ex:rtsp-toral-sl3 ($\mathfrak{sl}_3$的两个环面子代数)
$z = \operatorname{diag}(1, 1, -2)$ 生成的直线是环面的。它不是极大的，因为它包含在所有迹为 $0$ 的对角矩阵构成的平面 $H$ 中。与 $z$ 可交换的 $\mathfrak{sl}_3$ 中的元素，是具有 $2 \times 2$ 块和 $1 \times 1$ 块的矩阵。它们构成一个 $4$ 维空间，其中包含 $E_{12}$。由@eq:rtsp-diagonal，与 $H$ 中所有元素可交换的元素是对角矩阵。所以 $H$ 之外没有元素与 $H$ 可交换，由@prop:rtsp-toral-abelian知 $H$ 是极大环面子代数。
:::

在两个例子中，极大环面子代数都包含所有与它可交换的元素。第6.4节对所有$L$证明这一点。

::: check chk:rtsp-toral
1. $E_{12} + E_{21}$在$\mathfrak{sl}_3(\mathbb{C})$中张成的直线是环面的吗？
2. $E_{12} + E_{33} - E_{11}$在$\mathfrak{sl}_3(\mathbb{C})$中张成的直线是环面的吗？
3. 设$L = L_1 \oplus L_2$是两个半单理想之和，它们的环面子代数分别为$T_1 \subseteq L_1$和$T_2 \subseteq L_2$。$T_1 \oplus T_2$是环面的吗？
:::
