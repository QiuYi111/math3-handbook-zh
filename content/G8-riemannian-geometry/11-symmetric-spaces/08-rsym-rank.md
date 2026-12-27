---
title: 秩与极大平坦面
---

在$\mathcal{P}_n$中，对角矩阵的表现如同$\mathbb{R}^n$：$\operatorname{diag}(e^{x_1}, \dots, e^{x_n})$和$\operatorname{diag}(e^{y_1}, \dots, e^{y_n})$的距离为$|x - y|$。这样的平坦部分最大能有多大？

::: definition def:rsym-rank (平坦与秩)
设$M$是对称空间。*平坦*（维数为$k$）是一个等距浸入$f \colon \mathbb{R}^k \to M$，它把直线映为测地线。我们也把它的像称为平坦。若不存在满足$m > k$和$f = f'|_{\mathbb{R}^k}$的平坦$f' \colon \mathbb{R}^m \to M$，则它称为**极大平坦**。**对称空间的秩**是平坦的最大维数。
:::

每条测地线都是一个平坦，所以若$\dim M \ge 1$，则秩至少为$1$。我们写$M = G/K$，其中对称对是有效的；由@prop:rsym-converse这总是可以做到。子空间$\mathfrak{a} \subseteq \mathfrak{p}$是*阿贝尔的*，如果在其上$[X, Y] = 0$。

::: lemma lem:rsym-flats (平坦是阿贝尔子空间)
对每个阿贝尔的$\mathfrak{a} \subseteq \mathfrak{p}$，映射$\mathfrak{a} \to M$，$X \mapsto \exp(X)o$，是平坦。每个满足$f(0) = o$的平坦$f$都有这种形式，且$\mathfrak{a} = df_0(\mathbb{R}^k)$。
:::

::: proof
设$\mathfrak{a}$是阿贝尔的，且$X, Y \in \mathfrak{a}$。则$\exp(X + tY)o = \exp(X)\exp(tY)o$。这是$t = 0$处速度为$d(\exp X)Y$的测地线。因此直线映为测地线，且映射在$X$处的导数是$\mathfrak{a}$上的等距映射$d(\exp X)$。

反过来，设$f$是满足$f(0) = o$和$\mathfrak{a} = df_0(\mathbb{R}^k)$的平坦。过$0$的直线映为满足$X \in \mathfrak{a}$的测地线$\exp(tX)o$，所以在识别$df_0$之后，$f$就是$X \mapsto \exp(X)o$。在$0$附近，像是一个全测地子流形，其曲率为$0$。由@thm:rcur-gauss-codazzi，对所有$X, Y, Z \in \mathfrak{a}$有$R(X, Y)Z = 0$。令$U = [X, Y]$。则$[Y, U] = -[U, Y] = R(X, Y)Y = 0$，且$B(U, U) = B(X, [Y, U]) = 0$。所以由@lem:rsym-killing得$U = 0$。
:::

秩是$\mathfrak{p}$的一个阿贝尔子空间的最大维数，经过$o$的极大平坦面属于极大阿贝尔子空间。

::: pitfall pit:rsym-zero-curvature (一个曲率零的平面)
在$S^2 \times \mathbb{H}^2$中，令$X = X_1 + X_2$和$Y = Y_1 + Y_2$，其中$X_1, Y_1$和$X_2, Y_2$在各因子中正交归一。曲率$1$和$-1$相互抵消，于是$K(X, Y) = 0$。但$[X, Y] \ne 0$，没有平坦具有这个切平面。对于紧致型和非紧致型，$K(X, Y) = 0$已足够（@thm:rsym-types）。
:::

## 所有极大平坦都相同

::: lemma lem:rsym-regular (正则元素)
设$\mathfrak{a}$是$\mathfrak{p}$的极大阿贝尔子空间。存在$H \in \mathfrak{a}$，使得每个满足$[H, X] = 0$的$X \in \mathfrak{p}$都在$\mathfrak{a}$中。
:::

