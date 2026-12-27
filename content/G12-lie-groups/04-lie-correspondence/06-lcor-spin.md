---
title: 旋群与低维群
---

由@thm:gsub-pi1-classical可知，当$n \ge 3$时，群$\pi_1(SO(n))$有两个元素。所以$SO(n)$的universal covering是二叶覆盖。

::: definition def:lcor-spin (旋群) {lean="none: Mathlib has the spin group from the Clifford algebra, but not as the universal covering group"}
设$n \ge 3$。**旋群** $\mathrm{Spin}(n)$是$SO(n)$的universal covering group。
:::

它是紧的，因为$SO(n)$是有限个紧致均匀覆盖集合的并，而每个集合的原像是它的两个副本。它的维数是$n(n - 1)/2$，且在$SO(n)$上同构意义下唯一。$\mathrm{Spin}(n) \to SO(n)$的核是一个有两个元素的中心子群。当$n \le 6$时，旋群是第一章中的一个经典群；当$n = 4$时，它是两个群的乘积。

::: theorem thm:lcor-low-rank (低维中的覆盖) {lean="none: the proof is long and is left to a later pass"}
下列映射是李群到右侧群的同态，且每个核包含两个元素。

1. $SU(2) \to SO(3)$，其中$q$通过$v \mapsto qv\bar q$作用于虚四元数。
2. $SU(2) \times SU(2) \to SO(4)$，其中$(p, q)$通过$x \mapsto px\bar q$作用于四元数。
3. $Sp(2) \to SO(5)$，其中$A$在具有$X^* = X$和迹$0$的四元数$2 \times 2$矩阵上通过$X \mapsto AXA^*$作用。
4. $SU(4) \to SO(6)$，其中$A$通过$S \mapsto ASA^T$作用于斜对称复$4 \times 4$矩阵构成的实空间。
5. $SL(2, \mathbb{C}) \to SO(1, 3)_0$，其中$A$在具有$X^* = X$的复$2 \times 2$矩阵上通过$X \mapsto AXA^*$作用。
6. $SL(2, \mathbb{R}) \to SO(1, 2)_0$，其中$A$在实对称$2 \times 2$矩阵上通过$X \mapsto AXA^T$作用。

映射1到5是universal coverings。所以$\mathrm{Spin}(3) \cong SU(2)$，$\mathrm{Spin}(4) \cong SU(2) \times SU(2)$，$\mathrm{Spin}(5) \cong Sp(2)$和$\mathrm{Spin}(6) \cong SU(4)$。
:::

所有六个证明都具有相同的形式。我们找到一个实向量空间及其上的二次型，该群保持此二次型。这给出了一个到正交群的同态。第一个群是连通的，因此其像位于恒等分量中。如果核是离散的，则微分是一一对应的（@prop:gliea-constant-rank）。如果维度也相等，则微分是双射的，而@lem:lcor-covering-hom表明该映射是覆盖映射。@fig:lcor-low-rank列出了这六个映射。

::: figure fig:lcor-low-rank {fig=g12-lcor-low-rank width=1.0}
@thm:lcor-low-rank的覆盖。每条箭头都是二叶覆盖，同一行的两个群维数相同。左侧群的fundamental group写在右侧：除了最后一行，其余都是平凡的。
:::

::: proof
*第1部分*是@thm:lgp-su2-so3，而$SU(2)$是单连通的，因为它是球面$S^3$。

*第二部分.* 对于单位四元数 $p$ 和 $q$，我们有 $|px\bar q| = |x|$。因此 $(p, q)$ 映射到 $O(4)$ 中的一个元素，且映射到 $SO(4)$，因为源空间是连通的。若对所有 $x$ 都有 $px\bar q = x$，则 $x = 1$ 给出 $p = q$，于是 $p$ 与所有四元数可交换。所以 $p$ 是实数，核为 $\{(1, 1), (-1, -1)\}$。两者维数均为 $6$。

*第三部分.* 矩阵是
$$ X = \begin{pmatrix} t & u \\ \bar u & -t \end{pmatrix} , \quad t \in \mathbb{R}, \; u \in \mathbb{H} , \qquad X^2 = (t^2 + |u|^2)I . $$ {#eq:lcor-spin5}
它们构成一个实空间 $V$，维数为 $5$，带有范数 $|X|^2 = t^2 + |u|^2$。设 $A \in Sp(2)$，则 $A^* = A^{-1}$；再设 $X' = AXA^*$。于是 $(X')^* = X'$，因此它的对角元素是实数。对四元数 $a$ 和 $b$，$ab$ 与 $ba$ 的实部相等，所以对四元数矩阵有 $\operatorname{Re} \operatorname{tr}(MN) = \operatorname{Re} \operatorname{tr}(NM)$。因此 $\operatorname{tr} X' = \operatorname{Re} \operatorname{tr}(AXA^{-1}) = \operatorname{Re} \operatorname{tr} X = 0$，且 $X' \in V$。由 $(X')^2 = AX^2A^{-1} = |X|^2I$ 得到 $|X'| = |X|$。所以 $Sp(2)$ 是连通的，它映射到 $SO(5)$。

