---
title: 亏指数
---

基本判据说：闭对称算子在$A^* \mp i$的两个核都等于$0$时是自伴的。若不然，这两个核的大小就衡量了$A$离自伴有多远。

::: definition def:sadj-deficiency-indices (亏指数)
设$A$对称。$A$的**亏子空间**是
$$ K_+ = \ker(A^* - i) = \operatorname{ran}(A + i)^\perp , \qquad K_- = \ker(A^* + i) = \operatorname{ran}(A - i)^\perp , $$ {#eq:sadj-deficiency}
并称$A$的**亏指数**为它们的维数对$(n_+, n_-)$，即$n_\pm = \dim K_\pm \in \{0, 1, 2, \dots, \infty\}$。
:::

由@prop:sadj-sum-product和@prop:sadj-kernel-range，关于$K_\pm$的两种描述是一致的。由于$(\bar A)^* = A^*$，算子$A$和$\bar A$有相同的指数。由@thm:sadj-basic-criterion和@cor:sadj-essential-criterion，$A$本质自伴当且仅当$n_+ = n_- = 0$。

::: example ex:sadj-momentum-indices (三个区间上的动量)
设 $I$ 为 $(0, 1)$、$(0, \infty)$ 或 $\mathbb{R}$，且设 $A_c = -i \frac{d}{dx}$ 在 $C_c^\infty(I)$ 上。将 @ex:sadj-momentum-adjoint 的论证应用于 $I$ 内的每个有界区间，可得：在 $I$ 中每个在有界闭区间上绝对连续且具有 $v' \in L^2(I)$ 的 $v \in L^2(I)$ 上，$A_c^* = -i \frac{d}{dx}$ 成立。方程 $A_c^* u = i u$ 等于 $u' = -u$，其解为 $c e^{-x}$，而 $A_c^* u = -i u$ 的解为 $c e^{x}$。

1. 在$(0, 1)$上两者都是平方可积的，且指数为$(1, 1)$。
2. 在$(0, \infty)$中，只有$e^{-x}$是平方可积的（@fig:sadj-deficiency），指数为$(1, 0)$。
3. 在$\mathbb{R}$上，两者都不是平方可积的，指数为$(0, 0)$。因此，$-i \frac{d}{dx}$在$C_c^\infty(\mathbb{R})$上是本质自伴的，其闭包是$P$中的算子@sec:sadj-examples。

在$(-\infty, 0)$中，指数是$(0, 1)$（@exr:sadj-half-line-indices）。
:::

::: figure fig:sadj-deficiency {fig=n12-sadj-deficiency width=0.85}
$e^{-x}$和$e^{x}$是$-i u' = \pm i u$在$[0, \infty)$上的解。$e^{-2x}$下方的阴影区域面积为$\int_0^\infty e^{-2x} \, dx = \frac{1}{2}$，因此$e^{-x}$在$L^2(0, \infty)$中；$e^{x}$不在其中。半直线上的动量具有缺陷指数$(1, 0)$。
:::

## 冯·诺依曼公式

对于一个闭对称算子$A$，$A^*$的定义域是$D(A)$加上两个缺陷子空间。给$D(A^*)$赋予图内积$\langle x, y \rangle_* = \langle x, y \rangle + \langle A^* x, A^* y \rangle$。由于$A^*$是闭算子，$D(A^*)$在此内积下构成希尔伯特空间。在$D(A)$上，它是$A$的图内积，因此$D(A)$是闭子空间，而$K_\pm$都是闭子空间，在这些子空间上$\langle u, w \rangle_* = 2 \langle u, w \rangle$成立。

::: theorem thm:sadj-von-neumann-formula (冯·诺依曼公式)
设$A$为闭对称算子。则$D(A)$、$K_+$和$K_-$在$\langle \cdot, \cdot \rangle_*$中两两正交，且
$$ D(A^*) = D(A) \oplus K_+ \oplus K_- , \qquad A^*(x + u_+ + u_-) = A x + i u_+ - i u_- . $$ {#eq:sadj-von-neumann-formula}
特别是 $\dim D(A^*) / D(A) = n_+ + n_-$。
:::

::: proof
设 $x \in D(A)$ 和 $u \in K_+$。由于 $\langle A x, u \rangle = \langle x, A^* u \rangle = i \langle x, u \rangle$，故有 $\langle x, u \rangle_* = \langle x, u \rangle + \langle A x, i u \rangle = \langle x, u \rangle + i \cdot i \langle x, u \rangle = 0$。同样地，$D(A) \perp K_-$。对于 $u \in K_+$ 和 $w \in K_-$，有 $\langle u, w \rangle_* = \langle u, w \rangle + \langle i u, -i w \rangle = \langle u, w \rangle - \langle u, w \rangle = 0$。

这三个子空间是闭合且正交的，因此它们的和也是闭合的。还需证明：一个$y \in D(A^*)$同时正交于这三个子空间，则必为$0$。正交于$D(A)$意味着$\langle A^* y, A x \rangle = - \langle y, x \rangle$对所有$x \in D(A)$成立。由@eq:sadj-adjoint、$A^* y \in D(A^*)$和$A^* A^* y = -y$可得，$(A^* - i)(A^* + i) y = A^* A^* y + y = 0$，所以$(A^* + i) y \in K_+$。对于$u \in K_+$，正交性给出$0 = \langle u, y \rangle + \langle i u, A^* y \rangle = \langle u, y \rangle - i \langle u, A^* y \rangle = -i \langle u, (A^* + i) y \rangle$。因此$(A^* + i) y$位于$K_+$中，且正交于$K_+$，并且$(A^* + i) y = 0$。于是$y \in K_-$，而$y \perp K_-$得出$y = 0$。$A^*$的公式由$A^* u_\pm = \pm i u_\pm$推出。
:::

对于动量$(0, 1)$，公式说明为$H^1(0, 1) = H^1_0(0, 1) \oplus \mathbb{C} e^{-x} \oplus \mathbb{C} e^{x}$。两个额外维度是两个边界值$u(0)$和$u(1)$：在$0$和$1$处，$e^{-x}$和$e^{x}$的值构成的矩阵的行列式为$e - e^{-1} \ne 0$。

## Cayley变换

N5的Cayley变换$t \mapsto \frac{t - i}{t + i}$将上半平面映射到单位圆盘，将实轴映射到单位圆（除去点$1$（@fig:sadj-cayley））。其逆变换为$w \mapsto i \frac{1 + w}{1 - w}$。von Neumann将其应用于算子，从而将对称算子的研究转化为对等距变换的研究。

::: definition def:sadj-cayley (凯利变换)
设$A$为对称算子。对称算子$A$的**Cayley变换**是算子
$$ V = (A - i)(A + i)^{-1} , \qquad D(V) = \operatorname{ran}(A + i) . $$
:::

这里$(A + i)^{-1}$存在，因为由@eq:sadj-norm-identity可知$A + i$是单射。

::: proposition prop:sadj-cayley (Cayley变换是等距变换)
设$A$为对称算子，其Cayley变换为$V$。

1. $V$是将$\operatorname{ran}(A + i)$同构到$\operatorname{ran}(A - i)$的等距映射。
2. $1 - V$是单射的，它的值域是$D(A)$，且$A = i (1 + V)(1 - V)^{-1}$。
3. 若$A$是闭的，则$A$是自伴算子当且仅当$V$在$\mathcal{H}$上是酉算子。
:::

::: proof
设 $y = (A + i) x$与$x \in D(A)$。则 $V y = (A - i) x$，且 $\lVert V y \rVert = \lVert y \rVert$由@eq:sadj-norm-identity得。当$x$遍历$D(A)$时，$V y$遍历$\operatorname{ran}(A - i)$。这是第一部分。

相减与相加，$(1 - V) y = 2 i x$ 和 $(1 + V) y = 2 A x$。若 $(1 - V) y = 0$，则有 $x = 0$ 和 $y = 0$，因此 $1 - V$ 是单射，其值域为 $D(A)$。由 $y = 2 i (1 - V)^{-1} x$ 可得 $A x = \frac{1}{2} (1 + V) y = i (1 + V)(1 - V)^{-1} x$。这是第二部分。

等距映射在$\mathcal{H}$上是幺正的，当且仅当它的定义域和值域是$\mathcal{H}$。由第1部分可知，这表示$\operatorname{ran}(A + i) = \operatorname{ran}(A - i) = \mathcal{H}$，即@thm:sadj-basic-criterion的条件。
:::

缺陷子空间是域和范围的正交补：$V$: $K_+ = D(V)^\perp$和$K_- = (\operatorname{ran} V)^\perp$。等距映射$V$因维度$n_+$和$n_-$而不具备单位性。

::: example ex:sadj-cayley-momentum (动量的凯莱变换)
对于$A_\theta$（$\theta = 0$），特征向量$e^{2\pi i k x}$满足$V e^{2\pi i k x} = \frac{2\pi k - i}{2\pi k + i} e^{2\pi i k x}$。酉算子$V$在$k = 0$处具有特征值$-1$，其特征值在$|k| \to \infty$（@fig:sadj-cayley）时趋于$1$。点$1$本身不是特征值，这正是@prop:sadj-cayley第2部分所要求的。对于最小算子$\bar A_c$，$V$是从$\{e^{-x}\}^\perp$到$\{e^{x}\}^\perp$的等距映射，这两个子空间的余维数均为$1$。
:::

::: figure fig:sadj-cayley {fig=n12-sadj-cayley width=0.85}
从实轴到单位圆的凯莱映射 $t \mapsto \frac{t - i}{t + i}$。周期动量 $k = -3, \dots, 3$ 的特征值 $2\pi k$ 映射到圆上的点 $\frac{2\pi k - i}{2\pi k + i}$；$0$ 映射到 $-1$，而大的 $|t|$ 接近 $1$。
:::

::: check chk:sadj-deficiency
1. 一个自伴算子的亏指数是什么？$-\Delta$在$C_c^\infty(\mathbb{R}^n)$上的亏指数是什么？
2. 在$\bar A_c$在$(0, 1)$上的冯·诺依曼公式中，求满足$1 = x + u_+ + u_-$的$u_+$、$u_-$和$x \in H^1_0(0, 1)$。
:::