::: proof
对$A \in \mathfrak{a}$，映射$(\operatorname{ad} A)^2 X = -R(X, A)A$在$\mathfrak{p}$上是对称的，这一点由$R$的对称性得到。这些映射彼此交换，因为$\mathfrak{a}$是阿贝尔的。因此$\mathfrak{p}$有基$e_1, \dots, e_m$，使得对所有$A \in \mathfrak{a}$有$(\operatorname{ad} A)^2 e_j = q_j(A)e_j$，其中$q_j$是$\mathfrak{a}$上的二次型。

若$q_j = 0$，则$e_j \in \mathfrak{a}$。事实上，令$A \in \mathfrak{a}$，$U = [e_j, A] \in \mathfrak{k}$。则$[A, U] = -(\operatorname{ad} A)^2 e_j = 0$和$B(U, U) = B(e_j, [A, U]) = 0$，所以$U = 0$。因此$\mathfrak{a} + \mathbb{R}e_j$是阿贝尔的，由极大性，它等于$\mathfrak{a}$。

其他形式$q_j$的零点不覆盖$\mathfrak{a}$。选取$H$，使得当$q_j \ne 0$时$q_j(H) \ne 0$。若$X = \sum x_j e_j$且$[H, X] = 0$，则对所有$j$有$q_j(H)x_j = 0$。所以$X$是满足$q_j = 0$的$e_j$的组合。
:::

::: theorem thm:rsym-maximal-flats (极大平坦)
设$M = G/K$是一个具有有效对称对的对称空间，$K_0$为$e$在$K$中的分量。

1. 若$\mathfrak{a}$和$\mathfrak{a}'$是$\mathfrak{p}$的极大阿贝尔子空间，则存在一个$k \in K_0$使得$\mathrm{Ad}(k)\mathfrak{a} = \mathfrak{a}'$。
2. 每条$M$的测地线都位于一个最大平坦子流形中，且每个最大平坦子流形的维数等于秩。对于两个最大平坦子流形及各自上的一个点，存在一个$G$的元素，可将其中一个平坦子流形及其上的点映射到另一个平坦子流形及其上的点。
:::

*计划：* 我们按 Hunt [@hunt1956b] 的方法，旋转$\mathfrak{a}$，直到有一个正则元素尽可能接近$\mathfrak{a}'$中的一个正则元素。