设$A$在核中。则对所有$X \in V$都有$AX = XA$。取$t = 1$和$u = 0$时，这使$A$成为对角矩阵，对角元为$a$和$b$。取$t = 0$时，它表示对所有$u$都有$au = ub$。取$u = 1$可得$a = b$，因此$a$与所有四元数可交换，是实数。由于$|a| = 1$，核为$\{I, -I\}$。两者的维数都是$10$（@prop:gliea-classical-dimensions），且由@thm:gsub-pi1-classical可知$Sp(2)$单连通。

*第四部分.* 设$E$为斜对称复$4 \times 4$矩阵空间$S$，维数为$6$。其坐标为$s_{ij}$，满足$i < j$。对于$S \in E$，设$S' \in E$为矩阵，其
$$ s'_{12} = s_{34} , \; s'_{13} = -s_{24} , \; s'_{14} = s_{23} , \; s'_{23} = s_{14} , \; s'_{24} = -s_{13} , \; s'_{34} = s_{12} . $$ {#eq:lcor-dual}
设$\operatorname{Pf}(S) = s_{12}s_{34} - s_{13}s_{24} + s_{14}s_{23}$为$S$的Pfaffian。直接相乘可得$SS' = -\operatorname{Pf}(S)I$，以及$\det S = \operatorname{Pf}(S)^2$。我们断言，对$A \in SU(4)$有
$$ (ASA^T)' = \bar A S' A^* . $$ {#eq:lcor-dual-rule}
先设$\det S \ne 0$。则$\operatorname{Pf}(ASA^T)^2 = \det(ASA^T) = \det S = \operatorname{Pf}(S)^2$。因此连续函数$A \mapsto \operatorname{Pf}(ASA^T)$在连通群$SU(4)$上至多取两个值。它必为常数，其值等于在$I$处的值，即$\operatorname{Pf}(S)$。现在令$S' = -\operatorname{Pf}(S)S^{-1}$，则
$$ (ASA^T)' = -\operatorname{Pf}(S)(ASA^T)^{-1} = (A^T)^{-1}S'A^{-1} = \bar AS'A^* . $$
@eq:lcor-dual-rule两边关于$S$是线性的，具有$\det S \ne 0$的矩阵在$E$中是稠密的。因此该规则对所有$S$成立。

设 $V = \{ S \in E : S' = \bar S \}$。对 $S \in V$，该规则给出 $(ASA^T)' = \bar A\bar SA^* = \overline{ASA^T}$，所以 $SU(4)$ 把 $V$ 映到自身。$V$ 中一个元素由三个复数 $s_{12}, s_{13}, s_{14}$ 给出，因为 $s_{34} = \bar s_{12}$、$s_{24} = -\bar s_{13}$ 和 $s_{23} = \bar s_{14}$。所以 $V$ 是实空间，维数为 $6$。对酉矩阵 $A$，数 $\operatorname{tr}(SS^*)$ 在 $S \mapsto ASA^T$ 下不变。在 $V$ 上，它等于 $4(|s_{12}|^2 + |s_{13}|^2 + |s_{14}|^2)$。所以 $SU(4)$ 映射到 $SO(6)$。

设$A$在核中。则对所有$S \in V$有$ASA^T = S$，从而对所有$S \in V + iV = E$成立。取$S = uv^T - vu^T$，则$S$的列张成由$u$和$v$张成的平面（若它们线性无关）。$ASA^T = (Au)(Av)^T - (Av)(Au)^T$的列张成由$Au$和$Av$张成的平面。所以$A$把$\mathbb{C}^4$的每个平面映到自身。每条直线是两个平面的交，所以$A$把每条直线映到自身，于是$A = cI$。由$c^2S = S$得$c = \pm 1$。两者的维数均为$15$，且由@thm:gsub-pi1-classical可知$SU(4)$单连通。

*第5部分.* 把满足 $X^* = X$ 的复矩阵写成
$$ X = \begin{pmatrix} x_0 + x_3 & x_1 - ix_2 \\ x_1 + ix_2 & x_0 - x_3 \end{pmatrix} , \qquad \det X = x_0^2 - x_1^2 - x_2^2 - x_3^2 . $$ {#eq:lcor-hermitian}
当$\det A = 1$时，有$(AXA^*)^* = AXA^*$和$\det(AXA^*) = \det X$。群$SL(2, \mathbb{C})$连通，所以它映射到$SO(1, 3)_0$。若$A$在核中，则$X = I$给出$AA^* = I$，所以对所有满足$X^* = X$的$X$都有$AX = XA$。每个复$2 \times 2$矩阵都可写成$X_1 + iX_2$，其中$X_1$和$X_2$满足上述性质。于是$A = cI$且$c^2 = 1$。两者的实维数都是$6$。由@ex:lcor-integrate可知，群$SL(2, \mathbb{C})$单连通。

*第六部分.* 取$x_2 = 0$∈@eq:lcor-hermitian，其中$A$为实数。此时行列式是一个含一个正号和两个负号的形式。核是$\{I, -I\}$：若$AA^T = I$和$A$ 与所有实对称矩阵可交换，则它与$\operatorname{diag}(1, -1)$可交换，因此它是对角矩阵；又与$\begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$可交换，因此它是$cI$。两者的维数都是$3$。由@cor:gsub-components知，$SL(2, \mathbb{R})$的基本群是$\mathbb{Z}$，所以这个覆叠不是万有覆叠。
:::

该定理给出了李代数的同构：
$$ \mathfrak{so}(4) \cong \mathfrak{su}(2) \oplus \mathfrak{su}(2) , \quad \mathfrak{so}(5) \cong \mathfrak{sp}(2) , \quad \mathfrak{so}(6) \cong \mathfrak{su}(4) , \quad \mathfrak{so}(1, 3) \cong \mathfrak{sl}(2, \mathbb{C}) . $$ {#eq:lcor-low-algebras}
在上一个例子中，$\mathfrak{sl}(2, \mathbb{C})$是一个实李代数，其维数为$6$。因此，保持对称形式的矩阵系列与四元数矩阵系列在维数$10$处相遇，正如第一章所宣布的那样。

## 洛伦兹群

第 5 幅图中，光锥 $x_0^2 = x_1^2 + x_2^2 + x_3^2$ 上的点是行列式为 $0$ 的矩阵。@fig:lcor-lorentz 展示了一个推动变换，它是 $SO(1, 3)_0$ 中的元素，只改变 $x_0$ 和另一个坐标。

::: figure fig:lcor-lorentz {fig=g12-lcor-lorentz width=1.0}
(a) 坐标为 $x_1, x_3$（水平）和 $x_0$（竖直）的光锥，其中 $x_2 = 0$。它的点是满足 $\det X = 0$ 的矩阵。锥面上方的点满足 $\det X > 0$。(b) 在 $x_3$ 与 $x_0$ 所在平面内，快度为 $1$ 的推动变换。它把一条光线上点的长度拉伸为 $e$ 倍，把另一条光线上点的长度拉伸为 $1/e$ 倍，而点 $(0, 1)$ 沿双曲线 $x_0^2 - x_3^2 = 1$ 移动。
:::

::: example ex:lcor-boost (快度 $1$ 的推动)
设 $A = \operatorname{diag}(e^{1/2}, e^{-1/2}) \approx \operatorname{diag}(1.6487, 0.6065)$。则
$$ AXA^* = \begin{pmatrix} e(x_0 + x_3) & x_1 - ix_2 \\ x_1 + ix_2 & e^{-1}(x_0 - x_3) \end{pmatrix} . $$
所以 $x_1$ 和 $x_2$ 不变。对角元素之和的一半与对角元素之差的一半是
$$ x_0' = \cosh(1) \, x_0 + \sinh(1) \, x_3 , \qquad x_3' = \sinh(1) \, x_0 + \cosh(1) \, x_3 , $$
其中$\cosh 1 \approx 1.5431$，$\sinh 1 \approx 1.1752$。这是沿轴$x_3$的快度为$1$的推动。矩阵$-A$给出相同的推动。
:::

::: pitfall pit:lcor-half (半角)
$SU(2)$或$SL(2, \mathbb{C})$中的数是角度或快度的一半。快度为$1$的推动来自$e^{1/2}$，而不是$e$。若忘记这个因子，则所得的推动就是正确推动的平方。
:::

::: check chk:lcor-spin
1. 求出$SU(2) \times SU(2)$在四元数上关于映射$x \mapsto ix\bar i$的两个元素。该映射对$1$、$i$、$j$和$k$分别做了什么？
2. $SO(4)$与$SU(2) \times SO(3)$之间是否存在同构？
3. 哪个$A \in SL(2, \mathbb{C})$给出沿轴$x_3$的快度为$2$的推动？
:::
