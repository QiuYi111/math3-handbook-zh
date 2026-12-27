---
title: 矩阵群的极分解
---

A2 把每个可逆矩阵唯一地写成$A = UP$，其中$U$是酉矩阵，$P$是正定矩阵（@thm:spec-polar）。对于许多矩阵群，两个因子都留在群内。这时群与一个紧群的拓扑相同。

::: theorem thm:gsub-polar (矩阵群的极分解) {lean="none: Mathlib has no polar decomposition of matrices"}
设$S$是一组多项式，系数为实数，变量为一个$n \times n$矩阵各元素的实部和虚部。假设$G = \{ A \in GL(n, \mathbb{C}) : p(A) = 0 \text{ for all } p \in S \}$是一个群，且对每个$A \in G$都有$A^* \in G$。设
$$ K = G \cap U(n) , \qquad \mathfrak{p} = \{ X \in \mathfrak{g} : X^* = X \} . $$ {#eq:gsub-kp}

1. 映射$K \times \mathfrak{p} \to G$，其中$(k, X) \mapsto k \, e^X$，是微分同胚。
2. $K$是紧子群，且$G$中没有比它更大的紧子群。它的李代数$\mathfrak{k}$由满足$X \in \mathfrak{g}$且$X^* = -X$的$\mathfrak{g} = \mathfrak{k} \oplus \mathfrak{p}$组成。
:::

::: proof
$G$在$GL(n, \mathbb{C})$中是闭的，因此是李群。设$\operatorname{Herm}(n)$为埃尔米特矩阵构成的实向量空间。

*第 1 步：$G = GL(n, \mathbb{C})$。* 埃尔米特矩阵$X$可写成$V\operatorname{diag}(a_1, \dots, a_n)V^{-1}$，其中$V$是酉矩阵，$a_i$是实数。所以$e^X$是正定的，并且每个正定矩阵$P$都可写成$e^X$，其中埃尔米特矩阵$X$唯一。映射$X \mapsto e^X$在$X$处的微分把$Y$映到
$$ \int_0^1 e^{uX} \, Y \, e^{(1-u)X} \, du , $$
只要对$e^{(1-u)X}e^{u(X + sY)}$关于$u$的导数积分，再除以$s$，并令$s \to 0$，就可以看出这一点。在以$V$的列为基时，它把元素$Y_{ij}$乘以$\int_0^1 e^{ua_i + (1-u)a_j} \, du > 0$。所以它是单射。因此$X \mapsto e^X$是从$\operatorname{Herm}(n)$到$\operatorname{Herm}(n)$中正定矩阵所成开集上的微分同胚。由@thm:spec-polar，映射$(U, X) \mapsto Ue^X$是双射$U(n) \times \operatorname{Herm}(n) \to GL(n, \mathbb{C})$。它的逆映射是光滑的：由$A = Ue^X$得到$A^*A = e^{2X}$，所以$X$是$A$的光滑函数，于是$U = Ae^{-X}$。

*第 2 步：$e^{2X} \in G$推出对一切实数$s$都有$e^{sX} \in G$。* 设$X$为埃尔米特矩阵，上面的$V$和$a_i$如上。对$p \in S$，$e^{2sX} = V\operatorname{diag}(e^{2sa_i})V^{-1}$的元素是$e^{2sa_i}$的线性组合，因此
$$ p(e^{2sX}) = \sum_j c_j e^{b_js} $$ {#eq:gsub-exp-poly}
具有不同的实数$b_1 > b_2 > \cdots$和实数$c_j$。若$e^{2X} \in G$，则对$s = 1, 2, 3, \dots$有$e^{2sX} \in G$，并且这些$s$的和为$0$。除以$e^{b_1s}$，再让整数$s \to \infty$趋于无穷：$c_1 = 0$。同理，所有$c_j$都是$0$。因此对一切实数$s$都有$p(e^{2sX}) = 0$。

*第 3 步：限制到$G$。* 设$A = Ue^X \in G$，其中$U$是酉矩阵，$X$是埃尔米特矩阵。则$e^{2X} = A^*A \in G$。由第 2 步，对一切$s$都有$e^{sX} \in G$。所以$X \in \mathfrak{g}$，因此$X \in \mathfrak{p}$，并且$U = Ae^{-X} \in K$。因此第 1 步的微分同胚把闭子流形$K \times \mathfrak{p}$映到闭子流形$G$上。作为这两个流形之间的映射，它在两个方向上都是光滑的（@thm:sie-immersed-smooth）。这就是第 1 部分。

*第 4 步：第 2 部分。* $K$是闭且有界的，所以是紧的。它的李代数是$\mathfrak{g} \cap \mathfrak{u}(n)$。空间$\mathfrak{g}$在$X \mapsto X^*$下封闭，因为$e^{tX^*} = (e^{tX})^*$。所以$X = \frac12(X - X^*) + \frac12(X + X^*)$给出$\mathfrak{g} = \mathfrak{k} \oplus \mathfrak{p}$。设$L \supseteq K$是$G$的一个紧子群，且$ke^X \in L$，其中$k \in K$，$X \in \mathfrak{p}$。则$e^X \in L$，且对一切整数$m$都有$e^{mX} \in L$。如果$X$有特征值$a \ne 0$，那么特征值$e^{ma}$将无界。所以$X = 0$，从而$L = K$。
:::

我们称$A = ke^X$为**矩阵群的极分解**。群$K$是极大紧子群。空间$\mathfrak{p}$是向量空间，因此可以收缩到$0$。由@thm:fgrp-homotopy-invariance可知，群$G$和$K$有相同的连通分支和相同的基本群。

**假设。** 对于$GL(n, \mathbb{C})$，取$S = \emptyset$。条件$\det A \ne 0$不是多项式方程，但该定理只在可逆矩阵上检验多项式。对于$GL(n, \mathbb{R})$，集合$S$包含矩阵元素的虚部。若$A^{\mathsf{T}}I_{p,q}A = I_{p,q}$，取逆即得$AI_{p,q}A^{\mathsf{T}} = I_{p,q}$。所以$O(p, q)$在$A \mapsto A^{\mathsf{T}}$下封闭。对于$Sp(2n, \mathbb{R})$，同样的论证适用于$J_n^{-1} = -J_n$。

::: example ex:gsub-polar-hypotheses (结论不成立的群)
群$\{ 2^mI : m \in \mathbb{Z} \}$在$A \mapsto A^*$下稳定且封闭。它不能由多项式方程给出。这里$K = \{I\}$，$\mathfrak{p} = 0$，所以$K \times \mathfrak{p}$是一点，结论不成立。

由满足$x \in \mathbb{R}$的矩阵$\begin{pmatrix} 1 & x \\ 0 & 1 \end{pmatrix}$构成的群，由多项式方程给出，但它在$A \mapsto A^*$下不稳定。同样有$K = \{I\}$和$\mathfrak{p} = 0$。
:::

| $G$ | $K$ | $\dim \mathfrak{p}$ |
| --- | --- | --- |
| $GL(n, \mathbb{C})$ | $U(n)$ | $n^2$ |
| $SL(n, \mathbb{C})$ | $SU(n)$ | $n^2 - 1$ |
| $GL(n, \mathbb{R})$ | $O(n)$ | $n(n + 1)/2$ |
| $SL(n, \mathbb{R})$ | $SO(n)$ | $n(n + 1)/2 - 1$ |
| $O(p, q)$ | $O(p) \times O(q)$ | $pq$ |

::: corollary cor:gsub-components (组件与基本群) {lean="none: the proof needs the polar decomposition of a matrix group, which Mathlib does not have"}
1. 设$p, q \ge 1$。则$O(p, q)$有$4$个连通分支，$SO(p, q)$有$2$个。
2. $SL(2, \mathbb{R})$与$S^1 \times \mathbb{R}^2$微分同胚，并且$\pi_1(SL(2, \mathbb{R})) \cong \mathbb{Z}$。
:::

::: proof
1\. 设$A \in O(p, q) \cap O(p + q)$。由$A^{\mathsf{T}}I_{p,q}A = I_{p,q}$和$A^{\mathsf{T}} = A^{-1}$得到$I_{p,q}A = AI_{p,q}$。所以$A = \operatorname{diag}(B, C)$，其中$B \in O(p)$且$C \in O(q)$，每个这样的矩阵都属于$K$。$O(p)$和$O(q)$各有两个连通分支，由行列式决定。所以$O(p) \times O(q)$有四个连通分支，而满足$\det B\det C = 1$的子群有两个。

2\. $K = SO(2)$是一个圆，$\mathfrak{p}$是迹为$0$的$2 \times 2$对称矩阵构成的空间，维数为$2$（@fig:gsub-polar）。
:::

::: figure fig:gsub-polar {fig=g12-gsub-polar width=1.0}
$SL(2, \mathbb{R})$是一个圆乘一个圆盘。(a) 矩阵$R(\theta)e^X$是这样一个点：角度为$\theta$，并在圆盘中画出$X \in \mathfrak{p}$。平面$\mathfrak{p}$收缩为一个开圆盘，所以边界不在群中。中间的圆是$K = SO(2)$。(b) 一个圆盘：$\mathfrak{p}$，其中$X = \begin{pmatrix} x & y \\ y & -x \end{pmatrix}$的坐标为$x, y$，以及曲线$\operatorname{tr} e^X = 2\cosh\sqrt{x^2 + y^2} = 3$、$6$和$12$。
:::

::: example ex:gsub-lorentz (洛伦兹群)
$SO(1, 3)$有$2$个分量。它的最大紧子群是$S(O(1) \times O(3))$，即矩阵$\operatorname{diag}(\varepsilon, B)$的群，其中$B \in O(3)$且$\varepsilon = \det B = \pm 1$。因此$B \mapsto \operatorname{diag}(\det B, B)$是从$O(3)$到该群的同构。对于$B = -I$，元素是$-I$，它反转时间和空间。$SO(1, 3)$的恒等分量的基本群是$SO(3)$，其为$\mathbb{Z}/2$。空间$\mathfrak{p}$的维数是$3$。它由洛伦兹变换中的速度提升生成元构成，每个方向一个。
:::

::: check chk:gsub-polar
1. 求$\begin{pmatrix} 0 & 2 \\ 2 & 0 \end{pmatrix}$在$GL(2, \mathbb{R})$中的极分解。
2. 证明$SL(n, \mathbb{C})$是单连通的。
3. 哪个紧致群的fundamental group与$U(1, 1)$相同？求$\pi_1(U(1, 1))$。
:::
