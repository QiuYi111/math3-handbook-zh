---
title: 子代数与理想
---

## 子代数、理想与商代数

::: definition def:lalg-subalgebra (李子代数)
一个**李子代数**是李代数$L$的一个子空间$K$，对所有$L$满足$[x, y] \in K$$x, y \in K$。
:::

::: lean def:lalg-subalgebra
:::

第1.3节中的代数是$\mathfrak{gl}_n$或$\mathfrak{gl}_{2n}$的李子代数，且每条直线$kx$都是一个。对于$L$中的子空间$I$和$J$，我们用$[I, J]$表示括号$[x, y]$在$x \in I$与$y \in J$之间的张成。

::: definition def:lalg-ideal (李理想)
李代数$L$的一个**李理想**是$L$的子空间$I$，满足对所有$x \in L$和$y \in I$都有$[x, y] \in I$，即满足$[L, I] \subseteq I$。
:::

::: lean def:lalg-ideal
:::

我们简称其为理想。由于$[y, x] = -[x, y]$，左理想与右理想相同。每一个$\mathfrak{gl}_n$中的括号的迹都是$0$，因此$\mathfrak{sl}_n$是$\mathfrak{gl}_n$的一个理想。第1.3节已表明$[\mathfrak{b}_n, \mathfrak{b}_n] \subseteq \mathfrak{n}_n$，所以$\mathfrak{n}_n$是$\mathfrak{b}_n$的一个理想。但$\mathfrak{b}_n$不是$\mathfrak{gl}_n$的理想，因为$n \ge 2$，由于$[E_{21}, E_{11}] = E_{21}$。

理想之和与交集仍是理想，且$[I, J]$对于理想$I$和$J$而言也是如此。对于$x \in L$、$a \in I$和$b \in J$，雅可比恒等式的形式@eq:lalg-jacobi-leibniz给出$[x, [a, b]] = [[x, a], b] + [a, [x, b]]$，且两项均属于$[I, J]$，因为$[x, a] \in I$和$[x, b] \in J$。

::: definition def:lalg-quotient (商李代数)
设 $I$ 是李代数 $L$ 的一个理想。**商李代数** $L/I$ 是 @def:quo-quotient-space 的商空间，配备括号运算 $[x + I, y + I] = [x, y] + I$。
:::

::: lean def:lalg-quotient
:::

括号是良定义的：对于$x' = x + a$和$y' = y + b$，带有$a, b \in I$、$[x', y'] = [x, y] + [x, b] + [a, y] + [a, b]$，后三项位于$I$。@def:lalg-lie-algebra的规则在$L/I$中成立，因为它们在$L$中成立，且商映射保持括号。子代数并不足够。对于$K = kx$在具有$[x, y] = y$的代数中，元素$0$和$x$属于同一类，但$[0, y] = 0$和$[x, y] = y$不属于同一类。

## 中心与导出代数

::: definition def:lalg-center (李代数的中心)
**李代数的中心** $L$是 $Z(L) = \{ z \in L : [z, x] = 0 \text{ for all } x \in L \}$。
:::

::: lean def:lalg-center
:::

::: definition def:lalg-derived-algebra (导出代数)
李代数$L$的**导代数**是子空间$[L, L]$，即所有括号$[x, y]$张成的子空间。
:::

::: lean def:lalg-derived-algebra
:::

两者都是理想，因为$[x, z] = 0 \in Z(L)$且每一个括号都属于$[L, L]$。$L$是阿贝尔群当且仅当$Z(L) = L$，当且仅当$[L, L] = 0$。对于一个理想$I$，商群$L/I$是阿贝尔群当且仅当$[L, L] \subseteq I$。因此$[L, L]$是最小的理想，其商群为阿贝尔群，如同群的换位子子群一样。

在代数$[x, y] = y$中，导出代数是$ky$。在$\mathfrak{sl}_2$中，括号$2e$、$-2f$和$h$表明，在特征不为$2$时，导出代数是$\mathfrak{sl}_2$。

::: proposition prop:lalg-derived-gl (导出代数与$\mathfrak{gl}_n$的中心) {lean="none: a computation with matrix units; Mathlib does not state the derived algebra or the center of gl n"}
对于$n \ge 1$及每一个域$k$，$[\mathfrak{gl}_n, \mathfrak{gl}_n] = \mathfrak{sl}_n$，$Z(\mathfrak{gl}_n)$是数量矩阵的直线$kI$。
:::

::: proof
每一个括号都有迹 $0$，因此 $[\mathfrak{gl}_n, \mathfrak{gl}_n] \subseteq \mathfrak{sl}_n$。对于另一个包含关系，设 $i \ne j$。由 @eq:lalg-matrix-units、$[E_{ii}, E_{ij}] = E_{ij}$ 和 $[E_{ij}, E_{ji}] = E_{ii} - E_{jj}$可知。单位矩阵 $E_{ij}$ 与 $i \ne j$ 相伴，差值矩阵 $E_{ii} - E_{i+1, i+1}$ 是 $n^2 - 1$ 个迹为 $0$ 的独立矩阵，因此它们张成 $\mathfrak{sl}_n$。

