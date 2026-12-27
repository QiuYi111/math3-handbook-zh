---
title: 经典群
---

G4 逐个求出了$SO(n)$、$U(n)$、$SL(n, \mathbb{R})$和另外三个群的维数（@prop:lgp-dimensions）。这里的新内容是四元数上的群，以及适用于所有保持某种形式的群的统一证明。

## 四元数矩阵

设$\mathbb{H}$为四元数代数。我们让$\mathbb{H}^n$中的向量在右边乘以标量。于是矩阵$A \in M(n, \mathbb{H})$在左边作用，且$A(va) = (Av)a$。把$v = z + jw$写成$z, w \in \mathbb{C}^n$。这使$\mathbb{H}^n$等同于$\mathbb{C}^{2n}$。在右边乘以$i$，就是乘以复数$i$。由于$zj = j\bar z$和$jwj = -\bar w$，在右边乘以$j$的映射为
$$ J(z, w) = (-\bar w, \bar z) , \qquad J^2 = -I . $$ {#eq:gliea-j}
它是共轭线性的：$J(\lambda v) = \bar\lambda J(v)$对于$\lambda \in \mathbb{C}$。

::: proposition prop:gliea-quaternionic (四元数矩阵作为复矩阵) {lean="none: this library has not stated it yet"}
实代数$M(n, \mathbb{H})$同构于满足$BJ = JB$的矩阵$B \in M(2n, \mathbb{C})$的代数。满足$P, Q \in M(n, \mathbb{C})$的矩阵$A = P + jQ$对应于
$$ B = \begin{pmatrix} P & -\bar Q \\ Q & \bar P \end{pmatrix} , $$ {#eq:gliea-quaternionic}
$A^*$对应于$B^*$。
:::

::: proof
$\mathbb{H}^n$上的实线性映射恰好是乘以$\mathbb{H}$上的矩阵，当且仅当它与右边乘以$i$和$j$的运算可交换。第一个条件是说它是复矩阵$B$，第二个条件是说$BJ = JB$。由$Pj = j\bar P$和$jQj = -\bar Q$得到
$$ (P + jQ)(z + jw) = (Pz - \bar Q w) + j(Qz + \bar P w) , $$
即@eq:gliea-quaternionic。最后有$(P + jQ)^* = P^* - Q^*j = P^* - jQ^{\mathsf{T}}$。它的复矩阵的各行是$(P^*, Q^*)$和$(-Q^{\mathsf{T}}, P^{\mathsf{T}})$，这正是$B^*$。
:::

对于$n = 1$和$|P|^2 + |Q|^2 = 1$，这些是$SU(2)$的矩阵。单位四元数是新一族中的第一种情况。

::: definition def:gliea-sp (紧致辛群)
**紧辛群**是$Sp(n) = \{ A \in M(n, \mathbb{H}) : A^*A = I \}$，即保持$\mathbb{H}^n$上的形式$v^*w$的矩阵组成的群。
:::

::: lean def:gliea-sp
:::

所以$Sp(1) = SU(2)$。群$Sp(2n, \mathbb{R})$和$Sp(2n, \mathbb{C})$由满足$A^{\mathsf{T}} J_n A = J_n$的实、复$2n \times 2n$矩阵组成，其中$J_n$的第一行块为$0, I$，第二行块为$-I, 0$。

::: pitfall pit:gliea-symplectic-names
名字相似，但群并不相同。$Sp(n)$是紧的，其编号是四元数坐标的个数。$Sp(2n, \mathbb{R})$不是紧的，其编号是矩阵的阶数。有些书把我们的$Sp(n)$写成$Sp(2n)$或$USp(2n)$，把我们的$Sp(2n, \mathbb{R})$写成$Sp(n, \mathbb{R})$。$Sp(n)$是$U(2n)$与$Sp(2n, \mathbb{C})$的交（@exr:gliea-sp-intersection）。
:::

## 一张表

设$I_{p,q}$为对角矩阵，前$p$个对角元为$1$，接下来$q$个对角元为$-1$。群$O(p, q)$和$U(p, q)$分别由$\mathbb{R}$上满足$A^{\mathsf{T}} I_{p,q} A = I_{p,q}$的矩阵，以及$\mathbb{C}$上满足$A^* I_{p,q} A = I_{p,q}$的矩阵组成。名字中的$S$表示再附加条件$\det A = 1$。

::: proposition prop:gliea-classical-dimensions (经典群) {lean="none: Mathlib has the classical matrix groups, but not their structure as Lie groups"}
设$n \ge 1$，$m = p + q \ge 1$。表中的每个群都是矩阵李群，表中给出了它的维数和李代数。最后一列说明它何时是紧的。

| 群 | 维数 | 李代数 | 紧 |
| --- | --- | --- | --- |
| $GL(n, \mathbb{R})$、$GL(n, \mathbb{C})$、$GL(n, \mathbb{H})$ | $n^2$、$2n^2$、$4n^2$ | 所有矩阵 | 从不 |
| $SL(n, \mathbb{R})$, $SL(n, \mathbb{C})$ | $n^2 - 1$, $2n^2 - 2$ | $\operatorname{tr} X = 0$ | $n = 1$ |
| $O(p, q)$, $SO(p, q)$ | $m(m - 1)/2$ | $X^{\mathsf{T}} I_{p,q} + I_{p,q} X = 0$ | $pq = 0$ |
| $O(n, \mathbb{C})$, $SO(n, \mathbb{C})$ | $n(n - 1)$ | $X^{\mathsf{T}} + X = 0$ | $n = 1$ |
| $U(p, q)$ | $m^2$ | $X^* I_{p,q} + I_{p,q} X = 0$ | $pq = 0$ |
| $SU(p, q)$ | $m^2 - 1$ | 同上，且$\operatorname{tr} X = 0$ | $pq = 0$ |
| $Sp(2n, \mathbb{R})$、$Sp(2n, \mathbb{C})$ | $n(2n + 1)$、$2n(2n + 1)$ | $X^{\mathsf{T}} J_n + J_n X = 0$ | 从不 |
| $Sp(n)$ | $n(2n + 1)$ | $\mathbb{H}$上满足$X^* + X = 0$ | 总是 |
:::

::: proof
$\mathbb{C}$和$\mathbb{H}$上的矩阵可以看成更大阶的实矩阵。群$GL$是矩阵空间中的开集。

*由形式定义的群。* 设$\mathbb{K}$为$\mathbb{R}$、$\mathbb{C}$或$\mathbb{H}$。设$A^\tau$为$A^{\mathsf{T}}$（$\mathbb{H}$的情形除外）或$A^*$，使得$(AB)^\tau = B^\tau A^\tau$成立。设$S$可逆，且$S^\tau = \varepsilon S$、$\varepsilon = \pm 1$。表中的每个群只要满足条件$A^\tau S A = S$，就属于这种情形。映射$F(A) = A^\tau S A$取值于实空间$W$，该空间由满足$C^\tau = \varepsilon C$的矩阵$C$组成，并且
$$ dF_A(B) = B^\tau S A + A^\tau S B . $$
设$F(A) = S$，$C \in W$。则$A^\tau S$可逆，因此有某个$B$满足$A^\tau S B = \frac12 C$。对$\tau$作用该式得$B^\tau S A = \varepsilon \cdot \frac12 C^\tau = \frac12 C$。所以$dF_A(B) = C$，且$S$是$F$的正则值。由@thm:sie-regular-level-set知，该群是闭的嵌入子流形，在$I$处的切空间为$\{ X : X^\tau S + SX = 0 \}$。

*维数。* 映射$X \mapsto C = SX$把这个空间映到全体满足$C^\tau = -\varepsilon C$的$C$所成的空间上，因为$(SX)^\tau = \varepsilon X^\tau S$。对$A^{\mathsf{T}}$和$\varepsilon = 1$，得到的是反对称矩阵，其维数为$m(m-1)/2$（在$\mathbb{R}$或$\mathbb{C}$上）。对$J_n$，有$\varepsilon = -1$，且$C$是$2n$阶对称矩阵，由此得到$n(2n+1)$。对$A^*$和$\varepsilon = 1$，有$C^* = -C$。在$\mathbb{C}$上，有$m$个纯虚对角元和$m(m-1)/2$个自由复元，所以维数为$m^2$。在$\mathbb{H}$上，对角线上有$3n$个实数，上方有$4 \cdot n(n-1)/2$个实数，合计$n(2n+1)$。

*行列式1.* 在$GL$上，有$d(\det)_A(AB) = \det A \operatorname{tr} B$，因此$1$是$\det$的正则值，且$SL$在$I$处的切空间为$\operatorname{tr} X = 0$。对于$O(p, q)$和$O(n, \mathbb{C})$，该条件给出$(\det A)^2 = 1$。因此包含$\det A = 1$的部分既开又闭，并且切空间相同。对于$U(p, q)$，该条件给出$|\det A| = 1$，且$\det \colon U(p, q) \to S^1$是光滑的。它在$A$处的微分是$AX \mapsto \det A \operatorname{tr} X$。这个微分映射到切线$i\mathbb{R} \det A$上，因为对实数的$s$，$X = isI$是允许的。所以$SU(p, q)$的维数少一维。

*紧致性。* 除$GL$外，所有群都是矩阵的闭集，因此每个群紧致当且仅当它有界。若$A^*A = I$，则所有元素的绝对值不超过$1$。这涵盖了$Sp(n)$以及情形$pq = 0$。对于$n = 1$，$SL$是$\{1\}$，$O(1, \mathbb{C})$是$\{1, -1\}$。群$GL$包含$tI$，对所有$t > 0$。在其他情况下取
$$ \begin{pmatrix} \cosh t & \sinh t \\ \sinh t & \cosh t \end{pmatrix} , \qquad \begin{pmatrix} \cosh t & i\sinh t \\ -i\sinh t & \cosh t \end{pmatrix} , \qquad \begin{pmatrix} e^t & 0 \\ 0 & e^{-t} \end{pmatrix} . $$
第一个在一处正坐标和一处负坐标上，位于$SO(p, q)$和$SU(p, q)$中。第二个位于$SO(2, \mathbb{C})$中。第三个在坐标$1, 2$上，或在坐标$k, n + k$上，位于$SL(2)$和$Sp(2n)$中。所有群在$t \to \infty$时都是无界的。
:::

::: example ex:gliea-dimensions (四维)
$SU(3)$具有维度$9 - 1 = 8$，$Sp(2)$具有$2 \cdot 5 = 10$，$SO(5)$具有$5 \cdot 4/2 = 10$，而$SO(1, 3)$具有$4 \cdot 3/2 = 6$。这两个维度$10$并非偶然：第四章表明$Sp(2)$和$SO(5)$具有同构的李代数。
:::

@fig:gliea-classical按标量域和形式对这些群进行了编排。

::: figure fig:gliea-classical {fig=g12-gliea-classical width=1.0}
形式的群及其实维数。每行对应一个$\mathbb{R}$、$\mathbb{C}$、$\mathbb{H}$，每列对应一种形式，以及$m = p + q$。紧致群已用阴影标出。形式$O(p, q)$和$U(p, q)$在$pq > 0$中被绘制出来，此时它们并非紧致群。在$\mathbb{H}$中仅填充了埃尔米特列，因为文中未使用其他形式。
:::

::: check chk:gliea-classical
1. 为什么$SO(n, \mathbb{C})$对$n \ge 2$不紧，尽管$A^{\mathsf{T}} A = I$？
2. 哪些矩阵$X$构成$Sp(1)$的李代数？与$\mathfrak{su}(2)$比较。
3. 求$SU(2, 1)$和$Sp(4, \mathbb{R})$的维度。
:::