::: proof
*第一部分。* 设$H \in \mathfrak{a}$和$H' \in \mathfrak{a}'$各自的正则性由@lem:rsym-regular给出。紧群$K_0$上的函数$\varphi(k) = B(\mathrm{Ad}(k)H, H')$在某个$k$处取到最大值。令$X = \mathrm{Ad}(k)H$。对$U \in \mathfrak{k}$，$t \mapsto \varphi(\exp(tU)k)$在$0$处的导数为零：$0 = B([U, X], H') = B(U, [X, H'])$。这里$[X, H'] \in \mathfrak{k}$，且$B$在$\mathfrak{k}$上是负定的。因此$[X, H'] = 0$，且由于$H'$是正则的，有$X \in \mathfrak{a}'$。现在$\mathfrak{a}'$是阿贝尔的，所以它的所有元素都与$X = \mathrm{Ad}(k)H$可交换。与$\mathrm{Ad}(k)H$可交换的$\mathfrak{p}$中元素属于$\mathrm{Ad}(k)\mathfrak{a}$。所以$\mathfrak{a}' \subseteq \mathrm{Ad}(k)\mathfrak{a}$，且二者都是极大的。因此它们相等。

*第二部分。* 测地线是$g\exp(tX)o$，其中$g \in G$、$X \in \mathfrak{p}$。包含$X$的极大阿贝尔子空间给出一个平坦子流形。由第一部分，所有极大阿贝尔子空间维数相同。用$G$中的元素把两个点移到$o$，再用$K_0$中的元素移动平坦子流形。
:::

对于固定的 $\mathfrak{a}$，每个 $X \in \mathfrak{p}$ 属于某个 $\mathrm{Ad}(k)\mathfrak{a}$。

::: example ex:rsym-spectral (关于矩阵的两个定理)
对于$\mathcal{P}_n^1$，设$\mathfrak{a}$为迹为$0$的对角矩阵。与具有$n$个不同元素的对角矩阵可交换的矩阵必为对角矩阵。因此$\mathfrak{a}$是极大阿贝尔子空间，秩为$n - 1$。该定理说明每个对称矩阵都可以写成$kDk^{\mathsf{T}}$，其中$k \in \mathrm{SO}(n)$，$D$为对角矩阵：即谱定理。@fig:rsym-flats展示了$n = 3$的两个平坦子流形。

对于有向$p$维平面的格拉斯曼流形，设$p \le q$。空间$\mathfrak{p}$由形如$\begin{pmatrix} 0 & -C^{\mathsf{T}} \\ C & 0 \end{pmatrix}$的矩阵组成，其中$C$是$q \times p$矩阵。满足$C_{ij} = 0$（对$i \ne j$）的矩阵构成$p$维的阿贝尔子空间$\mathfrak{a}$。设$C \in \mathfrak{a}$的对角元为$c_1 > \dots > c_p > 0$，并设$D$属于与它可交换的元素。这意味着$C^{\mathsf{T}}D$和$CD^{\mathsf{T}}$是对称的。因此$c_iD_{ij} = c_jD_{ji}$和$c_iD_{ji} = c_jD_{ij}$（对$i, j \le p$），且$D_{ij} = 0$（对$i > p$）。若$i \ne j$，则$(c_i^2 - c_j^2)D_{ij} = 0$，所以$D_{ij} = 0$。故$D \in \mathfrak{a}$，秩为$\min(p, q)$。该定理说，每个$C$都可写成$lDm^{\mathsf{T}}$，其中$l$、$m$为旋转，$D$为对角矩阵：即奇异值分解。
:::

::: figure fig:rsym-flats {fig=g8-rsym-flats width=0.85}
经过$1$的$\mathcal{P}_3^1$的两个极大平坦子流形，位于矩阵$V = \log A$的空间中。坐标轴是$\operatorname{diag}(1, -1, 0)/\sqrt{2}$、$\operatorname{diag}(1, 1, -2)/\sqrt{6}$和$S$，其中$\frac{1}{\sqrt{2}}$位于$(1, 2)$和$(2, 1)$处。一个平面是$\mathfrak{a}$，即对角矩阵。另一个平面是$\mathrm{Ad}(k)\mathfrak{a}$，其中旋转$k$是在前两个坐标中旋转$30°$。它们交于一条直线，夹角为$60°$。在粗线上有两个特征值相等，它们把每个平面分成六个扇形。
:::

该引理的元素$H$位于粗线之外。

## 紧群

设$U$是具有双不变度量的紧连通矩阵群，且$M = (U \times U)/U$如@ex:rsym-group-pair所述。$\mathfrak{p} = \{(X, -X)\}$的阿贝尔子空间对应于李代数$\mathfrak{u}$的阿贝尔子空间$\mathfrak{t}$。若$\mathfrak{t}$是极大的，令$T$为$\exp \mathfrak{t}$的闭包。它是紧连通阿贝尔群，由@thm:lgp-closed-subgroup可知也是李群。它的李代数是阿贝尔的，并且包含$\mathfrak{t}$，所以它就是$\mathfrak{t}$，从而$T = \exp\mathfrak{t}$是环面。$U$中没有更大的环面包含它。因此对称空间$U$的秩等于一个极大环面的维数，而通过$1$的极大平坦子流形就是极大环面。它们全都共轭。若这对群是有效的，则这就是@thm:rsym-maximal-flats。一般情形下，@exr:rsym-tori用度量代替$B$重复该证明。对$\mathrm{SU}(n)$，对角矩阵给出秩$n - 1$。@fig:rsym-table将这一结果与其他空间比较。

::: figure fig:rsym-table {fig=g8-rsym-table width=0.95}
图为第11.7节表格中维数至多$24$的对称空间的秩与维数。秩相同的点在竖直方向上稍微错开。对偶空间具有相同的秩和维数。
:::

::: check chk:rsym-rank
1. $S^2 \times \mathbb{H}^2$的秩是多少？平坦环面$T^2$的秩是多少？
2. 对角矩阵空间$\mathfrak{a}$中，对$\mathcal{P}_3^1$而言，哪些$H$不是正则的？
3. $\mathcal{P}_n$的秩是$n$。哪个因子使@prop:rsym-spd-one与$\mathcal{P}_n^1$产生差异？
:::