标量矩阵是核心。反过来，设 $x$ 与每一个 $E_{ij}$、$i \ne j$ 可交换。乘积 $x E_{ij}$ 的第 $i$ 列是 $x$ 的第 $j$ 列，且 $E_{ij} x$ 的第 $j$ 行是 $x$ 的第 $i$ 行，其余位置为零。因此，$x$ 的第 $i$ 列在第 $i$ 行之外为 $0$，且为 $x_{ii} = x_{jj}$。所以 $x$ 是对角矩阵，且对角线元素相等。
:::

当$k$的特征不整除$n$时，$\mathfrak{gl}_n = \mathfrak{sl}_n \oplus kI$是理想（@exr:lalg-gl-split）的和。

## 简单李代数

::: definition def:lalg-simple (简单李代数)
一个李代数$L$称为**单李代数**，如果它不是阿贝尔代数，且它的唯一理想是$0$和$L$。
:::

::: lean def:lalg-simple
:::

一个简单代数具有$Z(L) = 0$和$[L, L] = L$，因为两者都是理想，而其他选择会使$L$成为阿贝尔代数。条件“非阿贝尔”排除了维度为$1$的代数。

::: theorem thm:lalg-sl2-simple ($\mathfrak{sl}_2$很简单) {lean="none: Mathlib does not prove that sl2 over a field is simple; the proof is a computation in the standard basis"}
若$k$的特征不是$2$，则$\mathfrak{sl}_2$是单李代数。在特征$2$时，直线$kh$是$\mathfrak{sl}_2$的理想。
:::

::: proof
假设特征不是$2$。代数不是阿贝尔代数，因为$[e, f] = h \ne 0$。设$I$为一个非零理想，且$x = ae + bh + cf$为$I$中的一个非零元素。由@eq:lalg-sl2-table，结合$[e, h] = -2e$和$[f, h] = 2f$，
$$ [e, x] = -2b e + c h, \qquad [e, [e, x]] = -2c e, \qquad [f, x] = -a h + 2b f, \qquad [f, [f, x]] = -2a f . $$
兰兰、本、小金都位于$I$。

如果 $c \ne 0$，则 $e \in I$，因此 $h = [e, f] \in I$ 和 $-2f = [h, f] \in I$。如果 $a \ne 0$，则 $f \in I$，因此 $h \in I$ 和 $2e = [h, e] \in I$。如果 $a = c = 0$，则 $h \in I$，因此 $2e$ 和 $-2f$ 属于 $I$。在每种情况下都成立 $I = \mathfrak{sl}_2$。

在特征 $2$下，表格 @eq:lalg-sl2-table读作 $[h, e] = 0$和 $[h, f] = 0$。因此 $h$位于中心，且直线 $kh$是理想。
:::

在特征$2$下，$h = \operatorname{diag}(1, -1)$是单位矩阵。@exr:lalg-sl2-simple通过映射$y \mapsto [h, y]$的特征向量给出第二种证明，并表明在特征$2$下，$\mathfrak{sl}_2$同构于海森堡代数。

## 两个小代数的理想

::: example ex:lalg-ideals-b2-gl2 ($\mathfrak{b}_2$与$\mathfrak{gl}_2$的理想)
在$\mathfrak{b}_2$中取基$a = E_{11}$、$n = E_{12}$、$d = E_{22}$，并令$z = a + d = I$。括号为$[a, n] = n$、$[d, n] = -n$和$[a, d] = 0$。设$K$是一个理想，且$u = \alpha a + \beta n + \gamma d \in K$。则$[a, u] = \beta n$和$[n, u] = (\gamma - \alpha) n$都属于$K$。所以除非$u \in kz$，$n \in K$。因此要么$K \subseteq kz$，要么$n \in K$，这时每个包含$n$的子空间都是理想，因为所有括号都属于$kn$。所以$\mathfrak{b}_2$的理想是$0$、$kz$、$kn$，所有包含$n$的平面，以及$\mathfrak{b}_2$。

现在设$k$的特征不为$2$，$K$是$\mathfrak{gl}_2$的一个理想。交集$K \cap \mathfrak{sl}_2$是$\mathfrak{sl}_2$的一个理想，所以由@thm:lalg-sl2-simple可知，它是$\mathfrak{sl}_2$或$0$。第一种情形下，$K$是$\mathfrak{sl}_2$或$\mathfrak{gl}_2$。第二种情形下，$[\mathfrak{gl}_2, K] \subseteq K \cap \mathfrak{sl}_2 = 0$，所以由@prop:lalg-derived-gl得$K \subseteq Z(\mathfrak{gl}_2) = kI$。$\mathfrak{gl}_2$的理想是$0$、$kI$、$\mathfrak{sl}_2$和$\mathfrak{gl}_2$（@fig:lalg-ideal-lattice）。
:::

::: figure fig:lalg-ideal-lattice {fig=a9-lalg-ideal-lattice width=0.95}
$\mathfrak{b}_2$的理想（左）和$\mathfrak{gl}_2$的理想（右），按包含关系排序。在$\mathfrak{b}_2$中，包含$n = E_{12}$的平面构成一族，对应$\mathfrak{b}_2 / kn$中的每条直线。
:::

::: check chk:lalg-ideals
1. $\mathfrak{so}_n$是$\mathfrak{gl}_n$的理想吗（当$n = 2$时）？请使用$[E_{11}, E_{12} - E_{21}]$。
2. 在满足$[x, y] = y$的代数中，证明每个满足$[x, z] = 0$的$z$都是$x$的倍数。由此得出，中心是$0$。
3. 在$\mathfrak{b}_2$中，由$a$和$n$张成的平面是理想吗？
:::
